# Awesome LLM Multi-Agent Systems

大模型多智能体系统论文、代码与评测资源，覆盖团队编排、消息与潜空间、共享状态、协作训练、信用分配、验证及领域协作。比较时分别核对被优化的对象、可用信息、实际费用、终局验收与失败条件。

[研究地图](docs/research-map.md) · [结构与编排](docs/orchestration.md) · [消息与潜空间](docs/communication.md) · [共享记忆](docs/memory-state.md) · [协作训练](docs/training.md) · [信用分配](docs/credit-assignment.md) · [评测边界](docs/evaluation.md) · [协作评测](docs/collaboration-evaluation.md) · [科研协作](docs/scientific-discovery.md) · [机制诊断](docs/mechanism-diagnostics.md) · [数据与指标](docs/benchmarks.md) · [发展脉络](docs/development.md) · [时间线](docs/timeline.md) · [论文详解](docs/paper-notes.md) · [作者实现](docs/implementation.md) · [网页](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![从任务、角色与工具生成通信拓扑](assets/figures/gtd-fig-02.png)](assets/figures/gtd-fig-02.png)

**从任务、角色与工具生成通信拓扑。** GTD把任务材料、拓扑运行数据、代理评分与条件扩散串成四阶段流程；训练阶段学习结构与效用/费用的关系，推理阶段生成任务相关的通信图。

图2 · Eric Hanchen Jiang et al. · [Paper](https://aclanthology.org/2026.acl-long.1764/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](#数据与指标) · [作者代码与实现](#代码与数据) · [图源与许可](docs/figure-credits.md)

## News

- **2026-12-11**：加入具名数据、切片和协议的访问/许可矩阵，并分列Hanabi v0.1.0注册表源码、单回合数据奖励与完整游戏评分。
- **2026-12-10**：补充访谈数据版本、CC BY/CC0条款、Hanabi回合与游戏计数，区分MMLU-Pro的数据卡、代码与实验工件许可；细化上下文、角色奖励与评价端点的比较条件。
- **2026-12-10**：新增角色可见上下文板、异构知识同步、跨角色组相对训练、定性分析视角修订与委派安全评测；加入固定输入/并行延迟对照、同源访谈计数及模拟动作分母。
- **2026-12-10**：加入人格/导演分阶段训练、角色权限记忆探针、计划/代码协同修订、Hanabi伙伴泛化及交互SQL预算曲线，补充相应协议与数据定义。
- **2026-12-09**：加入提示/拓扑、潜空间接口、共享状态与团队训练的双语机制比较，明确联合通过率、缓存兼容、轨迹新鲜度与训练/部署费用；扩展逐篇协议分析。
- **2026-12-08**：整理编排、通信、共享状态与领域协作的论文索引、实验协议及作者代码入口。

## Contents

- [Research Insights](#research-insights)
- [经典与前期代表](#经典与前期代表)
- [结构与编排](#结构与编排)
- [消息与通信协调](#消息与通信协调)
- [潜空间通信](#潜空间通信)
- [异步与执行成本](#异步与执行成本)
- [共享记忆与状态](#共享记忆与状态)
- [协作训练](#协作训练)
- [验证与韧性](#验证与韧性)
- [共识与群体行为](#共识与群体行为)
- [评测与协作边界](#评测与协作边界)
- [领域协作与模型互补](#领域协作与模型互补)

- [数据与协议访问表](docs/release-access.md)

## Research Insights

### 1. 结构搜索：分清提示、拓扑与执行反馈

- **结构与执行中路由。** [MASS](https://arxiv.org/abs/2502.02533)先优化模块提示再搜索拓扑，[Grammar Search](https://aclanthology.org/2026.acl-long.75/)用类型兼容文法生成候选，[AgentConductor](https://proceedings.mlr.press/v306/wang26fk.html)在同一编程实例内用测试反馈改图。固定执行骨干、验证题和最终调用预算，分别移除局部提示优化、候选约束及失败后改图；把离线搜索、训练与部署费用分列，才能比较改进来自哪个决策对象。


[![用输入输出类型约束候选系统](assets/figures/grammar-fig-01.png)](assets/figures/grammar-fig-01.png)

**用输入输出类型约束候选系统。** Grammar Search从基础模块构造通用文法，按结构角色组合候选，再以验证集选择系统。图中将组件词汇、搜索空间与验证评价连成流程，便于分列候选生成和执行筛选的预算。

图1 · Mayank Singh et al. · [Paper](https://aclanthology.org/2026.acl-long.75/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **代理分数与执行校准。** [GTD](https://aclanthology.org/2026.acl-long.1764/)与[MAGE](https://proceedings.mlr.press/v306/zhao26af.html)先用昂贵执行标签学习效用/费用，再指导图采样；[MASPOB](https://proceedings.mlr.press/v306/hong26l.html)在固定DAG中用GAT预测提示组合。用留出问题和结构记录代理误差、候选排序与最终答案，单独扫描候选数和搜索预算。低预测能量与高实际效用的对应关系，应与生成图本身的耗时一起报告。

- **信用估计与受控替换。** [DITS](https://aclanthology.org/2026.acl-long.296/)用单步参数扰动估计训练数据价值，[GTD](https://aclanthology.org/2026.acl-long.1764/)与[MAGE](https://proceedings.mlr.press/v306/zhao26af.html)用执行标签训练图代理。固定验证题与总筛选预算，对照只看轨迹回报、只看影响估计和混合策略，再在留出问题测效用。局部梯度、评审打分和代理预测保留各自定义，因果贡献由额外受控替换来检验。


[![同时观察轨迹Q值与数据影响分数](assets/figures/dits-fig-03.png)](assets/figures/dits-fig-03.png)

**同时观察轨迹Q值与数据影响分数。** DITS五组完整散点与边际密度图并列Q值和影响分数，红色标出所选前30%训练数据。不同任务各自保留坐标刻度，可检查高轨迹分数与后续训练价值的对应关系。

图3 · Wentao Shi et al. · [Paper](https://aclanthology.org/2026.acl-long.296/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. 通信与上下文：让信息在合适时刻抵达

- **隐状态通信与接收适配。** [LatentMAS](https://proceedings.mlr.press/v306/zou26k.html)直接传同骨干逐层KV，[Interlat](https://aclanthology.org/2026.acl-long.1248/)训练接收适配器与短消息发送方，[L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html)还训练外部记忆门控。固定骨干、角色及任务，逐项替换文本、原始hidden、适配器和KV；分别量化任务成功、latent载荷、接收方内容利用、训练费用与完整时间。短输出和原始数值容量各自回答不同问题。


[![把发送表示与接收适配放在同一通信图中](assets/figures/interlat-fig-01.png)](assets/figures/interlat-fig-01.png)

**把发送表示与接收适配放在同一通信图中。** Interlat上下两组面板分别显示离散文本与经过通信适配器的末层隐状态传递。固定发送骨干和接收任务，可以分别比较消息长度、latent载荷、适配训练与接收方的实际内容利用。

图1 · Zhuoyun Du et al. · [Paper](https://aclanthology.org/2026.acl-long.1248/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **流式交接与缓存。** [StreamMA](https://aclanthology.org/2026.emnlp-main.244/)让下游在上游完成前开始审查，[RelayCaching](https://proceedings.mlr.press/v306/geng26a.html)减少重复prefill。保持步骤边界、提示、并发数和缓存热度一致，测首个可用步骤、最终正确答案、总API调用和端到端时间；再按早错晚纠与早期正确的轨迹分层。受控TTFT和扩规模调用时间之和的比值，均保留各自分母。


[![联读步骤数、流水线加速与回答准确率](assets/figures/streamma-fig-04.png)](assets/figures/streamma-fig-04.png)

**联读步骤数、流水线加速与回答准确率。** StreamMA完整保留步骤数S下的实测/理论最大加速曲线，以及不同人数A和步骤数的准确率矩阵。虚线AS/(S+A−1)是原定理假设下的上界，实测速度和任务准确率各自保留分母。

图4 · Zhen Yang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.244/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **上下文分配与共同训练。** [DCA](https://aclanthology.org/2026.emnlp-main.1785/)先编辑角色可见的板再并行执行，[MHGPO](https://aclanthology.org/2026.acl-long.1399/)让终端奖励沿检索角色传播。二者分别改变观察接口与学习分布。对照时固定角色骨干、反馈权限和总预算，再交叉去掉上下文编辑、联合训练或格式约束。DCA的纯并行5.05秒与加Allocator8.50秒说明协调质量和延迟要同时测；MHGPO去格式惩罚后RR F1从49.72降至45.14，接口约束本身贡献应单列。

[![把上下文编辑与角色可见性连成闭环](assets/figures/dca-context-fig-01.png)](assets/figures/dca-context-fig-01.png)

**把上下文编辑与角色可见性连成闭环。** DCA由Context Allocator编辑有界Context Board，并为并行Workers构造各自可见的内容；环境评价团队产物后，将动作与反馈写回下一轮状态。比较时可分别追踪编辑操作、可见范围与终局结果。

图1 · Junho Na et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1785/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. 团队学习：明确更新对象与角色职责

- **共享参数与critic权限。** [DECOR](https://proceedings.mlr.press/v306/chen26gp.html)三种角色共享参数，[CoLLM-CC / DC](https://proceedings.mlr.press/v306/liu26k.html)给独立actor配置集中或分散critic，[TeamTR](https://proceedings.mlr.press/v306/xie26o.html)逐成员更新后重采当前团队。分别控制共享参数、critic可见信息和轨迹新鲜度，报告最终任务、每成员与整队训练量、KL和额外rollout。角色数量、参数副本数与执行次数需要分别计数。

- **人格一致性与轮次控制。** [MASCOT](https://aclanthology.org/2026.emnlp-main.878/)先训练说话者人格，再冻结其策略训练导演。把去人格、去导演和不同导演规模并列，能定位角色一致性与群体贡献的来源；人类偏好69%对应200次评价，NLI矛盾率.133同时提示语义一致性的代价。增加角色时同时检查对话长度、真实用户反应和评价者聚类。


[![先对齐说话者人格，再训练导演协调](assets/figures/mascot-fig-02.png)](assets/figures/mascot-fig-02.png)

**先对齐说话者人格，再训练导演协调。** MASCOT先通过人格奖励学习说话者行为，再固定说话者，由导演接收连贯性、多样性和群体贡献反馈。双阶段结构可对应比较人格保持、轮次控制与对话整体质量。

图2 · Yiyang Wang et al. · [Paper](https://aclanthology.org/2026.emnlp-main.878/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **反馈修订与候选预算。** [CollabCoder](https://aclanthology.org/2026.findings-acl.1393/)把样例失败映射到计划或代码修订，[MARS-SQL](https://proceedings.mlr.press/v306/yang26dh.html)把schema裁剪、执行反馈和轨迹验证分开训练。二者都应与同骨干、同反馈权限及完整调用预算对照：SQL的8×8设置22.1秒/77.84%，4×4为11.5秒/74.90%；代码的公开样例调试与隐藏测试验收分开。保留回退、正确改错和训练预算，比较在哪个预算点值得协作。

### 4. 共享状态：保留时间、权限与目标来源

- **跨任务经验与任务内消息。** [MetaGPT](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html)共享当前项目工件，[INMS](https://aclanthology.org/2026.aacl-long.108/)累积跨角色问答经验，[Gated-Memory Routing](https://aclanthology.org/2026.emnlp-main.1735/)压缩当前执行轨迹，[ScaleMAS](https://arxiv.org/abs/2610.16120)保留任务内引用消息。固定可见证据和上下文预算，对照私有、共享、选择性写入及只读检索；同时报告被检索、被采用与改善终局三种事件，以这些事件区分上下文扩充与合作机制的贡献。

- **记忆权限与当前值。** [COLLABMEM](https://aclanthology.org/2026.emnlp-main.1194/)先定义角色权限与事件金标准，再固定轨迹比较记忆视图；来源与[CURRENT]标记让旧值和权威值可同时保留。核心Loose85.7与Strict52.9对应不同回答指令，五设置平均69.6描述整体表现，各项能力另报结果。将访问泄漏、冲突来源和压缩预算分列，才能与[LatentMem](https://aclanthology.org/2026.emnlp-main.457/)的经验注入及[GateMem](https://arxiv.org/abs/2606.18829)的权限/遗忘目标比较。


[![把角色权限与当前值放进匹配评价](assets/figures/collabmem-fig-01.png)](assets/figures/collabmem-fig-01.png)

**把角色权限与当前值放进匹配评价。** COLLABMEM四个完整阶段连接角色可见性、预先固定gold的基准合约、匹配记忆视图评价和机制诊断。轨迹、目标角色、回答器与评价器固定时，可分别检查来源、当前值和保留能力。

图1 · Shun Wu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1194/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **角色分工与信息端点。** [ExtAgents](https://aclanthology.org/2026.acl-long.468/)用小模型同步知识、大模型推理，在固定输入下以.383→.363的F1变化换取115.87→36.52秒；[Delegated Misalignment](https://aclanthology.org/2026.emnlp-main.398/)把原始目标留在上级，下属只接收委派文本。前者检查被过滤的信息是否影响回答，后者保存原始目标、委派和最终动作三层标签。把角色提示、信息权限、压力条件和结果端点列成同一实验矩阵，能发现协作收益与风险来自哪个接口。

### 5. 共同评价：从局部指标走向完整结果

- **多约束联合通过率。** [PAC-Bench](https://aclanthology.org/2026.findings-acl.1552/)同时检查任务和全程隐私，[MAS-Bench / CAMOC](https://aclanthology.org/2026.findings-acl.1698/)要求每个agent的分段都正确。先报告局部分数，再报告所有约束共同成立的实例比例，并按人数与信息分片扩展。高平均隐私分数、正确分段比例和终局全通过之间的差距，直接暴露协调尾部失败。


[![让任务与隐私评价对应同一交互轨迹](assets/figures/pac-fig-02.png)](assets/figures/pac-fig-02.png)

**让任务与隐私评价对应同一交互轨迹。** PAC-BENCH为轮流交互的私有主体配置记忆与隐私约束，再从同一轨迹评价任务执行与隐私。可同时保留单项得分、同实例联合通过率和泄漏发生的轮次。

图2 · Minjun Park et al. · [Paper](https://aclanthology.org/2026.findings-acl.1552/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **局部一致、共识与正确。** [Local / Global Agreement](https://arxiv.org/abs/2609.35885)用局部序参量、全局序参量和绕行数区分环形意见状态；[Communication in Games](https://arxiv.org/abs/2611.40554)显示同一沟通渠道可促进互惠，也可增加搭便车收益。以独立trial作为重抽样单位，agent-turn作为轨迹内观测，并将图重连、推理努力和激励机制分开干预。同步结果描述意见协调；任务准确率另以外部真值评价。

- **多视角覆盖与参考对齐。** [Agent-as-Peer-Debriefer](https://aclanthology.org/2026.emnlp-main.369/)让三个独立视角修订同一层级结构，并分别输出可选结果。ScrumRQ1的GPT-5 Applied匹配率46.9%高于Self-Refine32.3%，Data召回88.2%；到了UCSB主题级，基线匹配80.0%仍高于三个视角。比较多视角时同时报告完整视角表、层级、代码多样性和人类参考规则，固定额外调用预算，并单独评价人工选择或聚合策略。

### 6. 合作与安全：联合考察激励、恢复和能力

- **请求意愿与履约能力。** [Zero-cost Cooperation](https://proceedings.mlr.press/v306/yadav26a.html)用自动请求和自动履约保留不同决策自由，[Alignment Propagation](https://aclanthology.org/2026.emnlp-main.218/)用静音与移除种子区分话语、行动和持续影响。固定任务激励与消息机会，记录请求、响应、提交和福利，再改变分享奖励及伙伴类型；环境激励保持的分享行为，应同步单列API费用。

- **故障恢复与错误识别。** [MA-Mesh](https://aclanthology.org/2026.emnlp-main.1443/)按故障触发角色替换，[BPD](https://proceedings.mlr.press/v306/wu26cc.html)以消息贡献偏差识别并剪边。固定故障注入、替代资源与并行结构，分别测任务恢复、检测召回/误报、额外调用和完整时间。以最终多数初始化的贡献只反映该决策参照，外部证据核验需要另外设计。


[![把角色故障切换连接到运行控制层](assets/figures/ma-mesh-fig-01.png)](assets/figures/ma-mesh-fig-01.png)

**把角色故障切换连接到运行控制层。** MA-Mesh从韧性系统规格生成带代理封装的执行策略，控制层维护故障触发条件与角色替换，数据层执行任务。可分别核对故障识别、替代资源、恢复结果和新增调用。

图1 · JunYong Lee et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1443/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **安全拓扑与正常效用。** [Architecture & Security](https://proceedings.mlr.press/v306/hagag26a.html)分阶段记录拒绝、有害行动和有害任务完成，[PAC-Bench](https://aclanthology.org/2026.findings-acl.1552/)同时评任务与隐私。固定工具分配、角色提示、信息可见性和任务能力，再改变拓扑或共享记忆；正常成功与风险一起报告。低有害完成率应与正常任务可完成性成对解读，保留能力受限这一条件。

## 数据与指标

[任务与指标](docs/benchmarks.md) · [协作评测](docs/collaboration-evaluation.md) · [发布与访问条件](docs/release-access.md) · [访问表 JSON](data/release-access.json) · [CSV](data/release-access.csv) · [JSON](data/papers.json) · [CSV](data/papers.csv)

结合角色、任务、输入输出、划分、指标与预算对照协作协议；发布、研究切片、规则环境和访问条件逐项链接回来源。

[![先固定事件与答案，再构建可审计探针](assets/figures/collabmem-fig-02.png)](assets/figures/collabmem-fig-02.png)

**先固定事件与答案，再构建可审计探针。** COLLABMEM先确定承载gold的事件日程，再生成叙事与确定性探针，并以机器审计和双标注员核查连接发布流程。场景数量、probe数量与人工抽样单位分别阅读。

图2 · Shun Wu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1194/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## 代码与数据

[作者实现](docs/implementation.md) · [发布与访问条件](docs/release-access.md) · [机制诊断](docs/mechanism-diagnostics.md)

## Papers

技术专题按所列年月倒序，经典按发展顺序；首次提交、会期与所读版本分别记录。

### 经典与前期代表

- **[2023-08 · first submission][AutoGen] AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation** [arXiv 2023] [Paper](https://arxiv.org/abs/2308.08155) · [PDF](https://arxiv.org/pdf/2308.08155) · [Code](https://github.com/microsoft/autogen)
  以可对话agent和回复函数组织模型、工具与人工协作，提供可复用控制流；框架支持能力不等协作机制的统一证明。

- **[2023-10 · conference month][Generative Agents] Generative Agents: Interactive Simulacra of Human Behavior** [UIST 2023] [Paper](https://arxiv.org/abs/2304.03442) · [PDF](https://arxiv.org/pdf/2304.03442) · [Code](https://github.com/joonspk-research/generative_agents)
  自然语言记忆、反思和层次计划支持25agent社会模拟；行为可信度与团队求解正确率应分别评价。

- **[2024-05 · conference month][MetaGPT] MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework** [ICLR 2024] [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf) · [Code](https://github.com/geekan/MetaGPT)
  把软件SOP、结构化工件和发布订阅消息池用于角色协作，并用执行反馈修代码；可执行等级与测试通过率分开评价。

- **[2025-07 · conference month][MaAS] Multi-agent Architecture Search via Agentic Supernet** [ICML 2025] [Paper](https://proceedings.mlr.press/v267/zhang25bi.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v267/main/assets/zhang25bi/zhang25bi.pdf) · [Code](https://github.com/bingreeky/MaAS)
  学习按查询采样团队结构的supernet分布，以早退与算子更新分配不同难度的推理资源。

- **[2025-07 · conference month][VirSci] Many Heads Are Better Than One: Improved Scientific Idea Generation by A LLM-Based Multi-Agent System** [ACL 2025] [Paper](https://aclanthology.org/2025.acl-long.1368/) · [PDF](https://aclanthology.org/2025.acl-long.1368.pdf) · [Code](https://github.com/open-sciencelab/Virtual-Scientists)
  围绕科研想法依次组队、讨论、生成候选、检索评新颖性并投票修订摘要。

- **[2025-12 · conference month][Puppeteer] Multi-Agent Collaboration via Evolving Orchestration** [NeurIPS 2025] [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/f1320d2e2842169c6fc89dcbd80e94d0-Paper-Conference.pdf) · [Code](https://github.com/OpenBMB/ChatDev/tree/puppeteer)
  集中式可学习编排器按执行状态挑选下个agent并决定停止；训练后协作图更紧凑，但并非各任务都获益。

### 验证与韧性

- **[2026-10 · conference month][MA-Mesh] MA-Mesh: Resilient Multi-Agent Collaboration via Role-based Self-Healing** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1443/) · [PDF](https://aclanthology.org/2026.emnlp-main.1443.pdf)
  用韧性代理拦截消息、交叉反思并按角色替换失效agent；把输出纠错与运行故障恢复分开处理。

- **[2026-10 · conference month][AgentAuditor / ACPO] Auditing Multi-Agent LLM Reasoning Trees Outperforms Majority Vote and LLM-as-Judge** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2642/) · [PDF](https://aclanthology.org/2026.emnlp-main.2642.pdf)
  把多条轨迹合并成推理树，在分歧节点审计局部证据，保留正确少数。

- **[2026-10 · conference month][Delegated Misalignment] Delegated Misalignment: How Multi-Agent Structures Amplify LLM Safety Risks** [EMNLP2026] [Paper](https://aclanthology.org/2026.emnlp-main.398/) · [PDF](https://aclanthology.org/2026.emnlp-main.398.pdf)
  用单智能体、Principal–Subordinate委派和带工具委派三条件研究安全属性的组合。下属只看到委派指令，原始任务和上级推理不传递；上级默认包含任务完成压力。分别测上级有害委派、下属执行及动作接口，责任扩散与角色服从作为行为解释。

- **[2026-07 · conference month][BPD] Securing Multi-Agent Systems Against Corruptions via Node Contribution Backpropagation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26cc.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26cc/wu26cc.pdf)
  把多轮消息展开为时间DAG，用带符号边的反向贡献定位异常agent并剪掉其出边。

- **[2026-07 · conference month][Architecture & Security] Architecture Matters for Multi-Agent Security** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/hagag26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hagag26a/hagag26a.pdf)
  固定任务与评分，拆开角色/工具分配、通信拓扑和记忆可见性，评测能力提升是否伴随安全退化。

- **[2026-07 · conference month][MAS-ProVe] MAS-ProVe: Understanding the Process Verification of Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/venkataramani26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/venkataramani26a/venkataramani26a.pdf) · [Code](https://github.com/Wang-ML-Lab/MAS-ProVe)
  在agent级或整轮级对多条续写做过程验证，系统比较验证器和上下文。

- **[2026-07 · conference month][RedDebate] RedDebate: Safer Responses Through Multi-Agent Red Teaming Debates** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/asad26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/asad26a/asad26a.pdf) · [Code](https://github.com/aliasad059/RedDebate)
  用外部安全反馈积累短期与长期记忆，比较三种辩论模式的安全改进。

- **[2026-07 · conference month][Debate with Images] Debate with Images: Detecting Deceptive Behaviors in Multimodal Large Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fang26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fang26f/fang26f.pdf) · [Code](https://github.com/mm-deception/debate-with-images)
  让双方在辩论中返回可重放图像标注，供裁判查看原图证据而非只读文字转述。

- **[2026-07 · conference month][Critic–Reasoner] From Extraction to Deduction: Resolving Functional Misalignment in RAG via a Collaborative Critic-Reasoner Framework** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26et.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26et/chen26et.pdf)
  同一模型先过滤背景并mask可疑答案，再按保留证据、mask或空上下文切换回答路径。

- **[2026-07 · conference month][Upward Deception] Are Your Agents Upward Deceivers?** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/guo26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guo26k/guo26k.pdf) · [Code](https://github.com/QingyuLiu/Agentic-Upward-Deception)
  以受控工具和资源失败，检验最终完成声明是否与实际执行一致。

- **[2026-07 · conference month][MAC-Reasoner] MAC-Reasoner: A Multi-Agent Collaborative Framework for Enhancing Logical Reasoning in Large Language Models** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.233/) · [PDF](https://aclanthology.org/2026.findings-acl.233.pdf) · [Code](https://github.com/l-yh0/MAC-Reasoner)
  用符号求解结果构建可读证据，再由多角色修复和解释逻辑问题。

### 评测与协作边界

- **[2026-10 · first submission][MASBench-PO] MASBench: Benchmarking LLM-based Multi-Agent Collaboration under Partial Observability** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.04672) · [PDF](https://arxiv.org/pdf/2610.04672) · [Code](https://github.com/BUPT-GAMMA/MASBench)
  在信息分片下分别测协议、记忆和路由的贡献，明确消息费用与总推理费用。

- **[2026-09 · first submission][AgentWorld] AgentWorld: Benchmarking Long-Horizon Collaboration of Multi-agent LLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.31590) · [PDF](https://arxiv.org/pdf/2609.31590) · [Code](https://github.com/openagents-org/agentworld)
  在开放游戏世界中测试3–20个异构角色的长程合作，并回溯成功所需动作。

- **[2026-07 · conference month][PAC-Bench] PAC-BENCH: Evaluating Multi-Agent Collaboration under Privacy Constraints** [ACL Findings 2026] [Paper](https://aclanthology.org/2026.findings-acl.1552/) · [PDF](https://aclanthology.org/2026.findings-acl.1552.pdf) · [Code](https://github.com/PAC-Bench/PAC-Bench)
  评测不同拥有者agent在私有信息约束下完成共同任务，同时报告任务、隐私与联合通过率。

- **[2026-07 · conference month][MAS-Bench / CAMOC] When 20 Agents Fail to Sort: The Distributed Sorting Benchmark for Scalable Multi-Agent Systems** [ACL Findings 2026] [Paper](https://aclanthology.org/2026.findings-acl.1698/) · [PDF](https://aclanthology.org/2026.findings-acl.1698.pdf)
  用分布式排序隔离协作一致性，比较广播、P2P与共享KV；CAMOC结构化消息和提交，但并非所有设置都增益。

- **[2026-07 · conference month][HiddenBench] Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26ej.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ej/li26ej.pdf) · [Code](https://github.com/Yassellee/HiddenBench_ICML)
  用共享信息误导、关键证据分散的Hidden Profile任务诊断集体推理失败。

- **[2026-07 · conference month][Expertise Gap] Multi-Agent Teams Hold Experts Back** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pappu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pappu26a/pappu26a.pdf) · [Code](https://github.com/apappu97/multi-agent-teams-hold-experts-back)
  把专家信息、专家身份与团队讨论分开，测量意见融合丢失了多少可用正确答案。

- **[2026-07 · conference month][CollabBench] CollabBench: Benchmarking and Unleashing Collaborative Ability of LLMs with Diverse Players via Proactive Engagement** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/qian26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qian26c/qian26c.pdf) · [Code](https://github.com/BW297/CollabBench)
  以多样队友画像测试任务效率和互动体验，并训练主动合作行为。

- **[2026-07 · conference month][MAS Component Attribution] Investigating Component Contributions in Multi-Agent ML Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/kim26ba.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kim26ba/kim26ba.pdf)
  在机器学习工程任务上分解迭代、固定角色、计划、记忆与检索的独立贡献。

- **[2026-07 · conference month][Decrypto] The Decrypto Benchmark for Multi-Agent Reasoning and Theory of Mind** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/lupu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lupu26a/lupu26a.pdf) · [Code](https://github.com/facebookresearch/decrypto)
  以队友传暗号与对手拦截的张力，测试跨模型协作及对他人信念的建模。

- **[2026-07 · conference month][Debate Diagnostics] A Diagnostic Study of Multi-Agent LLMs for Real-World Debates** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pitre26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pitre26a/pitre26a.pdf)
  把参与、响应、影响集中与过早共识分开诊断，而非用最终一致概括讨论质量。

- **[2026-07 · conference month][Representation–Interaction] Representational Similarity and Model Behavior in Multi-Agent Interaction** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/potter26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/potter26b/potter26b.pdf) · [Code](https://github.com/sunblaze-ucb/similarity_interaction)
  用跨模型表征相似度关联合作收益和头脑风暴新颖度，并控制同模型重复参与。

- **[2026-07 · conference month][OpenDeception] OpenDeception: Learning Deception and Trust in Human–AI Interaction via Multi-Agent Simulation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26p/wu26p.pdf) · [Code](https://github.com/Simoniracle/OpenDeception-Framework)
  以受控AI用户—AI欺骗者对话，分别训练意图文本分类器和相对信任评分器。

- **[2026-07 · conference month][AcMAS] When Agents Go Rogue: Activation-Based Detection of Malicious Behaviors in Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xu26ax.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26ax/xu26ax.pdf)
  以正常轨迹的末层激活原型检测受污染代理，并对异常者再生成作激活纠偏。

- **[2026-07 · conference month][Near-Benign Defense] When Embedding-Based Defenses Fail: Rethinking Safety in LLM-Based Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26jb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26jb/zhang26jb.pdf) · [Code](https://github.com/chili-lab/rethinking-mas-defense)
  用接近正常表征的污染测试嵌入防御，并比较置信度信号随传播衰减。

- **[2026-07 · conference month][AgentWebBench] AgentWebBench: Benchmarking Multi-Agent Coordination in Agentic Web** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhong26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26n/zhong26n.pdf) · [Code](https://github.com/cxcscmu/AgentWebBench)
  以用户代理和各网站内容代理，隔离去中心化选站、检索和证据合并的失败。

- **[2026-07 · conference month][Online Collaboration Calibration] Multi-Round Human–AI Collaboration with User-Specified Requirements** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/noorani26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/noorani26a/noorani26a.pdf)
  以用户定义的保真与补足规则，在线校准多轮协作的候选集合。

- **[2026-06 · first submission][GateMem] GateMem: Benchmarking Memory Governance in Multi-Principal Shared-Memory Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.18829) · [PDF](https://arxiv.org/pdf/2606.18829) · [Code](https://github.com/rzhub/GateMem)
  在多人共享记忆中同时测授权效用、越权披露和删除后恢复。

- **[2026-05 · first submission][Coordination Layer] Coordination as an Architectural Layer for LLM-Based Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.03310) · [PDF](https://arxiv.org/pdf/2605.03310) · [Code](https://github.com/ForesightFlow/coordination-experiment)
  固定模型与信息入口，把五种协作架构的预测误差、校准和实际计算费用放在一起比较。

### 结构与编排

- **[2026-10 · first submission][Competence-Aware] Competence-Aware Orchestration for LLM-Based Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.13144) · [PDF](https://arxiv.org/pdf/2610.13144)
  从骨干能力指纹与当前查询预测能力，再决定角色参与和通信稀疏度。

- **[2026-10 · conference month][CARL] Causal Abstention for Cost-Aware Language-Agent Collaboration** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2214/) · [PDF](https://aclanthology.org/2026.emnlp-main.2214.pdf)
  用相对独立执行的成本收益及预测下界，决定是否启动协作。

- **[2026-07 · conference month][Grammar Search] Grammar Search for Multi-Agent Systems** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.75/) · [PDF](https://aclanthology.org/2026.acl-long.75.pdf) · [Code](https://github.com/mayanks43/grammar_search)
  以输入/输出类型约束可组合模块，用强制覆盖采样搜索工作流，减少无效代码候选；主要开销仍在验证集执行。

- **[2026-07 · conference month][GTD] Dynamic Generation of Multi LLM Agents Communication Topologies with Graph Diffusion Models** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1764/) · [PDF](https://aclanthology.org/2026.acl-long.1764.pdf) · [Code](https://github.com/ericjiang18/diffusion_agent)
  以代理奖励引导图扩散，为任务生成稀疏通信图；离线拓扑试验与在线代理误差决定成本收益。

[![把通信结构作为可比较的设计对象](assets/figures/gtd-fig-03.png)](assets/figures/gtd-fig-03.png)

**把通信结构作为可比较的设计对象。** GTD并列链、星形、完全图、分层图、随机图和任务相关的稀疏图。固定角色、模型与任务，再改变连接关系，可以沿质量、消息费用与故障传播比较拓扑设计。

图3 · Eric Hanchen Jiang et al. · [Paper](https://aclanthology.org/2026.acl-long.1764/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07 · conference month][MAGE] Navigating the Energy Landscape of Collaboration: Multi-Agent Communication Graph Generation via Score-Based Diffusion** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhao26af.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26af/zhao26af.pdf)
  联合生成节点表示与通信边，用学得的成本/效用能量梯度引导图扩散采样。

- **[2026-07 · conference month][AgentConductor] AgentConductor: Topology Evolution for Multi-Agent Competition-Level Code Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26fk.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26fk/wang26fk.pdf)
  用执行反馈训练3B编排器生成YAML分层DAG，并在同一编程实例内重新组织团队。

- **[2026-07 · conference month][HieraMAS] HieraMAS: Optimizing Intra-Node LLM Mixtures and Inter-Node Topology for Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yao26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yao26h/yao26h.pdf) · [Code](https://github.com/tianyao-aka/HieraMAS)
  同时选择角色内的提案者/综合者模型，与角色间的整图拓扑，避免把最强骨干分给所有位置。

- **[2026-07 · conference month][MASPOB] MASPOB: Bandit-Based Prompt Optimization for Multi-Agent Systems with Graph Neural Networks** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/hong26l.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hong26l/hong26l.pdf) · [Code](https://github.com/HZ1008/MASPOB)
  在固定团队DAG上联合选提示，用拓扑感知GAT预测和UCB式探索分配昂贵验证预算。

- **[2026-07 · conference month][RADAR] RADAR: Redundancy-Aware Diffusion for Multi-Agent Communication Structure Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26ji.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26ji/zhang26ji.pdf) · [Code](https://github.com/cszhangzhen/RADAR)
  用同角色邻居的有效规模度量结构冗余，指导节点掩码顺序与反向节点/边生成。

- **[2026-07 · conference month][MAS-Architect] MAS-Architect: Declarative Multi-Agent System Design via Separation of Concerns** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/huang26by.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26by/huang26by.pdf)
  把声明式拓扑、条件边和全局状态接口，与每个节点的具体实现分开生成和训练。

- **[2026-07 · conference month][EvoMAS] EvoMAS: Evolutionary Generation of Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/hu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26bg/hu26bg.pdf) · [Code](https://github.com/amazon-science/EvoMAS)
  在跨查询共享池中演化角色、模型、提示、工具和通信拓扑。

- **[2026-07 · conference month][MAS-Orchestra] MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning Through Holistic Orchestration and Controlled Benchmarks** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ke26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26c/ke26c.pdf) · [Code](https://github.com/SalesforceAIResearch/MAS-Orchestra)
  以最终任务奖励训练完整编排，并控制任务结构研究多agent何时有效。

- **[2026-07 · conference month][AOrchestra] AOrchestra: Automating Sub-Agent Creation for Agentic Orchestration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ruan26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ruan26e/ruan26e.pdf) · [Code](https://github.com/FoundationAgents/AOrchestra)
  用指令、上下文、工具、模型四元组按需创建子agent。

- **[2026-07 · conference month][OMAC] OMAC: A Holistic Optimization Framework for LLM-Based Multi-Agent Collaboration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bf/li26bf.pdf) · [Code](https://github.com/xiwenchao/OMAC)
  把角色能力与协作结构拆成五个优化轴，用正负候选对比迭代改进。

- **[2026-07 · conference month][Multi²] $\texttt{Multi}^2$: Hierarchical Multi-Agent Decision-Making with LLM-Based Agents in Interactive Environments** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/park26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/park26h/park26h.pdf)
  共享骨干、分开角色LoRA，以高层SFT和低层离线到在线RL连接子目标与动作。

- **[2026-07 · conference month][MulFCoder] MulFCoder: Framework-conditioned Multi-agent for MLLM-based Multi-framework Front-end Code Generation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26an.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26an/wu26an.pdf)
  把截图内容、布局树、框架契约和局部修复分开，减少前端跨框架生成失败。

- **[2026-07 · conference month][TRUCE] From Interaction Trajectories to Prompt Rules: Credit Assignment for Multi-Agent Prompt Optimization** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26bp.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bp/wu26bp.pdf) · [Code](https://github.com/bingo-w/TRUCE)
  将轨迹反馈定位到行为规则，以局部增删改更新提示并跨任务聚合。

- **[2026-07 · conference month][GAPG / Device–Cloud] Bridging On-Device and Cloud LLMs for Collaborative Reasoning: A Unified Methodology for Local Routing and Post-Training** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fang26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fang26d/fang26d.pdf)
  把本地解题与请求云端帮助写进同一个策略，通过分组策略梯度与样本筛选联合训练。

- **[2026-07 · conference month][SDR] Selective Deferred Routing: Enabling Cost-Efficient Collaboration between Local SLMs and Remote LLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/miao26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/miao26b/miao26b.pdf) · [Code](https://github.com/miaoqijun/SDR)
  先生成本地回答，再用中间隐状态预测远程相对收益，按预算选择保留或升级。

- **[2026-07 · conference month][CollabCoder] CollabCoder: Plan-Code Co-Evolution via Collaborative Decision-Making for Efficient Code Generation** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.1393/) · [PDF](https://aclanthology.org/2026.findings-acl.1393.pdf) · [Code](https://github.com/ihbkaiser/CollabCoder)
  规划、编码和调试角色共同分析计划、代码与二者对齐。CDM以固定信任权重.4/.3/.3聚合诊断，决定改计划或改代码；RT保存跨轮调试策略，避免在错误计划下反复局部修补。置信和一致性分数由一次LLM调用联合生成。


[![让调试反馈选择计划更新或代码修订](assets/figures/collabcoder-fig-02.png)](assets/figures/collabcoder-fig-02.png)

**让调试反馈选择计划更新或代码修订。** CollabCoder连接动态规划、代码生成、协作调试与推理轨迹模块，执行反馈决定后续修订路径。可同时记录计划更新率、代码更新率、样例调试调用与隐藏测试表现。

图2 · Duy Tung Doan et al. · [Paper](https://aclanthology.org/2026.findings-acl.1393/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-05 · first submission][Temporal–Structural Credit] Unifying Temporal and Structural Credit Assignment in LLM-Based Multi-Agent Prompt Optimization** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.30227) · [PDF](https://arxiv.org/pdf/2605.30227)
  用逐轮聚合状态和跨轮共享角色提示，分别定位角色与聚合器的弱环节。

- **[2026-04 · conference month][MASS] Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies** [ICLR 2026] [Paper](https://arxiv.org/abs/2502.02533) · [PDF](https://arxiv.org/pdf/2502.02533)
  先优化模块提示，再搜索有益拓扑，最后联合优化整条工作流；提示质量应先于堆叠agent数量。

- **[2026-03 · first submission][GoAgent] GoAgent: Group-of-Agents Communication Topology Generation for LLM-based Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.19677) · [PDF](https://arxiv.org/pdf/2603.19677)
  先固定协作小组内部模板，再自回归预测组间图，用任务条件瓶颈正则化图特征。

### 潜空间通信

- **[2026-12 · first submission][LatentCommBench] LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.03355) · [PDF](https://arxiv.org/pdf/2612.03355)
  在统一参照与费用核算下测latent通信，并以反事实消息干预诊断内容利用。

- **[2026-07 · conference month][LatentMAS] Latent Collaboration in Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zou26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zou26k/zou26k.pdf) · [Code](https://github.com/Gen-Verse/LatentMAS)
  同骨干agent用隐状态递推与逐层KV工作记忆传递协作，免额外训练；输出token减少与完整计算减少需分开。

- **[2026-07 · conference month][Interlat] Enabling Agents to Communicate Entirely in Latent Space** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1248/) · [PDF](https://aclanthology.org/2026.acl-long.1248.pdf) · [Code](https://github.com/XiaoDu-flying/Interlat)
  训练接收方及通信适配器理解隐状态，再训练发送方压缩消息；异构可行性与免训练KV共享是不同路线。

- **[2026-07 · conference month][L²-VMAS] Dual Latent Memory for Visual Multi-agent System** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26bf/yu26bf.pdf)
  区分视觉感知与推理latent记忆，以不确定性触发、学习门控和短latent注入替代每轮全文转述。

- **[2026-07 · conference month][LMNet] Language Model Networks: Supervision-Efficient Learning through Dense Communication** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bg/wu26bg.pdf) · [Code](https://github.com/LARS-research/LMNet)
  把语言模型作为可复用计算节点，用可训练seq2seq边传递dense表示，只监督最终输出。

- **[2026-07 · conference month][Agent Primitives] Agent Primitives: Reusable Latent Building Blocks for Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jin26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26c/jin26c.pdf)
  把审阅、投票和规划执行封装成可复用latent协作模块，再按任务组合。

- **[2026-07 · conference month][RelayCaching] RelayCaching: Accelerating LLM Collaboration via Decoding KV Cache Reuse** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/geng26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/geng26a/geng26a.pdf) · [Code](https://github.com/YingshengGeng/RelayCaching)
  同骨干KV复用配合关键层重算与token纠偏，减少跨agent重复prefill。

- **[2026-07 · conference month][FusionRoute] Token-Level LLM Collaboration via FusionRoute** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xiong26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xiong26p/xiong26p.pdf) · [Code](https://github.com/xiongny/FusionRoute)
  每个token选择专家并叠加路由器自己的logits，用互补生成修正纯选路的局限。

### 消息与通信协调

- **[2026-11 · conference month][BusMA] BusMA: A Bus Communication Substrate for Multi-Agent Systems** [AACL 2026] [Paper](https://aclanthology.org/2026.aacl-long.31/) · [PDF](https://aclanthology.org/2026.aacl-long.31.pdf) · [Code](https://github.com/YanwenPneg/BusMA)
  共享总线允许worker直接讨论、质疑和澄清，Chair负责收敛；主实验串行激活，收益来自通信组织而非并行。

- **[2026-10 · first submission][ACTS] Learning Who Talks to Whom: Role-Aware Communication Topology Scheduling for Efficient LLM Multi-Agent Collaboration** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.25851) · [PDF](https://arxiv.org/pdf/2610.25851)
  用角色注意力选择有向通信对象，再用带拓扑的单调价值混合训练调度。

- **[2026-10 · conference month][MACRO-LLM] MACRO-LLM: LLM-Empowered Multi-Agent Collaborative Reasoning under Spatiotemporal Partial Observability** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.979/) · [PDF](https://aclanthology.org/2026.findings-emnlp.979.pdf) · [Code](https://github.com/HattieChen/MACRO-LLM)
  在邻域受限信息下，结合语义协商、分组统计和执行后反思进行分散协调。

- **[2026-07 · conference month][AgentAsk] AgentAsk: Multi-Agent Systems Need to Ask** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.1294/) · [PDF](https://aclanthology.org/2026.acl-long.1294.pdf) · [Code](https://github.com/BoHan-LIN04/AgentAsk)
  在消息交接边缘学习何时、向谁提出简短澄清，保持原编排；增益伴随额外澄清成本。

- **[2026-07 · conference month][MOC] MOC: Multi-Order Communication in LLM-based Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/guan26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26i/guan26i.pdf) · [Code](https://github.com/yao-guan/MOC)
  让下游直接看到多跳上游原文，再按语义和拓扑合并，减少逐跳转述的信息衰减。

- **[2026-07 · conference month][CLSR / LSF] When LLMs Develop Languages: Symbolic Communication for Efficient Multi-Agent Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pei26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26a/pei26a.pdf)
  以多worker离线演化紧凑符号协议，再由router选择和组合推理表达。

- **[2026-07 · conference month][ProtocolBench] ProtocolBench: Which LLM MultiAgent Protocol to Choose?** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/du26l.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/du26l/du26l.pdf) · [Code](https://github.com/ulab-uiuc/AgentProtocols)
  在相同工作负载上比较通信协议原生实现，再按模块约束选择协议。

- **[2026-07 · conference month][ExtAgents] Scaling External Knowledge Input Beyond Context Windows of LLMs via Multi-Agent Collaboration** [ACL2026] [Paper](https://aclanthology.org/2026.acl-long.468/) · [PDF](https://aclanthology.org/2026.acl-long.468.pdf) · [Code](https://github.com/THUNLP-MT/ExtAgents)
  Seeking Agents分块读取外部知识并同步排序消息，Reasoning Agent按1、2、4、8、全部消息逐步累积上下文。默认最多五次同步，KAR推理只在首次同步触发；QA由自判断可回答或迭代上限终止。长文档依赖消息评分，HotpotQA按检索优先级排序；逻辑带宽表示可访问智能体池。


[![将知识同步与逐步推理连接起来](assets/figures/extagents-fig-03.png)](assets/figures/extagents-fig-03.png)

**将知识同步与逐步推理连接起来。** ExtAgents将超窗输入分给固定窗口主体，先全局同步知识，再经共享排序逐步积累推理；右侧保留问答和长综述出口。可把同步模型、推理模型、输入规模和每步消息预算分别作为比较条件。

图3 · Zijun Liu et al. · [Paper](https://aclanthology.org/2026.acl-long.468/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 异步与执行成本

- **[2026-10 · conference month][StreamMA] Streaming Communication in Multi-Agent Reasoning** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.244/) · [PDF](https://aclanthology.org/2026.emnlp-main.244.pdf) · [Code](https://github.com/EnVision-Research/StreamMA)
  按推理步骤立即转发，流水化下游审查；收益取决于前段/后段质量、缓存价格和并发条件。

- **[2026-07 · conference month][Concurrency Control · Position] Position: Multi-Agent Systems Should Prioritize Concurrency Control** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yang26dy.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dy/yang26dy.pdf)
  把共享可变状态中的过期读取、丢失更新和消息失同步，转化为显式隔离、冲突检测与回滚设计问题。

- **[2026-07 · conference month][HeraSys] HeraSys: Collaborative Serving of Multiple LLM Workflows via Fine-Grained End-to-End Optimization** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26fz.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26fz/li26fz.pdf)
  将多个LLM工作流拆成细粒度DAG，共享等价子图并按剩余时间与关键节点调度。

- **[2026-07 · conference month][ScaleSim] ScaleSim: Serving Large-Scale Multi-Agent Simulation with Invocation Distance-Based Memory Management** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pan26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26k/pan26k.pdf) · [Code](https://github.com/PanZaifeng/KVFlow)
  根据agent距下一次调用的预计间隔，预取与驱逐LoRA和前缀缓存。

- **[2026-07 · conference month][TIPEX] A Two-Tier Perspective on Inference-Time Parallelism in Multi-Agent LLM Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xu26bb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26bb/xu26bb.pdf)
  分开多解法副本探索与单副本内部DAG并行，测生成、筛选和调度的交互。

### 协作训练

- **[2026-10 · conference month][MAS-TTS / M500] Two Heads are Better Than One: Test-time Scaling of Multi-agent Collaborative Reasoning** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.427/) · [PDF](https://aclanthology.org/2026.findings-emnlp.427.pdf) · [Code](https://github.com/jincan333/MAS-TTS)
  用协作轨迹微调角色模型，再由CEO按进度调整成员、轮数与生成预算。

- **[2026-10 · conference month][MASCOT] MASCOT: Multi-Agent Socio-Collaborative Companion Systems** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.878/) · [PDF](https://aclanthology.org/2026.emnlp-main.878.pdf) · [Code](https://github.com/hello-diana/MASCOT)
  先以人格奖励训练说话者，再冻结说话者与模拟用户，训练导演选择下一位角色及交互策略。导演奖励结合完整轨迹的社会协作评价与发言多样性；两阶段把角色一致性和全局轮次决策分开优化。

- **[2026-07 · conference month][DITS] Efficient Multi-Agent System Training with Data Influence-Oriented Tree Search** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.296/) · [PDF](https://aclanthology.org/2026.acl-long.296.pdf) · [Code](https://github.com/swt-user/DITS)
  以验证任务收益筛选多智能体MCTS偏好数据，再迭代SFT/DPO；高轨迹回报与高训练价值并不等同。

- **[2026-07 · conference month][DECOR] DECOR: Learning to Decompose and Collaborate in Deep Search via Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chen26gp.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gp/chen26gp.pdf)
  把搜索分成规划、过滤与回答三种共享参数角色，以团队答案和角色局部奖励联合训练。

- **[2026-07 · conference month][CoLLM-CC / DC] Learning Decentralized LLM Collaboration with Multi-Agent Actor Critic** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26k/liu26k.pdf) · [Code](https://github.com/OpenMLRL/CoMLRL)
  把完整回复作为动作，用集中或分散critic训练语言协作，部署时各agent保留私有历史与独立推理。

- **[2026-07 · conference month][TeamTR] TeamTR: Trust-Region Fine-Tuning for Multi-Agent LLM Coordination** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xie26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26o/xie26o.pdf) · [Code](https://github.com/Yydc/TeamTR)
  每更新一个成员后重新采样当前团队轨迹，配合token KL信赖域控制顺序训练的陈旧分布偏移。

- **[2026-07 · conference month][MASPO] MASPO: Joint Prompt Optimization for LLM-based Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26ew.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ew/wang26ew.pdf) · [Code](https://github.com/wangzx1219/MASPO)
  按图依赖联合优化多agent提示，用局部有效但下游失配的案例驱动修正。

- **[2026-07 · conference month][UMAD] Epistemic Gain, Aleatoric Cost: Uncertainty Decomposition in Multi-Agent Debate for Math Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/qiao26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiao26a/qiao26a.pdf) · [Code](https://github.com/qiaodan-cuhk/UMAD)
  拆分跨agent答案分歧与个体生成不稳定，用可验证奖励训练有效的信息利用。

- **[2026-07 · conference month][Strat-Reasoner] Strat-Reasoner: Reinforcing Strategic Reasoning of LLMs in Multi-Agent Games** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/he26u.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26u/he26u.pdf) · [Code](https://github.com/ydhe1012/Strat-Reasoner)
  用可读对手预测和回报组成训练信号，学习轮流博弈中的战略推理。

- **[2026-07 · conference month][StitchCUDA] StitchCUDA: An Automated Multi-Agents End-to-End GPU Programing Framework with Rubric-based Agentic Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26jc.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jc/li26jc.pdf) · [Code](https://github.com/UMN-APEX-Lab/StitchCUDA)
  以单轮生成/修复技能训练Coder，再嵌入编译、正确性与性能反馈的多角色循环。

- **[2026-07 · conference month][MCCE] MCCE: A Framework for Multi-LLM Collaborative Search in Discrete Spaces with Similarity-Filtered Preference Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ran26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ran26a/ran26a.pdf) · [Code](https://github.com/lzz-z/MCCE)
  交替用冻结API模型与可训练本地模型搜索分子，并从相近候选构建DPO偏好。

- **[2026-07 · conference month][LLawCo] LLawCo: Learning Laws of Cooperation for Modeling Embodied Multi-Agent Behavior** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhou26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhou26i/zhou26i.pdf)
  从失败提炼可读协作规则，再为成功动作生成规则说明并微调具身代理。

- **[2026-07 · conference month][CORE] CoRe: Collaborative Reasoning via Cross Teaching** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/mishra26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mishra26a/mishra26a.pdf)
  在训练时把同题正确轨迹转给失败伙伴，以恢复奖励与探索鼓励互补正确。

- **[2026-07 · conference month][PrivAct] PrivAct: Internalizing Contextual Privacy Preservation via Multi-Agent Preference Training** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/cheng26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cheng26o/cheng26o.pdf) · [Code](https://github.com/chengyh23/PrivAct)
  将多角色分支轨迹的末端隐私/效用反馈向上均值传播，为verifier与refiner构造偏好。

- **[2026-07 · conference month][Search-R2] Search-R2: Enhancing Search-Integrated Reasoning via Actor-Refiner Collaboration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/he26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26o/he26o.pdf)
  训练中定位搜索轨迹的早期偏离并截断重生，部署时移除修订器。

- **[2026-07 · conference month][Retro-Expert] Retro-Expert: Collaborative Reasoning for Interpretable Retrosynthesis** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26gs.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26gs/li26gs.pdf) · [Code](https://github.com/MagixRab-ll/Retro-Expert)
  由化学专用模型提供候选，再训练LLM选择、拒绝或生成候选外逆合成方案。

- **[2026-07 · conference month][Debate2Create] Debate2Create: Robot Co-design via Multi-Agent LLM Debate** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/qiu26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiu26c/qiu26c.pdf) · [Code](https://github.com/kevinxqiu/debate2create)
  将形态提案、控制批评与奖励生成置于模拟器闭环，按外部任务分数选择方案。

- **[2026-07 · conference month][MARS-SQL] MARS-SQL: A Multi-Agent Reinforcement Learning Framework For Text-To-SQL** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yang26dh.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dh/yang26dh.pdf) · [Code](https://github.com/YangHaolin0526/MARS-SQL)
  三个7B角色分别裁剪schema、交互生成SQL、验证轨迹。Grounder以GRPO学习表/列识别，Generator通过Think–Act–Observe及执行奖励训练；SFT Verifier按生成Yes的概率从候选中选轨迹，默认8条生成轨迹、每条8次验证。

- **[2026-07 · conference month][MHGPO] End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning** [ACL2026] [Paper](https://aclanthology.org/2026.acl-long.1399/) · [PDF](https://aclanthology.org/2026.acl-long.1399.pdf)
  Rewriter、Reranker和Answerer共享同一LLM骨干，用终端答案F1沿依赖关系反向平均传播，再加角色格式惩罚。MHGPO在同组不同局部输入的rollout间计算相对优势，免去critic；IS只保留同质组，FoF从首角色分叉，RR按角色随机分叉，FoF(os)增加终端采样。

- **[2026-03 · first submission][CCPO / SEPO] Counterfactual Credit Policy Optimization for Multi-Agent Collaboration** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.21563) · [PDF](https://arxiv.org/pdf/2603.21563) · [Code](https://github.com/bhai114/ccpo)
  将移除Thinker的反事实结果或受验证器锚定的自/互评，转成角色专属训练信号。

- **[2026-03 · first submission][C3 / Trace Is the State] The Trace Is the State: Exact Credit Assignment for LLM Agent Teams** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.06859) · [PDF](https://arxiv.org/pdf/2603.06859) · [Code](https://github.com/EIT-EAST-Lab/C3)
  在可恢复的完整轨迹前缀上替换消息并续跑，以同上下文备选的留一均值分配信用。

### 共识与群体行为

- **[2026-11 · first submission][Communication in Games] Multi-Level Analysis of Communication in Multi-Agent LLM Games** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.40554) · [PDF](https://arxiv.org/pdf/2611.40554)
  同一沟通渠道在可针对个体互惠的囚徒困境中修复合作，在不可排他的公共品中放大搭便车。

- **[2026-11 · first submission][ZSC / CFD] Zero-Shot Coordination among LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.06409) · [PDF](https://arxiv.org/pdf/2611.06409) · [Code](https://github.com/ahayler/zsc-llm-agents)
  区分自博弈与陌生伙伴交叉博弈，识别各自看似自然却不兼容的通信约定。

- **[2026-10 · conference month][Alignment Propagation] You Only Align Once: Propagating Cooperative Behaviors in Multi-Agent Systems through Seed Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.218/) · [PDF](https://aclanthology.org/2026.emnlp-main.218.pdf) · [Code](https://github.com/arcarae/YOAO)
  训练少数种子agent通过自然语言传播合作行为；广播环境与私下双边环境需要不同覆盖比例。

- **[2026-10 · conference month][Tacit Coordination / Focal Points] Tacit Coordination of Large Language Models** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.2015/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2015.pdf) · [Code](https://github.com/EmanueleLM/focal-points)
  用无通信协调博弈检查模型是否选择共同焦点，以及更多推理是否有帮助。

- **[2026-09 · first submission][Local / Global Agreement] Local Agreement Does Not Imply Global Consensus in LLM Panels** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.35885) · [PDF](https://arxiv.org/pdf/2609.35885)
  50agent环形实验表明局部意见有序不等全局共识，保度重连与增加推理努力改变的是不同统计量。

- **[2026-09 · first submission][Theory of Scene] Theory of Scene: Breaking the Symmetry Trap in Multi-Agent LLM Coordination** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.32939) · [PDF](https://arxiv.org/pdf/2609.32939)
  在无通信、同质模型同时行动时，依据公共角色与任务耦合推导分工，分别处理必须分开与必须聚合的目标。

- **[2026-07 · conference month][Zero-cost Cooperation] More Capable, Less Cooperative? When LLMs Fail at Zero-Cost Collaboration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yadav26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yadav26a/yadav26a.pdf)
  用自动请求与自动履约拆分协作意愿和任务执行能力；免费分享也不能保证更强模型更合作。

- **[2026-07 · conference month][CoopEval] CoopEval: Benchmarking Cooperation-Sustaining Mechanisms and LLM Agents in Social Dilemmas** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/tewolde26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/tewolde26a/tewolde26a.pdf) · [Code](https://github.com/Xiao215/CoopEval)
  把合作机制和社会困境交叉设计，比较异构LLM群体如何维持合作。

- **[2026-07 · conference month][TDKPS] Detecting Perspective Shifts in Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/bridgeford26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bridgeford26a/bridgeford26a.pdf)
  用联合嵌入及置换检验追踪多个语言代理的行为变化。

- **[2026-07 · conference month][Distance-based Debate] Beyond Correctness: Distance-Based Social Dynamics of Multi-Agent Debate** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ha26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ha26a/ha26a.pdf) · [Code](https://github.com/nokpil/socialLLM)
  在可度量的网格答案空间中，拆分改对、改错与仍错误但更接近真值的修订。

- **[2026-07 · conference month][Evolved Constitutions] Evolving Interpretable Constitutions for Multi-Agent Coordination** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/kumar26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kumar26f/kumar26f.pdf)
  用可读且有优先级的行为规则组织合作与竞争，再通过演化选择规约。

- **[2026-07 · conference month][Biased Consensus] Emergence of Biased Consensus in Multi-Agent LLM Debates** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/okawa26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/okawa26a/okawa26a.pdf) · [Code](https://github.com/phys-ai/llm-biased-consensus)
  用有限群体统计模型解释微弱个体偏好如何在辩论中放大成一致。

- **[2026-07 · conference month][OG-MAR] Toward Culturally Aligned LLMs through Ontology-Guided Multi-Agent Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/seo26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/seo26a/seo26a.pdf)
  用调查本体约束多个价值人格，再以证据优先的裁决提示聚合答案。

- **[2026-07 · conference month][CyberJurors] CyberJurors: A Multi-Agent Simulation Task for E-Commerce Disputes Verdict** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/sun26v.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26v/sun26v.pdf) · [Code](https://github.com/YanhuiS/CyberJurors)
  以争点驱动的证据选择及先例规范，组织多轮异质陪审员模拟。

- **[2026-07 · conference month][Hanabi Cooperation] Sparks of Cooperative Reasoning: LLMs as Strategic Hanabi Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ramesh26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ramesh26a/ramesh26a.pdf) · [Code](https://app.primeintellect.ai/dashboard/environments/mahesh-ramesh/hanabi/files/nees3rw1f786tt0ojf1ef9m9/hanabi.py)
  在2–5人Hanabi中，每个位置是独立LLM实例，经合法线索和动作合作。Watson给基本状态，Sherlock增加引擎推导及概率推理提示，Mycroft让每位玩家自行维护跨轮推断。再以动作评级数据对4B模型开展SFT或GRPO，并测试混合骨干cross-play。

### 共享记忆与状态

- **[2026-12 · first submission][COS] Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.03504) · [PDF](https://arxiv.org/pdf/2612.03504) · [Code](https://github.com/yiranz624/COS)
  将编排写为可检查脚本，执行失败后重生控制流并保留有来源的任务事实。

- **[2026-11 · conference month][INMS] INMS: Memory Sharing for Large Language Model based Agents** [AACL 2026] [Paper](https://aclanthology.org/2026.aacl-long.108/) · [PDF](https://aclanthology.org/2026.aacl-long.108.pdf)
  让多个角色共享通过评分的问答经验并更新检索器；跨角色记忆收益与一般示例检索收益尚需分离。

- **[2026-11 · first submission][FIG-MAC] FIG-MAC: A Fine-grained Inspiration Graph Empowered Multi-Agent Collaboration for Automated Scientific Hypothesis Generation** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.33563) · [PDF](https://arxiv.org/pdf/2611.33563)
  以论文—研究问题—方案图谱检索灵感，组织多角色生成并审阅科学假设。

- **[2026-11 · first submission][Evidence Handoff] Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.22245) · [PDF](https://arxiv.org/pdf/2611.22245)
  逐阶段追踪矛盾事实从读取、worker报告到lead和最终报告的丢失。

- **[2026-11 · first submission][CRT] Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.41382) · [PDF](https://arxiv.org/pdf/2611.41382)
  将共享记忆的写入仲裁移到可回放中间层，允许保留未决冲突。

- **[2026-11 · first submission][MixUA / CrossLearnBench] Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.10439) · [PDF](https://arxiv.org/pdf/2611.10439)
  从各用户—agent的独立轨迹中提炼经验，按受益对象与可披露内容写入用户—agent对、用户、agent或全局范围；CrossLearnBench在既有agent任务上加入用户偏好与隐私探针。

- **[2026-10 · conference month][Gated-Memory Routing] Learning What to Retain: Gated-Memory Routing for Efficient Collaboration in Multi-Agent LLM Systems** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1735/) · [PDF](https://aclanthology.org/2026.emnlp-main.1735.pdf)
  联合学习写入、检索、角色、模型与停止决策，用选择性执行记忆压缩协调状态；费用主要采用参数量加权token代理。

- **[2026-10 · first submission][ScaleMAS] Scaling Multi-Agent Intelligence with Substrate-Centric Coordination** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.16120) · [PDF](https://arxiv.org/pdf/2610.16120)
  通过带引用的共享消息库和有界检索协调异步团队，降低全员广播的阅读负担。

- **[2026-10 · conference month][LatentMem] LatentMem: Customizing Latent Memory for Multi-Agent Systems** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.457/) · [PDF](https://aclanthology.org/2026.emnlp-main.457.pdf) · [Code](https://github.com/KANABOON1/LatentMem)
  从原始协作轨迹生成角色专属latent记忆，只训练composer以减轻文本经验过载。

- **[2026-10 · first submission][AMU / Lineage Governance] Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.07258) · [PDF](https://arxiv.org/pdf/2610.07258)
  把缓存结果的敏感源列血缘带到共享记忆检索门，另显式提示同名指标定义冲突。

- **[2026-10 · conference month][COLLABMEM] COLLABMEM: A Diagnostic Benchmark for Collaborative Memory Operations in Multi-Agent LLM Systems** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1194/) · [PDF](https://aclanthology.org/2026.emnlp-main.1194.pdf) · [Code](https://github.com/NLPerWS/COLLABMEM)
  固定团队轨迹、目标角色、回答模型和评价器，只更换记忆视图，诊断共享、一致性、权限、路由、冲突和压缩六项操作。TMS-GRAPH++按角色过滤图边，保留写入者及旧版本，并用权威键标注[CURRENT]；仅路由探针暴露专长登记表。

- **[2026-10 · conference month][DCA] Dynamic Context Allocation for Concurrent Multi-Agent LLMs** [EMNLP2026] [Paper](https://aclanthology.org/2026.emnlp-main.1785/) · [PDF](https://aclanthology.org/2026.emnlp-main.1785.pdf)
  Context Allocator在每轮并行Worker行动前编辑共享板，用WRITE、UPDATE、DELETE与SCOPE决定保留内容及角色可见性。固定容量按槽位计，最近编辑顺序控制淘汰；确定性接口追加Worker动作和环境反馈。主方法用MAGRPO联合训练Allocator与Worker，冻结Worker是单独消融。

- **[2026-09 · first submission][AIM / MUMBench] AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.12320) · [PDF](https://arxiv.org/pdf/2609.12320)
  将多人公共与私人记忆的CRUD、可见性和检索作为独立评测对象。

- **[2026-07 · conference month][EvoCF] EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chi26b/chi26b.pdf)
  从执行失败归纳符号约束，再用记忆约束的计划变异和候选排序改善具身团队分工。

- **[2026-07 · conference month][Tact / TRM] Great Minds Think Alike: Contextual Tacit Communication for Decentralized LLM-Agent Cooperation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pei26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26d/pei26d.pdf)
  把集中评价中发现的协作偏差蒸馏成规则记忆，供无对话的分布执行检索。

- **[2026-07 · conference month][MonoScale] MonoScale: Scaling Multi-Agent System with Monotonic Improvement** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/shao26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26e/shao26e.pdf)
  扩展agent池前做能力熟悉任务，并保守更新路由记忆，降低新成员冷启动回退。

- **[2026-07 · conference month][MOSAIC] Mosaic: Runtime-Efficient Multi-Agent Embodied Planning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/panchal26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/panchal26b/panchal26b.pdf)
  用agent相对坐标记忆支撑行动提议，再以ILP选择满足联合约束的动作。

- **[2026-07 · conference month][E-mem] E-mem: Multi-Agent Based Episodic Context Reconstruction for LLM Agent Memory** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26ee.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ee/wang26ee.pdf) · [Code](https://github.com/dog-last/E-mem)
  保留重叠原始片段，按多路检索激活小模型，再把带时间证据交给主模型。

- **[2026-07 · first submission][StateFuse] StateFuse: Deterministic Conflict-Preserving Memory for Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2607.05844) · [PDF](https://arxiv.org/pdf/2607.05844) · [Code](https://github.com/nZiben/statefuse)
  在标准OpSet合并之上，显式暴露冲突、语义撤回与只读投影仲裁。

- **[2026-07 · conference month][Learning to Share] Learning to Share: Selective Memory for Efficient Parallel Agentic Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fioresi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf)
  用训练得到的准入控制器，选择性共享并行团队的任务内中间结果。

- **[2026-07 · conference month][DataSeer] DataSeer: A Manager-Centric Collaborative Multi-Agent Framework with Multi-Branch Reasoning for Automated Insight Discovery** [ACL 2026 Findings] [Paper](https://aclanthology.org/2026.findings-acl.787/) · [PDF](https://aclanthology.org/2026.findings-acl.787.pdf)
  Manager管理短期执行观察与长期计划/反思，向Planner检索记忆并动态改写动作提示；Planner迭代设定子目标，Executor在每个子目标开始时重置历史。两条发现分支由Manager汇总，后续分支还可利用已有发现。

### 领域协作与模型互补

- **[2026-10 · conference month][Agent-as-Peer-Debriefer] Agent-as-Peer-Debriefer: A Multi-Agent Framework with Perspective-Based Refinement for Qualitative Analysis** [EMNLP2026] [Paper](https://aclanthology.org/2026.emnlp-main.369/) · [PDF](https://aclanthology.org/2026.emnlp-main.369.pdf) · [Code](https://github.com/NenRinCake/Agent-as-Peer-Debriefer)
  Hierarchical Coding Agent依次生成代码、子主题与主题，同时给出解释和单次自反思memo；三个独立Peer-Debriefing Agent分别按理论、数据和应用视角执行Keep、Rename、Reassign、Merge、Split。每阶段三种视角产生可选结构，实验分别评价各视角，跨阶段混合与多智能体辩论留作后续。


[![按模型与数据集保留最优视角的选择条件](assets/figures/peer-debriefer-fig-04.png)](assets/figures/peer-debriefer-fig-04.png)

**按模型与数据集保留最优视角的选择条件。** Agent-as-Peer-Debriefer图4比较基线与每个模型—数据集组合中从完整结果表挑出的最佳视角。三个完整面板分别为ScrumRQ1、ScrumRQ2和UCSB；阅读匹配率时应同时查看各视角结果及研究者选择规则。

图4 · Zhimin Lin et al. · [Paper](https://aclanthology.org/2026.emnlp-main.369/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-07 · conference month][HetMedAgent] Why Specialist Models Still Matter: A Heterogeneous Multi-Agent Paradigm for Medical Artificial Intelligence** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26cb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26cb/wang26cb.pdf)
  将专科诊断模型的发现与置信度组织为证据，由通用LLM融合并按不确定性转交人工。

- **[2026-07 · conference month][BACO] Optimizing Diversity and Quality through Base-Aligned Model Collaboration** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wang26jo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26jo/wang26jo.pdf) · [Code](https://github.com/YichenZW/base-align-collab)
  按不确定性与词类在基础模型及对齐模型间切换，调节生成多样性和质量。

- **[2026-07 · conference month][BFS-Prover-V2] BFS-Prover-V2: Scaling up Multi-Turn Off-Policy RL and Multi-Agent Tree Search for LLM Step-Provers** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/xin26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xin26d/xin26d.pdf) · [Code](https://github.com/ByteDance-Seed/BFS-Prover-V2)
  规划者分解Lean引理，多个证明者集中竞争同一子目标并共享已验收证明。

- **[2026-07 · conference month][AutoMS] AutoMS: Multi-Agent Evolutionary Search for Cross-Physics Inverse Microstructure Design** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhao26bh.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26bh/zhao26bh.pdf) · [Code](https://github.com/tuple1126/AutoMS)
  把语义目标解析与跨物理数值搜索分层，通过生成模型和有限元模拟闭环设计微结构。

- **[2026-07 · conference month][EngiAgent] EngiAgent: Fully Connected Coordination of LLM Agents for Solving Open-ended Engineering Problems with Feasible Solutions** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhou26bx.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhou26bx/zhou26bx.pdf) · [Code](https://github.com/AI4Engi/EngiAgent)
  将工程模型的语义、约束与数值结果分开验收，再按失败类型回送对应角色。

- **[2026-06 · first submission][KG-MoA Summarization] A Training-Free Mixture-of-Agents Framework for Multi-Document Summarization using LLMs and Knowledge Graphs** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.03867) · [PDF](https://arxiv.org/pdf/2606.03867)
  用抽取、知识图谱社区摘要和自修订摘要三路生成，再按元数据和一致性融合。

## 资源入口

- [benchmarks](docs/benchmarks.md)
- [collaboration-evaluation](docs/collaboration-evaluation.md)
- [communication](docs/communication.md)
- [credit-assignment](docs/credit-assignment.md)
- [development](docs/development.md)
- [evaluation](docs/evaluation.md)
- [implementation](docs/implementation.md)
- [mechanism-diagnostics](docs/mechanism-diagnostics.md)
- [memory-state](docs/memory-state.md)
- [orchestration](docs/orchestration.md)
- [paper-notes](docs/paper-notes.md)
- [research-map](docs/research-map.md)
- [scientific-discovery](docs/scientific-discovery.md)
- [scope](docs/scope.md)
- [timeline](docs/timeline.md)
- [training](docs/training.md)

- [release-access](docs/release-access.md)
