# NPU 资源看板项目记忆

最后更新：2026-11-02（Asia/Shanghai）
当前版本：v1.0.8；独立对照版：v1.0.0；作者：Lucian。

## 第一条规则

严禁向聊天上传或附加单个达到或超过 1 MiB 的文件。大数据库、运行时和图片只在本机处理，必要时读取脱敏摘要和哈希。

## 恢复开发

1. 先读根目录 AGENTS.md 与 CHANGELOG_AGENT.md，再读本文。
2. 工作目录：C:\Users\z00937950\Desktop\vllm\NPU-Resource-Dashboard。
3. 用户将删除桌面 NPU资源看板_交接包_20261024；不得继续依赖该目录，也不得自动恢复外部绝对数据路径。
4. 本地 Git 分支 main；无远端。配置、数据、运行时、EXE、备份与 versions 均不入 Git。
5. 最早版本原始源码保存在 reference/v1.0.0-code，由 Git 跟踪，勿改写。
6. 运行中的后台不会重新载入已修改 JS；更新需正常停止对应实例并重新启动。
7. v1.0.4 进程功能细节与安全边界见 2026-10-24-v1.0.4-processes.md。禁止用真实用户进程测试结束功能。
8. v1.0.5 的跨服务器匹配、alias 与两次明确授权见 2026-10-24-v1.0.5-matching-alias.md。不能向 Agent 输出任何真实凭据。
9. v1.0.6 分组、多归属与历史统计见 2026-10-24-v1.0.6-groups-history.md；先理解“时间并集 / 机时 / 卡时”和归属缺失，勿把重叠词重复累计。
10. v1.0.7 的整组/逐词选择意图、别名优先级、资源包、部分导入和配置版本见 2026-10-24-v1.0.7-alias-resource-bundles.md；改动导入前先读该文档。
11. v1.0.8 的 Windows 原生置顶悬浮窗、真实透明度、固定/解除固定和只读模型见 2026-10-27-v1.0.8-floating-overview.md；不要恢复浏览器 Document PiP，也不要为悬浮窗复制匹配或采集逻辑。

## 当前可运行布局

- 根目录 NPU-Dashboard-v1.0.8.exe：最新启动器，内部版本 1.0.8.0。
- 根目录 NPU-Dashboard-v1.0.0.exe：独立旧版启动器，内部版本 1.0.0.0。
- code/、runtime/、state/、data/：最新版。
- versions/v1.0.0-legacy/original-package/：旧版完整 code/runtime/state/data。
- tools/legacy-entry.js：旧版安装边界检查，再载入原始 v1.0.0 server.js。
- 最新版优先 127.0.0.1:17603，旧版优先 127.0.0.1:17600；已占用则自动选空闲端口。
- 两个启动器的互斥锁、instance.json、令牌、配置和 SQLite 均独立。各自的退出操作只影响自身。
- 不再生成根目录 NPU-Dashboard.exe、v1.0.2 EXE 或重复启动 CMD。退役启动器可在 backups 中恢复。

## 逻辑比较与实际验证

- npu-smi 查询命令、parser/classify、原分类块、schedule、统计 stats.js 和前端 stale 判定与 v1.0.0 一致。
- v1.0.4 将 SSH 传输提取到 lib/ssh.js，在原分类之后补充进程元数据；整个 collector/sampleHost 不再逐字相同。元数据失败不覆盖 NPU 采集成功状态。
- 当前真实两版规则均为 memoryMB=4096、utilization=5、confirmSamples=3，采样间隔一致；配置各自独立，勿用原始 JSON 属性顺序或连接配置差异推断分类不一致。
- 旧代码默认 HBM 1024；用户实际保存的 4096 被原样保留，不改变原始旧代码默认值。
- 新 Store.latest 按采样时间选择最新记录；旧版按插入 ID。这是历史恢复语义差异，非实时分类差异。
- 新版新增保留/归档、迁移、动态主机与设置 UI；v1.0.4 增加路径关键词筛选、归属元数据与受控 NPU PID 结束。
- 两版确认计数不共享，启动初期可能有待确认差异；真实任务变化和不同采样时刻也可能暂时不同。
- 2026-10-24 已实际连续运行三轮；4 台均成功，检查时两版空闲数同为 0、10、0、6，记录年龄 0–1 秒，无写入错误。该状态随任务变化。
- v1.0.8 自动测试 Node 68/68；三个 Edge CDP 流程覆盖设置/资源包、进程安全、四主机分组、原生悬浮启动握手与只读模型、别名/跨组标签、历史/统计/CSV 与窄屏；原生 helper 自检确认 Win32 分层透明样式、固定/解除固定命中，以及 Phy/状态/NPU/Chip 悬停标题。rank 提示正文由公共模型生成，最多显示 8 个当前进程的规则归属、PID、Linux 用户、命中词和工作目录；独立 ToolTip 不随主窗低透明度一起变淡。2026-10-28 部署后的真实 DTO 为 4 台、64 个 rank，其中 42 个有提示正文；检查无密码/密文/token 字段，`/api/floating/open` 已恢复 1 个 helper。隔离 EXE 双启动演示测试通过。截图全部小于 1,000,000 字节。本机当前只有 Windows 商店 Python 占位符，本轮 7 项 Python mock 测试未能执行；v1.0.7 时为 7/7。
- v1.0.4 时 139/140 当前 SSH 账号无法读取其他进程 cwd。v1.0.5 根据用户先后明确授权，开启只读 sudo 与已保存 SSH 口令验证，现已实际读到四台完整进程目录；只读补查来源的目标禁用结束，绝不对 signal 提权。
- 140 附件的 NPU6/Chip0 对应 Phy12、PID3050501，含关键词的目录应命中；已加入离线回归。最终核对时该 PID 已不在实时 NPU 表，不能沿用旧路径给后来同卡进程贴归属。
- 结束功能仅在模拟 SSH 中结束自己创建的临时进程；没有对生产任务发送 TERM/KILL。生产 pidfd 探测仅对辅助进程自身发送信号 0。
- 本次用户明确要求双版本同时运行，已在其原有真实配置上启动两版。Agent 不手动查看账户或密码，运行状态工具只输出脱敏结果。

## 设置 UI

侧栏只有“连接与设置”。右侧四个标签：采集与判定、服务器连接、数据保存、历史导入与更新。
只有一个保存按钮，保存所有标签更改。切换标签保留草稿；校验失败自动打开错误字段所在标签。
旧版导入和离线更新在第四个标签，无重复侧栏入口。

总览顶部“我的任务 / 分组筛选”最多 100 个路径关键词、24 组；整组/部分/跨组多选，显示独立 PID、涉及单元及进程显存。selectedKeywords 是实际筛选；activeKeyword 仅兼容单词快捷选择和 alias 编辑，快捷下拉会替换多选。
卡片 hover/详情显示 Linux 用户和工作目录。服务器“进程与归属”和卡片“管理此卡进程”分别操作整机/单卡 NPU PID。
默认 TERM，可显式选 KILL；先预览、输入确认，再经一次性令牌与 pidfd 身份复核。不是全部系统进程或任务树操作。
不要将 root、路径关键词匹配或卡级 AICore 指标误称为实际人员身份或进程级利用率。
关键词自动保存，与设置页草稿分开；资源包/可读 JSON 均不包含密码明文或密文。
v1.0.5 processView.aliases 按关键词保存可选别名，默认显示关键词；最多 10 个 Unicode 码点，超长保留前后 4 位、中间 **。实际搜索始终使用原关键词。
v1.0.6 processView 增加 groups 与 selectedKeywords；单词优先自身 alias，多词折叠组名/组 alias；同卡跨组最多两个彩色标签、更多 +N，hover 完整。分组只是规则，不能证明自然人归属。
v1.0.7 processView 增加 selectedGroups、selectedIndividualKeywords 与 showAliases。别名默认开：显式整组用组别名/组名，逐词用该卡命中词的别名/关键词；关闭别名仅显示原名。同组多词按编辑器从上到下（选择器从左到右）取第一项，跨组按组顺序。删除已选组转成逐词选择，不改变实际筛选集合。
v1.0.8 在“集群概览”图例右侧增加“打开悬浮窗”。网页通过本地 `/api/floating/open` 启动 `runtime/FloatingOverview.exe`；它是无边框、TopMost 的 Windows 分层窗口，35%–100% 不透明度会真实透出其他软件。标题栏“固定”锁定当前位置和大小，再点“解除固定”恢复拖动与边缘缩放；透明度、标准/精简、主界面、关闭与 rank 悬停不受固定影响。鼠标在 rank 上停留约 350 ms 后显示独立清晰提示层，内容与主页面卡片悬停共用 `process-view-model.js`：Phy、状态、NPU/Chip、规则归属、PID、Linux 用户、命中词和工作目录。`lib/floating-view.js` 同时复用该模型生成 `/api/floating/status`，所以分组、别名、标签顺序、归属未知、过期判定与 onlyMatched 同口径，不发第二次 SSH 或手动采集。该鉴权回环 DTO 会携带提示所需的当前 cwd，但不含密码、密文、令牌或操作接口，也不持久化；窗口偏好只存 `state/floating-window.json`，不含凭据。悬浮窗不提供进程结束或设置变更。
历史页分“资源统计 / 关键词统计”，共用时间和机器筛选，后者共用全局关键词勾选。分组编辑不改原始历史；改变筛选或数据源后需重新查询。
关键词历史由只读 SQLite worker 计算：host+card+时间并集卡时、跨机时间并集全局时长、各机独立时长、机器偏好/24 小时矩阵/按天/连续记录。不能把关键词/组统计相加；缺 cwd 和断采不补认。采样最多延续 1.5 自身间隔。
当前历史仅活动库、单次 31 天/50 万样本/10 万变化段，超限报错不静默截断；最近 100 段只限制展示，完整汇总仍包括所有样本。CSV 包含筛选、时间和指标，防公式前缀。
归属不完整的服务器不会被“只看匹配或归属未确认”筛选隐藏；总数仅是已确认匹配，不将权限不足计为不属于用户。
授权只读补查开关在“采集与判定”。口令验证只对 inspect 使用，密码不进入远端命令；Python 脚本由 -c 提供，避免缓存 sudo 未消费 stdin 时口令被当作 Python 源码。
state/readonly-auth-blocked.json 仅存凭据绑定哈希。一次验证失败后跨重启阻断；用户重新填写保存凭据后产生新绑定才可重试。损坏状态文件按禁用处理，不自动删除解除锁定。

数据保存页资源包四类为 settings、hosts、keywords、history，默认全选，活动历史用 SQLite 一致性快照且不含过期归档。`.npurb` 先在本机暂存并校验产品/schema、长度、SHA-256、JSON 与 SQLite 完整性，再由用户选择类别；资源包绝不带 DPAPI 密文。连接 ID/地址/用户名/端口完全相同时才沿用目标本机现有密码。
迁移页固定顺序：拖入资源包、自动/手工历史安装、历史配置、后续版本。两种来源都支持部分导入；历史按记录去重。历史已导入过时不重复写入，但同次选择的配置仍重新生效。只有受控的同账户旧安装迁移可原样复制密文。
state/config-versions 最多保留 80 份本地 SHA-256 快照；首次基线、配置导入前后和切换前自动留存。API 只返回 publicConfig 脱敏视图。切换恢复设置、服务器、关键词和本机快照密文，但必须固定保留当前 dataDir 和历史数据。

## 历史迁移和备份

- v1.0.8 升级前备份：backups/release-v1.0.8-20261027，内含 v1.0.7 EXE、source-v1.0.7.zip、state/data。配置和历史未迁移也未改写；原生悬浮偏好写入 `state/floating-window.json`，不进入业务配置、资源包或配置历史。
- v1.0.2 迁移后新库 13,462 条；后续真实采集继续增加。
- v1.0.3 准备旧版时用 SQLite VACUUM INTO 一致性快照，包含已提交 WAL；快照 10,970 条。
- 本轮新库迁移只延续当前 data，未用旧库覆盖。
- v1.0.7 升级前备份：backups/release-v1.0.7-20261024，内含 v1.0.6 EXE、source-v1.0.6.zip、state/data。升级只归一化选择意图与 showAliases 默认值；连接、DPAPI 密文、历史位置、分组、关键词和只读授权经脚本确认保持。
- v1.0.6 升级前备份：backups/release-v1.0.6-20261024，内含 v1.0.5 EXE、source-v1.0.5.zip、state/data。新增 groups、选择集合与 SQLite 索引；连接、密文、旧 alias、历史位置及只读授权均保留。
- v1.0.5 升级前备份：backups/release-v1.0.5-20261024，内含 v1.0.4 EXE、source-v1.0.4.zip、state/data 与口令补查授权前配置。连接、密文、关键词和历史位置均保持，不曾回显凭据。
- v1.0.4 升级前备份：backups/release-v1.0.4-20261024-123825，内含 v1.0.3 EXE、source-v1.0.3.zip 和 state/data。
- v1.0.3 备份：backups/release-v1.0.3-20261024-114114，内含退役启动器与当时 state/data。
- 旧版隔离前备份：backups/legacy-isolation-2026-10-24T03-35-35-385Z。
- tools/prepare-legacy.js 仅在关闭对照版后手工用于重建；不得对运行中的目标覆盖。
- tools/organize-versions.ps1 已改为只读完整性检查，不再扫描并复制桌面旧目录。

## 开发验证

由于 Windows 普通执行器仍可能返回 CreateProcessWithLogonW 1385，本轮受控本机执行正常。遇到 1385 不得谎报通过，可按工具要求使用审批执行。

从项目根目录运行：

```powershell
.\runtime\node.exe --test .\code\tests\*.test.js
.\runtime\node.exe .\code\tests\browser-cdp-smoke.js
.\runtime\node.exe .\code\tests\browser-process-smoke.js
.\runtime\node.exe .\code\tests\browser-task-groups-smoke.js
.\runtime\node.exe .\code\tests\launcher-smoke.js
.\runtime\node.exe .\tools\audit-versions.js
.\runtime\node.exe .\tools\check-running-versions.js
.\runtime\node.exe .\tools\check-process-matching.js
.\runtime\node.exe .\tools\check-keyword-history.js
```

前 5 项使用临时目录与合成数据，不用真实凭据。后 4 项只显示脱敏规则/状态；匹配诊断在授权只读补查启用、目录仍被拒绝时额外做免密只读诊断，不发 TERM/KILL，不显示原始错误。关键词历史诊断只查询本机活动数据库，不发 SSH。
Python 测试：使用本机 Python 加 -B 执行 code/tests/process-helper.test.py；Windows pidfd 使用 mock，不代表已执行 Linux 内核结束测试。
浏览器进程测试仅结束自建临时子进程，finally 清理全部临时服务/文件。远端辅助脚本使用 python3 -B -S，不留安装文件。
程序截图只写本地 doc/qa-v1.0.8，单张限制低于 1,000,000 字节；不要上传真实配置截图。
构建先正常停止最新版；旧版仍运行时使用 code/windows/build.ps1 -SkipLegacy，不覆盖锁定的旧 EXE。旧版完整安装需已存在。

## 2026-11-02：Android 完整复刻设计基线

- 新增 doc/Android版本复刻开发指南.md，作为 Windows v1.0.8 向 Android 迁移的统一设计、实施和本地 Agent 交接依据。
- 迁移结论：不能把 EXE 直接转换为 APK；应以 code 源码、测试和文档为事实源，使用 Kotlin + Jetpack Compose 重写平台层，并用脱敏 golden fixtures 校验领域语义。
- 首选架构：手机在企业 VPN 可达的前提下直接 SSH；若不可达，另建具备 TLS、认证、授权和审计的安全伴随服务，严禁直接暴露当前 127.0.0.1 API。
- Android 关键约束：30 秒级采集使用用户主动启动的前台服务；Room 保存历史；Android Keystore 保存凭据；系统悬浮层用点击/长按替代触屏不存在的 hover。
- 实施顺序：契约冻结与网络可达性验证 → 只读实时 MVP → 任务/详情 → 历史/迁移 → 悬浮总览 → 可选的安全进程操作。
- EXE 仅用于核对交付行为。根 EXE 主要是启动器，业务实现仍以 code/ 为准；不得将真实 state/data、密码、DPAPI 密文或生产日志交给 Agent。

