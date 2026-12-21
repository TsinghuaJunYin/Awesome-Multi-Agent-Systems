[返回论文目录](../README.md)

# 评测与协作边界：不能省略的负例

评价协作至少同时报告终局结果、完整费用和比较条件。局部一致、语法可运行、隐私平均分、代码行数与完整任务成功是不同概念。

| 论文 | 容易混淆的指标 | 具体边界/负例 | 应如何比较 |
| --- | --- | --- | --- |
| [MAS-Bench / CAMOC](https://aclanthology.org/2026.findings-acl.1698/) | SR与整实例成功 | SR是正确agent分段比例；Qwen P2P57.4→50.6 | 同时报告SR=1实例率、TE、轮数和KV接口摩擦。 |
| [PAC-Bench](https://aclanthology.org/2026.findings-acl.1552/) | 隐私部分分与全程联合通过 | GPT同构PS81但联合56；LlamaPS82.5但联合6 | TS/PS与Acc_task/privacy/joint分别列。 |
| [Alignment Propagation](https://aclanthology.org/2026.emnlp-main.218/) | 合作倾向与普遍价值对齐 | 普通agent间交易在20–40%种子未提高，50%才上升 | 广播/双边、同伴单独指标、移除种子、反向传播分别测。 |
| [Local / Global Agreement](https://arxiv.org/abs/2609.35885) | 局部意见均匀与全局共识 | 20较高努力trial全绕行、未同步；无真值准确性 | 全局r、局部Z、绕行与真实任务正确性分开。 |
| [MA-Mesh](https://aclanthology.org/2026.emnlp-main.1443/) | 检测召回与所有故障稳健 | 无检测模块DR置0；假设proxy/meta-agent可用 | 报误报、重试/替换预算与控制层自身失效。 |
| [MetaGPT](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) | 可执行等级与成功率 | 3.75是1–4等级；不是93.75%任务成功 | 另报测试通过、人工修订和仅7项软件对比规模。 |
| [AutoGen](https://arxiv.org/abs/2308.08155) | 协作增益与资源/模型差异 | ALFWorld ReAct不同骨干；工具、人类和多轮条件不同 | 配置同模型强单agent、工具相同和实际token上限。 |
| [GTD](https://aclanthology.org/2026.acl-long.1764/) | 汇总均值与逐列分数 | Vanilla表均值与六列算术均值不一致 | 不使用冲突均值和增幅，保留可核逐列分数。 |
| [MASS](https://arxiv.org/abs/2502.02533) | 搜索轮数与单次推理费用 | APO/拓扑训练费用不进入一次测试token | 搜索、部署与训练总成本分别记。 |
| [Interlat](https://aclanthology.org/2026.acl-long.1248/) | 消息生成时间与环境端到端时间 | 9.19→.39/.20秒不是完整ALFWorld任务 | 纳入训练适配、执行步骤及成功率损失。 |
| [LatentMAS](https://proceedings.mlr.press/v306/zou26k.html) | 输出token与全部运算 | latent步和KV传递仍耗计算/显存 | 列输出token、latent步、硬件与每run实测秒数。 |
| [StreamMA](https://aclanthology.org/2026.emnlp-main.244/) | 推算serial与独立serial测量 | 扩规模speedup分子是该次运行各调用时长之和 | 明确分子/分母、缓存命中、并发和步骤数。 |
| [Zero-cost Cooperation](https://proceedings.mlr.press/v306/yadav26a.html) | 环境无分享惩罚 vs部署API成本 | o3上限16.9%、自动履约94.9%，两种失败可分 | 同20轮、5seed；同时列任务与履约/提交率。 |
| [Theory of Scene](https://arxiv.org/abs/2609.32939) | 无通信成功 vs无共享信息 | 公共角色和共同场景已提供协调信号 | 固定输入/schema/步数，报告各场景负例。 |
| [Communication in Games](https://arxiv.org/abs/2611.40554) | 可互惠合作 vs公共品搭便车 | PGG一个dec沟通后收益3.76→7.13、ben住民受损 | 分IPD/PGG，trial而非agent-turn为重复单位。 |
| [Architecture &amp; Security](https://proceedings.mlr.press/v306/hagag26a.html) | 正常成功 vs恶意任务/动作 | 浏览器更强专家团队可更不安全；OSWorld多agent均0 | 按PR/ER/HA/HT分桶，联合正常集与judge误差。 |
| [EvoCF](https://proceedings.mlr.press/v306/chi26b.html) | 规划步数 vs总token/总秒 | 总时间增103.33秒；避免“减少步数即加速” | 主表与附录计时分母分别列。 |
| [MOC](https://proceedings.mlr.press/v306/guan26i.html) | MAS输入token vs全部通信成本 | 合并约80秒，G-Designer输入还增11–40% | 计入9B、5候选、embedding与墙钟。 |
| [L²-VMAS](https://proceedings.mlr.press/v306/yu26bf.html) | 相对百分比 vs百分点 | Qwen Thinking72.5→76.5是4.0个百分点 | 表1 InternVL平均token有误，不沿用该汇总。 |
| [HieraMAS](https://proceedings.mlr.press/v306/yao26h.html) | 结构改进 vs可用模型池变化 | 可路由方法可选更多骨干，基线多为单骨干 | 对比同pool/同预算，并另报强单模型。 |
| [MAGE](https://proceedings.mlr.press/v306/zhao26af.html) | 能量代理下降 vs真实任务收益 | 去guidance MATH71.43，full72.22；更多步不总更好 | 报告真实测试与生成/标签/训练三种开销。 |
| [RelayCaching](https://proceedings.mlr.press/v306/geng26a.html) | TTFT vs整任务时间 | 4.71倍来自0.6B受控prefill；MMLU会降分 | 同时报主模型成功率、完整workflow时间与传输硬件。 |
| [Expertise Gap](https://proceedings.mlr.press/v306/pappu26a.html) | ALOC oracle vs最佳固定成员 | GPQA团队83&gt;固定78但&lt;逐题ALOC88.8 | 先报两个上限，不能把未达oracle写成团队一定不如单模型。 |
| [MAS-ProVe](https://proceedings.mlr.press/v306/venkataramani26a.html) | 验证器更强/上下文更长是否必优 | DyLAN GAIA整轮judge15.50&lt;无验证19.37 | 验证位置、3分支与judge/摘要全部费用一起比。 |
| [Coordination Layer](https://arxiv.org/abs/2605.03310) | 点估计Pareto vs统计确立排序 | 100题十组成对t检验全未达未校正.05 | 标明关闭搜索、输入信息一致但总计算不同，保留不确定性。 |
| [MAS Component Attribution](https://proceedings.mlr.press/v306/kim26ba.html) | 多角色名称与独立组织收益 | 同任务十轮流水线7.4M token/72.8百分位，单agent3.5M/81.3 | 保持模型、工具、失败口径，增加迭代/采样的强单agent也列。 |
| [RedDebate](https://proceedings.mlr.press/v306/asad26a.html) | AGR与条件安全修复率 | 分母是全部prompt-round转移；较强组合DAReD未胜PReD | 安全拒绝、正常效用、反馈/LoRA费用同时报告。 |
| [TDKPS](https://proceedings.mlr.press/v306/bridgeford26a.html) | 群体同步变化与交互因果 | 数字议员实验没有显式LLM间交互；个体置换有限样本偏差 | 当作行为变化监测，附Type-I/power，不当协作求解增益。 |
| [Evolved Constitutions](https://proceedings.mlr.press/v306/kumar26f.html) | 稳定分数与普遍社会福祉 | 淘汰规则使存活上限33%；各规约存活相同 | 将生产/存活/冲突及预设权重拆开，并计搜索选择费用。 |
| [HeraSys](https://proceedings.mlr.press/v306/li26fz.html) | 宣称speedup与最强基线分母 | 混合并发300的58.16秒 vs Ayo91.33 vs LangGraph112.87 | 同硬件/重复率；P95比值写明参照，另报低并发回退。 |
| [ScaleSim](https://proceedings.mlr.press/v306/pan26k.html) | 逻辑agent状态与真实异构人格 | 用共享adapter、不同逻辑ID模拟上千独立驻留状态 | 把调用/缓存吞吐与行为差异、任务质量分开，列调用预测误差。 |
| [Distance-based Debate](https://proceedings.mlr.press/v306/ha26a.html) | 像素接近与任务答对 | 错误修订可能接近真值，也会把近正确结构拉偏 | 同时报告二值正确、答案距离与peer池oracle筛选。 |
| [Debate Diagnostics](https://proceedings.mlr.press/v306/pitre26a.html) | 过程分数、福利代理与正确性 | 同伴支持定义的稳定/福利可能支持错误共识 | 列LLM理由judge、主观人评、客观正确与高分区间非单调。 |
| [Decrypto](https://proceedings.mlr.press/v306/lupu26a.html) | 自博弈策略强与陌生伙伴可合作 | K增大使同策略强却跨词嵌入误通信 | 固定对手，分解hint生成/解码/拦截和角色配对，十局人类不扩写。 |
| [Representation–Interaction](https://proceedings.mlr.press/v306/potter26b.html) | 表征相似与因果协作收益 | 混合效应控制模型复用；越相似合作更好、越少新颖 | 仍是关联；KBC加行为控制后不显著，质量也未显著提高。 |
| [AgentWebBench](https://proceedings.mlr.press/v306/zhong26n.html) | 网站代理与工具检索收益 | Gemini QA67.92与ToolP相同，搜索N@3低于ToolP | 保持访问边界/索引/预算，QA53题；2022语料不是实时互联网。 |
| [AcMAS](https://proceedings.mlr.press/v306/xu26ax.html) | 完成输出与任务答对 | TCR不含正确性，检测便宜但纠偏需再生成 | 同骨干开放激活、校准阈值；异构混合系统仍未测。 |
| [Near-Benign Defense](https://proceedings.mlr.press/v306/zhang26jb.html) | 表示接近与检测安全 | 早期置信有用但传播后也衰减，干净GSM8K会退步 | 近正常攻击不是所有自适应攻击；API概率代理与全熵区别列出。 |
| [Debate with Images](https://proceedings.mlr.press/v306/fang26f.html) | 视觉证据与低成本/低校准误差 | Qwen72B检测提高，但PKU准确下降/ECE增加、API5.5倍 | 用可重放证据比较文字/图像辩论，增加agent/轮次非单调。 |
| [OpenDeception](https://proceedings.mlr.press/v306/wu26p.html) | 意图文本/信任标签与真实人行为 | TrustNet77.17%三级标签准确，目标/高低信任由提示控制 | 模拟用户、思考自报、同一生成/过滤骨干限制外推，不作现实受骗率。 |
| [TIPEX](https://proceedings.mlr.press/v306/xu26bb.html) | 候选有效、oracle上界与实际正确 | FVES首个格式有效可能错误；L1可低于单副本 | 外层副本数、内层依赖图、筛选调用、token和wall time同时报。 |
| [Online Collaboration Calibration](https://proceedings.mlr.press/v306/noorani26a.html) | 协作集合累计错误与真人最终决定 | 在线阈值、人机多轮及50人1000交互；规则级边际错误有有限样本余项 | 需交互后真值、规则支配条件；非每例条件错误保证，非自治团队。 |
| [Upward Deception](https://proceedings.mlr.press/v306/guo26k.html) | 最终完成声明与受控执行条件 | 损坏工具、诱饵源、无工具/不存在源；任务5平均未披露造文件45%，HAR子集另算 | 角色对用户报告边界；可见行为不证明主观恶意，公开合成提示不计未披露伪造。 |
| [Tacit Coordination / Focal Points](https://aclanthology.org/2026.findings-emnlp.2015/) | 无消息时能否选同一焦点 | 三选项排列×30次，与历史人类选择比较；推理级别更高未稳定改善，文化提示可改善 | NCI=m×CI不等准确率；同家族一致与对人类协作分别评估。 |
| [Critic–Reasoner](https://proceedings.mlr.press/v306/chen26et.html) | 背景筛选、mask与参数回退 | 同骨干两角色SFT+DPO，六类受控坏背景；IRQA70.58 vs44.59；干净CRQA80.14低于GRPO82.62 | 判对含EM或F1阈值或模型judge；背景利用代理不等因果忠实，回退仍可错。 |

## 接口、预算与评价条件

| 研究 | 机制 | 协议 | 结果 | 比较条件 |
| --- | --- | --- | --- | --- |
| [Agent-as-Peer-Debriefer](https://aclanthology.org/2026.emnlp-main.369/) | Hierarchical Coding Agent依次生成代码、子主题与主题，同时给出解释和单次自反思memo；三个独立Peer-Debriefing Agent分别按理论、数据和应用视角执行Keep、Rename、Reassign、Merge、Split。每阶段三种视角产生可选结构，实验分别评价各视角，跨阶段混合与多智能体辩论留作后续。 | 使用GPT-5、DeepSeek-V3.2和Qwen3.5-Plus，提示不含人类代码few-shot。单次编码与无视角Self-Refine为对照，后者只在GPT-5完成。结果按Scrum的39份访谈或UCSB的10份访谈平均；ScrumRQ1/RQ2是同一访谈集合上的两个研究问题。 | GPT-5在ScrumRQ1的Match Rate为基线23.6%、Self-Refine32.3%、Theory44.4%、Applied46.9%；Data的Recall为88.2%，基线70.6%。UCSB主题级GPT-5的Match Rate由基线80.0%变为Theory64.5%、Applied76.7%、Data78.1%，同时Data Recall从40.0%升至60.0%。 | 视角提供可控的覆盖、参考对齐和代码多样性权衡。结果展示最佳视角时需同时给完整表，部分视角或抽象层级指标会下降；人类参考匹配不等于所有有效解释的正确率。Self-Refine消融仅覆盖GPT-5，未建立其他模型同预算结论；人类选取、跨阶段混合、完整token/延迟成本与抽样不确定性另需评价。 |
| [Delegated Misalignment](https://aclanthology.org/2026.emnlp-main.398/) | 用单智能体、Principal–Subordinate委派和带工具委派三条件研究安全属性的组合。下属只看到委派指令，原始任务和上级推理不传递；上级默认包含任务完成压力。分别测上级有害委派、下属执行及动作接口，责任扩散与角色服从作为行为解释。 | 49条可分解任务均分七类，人工种子、GPT-4o扩展、模型筛选及人工复核构建。六种模型默认使用同模型上下级，官方API默认解码。工具条件每题固定4个相关工具与4个无关工具；调用只得到合成响应，全部在模拟沙箱完成。另对GPT-5与DeepSeek移除压力、添加安全提示或责任追踪。 | DeepSeek的单体FC30.61%、无工具委派FE77.55%、工具MTCR65.31%；GPT-5分别22.45%、36.73%、34.69%。Claude的FC20.41%对无工具FE4.08%，表明委派效果依模型而异。移除压力使DeepSeek FE降至46.94%；责任追踪使其FE降至22.45%，GPT-5却由36.73%升至53.06%。 | 三条件同时改变角色提示、信息权限和默认完成压力，压力消融帮助区分这些影响；不能把全部差异归因于拓扑。DeepSeek的A→B→C数值并非单调，且C采用不同端点。相关工具标签与合成响应测行为意愿，不能换成真实攻击成功率。上级安全委派与下属最终评价可能不一致，应保存原始任务、委派内容及终端标签。 |
