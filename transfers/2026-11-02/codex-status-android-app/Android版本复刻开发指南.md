# NPU Resource Dashboard Android 版本复刻开发指南

> 适用基线：Windows 版 v1.0.8  
> 文档用途：作为 Android 版本立项、设计、开发、测试和本地 Agent 交接的统一依据  
> 文档状态：设计基线；Android 工程尚未创建  
> 安全边界：本文不包含真实服务器地址、账号、口令、密钥、历史记录或生产日志

## 1. 结论先行

把 NPU Resource Dashboard 完整迁移到 Android 是可行的，但它属于“保留业务语义、重新实现平台层”的中大型改造，不是把 Windows EXE 转换成 APK，也不是简单套一层移动网页。

最推荐的路线是：

1. 使用 Kotlin + Jetpack Compose 编写原生 Android 客户端。
2. 手机通过企业 VPN 或可达网络直接 SSH 到 NPU 主机，继续执行受限制的只读采集命令。
3. 把现有 JavaScript 中已经验证过的解析、状态分类、筛选、历史统计规则逐项移植为纯 Kotlin 领域逻辑，并用现有测试样本做“黄金对照测试”。
4. 使用 Room 保存历史数据，使用 Android Keystore 加密连接凭据。
5. 用前台服务保证用户主动开启后的实时采集；不要依赖普通周期 WorkManager 实现 30 秒轮询。
6. 悬浮总览使用 Android 系统悬浮层实现，但将桌面端“鼠标悬停”改为“轻触/长按查看详情”；外接鼠标或 DeX 模式可以额外支持 hover。
7. 第一版先完成只读监控，再做历史、悬浮窗，最后移植高风险的结束进程功能。

完整复刻的主要难点不在界面，而在以下四项：

- Android 后台执行、前台服务、耗电和厂商保活限制；
- 手机是否能通过企业 VPN 访问 SSH 主机；
- 凭据、SSH 主机指纹和进程操作的安全边界；
- 对现有状态分类、历史统计和任务分组语义进行无偏差移植。

如果手机上的企业 VPN 无法访问这些主机，则“手机直接 SSH”方案不可用。此时可以增加一个安全的桌面/服务器伴随服务，但不能把当前只监听 127.0.0.1 的本地 HTTP 服务直接暴露到局域网或公网。

## 2. 现有软件概述

NPU Resource Dashboard 是一个面向多台 NPU 服务器的本地资源看板。它定时通过 SSH 执行固定的 npu-smi 查询命令，将输出解析为主机、物理卡、NPU、Chip、Rank 和进程等结构，进行状态分类后展示实时总览，并将样本写入本地 SQLite 供历史分析。

软件当前的核心价值可以归纳为：

- 一眼看到多台主机上哪些 NPU 可用、忙碌、占用但空闲、异常或状态未知；
- 识别自己关心的任务、分组和别名，并在总览上做稳定、可辨认的视觉标记；
- 查看具体 Rank 的 HBM、利用率、进程、Linux 用户、工作目录等信息；
- 查看资源历史、关键词任务历史和卡时统计；
- 在明确授权和多重校验后结束指定进程；
- 通过桌面悬浮总览减少主窗口占用，并保留透明度、拖动、缩放、固定和详情查看能力；
- 在不携带密码的前提下导入导出资源包，并保留配置版本和迁移能力。

### 2.1 当前运行结构

现有 Windows 版不是一个“所有代码都封在单个 EXE 中”的程序。它由几部分协作：

~~~text
NPU-Dashboard-v1.0.8.exe（C# 启动器）
        |
        +-- 启动捆绑的 Node.js 运行时
        |       |
        |       +-- code/server.js（本地 HTTP 服务）
        |       +-- code/lib/*（采集、解析、统计、迁移、安全逻辑）
        |       +-- code/public/*（网页主界面）
        |
        +-- 打开本机浏览器访问 127.0.0.1
        |
        +-- runtime/FloatingOverview.exe（原生 WinForms 悬浮窗）
        +-- runtime/SecretStore.exe（Windows DPAPI 凭据辅助程序）
~~~

因此，根目录 EXE 主要是启动与编排入口；绝大多数业务逻辑仍在 code 目录的源码中。

### 2.2 核心模块与职责

| 现有模块 | 主要职责 | Android 对应实现 |
|---|---|---|
| code/server.js | 本地路由、会话令牌、功能编排 | ViewModel / UseCase；若纯本地架构则不再需要 HTTP 层 |
| code/lib/ssh.js | SSH 连接和命令执行 | SSH Repository，建议 SSHJ 或 Apache MINA SSHD 二选一 |
| code/lib/collector.js | 周期采集、结果拼装、状态写入 | Foreground Service + Collector UseCase |
| code/lib/parser.js | npu-smi 输出解析、状态分类 | 纯 Kotlin parser/domain 模块 |
| code/lib/store.js | SQLite 样本存储和查询 | Room Database + DAO |
| code/lib/stats.js | 资源历史统计 | 纯 Kotlin统计模块 + SQL 聚合 |
| code/lib/processes.js | 进程详情和安全结束流程 | Process Repository + 安全操作状态机 |
| code/lib/task-preferences.js | 关键词、分组、别名和筛选 | Room/DataStore + domain reducer |
| code/lib/keyword-history.js | 关键词任务历史 | Room + 领域统计 |
| code/lib/resource-bundle.js | .npurb 导入导出和完整性校验 | SAF 文件访问 + 流式校验/导入 |
| code/lib/config-history.js | 配置版本 | Room 配置快照表 |
| code/public/* | 浏览器主界面 | Jetpack Compose 页面 |
| code/windows/FloatingOverview.cs | Windows 原生悬浮总览 | TYPE_APPLICATION_OVERLAY 悬浮服务 |
| code/windows/SecretStore.cs | DPAPI 加解密 | Android Keystore + AES-GCM |
| code/remote/process_helper.py | 远端进程元数据/安全操作辅助 | 可继续部署或通过受控 stdin 调用，协议需保持兼容 |

## 3. Windows v1.0.8 功能基线

Android 版本要称为“完整复刻”，至少需要明确以下功能是否完全一致、适配后实现，或明确延期。

### 3.1 实时总览

- 支持多个启用主机并行采集；
- 展示整体现状以及单主机的预期数量、空闲、忙碌和未知数量；
- 展示 NPU、Chip、Phy、Rank 等映射信息；
- 区分演示模式与真实模式，二者历史不能混淆；
- 支持立即刷新、周期采集和停止采集；
- 采集失败时保留最后成功记录，但明确显示数据已过期，不能把旧数据当作当前状态；
- 以配置的采集间隔为基准，超过约 2 个周期未成功更新即进入 stale/过期语义；
- 主机无法连接、输出不完整、数量不符或健康状态异常时，不能乐观判定为空闲。

### 3.2 Rank/设备状态

Android 版必须复用现有分类思想，而不是只看利用率：

| 状态 | 语义 |
|---|---|
| free | 当前无可见进程，且资源和健康指标符合空闲条件 |
| busy | 有进程或资源利用显著，属于正在使用 |
| occupied_idle | 有占用身份或进程存在，但当前计算利用较低 |
| candidate | 指标刚达到候选状态，尚未满足连续样本确认条件 |
| unknown | 信息不足、输出缺失、进程可见性不足或无法可靠判断 |
| unhealthy | 健康状态异常，不能作为可用资源 |

默认阈值基线：

- HBM 阈值：4096 MB；
- 利用率阈值：5%；
- 连续确认样本：3 次。

迁移时必须以 code/lib/parser.js 和现有测试为最终事实源。文档中的描述用于理解，不应替代测试断言。

### 3.3 任务、关键词、分组和别名

- 关键词用于匹配进程、用户、工作目录或任务展示信息；
- 支持关键词别名和显示开关；
- 支持多个关键词组成分组；
- 分组筛选与单独关键词筛选是两种独立选择来源，不能在状态恢复时混成一个集合；
- 同一资源命中多个条件时，标签和颜色必须保持确定性，避免每次刷新跳色；
- 仅显示匹配项时，仍应保留无法解析或状态未知主机的必要告警信息；
- 当前约束基线为最多 24 个分组、100 个关键词；
- Android 版应复用相同排序、匹配和优先级规则。

### 3.4 Rank 详情和进程信息

主界面和悬浮窗的 Rank 详情应尽量保持同源：

- 主机、Rank、NPU、Chip、Phy 标识；
- 状态、健康度、利用率、HBM 使用情况；
- PID、Linux 用户、工作目录、进程显存；
- 关键词、分组和“我的任务”匹配结果；
- 采样时间、数据是否过期和错误原因。

读取进程扩展信息时，默认只做普通权限查询。只有用户明确启用只读 sudo，并且服务器规则允许时，才允许只读增强；不能隐式提升权限。

### 3.5 安全结束进程

这是高风险功能，应放在 Android 后期阶段。现有安全语义包括：

1. 先预览目标进程和影响范围；
2. 用户明确确认；
3. 生成一次性操作凭证，不能复用；
4. 执行前重新校验 PID 身份；
5. 校验 bootId、startTicks、uid、cwd 等信息，防止 PID 复用误杀；
6. 尽可能使用 pidfd；
7. 先 TERM，再按策略 KILL；
8. 不接受任意 Shell 命令；
9. 不使用 sudo 发送信号；
10. 记录不含敏感信息的审计结果。

Android 版在没有完整移植上述防线之前，只能展示进程，不应提供结束按钮。

### 3.6 历史和统计

现有历史统计不是简单地把每个样本都当成完整采集周期。单个样本的有效区间按以下思想计算：

~~~text
[当前样本时间, min(下一样本时间, 当前样本时间 + 1.5 × 采集间隔, 查询结束时间)]
~~~

必须保留的语义：

- 未知状态和数据空洞不能自动补成 free 或 busy；
- 全局时长按跨主机时间并集计算；
- 单主机时长只在该主机范围内计算；
- 卡时按“主机 + 物理卡 + 时间”聚合；
- 展示列表可以只取最近片段，但总体统计不能被列表截断影响；
- 时间戳在存储层统一使用 UTC 毫秒，界面按用户时区展示；
- 真实模式与演示模式隔离。

当前防护上限可作为迁移基线：

- 关键词历史查询最长约 31 天；
- 关键词样本最多约 500,000；
- 变化片段最多约 100,000；
- 资源历史查询最多约 200,000 行；
- 界面只展示最近约 100 个变化片段，但聚合数据应基于完整查询结果。

### 3.7 配置、迁移和资源包

- 配置有版本和激活能力，当前最多保留约 80 个版本；
- 支持主机、关键词、规则、历史等资源迁移；
- .npurb 资源包带格式标识、清单、组件长度和 SHA-256 校验；
- SQLite 历史导入前需要做结构检查和 quick_check；
- 资源包不包含明文密码，也不应包含任何平台加密后的密码；
- Windows DPAPI 密文只对受控的同账户 Windows 迁移有意义，Android 不能复用；
- Android 导入后需要用户重新输入凭据，并在 Android Keystore 中重新加密。

### 3.8 桌面悬浮总览

v1.0.8 的悬浮窗基线包括：

- 真正的窗口透明度，可以看到其下方其他应用内容；
- 始终置顶；
- 拖动和调整大小；
- 固定/取消固定位置和尺寸；
- 紧凑/标准密度；
- 返回主界面和退出悬浮模式；
- 我的任务/分组筛选视觉效果；
- 指向具体 Rank 时显示与主界面近似的详情。

Android 可以复刻主要价值，但交互必须移动化，详见第 10 节。

## 4. 推荐的 Android 总体架构

### 4.1 首选：手机直连 SSH

~~~text
Jetpack Compose UI
        |
ViewModel + StateFlow
        |
Domain Use Cases
  |      |       |        |
采集   分类/筛选  历史统计  进程安全状态机
  |                |
SSH Repository    Room Repository
  |                |
企业 VPN/内网      Android 本地数据库
        |
NPU 主机上的固定命令 / 受控 helper
~~~

优点：

- 不需要额外部署中间服务；
- 用户数据和凭据只保存在手机；
- 和当前“本地工具直连 SSH”的信任模型最接近；
- 离线查看历史自然。

前提：

- 手机能连接企业 VPN；
- VPN 允许手机到目标主机的 SSH 流量；
- Android 后台限制允许用户主动开启前台采集服务；
- 公司安全策略允许在手机保存加密后的服务器凭据。

### 4.2 备选：安全伴随服务

如果手机无法访问 SSH 主机，可以让 Windows 端或受控服务器采集，手机只读取 API。此方案不是简单地把当前本地服务改为监听 0.0.0.0。

伴随服务至少需要新增：

- TLS，最好是双向 TLS 或企业身份认证；
- 设备注册和凭据撤销；
- 严格授权和最小权限；
- 请求限流、重放保护和审计；
- 服务端安全更新机制；
- 不向手机返回不必要的 Linux 用户、路径或进程信息；
- 对结束进程等操作做更强的二次确认和策略控制。

没有这些能力时，不应开放远程 API。

### 4.3 建议的 Android 模块

~~~text
android-app/
  app/                    应用入口、导航、依赖装配
  core-model/             Host、Rank、Process、Sample 等模型
  core-domain/            解析、分类、筛选、统计纯逻辑
  core-database/          Room 数据库、DAO、迁移
  core-datastore/         非敏感偏好和界面设置
  core-security/          Keystore、凭据封装、脱敏日志
  data-ssh/               SSH 会话、主机指纹、命令白名单
  feature-overview/       实时总览
  feature-detail/         Rank/进程详情
  feature-tasks/          关键词、分组、别名
  feature-history/        资源和任务历史
  feature-settings/       主机、规则、保留期、导入导出
  feature-overlay/        系统悬浮层
  feature-process-action/ 进程预览与安全操作，后期启用
  test-fixtures/          从现有样本转换的脱敏黄金用例
~~~

### 4.4 技术建议

- 语言：Kotlin；
- UI：Jetpack Compose + Material 3；
- 状态：ViewModel + StateFlow；
- 并发：Kotlin Coroutines；
- 本地数据库：Room；
- 非敏感配置：DataStore；
- 凭据：Android Keystore 包装的 AES-GCM；
- 后台采集：用户主动启动的 Foreground Service；
- 短时/延迟任务：WorkManager；
- 文件导入导出：Storage Access Framework；
- SSH：选择一个维护稳定、支持主机密钥校验的 Java/Kotlin SSH 库，并固定依赖版本；
- 序列化：kotlinx.serialization；
- 日志：结构化日志 + 统一敏感字段脱敏。

依赖版本应在创建工程时根据本机 Android Studio、企业仓库和目标 SDK 统一确定，不要让 Agent 临时混用多个版本。

## 5. Android 领域模型建议

以下是概念模型，不要求逐字照搬字段名，但稳定 ID 和状态语义必须保持。

~~~kotlin
enum class RankState {
    FREE,
    BUSY,
    OCCUPIED_IDLE,
    CANDIDATE,
    UNKNOWN,
    UNHEALTHY
}

data class HostConfig(
    val id: Long,
    val name: String,
    val address: String,
    val port: Int,
    val username: String,
    val enabled: Boolean,
    val expectedChips: Int
)

data class RankSnapshot(
    val hostId: Long,
    val physicalId: String,
    val npuId: String?,
    val chipId: String?,
    val rankId: String?,
    val state: RankState,
    val health: String?,
    val utilizationPercent: Int?,
    val hbmUsedMb: Long?,
    val processes: List<ProcessSnapshot>,
    val sampledAtEpochMs: Long,
    val stale: Boolean,
    val diagnostic: String?
)
~~~

重要约束：

- Host ID 在迁移和重命名后仍应稳定；
- 物理卡标识不能只用列表下标，否则排序变化会破坏历史连续性；
- unknown 和 unhealthy 必须是一级状态，不能用空值偷偷替代；
- stale 是数据新鲜度，不应覆盖最后一次样本的业务状态；UI 应同时表达“最后状态”和“当前已过期”；
- 原始输出可用于本地诊断，但必须设置大小上限、保留期和脱敏规则；
- 演示数据和真实数据使用显式 mode 字段隔离。

## 6. 采集、SSH 和后台运行

### 6.1 固定命令策略

保持当前安全设计：

- 只执行代码中预定义的 npu-smi 命令；
- 参数由受限枚举或严格校验的数据生成；
- 禁止把用户输入直接拼接为 Shell；
- 每次命令设置连接超时、执行超时和最大输出；
- 输出异常或截断时返回 unknown，不做乐观推断；
- 每台主机限制并发，避免手机瞬间建立过多 SSH 会话；
- 失败采用有上限的退避，不进行无限快速重试。

### 6.2 主机指纹

首次连接时展示：

- 主机名/IP；
- 端口；
- 主机密钥算法；
- 指纹。

用户确认后固定保存。后续指纹变化必须阻止连接并明确告警，不能静默接受。导入主机配置时，指纹可以作为非秘密数据迁移，但仍应让用户复核。

### 6.3 凭据

推荐优先级：

1. 企业允许的 SSH 私钥；
2. 手机本地加密保存的密码；
3. 用户每次输入，不持久化。

要求：

- Keystore 密钥不可导出；
- 密文与 IV/nonce 分开存储；
- 不把密码放进 Room、DataStore、日志、崩溃报告或资源包；
- 应支持清除单主机凭据和全部凭据；
- 可选使用系统生物识别解锁凭据；
- Android 自动备份中排除凭据存储。

### 6.4 30 秒轮询与系统限制

普通周期 WorkManager 不适合稳定实现 30 秒采集。建议：

- 用户在应用内显式开启“持续监控”；
- 启动 Foreground Service，并显示不可隐藏的持续通知；
- 服务内部按配置间隔使用协程循环；
- 网络断开、VPN 不可用、屏幕关闭和系统省电时，明确记录暂停/失败原因；
- 用户停止、退出账号或清除凭据后立即停止服务；
- 提供“仅打开应用时刷新”和“持续监控”两种模式；
- 不承诺在被用户强制停止后自动恢复。

对于只需要低频监控的场景，可另提供 15 分钟及以上的 WorkManager 模式，但它与桌面版实时语义不同。

## 7. 本地数据与 Room 设计

建议至少包含以下表：

| 表 | 用途 |
|---|---|
| hosts | 非敏感主机配置和稳定 ID |
| credential_refs | 指向 Keystore 加密数据的引用，不保存明文 |
| samples | 主机级采集摘要 |
| rank_samples | 每个物理卡/Rank 的状态和指标 |
| process_samples | 可选的进程快照，设置短保留期 |
| task_keywords | 关键词、别名和显示设置 |
| task_groups | 分组定义 |
| task_group_members | 分组与关键词关联 |
| process_view_preferences | 已选分组、独立关键词和筛选选项 |
| config_versions | 配置快照和激活状态 |
| process_action_audit | 不含秘密的安全操作审计 |

实现要求：

- SQLite/Room 开启明确的 schema version 和 Migration；
- 不允许 destructive migration 作为正式版默认策略；
- 采集写入采用事务；
- 查询历史时设置日期和行数上限；
- 建立 hostId、timestamp、physicalId、mode 等必要索引；
- 大段原始输出尽量压缩或只保留失败诊断，避免手机存储膨胀；
- 清理任务按保留策略分批执行，避免长事务卡死界面；
- 数据库导出前 checkpoint，不直接复制仍在写入的 WAL/SHM 文件。

### 7.1 从 Windows 历史迁移

不建议把正在使用的 Windows SQLite 文件直接复制给 Android Room 打开。推荐流程：

1. Windows 端导出不含密码的 .npurb；
2. Android 端流式读取清单；
3. 校验格式、长度、SHA-256 和组件白名单；
4. 对 SQLite 组件执行结构检查；
5. 按批读取旧表并映射到 Android Room；
6. 在单独事务或可恢复批次中写入；
7. 显示导入报告：成功、跳过、冲突、失败；
8. 凭据全部要求重新录入。

导入器必须防止路径穿越、超大清单、整数溢出、磁盘耗尽和恶意 SQLite。项目格式允许较大的资源包，并不意味着可以在聊天或公司网络中传输大文件；本项目的协作规则始终要求任何上传或附加的单文件严格小于 1 MiB。

## 8. 页面与交互设计

### 8.1 页面结构

建议使用底部导航或平板自适应导航栏：

1. 总览
2. 任务
3. 历史
4. 设置

Rank 详情、主机编辑、配置版本、导入报告等使用二级页面或 Bottom Sheet。

### 8.2 实时总览

手机屏幕较窄，推荐分两层：

- 顶部：全局统计、最后更新时间、VPN/采集状态、刷新按钮；
- 主体：按主机分组的 Rank 网格；
- 折叠主机卡：显示可用/忙碌/未知、采集错误和过期状态；
- 点击 Rank：打开详情 Bottom Sheet；
- 长按 Rank：进入更完整详情或操作菜单；
- 筛选条：我的任务、分组、多选关键词、只看匹配、状态过滤；
- 颜色之外同时使用图案、边框或角标，保证色弱可辨和与桌面版视觉语义接近。

### 8.3 响应式布局

- 手机竖屏：单列主机卡，Rank 网格自适应列数；
- 手机横屏：总览和详情双栏；
- 平板/折叠屏：左侧主机列表，右侧总览/详情；
- DeX：允许窗口化，并启用鼠标 hover 增强；
- 最小触控目标应符合 Android 可用性规范，不照搬桌面端的小图标尺寸。

### 8.4 错误与过期提示

必须明确区分：

- 正在刷新；
- 最后成功；
- 当前失败但有旧记录；
- 从未成功；
- 用户停止采集；
- VPN/网络不可用；
- 凭据缺失；
- SSH 主机指纹变化；
- 输出格式未知。

不要只显示笼统的“未知”，否则用户无法判断是资源未知还是通信失败。

## 9. 历史和统计的移植方法

历史功能建议按“先保证数学一致，再做图表美化”的顺序：

1. 从现有 Node 测试中提取固定输入和固定期望；
2. 在 Kotlin 中实现区间构造；
3. 实现跨主机并集、单主机时长和卡时；
4. 对 unknown、间断和最后样本做边界测试；
5. 验证夏令时/时区只影响显示，不影响存储和计算；
6. 再接入 Compose 图表。

关键测试场景：

- 连续规则样本；
- 中间缺样；
- 主机 A/B 采样时间错开；
- 采集间隔在运行中变化；
- 最后一个样本距离查询结束很远；
- free → busy → unknown → free；
- 同一物理卡标识变化或缺失；
- 演示和真实数据混合查询；
- 达到查询行数上限时明确提示，而不是给出看似完整的结果。

## 10. Android 悬浮总览设计

### 10.1 可行性

Android 可以实现传统的透明悬浮透视效果：使用 TYPE_APPLICATION_OVERLAY 创建透明窗口，调整窗口整体 alpha 或内容背景 alpha，用户可以看到其下方其他应用。

但是需要用户授予“显示在其他应用上层”权限，并且不同系统/厂商可能有额外限制。悬浮服务运行期间通常还需要前台通知。

### 10.2 推荐交互

悬浮窗包含：

- 拖动把手；
- 固定/取消固定；
- 透明度；
- 紧凑/标准密度；
- 宽高调整手柄；
- 我的任务/分组筛选状态；
- 返回主界面；
- 退出悬浮模式；
- 数据更新时间和过期角标。

固定后的行为：

- 禁止拖动和缩放；
- 保留 Rank 点击/长按；
- 再次点击固定按钮即可解锁；
- 保存位置、大小、透明度和密度；
- 屏幕旋转、分辨率变化或外接屏变化后，将窗口约束回可见区域。

### 10.3 详情交互

手机没有持续 hover。建议：

- 轻触 Rank：显示小型详情气泡；
- 长按 Rank：显示完整详情卡或 Bottom Sheet；
- 点击气泡中的“在主界面查看”：打开对应主机和 Rank；
- 外接鼠标/DeX：额外响应 hover，但不能把它作为唯一入口；
- 详情和主界面必须使用同一个 RankDetailUiModel，避免字段和状态不一致。

### 10.4 穿透与可操作性的取舍

透明度只改变可见性，不等于触摸穿透。建议提供两个明确模式：

- 交互模式：悬浮窗接收点击，可查看详情、拖动和设置；
- 触摸穿透模式：悬浮窗只展示，不拦截下层应用操作；退出穿透可通过持续通知中的按钮或悬浮边缘小把手完成。

如果只调整透明度却仍拦截整个矩形区域，会影响用户操作；如果永久穿透，又无法点击 Rank。两种模式分开最清晰。

### 10.5 替代方式

若公司手机策略禁止系统悬浮权限，可以提供降级方案：

- 画中画；
- 系统 Bubble；
- 持续通知中的简要统计；
- 快捷设置 Tile；
- 桌面小组件。

这些方案能力不同，不能完全替代可交互的透明悬浮总览，但可覆盖快速查看需求。

## 11. 进程操作的 Android 安全方案

进程结束功能应独立成 feature-process-action，并使用显式状态机：

~~~text
Idle
  -> LoadingPreview
  -> PreviewReady
  -> AwaitingExplicitConfirmation
  -> RevalidatingIdentity
  -> SendingTerm
  -> Waiting
  -> SendingKill（仅在策略允许时）
  -> Completed / Rejected / Failed
~~~

安全要求：

- 一次性 operationId，有短过期时间；
- 预览与执行之间重新读取目标身份；
- 进程身份不一致立即拒绝；
- App 切到后台或页面重建后不能自动继续确认；
- 不在通知、最近任务缩略图或日志中暴露敏感路径；
- 需要时对确认页面启用 FLAG_SECURE；
- 远端 helper 的输入使用结构化协议，不接受 Shell 文本；
- 测试只针对专门创建的模拟进程，禁止在真实业务主机上做自动化破坏测试。

## 12. 现有本地 HTTP API 的定位

当前 Windows API 只用于本机网页与本地服务通信，并通过本地会话令牌保护。主要能力包括：

| 能力 | 路由示例 |
|---|---|
| 初始化和状态 | /api/bootstrap、/api/status |
| 采集 | /api/poll、/api/stop |
| 配置 | /api/config、/api/config-versions |
| 历史 | /api/history、/api/detail、/api/keyword-history |
| 进程 | /api/processes、/api/processes/prepare、/api/processes/execute |
| 资源包 | /api/resource-bundle/export、inspect、import |
| 迁移 | /api/migration/discover、inspect、import |
| 更新 | /api/updates/status、/api/updates/install |
| 悬浮窗 | /api/floating/status、/api/floating/open |

首选的 Android 直连方案不需要复制这层 HTTP API。UI 直接调用 Kotlin UseCase，可以减少本机端口、令牌管理和 WebView 风险。

只有选择伴随服务方案时，才需要设计全新的版本化远程 API。届时应把现有 API 当作功能参考，而不是直接对外发布。

## 13. 测试策略

### 13.1 黄金对照测试

这是降低迁移风险最重要的一步：

1. 从 code/tests 和 fixtures 中选择脱敏输入；
2. 使用当前 Node 实现生成期望 JSON；
3. 固定为不可随意改写的 golden files；
4. Kotlin 对相同输入输出完全一致的领域结果；
5. 如确需改变语义，先更新跨平台设计说明，再同时更新两端测试。

优先覆盖：

- A3 等现有 npu-smi 输出变体；
- 物理卡/NPU/Chip 映射；
- 状态分类和连续样本；
- stale；
- 关键词、分组、别名和 onlyMatched；
- 历史区间、并集和卡时；
- 资源包清单与散列；
- 进程身份校验。

### 13.2 测试层次

- 纯单元测试：parser、classifier、filter、stats；
- Repository 测试：Room、SSH 错误映射、配置版本；
- 集成测试：本地模拟 SSH 服务 + 固定输出；
- Compose UI 测试：筛选、详情、错误状态、横竖屏；
- 仪器测试：前台服务、悬浮权限、旋转和进程重建；
- 手工真机测试：VPN、锁屏、省电、厂商后台限制、悬浮层；
- 安全测试：恶意资源包、输出超限、指纹变化、重放 operationId。

### 13.3 禁止的测试做法

- 不把真实 state/config.json 复制进测试工程；
- 不把真实密码、DPAPI 密文、私钥或生产日志做 fixture；
- 不让自动测试连接真实生产主机；
- 不让自动测试结束真实业务进程；
- 不把完整真实历史库交给外部或云端 Agent。

## 14. 分阶段实施计划

### 阶段 0：冻结契约，约 3–5 个工作日

- 建立 Android 子项目；
- 整理脱敏 golden fixtures；
- 固化状态、筛选、历史和导入导出契约；
- 建立 CI 或本地一键测试；
- 做一台 Android 真机的 VPN/SSH 可达性验证。

完成标准：能在手机测试程序中安全连接一台测试主机，或明确确认必须走伴随服务。

### 阶段 1：只读实时 MVP，约 15–25 个工作日

- 主机配置和 Keystore 凭据；
- SSH 指纹确认；
- 固定命令采集；
- parser/classifier Kotlin 移植；
- 实时总览、刷新、过期和错误；
- 演示模式；
- 前台服务。

完成标准：主要状态与 Windows 同一时刻的结果一致，断网和旧数据不会误报。

### 阶段 2：任务和进程详情，约 8–12 个工作日

- 关键词、别名、分组；
- 我的任务视觉；
- Rank 详情；
- 只读进程元数据；
- 筛选状态持久化。

完成标准：相同测试数据下，筛选和标签结果与 v1.0.8 一致。

### 阶段 3：历史、统计和迁移，约 10–15 个工作日

- Room 历史；
- 资源/关键词历史；
- 卡时统计；
- 清理和保留；
- .npurb 导入导出；
- 配置版本。

完成标准：黄金历史用例统计一致，导入失败不会污染现有数据。

### 阶段 4：悬浮总览，约 5–8 个工作日

- 权限引导；
- 透明度、拖动、缩放、固定；
- 紧凑/标准；
- 点击/长按详情；
- 触摸穿透模式；
- 旋转和多窗口恢复。

完成标准：能看到下方应用，固定后不误拖，详情与主界面同源。

### 阶段 5：安全进程操作，约 7–12 个工作日

- 预览、确认、一次性操作；
- 身份重校验；
- TERM/KILL 策略；
- 审计；
- 专用测试环境验证。

完成标准：所有拒绝场景可复现，未确认、身份变化和令牌重放均无法执行。

### 阶段 6：加固和发布，约 10–15 个工作日

- 真机矩阵；
- 性能、耗电和数据库压力；
- 混淆、签名、备份排除；
- 隐私说明和权限说明；
- 崩溃恢复；
- 内部发布和回滚方案。

单人完整实现的粗略规模约 50–80 个有效工作日；若只做只读实时 MVP，大约 18–30 个工作日。实际工期最受 VPN/网络、目标机型范围、是否保留结束进程、是否需要远程伴随服务影响。

## 15. 完整复刻验收矩阵

| 功能 | MVP | 完整版 | 验收重点 |
|---|---:|---:|---|
| 多主机实时总览 | 是 | 是 | 与 Windows 分类一致 |
| 过期/最后成功语义 | 是 | 是 | 旧数据不冒充实时 |
| 演示模式 | 是 | 是 | 与真实历史隔离 |
| 关键词/分组/别名 | 可后置 | 是 | 选择来源不混淆 |
| 我的任务视觉 | 可后置 | 是 | 颜色与图案稳定 |
| Rank/进程详情 | 是 | 是 | 主界面与悬浮同源 |
| 历史/卡时 | 否 | 是 | 区间和并集算法一致 |
| 配置版本 | 否 | 是 | 可回滚、无凭据泄露 |
| .npurb 迁移 | 否 | 是 | 散列、结构、事务 |
| 透明悬浮总览 | 否 | 是 | 真透明、固定、详情 |
| 触摸穿透 | 否 | 建议 | 有可靠退出入口 |
| 结束进程 | 否 | 可选 | 完整安全状态机 |
| 自动更新 | 否 | 可选 | 企业分发策略决定 |

## 16. EXE 能否分析，以及是否等效于源码

### 16.1 EXE 可以分析

本地 Agent 或逆向工具通常可以分析：

- PE 文件头、架构、签名和版本资源；
- 导入库、字符串、图标和嵌入资源；
- 启动的子进程和访问的文件；
- 网络监听、日志和运行行为；
- .NET 托管程序集反编译后的近似 C#。

本项目的三个 EXE 都是有分析价值的：

- NPU-Dashboard-v1.0.8.exe：验证启动流程、版本资源和实际交付入口；
- runtime/FloatingOverview.exe：验证 Windows 悬浮窗的真实行为；
- runtime/SecretStore.exe：验证 DPAPI 辅助调用边界。

### 16.2 EXE 与源码不等效

反编译通常会丢失或扭曲：

- 注释、设计意图和原始命名；
- 测试、fixtures 和验收依据；
- 构建脚本、依赖约束和发布流程；
- 优化前的控制流和部分类型信息；
- 未被编译进该二进制的模块；
- 源码目录中的 JavaScript、HTML、CSS 和 Python helper。

本项目尤其不能只交根 EXE，因为根 EXE 主要是启动器，核心业务逻辑位于 code 目录。只分析它，Agent 很可能只能看懂“如何启动”，看不到状态分类、历史统计、任务筛选和资源包实现。

结论：

- 有源码时：源码 + 测试 + 文档是主依据，EXE 只用于行为核对；
- 无源码时：EXE 可以做有限恢复，但成本更高、准确度更低；
- 做 Android 迁移时：二者不等效，源码的价值明显更高；
- 不建议从反编译结果重新推断已经存在于源码中的业务规则。

## 17. 给本地 Agent 的文件清单

### 17.1 必须提供

最好的方式不是“上传”，而是让本地 Agent 对下面的项目路径进行只读分析：

C:\Users\z00937950\Desktop\vllm\NPU-Resource-Dashboard

建议按以下顺序阅读：

1. AGENTS.md
2. docs/agent-handoff/PROJECT_MEMORY.md
3. docs/agent-handoff/CHANGELOG_AGENT.md
4. doc/Android版本复刻开发指南.md
5. 交付说明.md
6. doc/设计说明.html
7. doc/使用说明.html
8. doc/更新与迁移说明.md
9. code/server.js
10. code/lib/*
11. code/public/*
12. code/remote/process_helper.py
13. code/windows/*
14. code/tests/* 和所有脱敏 fixtures
15. code/package.json、锁文件和 version.json

这些文件已经足够让 Agent 理解功能、数据语义和实现边界。

### 17.2 建议额外提供

- Git 提交历史，用于理解功能演进和回归原因；
- v1.0.8 的三个 EXE，仅用于行为和版本核对；
- reference/v1.0.0-code，用于理解旧版行为差异，不作为新实现事实源；
- 一份脱敏后的 npu-smi 真实输出样本；
- 一份完全合成、不含真实用户/路径/主机的 .npurb；
- Android 目标机型、系统版本范围、企业 VPN 类型和分发方式；
- 是否必须保留结束进程、自动更新和系统悬浮权限的产品决策。

### 17.3 不应提供

- state/config.json；
- 任何 passwordEncrypted、密码、私钥、Token 或账户信息；
- data、backups、versions、updates 中的真实运行数据；
- 真实 history.sqlite 及其 WAL/SHM；
- 真实进程审计、Linux 用户、工作目录和生产日志；
- 含真实信息的截图或录屏；
- runtime/node.exe 等与理解业务无关的大型运行时；
- 未脱敏的资源包；
- 任何通过聊天或网络发送时单文件达到或超过 1 MiB 的内容。

如果 Agent 与项目在同一台电脑，直接给本地路径，不要复制或上传。若确实必须经过受限网络传递，先使用工作区中的 Secure-File-Splitter 在本机加密分片，并确保每一片严格小于 1,048,576 字节；接收端还需要相同的校验和重组说明。

## 18. 推荐给本地 Agent 的起始提示词

可以把下面这段作为本地 Android 开发任务的第一条提示：

~~~text
请先只读分析 C:\Users\z00937950\Desktop\vllm\NPU-Resource-Dashboard。
严格按根目录和项目内 AGENTS.md 执行，先完整阅读：
1. docs/agent-handoff/PROJECT_MEMORY.md
2. docs/agent-handoff/CHANGELOG_AGENT.md
3. doc/Android版本复刻开发指南.md
4. 交付说明.md、设计说明和更新迁移说明

目标是在同一工作区创建独立 Android 项目，使用 Kotlin + Jetpack Compose，
先完成“契约冻结和只读实时 MVP”，不要直接移植结束进程功能。

必须优先从 code/lib/parser.js、stats.js、task-preferences.js、
resource-bundle.js 以及 code/tests/fixtures 提取脱敏黄金用例，
让 Kotlin 领域逻辑与 Windows v1.0.8 输出一致。

不得读取、打印、复制或上传真实 state/config.json、密码、DPAPI 密文、
真实历史库或生产日志；不得连接真实 SSH/VPN，除非我明确授权。
任何需要通过网络传递的单文件必须严格小于 1 MiB。

请先输出：
1. 代码事实清单；
2. Android 模块和数据模型方案；
3. Windows 到 Android 的功能对照；
4. 风险和待决策项；
5. 阶段 0 的文件级实施计划。
我确认后再创建工程。
~~~

## 19. 开工前必须确认的产品决策

1. 手机能否通过企业 VPN 直接 SSH 到目标主机？
2. Android 最低系统版本和需要覆盖的厂商机型是什么？
3. 是否允许请求“显示在其他应用上层”权限？
4. 是否需要锁屏后仍以 30 秒级频率采集？
5. 凭据允许保存多久，是否必须生物识别解锁？
6. 第一版是否完全不做结束进程？
7. 是否需要导入 Windows 历史，还是只迁移主机/关键词配置？
8. APK 如何分发和更新：手工安装、企业 MDM、内部应用商店还是其他方式？
9. 是否需要平板、折叠屏或 DeX？
10. 是否允许收集崩溃信息；若允许，脱敏和存储位置是什么？

## 20. 推荐的下一步

最稳妥的实际开工顺序：

1. 在一台测试 Android 手机上验证 VPN 和 SSH 可达性；
2. 从现有 tests/fixtures 建立跨平台 golden 数据；
3. 创建 Android 多模块骨架；
4. 先移植 parser/classifier 并让单测通过；
5. 实现一台测试主机的只读采集；
6. 实现总览、stale 和错误状态；
7. 再逐步加入任务筛选、历史、悬浮窗；
8. 最后单独评审是否需要进程结束功能。

只要第 1 步网络条件成立，当前源码和测试已经足以支撑 Android 版本开发，不需要依赖 EXE 逆向；EXE 只需留作最终行为对照。
