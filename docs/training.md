[返回论文目录](../README.md)

# 协作训练：更新谁、用什么信用与什么轨迹

把训练团队协作与推理时增加角色分开。共享参数、独立actor和集中critic的成本/访问条件不同，理论条件也不同。

| 方法 | 训练对象 | 信用信号 | 轨迹/预算条件 | 证据边界 |
| --- | --- | --- | --- | --- |
| [DITS](https://aclanthology.org/2026.acl-long.296/) | 生成器/agent LoRA | 验证集单步扰动影响筛数据→DPO | 静态与动态workflow分开、验证仅20题 | 单步影响是局部启发式，不保证LLM全局最优。 |
| [CoLLM-CC / DC](https://proceedings.mlr.press/v306/liu26k.html) | 各独立actor+集中/分散critic | 回复级概率、TD团队return | critic可读全局训练状态，部署私有历史 | critic需收敛才有无偏结论；DC在代码上反而差。 |
| [TeamTR](https://proceedings.mlr.press/v306/xie26o.html) | 逐成员更新独立参数 | 组归一优势+tokenKL信赖域 | 每更新重采当前团队，额外约11%训练token | 轮流单活跃agent定理；证书含估计误差proxy。 |
| [DECOR](https://proceedings.mlr.press/v306/chen26gp.html) | 三种角色共享一个8B | 格式+F1/LJ团队+角色judge | 每角色组标准化、G8、top5×4搜索 | 训练和评测judge相同会偏好耦合；角色非3独立模型。 |
| [LMNet](https://proceedings.mlr.press/v306/wu26bg.html) | 共享节点+可训seq2seq边 | 只最终输出监督，端到端可微 | 先训边再联合；1/4/4/4/1结构14次前向 | 参数共享不等计算共享，16次SC非严格FLOPs匹配。 |
| [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 外部记忆compressor/gate | 三阶段RL记忆合成→路由→联合 | GQA训练、测试四视觉数据及多图视频 | 冻结VLM仍需训练，不能归入免训练潜空间通信。 |
| [MASPO](https://proceedings.mlr.press/v306/wang26ew.html) | 角色提示及交互上下文 | 局部/下游/最终偏好联合reward | 拓扑交错、beam刷新、失配案例回放；50题、Gemini优化评价，执行Qwen8B | 无权重更新仍有离线搜索费用；评分只是偏好代理。 |
| [UMAD](https://proceedings.mlr.press/v306/qiao26a.html) | 两个辩论模型的响应策略 | 可验证任务回报、同伴增益及NLL advantage权重 | 7500 MATH、两轮训练五轮测试、五评测种子 | 互信息只作条件理论；NLL和正确率增量是训练代理，强模型不必受益。 |
| [Strat-Reasoner](https://proceedings.mlr.press/v306/he26u.html) | 轮流博弈中的对手预测与战略推理 | 回报+自报CoT相似度，当前turn微采样 | Qwen3-4B；MiniHanabi80.19 vsMARSHAL77.14 | 候选都对同一主轨迹对手动作评分，不是反事实未来价值。 |
| [MCCE](https://proceedings.mlr.press/v306/ran26a.html) | API与本地分子搜索共同演化 | 相似窗口配高低预测分，DPO更新local | 五次重复，GPT4o+Qwen7B，50/32调用配比 | Top1更高但HV较低；预测药物指标非湿实验。 |
| [StitchCUDA](https://proceedings.mlr.press/v306/li26jc.html) | 生成与反馈修复两种原子技能 | 400样本、GRPO规则+rubric，部署多角色工具循环 | 32BCoder，GPT5.2规划/核验；四H200约20h | 15次取最佳、L3十题；程序speedup不含生成/训练端到端费用。 |
| [LLawCo](https://proceedings.mlr.press/v306/zhou26i.html) | 可读规则与具身协作行为 | 失败归纳规则，成功动作事后理由SFT | PARTNR-Dialog/TDW-MAT，四骨干 | 小模型仍可能输非通信/启发式；规则不是形式保证。 |
| [CORE](https://proceedings.mlr.press/v306/mishra26a.html) | 失败伙伴的同题恢复与互补正确 | 正确策略提示、dropout、探索与rescue奖励 | 每数据至多1000样本，测试不发提示 | Team oracle总候选更多，需非oracle选择；训练多微采样另计。 |
| [Search-R2](https://proceedings.mlr.press/v306/he26o.html) | Actor与MetaRefiner共享参数 | 截断早期偏离后重生，正确性门控信息密度 | Qwen7B平均40.4 vs35.0，部署只Actor | 训练修订/外部judge成本另计；切点是模型代理，不是已识别因果根源。 |
| [Retro-Expert](https://proceedings.mlr.press/v306/li26gs.html) | 化学候选专家+7B选择/拒绝生成 | 结构与反应奖励、KGPO放大纠错 | Graph2Edits Top1 67.2→75.7，Top1093.8→94.1 | 候选全错修正率分母单列；OOD四选一与两湿实验案例不能当总体生成/合成率。 |
| [MAS-TTS / M500](https://aclanthology.org/2026.findings-emnlp.427/) | 角色轨迹SFT+CEO调整预算 | 500题教师协作轨迹按一致/正确筛选 | Qwen MAS平均82.5，加CEO83.7 | 教师合成、微调和部署组织是三种贡献；CommonGen只概念覆盖。 |
| [MASCOT](https://aclanthology.org/2026.emnlp-main.878/) | 先以人格奖励训练说话者，再冻结说话者与模拟用户，训练导演选择下一位角色及交互策略。导演奖励结合完整轨迹的社会协作评价与发言多样性；两阶段把角色一致性和全局轮次决策分开优化。 | 主设置使用Qwen3-8B导演、说话者和冻结用户；ED为3角色，QMSum为4角色，各对照沿用相同角色。LoRA r=16、alpha=32、dropout=.1，策略批16、每阶段1 epoch，A100 80GB。奖励偏好对由每上下文8候选及GPT-4o评分构造；说话者格式奖励要求推理超过448 token、回答少于64 token。 | ED正向子集人格一致性80.0，对照MultiAgentESC为65.9；去人格优化使总体同项76.6降至72.3。人类偏好分别为138/200=69%和137/200=68.5%；第二研究151/200=75.5%。NLI矛盾率.133，高于Few-Shot CoT的.008；多样性改进伴随语义一致性取舍。 | 比较时保留模拟用户、英语短对话、教师/评价模型和额外推理预算。偏好判断按对话和评价者聚集，不能把200次评价写成200段独立对话。感知帮助度在第二评分流为4.28，对照4.36；个别维度退步及矛盾率均需保留，长期或临床收益另需实验。 |
| [MARS-SQL](https://proceedings.mlr.press/v306/yang26dh.html) | 三个7B角色分别裁剪schema、交互生成SQL、验证轨迹。Grounder以GRPO学习表/列识别，Generator通过Think–Act–Observe及执行奖励训练；SFT Verifier按生成Yes的概率从候选中选轨迹，默认8条生成轨迹、每条8次验证。 | Qwen2.5-Coder-7B-Instruct三专用模型，合计约21B参数；4×H800训练报告约13小时。主推理以A6000和32 CPU测端到端时延。生成奖励正确1、可执行但错误0、无效-1。训练超参正文批64与表4批128并列，具体复用需固定实现。 | BIRD-dev/Spider-test/Spider-DK为77.84%/89.75%/78.13%。BIRD-dev自一致性对照72.93%；8×8配置约22.1秒，4×4为11.5秒/74.90%，1×1为3.1秒/68.71%。约22秒对照Qwen-SFT16样本64.2%、GPT-5四调用69.3%。 | 完整系统参数与三个驻留模型费用需显式计入；顺序单活跃模型的峰值显存不等总参数。训练量、批量和时延表内存在口径差异，不能据此宣称全面可复现的效率倍数。表17流水线吞吐和所需1500万SFT样本均属估计，未作实测结果。 |

## 接口、预算与评价条件

| 研究 | 机制 | 协议 | 结果 | 比较条件 |
| --- | --- | --- | --- | --- |
| [DCA](https://aclanthology.org/2026.emnlp-main.1785/) | Context Allocator在每轮并行Worker行动前编辑共享板，用WRITE、UPDATE、DELETE与SCOPE决定保留内容及角色可见性。固定容量按槽位计，最近编辑顺序控制淘汰；确定性接口追加Worker动作和环境反馈。主方法用MAGRPO联合训练Allocator与Worker，冻结Worker是单独消融。 | CoopHumanEval与MultiWebGen各含两个Worker，CRM按BANT四项分解为四个Worker；每轮先编辑板再并行执行，固定三轮。LoRA秩32、alpha32、dropout0，五次独立运行。CoopHumanEval以前16题测试、其余训练；MultiWebGen为80/20/20任务；CRM按顺序70/10/20条线索划分。 | CoopHumanEval为80.0±2.8，对CoLLM-CC 73.8±2.8；MultiWebGen为51.7±0.5，对MAGRPO 35.5±0.6。冻结Worker为67.5/40.7。Web随机SCOPE降至23.5、广播为40.0。CRM三轮串行11.80秒/24次生成、并行5.05秒/24次、DCA 8.50秒/27次。 | 上下文编辑可改善接口一致性，也增加Allocator调用；延迟应同时与串行和纯并行对照。CRM更强单智能体角色提示GPT-5.5达49.0，与4B DCA持平，8B DCA为54.0。已有框架被适配到固定并发接口，结论覆盖当前2/4 Worker及同任务分布迁移。板的可见性控制不提供形式化隐私保证。 |
| [MHGPO](https://aclanthology.org/2026.acl-long.1399/) | Rewriter、Reranker和Answerer共享同一LLM骨干，用终端答案F1沿依赖关系反向平均传播，再加角色格式惩罚。MHGPO在同组不同局部输入的rollout间计算相对优势，免去critic；IS只保留同质组，FoF从首角色分叉，RR按角色随机分叉，FoF(os)增加终端采样。 | Llama3.1-8B-Instruct只用HotpotQA做一轮RL，无任务SFT热身；训练90,447题，批512、176步、默认组4，RR概率(.7,.1,.2)。Wikipedia与Contriever固定检索环境，8张80GB H100。每五步在固定500题验证集评测；角色训练及奖励消融报告三种随机种子。 | HotpotQA的FoF(os) F1为50.858，MAPPO为46.400，未训练MAS为21.452；域外2Wiki/MuSiQue为40.368/22.677。RR为49.724/39.388/21.144。移除格式惩罚后RR F1从49.72降至45.14，无效选择从0.01%升至2.80%；FoF仅训练回答器时F1为29.027，对联合49.534。 | 全局共享奖励与同质/异质分组共同改变优化分布，角色消融需同时保留格式控制。FoF(os)用更多终端rollout，性能与训练成本分开比较。单上下文GRPO等价依赖参数共享、确定性提示构建和强上下文充分性假设；局部上下文压缩时作为理想化参照。组内输出趋同伴随验证F1提高，仍未排除熵坍缩或证明更大团队泛化。 |
