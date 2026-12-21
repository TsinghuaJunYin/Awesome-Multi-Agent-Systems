[返回论文目录](../README.md)

# 研究地图

以协调机制和验证目标组织文献。多个角色名称不自动构成有效协作，更多资源也不能直接证明组织结构更好。

| 研究轴 | 问题 | 代表路线 | 比较重点 |
| --- | --- | --- | --- |
| 结构与编排 | 静态SOP/会话接口、离线提示/文法/图搜索、执行中路由 | MetaGPT、AutoGen、Puppeteer、MASS、Grammar、GTD | 先固定模块能力和优化费用，避免把搜索预算算成免费。 |
| 消息与错误传播 | 定向消息/意图、边缘澄清 | BusMA、AgentAsk | 谁能发什么信息、错误能否在下一节点前修复。 |
| 潜空间通信 | 训练适配器的hidden vs免训练同骨干KV | Interlat、LatentMAS | 异构兼容、权重访问、表示容量和任务正确性分开。 |
| 异步执行 | 按推理步骤流水化下游 | StreamMA | 消息时间、完整时间和推算serial分母明确。 |
| 共享记忆与状态 | 跨角色经验池 vs轨迹选择性记忆 | INMS、GMR | 跨agent经验与额外检索上下文的独立贡献。 |
| 协作训练 | 数据合成、验证收益筛选与DPO | DITS | 训练数据高回报不必然意味着更新最有用。 |
| 验证与韧性 | 交叉反思、超时与角色failover | MA-Mesh | 任务层故障与控制层故障分开。 |
| 共识与群体行为 | 社会模拟、说服传播、全局一致 | Generative Agents、Seed Alignment、Local/Global | 行为可信、合作率、一致与真值准确互不替代。 |
| 评测边界 | 隐私约束、分布式排序、强单agent对照 | PAC-Bench、MAS-Bench | 固定模型、token/工具/信息和训练预算。 |
| 模型池与图的联合组织 | 选查询相关的角色内混合、角色间图或声明式实现 | HieraMAS / MAS-Architect / AgentConductor | 编排器与执行器分列，候选池/样本/执行反馈另计。 |
| 共享底座与状态隔离 | 记忆证据、引用排序、并发版本的一致性 | EvoCF / ScaleMAS / Concurrency Position | 记忆正确、检索相关、事务一致是三个不同条件。 |
| 协作后训练 | TD集中critic、fresh rollout信赖域、共享参数角色奖励 | CoLLM / TeamTR / DECOR | 训练是否见全局状态、额外judge、每队总预算。 |
| 同质团队与公共信息 | 同模型也能因角色/任务条件得到不同动作 | Theory of Scene / Zero-cost Cooperation | 无通信不等无公共先验；能力强不保证愿意分享。 |
| 结构安全与博弈 | 安全责任分片、传播异常、互惠与不可排他收益 | Architecture &amp; Security / BPD / Communication Games | 正常成功、安全拒绝、协作收益与个体激励同时评价。 |
| 协作证据与边界 | 事实是否披露、专家意见能否保留、陌生伙伴是否兼容 | HiddenBench、Expertise Gap、ZSC/CFD | 区分平均个体、多数团队、最强固定和逐题oracle。 |
| 科研协作 | 由检索到想法、摘要和可评分科学问答 | VirSci、FIG-MAC、COS | 记录参考语料、反馈来源、实际执行和新颖性代理。 |
| 机制诊断 | 消息存在、扰动与实际语义利用分层 | LatentCommBench / Interlat / LatentMAS | 先设单体与文本参照，再用另一题消息和随机采样控制判断。 |
| 证据保留与仲裁 | 事实检索、摘要交接、来源合并及冲突弃权 | Evidence Handoff / CRT / AIM | 检索覆盖、权限分类、选择准确、严格准确和并发一致分开。 |
| 工程组成贡献 | 迭代、角色、计划、日志及检索 | Component Attribution / OMAC | 相同模型下测单个模块作用，把搜索训练和部署费用分开。 |
| 运行服务 | 工作流DAG融合、长任务调度、未来调用缓存 | HeraSys / ScaleSim / MOSAIC | 模型推理、外部工具、状态预取与动作失败的端到端时间共同计。 |
| 信用归因 | 提示规则、轮次聚合、反事实与模型更新 | TRUCE / Temporal–Structural Credit / CCPO / PrivAct | 优化对象不同；代理归因、独立反事实和下游平均结果不能等同。 |
| 共享记忆治理 | 原始证据、冲突表面、语义撤回与权限 | E-mem / StateFuse / AMU / GateMem | 保留信息、表面一致、授权使用和事实正确分别验证。 |
| 多样性与筛选 | 同构/异构、表征相似、并行副本和视觉证据 | Representation–Interaction / TIPEX / Debate with Images | 多样性可能提升新颖却妨碍合作；筛选成本与错误传递须计。 |
| 训练期与部署期协作 | 教师造轨迹、运行修订器、部署多角色 | Search-R2 / MAS-TTS / Retro-Expert | 分别对照教师/微调/推理组织，训练成本不从部署账本消失。 |
| 终局验收与解释 | 模拟器、Lean、Z3、数值约束、调查/投票标签 | Debate2Create / BFS / MAC-Reasoner / EngiAgent / CyberJurors | 形式化或模拟器验收只在所建模型内成立，语言理由与现实正确性另验。 |
| 协作弃权与人机边界 | 在无收益时保持独立、在多轮交互中保护已有正确判断 | CARL / Online Collaboration Calibration | 平均收益、随机执行风险和累计规则错误不同；自治团队与人机边界研究分别标明。 |
