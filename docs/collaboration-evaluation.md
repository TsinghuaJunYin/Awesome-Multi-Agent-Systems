[返回论文目录](../README.md)

# 协作评测：证据分布、专家融合与伙伴泛化

终局正确不等协作过程有效。先分清信息权限、理想上限和伙伴分布，再判断共享消息或增加角色是否有帮助。

| 论文 | 控制的协作因素 | 数据与指标 | 关键观察 | 解释边界 |
| --- | --- | --- | --- | --- |
| [HiddenBench](https://proceedings.mlr.press/v306/li26ej.html) | 关键事实分散/共享；强制披露与异议 | 65情境；平均个体正确与多数决分开 | 18题强制披露GPT4.1 .037→.926 | 选题受GPT4.1筛选；不同N题集不同。 |
| [Expertise Gap](https://proceedings.mlr.press/v306/pappu26a.html) | 谁知道答案，是否透露专家身份 | 5个ML基准各100；最佳固定/ALOC | 团队可超过最强固定成员，仍丢失逐题可用正确意见 | oracle上限需要事先知道正确答案，不是可部署策略。 |
| [ZSC / CFD](https://arxiv.org/abs/2611.06409) | 自博弈vs独立陌生伙伴；共同规约 | SP/XPseed/XPLLM；文本/代码scaffold | 任意约定能自洽，却与陌生伙伴不兼容 | 共同CFD也是预先共享协议；对照范围/计算不完全相同。 |
| [CollabBench](https://proceedings.mlr.press/v306/qian26c.html) | 画像队友、主动沟通及情感奖励 | CWAH/Cook；效率、互动评分、15人研究 | 效率与情感并非同一目标，Cook方差还可能上升 | 模拟人设+LLM评分需真人校准，不能称普遍人类偏好。 |
| [AgentWorld](https://arxiv.org/abs/2609.31590) | 3–20角色、局部观察、轮转协作 | 100+100任务；SR/PSR/CCE | 主集最佳SR52、增广24；聊天最多者未最佳 | 失败CCE置0；LLM回溯因果不等干预识别。 |
| [CoopEval](https://proceedings.mlr.press/v306/tewolde26a.html) | 机制×困境×异构模型的激励结构 | 四困境；收益、fitness、deviation rating | 合约/中介与单纯声誉效果明显不同 | 均衡存在不等必然达成；收益取决于对手群体。 |
| [MASBench-PO](https://arxiv.org/abs/2610.04672) | 信息分片下协议/记忆/路由组合 | 600实例；F1、全员日程成功、地图归一得分 | GPT5nano日程仅记忆2%，再加协议42% | 机制随任务变；消息预算不含本地推理，同名三个MASBench不合并。 |
| [Biased Consensus](https://proceedings.mlr.press/v306/okawa26a.html) | 个体偏差、同伴作用、噪声及异构群体 | 二元/隐性偏好、投资/LLM judge；有限N动态 | 混合模型与温度能减弱所测群体偏向 | 统计物理是近似模型；一致度降低不是任务正确性本身。 |
| [Debate Diagnostics](https://proceedings.mlr.press/v306/pitre26a.html) | dogmatism/不响应/支配/过早共识 | MMLU-Pro100题与城市/政治各60对人评 | 过程组合人评一致约.70–.75，ρ正确性.52–.57 | 轨迹相关并非因果影响，高过程分也不能保证答案正确。 |
| [Evidence Handoff](https://arxiv.org/abs/2611.22245) | 谁读到事实、谁报告、谁合并 | 73对冲突、11任务；同费用与四阶段Pair Recall | 来源读取提升与报告识别下降能同时出现 | Same/Split是观察分组，不当随机干预效应。 |
| [OG-MAR](https://proceedings.mlr.press/v306/seo26a.html) | 多价值人格与单画像的独立贡献 | 固定WVS检索与四骨干，跨六区域调查 | K5最优但K10退化；GPT4omini单画像可更好 | 调查回答预测不是规范真值，本体遵循主要由提示实现。 |
| [CyberJurors](https://proceedings.mlr.press/v306/sun26v.html) | 多模态选证与17陪审员讨论 | 单人IV-CoT、17人及先例逐层对照 | 主表.7292；17人token远高于单模型 | 先例后RMSE变差，平台多数标签一致不证明司法公平。 |
| [AgentAuditor / ACPO](https://aclanthology.org/2026.emnlp-main.2642/) | 多数错而正确少数存在时能否找回 | 同轨迹仅换聚合，分歧局部审计与DPO | MinC GSM65.35，MajC97.28；审计973token | MinC多数票0由定义决定；统计不能当全体恢复率或全系统token。 |

## 接口、预算与评价条件

| 研究 | 机制 | 协议 | 结果 | 比较条件 |
| --- | --- | --- | --- | --- |
| [ExtAgents](https://aclanthology.org/2026.acl-long.468/) | Seeking Agents分块读取外部知识并同步排序消息，Reasoning Agent按1、2、4、8、全部消息逐步累积上下文。默认最多五次同步，KAR推理只在首次同步触发；QA由自判断可回答或迭代上限终止。长文档依赖消息评分，HotpotQA按检索优先级排序；逻辑带宽表示可访问智能体池。 | 使用GPT-4o-mini-2024-07-18、GPT-4o-2024-08-06、Llama3.1-8B与Llama3.2-3B，闭源温度0、开源0.1，三次运行取中位数。主表允许各方法选择最优输入/块大小。另在相同512K输入和32K块、4张A100且不并行条件下比较异构角色。 | GPT-4o-mini在HotpotQA达F1 .534/1024K，对DRAG .482/128K；英文/中文为.382/.482。匹配512K输入时8B双角色为.383/115.87秒，3B双角色.328/36.06秒，3B检索+8B推理.363/36.52秒。可回答性消融中，被判可回答的279题有149题正确、130题错误。 | 异构配置以一定F1损失换取相对8B更低延迟；主表最优设置比较与固定输入对照分开解释。综述对照去掉AutoSurvey反思/细化阶段；QA的Helmet指标可与F1趋势不同。自判断允许错误回答，130/201为全部错误中的比例，不能写成被接受答案的错误率。最终∞Bench+集合含重新加入的长样本，全部样本需要多跳的过滤结论不适用于整个最终集合。 |
| [Agent-as-Peer-Debriefer](https://aclanthology.org/2026.emnlp-main.369/) | Hierarchical Coding Agent依次生成代码、子主题与主题，同时给出解释和单次自反思memo；三个独立Peer-Debriefing Agent分别按理论、数据和应用视角执行Keep、Rename、Reassign、Merge、Split。每阶段三种视角产生可选结构，实验分别评价各视角，跨阶段混合与多智能体辩论留作后续。 | 使用GPT-5、DeepSeek-V3.2和Qwen3.5-Plus，提示不含人类代码few-shot。单次编码与无视角Self-Refine为对照，后者只在GPT-5完成。结果按Scrum的39份访谈或UCSB的10份访谈平均；ScrumRQ1/RQ2是同一访谈集合上的两个研究问题。 | GPT-5在ScrumRQ1的Match Rate为基线23.6%、Self-Refine32.3%、Theory44.4%、Applied46.9%；Data的Recall为88.2%，基线70.6%。UCSB主题级GPT-5的Match Rate由基线80.0%变为Theory64.5%、Applied76.7%、Data78.1%，同时Data Recall从40.0%升至60.0%。 | 视角提供可控的覆盖、参考对齐和代码多样性权衡。结果展示最佳视角时需同时给完整表，部分视角或抽象层级指标会下降；人类参考匹配不等于所有有效解释的正确率。Self-Refine消融仅覆盖GPT-5，未建立其他模型同预算结论；人类选取、跨阶段混合、完整token/延迟成本与抽样不确定性另需评价。 |
