[返回论文目录](../README.md)

# 科研协作：从想法生成到可检验的科学推理

区分产生新颖表述、找到跨文献联系、回答有标准或rubric的科学问题，以及完成真实新实验。三者的证据强度和费用不能互相替代。

| 论文 | 生成对象与协作机制 | 评价证据 | 主要边界 |
| --- | --- | --- | --- |
| [VirSci](https://aclanthology.org/2025.acl-long.1368/) | 合作史选队→讨论→候选→检索投票→摘要 | ON与200摘要人评r=.52；8成员5轮为本文峰值 | 人数×轮数只是成本代理，摘要预期结果不是已完成实验。 |
| [FIG-MAC](https://arxiv.org/abs/2611.33563) | PAP/RQ/SOL灵感图+三类并行review | 100测试RQ、五维评分、来源多样性；人评低于LLM | 引文/语义新颖性代理与图边预测不验证新科学假设。 |
| [COS](https://arxiv.org/abs/2612.03504) | 可重生编排+跨轮证据存储 | FSR rubric≥7达32/60 vs单ReAct14/60 | 科学问答成功不等现实实验发现；轮数增加伴随更多token和分钟。 |
| [HetMedAgent](https://proceedings.mlr.press/v306/wang26cb.html) | 专科发现→加权提示→通用融合 | 613病例/514人回顾测试，主表无人工；平均AUROC.798对GPT4o.671 | 生成置信和语义冲突并非校准医学后验，阈值转交不证明临床安全。 |
| [BFS-Prover-V2](https://proceedings.mlr.press/v306/xin26d.html) | 多个证明者集中同一活跃引理 | 首个Lean通过者写共享缓存、停止其他搜索；miniF2F32B累积86.1→规划95.1 | 多配置并集非单次率；ProofNet41.4纯搜索无规划；形式化忠实性另验。 |
| [AutoMS](https://proceedings.mlr.press/v306/zhao26bh.html) | 语义解析与数值演化分层 | MIND几何生成+有限元反馈、17任务四运行；SR83.8 vs单人SAES69.2；后者更快 | 最终SR与所有候选CSR分母不同；报告时间排除塑性模拟。 |
| [EngiAgent](https://proceedings.mlr.press/v306/zhou26bx.html) | 工程原题约束验收 | 数值校验+专家确认可行，LLM只中间反馈；数值解率与可行率差可被协调器缩小 | 不将生成代码能运行等同工程可实施，也不以文本理由评分替代验收。 |
| [Debate2Create](https://proceedings.mlr.press/v306/qiu26c.html) | 机器人形态与奖励协同设计 | 设计/批评/修订，模拟器S选档案最优；80候选/3搜索种子，最佳对5次重训 | Swimmer联合奖励弱于形态单独；差分交互只在4/5任务为正，不等真实机器人验证。 |
| [MAC-Reasoner](https://aclanthology.org/2026.findings-acl.233/) | Z3证据→可读逻辑上下文 | 翻译/修复/摘要/推理，同形式程序求解；Gemini四集平均63.3→83.5，主结果单次 | 求解形式程序正确不等自然语言翻译忠实，蒸馏Llama不胜专训ProverQA。 |
