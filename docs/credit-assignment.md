[返回论文目录](../README.md)

# 信用分配：编辑什么、奖励谁、怎样验证

固定角色、优化提示、改组织图和更新模型权重是四种不同干预。先说明反馈指向哪个对象，再检查反馈来自结果、裁判代理还是独立反事实；最后把搜索、训练与部署费用分别列出。

| 方法 | 被更新的对象 | 信用信号与分配方式 | 关键比较 | 证据边界 |
| --- | --- | --- | --- | --- |
| [MASS](https://arxiv.org/abs/2502.02533) | 角色提示与拓扑 | 先局部提示，再拓扑，再全局提示 | 提示与拓扑分别消融 | 离线搜索成本进入训练/设计账本，不能当部署免费。 |
| [TRUCE](https://proceedings.mlr.press/v306/wu26bp.html) | 固定结构中的提示规则单元 | 逐段轨迹LLM归因→规则增删改→跨题聚合 | GPT组任务63.36→69.00；Qwen MBPP92.30→91.00 | 文字credit是代理；235B/GPT4o优化器的能力和费用另计。 |
| [Temporal–Structural Credit](https://arxiv.org/abs/2605.30227) | 跨轮角色提示与逐轮聚合提示 | 状态瓶颈分时间、stationary role分结构，交替编辑弱环节 | Llama MedMCQA改善而GPQA39.75→36.75 | judge代理不是梯度/因果贡献，100优化题不当零样本。 |
| [CCPO / SEPO](https://arxiv.org/abs/2603.21563) | Thinker/Solver模型策略 | 独立Solver-only作为Thinker baseline；或验证器锚定自互评 | 同GRPO/GSPO比较；Qwen7B AMC23会退步 | 减方差有条件，非Shapley；训练耗时+31.7%，单run小差异慎读。 |
| [PrivAct](https://proceedings.mlr.press/v306/cheng26o.html) | 验证/修订两个模型 | 末端隐私效用奖励沿分支均值传播，节点构偏好DPO | 394训练/99测试，十采样，多个reward配置重训 | 传播值不是单角色因果效果；模型judge和十次泄漏风险另列。 |
| [CORE](https://proceedings.mlr.press/v306/mishra26a.html) | 协作模型的生成分布 | 冷采样成功者教失败者，恢复bonus+差异探索 | 个体分与Team oracle分别报，另有三模型多数 | 正确答案可判定的训练条件不能搬到开放任务；候选存在不等选对。 |
| [Strat-Reasoner](https://proceedings.mlr.press/v306/he26u.html) | 博弈代理的结构化推理 | 对手自报意图与实际动作代理+累计回报 | 训练顺序/先后手和微采样消融 | 同主轨迹对手响应评分，非未来分支干预。 |
| [GoAgent](https://arxiv.org/abs/2603.19677) | 组级拓扑生成器 | 候选图执行筛成功稀疏教师，再teacher forcing | 去组/去CIB均有消融 | 只改变可生成图，不等学习运行期安全通信策略。 |
| [GAPG / Device–Cloud](https://proceedings.mlr.press/v306/fang26d.html) | 同一小模型解题与求助策略 | 本地正确高奖励、云正确低奖励，组采样与难度筛选 | 总体准确和保留子集条件准确并报 | 条件正确率含选择效应；云上限靠截断和训练经验分别控制。 |
| [C3 / Trace Is the State](https://arxiv.org/abs/2603.06859) | 模型消息策略 | 固定前缀注入备选、独立下游续跑与加权留一 | 4续跑对独立参考秩相关.69，critic.29 | 轨迹含完整工具/记忆/路由状态或正确重采样才无偏；十角色可靠性.01。 |
| [Learning to Share](https://proceedings.mlr.press/v306/fioresi26a.html) | 共享记忆准入控制器 | 最终聚合/首队结果与被取用bonus | 只训控制器，任务模型冻结 | 被取用是代理而非因果贡献；全共享准确可能退步。 |
| [Search-R2](https://proceedings.mlr.press/v306/he26o.html) | Actor/Refiner共享权重 | 修订后结果与证据效用联合GRPO | 训练期定位、截断、重生；部署不修订 | 不把修订收益分解的过强理论陈述当实际学习保证。 |

## 接口、预算与评价条件

| 研究 | 机制 | 协议 | 结果 | 比较条件 |
| --- | --- | --- | --- | --- |
| [MHGPO](https://aclanthology.org/2026.acl-long.1399/) | Rewriter、Reranker和Answerer共享同一LLM骨干，用终端答案F1沿依赖关系反向平均传播，再加角色格式惩罚。MHGPO在同组不同局部输入的rollout间计算相对优势，免去critic；IS只保留同质组，FoF从首角色分叉，RR按角色随机分叉，FoF(os)增加终端采样。 | Llama3.1-8B-Instruct只用HotpotQA做一轮RL，无任务SFT热身；训练90,447题，批512、176步、默认组4，RR概率(.7,.1,.2)。Wikipedia与Contriever固定检索环境，8张80GB H100。每五步在固定500题验证集评测；角色训练及奖励消融报告三种随机种子。 | HotpotQA的FoF(os) F1为50.858，MAPPO为46.400，未训练MAS为21.452；域外2Wiki/MuSiQue为40.368/22.677。RR为49.724/39.388/21.144。移除格式惩罚后RR F1从49.72降至45.14，无效选择从0.01%升至2.80%；FoF仅训练回答器时F1为29.027，对联合49.534。 | 全局共享奖励与同质/异质分组共同改变优化分布，角色消融需同时保留格式控制。FoF(os)用更多终端rollout，性能与训练成本分开比较。单上下文GRPO等价依赖参数共享、确定性提示构建和强上下文充分性假设；局部上下文压缩时作为理想化参照。组内输出趋同伴随验证F1提高，仍未排除熵坍缩或证明更大团队泛化。 |
