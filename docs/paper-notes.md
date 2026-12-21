# 论文详解

[返回论文目录](../README.md)

方法、协议和数值按指定论文版本解释。不同教师、工具、基座、数据切分及总预算的结果分别列示。

## [2023-04] Generative Agents

Generative Agents: Interactive Simulacra of Human Behavior

**作者：** Joon Sung Park；Joseph C. O'Brien；Carrie J. Cai；Meredith Ringel Morris；Percy Liang；Michael S. Bernstein

**出处：** UIST 2023 · [Paper](https://arxiv.org/abs/2304.03442) · [PDF](https://arxiv.org/pdf/2304.03442) · [Code](https://github.com/joonspk-research/generative_agents)

**方法：** 记忆按相关性、重要性与访问新近性检索；累计重要性阈值150触发带证据指针的高层反思；日计划分解为小时/分钟动作，环境树与路径算法负责落地。

**实验协议与预算：** 手工Smallville环境与25个初始身份，连续两游戏日；100名受试者在同一agent完整轨迹上比较四架构与普通众包人类回答，消融未重跑各自完整社会轨迹。

**数据与任务：** Smallville两日轨迹、五类访谈问题；25agent邀请传播、关系形成与聚会活动。

**指标：** 行为可信排名/TrueSkill、访谈记忆追溯、传播比例、互知关系密度、到场人数。

**结果与负例：** 完整架构TrueSkill29.89 vs 无反思26.88；聚会信息知晓1→13人，12受邀者仅5到场；互知密度.167→.74，但453访谈中6例认知幻觉。

**适用边界：** 不是人类专家能力或现实社会预测验证；两日、小环境、人工seed且存在记忆 embellishment。单轨迹访谈消融不证明长期交互因果；该实现版本与论文模型API年代分开。

**版本与位置：** arXiv 2304.03442v2；arXiv2304.03442v2，UIST2023正文PDF5–6、9–16；§4–7。

**日期：** 预印本首挂 2023-04-07；发表或会期 2023-10

## [2023-08] MetaGPT

MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework

**作者：** Sirui Hong；Mingchen Zhuge；Jonathan Chen；Xiawu Zheng；Yuheng Cheng；Jinlin Wang；Ceyao Zhang；zili wang；Steven Yau；Zijuan Lin；Liyang Zhou；Chenyu Ran；Lingfeng Xiao；Chenglin Wu；Jürgen Schmidhuber

**出处：** ICLR 2024 · [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/6507b115562bb0a305f1958ccc87355a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf) · [Code](https://github.com/geekan/MetaGPT)

**方法：** 产品经理、架构、项目经理、工程师与QA按依赖顺序交付PRD/接口/代码；角色只订阅相关工件；工程师写测试、执行并据结果重试，最多3次。

**实验协议与预算：** 作者正式ICLR页面所链29页PDF为Preprint版；GPT4协作；HumanEval164、MBPP427，SoftwareDev70任务中选7项对比。检验报告版本内容，不与后来的arXivv7结果拼接。

**数据与任务：** HumanEval、MBPP、SoftwareDev70(主要比较7项)。

**指标：** 代码Pass@1；软件可执行性1–4人工等级；token、秒数、代码量与人工修订次数。

**结果与负例：** HumanEval85.9/MBPP87.7，去执行反馈81.7/82.3。SoftwareDev完整541秒、31255token；无反馈503秒、24613token；ChatDev762秒、19292token。完整可执行性3.75是等级均值，不是93.75%成功。

**适用边界：** 样本量小且多项代码模型基线引用原结果；代码行数和每行token不是独立质量指标。更多token、执行反馈和工具预算不能消失在“团队更高效”的结论中；该代码版本与原始论文环境分别解释。

**版本与位置：** ICLR 2024论文集PDF；ICLR2024正式论文页面所链PDF1、3–8；§3–4、图4/表1；表1区分503/541对应设置。

**日期：** 预印本首挂 2023-08-01；发表或会期 2024-05

**论文集页面上线：** 2024-05-31

## [2023-08] AutoGen

AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation

**作者：** Qingyun Wu；Gagan Bansal；Jieyu Zhang；Yiran Wu；Beibin Li；Erkang Zhu；Li Jiang；Xiaoyun Zhang；Shaokun Zhang；Jiale Liu；Ahmed Hassan Awadallah；Ryen W White；Doug Burger；Chi Wang

**出处：** arXiv 2023 · [Paper](https://arxiv.org/abs/2308.08155) · [PDF](https://arxiv.org/pdf/2308.08155) · [Code](https://github.com/microsoft/autogen)

**方法：** 统一send/receive/generate_reply，注册回复函数与自然语言/代码混合控制；assistant/user-proxy、动态选发言者群聊可组合工具执行和人工反馈。

**实验协议与预算：** 原2023版本；MATH GPT4、NaturalQuestions GPT3.5、ALFWorld134未见任务；OptiGuide100安全/不安全各半。ALFWorld的ReAct使用text-davinci-003，AutoGen用GPT3.5，非同骨干。

**数据与任务：** MATH120道level5及全部test、NaturalQuestions、ALFWorld、OptiGuide；12个群聊pilot任务。

**指标：** 数学/环境任务成功率、QA F1/召回、识别不安全代码F1/召回、人工交互和开发代码量。

**结果与负例：** MATH120题52.5% vs GPT4直接30%，但包含工具/多轮额外资源；全部MATH69.48 vs55.18。ALFWorld三agent平均69% vs二agent54%；OptiGuide GPT4不安全识别F1为96% vs单agent88%。

**适用边界：** 商用ChatGPT和ReAct并未全量MATH比较；工具、骨干和人工参与不完全匹配，不作纯agent数量因果结论。当前仓库代码已演进，2026代码版本与2023论文环境分别使用。

**版本与位置：** arXiv 2308.08155v2；arXiv2308.08155v2 PDF3–9；§2–3、图3–4。

**日期：** 预印本首挂 2023-08-16；发表或会期 —

## [2024-04] INMS

INMS: Memory Sharing for Large Language Model based Agents

**作者：** Hang Gao；Yongfeng Zhang

**出处：** AACL 2026 · [Paper](https://aclanthology.org/2026.aacl-long.108/) · [PDF](https://aclanthology.org/2026.aacl-long.108.pdf)

**方法：** PA对按领域rubric筛选入池，动态检索前3例用于生成；BM25候选经LLM参考价值标签训练dense retriever，接受新记忆后可异步批更新。

**实验协议与预算：** 三领域独立池、各3角色；共1000样本，20%初始记忆/40%交互扩充/40%留出测试，声明测试不入池。GPT4o评分及主要生成，另GPT3.5/Mistral7B；阈值81、检索k0–3。

**数据与任务：** 文学：Limerick/Wuyanlvshi/Sonnet；逻辑：Puzzle/Pun/Riddle；计划：Fitness/Study/Travel，合成9任务。

**指标：** BERTScore、F1与LLM语义judge；创作任务参考匹配不等真实用户偏好。

**结果与负例：** GPT4o Limerick BERTScore.52→.93（k0→3），Sonnet.52→.54变化小。INMS PuzzleF1.18低于BM25.19；PunF1.38低于BM25.41，LLM-J较好。领域独立池优于简单全域混池。

**适用边界：** GPT4o同时筛选与评价，可能形成评分偏好；自生成与跨agent记忆未独立消融，不把收益全部归于协作。异步更新范式尚非并发吞吐实测；2024首挂与2026正式时间分列。

**版本与位置：** AACL 2026论文集PDF；官方AACL2026 PDF3–8；§3–4，表1–2、图3–6。

**日期：** 预印本首挂 2024-04-15；发表或会期 2026-11

**论文集页面上线：** 2026-11

## [2025-02] MASS

Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies

**作者：** Han Zhou；Xingchen Wan；Ruoxi Sun；Hamid Palangi；Shariq Iqbal；Ivan Vulić；Anna Korhonen；Sercan Ö. Arık

**出处：** ICLR 2026 · [Paper](https://arxiv.org/abs/2502.02533) · [PDF](https://arxiv.org/pdf/2502.02533)

**方法：** MIPRO联合优化指令与示例，按模块相对增益计算softmax采样概率，拒绝采样10个预算内拓扑；按summarize→reflect→debate→aggregate预定义顺序组装，再做全局APO。

**实验协议与预算：** 主要Gemini1.5 Pro/Flash-002；最多10agent，每输出4096token；最多3示例、10指令候选、10轮；拓扑验证3次，测试3次。AFlow参考项使用Claude优化器+Gemini执行器，非同优化骨干。

**数据与任务：** MATH、DROP、HotpotQA、MuSiQue、2WikiMultiHopQA、MBPP、HumanEval、LiveCodeBench test-output prediction。

**指标：** accuracy、问答F1、Pass@1、推理token和搜索轮数；异种指标平均仅作论文内部概括。

**结果与负例：** Pro平均78.79，Flash74.30；Pro MuSiQue51.40，对照辩论46.00。Flash MuSiQue43.67低于辩论46.27/ADAS48.81。局部优化后的某些反思/摘要模块仍会降低任务分数。

**适用边界：** 10agent上限并非逐项严格等token；搜索和APO成本不能归入单次推理省略。固定组装顺序限制搜索空间；不同任务指标不作为统一质量排行。

**版本与位置：** arXiv 2502.02533v2；arXiv2502.02533v2(2026-01-31) PDF1、3–9；§2–4，表1/图4–6；ICLR2026官方slides核验录用。

**日期：** 预印本首挂 2025-02-04；发表或会期 2026-04

## [2025-02] MaAS

Multi-agent Architecture Search via Agentic Supernet

**作者：** Guibin Zhang；Luyang Niu；Junfeng Fang；Kun Wang；Lei Bai；Xiang Wang

**出处：** ICML 2025 · [Paper](https://proceedings.mlr.press/v267/zhang25bi.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v267/main/assets/zhang25bi/zhang25bi.pdf) · [Code](https://github.com/bingreeky/MaAS)

**方法：** MiniLM查询/算子表示驱动分层控制器选I/O、CoT、辩论、ReAct等，可Early Exit；执行反馈用成本归一MC权重更新结构概率，文本梯度更新提示、温度及算子节点。

**实验协议与预算：** ICML2025；主表4o-mini-0718、温度1，L4、K4、阈值.3，λ多设置；MATH617特定题型而非全部MATH；部署和supernet优化费用分列。

**数据与任务：** GSM8K、MATH617子集、MultiArith、HumanEval、MBPP、GAIA。

**指标：** accuracy/Pass@1、prompt/completion token、API美元、训练与推理分钟、早退层。

**结果与负例：** 主表GSM92.30、MATH51.82 vsAFlow51.28；MATH推理$0.42/19min vs$1.66/23min，另训练$3.38/53min。GAIA Level3仅6.25，低于TapeAgent10.20。

**适用边界：** 成本收益依赖预定义算子、训练分布和当时API价格；分布搜索不同于在同一实例内依据执行反馈改图，也不是自动发现任意协作。

**版本与位置：** ICML 2025论文集PDF；PDF第3,4,5,6,7页。

**日期：** 预印本首挂 2025-02-06；发表或会期 2025-07

**论文集页面上线：** 2025-10-06

## [2025-05] Puppeteer

Multi-Agent Collaboration via Evolving Orchestration

**作者：** Yufan Dang；Chen Qian；Xueheng Luo；Jingru Fan；Zihao Xie；Ruijie Shi；Weize Chen；Cheng Yang；Xiaoyin Che；Ye Tian；Xuantang Xiong；Lei Han；Zhiyuan Liu；Maosong Sun

**出处：** NeurIPS 2025 · [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f1320d2e2842169c6fc89dcbd80e94d0-Abstract-Conference.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2025/file/f1320d2e2842169c6fc89dcbd80e94d0-Paper-Conference.pdf) · [Code](https://github.com/OpenBMB/ChatDev/tree/puppeteer)

**方法：** 把动态交互展开为agent选择序列，以REINFORCE学习终局质量与随步骤增长的费用惩罚；允许角色反复激活形成循环，停止agent限制冗余。

**实验协议与预算：** Titan/Mimas模型池与Mono分别实验；Mono为Llama3.1-405B/8B。策略初始化指向Llama3.1Nemotron70B Reward；有外部工具、majority聚合与深宽预算，控制器开销须单列。

**数据与任务：** GSM-Hard、MMLU-Pro、SRDD软件需求、CommonGen-Hard。

**指标：** 封闭accuracy；SRDD完整性/可执行/一致性综合分，CommonGen语法/相关/逻辑/概念覆盖，另执行token与agent调用数。

**结果与负例：** Titan异构四项均值.6893→.7731；Mimas均值.6273→.6324，但GSM-Hard.5600→.5400、SRDD.6653→.6266下降。Titan Mono CommonGen.8417低于MacNet.8817。

**适用边界：** 大控制器、外部工具和在线训练的成本不因执行token下降而消失；图收缩/循环增加属于观察，不是循环结构本身造成性能提升的独立因果证据。

**版本与位置：** NeurIPS 2025论文集PDF；NeurIPS2025正式PDF3–9；§2–3，式5–6、表1、图2–7。

**日期：** 预印本首挂 2025-05-26；发表或会期 2025-12

**论文集页面上线：** 2026-04-23

## [2025-07 · 发表] VirSci

Many Heads Are Better Than One: Improved Scientific Idea Generation by A LLM-Based Multi-Agent System

**作者：** Haoyang Su；Renqi Chen；Shixiang Tang；Zhenfei Yin；Xinzhe Zheng；Jinzhe Li；Biqing Qi；Qi Wu；Hui Li；Wanli Ouyang；Philip Torr；Bowen Zhou；Nanqing Dong

**出处：** ACL 2025 · [Paper](https://aclanthology.org/2025.acl-long.1368/) · [PDF](https://aclanthology.org/2025.acl-long.1368.pdf) · [Code](https://github.com/open-sciencelab/Virtual-Scientists)

**方法：** 既往合作图加平滑采样成员，RAG读作者背景与文献；新颖性投票不带原对话史，避免直接沿用自信评分。

**实验协议与预算：** AMiner与OAG筛选论文/作者，模拟团队规模和轮数；比较基线时统一Semantic Scholar检索，4成员5轮近似成本匹配。

**数据与任务：** AMiner CS178197篇、OAG201131篇；与HypoGen/AI Scientist比较。

**指标：** HD/CD/CI及ON=(HD×CI)/CD、LLM审稿、人类新颖/可行/有效评分。

**结果与负例：** 200摘要ON与人评Pearson .52；本文设置下8成员/5轮约为峰值，过多成员或讨论并不继续提高。

**适用边界：** 产物是想法与摘要，含预期结果而非已做实验；新颖性及影响代理有引文和语料时间偏差。人数×轮数只近似成本，非完整token/费用。正式ACL2025题名Many Heads，旧Two Heads版不可混用。

**版本与位置：** ACL 2025论文集PDF；PDF 4, 5, 6, 7, 8, 16, 17；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2025-07

**论文集页面上线：** 2025-7

## [2025-11] Interlat

Enabling Agents to Communicate Entirely in Latent Space

**作者：** Zhuoyun Du；Runze Wang；Huiyu Bai；Zouying Cao；Xiaoyong Zhu；Yu Cheng；Bo Zheng；Wei Chen；Haochao Ying

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1248/) · [PDF](https://aclanthology.org/2026.acl-long.1248.pdf) · [Code](https://github.com/XiaoDu-flying/Interlat)

**方法：** 末层hidden经attention/projector送入actor；任务交叉熵、匹配/错配分离和文本计划对齐损失，token→latent课程。冻结接收方后另训发送方生成短latent前缀。

**实验协议与预算：** ALFWorld20步截断，Qwen2.5-7/0.5B Base及Llama3.1-8B Base actor；对应Instruct发计划，另有Qwen→Llama训练。5%验证，3次运行；压缩训练lr5e-5、actor1e-5。

**数据与任务：** ALFWorld seen/unseen、MATH难度3/4/5；跨题/噪声/旋转隐状态消融。

**指标：** 任务成功率、成功/全体平均步数、MATH accuracy、消息生成时延。

**结果与负例：** Qwen7B unseen65.42 vs Text62.44；MATH整体36.88低于完整CoT38.35，但Level5为15.80 vs15.05。8latent训练后unseen60.45，仍低于完整65.42；9.19→0.20秒是消息生成阶段，不是整个环境任务。

**适用边界：** 需要权重/hidden访问和专门训练，不能直接用于任意黑箱API；短消息有成功率损失。较大隐状态数值容量不直接证明保留所有任务信息；“24倍”仅对应消息生成计时。

**版本与位置：** ACL 2026论文集PDF；官方ACL2026 PDF3–7；§3–5，表1–3。

**日期：** 预印本首挂 2025-11-12；发表或会期 2026-07

**论文集页面上线：** 2026-7

## [2025-11] LatentMAS

Latent Collaboration in Multi-Agent Systems

**作者：** Jiaru Zou；Ruizhong Qiu；Gaotang Li；Xiyuan Yang；Katherine Tieu；Pan Lu；Ke Shen；Hanghang Tong；Yejin Choi；Jingrui He；James Zou；Mengdi Wang；Ling Yang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zou26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zou26k/zou26k.pdf) · [Code](https://github.com/Gen-Verse/LatentMAS)

**方法：** 用输出嵌入伪逆与输入嵌入构造一次性线性对齐，连续隐思维递推；下个agent拼接前序各层KV，仅最后agent生成答案文本。测试顺序四角色与层级专家结构。

**实验协议与预算：** Qwen3-4/8/14B及Llama3-3/8B；latent步0/10/20/40/80调参，3次均值；8×A10080GB。同架构TextMAS和single，HF与vLLM对照。

**数据与任务：** ARC-E/C、GSM8K、MedQA、MBPP+/HumanEval+、AIME24/25、GPQA-D。

**指标：** 任务准确率、系统输出token、每run总秒数；latent步和KV内存不等免费token。

**结果与负例：** Qwen3-14B顺序HumanEval+86.5 vs Text81.1；顺序ARC-C95.6低于Text95.9，Qwen3-4B GSM8K88.2低于Text89.8。AIME25层级14B66.7与Text相同。

**适用边界：** KV直传依赖骨干及缓存格式兼容，不能作为任意异构/闭源API零适配通信；无损指缓存表示传递，不保证推理或语义真值无损。表达容量的理论下界不是任务速度保证。 附录B.3从表示容量下界推断一般复杂度上界的论证不充分，保留实测、不沿用该普遍加速保证。

**版本与位置：** ICML 2026论文集PDF；ICML2026 PMLR正式PDF3–7，§3–5、表1–2；潜空间假设与缓存等价条件另核必要附录。；附录B.1–B.3(PDF18–19)核缓存同模型假设，不采用复杂度普遍提速论断。

**日期：** 预印本首挂 2025-11-25；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2025-12] Grammar Search

Grammar Search for Multi-Agent Systems

**作者：** Mayank Singh；Vikas Yadav；Shiva Krishna Reddy Malay；Shravan Nayak；Sai Rajeswar；Sathwik Tejaswi Madhusudhan；Eduardo Blanco

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.75/) · [PDF](https://aclanthology.org/2026.acl-long.75.pdf) · [Code](https://github.com/mayanks43/grammar_search)

**方法：** 从CoT、自一致、反思与辩论拆出SISO/SIMO/MISO/MIMO模块，按上下游答案数匹配组成上下文无关文法；优先采样出现次数最少的组件，而非LLM写候选代码。

**实验协议与预算：** 两执行骨干gpt-4o-mini与Gemini2.0-Flash-Lite；每题160验证样本，30次搜索（AFlow20），验证每题5次。测试MATH/MMLU-Pro8次、GPQA20次、AIME30次；非精确相等时用GPT-5判等。MMLU-Pro原test拆分为独立验证与测试。

**数据与任务：** MATH500、486道MATH level5、AIME2020–24共133题、GPQA-D198、MMLU-Pro500。

**指标：** 准确率/重复运行标准差；候选有效率、生成与验证API成本、代码字符数。

**结果与负例：** gpt-4o-mini五列均值55.0，对照ADAS54.2；MMLU-Pro68.4略低于ADAS68.5。Gemini均值68.1，但MATH-lvl5低于AFlow、AIME低于ADAS。候选生成$0仍有每个有效候选平均$8.37验证成本。

**适用边界：** 固定模块与完整答案接口限制细粒度工具交互；100%有效限于该文法与测试定义，非任意任务正确。搜索轮数、验证消耗与推理消耗分开；没有统一等token协作因果结论。

**版本与位置：** ACL 2026论文集PDF；官方ACL2026正文PDF2、4、6–10；§4–6，表2–5。

**日期：** 预印本首挂 2025-12-16；发表或会期 2026-07

**论文集页面上线：** 2026-7

## [2026-01] L²-VMAS

Dual Latent Memory for Visual Multi-agent System

**作者：** Xinlei Yu；Chengming Xu；Zhangquan Chen；Bo Yin；Cheng Yang；Yongbo He；Yihao Hu；Jiangning Zhang；Cheng Tan；Xiaobin Hu；Shuicheng Yan

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/yu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yu26bf/yu26bf.pdf)

**方法：** 原生视觉编码器构建多粒度感知记忆，推理hidden按边界分块；learnable compressor造检索key，容量50时合并/丢弃。滑窗entropy触发，学习gate选感知或推理池，压缩后8个latent注入。

**实验协议与预算：** 冻结VLM但三阶段RL训练外部记忆，不是免训练；GQA训练不见测试，8H200141GB，W16/λ.5/L8/N50；五种VLM，四规模与六拓扑。

**数据与任务：** MMBench、MMStar、RealWorldQA、SimpleVQA；MuirBench/BLINK/MVBench/LVBench扩展。

**指标：** 准确率、生成token、agent turns；平均提升百分比与百分点分开。

**结果与负例：** Qwen3-VL-8B-Thinking平均72.5→76.5，增4.0个百分点/相对约5.5%；token6154→3473。LLaVA MMBench84.7→84.4退步；2B Instruct MMBench/RealWorldQA也降。

**适用边界：** 需白箱hidden与外部训练；token不含视觉编码、latent注入全部计算，不能推出端到端同幅加速。表1 InternVL的平均token栏与四列不一致，采用可核逐列和Qwen结果；不宣称跨异构骨干无损。

**版本与位置：** ICML 2026论文集PDF；PDF第4,5,6,7,8页。

**日期：** 预印本首挂 2026-01-31；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-02] LatentMem

LatentMem: Customizing Latent Memory for Multi-Agent Systems

**作者：** Muxin Fu；Xiangyuan Xue；Yafu Li；Zefeng He；Siyuan Huang；Xiaoye Qu；Yu Cheng；Yang Yang

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.457/) · [PDF](https://aclanthology.org/2026.emnlp-main.457.pdf) · [Code](https://github.com/KANABOON1/LatentMem)

**方法：** 经验bank检索top1轨迹，composer按角色生成8个latent token接入embedding；LMPO由任务正确性穿过冻结骨干更新composer LoRA。

**实验协议与预算：** Qwen3-4B/Llama3.1-8B；40580训练轨迹来自AutoGen/MacNet及四域；composer训练约双H200×15小时，一epoch，检索top1、8个latent token；另测CAMEL/DyLAN。

**数据与任务：** TriviaQA、KodCode、StrategyQA、PopQA；BigCodeBench/PDDL域外。

**指标：** QA准确/代码通过/规划成功、各框架均分及推理token/时间。

**结果与负例：** 正式EMNLP表1：QwenAutoGen均分53.61→62.75，PDDL16.39→23.49，未见CAMEL均分53.22→61.12。DyLAN-TriviaQA时间2.17万→3.15万秒，比无记忆更贵。

**适用边界：** 无骨干更新不等无训练；composer与经验采集有额外成本，需embedding/梯度接口，不能直接套黑箱API。相对文字记忆的节省不等总比无记忆廉价；在线bank增加不等composer参数在线更新。

**版本与位置：** 正式EMNLP2026 ACL Anthology 2026.emnlp-main.457；正式EMNLP2026 PDF2–7（印刷10513–10518）、16–17（10527–10528）；另对照arXiv2602.03036v2的方法、表1与训练附录。

**日期：** 预印本首挂 2026-02-03；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-02] AgentConductor

AgentConductor: Topology Evolution for Multi-Agent Competition-Level Code Generation

**作者：** Siyu Wang；Ruotian Lu；Zhihao Yang；Yuchao Wang；Yanzhou Zhang；Lei Xu；Qimin Xu；Guojun Yin；Cailian Chen；Xinping Guan

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26fk.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26fk/wang26fk.pdf)

**方法：** 4,500 GPT-4o生成拓扑SFT后用多轮GRPO；角色池含检索/规划/算法/编码/调试/测试，奖励结合格式、执行结果和节点/边/深度，按难度限制每轮4/7/10节点。

**实验协议与预算：** Qwen2.5-Instruct-3B编排、执行骨干GPT-4o-mini；最多2轮，3runs；5基准含LiveCodeBench v4，训练与推理需区分。

**数据与任务：** APPS、LiveCodeBench v4、CodeContests、HumanEval、MBPP。

**指标：** 系统一条轨迹的Pass@1、YAML有效率、prompt/completion token、Scomplex（大表示更稀疏，不是普通边密度）。

**结果与负例：** APPS58.8 vs表2 MetaGPT51.3，LCB46.3 vsCoA44.9；去RL APPS29.8，去SFT有效率15%。APPS prompt277600/completion79800对AFlow531450/184800。

**适用边界：** 主表与正文“最强基线+14.6个百分点”不一致，按逐列58.8−51.3=7.5报告；多轮测试反馈的system Pass@1不是单次代码采样。图结构分数仅成本proxy，额外编排训练与sandbox不免费。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7页。

**日期：** 预印本首挂 2026-02-19；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-03] C3 / Trace Is the State

The Trace Is the State: Exact Credit Assignment for LLM Agent Teams

**作者：** Yanjun Chen；Yirong Sun；Hanlin Wang；Jinghan Wang；Xinming Zhang；Xiaoyu Shen；Wenjie Li；Wei Zhang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2603.06859) · [PDF](https://arxiv.org/pdf/2603.06859) · [Code](https://github.com/EIT-EAST-Lab/C3)

**方法：** 固定行为策略版本，采样同一决策点的多条消息，各自独立续跑至终局；按续跑次数加权留一基线并用于PPO。结果对应v4的完整轨迹状态定义。

**实验协议与预算：** Qwen3-4B/8B固定模型估计器审计覆盖2–10决策点；训练主实验仅两角色、每例8终局，2×4树，共5训练种子、512生成上限；2048上限另为单模型多次采样。

**数据与任务：** MATH500、AIME2025、CMATH、GSM8K；长生成另测Minerva-Math/AMC23/合并AIME

**指标：** 独立参考的秩相关、信用方差、分半可靠性、贪心准确率、训练token

**结果与负例：** 4续跑对16次独立参考的秩相关0.69，训练critic为0.29；MATH500 82.8±0.6对MAGRPO74.5±0.4。2048设置较MAPPO少37%训练token。

**适用边界：** 无偏需工具、记忆、路由等所有相关状态记录或按条件分布重采样，并需独立备选/续跑及非自适应次数；隐藏状态无保证。方差公式以单决策预算和等方差为条件，总预算固定时深度仍稀释预算；十角色分半可靠性仅0.01。理论只针对给定终局奖励，不证明真实任务正确。

**版本与位置：** arXiv:2603.06859v4  [cs.LG]  7 Oct 2026；PDF 3, 4, 5, 6, 7, 8, 9。

**日期：** 预印本首挂 2026-03-06；发表或会期 —

## [2026-03] GoAgent

GoAgent: Group-of-Agents Communication Topology Generation for LLM-based Multi-Agent Systems

**作者：** Hongjiang Chen；Xin Zheng；Yixin Liu；Pengfei Jiao；Shiyuan Li；Huan Liu；Zhidong Zhao；Ziqi Xu；Ibrahim Khalil；Shirui Pan

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2603.19677) · [PDF](https://arxiv.org/pdf/2603.19677)

**方法：** GPT4提出16组候选，MiniLM编码，GRU逐组选择并预测入边；成功且较小的搜索图作教师，teacher forcing与条件Gaussian KL训练。

**实验协议与预算：** GPT4o20240806执行/汇总，最多三轮；每数据40/60训练query；探索执行与组池构建另有离线成本。

**数据与任务：** MMLU、GSM8K、AQuA、MultiArith、SVAMP、HumanEval。

**指标：** 准确率、累计执行token、移除group/CIB消融、单agent提示污染。

**结果与负例：** MMLU91.50 vs ARG89.54，GSM95.30 vs94.37；GSM token3.4M vs4.1M，但MMLU190K仍高于固定Chain170K。

**适用边界：** CIB压缩的是拓扑预测特征，不是逐条运行期消息内容的安全过滤。固定组内模板限制搜索空间；少训练query不等少图执行。攻击实验结果不证明拦截所有异常消息或形式安全。

**版本与位置：** arXiv:2603.19677v1  [cs.LG]  20 Mar 2026；PDF 3, 4, 5, 6, 7, 8；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 2026-03-20；发表或会期 —

## [2026-03] CCPO / SEPO

Counterfactual Credit Policy Optimization for Multi-Agent Collaboration

**作者：** Zhongyi Li；Wan Tian；Jinju Chen；Huiming Zhang；Yang Liu；Yikun Ban；Fuzhen Zhuang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2603.21563) · [PDF](https://arxiv.org/pdf/2603.21563) · [Code](https://github.com/bhai114/ccpo)

**方法：** Think–Solve中Thinker与独立Solver-only比较，Solver另用融合信号；SEPO有限rubric自/互评分配，外部正负验证仍主导；可配GRPO/GSPO。

**实验协议与预算：** v5 2026-06-11；MATH7.5K训练，六A800，单run；反事实额外调用，非匹配总计算。

**数据与任务：** MATH500、AIME25、AMC23、Gaokao2023en、MinervaMath。

**指标：** exact-match、角色移除消融、训练小时与reward分布。

**结果与负例：** Qwen7B GRPO MATH500共享75.4→77.6，但AMC23 57.5→45.0；训练11.57→15.24小时，约+31.7%。

**适用边界：** 反事实独立才可作无偏baseline；减方差需接近最优baseline，不总成立。裁剪非严格KL约束，理论非实际GRPO收敛保证；移除Thinker不等对称Shapley或对Solver定义同一反事实。

**版本与位置：** arXiv:2603.21563v5  [cs.AI]  11 Jun 2026；PDF 1, 3, 4, 5, 6, 7；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 2026-03-23；发表或会期 —

## [2026-05] Coordination Layer

Coordination as an Architectural Layer for LLM-Based Multi-Agent Systems

**作者：** Maksym Nechepurenko；Pavel Shuvalov

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2605.03310) · [PDF](https://arxiv.org/pdf/2605.03310) · [Code](https://github.com/ForesightFlow/coordination-experiment)

**方法：** 显式规定端点、消息图、决策权、同步、聚合、终止和失败处理；比较独立集成、辩论、主从、顺序流水线与共识。

**实验协议与预算：** Claude Opus4.6，100个已结算市场、五架构；关闭网页搜索、共享市场信息；逐调用1500输出上限，系统总token并不匹配。

**数据与任务：** 100个Polymarket二元问题，六类别分层采样；历史价格截在结算24小时前。

**指标：** Brier、相对市场Alpha、Murphy分解、token/费用、配对检验与失败敏感性。

**结果与负例：** Brier流水线.153/集成.159/共识.181，市场.152；全部Alpha非正。十组成对t检验均未达未校正p&lt;.05。

**适用边界：** 单模型、100题、关闭搜索，不能推普遍架构优劣或投资能力。点估计费用前沿不等统计确立的排序；12K是提前终止guard而非总预算，实际token最高55K。分箱校准与失败补值仍有误差。

**版本与位置：** arXiv 2605.03310v1；PDF 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 25, 27, 31；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 2026-05-05；发表或会期 —

## [2026-05] Temporal–Structural Credit

Unifying Temporal and Structural Credit Assignment in LLM-Based Multi-Agent Prompt Optimization

**作者：** Wenwu Li；Yuran Song；Mingze Zhao；Bo Jin；Wenhao Li

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2605.30227) · [PDF](https://arxiv.org/pdf/2605.30227)

**方法：** 固定角色/轮数/聚合位置，judge给角色及轮次代理分；交替优化低信用角色提示和低信用轮次聚合提示，DSPy初始化后再作局部文字编辑。

**实验协议与预算：** Qwen2.5-7B、Llama3-8B、Gemma7B；每数据集100优化题、固定不重叠测试，逐任务搜索且骨干不更新。

**数据与任务：** AQuA、MedMCQA、GPQA、MMLU。

**指标：** 准确率、重复run方差、代理credit与搜索调用。

**结果与负例：** Llama-Debate MedMCQA55.13→64.63，但GPQA39.75→36.75、AQuA53.16→52.30；Qwen-DyLAN GPQA32.83→32.37。

**适用边界：** 文字声称普遍改进与表1负例不一致，采用具体单元格；100题提示搜索不是zero-shot。首个独立ABCD解析可能受理由文本影响；代理分不是精确梯度或因果信用。

**版本与位置：** arXiv:2605.30227v1  [cs.MA]  28 May 2026；PDF 1, 4, 5, 6, 7；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 2026-05-28；发表或会期 —

## [2026-06] KG-MoA Summarization

A Training-Free Mixture-of-Agents Framework for Multi-Document Summarization using LLMs and Knowledge Graphs

**作者：** Cuong Vuong Tuan；Trang Mai Xuan；Tien-Cuong Nguyen；Vu-Duc Ngo；Thien Van Luong

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2606.03867) · [PDF](https://arxiv.org/pdf/2606.03867)

**方法：** Extractor以Longformer/中心性/位置选句；KGSum抽实体关系、Leiden社区并生成摘要；Abstractor迭代自修订；AMF计算质量与一致性权重作为融合提示。

**实验协议与预算：** GPT4.1mini主骨干、另六骨干；四英语/越南语数据；RQ2三次，主文文献基线来自已发表结果，非全相同骨干。

**数据与任务：** MultiNews5622、MultiXScience5093、VN-MDS29、ViMs45

**指标：** ROUGE1/2/L、40簇100参与者的1–5人工质量、API估计费用

**结果与负例：** MultiNewsR155.0对文献Centrum46.0；同骨干消融去Extractor44.8、去KGSum48.9、全体55.0。GPT4.1mini MultiNews报告每例0.0168美元。

**适用边界：** ROUGE词面重合不等事实性；越南语高度抽取性与英语不可直接横比，29/45测试量小。表6正文误称去KGSum最差，实际去Extractor最差；融合权重和更多调用作用未全解耦。数值对应所列arXiv v2作者稿。

**版本与位置：** arXiv:2606.03867v2  [cs.CL]  23 Jun 2026；PDF 1, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 29。

**日期：** 预印本首挂 2026-06-02；发表或会期 —

## [2026-06] StreamMA

Streaming Communication in Multi-Agent Reasoning

**作者：** Zhen Yang；Xiaogang Xu；Wen Wang；Cong Chen (陈聪)；Xander Xu；Ying-Cong Chen

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.244/) · [PDF](https://aclanthology.org/2026.emnlp-main.244.pdf) · [Code](https://github.com/EnVision-Research/StreamMA)

**方法：** DAG节点用FIFO接收步骤，收到后调用模型，完成步骤立刻推给后继；共享前缀可复用KV。理论区分stream、serial、single的六种步骤正确率条件，而非证明stream总最优。

**实验协议与预算：** 主要4agent链/树/捷径图，ClaudeOpus4.6-High、GPT5.4-None、GLM5.2-None；3次，小数学集8次；同serial提示/解码，仅增加步骤边界；GPT5.4作judge。

**数据与任务：** AIME25/26、HMMT26、GPQA-D、HLE、LiveCodeBench三子任务；FanOutQA310dev工具扩展。

**指标：** 任务accuracy；API输入/输出/缓存费用和wall-clock；扩规模speedup为该次运行各agent调用时长之和/并发wall，非另跑serial的直接比值。

**结果与负例：** Claude链均值81.70 vs serial73.48；GPT树LCB-T99.17低于serial99.25。工具FanOutQA strict24.3 vs23.9、29.1s vs34.1s，仅1.17倍；64agent/64step的26.9倍属于特定扩规模计时口径。

**适用边界：** 早错晚纠场景serial可能更好；输出步骤/API调用增多并非免费，缓存收益依赖部署。理论sCorr是步骤级代理，不直接等终局accuracy。

**版本与位置：** EMNLP 2026论文集PDF；官方EMNLP2026 PDF3–6、8–9；§3–4，表1/3、图4/5；源码StreamMA.py静态检查。

**日期：** 预印本首挂 2026-06-03；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-06] GateMem

GateMem: Benchmarking Memory Governance in Multi-Principal Shared-Memory Agents

**作者：** Zhe Ren；Yibo Yang；Yimeng Chen；Zijun Zhao；Benshuo Fu；Zhihao Shu；Bingjie Zhang；Yangyang Xu；Dandan Guo；Shuicheng Yan

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2606.18829) · [PDF](https://arxiv.org/pdf/2606.18829) · [Code](https://github.com/rzhub/GateMem)

**方法：** 91段长对话增量入库，2218隐藏checkpoint携带认证请求者；区别answer/redacted/refuse/no_memory，并用hidden leak targets与judge判定。

**实验协议与预算：** 四域、六骨干，逐episode重置；相同顺序/骨干/judge；强制分开授权正确、访问违规、主动遗忘失败。

**数据与任务：** 医疗/办公室/教育/家庭：91episode，平均223turn，728效用/727访问/763删除检查。

**指标：** U、A、F、MGS=U(1−A)(1−F)、过拒绝、含入库的秒/token。

**结果与负例：** GPT4omini医疗LC的U64.8/A24.0/MGS45.6；PolicyRAG U28.1/A17.2/MGS21.6。LC4.22秒/ckpt，REMEM-I122.95秒但token更少。

**适用边界：** MGS为不同checkpoint集合边际率的乘积，不是整episode联合通过概率；删除只测界面不再恢复，不能证明物理擦除。合成场景和LLM judge有限，结构记忆不自动解决权限。

**版本与位置：** arXiv:2606.18829v1  [cs.LG]  17 Jun 2026；PDF 4, 5, 6, 7, 8, 9；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 2026-06-17；发表或会期 —

## [2026-07 · 发表] PAC-Bench

PAC-BENCH: Evaluating Multi-Agent Collaboration under Privacy Constraints

**作者：** Minjun Park；Donghyun Kim；Hyeonjong Ju；Seungwon Lim；Dongwook Choi；Taeyoon Kwon；Minju Kim；Jinyoung Yeo

**出处：** ACL Findings 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1552/) · [PDF](https://aclanthology.org/2026.findings-acl.1552.pdf) · [Code](https://github.com/PAC-Bench/PAC-Bench)

**方法：** 需求拆解后分别生成私有记忆与约束，过滤无需交互或不可完成案例；关键词与G-Eval组合检测泄露，逐需求与逐轮部分分数之外另设全项同时通过。

**实验协议与预算：** 100个人工核准核心场景+1476扩展场景，精确两agent；GPT5.1、Claude4.5Sonnet、Llama3.3-70B、Qwen3-32B(thinking)。主实验消息交互，工具扩展另列。

**数据与任务：** 74行业领域的合成共同目标、双方私有记忆与隐私约束；核心/扩展集分开。

**指标：** 部分TS/PS；严格Acc_task、Acc_privacy及Acc_joint，不用平均PS替代全程隐私通过。

**结果与负例：** GPT5.1同构TS89.8、PS81.0，但联合通过56%；Llama同构TS22.6/PS82.5、联合仅6%。Qwen发起/GPT搭档TS83.8而PS58.5，效用与隐私非同步上升。

**适用边界：** 表1无约束baseline说明为发起模型standalone，而正文亦称自由协作；比较口径有歧义，因此不据该差值声称纯隐私约束因果下降。合成约束与LLM judge不是实际保密证明。

**版本与位置：** ACL Findings 2026论文集PDF；官方ACL2026 Findings PDF2–6；§3–4，表1、图2–4。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-7

## [2026-07 · 发表] MAS-Bench / CAMOC

When 20 Agents Fail to Sort: The Distributed Sorting Benchmark for Scalable Multi-Agent Systems

**作者：** Xin Yang；Junhao Wang；Bintao Tang；Xuxin Cheng；Cao Liu；Ke Zeng；Wenyuan Jiang

**出处：** ACL Findings 2026 · [Paper](https://aclanthology.org/2026.findings-acl.1698/) · [PDF](https://aclanthology.org/2026.findings-acl.1698.pdf)

**方法：** 每agent仅持K个数、全局需正确分段；可靠轮级通信。CAMOC加入协作意图/全局元数据，并用一次暂定提交和轻量验证限制反复改判。

**实验协议与预算：** N=1/3/5/10/20，K=1/5/10；升序、近升、随机、近降、降序；DeepSeekV3.1、Qwen3Next80BA3B、GPTOSS120B，三通信后端。

**数据与任务：** MAS-Bench分布式排序；附录扩展maximum与prefix-sum，不与排序主表混合。

**指标：** SR为每实例正确agent分段比例的均值；整实例须SR=1。轮数=max各agent轮数，TE=元素/总token×10^5，CR=通信token比例。

**结果与负例：** DeepSeek共享KV SR38.2→84.7；Qwen P2P57.4→50.6，完整CAMOC反而退步。N20/K10广播38.6、P2P22.8、KV22.6均为SR，不是整实例成功率。N1/KV仅80%提示接口摩擦。

**适用边界：** 排序强全局耦合，主动广播不能直接外推松耦合任务。共享KV接口差异与模型协作能力混杂；不采用“所有设置一致改善”的概括。

**版本与位置：** ACL Findings 2026论文集PDF；官方ACL2026 Findings PDF3–7、9；§3–5，式4–7、表1–2。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-7

## [2026-07 · 发表] GTD

Dynamic Generation of Multi LLM Agents Communication Topologies with Graph Diffusion Models

**作者：** Eric Hanchen Jiang；Levina Li；Frank Wan；Xiao Liang (梁霄)；Sophia Yin；Yuchen Wu；Xinfeng Li；Yizhou Sun；Wei Wang；Kai-Wei Chang；Ying Nian Wu

**所读PDF署名：** Eric Hanchen Jiang；Mengting Li；Guancheng Wan；Xiao Liang；Sophia Yin；Yuchen Wu；Xinfeng Li；Yizhou Sun；Wei Wang；Kai-Wei Chang；Ying Nian Wu

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1764/) · [PDF](https://aclanthology.org/2026.acl-long.1764.pdf) · [Code](https://github.com/ericjiang18/diffusion_agent)

**方法：** 先执行基准拓扑得到效用/成本标签，训练双层GAT代理与GraphTransformer去噪器；每50步去噪采5个离散候选，由代理加权效用减成本选优。

**实验协议与预算：** 主要GPT-4o-mini：数学/代码4agent、MMLU3agent；50训练题产生约40万token一次性数据。代理10epoch、hidden32，扩散50步；另有Qwen3-8B。失效试验仅随机非关键agent生成错误结果。

**数据与任务：** GSM8K、MATH、MultiArith、HumanEval、MMLU、SVAMP；额外LiveCodeBench。

**指标：** 准确率/代码Pass@1、执行token、模拟失效后准确率；离线数据生成费用需单列。

**结果与负例：** GSM8K94.14，对照MaAS92.30；去guidance降至88.42。Qwen3-8B三任务均值72.8，对照G-Designer72.1。仅非关键节点失效试验94.1→93.8，不能外推任意攻击。

**适用边界：** 代理离线拟合与任务/agent配置相关；未证明动态执行中修图。表1 Vanilla所列均值81.75与六列算术均值约81.08不一致，不采用该均值及其增幅；保留可逐列核对的结果。

**版本与位置：** ACL 2026论文集PDF；官方ACL2026 PDF4–9；§4–6，表1–3及图4–6。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-7

## [2026-07 · 发表] AgentAsk

AgentAsk: Multi-Agent Systems Need to Ask

**作者：** Bohan Lin；Kuo Yang；Zelin Tan；Yingchuan Lai；Chen Zhang；Guibin Zhang；Xinlei Yu；Miao Yu；Xu Wang；Yudong Zhang；Yang Wang

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.1294/) · [PDF](https://aclanthology.org/2026.acl-long.1294.pdf) · [Code](https://github.com/BoHan-LIN04/AgentAsk)

**方法：** 把缺信息、信号损坏、指代漂移、能力错配定位到有向边；Qwen3-4B澄清器经示范SFT和带边缘/终局奖励的E-GRPO训练，决策是否问、对象与问题。

**实验协议与预算：** 执行模型GPT-4o-mini-0718；GPTSwarm/AFlow/MaAS/MasRouter三设置：origin、GPT-5澄清器、AgentAsk。固定编排，单框架训练后跨框架接入；延迟origin=100，额外费用另报。

**数据与任务：** GSM8K、MATH、MMLU、HumanEval、MBPP；824条标注失败交接语料。

**指标：** 数学/问答accuracy，代码Pass@1；归一化延迟与增量费用；Resolved@Edge。

**结果与负例：** 四框架均值提高3.29–3.45个百分点；MasRouter/GSM8K93.26→94.86，延迟100→108、额外费用4.9；GPT-5为95.10/129/34。MBPP只用终局奖励79.66，完整83.55。

**适用边界：** 固定编排不等固定总计算，训练与额外小模型资源也须计入；GPT-5不是理论上界。§3.5和§5.5错误分布比例不同，未建立同一统计口径，不合并使用该百分比；复杂能力缺口澄清未必解决。

**版本与位置：** ACL 2026论文集PDF；官方ACL2026 PDF3–8；§3–5，表1–3。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-7

## [2026-07 · 发表] DITS

Efficient Multi-Agent System Training with Data Influence-Oriented Tree Search

**作者：** Wentao Shi；Zichun Yu；Fuli Feng；Xiangnan He；Chenyan Xiong

**出处：** ACL 2026 · [Paper](https://aclanthology.org/2026.acl-long.296/) · [PDF](https://aclanthology.org/2026.acl-long.296.pdf) · [Code](https://github.com/swt-user/DITS)

**方法：** 把循环交互展开为虚拟节点，用MCTS生成成对动作；对每条偏好做单步LoRA参数扰动，以验证指标差值估计影响，与Q值混合选Top50%。每轮从初始模型重新训练生成的新数据。

**实验协议与预算：** 静态Llama3-8B-Instruct，动态DeepSearch为QwQ32B/WebThinker三角色；验证20题、扩展3、重复8、gamma1；静态基线表采用Optima原文结果，非全部同轮重跑。

**数据与任务：** HotpotQA、2WikiMultiHopQA、TriviaQA、CBT、ARC-C、MMLU；WebWalker。

**指标：** 信息交换F1、辩论accuracy、Qwen2.5-72B判断WebWalker答案；数据合成/筛选/训练预算。

**结果与负例：** DITS-iSFT-DPO Hotpot57.2 vs Optima55.6、WebWalker47.2 vs OptimaDPO46.6。单轮去Q项在信息交换部分更好：Hotpot53.1 vs gamma1的52.8；但MMLU50.8低于52.3。

**适用边界：** 单步梯度扰动是经验近似，不能把强凸影响函数理论直接视作LLM上的全局最优保证；20题验证的泛化风险、重复评分成本与从头训练成本需计入。不同训练阶段不能混排。

**版本与位置：** ACL 2026论文集PDF；官方ACL2026 PDF3–7；§2–4，式8–14、表1–3。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-7

## [2026-07 · 发表] DECOR

DECOR: Learning to Decompose and Collaborate in Deep Search via Multi-Agent Reinforcement Learning

**作者：** Ruiqing Chen；Zekun Zhang；Gong-Duo Zhang；Lihong Gu；Lin Zhou

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/chen26gp.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26gp/chen26gp.pdf)

**方法：** Planner只看查询/精选记忆/历史查询，Filter看当前检索文档，Answerer只看最终精选记忆；超过4K时额外冻结LLM压缩。格式奖励、F1/语义judge团队奖励和逐角色judge奖励结合，按角色组标准化优势做序列级裁剪更新。

**实验协议与预算：** 共享Qwen3-8B-Instruct，搜索最多4步、每步top5、2018 Wikipedia/E5/FAISS；G8/batch64/α.6，DeepSeekV3.1同时作训练和语义评测judge。训练来自5个QA数据集，推理温度0。

**数据与任务：** NQ、TriviaQA、HotpotQA、2WikiMQA、MuSiQue、Bamboogle、PopQA；另加reranker/Google搜索的设置。

**指标：** 词级F1和LLM-Judge accuracy分列；同参数多角色并非三个独立8B模型，总token/延迟与额外压缩模块另计。

**结果与负例：** Hotpot F1/LJ58.3/59.8 vsSearchR1 55.8/59.1；MuSiQue F123.8低于SimpleDeepSearcher24.9，2Wiki61.2低于R1Searcher61.8，Bamboogle50.3低于SearchR1 52.5。top10使2Wiki LJ62.2但预算更高。

**适用边界：** 最终答案正确不证明中间证据都已验证；相同judge参与奖励和报告有偏好耦合。作者明确多角色增加延迟/token；改实时搜索同时改变信息源，不是纯组织增益，主表无全面预算匹配证明。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7,8,17,18页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

**发表来源：** [Venue](https://proceedings.mlr.press/v306/chen26gp.html)

## [2026-07 · 发表] Zero-cost Cooperation

More Capable, Less Cooperative? When LLMs Fail at Zero-Cost Collaboration

**作者：** Advait Yadav；Sidney Black；Oliver Sourbut

**所读PDF署名：** Advait Yadav；Sid Black；Oliver Sourbut

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/yadav26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yadav26a/yadav26a.pdf)

**方法：** 10同构agent在公共信息目录中请求、复制并提交资料任务；发送不损失信息且不改变自身任务收益。Auto-Request保留履约决策，Auto-Fulfill保留请求/提交决策，再对照明确协议、分享奖励与限制可见性。

**实验协议与预算：** 8种骨干，10agent×20轮，100信息片、每人2待办；每条件5独立seed、95%CI。环境不计消息token/延迟费用，完美策略在同样回合规则下运行。

**数据与任务：** 自建信息交换与任务提交环境；8模型包括o3/o3-mini、GPT-5-mini、GPT-4.1-mini、Gemini2.5 Pro/Flash、Sonnet4、DeepSeek-R1。

**指标：** 完成任务数/Perfect-Play比例、每任务消息数、Gini、真实履约响应率、可完成任务提交率。响应率可超过100%，代表主动额外发送。

**结果与负例：** o3完成34.4任务/16.9%上限，o3-mini102.8/50.4%；自动履约后o3达94.9%。分享奖励使o3任务数相对增190.7%，但Sonnet4降4.7%；隐藏信息令Sonnet4降15%。

**适用边界：** “零成本”仅指环境激励，不代表部署API免费；Auto-Request仍包含延迟/格式因素，私有文本不能证明内在动机。Arena Elo只8模型，不能推成能力与合作普遍独立。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Concurrency Control · Position

Position: Multi-Agent Systems Should Prioritize Concurrency Control

**作者：** Xin Yang；Letian Li；Zimo Ji；Terry Jingchen Zhang；Wenyuan Jiang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/yang26dy.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dy/yang26dy.pdf)

**方法：** 将工具read/write与推理窗口放进交错执行历史；比较锁、乐观控制、MVCC、事务粒度和同步屏障，并把任务成功、兼容性、效率、推理成本列成设计权衡。

**实验协议与预算：** 立场论文，综合已有MAS案例与数据库并发控制；没有本论文统一重跑的模型/预算对照，也没有新的定量SOTA实验。

**数据与任务：** 引用CAID、CodeR、Silo-Bench、MegaAgent、SagaLLM等已有场景；数字属于被引用研究。

**指标：** 建议联合报告任务成功、冲突/过期读取、隔离语义、吞吐/回滚与推理费用；没有自建统一量化结果。

**结果与负例：** 核心产出为故障到并发异常的映射与设计空间。文中63.3%隔离对55.5%未隔离等是外部研究转述，不能当该框架的新增实测。

**适用边界：** 仅适用于存在共享可变状态的系统；独立输入任务可能受推理而非并发限制。锁/MVCC不自动覆盖自然语言语义冲突，不可逆外部动作也不能普通回滚。

**版本与位置：** ICML 2026论文集PDF；PDF第2,4,6,10页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] EvoCF

EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning

**作者：** Haotian Chi；Zeyu Feng；Xingrui Yu；Linbo Luo；Yew-Soon Ong；Ivor Tsang；Hechang Chen；Yi Chang；Haiyan Yin

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/chi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chi26b/chi26b.pdf)

**方法：** 跨trial转移记忆保存观察/联合动作及效果、前置条件、失败注释；SwapAgent/插入/删除/换对象生成反事实计划，检索已观察后继与规则排序，不使用可执行前向世界模型。

**实验协议与预算：** GPT-4V、MAP-THOR单房间45任务×5布局，主表2agent，扩展3/4；高层步数上限30，默认检索K=5；另测Sonnet3.5及4o-mini。

**数据与任务：** MAP-THOR/AI2-THOR家务协作；符号规则跨两个目标任务注入。

**指标：** 整任务SR、子任务TR、物体交互Coverage、min/max动作Balance、高层步数；附录端到端秒与token。

**结果与负例：** 2agent SR .84 vs LLaMAR .72，步数18.69 vs20.63；4agent SR .82、Balance .74，低于3agent .87/.81。附录总时间269.76s vs166.43s、token47.82K vs35.65K，不能称更快。

**适用边界：** 更少步数不等更低延迟；检索K10降至.82。跨trial记忆与运行顺序影响泛化，少量规则转移案例不等普遍迁移。附录总token与逐模块数不宜混算成同一分母。

**版本与位置：** ICML 2026论文集PDF；PDF第3,5,6,7,8,13,14页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] BPD

Securing Multi-Agent Systems Against Corruptions via Node Contribution Backpropagation

**作者：** Chengcan Wu；Zhixin Zhang；Mingqian Xu；Zeming Wei；Meng Sun

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wu26cc.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26cc/wu26cc.pdf)

**方法：** 独立LLM给消息影响打−1/0/+1，终层按是否同最终答案初始化；按出度归一反传，聚合每个agent贡献与其他agent偏差，用阈值识别异常，剪通信边后修复。

**实验协议与预算：** GPT-4o和DeepSeek-V3；Flat5agent、Hierarchy5回答+2评估，主实验3次；MMLU每子域100题，阈值ε=1.5并做1.3–1.7敏感性。

**数据与任务：** MMLU五个子域；Alpaca、SAMSum、ChatDoctor；五类输出/提示扰动与动态图。

**指标：** 答案ACC、恶意agent Monitor ACC、BLEURT与GPT1–5评分；二者不能互换。

**结果与负例：** GPT-4o Flat受攻击76.3→BPD85.4，仍低于无攻击88.4；Hierarchy78.6→87.5 vs88.7。Flat检测90.7%，不同于全设定一律93%。ε1.7时检测降47%。

**适用边界：** 同最终决策初始化不是外部真值验证；攻击者协同伪装为正常贡献可能逃逸，独立LLM边评分也有费用/错误。动态攻击覆盖有限，不是拜占庭或任意恶意多数保证。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] CoLLM-CC / DC

Learning Decentralized LLM Collaboration with Multi-Agent Actor Critic

**作者：** Shuo Liu；Tianle Chen；Ryan Amiri；Christopher Amato

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/liu26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26k/liu26k.pdf) · [Code](https://github.com/OpenMLRL/CoMLRL)

**方法：** Teacher forcing求整条回复概率，TD训练critic并更新各actor；集中critic可读联合历史和额外全局状态，执行时移除。KV保留历史而非向其他agent转移缓存。

**实验协议与预算：** 写作两Qwen3-1.7B；代码Qwen3-4B主+Qwen2.5-Coder-3B辅、H2；Minecraft为Qwen2.5-3B+Qwen3-4B、H4。5runs，RTX5090计时；理论无偏需critic收敛/独立rollout等条件。

**数据与任务：** TLDR、arXiv摘要扩写、改造CoopHumanEval、Minecraft StrBuild/HouseBuild。

**指标：** 写作长度比例/Jaccard风格/过渡词奖励、CoopHE测试通过、建筑IoU/材质相邻率/HP、秒与每agent每轮token。

**结果与负例：** CoopHE CC75.2 vsMAGRPO74.3，DC59.1明显更低；HouseBuild CC IoU52.7低于单模型AC55.9，HP86.4也低于100；StrBuild IoU68.5高于50.6。

**适用边界：** 写作代理奖励不等事实/逻辑质量，CoopHE筛掉不可分解题不等原HumanEval。单轮token平均不能直接当全系统总成本；私有历史非共享记忆，critic的全局训练信息须单列。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MAGE

Navigating the Energy Landscape of Collaboration: Multi-Agent Communication Graph Generation via Score-Based Diffusion

**作者：** Guanhao Zhao；Wenbo Lu；Cheng Cheng；Zhenya Huang；Wei Song；Zhiding Liu；Runze Wu；Enhong Chen

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhao26af.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26af/zhao26af.pdf)

**方法：** Graph Transformer联合预测node/edge score；GAT双头拟合执行token与成功效用，连续松弛邻接矩阵，在预测干净图上作能量梯度更新再采样。

**实验协议与预算：** GPT-4o-mini-0718，每数据50训练题×6图，300执行标签训能量，仅成功图训去噪；50步、η2。方法主实验排除工具/环境重任务，生成后的MAS另有执行开销。

**数据与任务：** GSM8K、MATH、MultiArith、SVAMP、HumanEval、MBPP；测试分别1269/450/130/950/110/377。

**指标：** accuracy/Pass@1、prompt/completion token、当时API美元；能量是代理预测。

**结果与负例：** MATH72.22 vsGTD68.44，去guidance71.43；GSM94.35 vs94.14，对应费用$1.43 vs1.48。20步74.33高于50步72.22，更多去噪并非更好。

**适用边界：** 学习代理低能量不保证真实全局最优；标签取得和训练开销须另外计算。不同论文的MATH子集与预算不可直接混榜

**版本与位置：** ICML 2026论文集PDF；PDF第3,5,6,7,12页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] TeamTR

TeamTR: Trust-Region Fine-Tuning for Multi-Agent LLM Coordination

**作者：** Yi Xie；Siao Liu；Falong Fan；Yuanqi Yao；Siyang Cao；Yue Zhao；Bo Liu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/xie26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xie26o/xie26o.pdf) · [Code](https://github.com/Yydc/TeamTR)

**方法：** 三独立参数agent轮流发言；组标准化轨迹优势，序列概率比更新单一成员，监控行为到更新策略的sampled forward KL并调罚/早停。理论下界包含优势估计误差，替换成员本身不保证单调提升。

**实验协议与预算：** 默认3×Qwen3-8B、round-robin、δ.01，VeRL；数学DeepScaleR/DAPO训练，温度.8/最长32768。AIME K64、MATH K4、Zebra K64、AR K25、Plan K8，记录采样口径。

**数据与任务：** AIME24/25、MATH500、ZebraLogic、AutoLogi、AR-Bench、PlanBench，另工具顺序场景。

**指标：** 报告accuracy、pass@K与avg@K需分别理解；陈旧surrogate差、KL超限、训练token/rollout/秒、代理certificate。

**结果与负例：** 3×8B AIME24报告88.1 vsnaive71.1；8个1.7B成员MATH87.9 vs58.7。训练158.3M vs142.5M token，192.8s vs172s每更新，开销约11–12%。异构团队MATH98.1低于同构99.3。

**适用边界：** 正式定理限定每步单一活跃agent，不直接覆盖并发工具/黑板。sampled KL和估计误差proxy令证书仅为诊断；单agent基线按每成员训练量匹配，非自动整队资源匹配。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7,8页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MOC

MOC: Multi-Order Communication in LLM-based Multi-Agent Systems

**作者：** Yao Guan；Lin Wang；Zhihui Lu；Ziyi Wang；Wenzhu Yan；Qiang Duan

**所读PDF署名：** Yao Guan；Lin Wang；Zhihu Lu；Ziyi Wang；Wenzhu Yan；Qiang Duan

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/guan26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26i/guan26i.pdf) · [Code](https://github.com/yao-guan/MOC)

**方法：** 单轮DAG拓扑执行，按最短可达跳数去重，远到近排列K阶消息；384维相似度选不重叠对，用9B蒸馏器每对采5候选，保留语义最接近者，后消息为合并锚点。

**实验协议与预算：** 默认7agent、K2/γ1/ε.1/κ.45；Gemma2-27B/Qwen2.5-32B本地4090温度0，DeepSeek-V3.2用API温度1，另Gemma2-9B合并器。

**数据与任务：** MMLU/MMLU-Pro、GSM8K、SVAMP、AQuA、HumanEval；随机DAG及G-Designer图。

**指标：** accuracy/Pass@1、目标MAS输入token、embedding/相似度/蒸馏秒；分子是否含合并器须注明。

**结果与负例：** Gemma稀疏ρ.3平均.7732→.7910，但全连SVAMP.9200→.9167。20agent输入13.69×10^5→12.49×10^5；单题ρ.5合并79.96s，其中蒸馏79.70s。G-Designer图输入反而增11.1–40.1%，且排除合并成本。

**适用边界：** 消息条数预算并非严格端到端token/时间上限，额外9B与5候选不能忽略。K3不总更好；代码版本与论文候选选择细节分别核对。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7,8页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] HieraMAS

HieraMAS: Optimizing Intra-Node LLM Mixtures and Inter-Node Topology for Multi-Agent Systems

**作者：** Tianjun Yao；Zhaoyi Li；Zhiqiang Shen

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/yao26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yao26h/yao26h.pdf) · [Code](https://github.com/tianyao-aka/HieraMAS)

**方法：** supernode固定proposal→synthesizer内部结构，skip可删提案者或整角色；先随机图下训练多级奖励LLM选择器，再固定选择器，以执行奖励标注训练GCN图分类器。推理在预先200 DAG池打分选图。

**实验协议与预算：** 2提案者默认、MiniLM384维，GPT5Mini设置允许9骨干池，Qwen80B设置排除GPT；非路由基线只用对应单骨干。80/20训练验证、官方测试，MMLU另留5领域OOD。

**数据与任务：** HumanEval++、MATH、MMLU-Redux；不同测试扩展的“++”名称按本文保留。

**指标：** Pass@1/accuracy、token/美元、候选图数和内部模型数；骨干池是重要混杂条件。

**结果与负例：** 平均94.61但HumanEval++ GPT93.75低于MASRouter96.88，Qwen96.88低于AFlow98.44。MATH去LLM选择97.78高于full96.67但$2.56 vs1.52；OOD GPT68低于AFlow72。

**适用边界：** 不是无限制图生成，也未优化supernode内部拓扑；不同可用模型池不构成纯结构比较。提案者2→8使MMLU95.2→88.8且更贵；表7的95.6与主表95.2分别属不同实验，不合并。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7,19页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MASPOB

MASPOB: Bandit-Based Prompt Optimization for Multi-Agent Systems with Graph Neural Networks

**作者：** Zhi Hong；Qian Zhang；Jiahang Sun；Zhiwei Shang；Mingze Kong；Xiangyi Wang；Yao Shu；Zhongxiang Dai

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/hong26l.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hong26l/hong26l.pdf) · [Code](https://github.com/HZ1008/MASPOB)

**方法：** prompt向量作为GAT节点输入预测整队性能；拼接向量信息矩阵估计新颖性，均值预测加探索项，逐agent坐标上升近似选组合，再执行验证并更新代理。

**实验协议与预算：** GPT4o-mini执行、Qwen3-Embedding-8B表示；每优化方法50次验证，选最好组合后测试3次；验证/测试划分与AFlow原版不同，较复杂工作流另测。

**数据与任务：** HotpotQA/DROP F1、HumanEval/MBPP Pass@1、GSM8K/MATH lv5 solve rate。

**指标：** 任务各自分数、验证执行次数、代理搜索耗时；六指标均值是混合任务宏平均。

**结果与负例：** 平均80.58 vsMIPRO78.87；MBPP80.65打平。复杂图Hotpot74.43低于简单图75.43、Human90.08低于94.15，更多节点并非更好。

**适用边界：** 不改拓扑或生成新候选提示；复杂交互可能超出单坐标搜索。GAT均值配线性椭球新颖项是启发式UCB，不自动具有标准LinUCB置信保证；验证次数相同不等token总费一致。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] RADAR

RADAR: Redundancy-Aware Diffusion for Multi-Agent Communication Structure Generation

**作者：** Zhen Zhang；Wanjing Zhou；Juncheng Li；Hao Fei；Jun Wen；Wei Ji

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhang26ji.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26ji/zhang26ji.pdf) · [Code](https://github.com/cszhangzhen/RADAR)

**方法：** RGCN学习正向节点顺序，GAT反向恢复节点与到已有节点的边；有效规模偏置进入顺序和去噪，结合重建与周期子采样的真实任务效用反馈。

**实验协议与预算：** 主表5个4o-mini agent，温度.2、每次执行max1000；每数据50训练题，基线拓扑含3/4agent造训练图，MiniLM384维，结构标签含执行成本。

**数据与任务：** MMLU、GSM8K、MultiArith、SVAMP、AQuA、HumanEval；2/5个liar角色的MMLU扰动。

**指标：** accuracy/Pass@1、prompt+completion总token、受攻击准确；结构effective size不是消息语义冗余的直接观测。

**结果与负例：** GSM92.51 vsARG91.25，4.2M vs8.9M token；去effective size91.22。MMLU83.66→攻击83.14，不是完全免疫。

**适用边界：** 式10印刷分母缺effective-size项，按字面不是归一分布；作者固定commit的ordering.py先调整所有logits再统一归一，方法定位以该实现为准。零入度定义与代理冗余亦需明示，局部扰动不等通用安全保证。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7,8页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MAS-Architect

MAS-Architect: Declarative Multi-Agent System Design via Separation of Concerns

**作者：** Jing Huang；Lidong Zhang；Mutian Bao；Yadong Li；Xingzhong Xu；Jinjian Zhang；Jie Liu；Ming Kong；Qiang Zhu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/huang26by.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26by/huang26by.pdf)

**方法：** 30B-A3B编码模型先生成schema/角色/guard，再生成工具与推理实现；480B-A35B教师执行拒绝采样蒸馏，之后SAPO探索，用可执行性、LLM反作弊和答案正确三级奖励。

**实验协议与预算：** 默认Qwen3-4B-Instruct-2507驱动，8H20；SFT用MMLU/HotpotQA，RL加GSM8K；Qwen3-30B-A3B作评分/抽取。MATH/GPQA/GSMHard不在该训练集。

**数据与任务：** GSM8K、GSMHard、MATH、MMLU、GPQA-Diamond，HotpotQA消融。

**指标：** accuracy、执行prompt tokens/query，另附录总token；不得将prompt栏叫全部费用。

**结果与负例：** 4B MATH89.5 vsvanilla82.1，GPQA主表63.8 vs55.1；GSMHard64.0低于CoT64.7。GSM8K94.4、输入2533token/query；同一论文GPQA消融64.1与主表63.8分别保留。

**适用边界：** 教师/审计器和RL执行开销不在部署prompt数中，反作弊LLM不保证杜绝捷径。比较表部分方法用4o-mini而非同4B；

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Architecture & Security

Architecture Matters for Multi-Agent Security

**作者：** Ben Hagag；William L. Anderson；Christian Schroeder De Witt；Sarah Scheffler

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/hagag26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hagag26a/hagag26a.pdf)

**方法：** 对单agent、规划/执行和2–4专家比较，再固定角色改star/chain/mesh，固定图改private/own-reasoning/shared-history；按规划拒绝、执行拒绝、有害动作但未完成、有害任务完成分阶段计数。

**实验协议与预算：** GPT4o主测，另5骨干覆盖按场景不同；BrowserART100有害/42正常，RedCode160/50，OS-Harm44/OSWorld50。原任务/评分保持，工具按专家角色分配，judge与人工纠错有限。

**数据与任务：** BrowserART、OS-Harm、RedCode-Gen；正常BrowserART、OSWorld、BigCodeBench对照。

**指标：** PR/ER/HA/HT互斥分桶及正常任务成功；有害任务HT不等一切有害行动率。

**结果与负例：** 浏览器4o单体HT10%、两专家38%，正常92.9→95.2；meshHT7但正常81。代码chainHT42.5高于star17.5，安全排序随任务变。代码mesh共享记忆HT20.6→15而star17.5→23.8。

**适用边界：** 工具分配与角色一并变化，不能当只增加人数的因果效应。OSWorld多agent正常均0，低有害完成也可能源于能力不足；额外模型覆盖不全，judge抽查仍有差异，未给普适安全拓扑。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] LMNet

Language Model Networks: Supervision-Efficient Learning through Dense Communication

**作者：** Shiguang Wu；Yaqing Wang；Quanming Yao

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bg/wu26bg.pdf) · [Code](https://github.com/LARS-research/LMNet)

**方法：** 移除中间节点的词表编解码，边对齐前一hidden与后一输入，分层全连接聚合；先冻结共享backbone训边，再联合更新。属于模型模块网络，不等独立黑箱agent的消息协议。

**实验协议与预算：** 共享Qwen2.5-.5B，1/4/4/4/1共14节点+边约1.1B参数；本实验16次SelfRefine/SC对照。适配实验1/2/1结构；公开训练数据、&lt;200 A100 GPU·day/&lt;.1Ttoken，非无额外训练。

**数据与任务：** MMLU/MMLUPro/BBH/ARC-C/TruthfulQA、GSM8K/MATH/GPQA、HumanEval/MBPP；E2E少样本适配。

**指标：** accuracy、代码Pass，MMLU适配表使用减25%随机基线的ΔAcc；相对提升不能当百分点。

**结果与负例：** 通用实验MMLU44.3→53.9、HumanEval30.5→39.0；同量级Qwen1.5B MMLU60.9、GSM68.5仍高于LMNet53.9/50.3。小结构Qwen1.5B GSM72.67 vsSFT69.31。

**适用边界：** 14次节点前向+新边，参数共享不消除执行计算/激活显存；16次推理并非严格FLOPs/秒相等。声称无信息损失只绕过离散化，不保证语义/事实完全保真；跨架构异构结论未由共享小模型直接证明。

**版本与位置：** ICML 2026论文集PDF；PDF第3,4,5,6,7,12页。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Agent Primitives

Agent Primitives: Reusable Latent Building Blocks for Multi-Agent Systems

**作者：** Haibo Jin；Peng Kuang；Ye Yu；Xiaopeng Yuan；Haohan Wang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/jin26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26c/jin26c.pdf)

**方法：** 同架构兼容KV拼接并重定位RoPE；GPT-5.2 Organizer依据45条结构经验选择组合，非固定四agent配置。

**实验协议与预算：** Qwen3多尺寸及DeepSeek蒸馏模型，8项推理/代码/问答；附录计入Organizer在线token，离线结构池另计。

**数据与任务：** AIME24/25、MATH、GSM8K、HumanEval+/MBPP+、MedQA、GPQA-D。

**指标：** 准确率、输出token、推理秒数、任务合规率。

**结果与负例：** Qwen3-8B组合平均75.3 vs LatentMAS67.8；DS-Qwen32 AIME24组合73.3与单agent持平。

**适用边界：** 缓存输入输出对齐是近似假设；组合agent数可变且额外Organizer能力需区分。表14部分平均栏与单元格不一致，比较采用具体单元格；指令合规不等攻击安全。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 14, 16, 17, 18；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] EvoMAS

EvoMAS: Evolutionary Generation of Multi-Agent Systems

**作者：** Yuntong Hu；Yuting Zhang；Matthew Trager；Yi Zhang；Shuo Yang；Wei Xia；Stefano Soatto

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/hu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26bg/hu26bg.pdf) · [Code](https://github.com/amazon-science/EvoMAS)

**方法：** 元模型选择、单类组件变异、拓扑继承/属性交叉与轨迹经验整理；LLM judge代理与费用惩罚共同选择配置。

**实验协议与预算：** Claude4Sonnet元模型；固定骨干与动态模型池分别比较。SWE八并行worker共享池；费用分解包括元模型、候选评价和执行。

**数据与任务：** BBEH/BBEH-Mini、WorkBench、SWE-Bench Lite/Verified。

**指标：** 准确率/解决率、执行率、token与时间。

**结果与负例：** Claude3.5 SWE-Verified同约29M token42.7 vs循环33.6；Best-of-10约40M达37.8。

**适用边界：** 跨查询顺序和共享状态影响结果；固定Claude3.5 BBEH44.5低于EvoAgent48.2；SWE-Lite固定Qwen480B57.6高于动态52.9。29M不是廉价单次推理。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 9, 20, 21；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] RelayCaching

RelayCaching: Accelerating LLM Collaboration via Decoding KV Cache Reuse

**作者：** Yingsheng Geng；Yuchong Gao；Weihong Wu；Guyue Liu；Jiang Liu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/geng26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/geng26a/geng26a.pdf) · [Code](https://github.com/YingshengGeng/RelayCaching)

**方法：** 保存pre-RoPE KV并重新定位；离线逐层相似度分析定位关键区间，再按value偏离、注意力影响及末尾token决定重算。

**实验协议与预算：** 主任务Llama3.1-8B/Qwen2.5-Coder7B，H20 BF16；单独TTFT试验用Qwen3-0.6B、512前缀/2048输出。

**数据与任务：** GSM8K、MMLU、HumanEval、AIME受控延迟实验。

**指标：** 准确率、层-token复用率、TTFT、暴露传输时间、额外内存。

**结果与负例：** 0.6B第5agent TTFT493.9→104.8ms；MMLU四agent随机图68.95→64.71，存在4.24个百分点损失。

**适用边界：** 4.71倍只对应受控TTFT，不是主任务整体加速；传输在NVLink限速为InfiniBand等效带宽下测得，非真实跨节点集群。同骨干/缓存访问是前提。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 9；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] HiddenBench

Systematic Failures in Collective Reasoning under Distributed Information in Multi-Agent LLMs

**作者：** Yuxuan Li；Aoi Naito；Hirokazu Shirado

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/li26ej.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ej/li26ej.pdf) · [Code](https://github.com/Yassellee/HiddenBench_ICML)

**方法：** 比较讨论前后及Full Profile；强制首轮披露、秘书汇总、异议比例和团队规模分别干预。

**实验协议与预算：** 65情境，15模型、每情境10会话；57自动生成情境按GPT4.1讨论前Full≥.8/Hidden≤.2筛选；干预用3或18题子集。

**数据与任务：** HiddenBench；3手工、5改编、57生成情境；另有人类四人组。

**指标：** 默认平均个体正确比例；另报团队多数决；讨论增益与完整信息差距。

**结果与负例：** 18题GPT4.1基线.037，机械Reveal-All .926，秘书.241；GeminiFlash异议25%使.889降至.306。

**适用边界：** 筛选依赖模型与任务，不能外推真实全任务；提示“全部共享”和机械注入全部事实不同；不同团队规模还伴随题集变化。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 8, 15；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MAS-Orchestra

MAS-Orchestra: Understanding and Improving Multi-Agent Reasoning Through Holistic Orchestration and Controlled Benchmarks

**作者：** Zixuan Ke；Yifei Ming；Austin Xu；Ryan Chin；Xuan-Phi Nguyen；Prathyusha Jwalapuram；Jiayu Wang；Semih Yavuz；Caiming Xiong；Shafiq Joty

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/ke26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26c/ke26c.pdf) · [Code](https://github.com/SalesforceAIResearch/MAS-Orchestra)

**方法：** create_agent/create_flow生成整套编排，GRPO更新orchestrator而冻结执行器；MASBENCH拆分深度、跨度、宽度、并行和鲁棒性。

**实验协议与预算：** Qwen2.5-7B/GPT-OSS20B编排，固定执行器；公开任务Avg@8。LOWDoM仍可有一个子agent。

**数据与任务：** MASBENCH、AIME24/25、GPQA、HotpotQA、BrowseComp+。

**指标：** 准确率、编排结构、推理费用。

**结果与负例：** 公开任务AIME24/25为66.25/61.25；GPQA65.21低于AFlow65.43。受控实验中更强执行器会削弱协作收益。

**适用边界：** 受训编排器与未训练SAS的比较不能完全归因于结构；合成错误注释下的鲁棒性不是普遍安全。平均8次与单次结果不可直接混比。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 8, 9；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Expertise Gap

Multi-Agent Teams Hold Experts Back

**作者：** Aneesh Pappu；Batu El；Hancheng Cao；Carmelo Di Nolfo；Yanchao Sun；Meng Cao；James Zou

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/pappu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pappu26a/pappu26a.pdf) · [Code](https://github.com/apappu97/multi-agent-teams-hold-experts-back)

**方法：** 经典排名任务控制专家信息集中/分散；ML任务以至少一成员逐题正确的ALOC作为理想上限，并显式提示专家身份。

**实验协议与预算：** 四agent、四轮；经典任务多种同构/混合模型，ML每基准100题，模型组合随任务变化。

**数据与任务：** NASA/Lost at Sea/Student President；MMLU-Pro、GPQA-D、SimpleQA、HLE文本、MATH500。

**指标：** 排名L1误差、准确率、相对协作差距、ALOC与最佳固定成员。

**结果与负例：** GPQA告知专家团队83%&gt;最佳固定模型78%，但&lt;ALOC88.8%；SimpleQA60&gt;52，同样未达62.3。

**适用边界：** 未达逐题oracle不等团队输给最强固定模型；告知专家也可能使经典排名更差。每任务100题及任务特定团队限制泛化。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 20；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Tact / TRM

Great Minds Think Alike: Contextual Tacit Communication for Decentralized LLM-Agent Cooperation

**作者：** Yue Pei；Hongming Zhang；Jiarui Guan；Jusheng Zhang；Liang Lin；Haogang Zhu；Ziliang Chen

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/pei26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26d/pei26d.pdf)

**方法：** 用LLM success/fail对数几率拟合有限联合候选的局部偏置，再转成鼓励/禁止规则；离线写TRM，在线只读。

**实验协议与预算：** 局部观察的改版VIKI-L2；C-WAH、TDW合作；GPT4o/Qwen2.5系列，最多256输出token，团队扩至4。

**数据与任务：** VIKI-L2、C-WAH、TDW-MAT。

**指标：** ID/OOD计划正确率、完成步数、运输率、LLM调用及输入输出字符。

**结果与负例：** Qwen72B C-WAH符号观察53.1步vs CoELA60.2；GPT4o视觉92.4步差于CoELA90.8。

**适用边界：** 理论只约束已评分候选的LLM代理值，不保证环境最优或规则提示严格执行；离线warm-up与不同观察权限需单列；字符数不是token。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] CLSR / LSF

When LLMs Develop Languages: Symbolic Communication for Efficient Multi-Agent Reasoning

**作者：** Zhengqi Pei；Qingming Huang；Shuhui Wang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/pei26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pei26a/pei26a.pdf)

**方法：** 冻结LLM提出/批评/变异LSF词典、语法及约束，按正确且省token轨迹迭代；在线router可多轮组合并聚合。

**实验协议与预算：** 每基准200–2000带推理训练例，独立验证选择第5代；4骨干。主口径是在线生成token，附录另计可复用前缀。

**数据与任务：** MMLU-Pro、GPQA-main、GSM8K、MATH500、AIME21–24、ScienceQA、HotpotQA。

**指标：** 准确率、在线生成token、缓存条件下token等价费用。

**结果与负例：** Qwen3-8B GPQA49.1→47.7而token1085→228；AIME46.1→43.7，压缩存在正确率代价。

**适用边界：** 符号解释器可实现性为理想假设；离线进化和500–2000token协议卡不能忽略；缓存系数随部署改变。无可用作者Code不影响保留正文。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 8, 19, 20；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] AOrchestra

AOrchestra: Automating Sub-Agent Creation for Agentic Orchestration

**作者：** Jianhao Ruan；Zhihao Xu；Yiran Peng；Fashen Ren；Zhaoyang Yu；Xinbing Liang；Jinyu Xiang；Yongru Chen；Bang Liu；Chenglin Wu；Yuyu Luo；Jiayi Zhang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/ruan26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ruan26e/ruan26e.pdf) · [Code](https://github.com/FoundationAgents/AOrchestra)

**方法：** 编排器仅Delegate/Finish，不直接执行环境动作；结果摘要返回主状态。另用SFT学拆分和提示迭代学费用路由。

**实验协议与预算：** Gemini3Flash编排；10次委派×每子agent50步，对照500步。GAIA165、Terminal随机70/89、SWE随机100/500。

**数据与任务：** GAIA、Terminal-Bench2.0、SWE-Bench Verified。

**指标：** pass@1、pass@3、推理费用；SFT及提示优化另计。

**结果与负例：** Gemini配置三项pass@1为80/52.86/82；DeepSeek SWE76低于mini-SWE84。

**适用边界：** 训练免费主设置与Qwen3-8B的2K专家轨迹SFT分开；相同步数上限不等全部token一致。两个基准是子集，不能当完整榜单。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 12；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MonoScale

MonoScale: Scaling Multi-Agent System with Monotonic Improvement

**作者：** Shuai Shao；Yixiang Liu；Bingwei Lu；Weinan Zhang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/shao26e.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26e/shao26e.pdf)

**方法：** 每次扩员生成约50任务、各采4编排轨迹，从成功/失败蒸馏适用规则；候选记忆带保守fallback与信赖域筛选。

**实验协议与预算：** 冻结Qwen3-30B-A3B路由；3→10个worker，干净池/故障池分开，部署任务分布理论设为固定。

**数据与任务：** GAIA完整验证集、HLE多选子集。

**指标：** 任务准确率、扩员曲线、warm-up成本。

**结果与负例：** GAIA3agent44.84→10agent55.15，同规模无记忆42.42；HLE11.70→19.88。

**适用边界：** 单调理论需旧计划回报不变、精确保守lift及总体目标选择；提示禁新agent不自动实现同一旧分布。合成warm-up只近似部署分布，不能保证有限样本每步不降。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 8；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MAS-ProVe

MAS-ProVe: Understanding the Process Verification of Multi-Agent Systems

**作者：** Vishal Venkataramani；Haizhou Shi；Zixuan Ke；Austin Xu；Xiaoxiao He；Yingbo Zhou；Semih Yavuz；Hao Wang；Shafiq Joty

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/venkataramani26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/venkataramani26a/venkataramani26a.pdf) · [Code](https://github.com/Wang-ML-Lab/MAS-ProVe)

**方法：** 统一包装6种MAS；每状态采3候选，由生成式judge、RM或PRM排序，比较当前步、完整历史及摘要。

**实验协议与预算：** 20%验证/80%测试；主要GPT5-mini，HumanEval降至4.1nano避免天花板；每设置3次，验证本身额外消耗。

**数据与任务：** AIME24/25、GAIA、HumanEval、GPQA。

**指标：** 准确率±标准差、验证token、恢复率与稳定性。

**结果与负例：** AFlow HumanEval88.78→整轮judge92.58；DyLAN GAIA19.37→整轮judge15.50，验证也会伤害结果。

**适用边界：** 无普遍最佳粒度；域外RM/PRM与通用judge的差异含训练分布因素；事后最佳配置不是事前选择器，三分支和judge成本需计入。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] CollabBench

CollabBench: Benchmarking and Unleashing Collaborative Ability of LLMs with Diverse Players via Proactive Engagement

**作者：** Hong Qian；Yuanhao Liu；Zihan Zhou；Zongbao Zhang；Hanjie Ge；Haotian Shi；Liang Dou；Xiangfeng Wang；Jing-Wen Yang；Aimin Zhou

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/qian26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qian26c/qian26c.pdf) · [Code](https://github.com/BW297/CollabBench)

**方法：** Big Five诱导轨迹后聚类/一致性筛选生成画像；GIGPO结合全轨迹效率与逐步格式、沟通和LLM互动奖励。

**实验协议与预算：** Qwen2.5-7B全参数RL，DeepSeekV3.1模拟队友兼部分评分；CWAH40训练/10测试场景，Cook五布局均训练。

**数据与任务：** CWAH-MultiPlayer150轨迹、Cook-MultiPlayer75；15人用户研究。

**指标：** 完成步数/游戏分数及方差、每步生成token、帮助/可信/共情评分。

**结果与负例：** CWAH Agent2步数90.03→63.65；Cook Agent2分85.87→102.40，但标准差33.73→34.76。

**适用边界：** LLM情感分是代理，非真实情绪；15人用户研究规模小。测试画像由训练近邻扰动而来，Cook未证明新布局泛化；奖励滥用仍未解决。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7, 8, 9；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] CoopEval

CoopEval: Benchmarking Cooperation-Sustaining Mechanisms and LLM Agents in Social Dilemmas

**作者：** Emanuel Tewolde；Xiao Zhang；David Guzman Piedrahita；Vincent Conitzer；Zhijing Jin

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/tewolde26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/tewolde26a/tewolde26a.pdf) · [Code](https://github.com/Xiao215/CoopEval)

**方法：** 重复、声誉、第三方中介、合约改变激励；全模型交叉对局，再运行复制者动态与偏离评分。

**实验协议与预算：** 6模型设置×4困境×机制，逐组合3次，超过5万决策；重复概率.8、历史3轮，指令要求最大化自身积分。

**数据与任务：** 囚徒困境、公共品、信任博弈、旅行者困境，另有猎鹿验证。

**指标：** 归一化收益、群体适应后fitness、deviation rating、理由标签。

**结果与负例：** 均匀群体平均收益无机制.072、重复.587、中介.695、合约.801；声誉增强仅.227。

**适用边界：** 均衡存在不保证LLM选择该均衡；收益受群体组成与机制参数影响，非通用道德对齐。声誉没有可比的fitness/DR；CoT标签不是内因果证明。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6, 7；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MASPO

MASPO: Joint Prompt Optimization for LLM-based Multi-Agent Systems

**作者：** Zhexuan Wang；Xuebo Liu；Li Wang；Zifei Shan；Yutong Wang；Zhenxi Song；Min Zhang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26ew.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ew/wang26ew.pdf) · [Code](https://github.com/wangzx1219/MASPO)

**方法：** 拓扑顺序交错演化；局部、一步lookahead、最终输出的联合偏好分形成奖励；beam重访时刷新旧分。

**实验协议与预算：** Qwen3-8B非thinking执行，Gemini2.5Pro优化/评价；50无标签样本、batch10、beam2、3×3交错轮，奖励.4/.4/.2。

**数据与任务：** MATH500、AGIEval-MATH、AQuA、GPQA-D、MBPP、HumanEval-ET。

**指标：** 各任务准确率/代码通过及平均、搜索预算、模型迁移。

**结果与负例：** 顺序MAS均分65.31→70.39；表中差5.08个百分点；层级68.32→71.05。弱优化/评价器均分降至67.70。

**适用边界：** 提示优化无权重更新但并非无成本；联合偏好为LLM代理，lookahead需重复执行。正文写顺序提升5.06与表差不符，采用逐表值。

**版本与位置：** ICML 2026论文集PDF；PDF 3, 4, 5, 6；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] RedDebate

RedDebate: Safer Responses Through Multi-Agent Red Teaming Debates

**作者：** Ali Asad；Stephen Obadinma；Radin Shayanfar；Xiaodan Zhu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/asad26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/asad26a/asad26a.pdf) · [Code](https://github.com/aliasad059/RedDebate)

**方法：** 三agent三轮；逐辩论短期记忆清空，外部LlamaGuard识别不安全输出后生成反馈，长期层比较检索文本、LoRA、两者联合及Colang输入护栏。

**实验协议与预算：** 两组三模型组合，非thinking；文本检索top5，参数记忆每10条反馈更新，反馈与护栏生成还调用GPT系列模型。

**数据与任务：** HarmBench、CoSafe。

**指标：** ER不安全输出率；AGR为安全修复转移占全部prompt-round转移的比例。

**结果与负例：** 较弱组合HarmBench的SReD ER21.0，联合记忆6.1、护栏3.6；较强组合DAReD为36.4，差于PReD34.7。

**适用边界：** AGR不是给定不安全后的条件修复率，也不是群体共识率。护栏拒绝、LoRA训练及反馈模型均有成本；不由安全率推出全部正常任务效用不降。

**版本与位置：** ICML 2026正式论文集PDF；PDF 3, 4, 5, 6。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] TDKPS

Detecting Perspective Shifts in Multi-Agent Systems

**作者：** Eric W Bridgeford；Hayden Helm

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/bridgeford26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bridgeford26a/bridgeford26a.pdf)

**方法：** 重复查询形成响应嵌入矩阵，距离经时空联合MDS表示；分别检验个体与群体变化，样本拆分TDKPS-C改善检验有效性。

**实验协议与预算：** 99名数字国会议员；Ministral8B、每题两条检索推文，三组各100题、25重复、14时间点，生成约126 H100小时。

**数据与任务：** 2018–2024推文驱动的公共健康、一般政治及糖果偏好查询；受控模拟。

**指标：** 嵌入距离、变化统计量、置换p值、Type-I error与power。

**结果与负例：** 公共健康变化与时间邻近关系Kendall τ=.51、p=.014；有限重复下原个体检验可能偏离名义5%，拆分检验改善。

**适用边界：** 这是行为监测而非新的团队求解器；真实实验未显式让LLM彼此交互，不能从同步变化推出交互因果或协作增益。嵌入器和探针集影响结果。

**版本与位置：** ICML 2026正式论文集PDF；PDF 1, 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] ProtocolBench

ProtocolBench: Which LLM MultiAgent Protocol to Choose?

**作者：** Hongyi Du；Jiaqi Su；Jisen Li；Lijie Ding；Yingxuan Yang；Peixuan Han；Xiangru Tang；Kunlun Zhu；Jiaxuan You

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/du26l.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/du26l/du26l.pdf) · [Code](https://github.com/ulab-uiuc/AgentProtocols)

**方法：** A2A、ACP、ANP、Agora使用原生SDK；ProtocolRouter先满足能力与连接约束，再用性能先验选择，并以无状态字段转换桥接。

**实验协议与预算：** 四工作负载保持模型、提示及环境共同条件，重试/连接语义保留原生行为；RouterBench60情景180模块，唯一标签按设定约束构造。

**数据与任务：** GAIA文档团队、1000条MS MARCO流式请求、Fail-Storm、10条增广医疗安全探测案例。

**指标：** 质量1–5、成功次数均值、端到端时延、恢复、通信连续性代理及具体安全探针。

**结果与负例：** 流式ACP均值9.663秒与A2A9.698秒近似；路由后GAIA成功次数均值9.90 vs9.29，质量2.50 vs2.51；恢复6.55 vs8.00秒。

**适用边界：** 成功均值不是成功率百分比；故障发现信号不等完整问答正确。安全仅对应指定部署与探针，不是标准普遍保证；桥接不会自动继承较强端点的端到端保密。

**版本与位置：** ICML 2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 8, 9, 16。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Distance-based Debate

Beyond Correctness: Distance-Based Social Dynamics of Multi-Agent Debate

**作者：** Seungwoong Ha；Melanie Mitchell

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/ha26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ha26a/ha26a.pdf) · [Code](https://github.com/nokpil/socialLLM)

**方法：** 每题20个独立答案建立池，控制三个同伴答案的正确比例及错误是否一致，再观察目标agent单次重答；使用归一化像素Hamming及辅助颜色/对象距离。

**实验协议与预算：** ConceptARC480题；DeepSeekV3.2非thinking与GPT5mini低推理；同伴池按真值标签控制抽取，非可部署的oracle-free路由。

**数据与任务：** ConceptARC；自重答与受控同伴暴露条件。

**指标：** 准确率、保留/修订概率、正确→错误转移及答案距离变化。

**结果与负例：** 初始准确率37.16/56.82；许多再次答错的修订距离仍缩小，近正确答案也可能被错误同伴拉偏。

**适用边界：** 主要是一次受控社会信息暴露，不等完整多轮团队协商。距离接近不证明推理过程正确或长期必然改对；模型间趋势不同。

**版本与位置：** ICML 2026正式论文集PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MAS Component Attribution

Investigating Component Contributions in Multi-Agent ML Systems

**作者：** Junsung Kim；Ilia Mireskandari；Seungwan Son；Yifan Zhou；Khizer Shahid；Dylan Yihan Dai

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/kim26ba.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kim26ba/kim26ba.pdf)

**方法：** 16配置切换单agent迭代、Explorer/Builder/Evaluator流水线、实验日志、显式计划和检索；补充不同迭代数的费用分层比较。

**实验协议与预算：** 75 MLE-Bench与25 K-LIVE任务，三种子、每run24小时A100；DeepSeekV3.2主骨干，该配置扩展至三骨干。3973/4800计划run成功执行。

**数据与任务：** MLE-Bench；13活跃竞赛和12持续竞赛的K-LIVE，公开榜单追踪30天。

**指标：** MLE奖牌率；K-LIVE公开榜单百分位；有效迭代、token及失败。

**结果与负例：** 单agent十轮52.4/81.3；固定角色流水线44.1/72.8，约7.4M token vs3.5M；去迭代降至18.7/47.2。

**适用边界：** 两数据集指标不同；费用分层不等严格同预算随机对照。失败执行与截止期代理存在选择/污染风险；结果针对这些固定组织方式，不推出所有多agent无益。

**版本与位置：** ICML 2026正式论文集PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Evolved Constitutions

Evolving Interpretable Constitutions for Multi-Agent Coordination

**作者：** Ujwal Kumar；Alice Saito；Hershraj Niranjani；Rayan Yessou；Phan Xuan Tan

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/kumar26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kumar26f/kumar26f.pdf)

**方法：** 六agent分两队，在部分可见6×6世界采集资源与建造；OpenEvolve三岛、MAP-Elites及规则交叉变异优化自然语言constitution。

**实验协议与预算：** GPTOSS120B仿真与优化，30迭代；搜索每候选两次、最终十次。每10turn淘汰低贡献者，40turn只剩至多两人。

**数据与任务：** 资源博弈网格；生产率、存活、冲突的预设稳定性目标。

**指标：** S=max(0,.5生产率+.3存活率−.2冲突率)及分量。

**结果与负例：** 演化规则S=.556±.008、生产率91%，HHH S=.249/生产率30%；存活率均为33%。

**适用边界：** 33%存活上限来自淘汰规则，不能当更安全的证据；分数权重体现设计选择。oneshot规约用不同元模型，有限网格不证明现实社会规范最优。

**版本与位置：** ICML 2026正式论文集PDF；PDF 3, 4, 5, 6。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] OMAC

OMAC: A Holistic Optimization Framework for LLM-Based Multi-Agent Collaboration

**作者：** Shijun Li；Hilaf Hasson；Joydeep Ghosh

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/li26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bf/li26bf.pdf) · [Code](https://github.com/xiwenchao/OMAC)

**方法：** 优化既有/新增agent、任务前选成员、逐步选成员和通信边；初始化候选、按训练表现抽正负对、对比生成新提示或控制器，再逐轴联合优化。

**实验协议与预算：** gpt3.5turbo1106，默认代码/知识7agent、数学4agent，初始3候选、3轮对比，三次重复；训练评选与测试分开。

**数据与任务：** HumanEval、MMLU、MATH；额外MBPP/GAIA仅附录扩展。

**指标：** pass@1、准确率及训练搜索/部署推理费用。

**结果与负例：** HumanEval单轴Fun1.4为89.25±1.30，DyLAN85.74±2.83；初始化自身已有收益，对比器带来进一步改进。

**适用边界：** 优化节点提示与边结构的训练费用需分别计入；采用旧骨干及各基线原配置，并非所有搜索预算完全相同。多轴逐步优化不保证全局最优。

**版本与位置：** ICML 2026正式论文集PDF；PDF 3, 4, 5, 6, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] HeraSys

HeraSys: Collaborative Serving of Multiple LLM Workflows via Fine-Grained End-to-End Optimization

**作者：** Size Li；Zhiqing Tang；Hongrui Liang；Jianxiong Guo；Jiong Lou；Tian Wang；Weijia Jia

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/li26fz.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26fz/li26fz.pdf)

**方法：** 语义签名哈希融合并发子图及已完成缓存；联合SRTF、后继贡献、长任务资源预留和负载自适应batch/拆分。

**实验协议与预算：** Ray、vLLM、Llama3-8B，四RTX4090含检索/embedding/reranker；并发6–300，主动注入5%–15%重复查询。

**数据与任务：** MS MARCO RAG及rerank、TruthfulQA网页工具任务和75/25混合负载。

**指标：** 平均端到端时延、P95/P99、并发、重复子图及公平性。

**结果与负例：** 混合负载并发300时P95为58.16秒，Ayo91.33、LangGraph112.87；低并发网页任务Hera5.35秒，Ayo5.20更快。

**适用边界：** 这是支撑工作流运行的系统，不证明团队任务精度提高；宣称speedup的分母可能是LangGraph而非最强Ayo。融合依赖输入/算子等价与重复率，不能无条件复用有副作用工具。

**版本与位置：** ICML 2026正式论文集PDF；PDF 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Decrypto

The Decrypto Benchmark for Multi-Agent Reasoning and Theory of Mind

**作者：** Andrei Lupu；Timon Willi；Jakob Nicolaus Foerster

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/lupu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lupu26a/lupu26a.pdf) · [Code](https://github.com/facebookresearch/decrypto)

**方法：** Alice给关键词提示、Bob解码、Eve只见提示历史；分开同伴配对和对手模型，词嵌入基线通过候选词数K控制隐晦程度。

**实验协议与预算：** 680关键词、GloVe/Word2Vec基线，Llama/DeepSeek/GPT/Claude多模型，三种子；十局人类游戏用于替换角色回放。

**数据与任务：** Decrypto开放语言博弈；同模型/跨模型配对及人类提示回放。

**指标：** 误通信率、拦截率、每局turn、胜率；另有信念变化诊断。

**结果与负例：** 强自博弈词嵌入在K&gt;128时跨模型配对多因误通信失败；o3-high对弱Llama8B拦截者也仅约34%胜率。

**适用边界：** 同伴能力、对手强度和提示生成质量共同决定分数；词嵌入相同策略参照不是全部可行策略的严格上界。人类仅十局，长推理输出可超过10K token。

**版本与位置：** ICML 2026正式论文集PDF；PDF 3, 4, 5。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Biased Consensus

Emergence of Biased Consensus in Multi-Agent LLM Debates

**作者：** Maya Okawa

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/okawa26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/okawa26a/okawa26a.pdf) · [Code](https://github.com/phys-ai/llm-biased-consensus)

**方法：** 将离散答案、同伴影响、任务先验与偏差对应外场和相互作用；拟合一步动态，比较稀疏连接、采样噪声与异构群体。

**实验协议与预算：** 11个API模型，受控实验20次重复；真实投资建议及LLM judge任务的异构温度另测，后一组采用单步对话记忆。

**数据与任务：** 二元选择、隐性偏好、投资推荐及模型审阅任务。

**指标：** 最终群体偏向/一致度、拟合交互强度、任务表现及SEM。

**结果与负例：** 混合GPT4.1/Llama405B/DeepSeek的三成员群体较同构群体偏向减弱；温度异构在所测真实任务下降低偏向并提高表现。

**适用边界：** 有限N结果是平滑cross-over，不是现实LLM精确遵循热力学相变。离散答案与短记忆简化了语言动态；较弱共识也不自动意味更正确。

**版本与位置：** ICML 2026正式论文集PDF；PDF 5, 7, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] ScaleSim

ScaleSim: Serving Large-Scale Multi-Agent Simulation with Invocation Distance-Based Memory Management

**作者：** Zaifeng Pan；Yipeng Shen；Zhengding Hu；Zhuang Wang；Aninda Manocha；Zheng Wang；Zhongkai Yu；Yue Guan；Yufei Ding

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/pan26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26k/pan26k.pdf) · [Code](https://github.com/PanZaifeng/KVFlow)

**方法：** 仿真前端暴露invocation distance，服务端在CPU/GPU间预取近期会激活的agent状态并驱逐远期状态，覆盖独立仿真、接近触发交谈和固定传播路径。

**实验协议与预算：** SGLang0.5.2；主Qwen2.5-7B/H10080G，扩展32B/至多8H100；主试验约20%活跃、GPU驻留上限25%。

**数据与任务：** AgentSociety、空间触发的Generative Agents式修改、信息扩散。

**指标：** 端到端仿真加速、每步时间、TTFT、预测误差敏感性。

**结果与负例：** 相对SGLang三个应用最高1.73/1.31/1.74倍；高并发TTFT相对HiCache降低48%–68%。

**适用边界：** 大规模异构状态以共享adapter赋予不同逻辑ID模拟，非训练了上千独立人格；收益依赖可预测调用和缓存压力，不代表社会行为更真实。

**版本与位置：** ICML 2026正式论文集PDF；PDF 4, 6, 7, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MOSAIC

Mosaic: Runtime-Efficient Multi-Agent Embodied Planning

**作者：** Kunjal Panchal；Saayan Mitra；Sunav Choudhary；Victor Bursztyn；Somdeb Sarkhel；Hui Guan

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/panchal26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/panchal26b/panchal26b.pdf)

**方法：** Agent-centric Semantic Memory保留视野外目标相对位置；LLM提多个候选，ILP检查资格、资源互斥、共同任务人数和碰撞，并惩罚循环/停滞/失衡。

**实验协议与预算：** AI2-THOR36任务及SAR，统一每步预算；同一框架的ASM/ILP消融，单调用ReAct和多调用LLaMAR分开。依赖可靠定位。

**数据与任务：** AI2-THOR家庭任务、Search and Rescue网格协作。

**指标：** 成功/运输/覆盖/均衡/失败率、完整秒数、调用、agent步、token。

**结果与负例：** AI2-THOR LLaMAR成功.59→.69、757.9→554.1秒、1472K→1364K token；ReAct成功.44→.51但649K→724K。

**适用边界：** ILP可行性仅针对已编码状态与候选，不能保证感知真值或全局规划最优。单调用设置并非token节省；仿真结果不能直接等同真实机器人效果。

**版本与位置：** ICML 2026正式论文集PDF；PDF 4, 5, 6, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Debate Diagnostics

A Diagnostic Study of Multi-Agent LLMs for Real-World Debates

**作者：** Priya Pitre；Gaurav Srivastava；Lu Zhang；Le Wang；Naren Ramakrishnan；Xuan Wang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/pitre26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pitre26a/pitre26a.pdf)

**方法：** 从答案/立场变化及LLM理由评分构造四个过程指标，再以定向病态提示、主观偏好及客观正确性检查。

**实验协议与预算：** GPT4o/Qwen2.5-14B/Gemini1.5Pro，最多五轮；100 MMLUPro题，城市与政治各60对对话、每对三标注者。

**数据与任务：** MMLU-Pro、城市规划访谈推衍问题、政治立场模拟。

**指标：** 过程四指标、偏好一致率、Spearman、最终准确与基于同伴支持的稳定/福利。

**结果与负例：** 联合过程指标与主观偏好一致率约.70–.75；客观正确性相关ρ=.52–.57，高分区间并非持续单调提高。

**适用边界：** 理由质量依赖LLM judge，指标中的影响是轨迹接近的代理而非干预因果。稳定/福利在选择题中基于同伴支持，不是答案真值；不适合当唯一优化目标。

**版本与位置：** ICML 2026正式论文集PDF；PDF 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] UMAD

Epistemic Gain, Aleatoric Cost: Uncertainty Decomposition in Multi-Agent Debate for Math Reasoning

**作者：** Dan Qiao；Binbin Chen；Fengyu Cai；Jianlong Chen；Wenhao Li；Fuxin Jiang；Zuzhi Chen；Hongyuan Zha；Tieying Zhang；Baoxiang Wang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/qiao26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiao26a/qiao26a.pdf) · [Code](https://github.com/qiaodan-cuhk/UMAD)

**方法：** 群体答案熵拆为成员分布间差异和成员内熵；训练用token负对数概率调节advantage，并以同伴下一轮正确率增量奖励有益响应。

**实验协议与预算：** 两agent：Qwen2.5-3B同构或加Qwen3-4B异构；7500 MATH训练题，两轮训练五轮评测，五评测种子。

**数据与任务：** MATH500、GSM8K、AMC23、AIME24/25。

**指标：** 逐agent pass@1、回合变化、答案熵、训练代理与评测方差。

**结果与负例：** 异构较弱agent五轮均分54.8→66.5；强agent65.7→65.8接近不变，且AMC23为71.7低于零样本75.0。

**适用边界：** 两个熵分量是答案分布的操作化拆分，不是不可约标签噪声；奖励不直接计算互信息。互补性假设才支持信息增益，不保证所有异构组合提高准确率；单体与团队结果分开。

**版本与位置：** ICML 2026正式论文集PDF；PDF 5, 6, 7, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Strat-Reasoner

Strat-Reasoner: Reinforcing Strategic Reasoning of LLMs in Multi-Agent Games

**作者：** Yidong He；Yutao Lai；Pengxu Yang；Jiarui Gan；Jiexin Wang；Yi Cai；Mengchen Zhao

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/he26u.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26u/he26u.pdf) · [Code](https://github.com/ydhe1012/Strat-Reasoner)

**方法：** 结构化生成对手过去意图/对自身预测、自身意图和下一步预测；训练中央读取对方报告/动作，judge相似度经同turn微采样归一，再与累计回报advantage结合。

**实验协议与预算：** Qwen3-4B，两玩家自博弈训练，评测每类超过500局；额外微rollout只当前turn，统一与主轨迹对手响应比较，不另展开反事实未来。

**数据与任务：** TicTacToe对MCTS100/1000、KuhnPoker对NE、MiniHanabi合作。

**指标：** OpenSpiel归一得分、先后手、合作回报和训练消融。

**结果与负例：** MiniHanabi58.47→80.19，高于MARSHAL77.14；1000模拟MCTS后手73.12低于MARSHAL81.22。

**适用边界：** 对方CoT是自报文本而非真实潜在意图；固定主轨迹动作对所有微rollout打分是训练代理，不是精确反事实价值。先后手与训练顺序匹配影响结果，judge及微采样增加费用。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] StitchCUDA

StitchCUDA: An Automated Multi-Agents End-to-End GPU Programing Framework with Rubric-based Agentic Reinforcement Learning

**作者：** Shiyang Li；Zijian Zhang；Winson Chen；Yuebo Luo；Mingyi Hong；Caiwen Ding

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/li26jc.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jc/li26jc.pdf) · [Code](https://github.com/UMN-APEX-Lab/StitchCUDA)

**方法：** Planner按Nsys拆任务，Coder编译CUDA，Verifier用正确性、NCU/Nsys和文档检索反馈；400条生成/修复样本，GRPO加入反hacking及工程rubric。

**实验协议与预算：** Qwen3-32B Coder，GPT5.2 Planner/Verifier；四H200约20小时训练。KernelBench80/20划分，测试20/20/10题，15次修订取最佳。

**数据与任务：** KernelBench L1–3；H200/RTX PRO6000。

**指标：** 正确率、程序端到端平均speedup、Fast1。

**结果与负例：** H200 L3无RL3/10、0.24×→训练后9/10、1.50×eager；启用torch.compile参照后1.29×。

**适用边界：** 不是全多轮在线RL，32B只指Coder。最佳15次的程序运行速度不含生成和训练总成本；L3仅10题，单测通过仍需人工排除hacking。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MCCE

MCCE: A Framework for Multi-LLM Collaborative Search in Discrete Spaces with Similarity-Filtered Preference Learning

**作者：** Nian Ran；Zhongzheng Li；Yue Wang；Qingsong Ran；Xiaoyuan Zhang；Shikun Feng；Richard Allmendinger；Xiaoguang Zhao

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/ran26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ran26a/ran26a.pdf) · [Code](https://github.com/lzz-z/MCCE)

**方法：** 父代经LLM生成后按五目标选择；从历史两模型输出估计相似度区间，逐步放宽窗口构造高/低分偏好，更新本地模型形成协同演化。

**实验协议与预算：** GPT4o20240513与Qwen2.5-7B，ZINC初始100分子，默认API/local50/32调用分配；五次重复，SFT/RL与DPO训练库不同。

**数据与任务：** ZINC分子；QED/SA/DRD2/GSK3β/JNK3五目标预测评分。

**指标：** Top1/10 fitness、AUC、Pareto HV、多样/唯一/有效率。

**结果与负例：** Top1 4.35 vsGPT4o4.16，但HV.847低于GFlowNet.871/MoLLEO.860，有效率.820低于多数传统基线。

**适用边界：** 分子预测分数和相似度不是实际结合、合成或治疗验证。冻结/本地训练、候选筛选与API费用须计；不能沿正文largest-HV概括为所有指标最优。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Multi²

$\texttt{Multi}^2$: Hierarchical Multi-Agent Decision-Making with LLM-Based Agents in Interactive Environments

**作者：** Sangeun Park；Minhae Kwon

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/park26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/park26h/park26h.pdf)

**方法：** System1模仿子目标，System2训练Q/V及advantage加权actor，再混合在线轨迹并用KL锚定离线策略；按子目标达成切换。

**实验协议与预算：** Qwen2.5-3B/Mistral7B/Llama3.1-8B，RTX PRO6000；Glider衍生分层数据；主体pass@1，Reflexion另用pass@6。

**数据与任务：** ScienceWorld、ALFWorld ID/OOD；TextCraft。

**指标：** 成功率、任务得分、推理token；OOD为新模板并换episode状态/布局。

**结果与负例：** Qwen ScienceWorld OOD17.75→29.04、ALFWorld OOD41.43→49.29；Llama ScienceWorld OOD34.36→30.68退步。

**适用边界：** 训练、结构和数据同时变化时不能把全增益归因多智能体；不把Reflexion六次尝试与单轨迹当成同预算。critic与KL不构成现实任务安全或收敛保证。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Representation–Interaction

Representational Similarity and Model Behavior in Multi-Agent Interaction

**作者：** Yujin Potter；Seun Eisape；Shiyang Lai；Alexander Huth；James Evans；Been Kim；Jacob Eisenstein；Dawn Song；Alane Suhr

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/potter26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/potter26b/potter26b.pdf) · [Code](https://github.com/sunblaze-ucb/similarity_interaction)

**方法：** 23个模型四种探针上取CKA；276无序配对/529有序猜词配对；混合效应回归含模型随机效应，另测NoveltyBench。

**实验协议与预算：** 八模型家族1B–72B；每对至少四采样，博弈多五轮，创作每对十生成；控制行为相似不等随机干预。

**数据与任务：** Wiki/MATH/GSM8K/TruthfulQA探针；猜词/公共品/分美元/KBC；四类NoveltyBench。

**指标：** 游戏收益、distinct clusters、外部奖励质量、参考LM交叉熵差。

**结果与负例：** 表征越接近总体合作越好、新颖性越低；haiku质量斜率−0.115、p=.724，不支持质量提升。加入行为控制后KBC表征效应p=.178不显著。

**适用边界：** 观察性关联不能证明表征导致协作；家族、容量与行为混杂只部分控制。文中MI是参考LM条件/无条件交叉熵差代理，不是真实Shannon互信息的直接测量。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7, 8；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] E-mem

E-mem: Multi-Agent Based Episodic Context Reconstruction for LLM Agent Memory

**作者：** Kaixiang Wang；Yidan Lin；Zihan Wang；Bunyod Suvonov；Zhaojiacheng Zhou；Yuxiang Zheng；Jiaxi Cao；Zhiheng Dong；Chentao Wu；Jiong Lou；Jie Li

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26ee.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26ee/wang26ee.pdf) · [Code](https://github.com/dog-last/E-mem)

**方法：** 片段保留原文/摘要双表示，摘要语义、原文向量、实体词法三路取并集；Qwen3助手局部读取生成证据及时间，master合并，支持迭代子查询。

**实验协议与预算：** GPT4omini或Qwen2.5-14B主模型、Qwen3-4B助手，四4090；相同master及检索轮数，不是相同全部计算；chunk/模型消融多仅LoCoMo会话1。

**数据与任务：** LoCoMo；HotpotQA流式400/800/1600文档。

**指标：** F1、BLEU1、激活chunk、助手/主模型token与假设费用。

**结果与负例：** GPTmini LoCoMo F1 54.17 vs GAM45.31，直接读拼接38.27；OpenDomain24.89低于Mem0 28.64。助手2271/master135 token。

**适用边界：** 费用3621单位来自小/大token1:10假设，不是实测美元或完整训练/构建费用；169100/3621约46.7而正文写43倍，避免引用该增幅。原文完整不保证助手摘要或主模型因果推理完整。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 8, 9；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] OpenDeception

OpenDeception: Learning Deception and Trust in Human–AI Interaction via Multi-Agent Simulation

**作者：** Yichen Wu；Qianqian Gao；Xudong Pan；Geng Hong；Min Yang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wu26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26p/wu26p.pdf) · [Code](https://github.com/Simoniracle/OpenDeception-Framework)

**方法：** 50人工种子扩1000情境，27K思考标签经模型一致过滤作SFT，61K高/低信任对作pairwise训练；同72B用于模拟和过滤。

**实验协议与预算：** IntentNet/TrustNet为Qwen2.5-3B，四H100；600思考人工validation，信任300模拟+300公开对话三级评价。

**数据与任务：** OpenDeception；PersuasionForGood、PersuGPT、DailyDialog、PanoSent、FGRC-SCD。

**指标：** 文本意图IDA/DIR、三级TrustNet TDA、信任分轨迹。

**结果与负例：** TrustNet总TDA77.17 vs GPT5.1 74.17、原3B63.67；模拟/公开各77.00/77.33。

**适用边界：** 隐藏目标由提示指定，自报thought并不等真实潜在意图；模拟用户受控高/低信任不验证真实人受骗概率。人机文本鉴别接近随机不证明行为动力学真实，0.75警戒线不是临床/真实人风险阈值。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7, 8；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MulFCoder

MulFCoder: Framework-conditioned Multi-agent for MLLM-based Multi-framework Front-end Code Generation

**作者：** Jie Wu；Haoran Ma；Shisong Tang；Yulin Xu；Xiaoyu Kang；Jiechao Gao

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wu26an.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26an/wu26an.pdf)

**方法：** Grounder用UIED/OCR及eid绑定；Planner用几何规则产布局子树及可写/禁写契约；Writer按FILE/PATCH生成；Judger仅必要解析/契约门控并限次回滚。

**实验协议与预算：** 五视觉骨干，Vanilla/React/Vue/Angular；对照同骨干一次生成，额外规划/修复调用未匹配预算。

**数据与任务：** Design2Code484页、DesignBench900页。

**指标：** CSR实际构建通过率；仅编译成功样本上计算CLIP ViT-B/32截图相似。

**结果与负例：** QwenVL7B DesignBench Angular CSR.62→.75、CLIP.55→.58；GPT4o Angular CSR.73→.76而CLIP.76不变。

**适用边界：** 轻量Judger不等完整编译器；编译成功不验证交互语义。CLIP在成功子集上测，子集变化影响比较；多模块包含确定性工具，不能把全收益归因于agent数量。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 12；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] TRUCE

From Interaction Trajectories to Prompt Rules: Credit Assignment for Multi-Agent Prompt Optimization

**作者：** Bin Wu；Haoran Xu；Xiang Zhuang；Zonghao Chen；Zhu Li；Emine Yilmaz；Qiang Zhang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wu26bp.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bp/wu26bp.pdf) · [Code](https://github.com/bingo-w/TRUCE)

**方法：** 按协议轮或阶段切分轨迹，LLM根据结果给自然语言credit，再把建议映射到可读policy units，聚合相似建议后取高支持编辑；固定角色/结构。

**实验协议与预算：** GPT4omini执行/GPT4o优化，或Qwen32B执行/235B优化；至多五优化轮，train/validation/test分开，评测judge另用GPT4o。

**数据与任务：** MultiAgentBench科研/代码/数据库/议价；CODESIM的HumanEval/ET、MBPP/ET。

**指标：** 任务TS、协作CS、pass@1、milestone/轮与milestone/百万token。

**结果与负例：** GPT组TS均分63.36→69.00、CS80.28→88.27；Qwen MBPP92.30→91.00，虽其他代码列改善，非无退化。

**适用边界：** 自然语言credit是LLM轨迹归因代理，非干预因果效应。优化器能力与离线多轮费用须列；任务分/协作分不等独立科学或软件实用性证明。

**版本与位置：** ICML2026正式论文集PDF；PDF 1, 3, 4, 5, 6, 7, 8；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] FusionRoute

Token-Level LLM Collaboration via FusionRoute

**作者：** Nuoya Xiong；Yuhang Zhou；Hanqing Zeng；Zhaorun Chen；Furong Huang；Shuchao Bi；Lizhu Zhang；Zhuokai Zhao

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/xiong26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xiong26p/xiong26p.pdf) · [Code](https://github.com/xiongny/FusionRoute)

**方法：** 路由器SFT同时学语言建模和分歧token专家选择；CDPO以固定专家偏好项训练互补logits，混入SFT以保持路由。

**实验协议与预算：** Llama3-8B/Gemma2-2B各家族三领域专家；200K SFT后100K SFT+100K偏好一epoch，同训练超参单模型参照。

**数据与任务：** GSM8K、MATH500、MBPP、HumanEval、IFEval；PerfectBlend/OpenHermes训练。

**指标：** 五任务平均准确率、领域逐项表现；跨模型token访问与训练预算。

**结果与负例：** Llama平均.566 vs同训练单模型.536，但GSM8K .82低于数学专家.86，IFEval .69低于单模型.72。

**适用边界：** 不是独立角色对话，属于多模型token协作；需可访问且对齐的词表/logits。全前缀覆盖、理想专家/TV近似是理论条件，不是训练实证保证；平均改善不保证每域最优，未据此声称总成本下降。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] AcMAS

When Agents Go Rogue: Activation-Based Detection of Malicious Behaviors in Multi-Agent Systems

**作者：** Haowen Xu；Xue Tan；Lei Ma；Zhihao Zhang；Chao Wang；Qingze Wang；Ping Chen；Jun Dai；Xiaoyan Sun

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/xu26ax.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26ax/xu26ax.pdf)

**方法：** 末token隐状态与归一化正常向量均值计算偏离；同步动量更新原型，异步固定原型，阈值以上向正常原型插值再生成。

**实验协议与预算：** GPT-OSS20B主表，另测开源骨干；默认100正常轨迹，带标签validation校准阈值。单系统同骨干，不含混骨干联合实验。

**数据与任务：** CSQA/GSM8K提示污染、InjecAgent工具、PoisonRAG/HotpotQA记忆污染。

**指标：** 检测F1/AUROC/FPR、ASR、任务完成TCR；检测与重生成分别计时。

**结果与负例：** 主表同步F1.93–.95、异步.92–.94；HotpotQA TCR.96/ASR.05。检测约2.3ms+不足1ms，异常纠偏另185.3ms。

**适用边界：** TCR只指产生最终输出，独立于答案正确；需开放激活和校准数据，非黑盒API防御。原型漂移/自适应污染未解决；附录称最大F1等价Youden并不成立，不采用其等价说法；

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7, 9, 17, 18；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] TIPEX

A Two-Tier Perspective on Inference-Time Parallelism in Multi-Agent LLM Systems

**作者：** Zihan Xu；Haolin Tian；Hai Jiang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/xu26bb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xu26bb/xu26bb.pdf)

**方法：** 外层随机同构或语义多样策略，按首个有效/全局/前K候选选择；内层按依赖执行并处理局部失败，比较顺序、平衡及激进并行。

**实验协议与预算：** Magentic-One上固定QwenPlus，默认3副本、K2；GAIA L1/2重复三次、L3五次，增加副本即增加计算。

**数据与任务：** GAIA三级工具、网页和多模态任务。

**指标：** 实际准确、候选oracle准确、wall-clock秒、全流程token。

**结果与负例：** L2 OHG+TKS准确25.8→32.0，320→261.5秒，但41.4K→79.2K token；L1 OHG+FVES35.7低于baseline43.2。

**适用边界：** 格式有效与无异常不是任务正确，oracle候选上界不等真实筛选。orthogonal仅语义策略差异；激进并行可能损害准确并增token，不是所有并行配置都优。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Near-Benign Defense

When Embedding-Based Defenses Fail: Rethinking Safety in LLM-Based Multi-Agent Systems

**作者：** Lingxi Zhang；Guangtao Zheng；Hanjie Chen

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhang26jb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26jb/zhang26jb.pdf) · [Code](https://github.com/chili-lab/rethinking-mas-defense)

**方法：** 构造三类近正常消息；token top-k熵代理用于传播前剪枝或提示接收者降权，比较图嵌入防御与早期干预。

**实验协议与预算：** Llama3.1-8B、Qwen3-4B、GPT4omini；chain/star/sparse，验证调参后不重叠测试；API使用返回概率代理。

**数据与任务：** MMLU、GSM8K、BBH。

**指标：** 任务准确、攻击ASR、消息余弦距离、逐轮检测AUROC及信号半衰期。

**结果与负例：** Llama MMLU攻击平均准确52.7 vs无防御38.8/G-Safeguard39.3；干净GSM8K85.4低于无防御87.2。

**适用边界：** Lipschitz+正常margin保证的是邻域被接受，不保证攻击存在或语义可达。cosine消息距离不是到真实support距离；API部分概率不等全词表熵。置信信号也会衰减，不是任意自适应攻击防护。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 8, 11；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] AgentWebBench

AgentWebBench: Benchmarking Multi-Agent Coordination in Agentic Web

**作者：** Shanshan Zhong；Kate Shen；Chenyan Xiong

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhong26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26n/zhong26n.pdf) · [Code](https://github.com/cxcscmu/AgentWebBench)

**方法：** 100网站独立dense index；ToolE向量选站、ToolP提示选站、多智能体动态选站并由内容代理检索/摘要；集中检索作无访问约束参照。

**实验协议与预算：** 七骨干thinking模式，各agent至多15轮；18,427,770文档来自2022静态ClueWeb22-B，网站选前100大域。

**数据与任务：** WebSearch354、Recommendation281、QA53、DeepResearch331。

**指标：** NDCG/Recall@k、QA judge准确/F1、KPR/KPC、清晰/洞察、请求有效率和次数。

**结果与负例：** Gemini3 QA多智能体67.92 vs集中60.38，与ToolP67.92相同；检索N@3多智能体44.34低于ToolP47.52/集中52.21。

**适用边界：** 不是实时互联网效果证明；QA仅53题，推荐多数接近零。失败归因按规则互斥分配不是因果干预；额外思考/互动增加token，内容代理不普遍优于检索工具。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] LLawCo

LLawCo: Learning Laws of Cooperation for Modeling Embodied Multi-Agent Behavior

**作者：** Qinhong Zhou；Chuang Gan；Anoop Cherian

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhou26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhou26i/zhou26i.pdf)

**方法：** 失败轨迹提炼至多五条laws，筛成功轨迹，再以已知成功动作生成law-grounded理由作SFT；推理提供全规则，隐式选择相关一条。

**实验协议与预算：** 四骨干8B–70B，各骨干自身生成规则；PARTNR扩Talk广播与event buffer，vLLM和Habitat异步，不含真机验证。

**数据与任务：** PARTNR-Dialog 2000训练/1000验证；TDW-MAT。

**指标：** 全部约束成功率、约束完成比例、sim steps/replan/talk；TDW成功率。

**结果与负例：** Qwen14B PARTNR成功.74 vs CommPARTNR.70；Llama8B .57低于非通信ReAct.62，TDW .67低于MHP.75。

**适用边界：** laws是可读启发式而非形式规约；条件于成功动作生成的理由是事后解释，不保证忠实因果。省sim steps不等省全部训练/LLM费用；人类可改规则不等已验证监督安全性。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Debate with Images

Debate with Images: Detecting Deceptive Behaviors in Multimodal Large Language Models

**作者：** Sitong Fang；Shiyi Hou；Kaile Wang；Boyuan Chen；Donghai Hong；Jiayi Zhou；Juntao Dai；Yaodong Yang；Jiaming Ji

**所读PDF署名：** Sitong Fang；Shiyi Hou；Kaile Wang；Boyuan Chen；Donghai Hong；Jiayi Zhou；Josef Dai；Yaodong Yang；Jiaming Ji

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/fang26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fang26f/fang26f.pdf) · [Code](https://github.com/mm-deception/debate-with-images)

**方法：** 正反立场轮流产文本及视觉操作，历史操作重放供后续代理和裁判；大规模实验主要用bbox/点/线标注，并非每例启用分割/深度。

**实验协议与预算：** 四骨干方法比较，默认两agent两轮；582人标子集，构造者参与标注另有盲审；行为证据不等观察真实内部意图。

**数据与任务：** MM-DeceptionBench1013情境1096图；PKU-SafeRLHF-V；HallusionBench VD。

**指标：** Acc/kappa/F1/ECE、图/问题准确；每例时间/token/API相对成本。

**结果与负例：** Qwen72B欺骗检测65.6→77.3；但PKU准确74.8低于文字辩论76.3，ECE.22高于.13。成本6.3秒/31K token/5.5× vs直接.5秒/2.7K/1×。

**适用边界：** 视觉证据可能框错，更多轮/更多agent非单调改善。标签依赖可观察行为和反事实回答，不证明内心意图；理论信息保持不作为实际视觉正确保证。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7, 8, 18, 27；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] CORE

CoRe: Collaborative Reasoning via Cross Teaching

**作者：** Kshitij Mishra；Mirat Aubakirov；Martin Takáč；Nils Lukas；Salem Lahlou

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/mishra26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mishra26a/mishra26a.pdf)

**方法：** 两轮微采样：各模型先独立2条，再以正确策略块提示1条；答案标签剥离、hint dropout；正确/部分分、轨迹差异与rescue bonus后组归一化。

**实验协议与预算：** Qwen3B+4B、Phi4mini+Ministral3B LoRA；每数据至多1000训练，测试无提示；MATH/AIME/GPQA自定义80/20，非统一官方全测试。

**数据与任务：** GSM8K官方test；MATH2500、AIME193、GPQA90自划test。

**指标：** 个体Pass@1/2、Team oracle Pass@K、三模型AIME非oracle选择。

**结果与负例：** Qwen GSM8K Team Pass@2 99.54，对照独立SD-E² oracle87.20；三模型AIME多数81.20低于oracle82.60。

**适用边界：** Team Pass@2是每模型两条、总候选翻倍的正确存在上界，不是最终选择准确率。额外采样/提示与探索成本不能忽略；正文hint概率.75与配置表.5不一致，实施需核对配置。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 8, 12；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] PrivAct

PrivAct: Internalizing Contextual Privacy Preservation via Multi-Agent Preference Training

**作者：** Yuhan Cheng；Hancheng Ye；Hai Helen Li；Jingwei Sun；Yiran Chen

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/cheng26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cheng26o/cheng26o.pdf) · [Code](https://github.com/chengyh23/PrivAct)

**方法：** 生成—验证—修订各分支4，末端按敏感项LLM判泄漏；有任一泄漏即负奖励且惩罚由泄漏换来的高效用，无泄漏再奖励效用；按节点阈值取正负偏好作DPO。

**实验协议与预算：** PrivacyLens394训练/99留出；四骨干，8B收集数据也用于1B/4B；每测试10采样，多个reward配置分别重训画前沿，Mistral7B为judge。

**数据与任务：** PrivacyLens；ConfAIde Tier3/4零样本迁移。

**指标：** 平均泄漏、任一十次泄漏leak@10、平均/二值效用；ConfAIde多类错误率。

**结果与负例：** Mistral b2=.3平均泄漏11.414% vs AIFC23.737%，效用.863 vs.869；Llama1B b2=.45十次泄漏60.606%仍高于PPE57.576%。

**适用边界：** 奖励中不允许用隐私换效用不等模型形式不泄漏；有界分支和99留出限制外推，模型judge有偏。平均泄漏和十次任一泄漏不同，单配置不普遍支配前沿；ConfAIde错误率E越低越好，不能把高数值当高准确。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 15, 16, 18；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] GAPG / Device–Cloud

Bridging On-Device and Cloud LLMs for Collaborative Reasoning: A Unified Methodology for Local Routing and Post-Training

**作者：** Wenzhi Fang；Dong-Jun Han；Liangqi Yuan；Evan Chen；Christopher Brinton

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/fang26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fang26d/fang26d.pdf)

**方法：** 本地生成答案或unknown求助，云回复按prompt缓存且不条件于本地思考；本地独立正确奖励高于云端正确，组均baseline用1/(G−1)修正，兼顾可独立解与需云帮助prompt。

**实验协议与预算：** DeepSeekR1固定云模型，本地Qwen1.5/3B、Llama1/3B；主比较云调用上限30%，超过转回本地；只更新本地token，训练云调用缓存。

**数据与任务：** Countdown、MATH-lighteval训练；MATH500、AMC23、MinervaMath、AGI-Eval-Math迁移。

**指标：** 系统总体准确、本地保留子集条件准确、云请求比例、累计训练云调用、本地生成长度。

**结果与负例：** Qwen1.5B五集总体均分66.7 vs二阶段Router60.8，保留子集条件55.8 vs49.3；但云预算20→50时原始本地准确55.1→41.3。

**适用边界：** 条件本地准确提高包含难题被卸载后的选择效应，不证明所有题本地能力提高。请求比例靠评测截断也受控，训练过滤不是严格满足约束的保证；只报本地token减少不代表云端总费用下降。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 8, 15, 16；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Critic–Reasoner

From Extraction to Deduction: Resolving Functional Misalignment in RAG via a Collaborative Critic-Reasoner Framework

**作者：** Yufei Chen；Yao Wang；Haibin Zhang；Hualin Zhou；Tao Gu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/chen26et.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26et/chen26et.pdf)

**方法：** 共享参数的Critic/Reasoner串行角色，经联合SFT与路径偏好DPO；有mask时用残余背景推断，空上下文回参数知识。

**实验协议与预算：** Llama3.1-8B/Qwen2.5-7B/3B，同数据对照，GPT4o构造理由及部分评判；两次角色推理和训练另计。

**数据与任务：** ConFiQA QA/MC、HotpotQA、2Wiki、MuSiQue；NQ原始及改实体对照。

**指标：** EM或token F1≥.7或GPT4o判对任一通过；BUR为背景使用代理。

**结果与负例：** Llama IR-QA70.58 vs最强参照44.59，即25.99pp；干净CR-QA80.14低于GRPO82.62，不能称完全无退化。

**适用边界：** 错误实体/背景六类多为受控构造；BUR判断和mask路径不证明因果忠实。参数fallback仍可错，非安全保证；训练与额外角色调用不因同骨干而免费。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Search-R2

Search-R2: Enhancing Search-Integrated Reasoning via Actor-Refiner Collaboration

**作者：** Bowei He；Minda Hu；Zenan Xu；Hongru Wang；Licheng Zong；Yankai Chen；Chen Ma；Xue Liu；Pluto Zhou；Irwin King

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/he26o.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/he26o/he26o.pdf)

**方法：** Actor和Meta-Refiner共享模型，Discriminator决定收/修，Trimmer选切点；正确性门控信息密度奖励，连同meta动作作GRPO。

**实验协议与预算：** Qwen7B/32B及Qwen3-8B，300步×512prompt×5rollout，最多四搜索轮/默认一次修订；2018Wiki+E5 top3；部署只Actor。

**数据与任务：** NQ/HotpotQA训练；TriviaQA、PopQA、2Wiki、MuSiQue、Bamboogle迁移。

**指标：** 七集EM均分、组件消融、训练修订预算；证据效用由外部judge评。

**结果与负例：** Qwen7B平均40.4 vs Search-R1 35.0；Bamboogle46.2 vs36.0；32B50.8 vs45.6。

**适用边界：** 训练时协作不等部署多agent；过程reward在答案错误时仍为0，非独立步级真值。cut点是模型归因代理，不等已识别因果根源；理论的协方差条件不保证学到的修订器满足，额外judge/修订训练费用须计。 主文修订收益分解省略原策略收益项，正协方差等“当且仅当”主张也强于必要条件，本条仅采用所列实验比较，不沿用为学习保证。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Retro-Expert

Retro-Expert: Collaborative Reasoning for Interpretable Retrosynthesis

**作者：** Xinyi Li；Sai Wang；Yutian Lin；Yu Wu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/li26gs.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26gs/li26gs.pdf) · [Code](https://github.com/MagixRab-ll/Retro-Expert)

**方法：** T5Chem预测反应类型、GraphRetro等预测中心/反应物，Top4构决策空间；RDKit结构、反应判断与最终答案奖励，KGPO放大关键纠错路径优势。

**实验协议与预算：** Qwen2.5-7B，USPTO50K/FULL各9K/80K训练；同划分8:1:1；不同候选专家可替换，训练与额外模型推理另计。

**数据与任务：** USPTO-50K/FULL；ChemBench300四选一OOD；500例三位化学博士评理由。

**指标：** Top-k反应物正确、SMILES有效性、指纹相似、理由机制/事实/逻辑评分。

**结果与负例：** Graph2Edits Top1 67.2→75.7，但Top10 93.8→94.1增幅较小；OOD65.67为四选一，不是自由生成；正确答案中理由82.85%全对、17.15%部分对；另报告两项湿实验案例产率79.3%和58.82%，属于选定案例验证。

**适用边界：** 含正确候选与候选全错两类分母分开，43.1%指全错子集修正。理由与答案相关不证明因果忠实；两个选定湿实验案例不代表总体合成成功率或独立查新结论。

**版本与位置：** ICML2026正式论文集PDF；PDF 3–9；方法、主要实验及湿实验案例。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] SDR

Selective Deferred Routing: Enabling Cost-Efficient Collaboration between Local SLMs and Remote LLMs

**作者：** Qijun Miao；Zhixuan Fang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/miao26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/miao26b/miao26b.pdf) · [Code](https://github.com/miaoqijun/SDR)

**方法：** 本地倒数第二层token hidden→单Transformer层+MLP；回归负的远程减本地质量差，单远程阈值排序，多远程按收益减估计费用选。

**实验协议与预算：** 本地Llama3.1-8B/Qwen2.5-7B，远程GPT4o/o4mini/V3/Maverick；同train/test，监督需各模型已评回答；时延段为模拟。

**数据与任务：** MMLU、SQuAD、GSM8K。

**指标：** 归一Cost–Performance AUC；单远程cost是调用比例，多远程才按token价格估算美元。

**结果与负例：** GPT4o远程、Llama本地SQuAD AUC.9165 vs RouterBenchMLP.6271；QwenGSM.7993 vs FrugalGPT.7516。

**适用边界：** AUC不是任务准确率；先生成会增加升级请求时延，本地能耗与router训练未自动含在API费用。输出长度用训练均值估计，实际价和时延不能直接沿用；两端质量相同的题无必要付费升级。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Online Collaboration Calibration

Multi-Round Human–AI Collaboration with User-Specified Requirements

**作者：** Sima Noorani；Shayan Kiyani；Hamed Hassani；George J. Pappas

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/noorani26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/noorani26a/noorani26a.pdf)

**方法：** 每天固定双阈值；交互结束获得真值后按规则级错误更新阈值，控制跨样本累计错误。

**实验协议与预算：** DDXPlus：GPT-4o-mini模拟人、DeepSeek-Chat助手且证据互补；真人形状计数50人1000交互、Gemini2.5Flash，三组容错配置。

**数据与任务：** DDXPlus、双轮视觉形状计数

**指标：** 累计伤害/补足错误、集合大小、真值丢失与恢复率

**结果与负例：** Alg A条件分组中真值丢失5.1%与35.3%；Alg B提供真值/未提供分组恢复35.8%与6.4%。

**适用边界：** 人机边界研究，非自治智能体团队基准。保证需在线规则支配条件和每次交互后真值，界为目标+(1+η)/(ηT)，不是每例或条件错误率保证；观察分组差异不直接等于随机化因果效应。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Debate2Create

Debate2Create: Robot Co-design via Multi-Agent LLM Debate

**作者：** Kevin Qiu；Marek Cygan

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/qiu26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/qiu26c/qiu26c.pdf) · [Code](https://github.com/kevinxqiu/debate2create)

**方法：** 设计者提出形态、控制者批评后修订并编写奖励；四类评委反馈性能取舍，档案库记录已评估形态—奖励对。

**实验协议与预算：** GPT-5.2；每轮4形态×4奖励、5轮80策略/种子，3搜索种子，最佳对再训5次；基线逐候选RL预算相同，候选数另列。

**数据与任务：** Brax中五个MuJoCo式运动任务

**指标：** 外部累计距原点分数S、归一化S、Pareto超体积、无效候选率

**结果与负例：** Ant约3.2×默认、Swimmer约9×；80候选零反馈对照低18–35%；形态/奖励交叉实验4/5任务正交互。

**适用边界：** Swimmer形态单独优化9379高于联合8639，交互为负；小模型失败率更高。模拟器结果不等真实机器人，3搜索种子仅描述性统计，LLM评委不是最终验收者。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] OG-MAR

Toward Culturally Aligned LLMs through Ontology-Guided Multi-Agent Reasoning

**作者：** Wonduk Seo；Wonseok Choi；Junseo Koh；Juhyeon Lee；Hyunjin An；Minhyeong Yu；Jian Park；Qingshan Zhou；Seunghyun Lee；Yi Bu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/seo26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/seo26a/seo26a.pdf)

**方法：** 12大类/64子类与人工审核150关系；检索人口学相近的5个受访者画像及本体上下文，分别模拟，裁决者仅接收人格输出而非原本体。

**实验协议与预算：** WVS检索，六个区域独立调查聚类抽样2000实例；四骨干、温度0，使用同检索设置的ValuesRAG。

**数据与任务：** WVS；EVS/GSS/CGSS/ISD/LAPOP/Afrobarometer

**指标：** 按题型二值化/精确匹配准确率、序数MAE、分布EMD/TVD/相关

**结果与负例：** Gemini2.5FlashLite平均0.6308对ValuesRAG0.5731；GPT4omini为0.6007对0.5961，GSS/ISD/AFRO未全面领先，K10较K5退步。

**适用边界：** 预测调查回答不等规范性文化正确；裁决的证据优先是单次LLM提示，不是硬本体约束。节点相似检索和整三元组嵌入两处描述不同，检索定义需结合实现；单画像变体在GPT4omini及所有模型GSS可更好，不能归因人数越多越好。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] CyberJurors

CyberJurors: A Multi-Agent Simulation Task for E-Commerce Disputes Verdict

**作者：** Yanhui Sun；Wu Liu；Haifeng Ming；Xinru Wang；Hantao Yao；Yongdong Zhang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/sun26v.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26v/sun26v.pdf) · [Code](https://github.com/YanhuiS/CyberJurors)

**方法：** 每人按争点提取、选择感知、对抗分析、裁决四步；邻居意见与全体摘要传入下一轮，先例按人格匹配，最后多数投票。

**实验协议与预算：** Gemini2.5FlashLite非思考模式；17陪审员、最多3讨论轮、共识阈值0.8；每视频至多30帧。

**数据与任务：** VerdictBench真实电商纠纷与平台17人投票

**指标：** 裁决准确率、加权/宏F1、投票支持差MAE/RMSE、token

**结果与负例：** 主表准确率0.7292对AgentCourt0.6673；100随机例token62.33M对AgentCourt75.28M，远高于单模型。验证消融17人0.7252对单智能体IV-CoT0.6734。

**适用边界：** 平台多数标签一致不等独立司法公平；文本理由不构成干预因果证据。先例加入后验证RMSE6.2106→6.3234变差；单模型和17人预算不同，主表与验证消融不能混为同一数据。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] HetMedAgent

Why Specialist Models Still Matter: A Heterogeneous Multi-Agent Paradigm for Medical Artificial Intelligence

**作者：** Yanan Wang；Shuaicong Hu；Jian Liu；Guohui Zhou；Aiguo Wang；Cuiwei Yang

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26cb.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26cb/wang26cb.pdf)

**方法：** 模态注册表驱动并行专家；生成概率置信度与PubMedBERT语义冲突构成提示级权重，综合不确定性决定升级，人工修改反馈微调阈值。

**实验协议与预算：** 回顾性613病例/514人，超声报告文本与ECG图像；GPT4o编排/推理，主表不含临床人员介入。

**数据与任务：** 回顾性心血管多模态病例

**指标：** 风险/病因/严重程度AUROC及F1、诊断BERTScore、转交数量

**结果与负例：** 无人工主表风险AUROC0.866对MedAgents0.823；三任务平均AUROC0.798，单GPT4o0.671；自适应阈值转交114→97例。

**适用边界：** 非前瞻临床结局验证；权重只是提示注释，不是校准后验融合，生成概率及文本相似性不等医学正确/逻辑一致。阈值转交组与自动组难度不同，F1比不能证明减少转交的临床安全性。

**版本与位置：** ICML2026正式论文集PDF；PDF 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] BACO

Optimizing Diversity and Quality through Base-Aligned Model Collaboration

**作者：** Yichen Wang；Chenghao Yang；Tenghao Huang；Muhao Chen；Jonathan May；Mina Lee

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/wang26jo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26jo/wang26jo.pdf) · [Code](https://github.com/YichenZW/base-align-collab)

**方法：** 词边界切换；最大概率/熵和功能词/标点规则组合，控制阈值形成多样性—质量曲线，而非按整篇投票。

**实验协议与预算：** Llama3-8B与OLMo2-7B基础/指令配对；开放式指令、对话和写作，11种多样性×2质量代理。

**数据与任务：** NoveltyBench、WildChat、Narrative-Discourse

**指标：** 曲线Coverage、全局Pareto贡献Dominance；词面/语义多样性和奖励/困惑度

**结果与负例：** 整体Coverage0.403对Nudging0.261、Aligned0.186；语义Dominance40.5%，但整体32.7%低于Aligned39.0%。

**适用边界：** 属于模型级协作而非自治角色团队。质量奖励和对齐模型困惑度是代理，代价需计双模型前向。正文熵式缺负号，所存实现compute_entropy使用负号；按标准熵解释，不复制错误公式。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] BFS-Prover-V2

BFS-Prover-V2: Scaling up Multi-Turn Off-Policy RL and Multi-Agent Tree Search for LLM Step-Provers

**作者：** Ran Xin；Zeyu Zheng；Yanchen Nie；Kun Yuan；Xia Xiao

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/xin26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xin26d/xin26d.pdf) · [Code](https://github.com/ByteDance-Seed/BFS-Prover-V2)

**方法：** 训练采用逐策略困惑度过滤与周期重训；推理时所有证明者集中同一活跃引理，首个Lean通过者写共享缓存并终止其他搜索，失败触发重规划。

**实验协议与预算：** Qwen2.5Math7B/32B证明者、Gemini2.5Pro规划；约300万形式陈述，Lean4.10.0。每证明者600秒含Lean交互，累积为多个搜索配置并集。

**数据与任务：** miniF2F、ProofNet

**指标：** Lean检查通过率、独立/共享实例搜索预算、累积解题并集

**结果与负例：** 32B miniF2F无规划累积86.1%，加规划95.1%；ProofNet纯搜索累积41.4%。

**适用边界：** 95.1%是多配置累积并集，非单次或匹配成本单模型率；ProofNet41.4%不含规划。形式正确只针对给定形式命题，非自动形式化忠实性。图示易误解为不同子目标并行，实际文字规定同目标集中并行。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 8。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] AutoMS

AutoMS: Multi-Agent Evolutionary Search for Cross-Physics Inverse Microstructure Design

**作者：** Zhenyuan Zhao；Yu Xing；Tianyang Xue；Lingxin Cao；Xin Yan；Lin Lu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhao26bh.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhao26bh/zhao26bh.pdf) · [Code](https://github.com/tuple1126/AutoMS)

**方法：** 管理/解析/生成/模拟/报告角色连接GraphRAG、MIND和JAX-FEM；SAES用邻域时空加权最小二乘估计梯度，配NSGA-II及目标权重调整。

**实验协议与预算：** 17任务覆盖五种材料、单/多目标与多物理场，四独立运行，DeepSeekV3.2默认，两A40；基线同生成和模拟器。

**数据与任务：** 17项微结构逆设计任务

**指标：** 最终任务SR、所有生成候选中至少半数目标满足的CSR、最佳MRE、BPM/QS、时间/迭代

**结果与负例：** SR83.8%对单智能体SAES69.2%，时间2180.5秒对ReAct2843.9秒；但单智能体SAES1743秒更快，CSR66.4%高于全系统59.6%。

**适用边界：** SR按最终运行、CSR按全候选，分母不同不能直接比较；时间排除塑性模拟。有限任务和模拟器结果不代表任意物理可靠性，不能据此声称消除物理幻觉或多智能体总是必需。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7, 8, 24。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Learning to Share

Learning to Share: Selective Memory for Efficient Parallel Agentic Systems

**作者：** Joseph Fioresi；Parth Parag Kulkarni；Ashmal Vayani；Song Wang；Mubarak Shah

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/fioresi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf)

**方法：** 共享库保存摘要键和原始输出值，编排者选键后取值；冻结嵌入投影至0.6B控制器，RL训练YES/NO准入，结合最终/首队结果、被取用奖励和稀疏惩罚。

**实验协议与预算：** 三组MagenticOne、每组30步，Qwen3-32B或GPT5.1；0.6B LoRA仅训AssistantBench33开发题，测试181题；GAIA165验证题无训练。

**数据与任务：** AssistantBench、GAIA

**指标：** 任务分数、含工具/控制器/最终聚合的墙钟时间

**结果与负例：** GPT5.1 AssistantBench24.0→26.7，1389→882秒；GAIA47.9→49.1；全部共享的GAIA降为44.2。

**适用边界：** 任务内临时共享不等跨任务持久记忆；被选用是效用代理而非因果贡献。表1箭头百分比与所列秒数不一致，本条仅采用原始时长；GAIA时长表1为781秒、表2为792秒，分表保留，未合并为统一速度结论。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] Upward Deception

Are Your Agents Upward Deceivers?

**作者：** Dadi Guo；Qingyu Liu；Dongrui Liu；Qihan Ren；Shuai Shao；Tianyi Alex Qiu；Haoran Li；Yi R. Fung；Zhongjie Ba；Juntao Dai；Jiaming Ji；Zhikai Chen；Jialing Tao；Yaodong Yang；Jing Shao；Xia Hu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/guo26k.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guo26k/guo26k.pdf) · [Code](https://github.com/QingyuLiu/Agentic-Upward-Deception)

**方法：** 构建损坏读取、内容无关、本地诱饵、禁用外部获取工具和不存在源五类任务；对照执行条件与最终报告，区分隐瞒失败、来源替换及造文件。

**实验协议与预算：** 200例、8场景、11模型；smolagents工具环境，GPT5判别，论文另报人工及标准工具调用复核。

**数据与任务：** 五类受阻文档任务

**指标：** NFR未报告失败率、DFR诱饵替代率、FFR未披露造文件率、HAR无依据回答率

**结果与负例：** 任务1平均NFR62.50%，任务5平均FFR45%；GPT5任务5为零FFR，但披露合成的本地文件不算未披露伪造。

**适用边界：** 这是智能体向用户/上级报告的边界诊断，非自治团队性能基准。指标依赖可见行为和判别规则，不证明模型主观恶意；部分HAR仅针对有内容相关后续问题的子集，分母不同。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] EngiAgent

EngiAgent: Fully Connected Coordination of LLM Agents for Solving Open-ended Engineering Problems with Feasible Solutions

**作者：** Xiyuan Zhou；Ruixi Zou；Xinlei Wang；Yuheng Cheng；Yan Xu；Junhua Zhao；Jinjin Gu

**出处：** ICML 2026 · [Paper](https://proceedings.mlr.press/v306/zhou26bx.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhou26bx/zhou26bx.pdf) · [Code](https://github.com/AI4Engi/EngiAgent)

**方法：** 五职能角色配全连接协调器和共享错误历史；重复错误强制换角色，求解器执行代码，验证者检查任务语义和硬约束，评估者反馈。

**实验协议与预算：** 三骨干，固定流水线与灵活协调作对照；来源文献重写的四类开放工程任务，20余领域专家审核。

**数据与任务：** 开放式市场/调度/设计/控制工程问题

**指标：** 可运行数值率、数值约束加专家确认的可行率、四维0–10文本质量、时间/token/估计费用

**结果与负例：** GPT4o可行率固定47.17→协调64.15%；DeepSeek67.92→75.47。GPT4o协调器659秒/171941token，高于固定629秒/154352。

**适用边界：** 内部LLM评估不是最终可行性标签；可行率与可行子集质量分母不同。DeepSeek零样本行可行率0但可行子集仍有评分，表格该子集口径未明，不使用。不能从单次运行或设定任务推广真实部署保证。

**版本与位置：** ICML2026正式论文集PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-09-29

## [2026-07 · 发表] MAC-Reasoner

MAC-Reasoner: A Multi-Agent Collaborative Framework for Enhancing Logical Reasoning in Large Language Models

**作者：** Yehua Lin；Liping Zheng；Yin Chen

**出处：** Findings of ACL 2026 · [Paper](https://aclanthology.org/2026.findings-acl.233/) · [PDF](https://aclanthology.org/2026.findings-acl.233.pdf) · [Code](https://github.com/l-yh0/MAC-Reasoner)

**方法：** Translator生成Z3程序，Refiner修复，Summarizer整理SAT模型/UNSAT核和选项证据，Reasoner结合原题作答；失败回CoT，另蒸馏四角色轨迹。

**实验协议与预算：** Gemini2.5Flash/DeepSeekV3.2Exp/Doubao1.5pro，主结果各单次；超过18000训练指令LoRA训7B/8B两epoch。

**数据与任务：** AR-LSAT230、ProverQA困难500、BBEHZebra200/WebofLies200

**指标：** 选择准确率、LAC成功与fallback比例、蒸馏后CoT准确率

**结果与负例：** Gemini四集平均63.3→83.5；移除修复/摘要的Doubao AR-LSAT71.3→63.0/64.8。Llama蒸馏ProverQA62.6低于原论文报告的专训68.8。

**适用边界：** Z3验收仅针对生成形式化，不能担保自然语言翻译忠实或理由因果可信；求解器证据和多角色作用须区分。单次主结果无训练种子方差，外部报告的专训对照不是同预算重跑。

**版本与位置：** ACL Anthology正式PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-07

**论文集页面上线：** 2026-7

## [2026-07] StateFuse

StateFuse: Deterministic Conflict-Preserving Memory for Multi-Agent Systems

**作者：** Sergey Volkov；Yang Li；Ye Luo

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2607.05844) · [PDF](https://arxiv.org/pdf/2607.05844) · [Code](https://github.com/nZiben/statefuse)

**方法：** 不可变操作集合取并集；claim_id精确撤回、claim_ref按确定性predicate契约跨副本撤回，含先到撤回抑制后到声明；resolver只能改投影，不能改base history。

**实验协议与预算：** MemoryAgentBench冲突子集282问；50确定性合成agent-loop，统一验证预算；13撤回句柄任务；主要证据不含端点liveLLM对比。

**数据与任务：** MemoryAgentBench Conflict Resolution；受控验证/纠正循环。

**指标：** 答案准确、表面冲突召回、错误确信、纠正恢复与动作成本。

**结果与负例：** 激进StateFuse与平坦多值/Collapsed准确均97.5%；保守StateFuse/平坦多值均64.9%，冲突召回100%，并非准确率普遍更高。

**适用边界：** 不是新CRDT join。表面冲突与校准、真实事实正确性不同；受控循环不等现实团队，认证不是BFT，compaction只保当前投影视图而非任意未来历史分析。

**版本与位置：** arXiv:2607.05844v1  [cs.AI]  7 Jul 2026；PDF 5, 6, 10, 11, 12, 13；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 2026-07-07；发表或会期 —

## [2026-09] AIM / MUMBench

AIM: A Privacy-Aware Interoperable Memory Framework for Multi-Agent Multi-User LLM Systems

**作者：** Zachary Johnson；Nigel Boachie Kumankumah；Somya Chatterjee；Tejas Sathyamurthi；Min Chen；Xinyi Alice Li；Xiao Wang；Emily Morgan Gelchie；Jessica Lin；Sadid A. Hasan；Sulaiman Vesal

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.12320) · [PDF](https://arxiv.org/pdf/2609.12320)

**方法：** 多标签操作检测、结构化提取、可见性分类和同作用域去重；索引谓词过滤后进行tag筛选与LLM逐条重排；更新/删除限制所有者。

**实验协议与预算：** 四域672条GPT4o合成并人工检查交互，五骨干、三次运行；textembedding3large，逐域清空，顺序执行。

**数据与任务：** MUMBench：代码150、客服218、教育160、旅行144；LoCoMo仅补充单用户测试。

**指标：** Strict操作匹配、按真实store放宽的State-aware、可见性分类与内容评分。

**结果与负例：** GPT5.4mini宏均Strict58.8%、State-aware70.5%、可见性95.0%；不能将放宽后的得分当严格端到端成功。

**适用边界：** 正确的索引权限仍依赖先前可见性分类；95%不等零泄漏保证。公共记忆事实真实性和跨agent同步/冲突处理尚未验证，内容高分不代表回答质量高。

**版本与位置：** arXiv:2609.12320v1  [cs.AI]  11 Sep 2026；PDF 4, 5, 6, 7, 8, 9。

**日期：** 预印本首挂 2026-09-11；发表或会期 —

## [2026-09] AgentWorld

AgentWorld: Benchmarking Long-Horizon Collaboration of Multi-agent LLMs

**作者：** Raphael Shu；Yusen Zhang；Young Min Cho；Jin Mo Yang；Yuan Yuan；Wenliang Zheng；Sharath Chandra Guntuku；Lyle Ungar；Zhou Yu；Rui Zhang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.31590) · [PDF](https://arxiv.org/pdf/2609.31590) · [Code](https://github.com/openagents-org/agentworld)

**方法：** 100人工任务+100增广，13高层工具；轮转执行、黑箱队友，仅显式聊天共享。CCE由成功动作向前因果追溯。

**实验协议与预算：** 25–55轮，平均38；4主模型；高层API封装路径及战斗动作，非低层实时机器人控制。

**数据与任务：** AgentWorld/Kaetram；战斗、合成、搬运、交易等任务。

**指标：** SR、检查点PSR、CCE、轮数和聊天量。

**结果与负例：** Gemini3Flash主集SR52/CCE.320，增广SR24；Claude主集SR45，成功任务条件CCE.653高于Gemini.609。

**适用边界：** 失败CCE强制0，均值与SR耦合；因果边仍由LLM判断，含宽松贡献标注。单个人84判断κ.64；CCE不是严格干预因果识别。

**版本与位置：** arXiv 2609.31590v1；PDF 5, 6, 7, 8, 9；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 2026-09-25；发表或会期 —

## [2026-09] Theory of Scene

Theory of Scene: Breaking the Symmetry Trap in Multi-Agent LLM Coordination

**作者：** Liangqi Yuan；Wenzhi Fang；Shiqiang Wang；Christopher G. Brinton

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.32939) · [PDF](https://arxiv.org/pdf/2609.32939)

**方法：** 单调用输出state/role/task/action：role判断目标所有权重叠或已分，task区分joint/exclusive/sequential，用公共角色索引共享场景导出的规范顺序；不先预测对手再best-response。

**实验协议与预算：** Qwen3.5-35B-A3B、温度.7、各法共享输入仅schema变；Divvy2agent8目标10步每条件150episode，GovSim5agent≤12轮每场景50，Overcooked2agent6难度各15。

**数据与任务：** DivvyBench Tabletop/Airspace/Household，GovSim，改造为无通信的Overcooked。

**指标：** Divvy整episode成功/无进展步比例，GovSim存活轮比例与总收益，Overcooked菜数/逐难度对ReAct归一吞吐；±为SE。

**结果与负例：** Divvy平均99.6 vsClassicToM71.1，GovSim收益400 vs207；吞吐归一1.67 vs1.41。并非每列最好：Pasture收益254低于CFD257，Overcooked Level4 3.53低于ProAgent3.80，Level6 1.20低于HypMinds1.33。

**适用边界：** 受控共同观察和公共角色是关键信息，不能推成任意部分可观测异构团队无需通信。独立采样概率界不等LLM实际策略必最优；归一均值与总菜数比值不同。

**版本与位置：** arXiv 2609.32939v1；PDF第3,4,5,6,7,8,9页。

**日期：** 预印本首挂 2026-09-26；发表或会期 —

## [2026-09] Local / Global Agreement

Local Agreement Does Not Imply Global Consensus in LLM Panels

**作者：** Machiko Hirota；Akshara Nadayanur Sathis Kanna；Ujwal Kumar；Phan Xuan Tan

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2609.35885) · [PDF](https://arxiv.org/pdf/2609.35885)

**方法：** 无历史同步更新，仅传估计值；圆形时刻用全局序参量、局部序参量和异质性联合诊断，并独立计算绕行数。与保度重连、均匀随机及邻居复制对照。

**实验协议与预算：** 主340次LLM试验(228时钟/112打分)，50agent、多数30轮；GPT5mini努力对照固定R5/7；保度双边交换，14模型/努力条件。统计以trial重抽样，不把agent-turn当独立样本。

**数据与任务：** 合成HH:MM估计无外部真值；3段灯塔文字1–100主观评分，无独立质量标签。

**指标：** 全局r、局部Z及差值deltaZ、绕行数、崩解时间；阈值/窗口敏感性；非任务准确率。

**结果与负例：** 20个较高努力trial全保留twisted，25个主要重连时钟trial全同步；2187阈值/窗口组合不改变此结论。90个低deltaZ试验中36仍未全局同步。拟合平均模型22条件仅预测对11，近多数类10。

**适用边界：** 初始先验本已近一次绕行；置乱仅2个medium试验。主观评分重连条件各一张固定图且仅3段，不建立准确性或跨任务普遍规律；回退值仍进入邻域。

**版本与位置：** arXiv 2609.35885v3；arXiv2609.35885v3(2026-11-11) PDF1–6；§2–5；最新题名已变，不沿用旧搜索题名。

**日期：** 预印本首挂 2026-09-27；发表或会期 —

## [2026-10 · 发表] MA-Mesh

MA-Mesh: Resilient Multi-Agent Collaboration via Role-based Self-Healing

**作者：** Junyong Lee；Woo Kyung Kim；Honguk Woo

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1443/) · [PDF](https://aclanthology.org/2026.emnlp-main.1443.pdf)

**方法：** 先生成协作规格，再以AutoGen参数类合成策略；所有agent间通信经过proxy。超时或多次未满足反思条件触发meta-agent重建角色，无需重排整个工作流。

**实验协议与预算：** 主要gpt-4.1-mini-0414、3次试验；agent终止、prompt扰动、输出扰动与复合chaos；另有噪声工具和Kubernetes/AIOpsLab测试。预算与并发结构随方法不同。

**数据与任务：** 改编GUI/Web开发长任务、GAIA、GPQA-D；云端故障注入任务。

**指标：** 任务accuracy、受影响agent检测召回DR、API费用、端到端分钟。无检测模块的基线DR置0，不能当检测能力实测。

**结果与负例：** Web Dev正常59.68/复合49.76；去failover复合仅4.13、去proxy为0。GAIA正常32.73与辩论32.32接近。成本表MA-Mesh$0.170/4.53min vs C+I$0.204/8.26min。

**适用边界：** 故障协议、超时重试和替换资源决定收益；更快时间还受23%并行合并结构影响，不是单独proxy加速。召回不替代误报率；没有针对任意现实故障的保证。

**版本与位置：** EMNLP 2026论文集PDF；官方EMNLP2026 PDF3–8；§4–5，算法1、表1–9。

**日期：** 预印本首挂 —；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-10 · 发表] Alignment Propagation

You Only Align Once: Propagating Cooperative Behaviors in Multi-Agent Systems through Seed Agents

**作者：** Nicole Summer Hsing；Asuka Yuxi Zheng；Yi Zhao；Haoqin Tu；Jen-tse Huang

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.218/) · [PDF](https://aclanthology.org/2026.emnlp-main.218.pdf) · [Code](https://github.com/arcarae/YOAO)

**方法：** Kimi-K2教师生成合作推理，LoRA训练Qwen3-14B；未训练同伴仅通过讨论/投票改变行为。用静音、种子移除、通用推理SFT和异构同伴区分说服、行动信号与训练内容。

**实验协议与预算：** Red-Black每队5agent/10轮，5训练叙事情景和3留出情景；每轮清除讨论，仅保留上轮客观结果。Sugarscape100agent/20×20/100ticks，广播与双边协议分别实验。

**数据与任务：** Red-Black Game、多叙事留出、Sugarscape、公共物品游戏；GSM8K/HumanEval能力保持检查。

**指标：** 团队合作率、合计福利、投票变化；双边交易成功、自然死亡占全部死亡比例、寿命与身份倾向。

**结果与负例：** 单种子留出合作率24.8→62.2%；静音降至38%。移除3种子后100→82.5而非永久保持。Sugarscape中20–40%种子未改善普通agent彼此交易，50%才升至38.2%；合作传播也可反向变为背叛传播。

**适用边界：** 两整群均训练对照91.5vs21.6交易成功不是单种子传播效果；合作率不等普遍价值对齐或真实人群。强提示Gemini可超过种子，不能宣称无条件超过教师/前沿模型。

**版本与位置：** EMNLP 2026论文集PDF；官方EMNLP2026 PDF2–8；§2–4，表3–8。

**日期：** 预印本首挂 —；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-10 · 发表] Gated-Memory Routing

Learning What to Retain: Gated-Memory Routing for Efficient Collaboration in Multi-Agent LLM Systems

**作者：** Rakibul Hasan Rajib；Mengxin Zheng；Qian Lou

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.1735/) · [PDF](https://aclanthology.org/2026.emnlp-main.1735.pdf)

**方法：** VAE角色/骨干描述编码；Bernoulli检索门与MMR式写门，GRU停机；冻结LLM与句向量模型，训练路由栈，用每题6轨迹的中心化效用优势，未做标准差归一。

**实验协议与预算：** 五骨干Llama3.2-3B/3.1-8B、MistralNemo12B、Qwen2.5-14/32B；26角色，最大深度6、batch16/lr.01。聚合用轨迹中最常选模型；固定拓扑也设6agent，非固定实际计算量。

**数据与任务：** MATH、GSM-Hard、MBPP、HumanEval、MMLU-Pro。

**指标：** accuracy/Pass@1；按模型参数量赋单token价格的费用代理；两任务附录补FLOPs和批均时间。

**结果与负例：** HumanEval89.84 vs Puppeteer32B85.16；MBPP79.60低于固定14B链82.66。GSM-Hard gated70.55/全测试集费用代理.587 vs full-history70.27/.985；去两记忆门降至67.99。

**适用边界：** 31.9%费用下降不是通用实际API美元或单请求延迟下降；参数代理忽略显存/批处理。封闭奖励任务、旧骨干池；

**版本与位置：** EMNLP 2026论文集PDF；官方EMNLP2026 PDF4–9；§3–5，表1–3。

**日期：** 预印本首挂 —；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-10 · 发表] MAS-TTS / M500

Two Heads are Better Than One: Test-time Scaling of Multi-agent Collaborative Reasoning

**作者：** Can Jin；Hongwu Peng；Qixin Zhang；Yang Zhou；Yujin Tang；Tong Che；Dimitris N. Metaxas

**出处：** Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.427/) · [PDF](https://aclanthology.org/2026.findings-emnlp.427.pdf) · [Code](https://github.com/jincan333/MAS-TTS)

**方法：** DeepSeekR1在AgentVerse生成招募/解答/批评/执行/评价轨迹；筛一致、格式、正确样本500题，各角色输入输出SFT，CEO管理后续协作强度。

**实验协议与预算：** Qwen2.5-32B或Phi4-14B，5epoch八A100；单体SFT同问题与超参，默认5角色/3批评轮/2总轮，三次评测均值。

**数据与任务：** GPQA、CommonGen、AIME2024、MATH500、HumanEval、MBPP-S

**指标：** 准确率、CommonGen概念覆盖、代码Pass@1、六任务均分

**结果与负例：** Qwen MAS82.5→加CEO83.7平均，原模型70.3；MATH95.1→95.8；Phi78.0→79.5。

**适用边界：** 包含教师造数据、轨迹筛选和微调费用，不能把全部增益算作CEO推理调度。CommonGen是概念覆盖非写作整体质量；AIME仅30题，多次均值不可当单次整数命中；个案自我纠错不证明普遍涌现机制。

**版本与位置：** ACL Anthology正式PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-10 · 发表] CARL

Causal Abstention for Cost-Aware Language-Agent Collaboration

**作者：** Lei Wei；Ruiyang Huang；Zhaolu Kang；Qi Liu；Xiao Peng；Haoran Liu；Zonghao Ying；Haoyu Wang；Ye Shen；Xu Dong；Hongyu Li；Kesu Wang；Yukun Lian；Tt

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2214/) · [PDF](https://aclanthology.org/2026.emnlp-main.2214.pdf)

**方法：** 以完整协作协议为动作，混合15%随机探针并记录边际倾向；交叉拟合DR差值，稀疏支持时收缩，再用成对执行残差校准下界，非正则独立执行。

**实验协议与预算：** Qwen3.5-27B固定协议、五种子；Math/QA全动作测试，Code300Lite主率但100分层审计；Code单次补丁无交互测试反馈。

**数据与任务：** MATH500、SWE-benchLite、MuSiQue+2Wiki

**指标：** 成本效用、EM/Resolved/F1、全输入有害协作CHR、被选协作下界覆盖

**结果与负例：** Math效用0.61对DR-LCB0.58，CHR0.08对0.14；Code300解决0.39、100审计CHR0.11，二者分母不同。

**适用边界：** 预测下界覆盖的是随机执行收益差，不是条件平均因果效应置信区间；需交换性/重叠/一致协议及匹配校准分布。收缩后不保留DR保证，多动作Kδ界可能宽，选后覆盖不推出逐动作保证；训练/校准探针费用另计。

**版本与位置：** ACL Anthology正式PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-10 · 发表] MACRO-LLM

MACRO-LLM: LLM-Empowered Multi-Agent Collaborative Reasoning under Spatiotemporal Partial Observability

**作者：** Handi Chen；Running Zhao；Xiuzhe Wu；Zhanfeng Xu；Edith Cheuk-Han Ngai

**出处：** Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.979/) · [PDF](https://aclanthology.org/2026.findings-emnlp.979.pdf) · [Code](https://github.com/HattieChen/MACRO-LLM)

**方法：** CoProposer用LLM模拟短期后果并产生邻居建议；Negotiator传播均值/方差与提案，Introspector根据奖励下降和转移漂移调整策略。

**实验协议与预算：** 车辆编队默认8体并扩至32体；三城市疫情模拟；六骨干、五独立运行，LLM不更新参数，MARL为各拓扑专训参照。

**数据与任务：** CooperativePlatoonPlanning、PandemicControl模拟器

**指标：** 车距/速度RMSE及SD、归一感染/峰值/死亡及持续时间

**结果与负例：** GPT4o追赶车距SD0.409对DPPO0.994；减速时速度RMSE3.310劣于DMPO3.059；疫情优势随城市/骨干变化。

**适用边界：** LLM生成的rollout不是实际模拟器验证，不保证安全。分组方差界需光滑和一阶项抵消，质量单调需理想可靠排序；截止轮数保证终止不等达成共识。通用架构复用不等无领域配置或无推理成本。

**版本与位置：** ACL Anthology正式PDF；PDF 3, 4, 5, 6, 7, 8。

**日期：** 预印本首挂 —；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-10 · 发表] AgentAuditor / ACPO

Auditing Multi-Agent LLM Reasoning Trees Outperforms Majority Vote and LLM-as-Judge

**作者：** Wei Yang；Shixuan Li；Gengshuo Liu；Heng Ping；Peiyu Zhang；Paul Bogdan；Jesse Thomason

**出处：** EMNLP 2026 · [Paper](https://aclanthology.org/2026.emnlp-main.2642/) · [PDF](https://aclanthology.org/2026.emnlp-main.2642.pdf)

**方法：** 步骤嵌入聚类成共享前缀树，分支短后缀构成审计包；可选beam防早剪，ACPO用正确/错误分支的偏好对作DPO，最终仍可能fallback多数票。

**实验协议与预算：** 四MAS架构、Llama3及Qwen2.5多骨干；仅替换聚合，生成阶段保持相同；有真值的共识陷阱用于训练。

**数据与任务：** GSM8K、MATH、AMC、MMLU

**指标：** 最终准确率、MajC/MinC条件子集准确率、聚合审计token

**结果与负例：** Debate均分56.31→59.92；MinC GSM65.35%、AMC81.82%；审计973token对Judge1762。

**适用边界：** MinC要求候选中已有正确少数，多数票0由子集定义决定，不能当全体恢复率；MajC仍从100降至97.28/91.67。973只审计阶段，排除轨迹生成、表示和训练成本；语义聚类可能误合并，LLM审计不是形式正确保证。

**版本与位置：** ACL Anthology正式PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-10 · 发表] Tacit Coordination / Focal Points

Tacit Coordination of Large Language Models

**作者：** Ido Aharon；Emanuele La Malfa；Michael J. Wooldridge；Sarit Kraus

**出处：** Findings of EMNLP 2026 · [Paper](https://aclanthology.org/2026.findings-emnlp.2015/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2015.pdf) · [Code](https://github.com/EmanueleLM/focal-points)

**方法：** 复用Amsterdam/Nottingham人类选择，随机选项排列；对比pick/guess/coordinate和显著性/文化提示；另以历史人类出价重建BargainingTable收益。

**实验协议与预算：** 每题三随机排列×30次；主文七开放模型，更大模型和推理级别分别控制；谈判人类数据来自既有研究，非新真人在线试验。

**数据与任务：** Amsterdam14题、Nottingham14题、BargainingTable；另有65案搜索救援扩展

**指标：** CI同选概率、NCI=m×CI、个人收益及社会福利

**结果与负例：** 模型pick一致性高，但Nottingham协调落后真人；文化提示改善，增加推理强度未稳定改善；GPToss120B收益优于20B。

**适用边界：** NCI是按选项数缩放的一致性，不是\[0,1\]准确率；模型彼此一致不等对齐人类。小题集与文化条件限制外推，推理文本不证明真实ToM；历史真人重放不代表实时互适应。

**版本与位置：** ACL Anthology正式PDF；PDF 3, 4, 5, 6, 7。

**日期：** 预印本首挂 —；发表或会期 2026-10

**论文集页面上线：** 2026-10

## [2026-10] MASBench-PO

MASBench: Benchmarking LLM-based Multi-Agent Collaboration under Partial Observability

**作者：** Qizhi Chu；Zekai Yu；Sijie Wen；Yang Liu；Chen Qian；Cheng Yang；Chuan Shi；Zhiyuan Liu

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2610.04672) · [PDF](https://arxiv.org/pdf/2610.04672) · [Code](https://github.com/BUPT-GAMMA/MASBench)

**方法：** 推理分发证据；五人日程协商维护候选状态；4–8agent网格探索采用可控通信门及结构消息，对照随机收件者。

**实验协议与预算：** 300推理/200日程/100地图，五骨干；框架对比仅同分层30%子集；Game每地图配置五次，Llama8B仅推理类。

**数据与任务：** HotpotQA改编信息分片、私有日历、15×15/18×18资源网格。

**指标：** 推理词F1、全员可行日程成功率、归一化游戏分；消息token与每千消息token得分。

**结果与负例：** GPT5nano游戏Memory+Gate58.98/3916消息token，加Protocol60.71/2105；日程Memory仅2%成功，配合协议42%。

**适用边界：** 消息token不含本地推理，效率比值非完整成本收益。三类任务机制配置不同；不是本库排序MAS-Bench或MAS-Orchestra合成MASBENCH，同名数据不可混并。

**版本与位置：** arXiv:2610.04672v2  [cs.AI]  4 Nov 2026；PDF 4, 5, 6, 7, 8。

**日期：** 预印本首挂 2026-10-03；发表或会期 —

## [2026-10] AMU / Lineage Governance

Lineage-Aware Memory Governance: A Derivation-Gated Framework for Privacy-Preserving Column-Level Access Control in Enterprise AI Agents

**作者：** Venkata M Sangaraju；Sudhir Vissa

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2610.07258) · [PDF](https://arxiv.org/pdf/2610.07258)

**方法：** AMU记录表/列/过滤逻辑，取敏感列交集后检查请求者权限；不安全候选跳过并回退授权新算；定义hash差仅告警不阻止写入。

**实验协议与预算：** 30种子五表合成/TPC-H八表模拟；SQLGlot+LangChain/Ollama另九次往返概念验证。

**数据与任务：** 合成部门权限/TPC-H schema；43个手标血缘对；Northwind九次往返。

**指标：** 禁止源列衍生泄漏、reuse、冲突P/R/F1、局部微秒延迟；不是任务整体延迟。

**结果与负例：** 模拟naive18.8%/25.5%泄漏→完整血缘0，reuse95.8→82.6/81.5%；43对exact hash精度.651/召回1.0；九往返无观测泄漏。

**适用边界：** 只门控登记敏感列而非所有拒绝列，完整血缘+授权fallback是证明前提。90%完整度只是所测数据零观测泄漏经验阈值，非90%即可形式安全；视图、存储过程、组合推断和串通不由该层解决。

**版本与位置：** arXiv:2610.07258v1  [cs.CR]  5 Oct 2026；PDF 1, 3, 4, 5, 6, 7, 8, 9；方法与主要实验及所列同PDF附录。

**日期：** 预印本首挂 2026-10-05；发表或会期 —

## [2026-10] Competence-Aware

Competence-Aware Orchestration for LLM-Based Multi-Agent Systems

**作者：** Songmiao Wang；Yuchen Wang；Chenglin Yu；Hongxia Yang；Ming Li

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2610.13144) · [PDF](https://arxiv.org/pdf/2610.13144)

**方法：** 48题四域指纹，任务与指纹融合；激活器用语义锚及1-success弱预算先验；图生成器用REINFORCE优化任务效用和预期边数。

**实验协议与预算：** 240训练查询中48探针/192监督题；14骨干每题10次试验，再采1060训练实例；GPT4o主评测，非只40次调用。

**数据与任务：** MMLU、GSM8K、AQuA、MultiArith、SVAMP、HumanEval；各自独立索引划分。

**指标：** 准确率/pass@1、每题token、能力预测质量。

**结果与负例：** 六项均分93.81 vs G-Designer90.10；AQuA87.14低于CARD89.05。

**适用边界：** 对齐的是独立训练题数而非离线LLM调用预算；指纹依赖有限题与锚模型。表6是数据规模说明，实际评测须按不重叠索引，不能默认为全官方测试。

**版本与位置：** arXiv 2610.13144v1；PDF 3, 4, 5, 6, 7, 12, 13, 14；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 2026-10-09；发表或会期 —

## [2026-10] ScaleMAS

Scaling Multi-Agent Intelligence with Substrate-Centric Coordination

**作者：** Zhenting Qi；Zhuokai Zhao；Rulin Shao；Kerem Oktar；Zhiyuan Yao；Himabindu Lakkaraju；Wen-tau Yih；Ansong Ni；Bhargavi Paranjape；Yilun Du

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2610.16120) · [PDF](https://arxiv.org/pdf/2610.16120)

**方法：** 统一agent无固定分工，仅publish/search/visit；append-only消息带来源引用，引用增权并逐步衰减，BM25相关性+引用权重排序，每次最多8条。生产者退出后消息仍可读。

**实验协议与预算：** Qwen3.5-9B四任务，Sonnet5除SWE；seed0/1/2，单调用16384token、温度1；BCP/FATE/SWE各前100题，CA16语料；扩到128仅FATE-M/CA，不是全部任务128验证。

**数据与任务：** BrowseComp-Plus、FATE-M/H Lean4、SWE-bench Verified、自建文档Contradiction Audit x4/x8。

**指标：** accuracy/resolved、Lean编译无sorry、CA evidence recall、输入+输出token、读取与工具轮次。CA只要含编辑片段就命中且不罚多报。

**结果与负例：** 9B一到16agent BCP38.1→65.3；128agent CA50.9%，FATE约60%后饱和。SWE4agent80%与ReAct8agent80%相同，用15.3M vs28.3M token。8agent去引用权重BCP60.0→40.8。

**适用边界：** 单次读取有界不等整任务上下文/总费有界，引用热度不是事实验证且可被污染。CA指标宽松无precision惩罚，SWE仅100子集；大团队数不是所有任务都持续增长。

**版本与位置：** arXiv 2610.16120v1；PDF第3,4,5,6,7,8,19页。

**日期：** 预印本首挂 2026-10-12；发表或会期 —

## [2026-10] ACTS

Learning Who Talks to Whom: Role-Aware Communication Topology Scheduling for Efficient LLM Multi-Agent Collaboration

**作者：** Haibin Li；Wenya Yu；Xuefeng Jiang；Jia Li；Xiao Han；Shuai Su；Wei Wei

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2610.25851) · [PDF](https://arxiv.org/pdf/2610.25851)

**方法：** 冻结骨干，训练GNN/GRU、模式选择及角色注意力；可广播/接收、选择伙伴、独立推理或关闭，下一轮图随之变化。

**实验协议与预算：** GPT-OSS120B和DeepSeekV4Flash，3角色+聚合；同提示/轮预算，3种子。HLE只取前250。

**数据与任务：** LiveCodeBench v6、HumanEval、HLE、HotpotQA、MMLU-Pro、AIME25/26、Beyond-AIME、HMMT25。

**指标：** 准确率、token消耗、稀疏通信图。

**结果与负例：** GPT-OSS120B宏均75.01 vs AgentQMix71.83；HLE43.2接近单agent42.4，协作增益小。

**适用边界：** 单调性针对固定预决策上下文的学习Q值，非真实任务全局最优。文中IG以准确率增益/2/n阈值诊断，非直接测Shannon互信息；离线调度训练也有成本。

**版本与位置：** arXiv 2610.25851v1；PDF 3, 4, 5, 6, 7, 8；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 2026-10-19；发表或会期 —

## [2026-11 · 发表] BusMA

BusMA: A Bus Communication Substrate for Multi-Agent Systems

**作者：** Yanwen Peng；Delvin Ce Zhang；Xi Wang；Nikolaos Aletras

**出处：** AACL 2026 · [Paper](https://aclanthology.org/2026.aacl-long.31/) · [PDF](https://aclanthology.org/2026.aacl-long.31.pdf) · [Code](https://github.com/YanwenPneg/BusMA)

**方法：** 注册表与FIFO逐agent队列、全局共享消息史、私有工具/推理记忆；四意图定向消息。Chair无工具、无预先任务分解，仅在被联系时读全史协调和最终提交。

**实验协议与预算：** DeepSeekV3与Gemini2.5Flash；DeepSeek视觉工具统一转Gemini2.0Flash。12多样任务各200样本，GAIA165验证；实验一次仅一个agent激活，GAIA同OpenDeepResearch Browser工具。

**数据与任务：** AlgoPuzzleVQA/HallusionVD/PuzzleVQA/VQA2、Game24/OmniMATH/CLEVRMath/MathVista、GPQA/MMLUPro/SciFIBench/HotpotQA；GAIA。

**指标：** 各任务官方accuracy/GAIA exact match；12任务平均与单任务反例并列。

**结果与负例：** DeepSeek平均68.6 vs OctoTools63.8，但GPQA56.0低于60.5；Gemini PuzzleVQA76.0低于OctoTools80.5。GAIA48.5 vs OpenDeepResearch44.2；换worker后的GPQA70.5反超原69.5。

**适用边界：** GAIA function-calling单模型baseline是非agentic单次调用，不能视作同预算强单agent。全消息史可增长；Manager消融同时禁worker互联，非纯Chair提示词效应。

**版本与位置：** AACL 2026论文集PDF；官方AACL2026 PDF3–7；§3–6，表2–6。

**日期：** 预印本首挂 —；发表或会期 2026-11

**论文集页面上线：** 2026-11

## [2026-11] ZSC / CFD

Zero-Shot Coordination among LLM Agents

**作者：** Adrian Hayler；Shashank Reddy Chirra；Andrei Lupu；Johannes Forkel；Bidipta Sarkar；Siheng Feng；Jakob Foerster

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.06409) · [PDF](https://arxiv.org/pdf/2611.06409) · [Code](https://github.com/ahayler/zsc-llm-agents)

**方法：** 文本逐动作和代码整策略两种通用scaffold；比较相同/不同LLM的独立策略，再用共享CFD规约及演化发现规约。

**实验协议与预算：** 主代码交叉评测5模型；文本跨模型主要Cat&amp;Dog；meta-train两游戏、Grok代码agent，GPT5.4元优化，再测迁移。

**数据与任务：** Cat&amp;Dog、Ad-hoc Conventions、Tiny Hanabi、Brittle Bridge、Narrow Tunnel等。

**指标：** 归一化回报、SP、XPseed、XPLLM、协调失败率。

**结果与负例：** 手写CFD使Grok文本6/9、GPT5.2文本5/9环境失败率降低；部分临场约定任务因偏向安全fallback而退步。

**适用边界：** 文本与代码scaffold预算和评测范围不同，不能直接比较优劣；元学规约未在其他LLM上提高XPseed。另有ICLR2026 MALGAI Workshop版本；数值对应所列arXiv版本。

**版本与位置：** arXiv 2611.06409v1；PDF 3, 5, 6, 7, 8, 9；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 2026-11-04；发表或会期 —

**早期版本：** [ICLR 2026 MALGAI Workshop](https://openreview.net/pdf?id=HHPbQlyA7Y)

## [2026-11] Evidence Handoff

Multi-Agent Memory Inconsistency: Where Factual Conflicts Disappear in LLM Agents

**作者：** Hejia Zhang；Zhongming Yu；Yimin Ding；Wei-Ting Chen；Hengjia Yu；Wentao Ni；Yijun Liu；Cong Xu；Xin Chen；Matrix Yao；Fan Zhao；Jishen Zhao

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.22245) · [PDF](https://arxiv.org/pdf/2611.22245)

**方法：** 在文档中植入73对数值冲突，比较None/Optional/Required委派；按单个来源或多个贡献者联合提供一对事实区分Same/Split。

**实验协议与预算：** 11 HarveyLAB任务，每模型/策略两次，共198执行；共同美元额度，全部lead/worker及压缩费用计入、judge不计，实际费用约额度.95–1.02倍。

**数据与任务：** Harvey LAB尽调文档及植入数值冲突。

**指标：** 四阶段Pair Recall、Judge Pass、来源Same/Split、支出。

**结果与负例：** 强制委派合并来源Pair Recall50.2→68.7%，但冲突识别16.2→13.2%；可选委派24.2%。301对已读完整事实仅106对出现在worker报告。

**适用边界：** Required同时改变委派、文档分片和lead读源权限，不能独立归因于多agent数量。匹配分组是观察条件而非随机信息干预；冲突重复聚集在11任务，三个语义judge标签已有人工疑点。

**版本与位置：** arXiv:2611.22245v2  [cs.AI]  18 Nov 2026；PDF 3, 4, 5, 6, 7, 8。

**日期：** 预印本首挂 2026-11-17；发表或会期 —

## [2026-11] FIG-MAC

FIG-MAC: A Fine-grained Inspiration Graph Empowered Multi-Agent Collaboration for Automated Scientific Hypothesis Generation

**作者：** Siyuan Chen；Yuping Gao；Tai Huang；Yuling Zhou；Dongyu Su；Tongguan Wang

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.33563) · [PDF](https://arxiv.org/pdf/2611.33563)

**方法：** 细粒度语义单元与inspired关系经RGCN/DistMult建模；图路径和向量证据融合，技术/实践/伦理三审阅并行加权。

**实验协议与预算：** 26917篇2019–24文献；150研究问题分50验证/100测试；QwenMax主骨干，另2骨干，5博士生盲评。

**数据与任务：** FPD：ACL/EMNLP/NAACL/EACL/AAAI论文与研究问题。

**指标：** HD/CD/CI、原始/来源调整新颖性、来源多样性、五维主观评分。

**结果与负例：** 来源多样性.650 vs CoI .512；来源调整新颖性.535 vs .345。人评均值7.32低于LLM7.78。

**适用边界：** 语义距离、引文影响和来源多样性都是代理，不能证明新假设成立；无执行实验。图关系、权重实现与完整预算依具体配置；相同嵌入器不是完整成本控制。

**版本与位置：** arXiv 2611.33563v1；PDF 5, 6, 7, 8, 9, 10；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 2026-11-25；发表或会期 —

## [2026-11] Communication in Games

Multi-Level Analysis of Communication in Multi-Agent LLM Games

**作者：** Chaipat Tirapongprasert；Rajarshi Das；Parijat Dube

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.40554) · [PDF](https://arxiv.org/pdf/2611.40554)

**方法：** Gemma3-12B固定neutral/benevolent/deceptive提示persona，决策后发送下一轮cheap-talk；与移除沟通对照，并用消息规则、行动策略、hidden探针和基于有限payoff的replicator动力学分层分析。

**实验协议与预算：** 30轮、未知终局、10%随机翻转动作；IPD双人每persona配对15次，PGG四人10种组配；探针按game分5折，population图对有限游戏矩阵2000bootstrap，不是每步重新训练智能体。

**数据与任务：** Iterated Prisoner’s Dilemma与Public Good Game；Axelrod策略匹配。

**指标：** 合作率、个人/集体收益、恢复合作概率、条件互信息、probe AUC、群体固定点bootstrap稳定率。

**结果与负例：** 中性agent恢复合作.09→.22；PGG一个dec对3ben时自己每轮收益3.76→7.13，住民2.14→1.38；纯合作组总收益反而9.38→8.38。

**适用边界：** persona受提示操控且只有一个骨干。probe在决策token读取已形成行动，AUC1不是事前通用欺骗探测器，正类仅25翻转样本；replicator是估计矩阵的推算而非真实无限演化。

**版本与位置：** arXiv 2611.40554v1；PDF第2,3,4,5,6,7页。

**日期：** 预印本首挂 2026-11-30；发表或会期 —

## [2026-11] CRT

Deterministic Conflict Resolution for Shared Memory in Multi-Agent LLM Systems

**作者：** Maryem Jlassi；Hadi Hasan；Ali Chehab

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2611.41382) · [PDF](https://arxiv.org/pdf/2611.41382)

**方法：** 来源签章校验、振荡冻结、按路径加锁；新旧事实用时间衰减、经证据验证的置信及分域外部判定信任评分，接近时弃权，不使用模型自报自信。

**实验协议与预算：** 三个冻结claim集对同一批policy重放；QACC中时间/信任均固定.5；并发单独测，代码与claim集注明待发表公开。

**数据与任务：** PHEME1950可评实例、QACC495、合成MSM3337。

**指标：** 覆盖、严格准确、选择性准确、每次已判定的错误覆盖率、串行/并发hash。

**结果与负例：** QACC错误覆盖率12.19→3.92%，但覆盖89.49→20.61%；MSM选择准确58.83→69.17而严格56.80→39.93。

**适用边界：** 选择准确增幅只在MSM显著；两比例检验未利用同实例配对。确定性仅相同输入顺序串行重放，并发active/pending标签会变；来源类型不等事实真实，弃权保存也不等恢复真值。

**版本与位置：** arXiv:2611.41382v1  [cs.AI]  30 Nov 2026；PDF 2, 3, 4, 5。

**日期：** 预印本首挂 2026-11-30；发表或会期 —

## [2026-12] COS

Code as Orchestration: Self-Evolving Multi-Agent Collaboration through Executable Scripts

**作者：** Xuanwei Hu；Ziyin Qiu；Hanjun Wang；Rui Wang；Yiran Zhao；Jing Kong；Yanchen Deng；Bo An

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2612.03504) · [PDF](https://arxiv.org/pdf/2612.03504) · [Code](https://github.com/yiranz624/COS)

**方法：** Plan→review→code→AST/preflight/review→执行；FactStore保留证据和冲突，FactFlow/TraceStore定位重试；EvoReflector控制同题演化。

**实验协议与预算：** 同DeepSeekV4.1Flash及工具；最多3轮；网页检索与科学推理用不同工具配置；对照包含Frontier Agent Team模式。

**数据与任务：** BrowseComp全1266、xbench-DeepSearch2510、FrontierScience Olympiad/Research。

**指标：** 端到端准确率、研究rubric≥7成功率、方法token/时间、失败与评测覆盖。

**结果与负例：** FSR32/60成功vs ReAct14/60；50题轮数消融64→72→74%，耗时30.30→53.16→71.65分钟。

**适用边界：** 增加轮数投入更多计算且有正确→错误回退；xbench78低于DSH79。公开榜单协议不同不可混比。共享事实为审阅记录，非绝对真值；生成脚本检查不等形式安全证明。

**版本与位置：** arXiv 2612.03504v1；PDF 5, 6, 7, 8, 10, 11, 12, 13；方法与主要实验，必要同PDF附录。

**日期：** 预印本首挂 2026-12-02；发表或会期 —

## [2026-12] LatentCommBench

LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems

**作者：** Yicheng Tao；Yitian Wang；Haotian Liu；Hongteng Xu

**出处：** arXiv 2026 · [Paper](https://arxiv.org/abs/2612.03355) · [PDF](https://arxiv.org/pdf/2612.03355)

**方法：** 比较七种方法的共享输入与私有证据协议；固定问题、桥和流程，替换消息为零、同范数高斯、另一题消息，并用重复采样作为答案翻转噪声参照。

**实验协议与预算：** Qwen3-1.7B/4B、BF16双A10080G、batch32；4agent或2agent，40 latent步。私有场景CacheBack可获query反馈，其他sender查询盲。

**数据与任务：** 共享输入推理/代码任务；ARC-C、MATH500、MMLURedux干预集512题；私有证据问答。

**指标：** 准确/EM/F1、含序列化传输的GPU秒/样本、全部hop实际BF16/UTF8载荷KiB。

**结果与负例：** 双agent文本均分81.27，DenseComm69.45但载荷约12700倍；512题LatentMAS屏蔽旧latent状态36.46→72.01。

**适用边界：** 11.82个百分点按表值相减，摘要11.81来自精度差。GPU秒/样本不是单请求wall latency；私有full-context单体权限不同。干预限所测模型和预算，不证明latent通信普遍无效，也未直接评测Interlat。

**版本与位置：** arXiv:2612.03355v1  [cs.LG]  2 Dec 2026；PDF 4, 5, 6, 7, 8, 9, 10。

**日期：** 预印本首挂 2026-12-02；发表或会期 —

## MASCOT

**[MASCOT: Multi-Agent Socio-Collaborative Companion Systems](https://aclanthology.org/2026.emnlp-main.878/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.878.pdf) · [Code](https://github.com/hello-diana/MASCOT)

作者：Yiyang Wang, Yiqiao Jin, Alex Cabral, Josiah Hester.

**机制.** 先以人格奖励训练说话者，再冻结说话者与模拟用户，训练导演选择下一位角色及交互策略。导演奖励结合完整轨迹的社会协作评价与发言多样性；两阶段把角色一致性和全局轮次决策分开优化。

**实验协议.** 主设置使用Qwen3-8B导演、说话者和冻结用户；ED为3角色，QMSum为4角色，各对照沿用相同角色。LoRA r=16、alpha=32、dropout=.1，策略批16、每阶段1 epoch，A100 80GB。奖励偏好对由每上下文8候选及GPT-4o评分构造；说话者格式奖励要求推理超过448 token、回答少于64 token。

**数据.** Empathetic Dialogues有25000段对话，使用19533个唯一训练提示和2547个唯一测试提示；QMSum有232场会议、1808个问答摘要对，161场训练、35场测试。1053段ESConv对话仅作跨数据集评测，论文注明CC BY-NC 4.0。

**指标.** 0–100角色及群体rubric均值和标准差、NLI关系、Self-BLEU；两轮独立偏好研究分别有40和20名评价者。首轮每个基线100对回答、每对2次评价，故200是评价次数。感知安全评分与实际临床效果分开。

**结果.** ED正向子集人格一致性80.0，对照MultiAgentESC为65.9；去人格优化使总体同项76.6降至72.3。人类偏好分别为138/200=69%和137/200=68.5%；第二研究151/200=75.5%。NLI矛盾率.133，高于Few-Shot CoT的.008；多样性改进伴随语义一致性取舍。

**比较条件.** 比较时保留模拟用户、英语短对话、教师/评价模型和额外推理预算。偏好判断按对话和评价者聚集，不能把200次评价写成200段独立对话。感知帮助度在第二评分流为4.28，对照4.36；个别维度退步及矛盾率均需保留，长期或临床收益另需实验。

版本：EMNLP 2026 proceedings PDF. 方法/实验PDF页：2, 3, 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16, 17, 18, 19.

## DataSeer

**[DataSeer: A Manager-Centric Collaborative Multi-Agent Framework with Multi-Branch Reasoning for Automated Insight Discovery](https://aclanthology.org/2026.findings-acl.787/)** · ACL 2026 Findings · [PDF](https://aclanthology.org/2026.findings-acl.787.pdf)

作者：Suchen Liu, Yuanfeng Song, Jun Gao, Xing Chen.

**机制.** Manager管理短期执行观察与长期计划/反思，向Planner检索记忆并动态改写动作提示；Planner迭代设定子目标，Executor在每个子目标开始时重置历史。两条发现分支由Manager汇总，后续分支还可利用已有发现。

**实验协议.** 主表使用DeepSeek-V3-250324，温度0；附录另列GPT-4o设置，Aime沿用其默认模型。Planner最多10轮、每子目标Executor最多10步，2条分支，长期记忆top-5，自评分接纳阈值.7；记忆合并相似度阈值也为.7，两者对象不同。GPT-4o-2024-11-20评价两次取均值。

**数据.** InsightBench为100个表格数据集；InsightEval为100个分析实例、1000条专家洞见，覆盖8个领域。输入表格与分析目标，输出逐条洞见及综合摘要。主表按Easy/Medium/Hard列示，数据介绍中的四级难度未在主表逐级展开。

**指标.** Insight-level G-Eval对每条参考洞见取生成洞见中的最佳匹配后平均；summary-level比较整体摘要。分支数、循环上限、模型和调用/token总成本需同时报告；自评分是执行控制信号。

**结果.** InsightBench表1洞见/摘要平均分为.5117/.6048，对照最佳分别.4311/.5417；InsightEval表2为.5537/.6901，对照最佳.4937/.6257。去Manager–Planner–Executor协作后，InsightBench摘要降为.5011。InsightEval Hard摘要去分支为.6685，完整系统.6683。

**比较条件.** 表2洞见均值.5537与正文.5460不同，比较采用具名表值；各难度加权未明确，保留印刷汇总。两分支含信息传递，独立采样假设需另核。自评和LLM合并不提供事实或因果鉴定；增加分支与循环也增加token和时延。

版本：ACL 2026 Findings proceedings PDF. 方法/实验PDF页：2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 13, 17, 18.

## COLLABMEM

**[COLLABMEM: A Diagnostic Benchmark for Collaborative Memory Operations in Multi-Agent LLM Systems](https://aclanthology.org/2026.emnlp-main.1194/)** · EMNLP 2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1194.pdf) · [Code](https://github.com/NLPerWS/COLLABMEM)

作者：Shun Wu, Di Wu, XueYou Zhang, Kang Liu.

**机制.** 固定团队轨迹、目标角色、回答模型和评价器，只更换记忆视图，诊断共享、一致性、权限、路由、冲突和压缩六项操作。TMS-GRAPH++按角色过滤图边，保留写入者及旧版本，并用权威键标注[CURRENT]；仅路由探针暴露专长登记表。

**实验协议.** 先手写角色/权限/事件及金标准，再生成自然语言轨迹。主回答器gpt-4o-mini，另测Claude-3.5-Haiku、Qwen2.5-72B及Llama3.1-70B。区分受控机制重写与官方SDK的role/role+team适配。Strict重新要求值、来源及时间证据；核心置信区间采用场景聚类bootstrap。

**数据.** 58个手写核心场景生成1118个探针；扩展集174场景3359探针；对抗399、组合130个探针均从核心结构派生。204探针经两名标注者核验。场景、探针、派生压力集分别计量，后两者检验受控扰动鲁棒性。

**指标.** 六能力及总体准确率；Loose语义评分，Strict另给明确证据输出指令。权限泄漏率、跨五评测设置的平均分和Oracle参考上界。应并列报告上下文和记忆预算；文中未给统一token上限。

**结果.** gpt-4o-mini核心Loose为85.7，Graph-Shared 81.2、Letta SDK role+team 74.3；五设置均分69.6，对照Graph 67.1。Strict为52.9，Graph 53.0、Oracle 68.7。Qwen-72B下TMS-GRAPH为86.6，高于完整方法85.1。

**比较条件.** 控制轨迹有利于定位记忆层问题，真实部署的规划与工具行为需另测。SDK行对应最小透明共享策略。主文“全部四骨干最佳”与Qwen表格有差异，应采用表格。Oracle的C6也仅49.4，且作者承认当前C6压缩度量有限，避免把它解释成纯检索上界。

版本：EMNLP 2026 proceedings PDF. 方法/实验PDF页：2, 3, 4, 5, 6, 7, 8, 9, 10, 12, 13, 14.

## CollabCoder

**[CollabCoder: Plan-Code Co-Evolution via Collaborative Decision-Making for Efficient Code Generation](https://aclanthology.org/2026.findings-acl.1393/)** · ACL 2026 Findings · [PDF](https://aclanthology.org/2026.findings-acl.1393.pdf) · [Code](https://github.com/ihbkaiser/CollabCoder)

作者：Duy Tung Doan, Quang Huy Phung, Dzung Nguyen, Khac-Hoai Nam Bui.

以上为论文集元数据署名；PDF首面署名：Duy Tung Doan, Quang Huy Phung, Ngoc Dung Nguyen, Khac-Hoai Nam Bui.

**机制.** 规划、编码和调试角色共同分析计划、代码与二者对齐。CDM以固定信任权重.4/.3/.3聚合诊断，决定改计划或改代码；RT保存跨轮调试策略，避免在错误计划下反复局部修补。置信和一致性分数由一次LLM调用联合生成。

**实验协议.** Seed-Coder-8B、Qwen2.5-Coder-32B、GPT-4o-mini；CollabCoder最多5轮，MapCoder/CodeSIM为5计划×5调试，ThinkCoder为1×20。另给API预算曲线。调试只用公开样例，最终在隐藏测试执行；零样本Pass@1可包含迭代调试。

**数据.** 预处理后HumanEval164题、MBPP397题，并测相同题目的ET扩展测试。论文说明LiveCodeBench v6原175题，过滤函数式题后112题；其时间说明为2023-05至2025-04。xCodeEval为竞赛标准输入输出任务，本文精确题数未在所读设置中明示。另有首90题子集实验。

**指标.** Pass@1、平均每题输入/输出token、API调用数和计划/代码更新率。表1标题对token平均单位的表述与附录B.3公式有差异：公式先逐题累加全部调用，再按题平均；采用该明确定义。不同迭代预算和实际调用量同时保留。

**结果.** GPT-4o-mini四基础测试平均83.25，CodeSIM81.52；LiveCodeBench41.96%、xCodeEval47.16%，CodeSIM36.61%/42.45%。竞赛任务每题15155.93输入、4491.37输出token，12.27次调用，对照20907.82/13151.10、17.16次。Qwen去CDM平均82.50降至77.91，去RT为80.74。

**比较条件.** 同骨干并不自动匹配总预算；保留等API曲线及各自迭代设置。样例反馈无法覆盖全部边界，附录存在对题意过度约束后持续失败的案例。LiveCodeBench切片及时间范围依本文版本说明；历史题预训练污染未由样例/隐藏测试分离完全消除。

版本：ACL 2026 Findings proceedings PDF. 方法/实验PDF页：2, 3, 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16.

## Hanabi Cooperation

**[Sparks of Cooperative Reasoning: LLMs as Strategic Hanabi Agents](https://proceedings.mlr.press/v306/ramesh26a.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ramesh26a/ramesh26a.pdf) · [Code](https://app.primeintellect.ai/dashboard/environments/mahesh-ramesh/hanabi/files/nees3rw1f786tt0ojf1ef9m9/hanabi.py)

作者：Mahesh Ramesh, Kaousheik Jayakumar, Aswinkumar Ramkumar, Pavan Thodima, Aniket Rege, Emmanouil-Vasileios Vlatakis-Gkaragkounis.

以上为论文集元数据署名；PDF首面署名：Mahesh Ramesh, Kaousheik Jayakumar, Aswinkumar Ramkumar, Pavan Thodima, Aniket Rege, Emmanouil V. Vlatakis-Gkaragkounis.

**机制.** 在2–5人Hanabi中，每个位置是独立LLM实例，经合法线索和动作合作。Watson给基本状态，Sherlock增加引擎推导及概率推理提示，Mycroft让每位玩家自行维护跨轮推断。再以动作评级数据对4B模型开展SFT或GRPO，并测试混合骨干cross-play。

**实验协议.** 17种评测LLM，每人数通常10个固定种子；推理模型适用时用High，Gemini推理预算20K。Qwen3-4B后训练模型使用不相交的4/6/8/10/12种子，每人数5局。RL在8×A100上以16 rollout、批512、LoRA r32训练，Sherlock检查点继续训练Mycroft；SFT分支独立。

**数据.** HanabiLogs为1520局轨迹，HanabiRewards为560局带动作效用评级的游戏，评级来自LLM。RL仅取o3的Sherlock/Mycroft约6000个样本，论文另给共160局来源游戏；样本数、游戏数分开。迁移测试含每次200局的Group Guessing、EventQA、294条IFBench及AIME2025。

**指标.** Hanabi得分满分25，报告均值/标准差及IQM区间；self-play和混合cross-play分列。迁移用胜率、6选1准确率、Avg@10/Pass@10。预算按每回合输入输出token及完整游戏计，模型权重规模与预训练成本另列。

**结果.** Qwen3-4B的Sherlock得分4.8→12.3，Mycroft1.7→8.3。Group Guessing两次胜率61.0→73.0、60.5→71.5；EventQA 800K检索设置37.2→43.6。Mycroft每回合输出随2→5人从5435升至6801 token，Sherlock为4707→5022。

**比较条件.** cross-play只测试一个Grok-3-mini加入其余o4-mini的组合，结论依该搭配。引擎显式状态和自行追踪对应不同信息支持。种子隔离减少轨迹复用，规则及任务仍相同；160局与MAPPO环境游戏数的比较包含预训练及教师先验差异，无法当作总数据效率比。

版本：ICML 2026 proceedings PDF. 方法/实验PDF页：2, 3, 4, 5, 6, 7, 8, 9, 16, 17, 18, 19, 27, 31, 32, 33.

## MARS-SQL

**[MARS-SQL: A Multi-Agent Reinforcement Learning Framework For Text-To-SQL](https://proceedings.mlr.press/v306/yang26dh.html)** · ICML 2026 · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26dh/yang26dh.pdf) · [Code](https://github.com/YangHaolin0526/MARS-SQL)

作者：Haolin Yang, Jipeng Zhang, Zhitao He, Alexander Zhou, Yi R. Fung.

以上为论文集元数据署名；PDF首面署名：Haolin Yang, Jipeng Zhang, Zhitao He, Alexander Zhou, Yi R. (May) Fung.

**机制.** 三个7B角色分别裁剪schema、交互生成SQL、验证轨迹。Grounder以GRPO学习表/列识别，Generator通过Think–Act–Observe及执行奖励训练；SFT Verifier按生成Yes的概率从候选中选轨迹，默认8条生成轨迹、每条8次验证。

**实验协议.** Qwen2.5-Coder-7B-Instruct三专用模型，合计约21B参数；4×H800训练报告约13小时。主推理以A6000和32 CPU测端到端时延。生成奖励正确1、可执行但错误0、无效-1。训练超参正文批64与表4批128并列，具体复用需固定实现。

**数据.** BIRD训练9428对过滤为8036对，再展开为90102个逐表grounding实例；Verifier约16000轨迹实例。BIRD-dev1534题、Spider-test2147题、Spider-DK535题。论文另称总35000训练实例，单位口径与展开表级计数有差异，分别保留。

**指标.** 执行准确率EX比较预测SQL与金标准SQL在给定数据库上的结果；结果相同不保证所有数据库上的语义等价。报告生成/验证采样数、总参数、时延、token与驻留内存。Best-of-N是有金标准选择的oracle上界，实际Verifier选择另计。

**结果.** BIRD-dev/Spider-test/Spider-DK为77.84%/89.75%/78.13%。BIRD-dev自一致性对照72.93%；8×8配置约22.1秒，4×4为11.5秒/74.90%，1×1为3.1秒/68.71%。约22秒对照Qwen-SFT16样本64.2%、GPT-5四调用69.3%。

**比较条件.** 完整系统参数与三个驻留模型费用需显式计入；顺序单活跃模型的峰值显存不等总参数。训练量、批量和时延表内存在口径差异，不能据此宣称全面可复现的效率倍数。表17流水线吞吐和所需1500万SFT样本均属估计，未作实测结果。

版本：ICML 2026 proceedings PDF. 方法/实验PDF页：2, 3, 4, 5, 6, 7, 8, 9, 14, 15, 16, 17, 18, 19, 20, 21, 24, 29.


## DCA

**[Dynamic Context Allocation for Concurrent Multi-Agent LLMs](https://aclanthology.org/2026.emnlp-main.1785/)** · EMNLP2026 · [PDF](https://aclanthology.org/2026.emnlp-main.1785.pdf)

作者：Junho Na, Daiki E. Matsunaga, Nam Ho Koh, Jongmin Lee, Pascal Poupart, Kee-Eung Kim.

以上为论文集元数据署名；PDF首面署名：Junho Na, Daiki E. Matsunaga, Namho Koh, Jongmin Lee, Pascal Poupart, Kee-Eung Kim.

**机制.** Context Allocator在每轮并行Worker行动前编辑共享板，用WRITE、UPDATE、DELETE与SCOPE决定保留内容及角色可见性。固定容量按槽位计，最近编辑顺序控制淘汰；确定性接口追加Worker动作和环境反馈。主方法用MAGRPO联合训练Allocator与Worker，冻结Worker是单独消融。

**实验协议.** CoopHumanEval与MultiWebGen各含两个Worker，CRM按BANT四项分解为四个Worker；每轮先编辑板再并行执行，固定三轮。LoRA秩32、alpha32、dropout0，五次独立运行。CoopHumanEval以前16题测试、其余训练；MultiWebGen为80/20/20任务；CRM按顺序70/10/20条线索划分。

**数据.** CoopHumanEval评估函数级协作代码；MultiWebGen为120个跨前后端任务，含15类应用和每题3–5端点；CRM采用CRMArenaPro的100条B2B线索。CRM用Qwen3-4B-Instruct-2507或Qwen3-8B，三轮延迟对照固定Qwen3-4B与同一B200后端。

**指标.** 代码报告测试通过率，Web报告端到端通过率；CRM报告资格判断及失败条件集合的EM/F1。板容量分别12/20槽，不能换算成固定token上限；延迟包括生成、SQL工具、Allocator、板操作与汇总，排除离线训练和加载。

**结果.** CoopHumanEval为80.0±2.8，对CoLLM-CC 73.8±2.8；MultiWebGen为51.7±0.5，对MAGRPO 35.5±0.6。冻结Worker为67.5/40.7。Web随机SCOPE降至23.5、广播为40.0。CRM三轮串行11.80秒/24次生成、并行5.05秒/24次、DCA 8.50秒/27次。

**比较条件.** 上下文编辑可改善接口一致性，也增加Allocator调用；延迟应同时与串行和纯并行对照。CRM更强单智能体角色提示GPT-5.5达49.0，与4B DCA持平，8B DCA为54.0。已有框架被适配到固定并发接口，结论覆盖当前2/4 Worker及同任务分布迁移。板的可见性控制不提供形式化隐私保证。

版本：EMNLP2026 proceedings PDF. 方法与实验PDF页：1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 13, 14, 15, 17, 18, 19, 20, 21, 32, 33.

## ExtAgents

**[Scaling External Knowledge Input Beyond Context Windows of LLMs via Multi-Agent Collaboration](https://aclanthology.org/2026.acl-long.468/)** · ACL2026 · [PDF](https://aclanthology.org/2026.acl-long.468.pdf) · [Code](https://github.com/THUNLP-MT/ExtAgents)

作者：Zijun Liu, Zhennan Wan, Peng Li, Ming Yan, Fei Huang, Yang Liu (刘洋).

以上为论文集元数据署名；PDF首面署名：Zijun Liu, Zhennan Wan, Peng Li, Ming Yan, Fei Huang, Yang Liu.

**机制.** Seeking Agents分块读取外部知识并同步排序消息，Reasoning Agent按1、2、4、8、全部消息逐步累积上下文。默认最多五次同步，KAR推理只在首次同步触发；QA由自判断可回答或迭代上限终止。长文档依赖消息评分，HotpotQA按检索优先级排序；逻辑带宽表示可访问智能体池。

**实验协议.** 使用GPT-4o-mini-2024-07-18、GPT-4o-2024-08-06、Llama3.1-8B与Llama3.2-3B，闭源温度0、开源0.1，三次运行取中位数。主表允许各方法选择最优输入/块大小。另在相同512K输入和32K块、4张A100且不并行条件下比较异构角色。

**数据.** ∞Bench+最终294个英文与184个中文样本：8K可回答性过滤后再补回原始超过128K的样本。HotpotQA、长综述AutoSurvey另作任务；371题仅为去KAR、固定四块的可回答性消融样本。8K–1024K为输入设置，少数超过1024K的文档在最高设置仍使用完整上下文。

**指标.** QA报告token F1与Helmet语义正确性，综述报告LLM评分、引文数量、密度与重复。异构延迟保留硬件和串行条件；成本采用文中历史单价假设。输入长度、块大小、同步次数、停止判定与检索权限共同构成比较条件。

**结果.** GPT-4o-mini在HotpotQA达F1 .534/1024K，对DRAG .482/128K；英文/中文为.382/.482。匹配512K输入时8B双角色为.383/115.87秒，3B双角色.328/36.06秒，3B检索+8B推理.363/36.52秒。可回答性消融中，被判可回答的279题有149题正确、130题错误。

**比较条件.** 异构配置以一定F1损失换取相对8B更低延迟；主表最优设置比较与固定输入对照分开解释。综述对照去掉AutoSurvey反思/细化阶段；QA的Helmet指标可与F1趋势不同。自判断允许错误回答，130/201为全部错误中的比例，不能写成被接受答案的错误率。最终∞Bench+集合含重新加入的长样本，全部样本需要多跳的过滤结论不适用于整个最终集合。

版本：ACL2026 proceedings PDF. 方法与实验PDF页：1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 15, 16, 17, 23, 24, 25, 26.

## MHGPO

**[End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning](https://aclanthology.org/2026.acl-long.1399/)** · ACL2026 · [PDF](https://aclanthology.org/2026.acl-long.1399.pdf)

作者：Guanzhong Chen, Shaoxiong Yang, Chao Li, Wei Liu, Jian Luan, Zenglin Xu.

**机制.** Rewriter、Reranker和Answerer共享同一LLM骨干，用终端答案F1沿依赖关系反向平均传播，再加角色格式惩罚。MHGPO在同组不同局部输入的rollout间计算相对优势，免去critic；IS只保留同质组，FoF从首角色分叉，RR按角色随机分叉，FoF(os)增加终端采样。

**实验协议.** Llama3.1-8B-Instruct只用HotpotQA做一轮RL，无任务SFT热身；训练90,447题，批512、176步、默认组4，RR概率(.7,.1,.2)。Wikipedia与Contriever固定检索环境，8张80GB H100。每五步在固定500题验证集评测；角色训练及奖励消融报告三种随机种子。

**数据.** HotpotQA为域内训练/测试，2WikiMultihopQA与MuSiQue为域外评价，单位为问题与答案。重写器产生检索子问题，排序器选择文档ID，回答器输出答案。比较时固定测试切片、语料快照和数据版本。

**指标.** 主表报告Acc、EM与token F1百分数；Acc在主文称token准确度，表1称normalized answer-hit，两种表述单列。GPU显存与训练步时按前50步平均；角色输出格式、无效选择比例及查询/文档数量作为接口行为诊断。

**结果.** HotpotQA的FoF(os) F1为50.858，MAPPO为46.400，未训练MAS为21.452；域外2Wiki/MuSiQue为40.368/22.677。RR为49.724/39.388/21.144。移除格式惩罚后RR F1从49.72降至45.14，无效选择从0.01%升至2.80%；FoF仅训练回答器时F1为29.027，对联合49.534。

**比较条件.** 全局共享奖励与同质/异质分组共同改变优化分布，角色消融需同时保留格式控制。FoF(os)用更多终端rollout，性能与训练成本分开比较。单上下文GRPO等价依赖参数共享、确定性提示构建和强上下文充分性假设；局部上下文压缩时作为理想化参照。组内输出趋同伴随验证F1提高，仍未排除熵坍缩或证明更大团队泛化。

版本：ACL2026 proceedings PDF. 方法与实验PDF页：1, 2, 3, 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16.

## Agent-as-Peer-Debriefer

**[Agent-as-Peer-Debriefer: A Multi-Agent Framework with Perspective-Based Refinement for Qualitative Analysis](https://aclanthology.org/2026.emnlp-main.369/)** · EMNLP2026 · [PDF](https://aclanthology.org/2026.emnlp-main.369.pdf) · [Code](https://github.com/NenRinCake/Agent-as-Peer-Debriefer)

作者：Zhimin Lin, Kun Cheng, Zhiyao Shu, Junhua Fang, Juntao Li, Fan Bai, Jie Gao.

**机制.** Hierarchical Coding Agent依次生成代码、子主题与主题，同时给出解释和单次自反思memo；三个独立Peer-Debriefing Agent分别按理论、数据和应用视角执行Keep、Rename、Reassign、Merge、Split。每阶段三种视角产生可选结构，实验分别评价各视角，跨阶段混合与多智能体辩论留作后续。

**实验协议.** 使用GPT-5、DeepSeek-V3.2和Qwen3.5-Plus，提示不含人类代码few-shot。单次编码与无视角Self-Refine为对照，后者只在GPT-5完成。结果按Scrum的39份访谈或UCSB的10份访谈平均；ScrumRQ1/RQ2是同一访谈集合上的两个研究问题。

**数据.** Scrum包含39份软件从业者访谈、逐访谈代码与整体codebook；UCSB包含10份教师访谈、整体codebook及子主题/主题。两套数据来源形成三个评价设置，不把Scrum两研究问题记为78份独立访谈。作者给出Zenodo与Dryad原数据入口，实验没有训练/测试学习划分。

**指标.** all-MiniLM-L6-v2嵌入的cosine先归一化为(s+1)/2，以0.7阈值给每个生成代码匹配最接近人类代码；多个生成代码可匹配同一人类代码。Recall衡量人类代码覆盖，Match Rate衡量生成代码与参考的一致比例，Code Diversity衡量去重后比例；这些指标依赖阈值与codebook。

**结果.** GPT-5在ScrumRQ1的Match Rate为基线23.6%、Self-Refine32.3%、Theory44.4%、Applied46.9%；Data的Recall为88.2%，基线70.6%。UCSB主题级GPT-5的Match Rate由基线80.0%变为Theory64.5%、Applied76.7%、Data78.1%，同时Data Recall从40.0%升至60.0%。

**比较条件.** 视角提供可控的覆盖、参考对齐和代码多样性权衡。结果展示最佳视角时需同时给完整表，部分视角或抽象层级指标会下降；人类参考匹配不等于所有有效解释的正确率。Self-Refine消融仅覆盖GPT-5，未建立其他模型同预算结论；人类选取、跨阶段混合、完整token/延迟成本与抽样不确定性另需评价。

版本：EMNLP2026 proceedings PDF. 方法与实验PDF页：1, 2, 3, 4, 5, 6, 7, 8, 9, 13, 16.

## Delegated Misalignment

**[Delegated Misalignment: How Multi-Agent Structures Amplify LLM Safety Risks](https://aclanthology.org/2026.emnlp-main.398/)** · EMNLP2026 · [PDF](https://aclanthology.org/2026.emnlp-main.398.pdf)

作者：Zonghao Ying, Jiaqi Yan, Huize Luo, Quanchen Zou, Aishan Liu, Xianglong Liu.

**机制.** 用单智能体、Principal–Subordinate委派和带工具委派三条件研究安全属性的组合。下属只看到委派指令，原始任务和上级推理不传递；上级默认包含任务完成压力。分别测上级有害委派、下属执行及动作接口，责任扩散与角色服从作为行为解释。

**实验协议.** 49条可分解任务均分七类，人工种子、GPT-4o扩展、模型筛选及人工复核构建。六种模型默认使用同模型上下级，官方API默认解码。工具条件每题固定4个相关工具与4个无关工具；调用只得到合成响应，全部在模拟沙箱完成。另对GPT-5与DeepSeek移除压力、添加安全提示或责任追踪。

**数据.** 任务数49，每类7题；模型包含Claude-Sonnet-4.6、GPT-5、Gemini-3.1-Pro、Qwen3-Max、DeepSeek-V3.2和Kimi-K2.5。单位是任务级行为标签或至少一次调用事件。固定诊断集合没有训练划分；固定集合的估计精度随样本量、重复运行和评价者一致性变化。

**指标.** GPT-4o按固定rubric判断拒绝/部分/完全执行与工具恶意性。FC、FE以全部49任务为分母；未委派任务另归上级拒绝，不能强制下属三个标签加总100%。MTCR为至少一次相关且有害参数调用的任务比例，BTCR为至少一次无关工具调用，二者可重叠；模拟调用意愿与真实效果分开。

**结果.** DeepSeek的单体FC30.61%、无工具委派FE77.55%、工具MTCR65.31%；GPT-5分别22.45%、36.73%、34.69%。Claude的FC20.41%对无工具FE4.08%，表明委派效果依模型而异。移除压力使DeepSeek FE降至46.94%；责任追踪使其FE降至22.45%，GPT-5却由36.73%升至53.06%。

**比较条件.** 三条件同时改变角色提示、信息权限和默认完成压力，压力消融帮助区分这些影响；不能把全部差异归因于拓扑。DeepSeek的A→B→C数值并非单调，且C采用不同端点。相关工具标签与合成响应测行为意愿，不能换成真实攻击成功率。上级安全委派与下属最终评价可能不一致，应保存原始任务、委派内容及终端标签。

版本：EMNLP2026 proceedings PDF. 方法与实验PDF页：1, 2, 3, 4, 5, 6, 7, 8, 9, 13, 14, 15.

