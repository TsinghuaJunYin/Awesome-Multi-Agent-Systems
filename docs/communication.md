[返回论文目录](../README.md)

# 通信：传什么、何时传、谁能理解

文本、结构消息、隐状态和KV缓存不能只按输出token量比较。训练适配、访问权限、缓存兼容与完整任务时间须同时列出。

| 方法 | 通信单位与路由 | 训练/模型访问 | 实测与代价 | 适用边界 |
| --- | --- | --- | --- | --- |
| [BusMA](https://aclanthology.org/2026.aacl-long.31/) | 带讨论/质疑/指导/澄清意图的定向消息；Bus注册/FIFO | 黑箱LLM+工具；共享消息史/私有推理 | 主实验仅串行激活；GAIA48.5 vs44.2 | 消息可追踪，但Chair看到的全史仍可膨胀。 |
| [AgentAsk](https://aclanthology.org/2026.acl-long.1294/) | 边缘是否澄清、向谁问、问什么 | 额外4B澄清器SFT+E-GRPO | 固定编排，GSM8K延迟100→108 | 额外模型/训练和调用成本不是零。 |
| [Interlat](https://aclanthology.org/2026.acl-long.1248/) | 末层hidden经过attention+projection，另训短latent发送方 | 可读权重/hidden、训练接收方和适配器；可训异构 | 8latent .20秒为消息生成，unseen60.45 vs完整65.42 | 跨模型需适配，不能替代任意黑箱API通信。 |
| [LatentMAS](https://proceedings.mlr.press/v306/zou26k.html) | 同骨干连续隐思维、逐层KV工作记忆传递 | 免训练；需hidden/KV/嵌入矩阵与兼容缓存 | Qwen14B HumanEval+86.5 vs81.1；部分ARC退步 | 缓存等价在同模型同输入下成立，不保证语义真值。 |
| [StreamMA](https://aclanthology.org/2026.emnlp-main.244/) | END_STEP步骤到达即调用下游，DAG并发 | API流式输出；前缀缓存可选 | FanOutQA29.1 vs34.1秒，仅1.17倍 | 早错晚纠时serial可能更好，步骤级理论不直接等终局分数。 |
| [MOC](https://proceedings.mlr.press/v306/guan26i.html) | K-hop原消息去重后语义/拓扑合并 | 黑箱执行骨干+额外9B合并器、每对5候选 | 7agent单题合并约80秒；部分输入统计不含合并成本 | 保留原文证据有益，但不能只报目标模型输入减少。 |
| [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 分离视觉/推理hidden池，entropy触发8latent | 冻结VLM+三阶段训练外部compressor/gate | Qwen思考72.5→76.5、6154→3473生成token | 白箱访问与外部训练不免费；个别模型/数据集退步。 |
| [LMNet](https://proceedings.mlr.press/v306/wu26bg.html) | 去掉中间词表层，seq2seq边传dense表示 | 可训练边+共享模型节点，最终输出监督 | 14次节点前向+约.6B新边；另小结构适配 | 属于模型模块网络；不能直接替代黑箱异构agent消息。 |
| [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) | 同模型KV复用+层/词重算 | 开放权重、缓存及离线profiler | 0.6B受控TTFT4.71倍；主MMLU降4.24pp | 同骨干缓存接口前提，不能当整个MAS4.71倍。 |
| [Agent Primitives](https://proceedings.mlr.press/v306/jin26c.html) | latent审阅/投票/规划组合 | 兼容KV及额外GPT5.2 Organizer | 变量组合数，在线token含Organizer | 输入输出KV对齐近似，不能直接推广到异构黑箱。 |
| [CLSR / LSF](https://proceedings.mlr.press/v306/pei26a.html) | 可路由LSF符号卡及中间推理 | 离线多worker演化协议、在线LLM路由 | GPQA49.1→47.7/1085→228token | 完整费用还含协议输入与离线搜索，非无损语义压缩。 |
| [ACTS](https://arxiv.org/abs/2610.25851) | 通信模式+角色定向伙伴 | 冻结LLM、训练GNN/GRU和value mixer | 3角色、同轮上限、3种子 | 固定上下文下Q单调≠环境最优；经验IG诊断非信息论实测。 |
| [ProtocolBench](https://proceedings.mlr.press/v306/du26l.html) | A2A/ACP/ANP/Agora原生SDK与模块桥接 | 同模型/流程，保留原生重试语义 | ACP/A2A流式延迟近似；路由均值快但方差可更高 | 安全结论限部署探针，字段桥不传递端到端安全保证。 |
| [MASBench-PO](https://arxiv.org/abs/2610.04672) | 类型化消息、门控收件者、状态记忆 | 按任务允许不同机制 | 游戏58.98→60.71，消息3916→2105token | 费用不含本地推理，不能称总推理减半；基线信息权限须相同。 |
| [LatentCommBench](https://arxiv.org/abs/2612.03355) | 同骨干KV、异构可训练桥及文本对照 | 1.7B/4B、双A100、batch32，部分方法需训练 | 文本81.27 vs Dense69.45，载荷差约12700倍 | GPU秒/样本与单请求wall time不同；Interlat不在该七方法对照中。 |
| [FusionRoute](https://proceedings.mlr.press/v306/xiong26p.html) | 逐token专家选择+router logits相加 | 同家族可访问词表/logits；路由器SFT+CDPO | Llama均分.566 vs同训单模型.536 | 不保证每域更好；多模型解码与训练成本不能按一份输出计算。 |
| [BACO](https://proceedings.mlr.press/v306/wang26jo.html) | 基础/对齐模型逐词边界接力 | 标准熵/最大概率/词类启发式 | 整体Coverage.403；整体Dominance32.7%低于Aligned39.0% | 需双模型前向与词表处理；质量奖励是代理，非自治角色通信。 |
| [MACRO-LLM](https://aclanthology.org/2026.findings-emnlp.979/) | 邻域提案与分组均值/方差 | 无LLM权重更新；执行反馈改语义策略 | 追赶车距稳定改善，减速速度误差可能更差 | LLM后果模拟非环境验收；一阶抵消/理想排序是理论前提。 |
| [Hanabi Cooperation](https://proceedings.mlr.press/v306/ramesh26a.html) | 在2–5人Hanabi中，每个位置是独立LLM实例，经合法线索和动作合作。Watson给基本状态，Sherlock增加引擎推导及概率推理提示，Mycroft让每位玩家自行维护跨轮推断。再以动作评级数据对4B模型开展SFT或GRPO，并测试混合骨干cross-play。 | 17种评测LLM，每人数通常10个固定种子；推理模型适用时用High，Gemini推理预算20K。Qwen3-4B后训练模型使用不相交的4/6/8/10/12种子，每人数5局。RL在8×A100上以16 rollout、批512、LoRA r32训练，Sherlock检查点继续训练Mycroft；SFT分支独立。 | Qwen3-4B的Sherlock得分4.8→12.3，Mycroft1.7→8.3。Group Guessing两次胜率61.0→73.0、60.5→71.5；EventQA 800K检索设置37.2→43.6。Mycroft每回合输出随2→5人从5435升至6801 token，Sherlock为4707→5022。 | cross-play只测试一个Grok-3-mini加入其余o4-mini的组合，结论依该搭配。引擎显式状态和自行追踪对应不同信息支持。种子隔离减少轨迹复用，规则及任务仍相同；160局与MAPPO环境游戏数的比较包含预训练及教师先验差异，无法当作总数据效率比。 |

## 接口、预算与评价条件

| 研究 | 机制 | 协议 | 结果 | 比较条件 |
| --- | --- | --- | --- | --- |
| [ExtAgents](https://aclanthology.org/2026.acl-long.468/) | Seeking Agents分块读取外部知识并同步排序消息，Reasoning Agent按1、2、4、8、全部消息逐步累积上下文。默认最多五次同步，KAR推理只在首次同步触发；QA由自判断可回答或迭代上限终止。长文档依赖消息评分，HotpotQA按检索优先级排序；逻辑带宽表示可访问智能体池。 | 使用GPT-4o-mini-2024-07-18、GPT-4o-2024-08-06、Llama3.1-8B与Llama3.2-3B，闭源温度0、开源0.1，三次运行取中位数。主表允许各方法选择最优输入/块大小。另在相同512K输入和32K块、4张A100且不并行条件下比较异构角色。 | GPT-4o-mini在HotpotQA达F1 .534/1024K，对DRAG .482/128K；英文/中文为.382/.482。匹配512K输入时8B双角色为.383/115.87秒，3B双角色.328/36.06秒，3B检索+8B推理.363/36.52秒。可回答性消融中，被判可回答的279题有149题正确、130题错误。 | 异构配置以一定F1损失换取相对8B更低延迟；主表最优设置比较与固定输入对照分开解释。综述对照去掉AutoSurvey反思/细化阶段；QA的Helmet指标可与F1趋势不同。自判断允许错误回答，130/201为全部错误中的比例，不能写成被接受答案的错误率。最终∞Bench+集合含重新加入的长样本，全部样本需要多跳的过滤结论不适用于整个最终集合。 |
