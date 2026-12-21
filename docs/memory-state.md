[返回论文目录](../README.md)

# 共享什么状态：经验、工件、执行记录与缓存

把长期经验与一次任务的工作状态分开，才能判断多agent是否真的互补，或只是拿到了更多上下文。

| 方法 | 状态与时间尺度 | 写入/检索或控制 | 结果 | 局限 |
| --- | --- | --- | --- | --- |
| [Generative Agents](https://arxiv.org/abs/2304.03442) | 个体观察、反思、计划；两游戏日 | 新近/重要/相关联合检索，递归反思 | 信息传播1→13人，12邀请仅5到场 | 目标是可信行为；消融访谈基于同一完整轨迹。 |
| [MetaGPT](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) | 当前项目PRD/设计/代码工件 | 角色按前置依赖订阅共享池 | 执行反馈提高测试通过，亦增加token | 格式正确不保证工件语义/需求一致。 |
| [INMS](https://aclanthology.org/2026.aacl-long.108/) | 跨角色Prompt-Answer经验；交互扩充 | rubric门槛、前3例检索与持续检索器更新 | 领域池优于简单全域混池；部分F1低于BM25 | 没有独立拆开自生成和跨agent经验贡献。 |
| [Gated-Memory Routing](https://aclanthology.org/2026.emnlp-main.1735/) | 当前轨迹筛选后的角色/模型/响应记录 | 学习写门、独立检索门、GRU停机 | HumanEval89.84 vs full-history89.06且费用代理更低 | 保持agent上限而非实际计算一致；参数量加权费用与API价格分别解释。 |
| [EvoCF](https://proceedings.mlr.press/v306/chi26b.html) | 跨trial转移经验+归纳符号规则 | 检索K5约束变异并排序联合行动 | SR.84 vs.72，但269.76秒 vs166.43秒 | 更少高层步数不等更快；K10和4agent有回退。 |
| [ScaleMAS](https://arxiv.org/abs/2610.16120) | 任务内append-only带引用消息库 | BM25相关性+引用权重，search/visit每次≤8 | 128agent只扩展FATE/CA；CA宽松召回不罚多报 | 引用热度非真值，单次有界不等总费有界。 |
| [Concurrency Control · Position](https://proceedings.mlr.press/v306/yang26dy.html) | 共享可变文件/黑板/mailbox | 锁/乐观提交/MVCC/同步屏障设计 | 立场论文，量化例子来自被引用工作 | 隔离与回滚语义独立于记忆检索相关性。 |
| [Tact / TRM](https://proceedings.mlr.press/v306/pei26d.html) | 跨任务静态Tacit Rule Memory | 离线拟合偏置→规则；在线检索只读 | CWAH符号53.1步vs60.2；视觉未全胜 | 候选代理值保证不传递为LLM遵从/真实环境最优。 |
| [MonoScale](https://proceedings.mlr.press/v306/shao26e.html) | 随成员池扩展的路由规则 | 新agent成功/失败轨迹蒸馏及保守候选 | GAIA10worker55.15 vs无记忆42.42 | 先付能力熟悉成本；部署分布漂移会破坏理论假设。 |
| [EvoMAS](https://proceedings.mlr.press/v306/hu26bg.html) | 跨查询配置池和经验摘要 | 选择/演化后跨worker共享状态 | 固定骨干与动态模型池分别报 | 历史顺序、共享池规模、搜索预算影响可比性。 |
| [COS](https://arxiv.org/abs/2612.03504) | 同一任务跨重编排保留事实/冲突/来源 | EvidenceAgent审阅，FactFlow记录显式读写 | 增加轮数能恢复失败，也会改坏已有正确答案 | 存储审阅状态不等事实为真；不等跨任务长期技能。 |
| [FIG-MAC](https://arxiv.org/abs/2611.33563) | 论文—研究问题—方案的灵感图 | RGCN关系预测+图路径/向量检索 | 来源多样性.650、来源调整新颖性.535 | 结构检索收益≠验证假设成立；新颖性指标本身有偏。 |
| [LatentMem](https://aclanthology.org/2026.emnlp-main.457/) | 历史轨迹bank与角色专属8 latent token | top1检索，LMPO训练composer、骨干冻结 | QwenAutoGen53.61→62.75；训练双H200约15h | 对文本记忆节省不等比无记忆更便宜；需模型内部接口。 |
| [Evidence Handoff](https://arxiv.org/abs/2611.22245) | 一次文档任务中的两端冲突证据 | 跟踪Source→Worker→Lead→Final及Same/Split | 强制委派来源50.2→68.7%，识别16.2→13.2% | Required同时改变分片/委派/权限；不能独立识别数量因果。 |
| [AIM / MUMBench](https://arxiv.org/abs/2609.12320) | 跨用户PUBLIC/PRIVATE记忆与CRUD生命周期 | 所有权限制、谓词索引、去重、逐条LLM重排 | 严格58.8% vs状态放宽70.5%，可见性95% | 分类错标仍会影响权限；尚非跨agent并发同步/冲突修复证据。 |
| [CRT](https://arxiv.org/abs/2611.41382) | 同一键的active/pending/archived事实与lineage | 验证来源、外部信任、加锁、接近时弃权 | QACC覆盖89.49→20.61%，错误覆盖率12.19→3.92% | 降低错误以弃权为代价；串行确定不等并发标签收敛或真值保证。 |
| [MOSAIC](https://proceedings.mlr.press/v306/panchal26b.html) | agent相对目标位置及动作历史 | ASM更新后提议候选、ILP约束选择 | LLaMAR成功.59→.69、757.9→554.1秒 | 可靠定位与已编码约束前提；ReAct token增加11.5%。 |
| [E-mem](https://proceedings.mlr.press/v306/wang26ee.html) | 保留重叠原文与摘要的情节片段 | 多路检索并集，小模型局部取证、主模型合并 | LoCoMo F1 54.17 vs GAM45.31，OpenDomain不敌Mem0 | 不丢原文不保证转述/推理正确；按助手/主token价比报告费用。 |
| [StateFuse](https://arxiv.org/abs/2607.05844) | 不可变操作日志、冲突与语义撤回 | 标准OpSet union；resolver只改投影 | 282冲突题与平坦多值准确相同，冲突表面可见 | 语义句柄契约与并发合并可核，不证明事实真或普遍准确增益。 |
| [AMU / Lineage Governance](https://arxiv.org/abs/2610.07258) | 缓存数值的源列与过滤逻辑 | 敏感列权限检查，安全候选优先，否则授权新算 | reuse95.8→82.6/81.5%；43对hash精度.651 | 完整血缘和授权fallback是证明前提；九往返不证明生产安全。 |
| [GateMem](https://arxiv.org/abs/2606.18829) | 多人共享池与删除请求生命周期 | 认证请求者、授权/越权/遗忘三类检查 | 91episode、2218checkpoint；无方法三目标都强 | MGS是边际率乘积；删除后不恢复不等物理数据擦除。 |
| [Learning to Share](https://proceedings.mlr.press/v306/fioresi26a.html) | 单任务三团队共享摘要键/原始输出值 | 0.6B准入控制器；被取用与结果奖励 | GAIA47.9→49.1；全共享44.2 | 临时任务记忆不等长期技能；秒数和印刷百分比不一致，保留原始时长。 |
| [KG-MoA Summarization](https://arxiv.org/abs/2606.03867) | 抽取、图谱社区与自修订摘要 | AMF元数据权重作为融合提示 | MultiNews全55.0，去Extractor44.8最低 | 多路证据与调用预算有混杂；词面指标不证明无事实幻觉。 |
| [DataSeer](https://aclanthology.org/2026.findings-acl.787/) | Manager管理短期执行观察与长期计划/反思，向Planner检索记忆并动态改写动作提示；Planner迭代设定子目标，Executor在每个子目标开始时重置历史。两条发现分支由Manager汇总，后续分支还可利用已有发现。 | 主表使用DeepSeek-V3-250324，温度0；附录另列GPT-4o设置，Aime沿用其默认模型。Planner最多10轮、每子目标Executor最多10步，2条分支，长期记忆top-5，自评分接纳阈值.7；记忆合并相似度阈值也为.7，两者对象不同。GPT-4o-2024-11-20评价两次取均值。 | InsightBench表1洞见/摘要平均分为.5117/.6048，对照最佳分别.4311/.5417；InsightEval表2为.5537/.6901，对照最佳.4937/.6257。去Manager–Planner–Executor协作后，InsightBench摘要降为.5011。InsightEval Hard摘要去分支为.6685，完整系统.6683。 | 表2洞见均值.5537与正文.5460不同，比较采用具名表值；各难度加权未明确，保留印刷汇总。两分支含信息传递，独立采样假设需另核。自评和LLM合并不提供事实或因果鉴定；增加分支与循环也增加token和时延。 |
| [COLLABMEM](https://aclanthology.org/2026.emnlp-main.1194/) | 固定团队轨迹、目标角色、回答模型和评价器，只更换记忆视图，诊断共享、一致性、权限、路由、冲突和压缩六项操作。TMS-GRAPH++按角色过滤图边，保留写入者及旧版本，并用权威键标注[CURRENT]；仅路由探针暴露专长登记表。 | 先手写角色/权限/事件及金标准，再生成自然语言轨迹。主回答器gpt-4o-mini，另测Claude-3.5-Haiku、Qwen2.5-72B及Llama3.1-70B。区分受控机制重写与官方SDK的role/role+team适配。Strict重新要求值、来源及时间证据；核心置信区间采用场景聚类bootstrap。 | gpt-4o-mini核心Loose为85.7，Graph-Shared 81.2、Letta SDK role+team 74.3；五设置均分69.6，对照Graph 67.1。Strict为52.9，Graph 53.0、Oracle 68.7。Qwen-72B下TMS-GRAPH为86.6，高于完整方法85.1。 | 控制轨迹有利于定位记忆层问题，真实部署的规划与工具行为需另测。SDK行对应最小透明共享策略。主文“全部四骨干最佳”与Qwen表格有差异，应采用表格。Oracle的C6也仅49.4，且作者承认当前C6压缩度量有限，避免把它解释成纯检索上界。 |

## 接口、预算与评价条件

| 研究 | 机制 | 协议 | 结果 | 比较条件 |
| --- | --- | --- | --- | --- |
| [DCA](https://aclanthology.org/2026.emnlp-main.1785/) | Context Allocator在每轮并行Worker行动前编辑共享板，用WRITE、UPDATE、DELETE与SCOPE决定保留内容及角色可见性。固定容量按槽位计，最近编辑顺序控制淘汰；确定性接口追加Worker动作和环境反馈。主方法用MAGRPO联合训练Allocator与Worker，冻结Worker是单独消融。 | CoopHumanEval与MultiWebGen各含两个Worker，CRM按BANT四项分解为四个Worker；每轮先编辑板再并行执行，固定三轮。LoRA秩32、alpha32、dropout0，五次独立运行。CoopHumanEval以前16题测试、其余训练；MultiWebGen为80/20/20任务；CRM按顺序70/10/20条线索划分。 | CoopHumanEval为80.0±2.8，对CoLLM-CC 73.8±2.8；MultiWebGen为51.7±0.5，对MAGRPO 35.5±0.6。冻结Worker为67.5/40.7。Web随机SCOPE降至23.5、广播为40.0。CRM三轮串行11.80秒/24次生成、并行5.05秒/24次、DCA 8.50秒/27次。 | 上下文编辑可改善接口一致性，也增加Allocator调用；延迟应同时与串行和纯并行对照。CRM更强单智能体角色提示GPT-5.5达49.0，与4B DCA持平，8B DCA为54.0。已有框架被适配到固定并发接口，结论覆盖当前2/4 Worker及同任务分布迁移。板的可见性控制不提供形式化隐私保证。 |
