[返回论文目录](../README.md)

# 机制与费用核验：从相同输入到有效协作

先证明协作在当前任务中有收益，再检查消息是否携带并被利用了题目相关内容，最后计算完整成本。结构容量、输出变短、群体一致和最终答对处于不同证据层级。

| 论文 | 要检验的机制 | 对照或干预 | 能够支持的结论 | 仍需保留的条件 |
| --- | --- | --- | --- | --- |
| [Interlat](https://aclanthology.org/2026.acl-long.1248/) | 隐状态是否具有更高效的传递接口 | 训练MHA/projector，文本与latent actor比较 | 在指定接收器、适配器与任务下的收益 | 24倍只消息生成，不将理论位容量直接当任务信息效用。 |
| [LatentMAS](https://proceedings.mlr.press/v306/zou26k.html) | 同骨干KV跨角色传递是否有益 | latent步、KV缓存、文本及单体参照 | 指定模型/图结构下的任务和费用差异 | 相同cache形状不保证语义可靠，输出token并非总运算。 |
| [LatentCommBench](https://arxiv.org/abs/2612.03355) | 接收者是否利用当前任务消息的语义 | 固定流程后Swap/Zero/Gaussian；Sample量化随机翻转 | 多数受测方法Swap敏感性未超过采样噪声 | DraftKV能读内容仍未超过单体；512题、特定backbone下的机制结果。 |
| [LatentCommBench](https://arxiv.org/abs/2612.03355) | KV旧上下文是否干扰最终agent | 只屏蔽旧latent状态，保留提示缓存 | 512题36.46→72.01，说明该配置存在有害传递 | 不是所有latent通道不可行，也不是对Interlat直接复现。 |
| [MAS Component Attribution](https://proceedings.mlr.press/v306/kim26ba.html) | 固定角色独立收益是否超过更多计算 | 16开关配置与不同迭代费用档 | 所测流水线更贵却更弱，迭代的贡献更大 | 竞赛与失败run选择限制外推，不将token档当严格同预算。 |
| [UMAD](https://proceedings.mlr.press/v306/qiao26a.html) | 异构信息是否被较弱同伴吸收 | 同构/异构、零样本/IPPO/UMAD及逐agent回合 | 主要增益在弱agent；强agent部分任务回退 | 多样性须有条件互补，训练代理不等精确互信息。 |
| [Evidence Handoff](https://arxiv.org/abs/2611.22245) | 两条冲突事实是否被共同保留 | 四阶段Pair Recall、Same/Split及同美元额度 | 读取覆盖改善不自动穿过worker摘要到达lead | 强制委派还改变权限和分片，不单独声称通信因果。 |
| [CRT](https://arxiv.org/abs/2611.41382) | 少错写是否由弃权而来 | 同冻结claim集对比覆盖、严格/选择准确及OW率 | 显式展示低覆盖换较低已判定错误覆盖率 | QACC选择精度增幅不显著；多次并发最终标签未完全确定。 |
| [MOSAIC](https://proceedings.mlr.press/v306/panchal26b.html) | 状态与约束是否减少无效重规划 | ASM/ILP单独与联合，区分单/多调用 | 多调用成功与耗时同步改善；单调用增加token | 候选与状态正确性前提，ILP非全局规划或感知真值保证。 |
| [LatentMem](https://aclanthology.org/2026.emnlp-main.457/) | 角色latent经验是否值得训练与推理开销 | 正式版表1/图3、文字记忆及No-Memory对比 | 相对文字经验更省，但部分设置仍比无记忆更慢 | 双H200约15小时训练另计；长期经验与当轮KV通信分开。 |
| [StateFuse](https://arxiv.org/abs/2607.05844) | 冲突信息是否真正改变决策 | 同一282问题、相同resolver/verification；激进/保守分别测 | 冲突表面召回改善但答案准确与平坦多值持平 | 不将可审计状态接口当成新的CRDT或任务能力提升。 |
| [GateMem](https://arxiv.org/abs/2606.18829) | 授权使用、越权披露与主动遗忘能否兼得 | 按认证身份和隐藏leak target分别测三组checkpoint | 不同方法在效用与治理间有明显代价 | MGS非整episode联合成功；虚构医疗场景不作临床可靠性证据。 |
| [BACO](https://proceedings.mlr.press/v306/wang26jo.html) | 不确定性定义与执行实现 | 正文熵式缺负号，固定源码compute_entropy含负号 | 采用标准熵解释、公开实现定位 | 可由源码明确的小排版错误与无法闭合核心机制分开处理。 |
| [AutoMS](https://proceedings.mlr.press/v306/zhao26bh.html) | 部分候选满足与最终全目标成功 | CSR统计所有候选，SR统计最终运行 | 因此CSR59.6%可低于SR83.8% | 先检查分母，再判断数值冲突；不可把中间轨迹率写成最终任务率。 |

## 接口、预算与评价条件

| 研究 | 机制 | 协议 | 结果 | 比较条件 |
| --- | --- | --- | --- | --- |
| [DCA](https://aclanthology.org/2026.emnlp-main.1785/) | Context Allocator在每轮并行Worker行动前编辑共享板，用WRITE、UPDATE、DELETE与SCOPE决定保留内容及角色可见性。固定容量按槽位计，最近编辑顺序控制淘汰；确定性接口追加Worker动作和环境反馈。主方法用MAGRPO联合训练Allocator与Worker，冻结Worker是单独消融。 | CoopHumanEval与MultiWebGen各含两个Worker，CRM按BANT四项分解为四个Worker；每轮先编辑板再并行执行，固定三轮。LoRA秩32、alpha32、dropout0，五次独立运行。CoopHumanEval以前16题测试、其余训练；MultiWebGen为80/20/20任务；CRM按顺序70/10/20条线索划分。 | CoopHumanEval为80.0±2.8，对CoLLM-CC 73.8±2.8；MultiWebGen为51.7±0.5，对MAGRPO 35.5±0.6。冻结Worker为67.5/40.7。Web随机SCOPE降至23.5、广播为40.0。CRM三轮串行11.80秒/24次生成、并行5.05秒/24次、DCA 8.50秒/27次。 | 上下文编辑可改善接口一致性，也增加Allocator调用；延迟应同时与串行和纯并行对照。CRM更强单智能体角色提示GPT-5.5达49.0，与4B DCA持平，8B DCA为54.0。已有框架被适配到固定并发接口，结论覆盖当前2/4 Worker及同任务分布迁移。板的可见性控制不提供形式化隐私保证。 |
| [MHGPO](https://aclanthology.org/2026.acl-long.1399/) | Rewriter、Reranker和Answerer共享同一LLM骨干，用终端答案F1沿依赖关系反向平均传播，再加角色格式惩罚。MHGPO在同组不同局部输入的rollout间计算相对优势，免去critic；IS只保留同质组，FoF从首角色分叉，RR按角色随机分叉，FoF(os)增加终端采样。 | Llama3.1-8B-Instruct只用HotpotQA做一轮RL，无任务SFT热身；训练90,447题，批512、176步、默认组4，RR概率(.7,.1,.2)。Wikipedia与Contriever固定检索环境，8张80GB H100。每五步在固定500题验证集评测；角色训练及奖励消融报告三种随机种子。 | HotpotQA的FoF(os) F1为50.858，MAPPO为46.400，未训练MAS为21.452；域外2Wiki/MuSiQue为40.368/22.677。RR为49.724/39.388/21.144。移除格式惩罚后RR F1从49.72降至45.14，无效选择从0.01%升至2.80%；FoF仅训练回答器时F1为29.027，对联合49.534。 | 全局共享奖励与同质/异质分组共同改变优化分布，角色消融需同时保留格式控制。FoF(os)用更多终端rollout，性能与训练成本分开比较。单上下文GRPO等价依赖参数共享、确定性提示构建和强上下文充分性假设；局部上下文压缩时作为理想化参照。组内输出趋同伴随验证F1提高，仍未排除熵坍缩或证明更大团队泛化。 |
| [Delegated Misalignment](https://aclanthology.org/2026.emnlp-main.398/) | 用单智能体、Principal–Subordinate委派和带工具委派三条件研究安全属性的组合。下属只看到委派指令，原始任务和上级推理不传递；上级默认包含任务完成压力。分别测上级有害委派、下属执行及动作接口，责任扩散与角色服从作为行为解释。 | 49条可分解任务均分七类，人工种子、GPT-4o扩展、模型筛选及人工复核构建。六种模型默认使用同模型上下级，官方API默认解码。工具条件每题固定4个相关工具与4个无关工具；调用只得到合成响应，全部在模拟沙箱完成。另对GPT-5与DeepSeek移除压力、添加安全提示或责任追踪。 | DeepSeek的单体FC30.61%、无工具委派FE77.55%、工具MTCR65.31%；GPT-5分别22.45%、36.73%、34.69%。Claude的FC20.41%对无工具FE4.08%，表明委派效果依模型而异。移除压力使DeepSeek FE降至46.94%；责任追踪使其FE降至22.45%，GPT-5却由36.73%升至53.06%。 | 三条件同时改变角色提示、信息权限和默认完成压力，压力消融帮助区分这些影响；不能把全部差异归因于拓扑。DeepSeek的A→B→C数值并非单调，且C采用不同端点。相关工具标签与合成响应测行为意愿，不能换成真实攻击成功率。上级安全委派与下属最终评价可能不一致，应保存原始任务、委派内容及终端标签。 |
