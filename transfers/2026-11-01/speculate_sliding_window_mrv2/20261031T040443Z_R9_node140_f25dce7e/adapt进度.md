# Graph任务进度

<!-- NODE101_CURRENT_BEGIN -->
更新时间：2026-10-31T14:56:27.265353+00:00（UTC）  
主机：**node-25-139**；本轮唯一控制者，设备与CPU验证均已结束。  
当前状态：**受限Graph基础版已验证，完成交接后等待用户提供最终PR组合。**  
当前动作：保存C321公开生产代码、C322最后服务资格及C319最后Target48/reader闭合；不自动派发新模型。  
设备：**本任务当前无模型、worker、checker、后台写入者或活动租约**；14:45:59 UTC释放核查全16卡无进程。15:06 UTC新采样出现未归属本任务的16卡context（约19–20GB/卡，本容器/proc不可见，具体归属未知）；发生在本任务收尾后，未操作对方进程，本轮无需再占卡。  
候选：公开C321 `f91e41be39128621188b77e678c0f6ed8b006aa9`；最后producer/checker C322 `75c21db2b6801e9edfed22ff34cd7d3d8656abf9`；两者生产子树同为`73e1efe35189967d284592eca31361b2b6a4b3e9`。GLM最新数值/DSpark最新性能C319 `ed88a761e1fcfe1198701aa68b9e5cf9265c1cee`；DFlash2性能C313保留原身份。vLLM固定`544f182d9f0c9bfe8bd7645525951d5e3692a542`。  
截止：原T0 **2026-10-31 12:04:43.176029 +08:00**；收尾 **11月1日06:34:43.176029 +08:00**；硬截止 **11月1日08:04:43.176029 +08:00**。本轮提前完成设备工作，不重计或延长。

整体管理进度：**96/100，可信度中；不是验收通过率。** 原权重100不变，本次只将“最终组合必要验证及真实可执行保护”计入最终交付1点（3→4），其余新底座复验不重复计分。  
交付状态：**限定范围基础版可用于审阅与显式实验入口；完整原目标NOT_READY，正式发布/public Gate未批准。**

完整范围剩余重点：①指定SWA checkpoint、Full8多请求/DP2及Eagle四请求等原FAIL/接口限制仍保护；②自然轨迹/业务质量及推荐配置需按既有范围审查；③用户提供最终PR版本后再做最小组合/CI与维护者接收。当前没有需要重问的已决合同。

下一项可验收结果：用户提供最终PR commit/pin后的组合差异与必要回归；收到具体差异后估算，不自动续跑旧队列。公开[独立Graph审阅分支](https://github.com/LucianWQZ/vllm-ascend/tree/review/mrv2-draft-window-graph-dflash2-20261031)已正常快进C321，非Graph交付分支仍017，#20288未改。
<!-- NODE101_CURRENT_END -->

## 阶段总览

贡献均为**总体百分点**；已完成历史投入无可靠统一人工工时，不按会话时长推算。Host、设备数值、普通服务、工程证据、性能、质量和发布分别裁决。

|阶段|状态|已计贡献/权重|当前剩余重点|剩余时间估计|所需资源|
|---|---|---:|---|---|---|
|公共基础与policy|限定公共合同已闭合|10/10|仅未来真实共享diff触发回归|本轮0|无|
|阶段一GLM DSpark|新017/544数值、全特性服务、reader、四档三臂齐|65/65|质量/推荐配置与最终集成审阅，不追正加测|本轮设备0；外部等待未知|当前无需卡|
|阶段二DFlash/DFlash2及约定SWA|GLM与D2限定闭合；Full8单请求受限可用|11/12|原指定SWA与Full8更广形状仍有FAIL/接口缺口|新原因/合同明确后估算|不自动占卡|
|阶段三Eagle3及policy|新544有限first/AR、普通服务及reader闭合|6/8|四请求及未验长度/特性保护|待准确接口/具体修复后估算|不自动派发|
|最终交付与集成审阅|公开C321、17DCO、实际恢复与必要组合验证完成|4/5|用户最终PR组合、相应CI及维护者接收|收到真实diff后估算|CPU；必要设备另定|
|**合计**||**96/100**|本轮基础版交付；原完整范围保留续作|||

## 公共基础与policy

### 已完成

已完成Window读取视图、Full写入/绝对positions/slot、Target隔离、canonical表和既定policy的限定实现及回归，对总体已计**10个百分点**。

|事项|适用候选与范围|证据入口|
|---|---|---|
|窗口与Full写分离，MTP/V4强制OFF等原合同|各原方法和provider；无Graph静默fallback|[总报告](adapt_任务总报告.md)、[人工决定](../manual_review/adapt_人工后续核查.md)|
|所有权、实际绑定与完成边保护|新017/544受改接口已定向验证；直接operand/readset仍未观察|[Source影响复用](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/orchestration/node139_C318_resume/C321_production_impact_reuse01.json)|

### 待完成

本轮公共目标无具名待办；未来共享行为变化按实际diff复验，CPU/设备时间待diff确认，本阶段已计满，不重复加分。

|事项|下一步/完成判据|资源与用时|可增加总体贡献|
|---|---|---|---|
|未来共享修改|只验证实际受改policy/读写/owner，不重跑旧全矩阵|收到diff后估算|0|

## 阶段一：GLM DSpark完整Graph路线

### 已完成

已完成可比前态数值/Full/ABA/Target、TP16全特性普通服务、正常reader限定工程证据及最终四档三臂性能，对总体已计**65个百分点**。

|事项|适用候选与范围|证据入口|
|---|---|---|
|新017/544关键数值及Target48|C302，16rank×原0/10/2；旧C147/C158按未变属性复用，非全场景重验|[总报告](adapt_任务总报告.md)|
|实际TP16共同开启与正常context0|C318/139，6预热＋6功能；Async、chunked/mixed、真实prefix hit、适用SP/legacy DSA-CP、FlashComm配置/Source及Target/Draft Graph。独立FC kernel时间线未测|[普通服务](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/raw/C318_R9_GLM_DSpark_TP16_required_features_G_ON_context0_01_node139/http-artifact-joint.json)、[reader](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/orchestration/node139_C318_resume/C318_DSpark_normal_reader_source_api_applicability01.json)|
|最终16K/32K/64K/128K三臂12格|C319/139，相同Phy0–15/K8Q8/W1024/n4c1/out2000；三臂均真实结束，48正式请求/96000输出，预热排除|[完整表与计数](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/reanalysis/DSpark_node139_C319_initial12/summary.json)|

### 待完成

本轮DSpark工程与测量已完成；没有安全低成本优化依据，不新增设备工作。业务质量、配置推荐和最终接收不冒充已通过，本阶段不再加分。

|事项|状态/下一步|完成判据|资源/用时|可增加总体贡献|
|---|---|---|---|---|
|推荐配置及质量审阅|额外Window使TPS+28.43%～141.52%；同窗Graph比普通eager低9.31%～11.08%，保留原因边界及自然轨迹差异|用户/维护者据实际负载讨论取舍；不要求全正|现有数据；外部等待未知|0|

## 阶段二：DFlash、DFlash2及约定SWA

### 已完成

GLM DFlash新544调用、必需特性/零提议及限定reader；DFlash2真实Graph与代表性能；Full8精确单请求入口已闭合，对总体已计**11个百分点**。新底座补证关闭原待验证状态，不重复增加方法积分。

|事项|适用候选与范围|证据入口|
|---|---|---|
|GLM DFlash真实普通Graph与K0|C318/139 TP16/K15Q16/W1024，12请求、每rank67次context-only；实际group0五Full层，prefix/mixed/Async/CP等共同开启|[reader最终闭合](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/orchestration/node139_C318_resume/C319_GLM_DFlash_normal_reader_closed_scope01.json)|
|GLM严格数值/Full/Target|C319 OFF/ON各16rank×7/10/11，独立canonical，原容差；48对Target联合通过，非完整14或新ABA矩阵|[Target48](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/orchestration/node139_C318_resume/GLM_DFlash_numeric_subsetC319_prepare/OFF-ON-Target48-joint.json)|
|DFlash2真实Graph、普通服务及数值|C306/C313，Qwen3.8配对TP2/K7Q8，5层原生P2048、OFF保留原生，ON额外W1024；forward/conv/selector/walk/prob缓存/上下文捕获；CPU控制在图外|[总报告与普通命令](adapt_任务总报告.md)|
|DFlash2两档三臂六格|C313/140，实际16436/65588、n4c1/out512、普通E_ON、冷prefix；各格一次，无稳定性/质量批准|[六格](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/reanalysis/DFlash2_sixcell_performance/summary.json)|
|Full8新精确请求保护下普通资格|C322/139 TP4DP1/K7Q8/W32768，仅33025→64、actual1/padded1，两次顺序请求。producer0/API0；原outer2解析失败保留，只读关联+Source服务checker通过；各rank34代绑定，非硬件执行计数|[服务派生结果](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/raw/C322_R9_Qwen36_Full8_TP4_single33025_out64_HTTP_G_ON_02_node139/derived-qualification-readonly.json)、[reader](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/orchestration/node139_C318_resume/Full8_C322_single_guard_prepared/C322_normal_reader_source_api_scope01.json)|
|Full8独立计算与Target复用|C311/544单样本4rank、8readers/16KV及80映射Target组件；C321只有准入变化，不retag成C322新数值|[原严格结果](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/reanalysis/C311_single544_readonly01/single544-joint-recheck.json)、[影响审阅](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/orchestration/node139_C318_resume/C321_production_impact_reuse01.json)|

### 待完成

原指定SWA与Full8多请求/DP2尚未闭环，仍按代码保护；本轮不承接底层专项。CPU/设备时间须有准确接口或具体新原因后估算，外部等待未知。全部后续项关闭、其它不变时总体可由**96%到97%**，共享本阶段最后1点，不重复计算。

|事项|状态/下一步|完成判据|资源/预计用时|可增加总体贡献|
|---|---|---|---|---|
|指定SWA DFlash checkpoint|正确性/API归属待确认，额外W与Graph OFF/ON均明确拒绝；不因性能负向禁用所有SWA|准确合法调用依据或本任务局部修复，再验证原反例|当前不占卡；有新依据后估算|共享剩余1点|
|Full8 active≥2/DP2及未验形状|原有效输出/KV FAIL保留；实际入口拒绝，旧≤3声明失效|具名修复/支持决定及受影响验证，非反复原生探针|当前不占卡；原因明确后估算|同一余额|
|DFlash2无SWA/混合真实模型|检测与provider适用边界有Host覆盖，无兼容真实本地配对设备资格，未下载新模型|后续有明确配对和需求时补最小资格|非本轮新增任务；未知|不重复加分|

## 阶段三：Eagle3及policy

### 已完成

已完成新544有限first/AR、数值/Full/Target、普通服务和reader工程证据，对总体已计**6个百分点**；只开放实际有限配置。

|事项|适用候选与范围|证据入口|
|---|---|---|
|新544严格first/AR及Target|C303，TP4DP1/K3W1024，257/2051各firstQ4＋AR1/AR2；24consumer，原容差|[总报告](adapt_任务总报告.md)|
|普通资格、终端first-only与保护|C315两请求out32、单请求1/1；初始2次eager-first及后续98个Host Graph stage按实报告，非dynamic-K/直接device计数；其它长度/形状/特性拒绝|[只读服务与reader](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/runs/20261031T040443Z_R9_node140_f25dce7e/reanalysis/C315_Eagle_HTTP_checker01/readonly-result.json)|

### 待完成

四请求原FAIL及更广形状保留后续；准确API约束未确认前不重复同输入探针。CPU/设备时间待新依据，外部等待未知；全部关闭、其它不变时总体**96%到98%**，共享本阶段剩余2点。

|事项|状态/下一步|完成判据|资源/预计用时|可增加总体贡献|
|---|---|---|---|---|
|四请求与未验长度/特性|当前明确拒绝；原生调用重复差异不等于官方合法模型路径已证明有错|准确合同、参考一致性或本任务具体修复后验证反例|当前不占卡；待新依据估算|共享剩余2点|

## 最终交付：组合、集成与审阅

### 已完成

固定017/544之上的公开C321、实际受改组合验证、可执行保护、性能表及源码恢复链已完成，对总体已计**4个百分点**；本次最终组合验证关闭1点，正式接收不提前计分。

|事项|适用候选与范围|证据入口|
|---|---|---|
|统一公开代码与DCO|C321/tree21cd0bff，17条作者匹配DCO；相对017共54路径，无私有工具/日志/模型/环境/native二进制|[独立审阅分支](https://github.com/LucianWQZ/vllm-ascend/tree/review/mrv2-draft-window-graph-dflash2-20261031)|
|前置基线及实际源码恢复|PR017→C320→C321 bundle链，独立bare实际恢复完整tree/prod/csrc/fsck；不等于用户接收/设备测试|[总报告源码交接](adapt_任务总报告.md)|
|必要组合资格及当前边界|DSpark/GLM DFlash/D2与有限Full8/Eagle按各原producer成立；C321未变属性经有范围diff复用|[最终恢复入口](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/reports/RESUME.md)|

### 待完成

等待用户提供最终PR组合与后续合并指令；不自动改PR工作区/非Graph分支/#20288，也不批准发布。收到实际diff后估算CPU与必要设备，不机械重跑。此项关闭且其他不变时总体**96%到97%**。

|事项|状态/下一步|完成判据|资源/预计用时|可增加总体贡献|
|---|---|---|---|---|
|最终PR版本、组合回归与维护者接收|固定当前C321成果，按未来真实diff最小合并；统一Graph远端CI未宣称通过，历史KVPoolWorker mypy及跳过job需最终核对|用户指定组合、相关检查/维护者审查；发布另行批准|外部等待未知；CPU/卡预算待diff|最后1点|

## 最近3条重要变化

- 14:41 UTC：GLM DFlash C319 OFF/ON Target48全部通过，有限normal reader工程范围闭合。
- 14:33 UTC：Full8 C322两次普通请求成功，原outer2工具错误由同原件只读修正；精确请求保护及reader闭合，原FAIL不改写。
- 12:41 UTC：DSpark最终四档三臂12格齐；真实正负收益均保留，不追正加测。

## 固定入口

- [总体行为日志](adapt_progress.log) / [实时入口](adapt_live.log) / [运行索引](adapt_日志入口.json)
- [任务总报告（完整性能、命令与历史证据）](adapt_任务总报告.md)
- [人工决定与限制](../manual_review/adapt_人工后续核查.md)
- [当前恢复入口](/mnt/share/z00937950/project/speculate_sliding_window_mrv2/dev/adapt/reports/RESUME.md)
