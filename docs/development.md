[返回论文目录](../README.md)

# 发展重点与时间线

首次提交、arXiv修订与会议时间分开。ICML2026会期为7月；PMLR页面公开日期另列，不混作首次预印本时间。

| 时间 | 代表路线 | 发展重点 |
| --- | --- | --- |
| 2023-04 → UIST2023-10 | Generative Agents | 记忆/反思/计划支撑社会行为可信度；社会模拟与求解任务分开。 |
| 2023-08 → ICLR2024-05 | MetaGPT / AutoGen | SOP工件与可编程会话提供两种接口，执行反馈与人类/工具参与成为比较条件。 |
| 2024-04 → AACL2026-11 | INMS | 跨角色经验共享与检索器更新；首挂2024不能写成2026首次提出。 |
| 2025-02 → ICLR2026-04 | MASS | 先优化角色提示，再做有益拓扑搜索与全局优化。 |
| 2025-02 → ICML2025-07 | MaAS | 从搜索单个固定团队，转为学习按查询采样和早退的结构分布。 |
| 2025-05 → NeurIPS2025-12 | Puppeteer | 按执行状态和成本学习下一agent，转向动态选择与终止。 |
| 2025-07 ACL | VirSci | 把科研团队构建、候选生成、独立检索投票与摘要修订分成阶段；人评关联支持代理而非真实新实验。 |
| 2025-11—12 → ICML/ACL2026-07 | LatentMAS / Interlat / Grammar Search | KV/hidden两条通信路线及受约束模块搜索；访问和训练条件各异。 |
| 2026-01 → ICML2026-07 | L²-VMAS | 把视觉与推理轨迹分池，外部训练门控与短latent注入；不归为免训练。 |
| 2026-02 → EMNLP2026-10 | LatentMem | 从同构文字经验转向角色条件latent记忆；composer后训练与bank在线更新分开。 |
| 2026-02 → ICML2026-07 | AgentConductor | 离线训小编排器，在同一实例执行失败后生成新YAML拓扑。 |
| 2026-03 → 修订2026-06 | CCPO / SEPO | 角色信用下沉至奖励构造层，与GRPO/GSPO优化器区分；反事实评估产生额外成本。 |
| 2026-03 → 修订2026-10 | C3 / Trace Is the State | 从整团队消融转向恢复同决策前缀的消息反事实；明确完整状态条件，并用独立续跑审计估计器。 |
| 2026-03—05 | GoAgent / Temporal–Structural Credit | 把图搜索单位提升为组，或固定结构交替优化角色/聚合提示，两类反馈对象不同。 |
| 2026-05 arXiv | Coordination Layer | 固定信息入口与模型，分解架构、预测校准和总费用；小样本下保留统计不确定性。 |
| 2026-06 → EMNLP2026-10 | StreamMA | 从完整输出交接转为步骤流水，定义不同计时口径和失效条件。 |
| 2026-06—07 | GateMem / StateFuse | 记忆从检索准确扩展到权限、遗忘、冲突表面与撤回，治理与任务正确性拆开。 |
| 2026-06作者稿 | KG-MoA Summarization | 抽取、图谱社区与自修订输出融合，AMF是提示级权重；正式期刊身份与所读作者版本日期分列。 |
| 2026-07 ICML | OMAC / Component Attribution | 可优化轴细化的同时，用组件开关检验固定角色是否真有独立收益。 |
| 2026-07 ICML | ProtocolBench / HeraSys / ScaleSim | 协议、工作流和缓存层分别处理部署摩擦，系统提速不能直接当准确率提升。 |
| 2026-07 ICML | Decrypto / Biased Consensus / Debate Diagnostics | 同伴建模、偏共识与过程质量补充最终答案指标，保留一致与正确的差别。 |
| 2026-07 ICML | TRUCE / CORE / PrivAct / StitchCUDA / LLawCo | 轨迹反馈分配到规则、伙伴恢复、隐私偏好与工具技能，明确训练开销和负例。 |
| 2026-07 ICML / ACL Findings | Search-R2 / Learning to Share / Debate2Create / MAC-Reasoner | 训练修订、临时共享、物理闭环和符号证据分别解决不同瓶颈，不以角色数量解释所有收益。 |
| 2026-07 ICML → 2026-10接收稿 | E-mem / AgentWebBench / AMU | 证据局部读取、网站边界与衍生源列权限；九往返可行性与规模验证不混淆。 |
| 2026-07 ICML；论文集2026-09 | EvoMAS / MAS-Orchestra / MonoScale / MASPO | 系统搜索、完整编排训练、扩员路由记忆与联合提示优化分化；成本要覆盖搜索和熟悉阶段。 |
| 2026-07 正式会议 | MAGE / RADAR / HieraMAS / MAS-Architect / MASPOB | 细化图生成、结构冗余、模型池、声明式实现和固定图提示组合；不同搜索空间不硬拼均值。 |
| 2026-07 正式会议 | CoLLM / TeamTR / DECOR / LMNet | 从只增加测试角色转为训练协作接口、critic/分布控制及可微通信；分别核资源与理论条件。 |
| 2026-09 → 11 | AgentWorld / ZSC / CollabBench / HiddenBench | 评测从结果聚合延伸到事实披露、陌生伙伴、情感互动和长程因果贡献；正式状态与arXiv版本分别记。 |
| 2026-09 → 修订2026-11 | Local / Global Agreement | 分开测局部有序与全局共识，不把意见一致当任务准确性。 |
| 2026-09-26 | Theory of Scene | 公共角色和场景耦合支撑无通信分工；保留异构与部分可观测边界。 |
| 2026-09—10 | AIM / MASBench-PO | 用多用户CRUD和部分可见协作拆解记忆/协议/路由；局部费用指标明确。 |
| 2026-10 EMNLP / Findings | CARL / MAS-TTS / AgentAuditor | 协作从是否扩大转向是否值得、怎样分配预算、如何保留正确少数；单体与聚合费用单独计量。 |
| 2026-10 EMNLP Findings | MACRO-LLM / Tacit Coordination | 有通信的邻域提案与无通信焦点协调分开；增加推理长度不自动改善群体行为。 |
| 2026-10 arXiv | ACTS / Competence-Aware | 按角色和估计能力调节参与及通信，显式区分训练查询数与模型调用预算。 |
| 2026-10-12 | ScaleMAS | 从agent间广播转向有界读取的共享引用底座；团体规模与完整成本一起看。 |
| 2026-11 | Evidence Handoff / CRT | 从读取更多走向能否保留冲突两端、是否需要弃权，以及串行与并发状态区别。 |
| 2026-11 → 12 arXiv | FIG-MAC / COS | 图结构文献证据与可重生脚本的任务记忆并行推进；假设新颖性与科学基准正确性分别验证。 |
| 2026-11-30 | Communication in Games | 沟通在不同互惠制度下可修复合作，也可放大搭便车与欺骗。 |
| 2026-12 | LatentCommBench | 在小模型受控协议中加入消息反事实干预与实际载荷，追问接收者是否真正利用消息。 |
| 2026正式论文集 | AgentAsk / GTD / DITS / MA-Mesh / GMR / PAC / MAS-Bench / BusMA / Seed Alignment | 边缘修复、共享状态和验证协议细化；首次日期未知的条目按正式年月记录，不反推。 |

## 逐篇时间

| 首次预印本 | arXiv修订 | 会议/条目年月 | 论文集页面日期 | 论文 |
| --- | --- | --- | --- | --- |
| 2023-04-07 | 2023-08-06 | 2023-10 · UIST 2023 | — | [Generative Agents](https://arxiv.org/abs/2304.03442) |
| 2023-08-01 | 2024-11-01 | 2024-05 · ICLR 2024 | 2024-05-31 | [MetaGPT](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) |
| 2023-08-16 | 2023-10-03 | 2023-08 · arXiv 2023 | — | [AutoGen](https://arxiv.org/abs/2308.08155) |
| 2024-04-15 | 2026-10-04 | 2026-11 · AACL 2026 | 2026-11 | [INMS](https://aclanthology.org/2026.aacl-long.108/) |
| 2025-02-04 | 2026-01-31 | 2026-04 · ICLR 2026 | — | [MASS](https://arxiv.org/abs/2502.02533) |
| 2025-02-06 | 2025-06-09 | 2025-07 · ICML 2025 | 2025-10-06 | [MaAS](https://proceedings.mlr.press/v267/zhang25bi.html) |
| 2025-05-26 | 2025-10-21 | 2025-12 · NeurIPS 2025 | 2026-04-23 | [Puppeteer](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html) |
| — | — | 2025-07 · ACL 2025 | 2025-7 | [VirSci](https://aclanthology.org/2025.acl-long.1368/) |
| 2025-11-12 | 2026-07-13 | 2026-07 · ACL 2026 | 2026-7 | [Interlat](https://aclanthology.org/2026.acl-long.1248/) |
| 2025-11-25 | 2026-08-03 | 2026-07 · ICML 2026 | 2026-09-29 | [LatentMAS](https://proceedings.mlr.press/v306/zou26k.html) |
| 2025-12-16 | 2025-12-16 | 2026-07 · ACL 2026 | 2026-7 | [Grammar Search](https://aclanthology.org/2026.acl-long.75/) |
| 2026-01-31 | 2026-06-05 | 2026-07 · ICML 2026 | 2026-09-29 | [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) |
| 2026-02-03 | 2026-03-09 | 2026-10 · EMNLP 2026 | 2026-10 | [LatentMem](https://aclanthology.org/2026.emnlp-main.457/) |
| 2026-02-19 | 2026-02-19 | 2026-07 · ICML 2026 | 2026-09-29 | [AgentConductor](https://proceedings.mlr.press/v306/wang26fk.html) |
| 2026-03-06 | 2026-10-07 | 2026-03 · arXiv 2026 | — | [C3 / Trace Is the State](https://arxiv.org/abs/2603.06859) |
| 2026-03-20 | — | 2026-03 · arXiv 2026 | — | [GoAgent](https://arxiv.org/abs/2603.19677) |
| 2026-03-23 | 2026-06-11 | 2026-03 · arXiv 2026 | — | [CCPO / SEPO](https://arxiv.org/abs/2603.21563) |
| 2026-05-05 | — | 2026-05 · arXiv 2026 | — | [Coordination Layer](https://arxiv.org/abs/2605.03310) |
| 2026-05-28 | — | 2026-05 · arXiv 2026 | — | [Temporal–Structural Credit](https://arxiv.org/abs/2605.30227) |
| 2026-06-02 | 2026-06-23 | 2026-06 · arXiv 2026 | — | [KG-MoA Summarization](https://arxiv.org/abs/2606.03867) |
| 2026-06-03 | 2026-10-27 | 2026-10 · EMNLP 2026 | 2026-10 | [StreamMA](https://aclanthology.org/2026.emnlp-main.244/) |
| 2026-06-17 | — | 2026-06 · arXiv 2026 | — | [GateMem](https://arxiv.org/abs/2606.18829) |
| — | — | 2026-07 · ACL Findings 2026 | 2026-7 | [PAC-Bench](https://aclanthology.org/2026.findings-acl.1552/) |
| — | — | 2026-07 · ACL Findings 2026 | 2026-7 | [MAS-Bench / CAMOC](https://aclanthology.org/2026.findings-acl.1698/) |
| — | — | 2026-07 · ACL 2026 | 2026-7 | [GTD](https://aclanthology.org/2026.acl-long.1764/) |
| — | — | 2026-07 · ACL 2026 | 2026-7 | [AgentAsk](https://aclanthology.org/2026.acl-long.1294/) |
| — | — | 2026-07 · ACL 2026 | 2026-7 | [DITS](https://aclanthology.org/2026.acl-long.296/) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [DECOR](https://proceedings.mlr.press/v306/chen26gp.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Zero-cost Cooperation](https://proceedings.mlr.press/v306/yadav26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Concurrency Control · Position](https://proceedings.mlr.press/v306/yang26dy.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [EvoCF](https://proceedings.mlr.press/v306/chi26b.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [BPD](https://proceedings.mlr.press/v306/wu26cc.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [CoLLM-CC / DC](https://proceedings.mlr.press/v306/liu26k.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MAGE](https://proceedings.mlr.press/v306/zhao26af.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [TeamTR](https://proceedings.mlr.press/v306/xie26o.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MOC](https://proceedings.mlr.press/v306/guan26i.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [HieraMAS](https://proceedings.mlr.press/v306/yao26h.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MASPOB](https://proceedings.mlr.press/v306/hong26l.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [RADAR](https://proceedings.mlr.press/v306/zhang26ji.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MAS-Architect](https://proceedings.mlr.press/v306/huang26by.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Architecture & Security](https://proceedings.mlr.press/v306/hagag26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [LMNet](https://proceedings.mlr.press/v306/wu26bg.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Agent Primitives](https://proceedings.mlr.press/v306/jin26c.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [EvoMAS](https://proceedings.mlr.press/v306/hu26bg.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [HiddenBench](https://proceedings.mlr.press/v306/li26ej.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MAS-Orchestra](https://proceedings.mlr.press/v306/ke26c.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Expertise Gap](https://proceedings.mlr.press/v306/pappu26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Tact / TRM](https://proceedings.mlr.press/v306/pei26d.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [AOrchestra](https://proceedings.mlr.press/v306/ruan26e.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MonoScale](https://proceedings.mlr.press/v306/shao26e.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MAS-ProVe](https://proceedings.mlr.press/v306/venkataramani26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [CollabBench](https://proceedings.mlr.press/v306/qian26c.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [CoopEval](https://proceedings.mlr.press/v306/tewolde26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MASPO](https://proceedings.mlr.press/v306/wang26ew.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [RedDebate](https://proceedings.mlr.press/v306/asad26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [TDKPS](https://proceedings.mlr.press/v306/bridgeford26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [ProtocolBench](https://proceedings.mlr.press/v306/du26l.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Distance-based Debate](https://proceedings.mlr.press/v306/ha26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MAS Component Attribution](https://proceedings.mlr.press/v306/kim26ba.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Evolved Constitutions](https://proceedings.mlr.press/v306/kumar26f.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [OMAC](https://proceedings.mlr.press/v306/li26bf.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [HeraSys](https://proceedings.mlr.press/v306/li26fz.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Decrypto](https://proceedings.mlr.press/v306/lupu26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Biased Consensus](https://proceedings.mlr.press/v306/okawa26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [ScaleSim](https://proceedings.mlr.press/v306/pan26k.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MOSAIC](https://proceedings.mlr.press/v306/panchal26b.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Debate Diagnostics](https://proceedings.mlr.press/v306/pitre26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [UMAD](https://proceedings.mlr.press/v306/qiao26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Strat-Reasoner](https://proceedings.mlr.press/v306/he26u.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [StitchCUDA](https://proceedings.mlr.press/v306/li26jc.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MCCE](https://proceedings.mlr.press/v306/ran26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Multi²](https://proceedings.mlr.press/v306/park26h.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Representation–Interaction](https://proceedings.mlr.press/v306/potter26b.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [E-mem](https://proceedings.mlr.press/v306/wang26ee.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [OpenDeception](https://proceedings.mlr.press/v306/wu26p.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [MulFCoder](https://proceedings.mlr.press/v306/wu26an.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [TRUCE](https://proceedings.mlr.press/v306/wu26bp.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [FusionRoute](https://proceedings.mlr.press/v306/xiong26p.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [AcMAS](https://proceedings.mlr.press/v306/xu26ax.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [TIPEX](https://proceedings.mlr.press/v306/xu26bb.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Near-Benign Defense](https://proceedings.mlr.press/v306/zhang26jb.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [AgentWebBench](https://proceedings.mlr.press/v306/zhong26n.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [LLawCo](https://proceedings.mlr.press/v306/zhou26i.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Debate with Images](https://proceedings.mlr.press/v306/fang26f.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [CORE](https://proceedings.mlr.press/v306/mishra26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [PrivAct](https://proceedings.mlr.press/v306/cheng26o.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [GAPG / Device–Cloud](https://proceedings.mlr.press/v306/fang26d.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Critic–Reasoner](https://proceedings.mlr.press/v306/chen26et.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Search-R2](https://proceedings.mlr.press/v306/he26o.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Retro-Expert](https://proceedings.mlr.press/v306/li26gs.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [SDR](https://proceedings.mlr.press/v306/miao26b.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Online Collaboration Calibration](https://proceedings.mlr.press/v306/noorani26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Debate2Create](https://proceedings.mlr.press/v306/qiu26c.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [OG-MAR](https://proceedings.mlr.press/v306/seo26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [CyberJurors](https://proceedings.mlr.press/v306/sun26v.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [HetMedAgent](https://proceedings.mlr.press/v306/wang26cb.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [BACO](https://proceedings.mlr.press/v306/wang26jo.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [BFS-Prover-V2](https://proceedings.mlr.press/v306/xin26d.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [AutoMS](https://proceedings.mlr.press/v306/zhao26bh.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Learning to Share](https://proceedings.mlr.press/v306/fioresi26a.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [Upward Deception](https://proceedings.mlr.press/v306/guo26k.html) |
| — | — | 2026-07 · ICML 2026 | 2026-09-29 | [EngiAgent](https://proceedings.mlr.press/v306/zhou26bx.html) |
| — | — | 2026-07 · Findings of ACL 2026 | 2026-7 | [MAC-Reasoner](https://aclanthology.org/2026.findings-acl.233/) |
| — | — | 2026-07 · ACL 2026 Findings | 2026-07 | [DataSeer](https://aclanthology.org/2026.findings-acl.787/) |
| — | — | 2026-07 · ACL 2026 Findings | 2026-07 | [CollabCoder](https://aclanthology.org/2026.findings-acl.1393/) |
| — | — | 2026-07 · ICML 2026 | — | [Hanabi Cooperation](https://proceedings.mlr.press/v306/ramesh26a.html) |
| — | — | 2026-07 · ICML 2026 | — | [MARS-SQL](https://proceedings.mlr.press/v306/yang26dh.html) |
| 2026-07-07 | — | 2026-07 · arXiv 2026 | — | [StateFuse](https://arxiv.org/abs/2607.05844) |
| 2026-09-11 | — | 2026-09 · arXiv 2026 | — | [AIM / MUMBench](https://arxiv.org/abs/2609.12320) |
| 2026-09-25 | — | 2026-09 · arXiv 2026 | — | [AgentWorld](https://arxiv.org/abs/2609.31590) |
| 2026-09-26 | 2026-09-26 | 2026-09 · arXiv 2026 | — | [Theory of Scene](https://arxiv.org/abs/2609.32939) |
| 2026-09-27 | 2026-11-11 | 2026-09 · arXiv 2026 | — | [Local / Global Agreement](https://arxiv.org/abs/2609.35885) |
| — | — | 2026-10 · EMNLP 2026 | 2026-10 | [MA-Mesh](https://aclanthology.org/2026.emnlp-main.1443/) |
| — | — | 2026-10 · EMNLP 2026 | 2026-10 | [Alignment Propagation](https://aclanthology.org/2026.emnlp-main.218/) |
| — | — | 2026-10 · EMNLP 2026 | 2026-10 | [Gated-Memory Routing](https://aclanthology.org/2026.emnlp-main.1735/) |
| — | — | 2026-10 · Findings of EMNLP 2026 | 2026-10 | [MAS-TTS / M500](https://aclanthology.org/2026.findings-emnlp.427/) |
| — | — | 2026-10 · EMNLP 2026 | 2026-10 | [CARL](https://aclanthology.org/2026.emnlp-main.2214/) |
| — | — | 2026-10 · Findings of EMNLP 2026 | 2026-10 | [MACRO-LLM](https://aclanthology.org/2026.findings-emnlp.979/) |
| — | — | 2026-10 · EMNLP 2026 | 2026-10 | [AgentAuditor / ACPO](https://aclanthology.org/2026.emnlp-main.2642/) |
| — | — | 2026-10 · Findings of EMNLP 2026 | 2026-10 | [Tacit Coordination / Focal Points](https://aclanthology.org/2026.findings-emnlp.2015/) |
| — | — | 2026-10 · EMNLP 2026 | 2026-10 | [MASCOT](https://aclanthology.org/2026.emnlp-main.878/) |
| — | — | 2026-10 · EMNLP 2026 | 2026-10 | [COLLABMEM](https://aclanthology.org/2026.emnlp-main.1194/) |
| 2026-10-03 | 2026-11-04 | 2026-10 · arXiv 2026 | — | [MASBench-PO](https://arxiv.org/abs/2610.04672) |
| 2026-10-05 | — | 2026-10 · arXiv 2026 | — | [AMU / Lineage Governance](https://arxiv.org/abs/2610.07258) |
| 2026-10-09 | — | 2026-10 · arXiv 2026 | — | [Competence-Aware](https://arxiv.org/abs/2610.13144) |
| 2026-10-12 | 2026-10-12 | 2026-10 · arXiv 2026 | — | [ScaleMAS](https://arxiv.org/abs/2610.16120) |
| 2026-10-19 | — | 2026-10 · arXiv 2026 | — | [ACTS](https://arxiv.org/abs/2610.25851) |
| — | — | 2026-11 · AACL 2026 | 2026-11 | [BusMA](https://aclanthology.org/2026.aacl-long.31/) |
| 2026-11-04 | — | 2026-11 · arXiv 2026 | — | [ZSC / CFD](https://arxiv.org/abs/2611.06409) |
| 2026-11-17 | 2026-11-18 | 2026-11 · arXiv 2026 | — | [Evidence Handoff](https://arxiv.org/abs/2611.22245) |
| 2026-11-25 | — | 2026-11 · arXiv 2026 | — | [FIG-MAC](https://arxiv.org/abs/2611.33563) |
| 2026-11-30 | 2026-11-30 | 2026-11 · arXiv 2026 | — | [Communication in Games](https://arxiv.org/abs/2611.40554) |
| 2026-11-30 | — | 2026-11 · arXiv 2026 | — | [CRT](https://arxiv.org/abs/2611.41382) |
| 2026-12-02 | — | 2026-12 · arXiv 2026 | — | [COS](https://arxiv.org/abs/2612.03504) |
| 2026-12-02 | — | 2026-12 · arXiv 2026 | — | [LatentCommBench](https://arxiv.org/abs/2612.03355) |
| — | — | 2026-10 · EMNLP2026 | 2026-10 | [DCA](https://aclanthology.org/2026.emnlp-main.1785/) |
| — | — | 2026-07 · ACL2026 | 2026-07 | [ExtAgents](https://aclanthology.org/2026.acl-long.468/) |
| — | — | 2026-07 · ACL2026 | 2026-07 | [MHGPO](https://aclanthology.org/2026.acl-long.1399/) |
| — | — | 2026-10 · EMNLP2026 | 2026-10 | [Agent-as-Peer-Debriefer](https://aclanthology.org/2026.emnlp-main.369/) |
| — | — | 2026-10 · EMNLP2026 | 2026-10 | [Delegated Misalignment](https://aclanthology.org/2026.emnlp-main.398/) |
