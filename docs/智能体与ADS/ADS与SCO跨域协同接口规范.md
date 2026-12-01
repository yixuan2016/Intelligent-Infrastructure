# ADS与SCO跨域协同接口规范

## 设计目标与边界

本文件明确ADS跨域智能治理与SCO算力联邦之间的任务交接、授权、资源申请、租约、执行回执和恢复关系。

ADS负责共同语义、跨域身份信任、能力发现、策略协调、任务协调和生态治理。SCO负责算力任务合同、跨站资源协调、资源计量和站点间任务接续。本地站点及Resource Authority保留设备发现、资源准入、租约签发、Fencing、执行和恢复的最终权威。

ADS不是SCO的资源调度器；SCO不是ADS的业务授权中心；资源目录不构成资源承诺；中心协调成功不代表本地资源已准入。

## 端到端交接关系

~~~mermaid
sequenceDiagram
  participant A as ADS
  participant D as 领域端口/业务Owner
  participant S as SCO
  participant L as 本地LCP/Resource Authority
  participant W as Worker/执行环境
  A->>D: 语义对齐、业务任务与用途约束
  D-->>A: 业务任务引用、允许的计算需求
  A->>S: 提交受约束的ComputeTask/TaskContract
  S->>S: 检查合同完整性与跨站策略
  S->>L: 查询能力、容量与本地准入
  L-->>S: 能力/容量/报价/拒绝
  S->>L: 请求预留与资源租约
  L-->>S: ResourceLease或拒绝回执
  S-->>A: 资源状态与执行计划回执
  S->>W: 在租约约束下启动执行
  W-->>S: 执行回执、计量和证据
  S-->>A: 结果引用、资源回执与状态
  A-->>D: 业务结果与证据引用
  D-->>A: 业务验收或退回
~~~

图中ADS向SCO提交的任务必须已经具备业务目的、主体、代表关系、数据用途约束和验收目标。若业务Owner尚未确认目标和数据用途，SCO只能返回需求不完整或等待状态，不得自行推定用途。

## 接口操作类别

接口操作采用逻辑契约，不在本文件冻结REST路径、RPC框架或消息主题。

| 操作 | 发起方 | 目标方 | 目的 |
|---|---|---|---|
| SubmitComputeIntent | ADS/领域端口 | SCO | 提交经业务约束的计算意图 |
| ValidateComputeContract | SCO | ADS/领域端口/策略服务 | 核验主体、用途、本体、数据位置和验收约束 |
| DiscoverCapacity | SCO | 区域/本地资源目录 | 查询能力、容量和约束 |
| RequestReservation | SCO | 本地Resource Authority | 请求资源预留 |
| IssueResourceLease | 本地Resource Authority | SCO | 签发或拒绝资源租约 |
| ActivateLease | SCO | 本地LCP | 在租约条件下激活资源 |
| SubmitExecution | SCO | 本地Worker/运行时 | 提交执行任务 |
| ReportExecution | Worker/LCP | SCO | 返回执行状态、计量和证据引用 |
| ReleaseLease | SCO/本地执行 | Resource Authority | 请求释放资源 |
| ReconcileComputeState | ADS/SCO/站点 | 各权威源 | 对账任务、租约、执行和回执 |
| FailoverRequest | SCO | 目标站点/本地Authority | 请求跨站接续，不直接取得写权 |
| ReportComputeOutcome | SCO | ADS/领域端口 | 回传结果、资源回执和证据引用 |

## ComputeTask/TaskContract最小内容

至少包括：

- TaskContract ID、业务任务ID和Correlation ID；
- Principal、Actor、Agent及RepresentationRelation；
- 业务目的、完成条件和验收主体；
- 领域Owner与业务权威系统引用；
- 输入数据产品、版本、来源节点和EvidenceRef；
- DataUseGrant/UsageContract及其有效期；
- 本体、Schema、映射和能力版本；
- 模型/算法/容器/Worker制品版本及完整性摘要；
- CPU/GPU/NPU、显存、内存、存储、网络和加速器需求；
- 数据位置、允许处理地域、复制和出站限制；
- 时限、优先级、预算、服务质量目标和可中断性；
- 隔离级别、可信执行要求和风险策略；
- ResourceLease要求、站点约束和故障恢复策略；
- 结果格式、EvidenceBundle要求和输出披露策略；
- 取消、超时、补偿、失败和结果未知处理规则。

数据访问授权和算力资源租约分别签发。拥有计算资源不意味着拥有输入数据；拥有数据访问权不意味着目标站点必须接受任务。

## 资源状态与回执

SCO必须分别记录能力声明、容量快照、报价、预留、ResourceLease、Lease Activation、Execution、Metering、Release和Settlement。

资源拒绝、容量不足、报价过期、租约到期、站点失联、Fencing失败、执行失败和计量不一致必须使用不同的状态与原因。不能把所有异常统一成“调度失败”。

ResourceLease必须由本地Resource Authority签发，包含资源范围、站点、故障域、有效期、Epoch/Fencing Token、工作负载、用途、预算和释放条件。SCO只保存引用和协调状态，不能伪造或代签本地租约。

## 跨域策略检查

SCO启动执行前必须同时满足：

- ADS/领域端口提供有效的业务目的和任务约束；
- Principal、Actor和Agent身份有效；
- 代表关系覆盖本次计算任务；
- 数据Owner授权计算用途、处理位置和结果披露范围；
- 模型、算法和工具许可允许该用途；
- 本地站点Resource Authority批准资源使用；
- 本地PEP确认当前策略、租约和Fencing状态；
- 预算、服务质量和风险条件满足；
- 证据与计量采集已配置。

任何一项缺失或未知，返回DENY或HOLD，不允许通过重新路由到另一个站点绕过拒绝。换站点需要重新执行数据用途、地域、许可和资源准入检查。

## 结果回传与业务验收

SCO回传的是计算执行结果、资源状态、计量、证据引用和技术异常。业务端口根据业务目标和验收标准判断结果是否可用、是否需要补充或拒绝。

SCO的Execution Succeeded不等于业务任务完成；ADS收到SCO回执不等于业务验收；模型输出不自动成为正式业务事实。

结果披露前由数据Owner和目标业务端口再次检查接收人、用途、字段、敏感等级和合同范围。只回传最小必要结果或受控引用。

## 故障与恢复

- 容量变化：重新发现并重新报价，不覆盖已签租约。
- 资源Owner拒绝：返回明确原因，ADS/业务端口重新规划或终止。
- 租约过期：停止新执行；旧Worker写入必须被Fencing拒绝。
- 站点网络分区：按本地安全策略降级；不允许双站同时拥有同一资源的有效写权。
- Witness不可用：暂停需要新仲裁的高风险切换。
- 执行结果未知：按原Operation ID查询，不重复创建外部副作用。
- 数据授权撤销：停止新读取和派生，处理在途任务与输出披露。
- 结果回传失败：保留本地证据与待发送Outbox，恢复后幂等补传。
- 计量冲突：冻结结算争议项，保留原始计量和校准证据。

## 版本与兼容

接口契约、任务Schema、资源Profile、策略版本和Worker制品分别版本化。能力兼容不等于策略兼容；本体兼容不等于模型许可兼容。跨站互操作需要冻结双方契约解释和独立测试记录。

## 验收要求

- ADS不能越过站点本地Resource Authority。
- SCO不能替代业务Owner签发业务事实或验收。
- 数据用途授权与资源租约相互独立。
- 报价、预留、租约、激活、执行和释放分别有证据。
- 旧Fencing Token在真实作用点被拒绝。
- 站点拒绝不能通过重路由绕过。
- 结果披露有独立用途和接收方检查。
- 结果未知、撤权、网络分区和计量冲突均可恢复和对账。

## 待确认事项

正式接口传输方式、字段Schema、状态码、签名方式、容量与报价有效期、资源SLO、站点准入组织、故障切换审批和结算规则仍需ADS、SCO、站点Owner、数据Owner及业务Owner联合评审。
