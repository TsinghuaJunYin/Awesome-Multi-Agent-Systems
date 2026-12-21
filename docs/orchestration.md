[返回论文目录](../README.md)

# 结构与编排：优化什么、何时优化

先区分接口/SOP、离线搜索与执行中学习路由。相同agent数量上限并不等于相同推理、搜索或训练费用。

| 方法 | 决策对象 | 获得反馈的时机 | 关键比较条件 | 证据边界 |
| --- | --- | --- | --- | --- |
| [MetaGPT](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) | 角色SOP、工件依赖与订阅 | 执行测试后修订代码 | GPT4+工具，软件比较7项 | 结构化不是无幻觉保证；541秒/31255token。 |
| [AutoGen](https://arxiv.org/abs/2308.08155) | 回复函数、工具/人工、下一发言者 | 逐条会话响应 | 原版模型与工具不同，当前源码已演进 | ALFWorld三agent收益包含额外知识与计算。 |
| [Puppeteer](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html) | 执行中下一agent/终止 | 轨迹质量与费用REINFORCE | Titan/Mimas、Mono/异构分开，含70B策略初始化 | Mimas训练后部分任务下降；循环是观察相关。 |
| [MASS](https://arxiv.org/abs/2502.02533) | 局部提示→拓扑→全局提示 | 离线验证集搜索 | 每拓扑3评估、10候选、最多10agent | 提示优化与拓扑收益均有消融；不是纯增agent。 |
| [Grammar Search](https://aclanthology.org/2026.acl-long.75/) | 文法模块串接与强制覆盖采样 | 离线验证集搜索 | 30搜索候选，每验证题5次，AFlow20轮 | 候选生成零LLM成本，验证每有效候选$8.37。 |
| [GTD](https://aclanthology.org/2026.acl-long.1764/) | 按任务条件生成稀疏邻接图 | 离线代理标签，推理50步去噪 | 50题预执行/约40万token一次性成本 | 并非执行中图演化；非关键节点失效试验有限。 |
| [Gated-Memory Routing](https://aclanthology.org/2026.emnlp-main.1735/) | 下一角色/骨干、读写门、何时停止 | 每题6轨迹组相对效用 | 冻结五骨干，最多6步，不同实际深度 | 参数量加权费用不是实际通用部署价格。 |
| [MaAS](https://proceedings.mlr.press/v267/zhang25bi.html) | 查询条件的分层算子分布+early exit | MC执行反馈+文本梯度 | MATH617子集；优化$3.38、部署$.42 | 分布搜索不同于单任务内动态重排。 |
| [MAGE](https://proceedings.mlr.press/v306/zhao26af.html) | 联合节点表示与边的score扩散 | 300图标签训能量、成功图训去噪 | 4o-mini；50去噪步、能量代理、另执行团队 | 低代理能量不是已证真实全局最优。 |
| [RADAR](https://proceedings.mlr.press/v306/zhang26ji.html) | effective-size控制掩码/恢复 | 重建+子采样真实任务utility | 主表5agent；初始化多种3/4节点图 | 式10分母印刷不完整；固定源码对调整后logits归一。 |
| [HieraMAS](https://proceedings.mlr.press/v306/yao26h.html) | 角色内模型混合+整图分类 | 先训LLM selector，再GCN图打分 | 200预生成DAG、2proposer；路由方法额外模型池 | 不是任意图生成；HumanEval++未胜全部基线。 |
| [MAS-Architect](https://proceedings.mlr.press/v306/huang26by.html) | 声明拓扑/schema/guard，分离节点实现 | 教师执行过滤SFT→SAPO | 30B编排+4B驱动；2533是输入token | LLM审计不保证无shortcut；部分对照骨干不同。 |
| [AgentConductor](https://proceedings.mlr.press/v306/wang26fk.html) | YAML层DAG，同实例失败后重新编排 | 4500样本SFT→多轮GRPO | 3B编排+4o-mini执行，最多2轮 | APPS主表领先最强基线7.5个百分点，非正文14.6。 |
| [MASPOB](https://proceedings.mlr.press/v306/hong26l.html) | 固定DAG中的组合prompt | GAT预测+椭球探索项+坐标搜索 | 50验证执行/方法、测试3次 | 提示域与拓扑固定；更复杂图并不更优。 |
| [AOrchestra](https://proceedings.mlr.press/v306/ruan26e.html) | 按需生成(I,C,T,M)子agent | 逐次委派；另有SFT/提示路由优化 | 10×50步vs500步；Terminal70、SWE100子集 | DeepSeek SWE76&lt;mini-SWE84；步上限不等全部计算。 |
| [EvoMAS](https://proceedings.mlr.press/v306/hu26bg.html) | 配置角色/提示/模型/工具/图联合演化 | 跨查询共享池、LLM judge和轨迹经验 | 元模型+评价+执行总约29M token | 固定模型/动态模型池区分，跨查询池与8worker次序有影响。 |
| [MAS-Orchestra](https://proceedings.mlr.press/v306/ke26c.html) | 一次生成完整agent/flow编排 | 最终正确性GRPO，执行器冻结 | 五结构轴合成MASBENCH；公开Avg@8 | 强执行器缩小MAS收益；训练和结构作用不可混淆。 |
| [Competence-Aware](https://arxiv.org/abs/2610.13144) | 能力指纹调节角色和边 | 探针/重复试验监督，图用REINFORCE | 240独立训练题≠240调用；14骨干×10重复 | 对齐题数不等离线模型预算；AQuA未胜CARD。 |
| [MonoScale](https://proceedings.mlr.press/v306/shao26e.html) | 扩员后更新路由记忆 | 约50新任务×4计划熟悉能力 | 3→10worker；干净/故障池分别测 | 单调保证需精确保守lift及总体目标，非每个有限样本必涨。 |
| [OMAC](https://proceedings.mlr.press/v306/li26bf.html) | 角色能力、新成员、全局/逐步参与及通信边五轴 | 训练集候选对比与逐轴优化 | 默认4/7agent、3候选×3轮；旧GPT3.5骨干 | 训练搜索和部署推理费用分列，不把节点变强都归因于拓扑。 |
| [MAS Component Attribution](https://proceedings.mlr.press/v306/kim26ba.html) | 固定角色、计划、检索、记忆与迭代 | 工程执行及排行榜反馈 | 75历史+25新竞赛、24h A100、3种子 | 固定流水线更贵且更弱；不推广为所有团队都无用。 |
| [GoAgent](https://arxiv.org/abs/2603.19677) | 组内固定模板、组选择与组间边 | 离线候选图执行→教师图SFT | GPT4组池、GPT4o执行，40/60训练query | 条件瓶颈压图特征，不是运行期恶意消息过滤；离线搜索费用另计。 |
| [Multi²](https://proceedings.mlr.press/v306/park26h.html) | 共享骨干、角色独立LoRA | 高层SFT，低层离线Q/V到在线重放 | Qwen/Mistral/Llama，主体pass@1 | Llama ScienceWorld OOD退步，Reflexion pass@6不能当同预算。 |
| [MulFCoder](https://proceedings.mlr.press/v306/wu26an.html) | UI元素绑定、子树任务、框架契约 | 轻量门控触发局部PATCH | 截图同骨干，另加UIED/OCR与修复调用 | CSR是实际构建；CLIP仅成功子集；模块不都由LLM实现。 |
| [GAPG / Device–Cloud](https://proceedings.mlr.press/v306/fang26d.html) | 本地完成或unknown请求云端 | 分组RL联合解题与求助策略 | 云模型固定，主比较云上限30%，超额回本地 | 条件本地准确受筛题影响；短本地输出不等系统总token减少。 |
| [SDR](https://proceedings.mlr.press/v306/miao26b.html) | 回答后决定是否升级远程模型 | 本地hidden回归远程相对收益 | SQuAD归一AUC.9165，时延模拟 | 本地生成已支付；AUC不等准确率，多远程美元需估计输出长度。 |
| [CARL](https://aclanthology.org/2026.emnlp-main.2214/) | 完整协作协议或SOLO | 15%探针、DR派生目标、预测下界 | Math效用.61，CHR.08；Code300/100分母分列 | 收缩后非DR；下界预测随机执行差，不是CATE置信界。 |
| [EngiAgent](https://proceedings.mlr.press/v306/zhou26bx.html) | 语义/建模/执行失败的回送角色 | 错误历史与强制角色切换 | GPT4o可行64.15 vs固定47.17 | GPT4o时间/token反而增加；可执行、原题约束可行和文本评分分开。 |
| [DataSeer](https://aclanthology.org/2026.findings-acl.787/) | Manager管理短期执行观察与长期计划/反思，向Planner检索记忆并动态改写动作提示；Planner迭代设定子目标，Executor在每个子目标开始时重置历史。两条发现分支由Manager汇总，后续分支还可利用已有发现。 | 主表使用DeepSeek-V3-250324，温度0；附录另列GPT-4o设置，Aime沿用其默认模型。Planner最多10轮、每子目标Executor最多10步，2条分支，长期记忆top-5，自评分接纳阈值.7；记忆合并相似度阈值也为.7，两者对象不同。GPT-4o-2024-11-20评价两次取均值。 | InsightBench表1洞见/摘要平均分为.5117/.6048，对照最佳分别.4311/.5417；InsightEval表2为.5537/.6901，对照最佳.4937/.6257。去Manager–Planner–Executor协作后，InsightBench摘要降为.5011。InsightEval Hard摘要去分支为.6685，完整系统.6683。 | 表2洞见均值.5537与正文.5460不同，比较采用具名表值；各难度加权未明确，保留印刷汇总。两分支含信息传递，独立采样假设需另核。自评和LLM合并不提供事实或因果鉴定；增加分支与循环也增加token和时延。 |
| [CollabCoder](https://aclanthology.org/2026.findings-acl.1393/) | 规划、编码和调试角色共同分析计划、代码与二者对齐。CDM以固定信任权重.4/.3/.3聚合诊断，决定改计划或改代码；RT保存跨轮调试策略，避免在错误计划下反复局部修补。置信和一致性分数由一次LLM调用联合生成。 | Seed-Coder-8B、Qwen2.5-Coder-32B、GPT-4o-mini；CollabCoder最多5轮，MapCoder/CodeSIM为5计划×5调试，ThinkCoder为1×20。另给API预算曲线。调试只用公开样例，最终在隐藏测试执行；零样本Pass@1可包含迭代调试。 | GPT-4o-mini四基础测试平均83.25，CodeSIM81.52；LiveCodeBench41.96%、xCodeEval47.16%，CodeSIM36.61%/42.45%。竞赛任务每题15155.93输入、4491.37输出token，12.27次调用，对照20907.82/13151.10、17.16次。Qwen去CDM平均82.50降至77.91，去RT为80.74。 | 同骨干并不自动匹配总预算；保留等API曲线及各自迭代设置。样例反馈无法覆盖全部边界，附录存在对题意过度约束后持续失败的案例。LiveCodeBench切片及时间范围依本文版本说明；历史题预训练污染未由样例/隐藏测试分离完全消除。 |

## 接口、预算与评价条件

| 研究 | 机制 | 协议 | 结果 | 比较条件 |
| --- | --- | --- | --- | --- |
| [Agent-as-Peer-Debriefer](https://aclanthology.org/2026.emnlp-main.369/) | Hierarchical Coding Agent依次生成代码、子主题与主题，同时给出解释和单次自反思memo；三个独立Peer-Debriefing Agent分别按理论、数据和应用视角执行Keep、Rename、Reassign、Merge、Split。每阶段三种视角产生可选结构，实验分别评价各视角，跨阶段混合与多智能体辩论留作后续。 | 使用GPT-5、DeepSeek-V3.2和Qwen3.5-Plus，提示不含人类代码few-shot。单次编码与无视角Self-Refine为对照，后者只在GPT-5完成。结果按Scrum的39份访谈或UCSB的10份访谈平均；ScrumRQ1/RQ2是同一访谈集合上的两个研究问题。 | GPT-5在ScrumRQ1的Match Rate为基线23.6%、Self-Refine32.3%、Theory44.4%、Applied46.9%；Data的Recall为88.2%，基线70.6%。UCSB主题级GPT-5的Match Rate由基线80.0%变为Theory64.5%、Applied76.7%、Data78.1%，同时Data Recall从40.0%升至60.0%。 | 视角提供可控的覆盖、参考对齐和代码多样性权衡。结果展示最佳视角时需同时给完整表，部分视角或抽象层级指标会下降；人类参考匹配不等于所有有效解释的正确率。Self-Refine消融仅覆盖GPT-5，未建立其他模型同预算结论；人类选取、跨阶段混合、完整token/延迟成本与抽样不确定性另需评价。 |
