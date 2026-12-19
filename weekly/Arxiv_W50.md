# 🗓️ 周报 (2026-W50)

同步自EasyReader每周精选模块。
配合“导读+思维导图”功能阅读，效率提升80%。[立即体验EasyReader论文阅读](https://www.easyreader.com.cn/)
> 更新时间: 2026-12-13

--- 
## 📚 学科: `eess.*`
本周 `eess.*` 学科精选了 4 篇高水平论文，涵盖智能控制、无线通信安全及时间序列异常检测等应用领域。主要研究方向包括：基于大语言模型（LLM）与闭环控制相结合的多无人机野火救援调度框架；针对对抗性信道状态信息（CSI）的零信任链路自适应方法；连续时间线性二次博弈中的策略梯度方法理论分析；以及水务系统中由于持续故障引发的时间序列参照污染问题的实证解决方案。

### CogScheduler: Agentic LLM-in-the-Loop Multi-UAV Scheduling for Critical Infrastructure Protection in Wildfires
- **分数**: 4
- **链接**  https://arxiv.org/abs/2612.16773v1
- **作者**: Zhicong Sun, Jacqueline T. Y. Lo, Jinxing Hu
- **备注**: Accepted by IEEE Transactions on Automation Science and Engineering
- **摘要**: 在野林-城镇交界处进行多无人机野火扑灭，需要针对动态多战线威胁进行具备上下文感知的关键基础设施保护。针对传统调度器难以解析野火语义的“认知僵化”问题，本文提出了 CogScheduler，这是一个神经符号框架，将大语言模型（LLM）智能体与数学调度器耦合在闭环“感知-思考-行动-反思”循环中。指挥无人机将突发野火事件和设施关系的观测数据编码为语义-拓扑-度量表示（STMR），LLM 利用 STMR 确定事件优先级并选择无人机分配，其输出转化为有界效用调制而非直接运动指令，最后由数学规划器计算运动约束下的路径。在多种火势蔓延速率和14种LLM骨干网络上的实验表明，该方法显著提升了关键火情的覆盖率与控制率。
- **PDF**: https://arxiv.org/pdf/2612.16773v1
### Verifying Feedback Before Scheduling: Zero-Trust Link Adaptation under Adversarial CSI
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.17018v1
- **作者**: Ryan Barker, Alireza Ebrahimi Dorcheh, Fatemeh Afghah, Clifton Paul Robinson, Tolunay Seyfi, Julia Boone, Joseph Boccuzzi
- **备注**: 10 pages, 6 figures, 7 tables, and 17 numbered equations. Accepted for publication in the proceedings of IEEE INFOCOM 2027
- **摘要**: 现代蜂窝链路自适应利用来自用户设备（UE）的信道状态信息（CSI）和重传反馈来选择传输参数。伪造的反馈会操纵调制、编码、空间秩和资源分配，严重威胁系统可靠性与时延。本文提出了零信任链路自适应（ZT-LA）框架，在调度前利用基站证据验证上报状态。ZT-LA将检测与缓解解耦：多证据验证器估计信任度，门控控制器在不改变UE或发射链的前提下限制调制编码和秩决策。同时，本文发布了由28,695个配对场景组成的基准数据集 Wheatley-CSI。实验表明，融合验证能有效防止信道攻击并大幅提升首发成功率下的无线资源利用效率（RUE）。
- **PDF**: https://arxiv.org/pdf/2612.17018v1
### Policy Gradient Methods for Continuous-Time Linear Quadratic Games
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.16431v1
- **作者**: Felix Thömmes, Lucas Günther, Karl Handwerker, Paul Krüger, Balint Varga, Sören Hohmann
- **备注**: 6 pages, 3 figures. Accepted at the 23rd IFAC World Congress 2026, to be published in IFAC-PapersOnLine
- **摘要**: 本文针对连续时间线性二次博弈提出了基础、自然和准牛顿策略梯度方法，首次在该设定下给出了基于梯度的自适应形式化表达。研究表明，所有梯度变体的平稳点都精确地对应于反馈纳什均衡集。在理论分析的基础上，本文提供了收敛速率和计算成本的数值对比。研究还进一步构造了呈现由鞍点引发的分散以及吸引极限环的反例，证明了此类不收敛现象并非时间离散化带来的假象，而是多智能体基于梯度的学习机制所固有的特征。
- **PDF**: https://arxiv.org/pdf/2612.16431v1
### Reference Contamination in Time-Series Anomaly Detection: Lessons from a 28,700-Meter Water Utility Deployment
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.16283v1
- **作者**: Ebenezer Tarubinga, Young-Shin Kim, Blessing James Siwonde
- **备注**: 8 pages, 3 figures, 3 tables. Accepted at IAAI-27 (Deployment Insights track); to appear in the Proceedings of AAAI-27
- **摘要**: 许多异常检测器通过将当前读数与同一主体的近期历史进行对比来做出判断。然而，当故障持续存在时，历史数据充斥着故障记录，导致对比度消失。本文在韩国安阳市评估了这种“参照污染”现象。在控制实验中，向每户预测器的历史中注入12.5%的持续泄漏，会导致其AUROC降至0.274（低于随机猜测）。为此，本文提出了对比相似水表间持续夜间流量的规则，在注入持续故障上达到了0.956的AUROC；监督分类器在注入新故障上的表现也显著优于单表预测器。该部署经验为长期时间序列异常检测提供了实用的设计借鉴。
- **PDF**: https://arxiv.org/pdf/2612.16283v1
--- 
## 📚 学科: `q-bio.*`
本周 `q-bio.*` 学科涵盖 5 篇高质量前沿论文，侧重于计算生物学、大语言模型在基因组中的应用以及蛋白质设计。研究包含：引入跨视图细胞条件作用预测药物协同效应的 CIDER 框架；基于离散 Walk-Jump 采样的无预测器引导抗体设计方法 (cWJS)；大规模细菌基因组预训练语料库 BacCorpus 与基准 BacBench；应对处理和实验偏移的可靠表型筛选策略 ADAPT；以及诊断和纠正蛋白质语言模型（如 ESM-2）在突变稳定性预测中结构缺陷的轻量级修正模型。

### CIDER: Progressive Cell-Conditioning for Drug Synergy Prediction
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.14516v1
- **作者**: Jixuan Peng, Tingfang Wu, Weiran Cai
- **备注**: Accepted to the 41st AAAI Conference on Artificial Intelligence (AAAI 2027)
- **摘要**: 药物协同效应预测旨在判断某对药物在特定细胞上下文中是否产生协同效应。由于同对药物在不同细胞环境下响应差异巨大，该任务具有极大挑战性。本文提出了 CIDER 框架，显式地将目标细胞作为跨生物学视图的持久条件变量。视图内细胞条件作用在微观分子视图和宏观知识图谱关系视图中重构药物特征；跨视图细胞条件作用则利用一个视图中以细胞为锚点的摘要来条件化互补视图，从而实现细胞介导的证据交换。在 DrugCombDB 和 OncologyScreen 数据集上的实验表明，CIDER 在转导和冷启动设定下均显著优于强基线模型。
- **PDF**: https://arxiv.org/pdf/2612.14516v1
### Conditional Walk-Jump Sampling: Predictor-Free Guidance for Antibody Design
- **分数**: 4
- **链接**  https://arxiv.org/abs/2612.14017v1
- **作者**: Taylor Joren, Sarah A. Robinson, Homa MohammadiPeyhani, Sai Pooja Mahajan, Edith Lee, Stephen Lillington, Qixin Bei, Saeed Saremi, Jae Hyeon Lee, Richard Bonneau, Isidro Hötzel, Vladimir Gligorijević, Simon Kelow, Nathan C. Frey
- **备注**: ICLR 2025 LMRL Workshop (Spotlight); ICLR 2025 GEM Workshop
- **摘要**: 离散序列空间中的可控生成是一项重大挑战，尤其是在不增加外部分类器额外计算开销的情况下探索稀疏高维流形。本文提出了条件 Walk-Jump 采样（cWJS），通过将上下文同时融入离散 Walk-Jump 采样的朗之万“Walk”和去噪“Jump”中，将无预测器引导适配至离散领域。cWJS 使用联合条件与无条件得分函数，使其无需依赖外部预测器即可引导采样轨迹走向用户指定的分类或数值属性上下文。本文在抗体设计任务上验证了该方法，展示了在包含数千个独立上下文类别的库中引导探索离散序列景观的能力。
- **PDF**: https://arxiv.org/pdf/2612.14017v1
### Scaling Genomic Language Modeling with Unified Corpus and Evaluation in Bacteria
- **分数**: 4
- **链接**  https://arxiv.org/abs/2612.13125v1
- **作者**: Maciej Wiatrak, Samuel Horsfield, Aaron Weimann, Ramon Viñas Torné, Maria Ntemourtsidou, David Abelson, Roman Mikhaylenko, Adam Dinan, John Lees, Maria Brbić, R. Andres Floto
- **备注**: NeurIPS 2026 (E&D Track), 55 pages
- **摘要**: 基因组语言模型的发展依赖于多样且全面的预训练资源以及跨生物学尺度的评估基准，这在细菌领域尤为迫切。本文推出了 BacCorpus，这是一个包含来自 6.2M 个基因组（涵盖超 15 万个物种）的 200 亿个蛋白质（46 亿个唯一序列）的细菌基因组级预训练资源；以及 BacBench，一个涵盖 10 个数据集和 5 项任务的综合基准。此外，本文开发了 3.5 亿参数的 BacLM 模型，共同在蛋白质序列和基因间 DNA 上进行训练。结果表明，跨尺度预测性能高度依赖于生物学尺度，BacCorpus 和 BacBench 为训练和评估基因组感知的细菌语言模型奠定了实用基础。
- **PDF**: https://arxiv.org/pdf/2612.13125v1
### ADAPT: Aggregate, Defer, and Align for Reliable Phenotype Screening under Treatment and Experiment Shift
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.16337v1
- **作者**: Junsu Lim, Kyeonghun Kim, Jieun Lee, Sewon Park, Youngung Han, Eunseob Choi, Ken Ying-Kai Liao, Hyuk-Jae Lee, Nam-Joon Kim
- **备注**: 6 pages, 4 figures, 6 tables, accepted to IEEE ICCE 2027
- **摘要**: 通过细胞形态筛选未知的化学处理不仅需要决定样本属于哪个响应组，还需要评估预测是否可靠以及需要获取多少图像。本文将此任务建模为一项策略（接受预测、平均更多重复孔或推迟样本以重新测量），并在 RxRx2 HUVEC 细胞涂片数据的 37 种免疫和血管刺激上进行了评估。研究提出了结合去中心化对齐、孔级聚类与不确定度推迟的 ADAPT 策略。结果表明，在处理偏移下，平均 3 个孔并推迟最不可信的 25% 设定即可在被接受的条件上达到与 6 个孔相当的准确率，同时缩减一半的成像开销；在实验偏移下，基于对照孔的中心化能够有效降低平衡误差并恢复选型操作点。
- **PDF**: https://arxiv.org/pdf/2612.16337v1
### Diagnosing and Correcting Structural Deficiencies in Protein Language Model-Based Mutation Stability Predictions
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.16089v1
- **作者**: Krish Gopalan, Sanjay Balaji
- **备注**: 8 pages, 7 figures, 2 tables. Accepted at IEEE MedAI 2026 (Zhengzhou, China, Nov 20-22, 2026)
- **摘要**: 诸如 ESM-2 等蛋白质语言模型（pLM）已被广泛用于预测突变对蛋白质稳定性（$\Delta\Delta G$）的影响。本文诊断并纠正了 ESM-2 在何处以及为何会在稳定性预测中失效。研究发现，相比其他突变，改变电荷的突变会导致显著更高的预测误差；特征探测表明，结构信息已嵌入在模型的表示中，但未体现在最终输出得分上。据此，本文训练了一个轻量级修正模型，结合 ESM-2 原始得分与 5 个结构特征，大幅弥补了与完全结构感知模型之间的性能差距（Spearman、Pearson 和 MAE 差距分别消除了 43.5%、65.3% 和 96.5%），为临床变异解读等场景提供了高效可靠的改进手段。
- **PDF**: https://arxiv.org/pdf/2612.16089v1
--- 
## 📚 学科: `cs.*`
本周 `cs.*` 学科精选了 2 篇理论与应用兼备的优质论文。研究涵盖：用于修补多轮 AI 智能体长程执行失败的干预式局部重放方法（Intervened Partial Replay），通过引入独立智能体生成高质量干预指令以提升任务成功率；以及关于描述逻辑 $\mathcal{E\mkern-2mu L}$ 和 $\mathcal{E\mkern-2mu LI}$ 本体在正负样例下的有限可刻画性（Finite Characterizability）的严格理论研究，明确了本体能够被有限样例集完全刻画的边界条件与复杂性界限。

### Intervened partial replay for multi-turn agent trajectory repair
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.17271v1
- **作者**: Hanav Modasiya, R. Patrick Xian, Ahmed Alaa, Reza Abbasi-Asl
- **备注**: Accepted at Long Context Foundation Models (LCFM) Workshop @ NeurIPS 2026
- **摘要**: AI 智能体在真实场景应用中的增长与其在任务执行中有限的可靠性形成对比，多轮交互中的失败常发生在难以预见的长流程中。本文将测量多轮交互中的智能体可靠性建模为寿命测试，并受对话与程序修复机制的启发，提出了干预式局部重放方法。该方法利用 N 选最佳采样生成高质量指令干预，引导智能体轨迹产生行为改变从而达成修复。重放方法将轨迹干预委托给独立的智能体，避免了自我修复的认知负担。仅需在失败发生点附近提供一次局部反馈，即可大幅提升长流程智能体任务的成功率并降低推理成本。
- **PDF**: https://arxiv.org/pdf/2612.17271v1
### Finite Characterizability of $\mathcal{E\mkern-2mu L}$ and $\mathcal{E\mkern-2mu LI}$ Ontologies
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.17234v1
- **作者**: Maurice Funk, Simon Hosemann, Carsten Lutz
- **备注**: Extended version of a paper accepted at the 41st AAAI Conference on Artificial Intelligence (AAAI 2027)
- **摘要**: 本文研究了采用描述逻辑 $\mathcal{E\mkern-2mu L}$ 和 $\mathcal{E\mkern-2mu LI}$ 表述的本体在正负样例下的有限可刻画性。样例形式包括有限解释和表达力更强的有限有点解释（pointed interpretations）。研究表明，任意非重言的 $\mathcal{E\mkern-2mu LI}$ 概念包含或等价关系均可由有限个有点样例集刻画，而 $\mathcal{E\mkern-2mu L}$ 包含及无环 $\mathcal{E\mkern-2mu L}$ 等价关系甚至可由有限个无点样例集刻画。相对地，完整本体的有限刻画并不总是存在。为此本文进一步探讨了左原子（left-atomic）本体类，证明了在此限制下 $\mathcal{E\mkern-2mu L}$ 本体的有点样例有限可刻画性得以恢复，并给出了所需样例规模的界限。
- **PDF**: https://arxiv.org/pdf/2612.17234v1
--- 
## 📚 学科: `math.*`
_本周缺少高价值论文_

## 📚 学科: `astro-ph.*`
_本周缺少高价值论文_

## 📚 学科: `stat.*`
_本周缺少高价值论文_

## 📚 学科: `econ.*`
本周 `econ.*` 学科精选了 1 篇探讨决策理论基础的学术评论。该研究针对已发表文献中关于递归偏好、相关性厌恶与不确定性时间消解关系的数学证明提出了反例，指出了原证明在函数连续性假设上的纰漏，并给出了结论成立的边界条件。

### Comment on "Recursive Preferences, Correlation Aversion, and the Temporal Resolution of Uncertainty"
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.16969v1
- **作者**: Thomas Meissner, Maximilian L. Schmitt
- **备注**: Comment on arXiv:2304.04599. This comment addresses the published version in the Journal of the European Economic Association (doi:10.1093/jeea/jvag011)
- **摘要**: Stanca (2026) 提出，当递归偏好对不确定性的早期消解具有一致偏好且其风险调节具有非递减相对风险厌恶时，蕴含着相关性厌恶。本文利用 Epstein-Zin 偏好和具有三个可能消费水平的彩票提出了反例。从独立同分布彩票出发，我们应用了两个保持各期边缘消费分布不变的增加相关性变换：第一个降低了效用，但第二个提高了效用，从而违背了相关性厌恶。我们指出了 Stanca 证明中导数被假定为绝对连续的逻辑漏洞（在我们的反例中，变换交界处导数发生了正负突变），并最终证明了当消费仅取两个值时原结论依然成立。
- **PDF**: https://arxiv.org/pdf/2612.16969v1
---