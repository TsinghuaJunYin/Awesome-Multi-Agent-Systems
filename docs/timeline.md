# 论文时间线

[返回论文目录](../README.md)

首次预印本、会期与论文集日期分别记录；首次日期未知时保留空值。

| 首次预印本 / 会期 | 论文 | 方法重点 |
| --- | --- | --- |
| 2023-04-07 / 2023-10 | [Generative Agents](paper-notes.md#2023-04-generative-agents) | 自然语言记忆、反思和层次计划支持25agent社会模拟；行为可信度与团队求解正确率应分别评价。 |
| 2023-08-01 / 2024-05 | [MetaGPT](paper-notes.md#2023-08-metagpt) | 把软件SOP、结构化工件和发布订阅消息池用于角色协作，并用执行反馈修代码；可执行等级与测试通过率分开评价。 |
| 2023-08-16 /  | [AutoGen](paper-notes.md#2023-08-autogen) | 以可对话agent和回复函数组织模型、工具与人工协作，提供可复用控制流；框架支持能力不等协作机制的统一证明。 |
| 2024-04-15 / 2026-11 | [INMS](paper-notes.md#2024-04-inms) | 让多个角色共享通过评分的问答经验并更新检索器；跨角色记忆收益与一般示例检索收益尚需分离。 |
| 2025-02-04 / 2026-04 | [MASS](paper-notes.md#2025-02-mass) | 先优化模块提示，再搜索有益拓扑，最后联合优化整条工作流；提示质量应先于堆叠agent数量。 |
| 2025-02-06 / 2025-07 | [MaAS](paper-notes.md#2025-02-maas) | 学习按查询采样团队结构的supernet分布，以早退与算子更新分配不同难度的推理资源。 |
| 2025-05-26 / 2025-12 | [Puppeteer](paper-notes.md#2025-05-puppeteer) | 集中式可学习编排器按执行状态挑选下个agent并决定停止；训练后协作图更紧凑，但并非各任务都获益。 |
| — / 2025-07 | [VirSci](paper-notes.md#2025-07--发表-virsci) | 围绕科研想法依次组队、讨论、生成候选、检索评新颖性并投票修订摘要。 |
| 2025-11-12 / 2026-07 | [Interlat](paper-notes.md#2025-11-interlat) | 训练接收方及通信适配器理解隐状态，再训练发送方压缩消息；异构可行性与免训练KV共享是不同路线。 |
| 2025-11-25 / 2026-07 | [LatentMAS](paper-notes.md#2025-11-latentmas) | 同骨干agent用隐状态递推与逐层KV工作记忆传递协作，免额外训练；输出token减少与完整计算减少需分开。 |
| 2025-12-16 / 2026-07 | [Grammar Search](paper-notes.md#2025-12-grammar-search) | 以输入/输出类型约束可组合模块，用强制覆盖采样搜索工作流，减少无效代码候选；主要开销仍在验证集执行。 |
| 2026-01-31 / 2026-07 | [L²-VMAS](paper-notes.md#2026-01-l²-vmas) | 区分视觉感知与推理latent记忆，以不确定性触发、学习门控和短latent注入替代每轮全文转述。 |
| 2026-02-03 / 2026-10 | [LatentMem](paper-notes.md#2026-02-latentmem) | 从原始协作轨迹生成角色专属latent记忆，只训练composer以减轻文本经验过载。 |
| 2026-02-19 / 2026-07 | [AgentConductor](paper-notes.md#2026-02-agentconductor) | 用执行反馈训练3B编排器生成YAML分层DAG，并在同一编程实例内重新组织团队。 |
| 2026-03-06 /  | [C3 / Trace Is the State](paper-notes.md#2026-03-c3--trace-is-the-state) | 在可恢复的完整轨迹前缀上替换消息并续跑，以同上下文备选的留一均值分配信用。 |
| 2026-03-20 /  | [GoAgent](paper-notes.md#2026-03-goagent) | 先固定协作小组内部模板，再自回归预测组间图，用任务条件瓶颈正则化图特征。 |
| 2026-03-23 /  | [CCPO / SEPO](paper-notes.md#2026-03-ccpo--sepo) | 将移除Thinker的反事实结果或受验证器锚定的自/互评，转成角色专属训练信号。 |
| 2026-05-05 /  | [Coordination Layer](paper-notes.md#2026-05-coordination-layer) | 固定模型与信息入口，把五种协作架构的预测误差、校准和实际计算费用放在一起比较。 |
| 2026-05-28 /  | [Temporal–Structural Credit](paper-notes.md#2026-05-temporalstructural-credit) | 用逐轮聚合状态和跨轮共享角色提示，分别定位角色与聚合器的弱环节。 |
| 2026-06-02 /  | [KG-MoA Summarization](paper-notes.md#2026-06-kg-moa-summarization) | 用抽取、知识图谱社区摘要和自修订摘要三路生成，再按元数据和一致性融合。 |
| 2026-06-03 / 2026-10 | [StreamMA](paper-notes.md#2026-06-streamma) | 按推理步骤立即转发，流水化下游审查；收益取决于前段/后段质量、缓存价格和并发条件。 |
| 2026-06-17 /  | [GateMem](paper-notes.md#2026-06-gatemem) | 在多人共享记忆中同时测授权效用、越权披露和删除后恢复。 |
| — / 2026-07 | [PAC-Bench](paper-notes.md#2026-07--发表-pac-bench) | 评测不同拥有者agent在私有信息约束下完成共同任务，同时报告任务、隐私与联合通过率。 |
| — / 2026-07 | [MAS-Bench / CAMOC](paper-notes.md#2026-07--发表-mas-bench--camoc) | 用分布式排序隔离协作一致性，比较广播、P2P与共享KV；CAMOC结构化消息和提交，但并非所有设置都增益。 |
| — / 2026-07 | [GTD](paper-notes.md#2026-07--发表-gtd) | 以代理奖励引导图扩散，为任务生成稀疏通信图；离线拓扑试验与在线代理误差决定成本收益。 |
| — / 2026-07 | [AgentAsk](paper-notes.md#2026-07--发表-agentask) | 在消息交接边缘学习何时、向谁提出简短澄清，保持原编排；增益伴随额外澄清成本。 |
| — / 2026-07 | [DITS](paper-notes.md#2026-07--发表-dits) | 以验证任务收益筛选多智能体MCTS偏好数据，再迭代SFT/DPO；高轨迹回报与高训练价值并不等同。 |
| — / 2026-07 | [DECOR](paper-notes.md#2026-07--发表-decor) | 把搜索分成规划、过滤与回答三种共享参数角色，以团队答案和角色局部奖励联合训练。 |
| — / 2026-07 | [Zero-cost Cooperation](paper-notes.md#2026-07--发表-zero-cost-cooperation) | 用自动请求与自动履约拆分协作意愿和任务执行能力；免费分享也不能保证更强模型更合作。 |
| — / 2026-07 | [Concurrency Control · Position](paper-notes.md#2026-07--发表-concurrency-control--position) | 把共享可变状态中的过期读取、丢失更新和消息失同步，转化为显式隔离、冲突检测与回滚设计问题。 |
| — / 2026-07 | [EvoCF](paper-notes.md#2026-07--发表-evocf) | 从执行失败归纳符号约束，再用记忆约束的计划变异和候选排序改善具身团队分工。 |
| — / 2026-07 | [BPD](paper-notes.md#2026-07--发表-bpd) | 把多轮消息展开为时间DAG，用带符号边的反向贡献定位异常agent并剪掉其出边。 |
| — / 2026-07 | [CoLLM-CC / DC](paper-notes.md#2026-07--发表-collm-cc--dc) | 把完整回复作为动作，用集中或分散critic训练语言协作，部署时各agent保留私有历史与独立推理。 |
| — / 2026-07 | [MAGE](paper-notes.md#2026-07--发表-mage) | 联合生成节点表示与通信边，用学得的成本/效用能量梯度引导图扩散采样。 |
| — / 2026-07 | [TeamTR](paper-notes.md#2026-07--发表-teamtr) | 每更新一个成员后重新采样当前团队轨迹，配合token KL信赖域控制顺序训练的陈旧分布偏移。 |
| — / 2026-07 | [MOC](paper-notes.md#2026-07--发表-moc) | 让下游直接看到多跳上游原文，再按语义和拓扑合并，减少逐跳转述的信息衰减。 |
| — / 2026-07 | [HieraMAS](paper-notes.md#2026-07--发表-hieramas) | 同时选择角色内的提案者/综合者模型，与角色间的整图拓扑，避免把最强骨干分给所有位置。 |
| — / 2026-07 | [MASPOB](paper-notes.md#2026-07--发表-maspob) | 在固定团队DAG上联合选提示，用拓扑感知GAT预测和UCB式探索分配昂贵验证预算。 |
| — / 2026-07 | [RADAR](paper-notes.md#2026-07--发表-radar) | 用同角色邻居的有效规模度量结构冗余，指导节点掩码顺序与反向节点/边生成。 |
| — / 2026-07 | [MAS-Architect](paper-notes.md#2026-07--发表-mas-architect) | 把声明式拓扑、条件边和全局状态接口，与每个节点的具体实现分开生成和训练。 |
| — / 2026-07 | [Architecture & Security](paper-notes.md#2026-07--发表-architecture--security) | 固定任务与评分，拆开角色/工具分配、通信拓扑和记忆可见性，评测能力提升是否伴随安全退化。 |
| — / 2026-07 | [LMNet](paper-notes.md#2026-07--发表-lmnet) | 把语言模型作为可复用计算节点，用可训练seq2seq边传递dense表示，只监督最终输出。 |
| — / 2026-07 | [Agent Primitives](paper-notes.md#2026-07--发表-agent-primitives) | 把审阅、投票和规划执行封装成可复用latent协作模块，再按任务组合。 |
| — / 2026-07 | [EvoMAS](paper-notes.md#2026-07--发表-evomas) | 在跨查询共享池中演化角色、模型、提示、工具和通信拓扑。 |
| — / 2026-07 | [RelayCaching](paper-notes.md#2026-07--发表-relaycaching) | 同骨干KV复用配合关键层重算与token纠偏，减少跨agent重复prefill。 |
| — / 2026-07 | [HiddenBench](paper-notes.md#2026-07--发表-hiddenbench) | 用共享信息误导、关键证据分散的Hidden Profile任务诊断集体推理失败。 |
| — / 2026-07 | [MAS-Orchestra](paper-notes.md#2026-07--发表-mas-orchestra) | 以最终任务奖励训练完整编排，并控制任务结构研究多agent何时有效。 |
| — / 2026-07 | [Expertise Gap](paper-notes.md#2026-07--发表-expertise-gap) | 把专家信息、专家身份与团队讨论分开，测量意见融合丢失了多少可用正确答案。 |
| — / 2026-07 | [Tact / TRM](paper-notes.md#2026-07--发表-tact--trm) | 把集中评价中发现的协作偏差蒸馏成规则记忆，供无对话的分布执行检索。 |
| — / 2026-07 | [CLSR / LSF](paper-notes.md#2026-07--发表-clsr--lsf) | 以多worker离线演化紧凑符号协议，再由router选择和组合推理表达。 |
| — / 2026-07 | [AOrchestra](paper-notes.md#2026-07--发表-aorchestra) | 用指令、上下文、工具、模型四元组按需创建子agent。 |
| — / 2026-07 | [MonoScale](paper-notes.md#2026-07--发表-monoscale) | 扩展agent池前做能力熟悉任务，并保守更新路由记忆，降低新成员冷启动回退。 |
| — / 2026-07 | [MAS-ProVe](paper-notes.md#2026-07--发表-mas-prove) | 在agent级或整轮级对多条续写做过程验证，系统比较验证器和上下文。 |
| — / 2026-07 | [CollabBench](paper-notes.md#2026-07--发表-collabbench) | 以多样队友画像测试任务效率和互动体验，并训练主动合作行为。 |
| — / 2026-07 | [CoopEval](paper-notes.md#2026-07--发表-coopeval) | 把合作机制和社会困境交叉设计，比较异构LLM群体如何维持合作。 |
| — / 2026-07 | [MASPO](paper-notes.md#2026-07--发表-maspo) | 按图依赖联合优化多agent提示，用局部有效但下游失配的案例驱动修正。 |
| — / 2026-07 | [RedDebate](paper-notes.md#2026-07--发表-reddebate) | 用外部安全反馈积累短期与长期记忆，比较三种辩论模式的安全改进。 |
| — / 2026-07 | [TDKPS](paper-notes.md#2026-07--发表-tdkps) | 用联合嵌入及置换检验追踪多个语言代理的行为变化。 |
| — / 2026-07 | [ProtocolBench](paper-notes.md#2026-07--发表-protocolbench) | 在相同工作负载上比较通信协议原生实现，再按模块约束选择协议。 |
| — / 2026-07 | [Distance-based Debate](paper-notes.md#2026-07--发表-distance-based-debate) | 在可度量的网格答案空间中，拆分改对、改错与仍错误但更接近真值的修订。 |
| — / 2026-07 | [MAS Component Attribution](paper-notes.md#2026-07--发表-mas-component-attribution) | 在机器学习工程任务上分解迭代、固定角色、计划、记忆与检索的独立贡献。 |
| — / 2026-07 | [Evolved Constitutions](paper-notes.md#2026-07--发表-evolved-constitutions) | 用可读且有优先级的行为规则组织合作与竞争，再通过演化选择规约。 |
| — / 2026-07 | [OMAC](paper-notes.md#2026-07--发表-omac) | 把角色能力与协作结构拆成五个优化轴，用正负候选对比迭代改进。 |
| — / 2026-07 | [HeraSys](paper-notes.md#2026-07--发表-herasys) | 将多个LLM工作流拆成细粒度DAG，共享等价子图并按剩余时间与关键节点调度。 |
| — / 2026-07 | [Decrypto](paper-notes.md#2026-07--发表-decrypto) | 以队友传暗号与对手拦截的张力，测试跨模型协作及对他人信念的建模。 |
| — / 2026-07 | [Biased Consensus](paper-notes.md#2026-07--发表-biased-consensus) | 用有限群体统计模型解释微弱个体偏好如何在辩论中放大成一致。 |
| — / 2026-07 | [ScaleSim](paper-notes.md#2026-07--发表-scalesim) | 根据agent距下一次调用的预计间隔，预取与驱逐LoRA和前缀缓存。 |
| — / 2026-07 | [MOSAIC](paper-notes.md#2026-07--发表-mosaic) | 用agent相对坐标记忆支撑行动提议，再以ILP选择满足联合约束的动作。 |
| — / 2026-07 | [Debate Diagnostics](paper-notes.md#2026-07--发表-debate-diagnostics) | 把参与、响应、影响集中与过早共识分开诊断，而非用最终一致概括讨论质量。 |
| — / 2026-07 | [UMAD](paper-notes.md#2026-07--发表-umad) | 拆分跨agent答案分歧与个体生成不稳定，用可验证奖励训练有效的信息利用。 |
| — / 2026-07 | [Strat-Reasoner](paper-notes.md#2026-07--发表-strat-reasoner) | 用可读对手预测和回报组成训练信号，学习轮流博弈中的战略推理。 |
| — / 2026-07 | [StitchCUDA](paper-notes.md#2026-07--发表-stitchcuda) | 以单轮生成/修复技能训练Coder，再嵌入编译、正确性与性能反馈的多角色循环。 |
| — / 2026-07 | [MCCE](paper-notes.md#2026-07--发表-mcce) | 交替用冻结API模型与可训练本地模型搜索分子，并从相近候选构建DPO偏好。 |
| — / 2026-07 | [Multi²](paper-notes.md#2026-07--发表-multi²) | 共享骨干、分开角色LoRA，以高层SFT和低层离线到在线RL连接子目标与动作。 |
| — / 2026-07 | [Representation–Interaction](paper-notes.md#2026-07--发表-representationinteraction) | 用跨模型表征相似度关联合作收益和头脑风暴新颖度，并控制同模型重复参与。 |
| — / 2026-07 | [E-mem](paper-notes.md#2026-07--发表-e-mem) | 保留重叠原始片段，按多路检索激活小模型，再把带时间证据交给主模型。 |
| — / 2026-07 | [OpenDeception](paper-notes.md#2026-07--发表-opendeception) | 以受控AI用户—AI欺骗者对话，分别训练意图文本分类器和相对信任评分器。 |
| — / 2026-07 | [MulFCoder](paper-notes.md#2026-07--发表-mulfcoder) | 把截图内容、布局树、框架契约和局部修复分开，减少前端跨框架生成失败。 |
| — / 2026-07 | [TRUCE](paper-notes.md#2026-07--发表-truce) | 将轨迹反馈定位到行为规则，以局部增删改更新提示并跨任务聚合。 |
| — / 2026-07 | [FusionRoute](paper-notes.md#2026-07--发表-fusionroute) | 每个token选择专家并叠加路由器自己的logits，用互补生成修正纯选路的局限。 |
| — / 2026-07 | [AcMAS](paper-notes.md#2026-07--发表-acmas) | 以正常轨迹的末层激活原型检测受污染代理，并对异常者再生成作激活纠偏。 |
| — / 2026-07 | [TIPEX](paper-notes.md#2026-07--发表-tipex) | 分开多解法副本探索与单副本内部DAG并行，测生成、筛选和调度的交互。 |
| — / 2026-07 | [Near-Benign Defense](paper-notes.md#2026-07--发表-near-benign-defense) | 用接近正常表征的污染测试嵌入防御，并比较置信度信号随传播衰减。 |
| — / 2026-07 | [AgentWebBench](paper-notes.md#2026-07--发表-agentwebbench) | 以用户代理和各网站内容代理，隔离去中心化选站、检索和证据合并的失败。 |
| — / 2026-07 | [LLawCo](paper-notes.md#2026-07--发表-llawco) | 从失败提炼可读协作规则，再为成功动作生成规则说明并微调具身代理。 |
| — / 2026-07 | [Debate with Images](paper-notes.md#2026-07--发表-debate-with-images) | 让双方在辩论中返回可重放图像标注，供裁判查看原图证据而非只读文字转述。 |
| — / 2026-07 | [CORE](paper-notes.md#2026-07--发表-core) | 在训练时把同题正确轨迹转给失败伙伴，以恢复奖励与探索鼓励互补正确。 |
| — / 2026-07 | [PrivAct](paper-notes.md#2026-07--发表-privact) | 将多角色分支轨迹的末端隐私/效用反馈向上均值传播，为verifier与refiner构造偏好。 |
| — / 2026-07 | [GAPG / Device–Cloud](paper-notes.md#2026-07--发表-gapg--devicecloud) | 把本地解题与请求云端帮助写进同一个策略，通过分组策略梯度与样本筛选联合训练。 |
| — / 2026-07 | [Critic–Reasoner](paper-notes.md#2026-07--发表-criticreasoner) | 同一模型先过滤背景并mask可疑答案，再按保留证据、mask或空上下文切换回答路径。 |
| — / 2026-07 | [Search-R2](paper-notes.md#2026-07--发表-search-r2) | 训练中定位搜索轨迹的早期偏离并截断重生，部署时移除修订器。 |
| — / 2026-07 | [Retro-Expert](paper-notes.md#2026-07--发表-retro-expert) | 由化学专用模型提供候选，再训练LLM选择、拒绝或生成候选外逆合成方案。 |
| — / 2026-07 | [SDR](paper-notes.md#2026-07--发表-sdr) | 先生成本地回答，再用中间隐状态预测远程相对收益，按预算选择保留或升级。 |
| — / 2026-07 | [Online Collaboration Calibration](paper-notes.md#2026-07--发表-online-collaboration-calibration) | 以用户定义的保真与补足规则，在线校准多轮协作的候选集合。 |
| — / 2026-07 | [Debate2Create](paper-notes.md#2026-07--发表-debate2create) | 将形态提案、控制批评与奖励生成置于模拟器闭环，按外部任务分数选择方案。 |
| — / 2026-07 | [OG-MAR](paper-notes.md#2026-07--发表-og-mar) | 用调查本体约束多个价值人格，再以证据优先的裁决提示聚合答案。 |
| — / 2026-07 | [CyberJurors](paper-notes.md#2026-07--发表-cyberjurors) | 以争点驱动的证据选择及先例规范，组织多轮异质陪审员模拟。 |
| — / 2026-07 | [HetMedAgent](paper-notes.md#2026-07--发表-hetmedagent) | 将专科诊断模型的发现与置信度组织为证据，由通用LLM融合并按不确定性转交人工。 |
| — / 2026-07 | [BACO](paper-notes.md#2026-07--发表-baco) | 按不确定性与词类在基础模型及对齐模型间切换，调节生成多样性和质量。 |
| — / 2026-07 | [BFS-Prover-V2](paper-notes.md#2026-07--发表-bfs-prover-v2) | 规划者分解Lean引理，多个证明者集中竞争同一子目标并共享已验收证明。 |
| — / 2026-07 | [AutoMS](paper-notes.md#2026-07--发表-automs) | 把语义目标解析与跨物理数值搜索分层，通过生成模型和有限元模拟闭环设计微结构。 |
| — / 2026-07 | [Learning to Share](paper-notes.md#2026-07--发表-learning-to-share) | 用训练得到的准入控制器，选择性共享并行团队的任务内中间结果。 |
| — / 2026-07 | [Upward Deception](paper-notes.md#2026-07--发表-upward-deception) | 以受控工具和资源失败，检验最终完成声明是否与实际执行一致。 |
| — / 2026-07 | [EngiAgent](paper-notes.md#2026-07--发表-engiagent) | 将工程模型的语义、约束与数值结果分开验收，再按失败类型回送对应角色。 |
| — / 2026-07 | [MAC-Reasoner](paper-notes.md#2026-07--发表-mac-reasoner) | 用符号求解结果构建可读证据，再由多角色修复和解释逻辑问题。 |
| — / 2026-07 | [DataSeer](paper-notes.md#dataseer) | Manager管理短期执行观察与长期计划/反思，向Planner检索记忆并动态改写动作提示；Planner迭代设定子目标，Executor在每个子目标开始时重置历史。两条发现分支由Manager汇总，后续分支还可利用已有发现。 |
| — / 2026-07 | [CollabCoder](paper-notes.md#collabcoder) | 规划、编码和调试角色共同分析计划、代码与二者对齐。CDM以固定信任权重.4/.3/.3聚合诊断，决定改计划或改代码；RT保存跨轮调试策略，避免在错误计划下反复局部修补。置信和一致性分数由一次LLM调用联合生成。 |
| — / 2026-07 | [Hanabi Cooperation](paper-notes.md#hanabi-cooperation) | 在2–5人Hanabi中，每个位置是独立LLM实例，经合法线索和动作合作。Watson给基本状态，Sherlock增加引擎推导及概率推理提示，Mycroft让每位玩家自行维护跨轮推断。再以动作评级数据对4B模型开展SFT或GRPO，并测试混合骨干cross-play。 |
| — / 2026-07 | [MARS-SQL](paper-notes.md#mars-sql) | 三个7B角色分别裁剪schema、交互生成SQL、验证轨迹。Grounder以GRPO学习表/列识别，Generator通过Think–Act–Observe及执行奖励训练；SFT Verifier按生成Yes的概率从候选中选轨迹，默认8条生成轨迹、每条8次验证。 |
| 2026-07-07 /  | [StateFuse](paper-notes.md#2026-07-statefuse) | 在标准OpSet合并之上，显式暴露冲突、语义撤回与只读投影仲裁。 |
| 2026-09-11 /  | [AIM / MUMBench](paper-notes.md#2026-09-aim--mumbench) | 将多人公共与私人记忆的CRUD、可见性和检索作为独立评测对象。 |
| 2026-09-25 /  | [AgentWorld](paper-notes.md#2026-09-agentworld) | 在开放游戏世界中测试3–20个异构角色的长程合作，并回溯成功所需动作。 |
| 2026-09-26 /  | [Theory of Scene](paper-notes.md#2026-09-theory-of-scene) | 在无通信、同质模型同时行动时，依据公共角色与任务耦合推导分工，分别处理必须分开与必须聚合的目标。 |
| 2026-09-27 /  | [Local / Global Agreement](paper-notes.md#2026-09-local--global-agreement) | 50agent环形实验表明局部意见有序不等全局共识，保度重连与增加推理努力改变的是不同统计量。 |
| — / 2026-10 | [MA-Mesh](paper-notes.md#2026-10--发表-ma-mesh) | 用韧性代理拦截消息、交叉反思并按角色替换失效agent；把输出纠错与运行故障恢复分开处理。 |
| — / 2026-10 | [Alignment Propagation](paper-notes.md#2026-10--发表-alignment-propagation) | 训练少数种子agent通过自然语言传播合作行为；广播环境与私下双边环境需要不同覆盖比例。 |
| — / 2026-10 | [Gated-Memory Routing](paper-notes.md#2026-10--发表-gated-memory-routing) | 联合学习写入、检索、角色、模型与停止决策，用选择性执行记忆压缩协调状态；费用主要采用参数量加权token代理。 |
| — / 2026-10 | [MAS-TTS / M500](paper-notes.md#2026-10--发表-mas-tts--m500) | 用协作轨迹微调角色模型，再由CEO按进度调整成员、轮数与生成预算。 |
| — / 2026-10 | [CARL](paper-notes.md#2026-10--发表-carl) | 用相对独立执行的成本收益及预测下界，决定是否启动协作。 |
| — / 2026-10 | [MACRO-LLM](paper-notes.md#2026-10--发表-macro-llm) | 在邻域受限信息下，结合语义协商、分组统计和执行后反思进行分散协调。 |
| — / 2026-10 | [AgentAuditor / ACPO](paper-notes.md#2026-10--发表-agentauditor--acpo) | 把多条轨迹合并成推理树，在分歧节点审计局部证据，保留正确少数。 |
| — / 2026-10 | [Tacit Coordination / Focal Points](paper-notes.md#2026-10--发表-tacit-coordination--focal-points) | 用无通信协调博弈检查模型是否选择共同焦点，以及更多推理是否有帮助。 |
| — / 2026-10 | [MASCOT](paper-notes.md#mascot) | 先以人格奖励训练说话者，再冻结说话者与模拟用户，训练导演选择下一位角色及交互策略。导演奖励结合完整轨迹的社会协作评价与发言多样性；两阶段把角色一致性和全局轮次决策分开优化。 |
| — / 2026-10 | [COLLABMEM](paper-notes.md#collabmem) | 固定团队轨迹、目标角色、回答模型和评价器，只更换记忆视图，诊断共享、一致性、权限、路由、冲突和压缩六项操作。TMS-GRAPH++按角色过滤图边，保留写入者及旧版本，并用权威键标注[CURRENT]；仅路由探针暴露专长登记表。 |
| 2026-10-03 /  | [MASBench-PO](paper-notes.md#2026-10-masbench-po) | 在信息分片下分别测协议、记忆和路由的贡献，明确消息费用与总推理费用。 |
| 2026-10-05 /  | [AMU / Lineage Governance](paper-notes.md#2026-10-amu--lineage-governance) | 把缓存结果的敏感源列血缘带到共享记忆检索门，另显式提示同名指标定义冲突。 |
| 2026-10-09 /  | [Competence-Aware](paper-notes.md#2026-10-competence-aware) | 从骨干能力指纹与当前查询预测能力，再决定角色参与和通信稀疏度。 |
| 2026-10-12 /  | [ScaleMAS](paper-notes.md#2026-10-scalemas) | 通过带引用的共享消息库和有界检索协调异步团队，降低全员广播的阅读负担。 |
| 2026-10-19 /  | [ACTS](paper-notes.md#2026-10-acts) | 用角色注意力选择有向通信对象，再用带拓扑的单调价值混合训练调度。 |
| — / 2026-11 | [BusMA](paper-notes.md#2026-11--发表-busma) | 共享总线允许worker直接讨论、质疑和澄清，Chair负责收敛；主实验串行激活，收益来自通信组织而非并行。 |
| 2026-11-04 /  | [ZSC / CFD](paper-notes.md#2026-11-zsc--cfd) | 区分自博弈与陌生伙伴交叉博弈，识别各自看似自然却不兼容的通信约定。 |
| 2026-11-17 /  | [Evidence Handoff](paper-notes.md#2026-11-evidence-handoff) | 逐阶段追踪矛盾事实从读取、worker报告到lead和最终报告的丢失。 |
| 2026-11-25 /  | [FIG-MAC](paper-notes.md#2026-11-fig-mac) | 以论文—研究问题—方案图谱检索灵感，组织多角色生成并审阅科学假设。 |
| 2026-11-30 /  | [Communication in Games](paper-notes.md#2026-11-communication-in-games) | 同一沟通渠道在可针对个体互惠的囚徒困境中修复合作，在不可排他的公共品中放大搭便车。 |
| 2026-11-30 /  | [CRT](paper-notes.md#2026-11-crt) | 将共享记忆的写入仲裁移到可回放中间层，允许保留未决冲突。 |
| 2026-12-02 /  | [COS](paper-notes.md#2026-12-cos) | 将编排写为可检查脚本，执行失败后重生控制流并保留有来源的任务事实。 |
| 2026-12-02 /  | [LatentCommBench](paper-notes.md#2026-12-latentcommbench) | 在统一参照与费用核算下测latent通信，并以反事实消息干预诊断内容利用。 |
| — / 2026-10 | [DCA](paper-notes.md#dca) | Context Allocator在每轮并行Worker行动前编辑共享板，用WRITE、UPDATE、DELETE与SCOPE决定保留内容及角色可见性。固定容量按槽位计，最近编辑顺序控制淘汰；确定性接口追加Worker动作和环境反馈。主方法用MAGRPO联合训练Allocator与Worker，冻结Worker是单独消融。 |
| — / 2026-07 | [ExtAgents](paper-notes.md#extagents) | Seeking Agents分块读取外部知识并同步排序消息，Reasoning Agent按1、2、4、8、全部消息逐步累积上下文。默认最多五次同步，KAR推理只在首次同步触发；QA由自判断可回答或迭代上限终止。长文档依赖消息评分，HotpotQA按检索优先级排序；逻辑带宽表示可访问智能体池。 |
| — / 2026-07 | [MHGPO](paper-notes.md#mhgpo) | Rewriter、Reranker和Answerer共享同一LLM骨干，用终端答案F1沿依赖关系反向平均传播，再加角色格式惩罚。MHGPO在同组不同局部输入的rollout间计算相对优势，免去critic；IS只保留同质组，FoF从首角色分叉，RR按角色随机分叉，FoF(os)增加终端采样。 |
| — / 2026-10 | [Agent-as-Peer-Debriefer](paper-notes.md#agent-as-peer-debriefer) | Hierarchical Coding Agent依次生成代码、子主题与主题，同时给出解释和单次自反思memo；三个独立Peer-Debriefing Agent分别按理论、数据和应用视角执行Keep、Rename、Reassign、Merge、Split。每阶段三种视角产生可选结构，实验分别评价各视角，跨阶段混合与多智能体辩论留作后续。 |
| — / 2026-10 | [Delegated Misalignment](paper-notes.md#delegated-misalignment) | 用单智能体、Principal–Subordinate委派和带工具委派三条件研究安全属性的组合。下属只看到委派指令，原始任务和上级推理不传递；上级默认包含任务完成压力。分别测上级有害委派、下属执行及动作接口，责任扩散与角色服从作为行为解释。 |
