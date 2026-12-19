# 🗓️ 周报 (2026-W48)

同步自EasyReader每周精选模块。
配合“导读+思维导图”功能阅读，效率提升80%。[立即体验EasyReader论文阅读](https://www.easyreader.com.cn/)
> 更新时间: 2026-11-29

--- 
## 📚 学科: `eess.*`
**学科总结**：本期 EESS 学科涵盖神经网络控制系统的部署时安全修复、高空气球载荷的方向控制与动量管理、集成感知与通信中的 Huffman 序列距离特性，以及基于深度学习的音乐相似度评估与实时节拍追踪。展示了控制理论、信号处理与音频人工智能处理的交叉应用与最新进展。

### Ensuring Deployment-Time Safety of Neural Network Controlled Systems via Localized Certificate Repair
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.33813v1
- **作者**: Xiaoyang Lv, Peixin Wang, Jianhao Bai, Bai Xue, Min Zhang, Luke Ong
- **备注**: Accepted by NeurIPS 2026
- **摘要**: 障碍证书（Barrier certificates）通过确保系统轨迹随时间避开不安全区域，为神经网络控制系统提供了正式的安全保障。然而，部署后未曾预见的障碍物或约束条件的变化可能会引入新的不安全区域，使原始证书失效并可能导致不安全行为。我们针对这种场景提出了自适应分段障碍证书，在保持未变化区域原始证书和策略的同时，对新出现的局部不安全区域实施针对性更新。其核心问题在于如何在系统运行期间高效执行此类更新而无需从头重新训练。我们的核心思想是将部署时的自适应过程建模为局部证书修复问题，并将其化简为一个优化任务，利用已学到的先前障碍证书的结构，实现快速更新而无需全局重训。我们进一步设计了一个分阶段修复框架，逐步从局部修复过渡到联合策略-证书更新，并在必要时进行局部重训。在包含5个新障碍物的4个基准测试上的实验结果表明，我们的方法在所有情况下均取得成功，平均在数十秒内完成，而从头重训在大多数情况下宣告失败。在重训成功的实例中，我们的方法平均快17.3倍，且相对于原始策略仅产生16.2%的性能衰减。
- **PDF**: https://arxiv.org/pdf/2611.33813v1

### Azimuth Pointing and Momentum Management for a Lightweight High-Altitude Balloon Payload
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34817v1
- **作者**: Yorgo Abou Haidar, James Richard Forbes, Andrew Higgins, Benedetto D'Agnillo, Justin Albert
- **备注**: Accepted to the 2027 IEEE Aerospace Conference
- **摘要**: ALTAIR（用于地面望远镜大气干涉减少的大气激光器）项目通过在高空气球上搭载积分球作为人工似星体校准源，为地面望远镜提供光度校准。由于积分球出射口的角光强分布近似为朗伯分布，载荷必须将其方位角保持在望远镜视线的 $\pm8^\circ$ 范围内。该条件将相对于出射口法线方向的光强分数差异限制在 1% 以下，且每次须维持至少 30 秒。本文提出了一种结合无源稳定、板载姿态确定以及利用动量轮进行有源方位角控制的指向架构，并通过悬挂枢轴处的第二个电机实现主动解饱和。碳纤维惯性杆显著降低了偏轴摆动运动，使得方位角控制可以独立处理。姿态通过板载融合角速度计、加速度计、磁力计和双天线 GNSS 载波相位测量来确定。利用基于飞行数据生成的包含电机动力学与限制、传感器噪声及风扰动的高保真载荷仿真来确定执行机构尺寸并调校控制回路。载荷电子设备、飞行软件、电源管理、控制及实时地面遥测系统均由内部自主开发。系统通过地面测试、仿真和两次实际飞行进行了评估。仅使用动量轮时，在上升段记录到了 53 个保持在目标方位角 $\pm8^\circ$ 范围内的 30 秒指向区间，均方根误差（RMSE）为 $3.7^\circ$，最长无中断窗口持续 7 分 55 秒（指向 RMSE 为 $5^\circ$）。仿真结果表明，引入枢轴电机进行动量管理可带来显著的性能提升。
- **PDF**: https://arxiv.org/pdf/2611.34817v1

### On the Distance Properties of Huffman Sequences
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34807v1
- **作者**: Parker Huggins, Alphan Sahin, Elza Erkip
- **备注**: This work has been accepted to IEEE Signal Processing Letters
- **摘要**: 在这篇快报中，我们研究了具有相同非周期自相关函数的序列之间的成对距离。首先，我们表明成对距离由对谱因子之间的相对零点翻转进行编码的三元符号模式决定。其次，对于 Huffman 序列，我们证明了零点的二面体对称性保持成对距离不变，并进一步导出了最小距离的下界。本文的研究成果为设计具有固定自相关特性的码字提供了起点，这些码字在通感一体化（ISAC）领域具有重要应用价值。
- **PDF**: https://arxiv.org/pdf/2611.34807v1

### Music Similarity Estimation from Jukebox Embeddings
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34346v1
- **作者**: Johannes Grafinger, Gerhard Widmer, Jan Schlüter
- **备注**: Accepted at the 23rd Sound and Music Computing Conference (SMC), 2026
- **摘要**: 基于内容的音乐相似度评估旨在提供一种忽略任何相关元数据的音乐音频录音之间的相似度度量。这在缺乏用户交互数据的冷启动音乐推荐等场景中具有潜在应用价值。在本文中，我们提出了 JukeSim，这是一种基于生成式音乐模型 Jukebox 生成的嵌入（embeddings）来评估音乐相似度的全新方法。在多个数据集上的评估中，我们发现 JukeSim 的表现与现有的基于学习的方法相当，且两者均优于最出色的手工设计方法（此前从未将手工方法与近期工作进行过对比）。尽管 JukeSim 所需的计算量高于其他度量方式，但我们证实了利用生成式嵌入完成该任务的可行性，并鼓励开展进一步深入研究。
- **PDF**: https://arxiv.org/pdf/2611.34346v1

### Beat This! Live - Online Beat and Downbeat Tracking by Predicting the Future
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34277v1
- **作者**: Bánk Juhász, Gerhard Widmer, Jan Schlüter
- **备注**: Accepted at the 27th International Society for Music Information Retrieval Conference (ISMIR), 2026
- **摘要**: 节拍和强拍追踪近年来通过深度学习方法取得了多项改进，但大多数方法都针对离线设置，阻碍了它们在实时场景中的应用。我们将近期的离线节拍追踪模型 Beat This 进行改造，使其适应在线、低延迟运行，并提出了 Beat This! Live——一种专为实时节拍和强拍追踪设计的因果变体。我们展示了获取适用于流式推理的因果系统所需的架构修改，并测量了它们对准确性的影响。通过使用时间偏移标签训练模型，它能产生略早于当前帧的预测，这不仅降低了延迟，还实现了更有效的峰值提取。在 GTZAN 数据集上的评估表明，与当前最新的在线节拍追踪模型 BeatNet+ 相比，该方法的节拍 F1-score 从 80.6 提升至 86.7，强拍 F1-score 从 56.5 提升至 74.1。
- **PDF**: https://arxiv.org/pdf/2611.34277v1

--- 
## 📚 学科: `q-bio.*`
**学科总结**：本期 Q-Bio 学科聚焦于 AI 在生物医药与计算神经科学中的前沿应用。研究探讨了利用时间知识图谱评估大模型在药物靶点预测中的真实泛化能力、单细胞转录组数据的细胞类型特异性表达预测上限、脑区对齐得分的噪声天花板估计，以及基于密度估计与贝塞尔流形的多任务模型融合与单细胞表征学习。

### Did the Model Forecast It, or Already Know It? Evaluating Large Language Models for Novel Drug-Target Prioritisation with a Temporal Knowledge-Graph Oracle
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.34247v1
- **作者**: Pui Chung Siu, Yuan Liang, Claudia Cabrera, Mani Mudaliar, Arkaitz Zubiaga
- **备注**: 14 pages, 7 figures, 5 tables. Accepted at the NeurIPS 2026 Workshop on AI for Drug Discovery: Bridging the Translation Gap (AI4DD). Code and data: https://github.com/jackysiupuichung/forecast-or-know
- **摘要**: AI 系统正越来越多地协助决策哪些药物靶点能够进入昂贵的临床试验。我们将每个“靶点-疾病”假设重构为一个带有日期标记的事件，即该组合的首次临床试验。这使我们能够测试语言模型是在预测训练截止日期之后发生的事件，还是仅仅在记忆之前的事件。我们重构了从 2020 年到最新版本每年年末的带有日期标记的生物医学知识图谱。随后，我们在有无该图谱辅助的情况下，测试了 6 个开源语言模型，预测哪些靶点将在下一年进入某种疾病的首次临床试验。在没有检索增强的情况下，模型在训练截止期后的排序表现仅与“试验历史”（即各靶点在同一治疗领域过去的试验计数）相当。决策日期之前的证据不论在模型训练截止期前后，带来的收益都很微小。最新的图谱使 6 个模型中的 5 个明显超越了基线，但图谱路径中通常包含了答案本身：即决策日期之后该组合自身的试验记录。因此，靶点优先级评估应当对特征和标签均赋予明确时间戳，确保使用决策前的证据与决策后的结果。
- **PDF**: https://arxiv.org/pdf/2611.34247v1

### Cell-Type-Specific Expression Is Hard to Predict from Bulk, but It Is Still Useful
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.34166v1
- **作者**: Gadi Naveh, Amit Miller, Gal Keinan
- **备注**: Accepted at the NeurIPS 2026 Workshop on AI for Drug Discovery (AI4DD). 5 pages main text, 28 pages total
- **摘要**: 利用单细胞信息的反卷积技术可为临床组织块（bulk）RNA 队列提供细胞类型解析的特征。现有大多数方法侧重于预测 $K$ 个组成细胞类型（CT）的比例 $\pi_k$。较少有方法去预测细胞类型特异性表达（CTSE）$\mu_{kg}$（即基因 $g$ 在细胞类型 $k$ 中的表达），尽管 CTSE 能够捕捉细胞比例所遗漏的细胞状态，但近期基准测试发现其预测难度要大得多。我们通过闭形式准确率界限解释了这一差距。对于 CTSE，我们推导了单基因线性估计器的 $R^2$ 上限。对于细胞比例，跨基因汇总证据的最佳线性估计器具有闭形式的 $R^2$，且可计算的下界预测了哪些细胞类型是可学习的。我们研究了 106 个经生物学精选且后验证明具有更高可学习性得分的（细胞类型, 基因）对的定向反卷积。在非小细胞肺癌的总生存期分析中，估计难度并不能预测这些靶点的预后价值。然而，建立在反卷积特征（主要是 CTSE）上的稀疏生存模型在预测生存期方面与直接在组织块基因上建立的稀疏模型表现相当，同时能够将信号归因于特定的细胞类型。一些反卷积后的 CTSE 特征揭示了在相应组织块基因中未观察到的预后信号。
- **PDF**: https://arxiv.org/pdf/2611.34166v1

### Accuracy of Noise Ceiling Estimators for Brain Scores
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.32792v1
- **作者**: Aude Maier, Lucas Gruaz, Martin Schrimpf, Johanni Brea
- **备注**: Accepted at NeurIPS 2026. 35 pages, 3 figures, 4 tables
- **摘要**: 现代机器学习模型的内部激活与真实大脑中记录的活动展现出惊人的一致性。在过去五年中，编码模型与大脑活动之间的对齐度（通常称为“大脑得分”，brain scores）持续上升。由于大脑记录存在噪声，任何模型所能达到的大脑得分均存在一个理论上限。这一上限被称为“噪声天花板”（noise ceiling），其重要性体现在两方面：它决定了模型性能是否还有提升空间，并使得跨基准的大脑得分比较具有实际意义。虽然该领域开发了多种估计噪声天花板的方法，但现有估计器的统计特性仍缺乏深入理解，导致在哪些实验设置下能提供可靠估计尚不明确。在本文中，我们提出了一个针对大脑记录的统一数学框架，导出了四种常用噪声天花板估计器的闭形式表达式，并给出了每种估计器行为的理论预测。我们通过仿真验证了理论预测，并与现有 fMRI 和 EEG 数据集中的噪声天花板估计进行了对比。研究发现现有方法在不同设置下会低估真实的噪声天花板。最后，我们给出了针对不同实验场景的最佳实践建议。
- **PDF**: https://arxiv.org/pdf/2611.32792v1

### LeCellModel: Interpretable Density Estimation over the Gene Expression Manifold
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.30555v1
- **作者**: Gil Karin, Artemii Bakulin, Nir Yosef
- **备注**: Accepted at NeurIPS 2026. 23 pages
- **摘要**: 单细胞 RNA-seq 的表征学习历来主要根据表征所捕捉到的身份（细胞类型、谱系、扰动）来评估，而非评估其对基因表达流形上细胞状态分布的拟合忠实度。结果导致密度估计、罕见状态检测、扰动打分和基因级归因等任务被作为独立的模型强行附加在冻结的嵌入之上，脱离了数据的几何结构。我们主张将细胞状态分布的建模作为核心目标，而表征质量自然随之提升。基于 SIGReg 损失能够强制获得理论最优各向同性高斯隐变量的 LeJEPA 理论，我们推出了 LeCellModel。该模型将高斯隐空间下编码器雅可比对数体积（JEPA-SCORE）解读为相对典型性得分（typicality score）。在多个数据集上，LeCellModel 在表征质量的 scIB 基准测试中超越了现有成熟方法。此外，我们证明 LeCellModel 能够将 JEPA-SCORE 作为典型性度量来检测罕见表达状态；在一组受控的细胞因子实验中，它成功识别出了极低比例的被刺激细胞，并追踪了通路响应的强度。我们还引入了典型性得分的基因级可解释性——据我们所知，这是首个在特征空间分析 JEPA-SCORE 的方法。利用这一框架，LeCellModel 在无需监督标记的情况下，直接从所学嵌入的几何结构中复现了前纤维化巨噬细胞程序与特发性肺纤维化的已知关联，并发现了此前仅在肿瘤环境中被描述过的 CD177+ 激活型调节性 T 细胞亚群。
- **PDF**: https://arxiv.org/pdf/2611.30955v1

### The Marauder's Map: Bézier Manifolds Reveal Hidden Surfaces for Model Merging and Ensembling
- **分数**: 4
- **链接**  https://arxiv.org/abs/2611.33353v1
- **作者**: Abhiram Iyer, Mark T. Harnett, Sarthak Chandra
- **备注**: 26 pages, 17 figures, NeurIPS 2026
- **摘要**: 神经回路以比深度网络更具鲁棒性而闻名，这通常通过退化性（degeneracy）来解释——即结构迥异的配置可以支持相同的功用。然而，真实生物系统展现出一种更为灵活的退化形式：专家回路能够通过局部调整持续适应新能力，同时保留原有功能。深度学习通过“模式连接性”（mode connectivity）研究退化性，即通过低损失曲线、曲面或体积连接同一任务的网络。然而，该领域缺乏灵活退化性的对应物。定义此类对应物需要探索：由独立初始化且在不同任务上训练的多个模型，能否由一个多任务解的高维区域连接起来？我们提出了 $\textit{Nimbus}$，它通过学习一个连接 $N$ 个专家模型的高维贝塞尔（Bézier）流形，超越了一维路径和二维曲面的模式连接工作。朴素参数化将随 $N$ 呈组合式增长，但 $\textit{Nimbus}$ 仅需学习 3 阶交互修正，表明连接流形具有惊人的低复杂度，同时支持多任务能力。生成的流形形成了一幅可导航的“活点地图”（Marauder's Map），通过胜任解的共享几何结构连接各个专家模型。在视觉和语言领域训练的 $\textit{Nimbus}$ 生成了在功能和局部权重上均平坦的流形：从流形中采样的集成模型在输入和权重扰动下的性能衰减比基线更为平缓，在 NLL 损失和校准误差方面提升最为显著。$\textit{Nimbus}$ 为灵活退化性提供了深度学习层面的解释，将模型连接性从远距离解之间的低维路径重构为邻近解的高维体积。
- **PDF**: https://arxiv.org/pdf/2611.33353v1

--- 
## 📚 学科: `cs.*`
**学科总结**：本期 CS 学科聚焦于计算机视觉与大语言模型的鲁棒性与推理能力优化。内容涵盖评估与缓解视觉模型对上下文共现的过度依赖（典型性偏见）、通过挖掘多样化推理路径提升大模型解决复杂数学问题的能力、电信领域大语言模型的安全与隐私综述，以及退化感知的统一文档图像修复网络。

### Stranger Things: When Objects Appear Without Their Typical Neighbors
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.34881v1
- **作者**: Siddhartha Gairola, Jiahao Xie, Anna Kukleva, Francesco Locatello, Bernt Schiele
- **备注**: This paper was accepted to the 40th Conference on Neural Information Processing Systems (NeurIPS 2026). Track on Evaluations and Datasets. Dataset: huggingface.co/datasets/sidgairo18/strange-bench
- **摘要**: 视觉上下文是目标识别的重要线索：场景暗示了物体可能出现的内容、位置和尺度。然而，当模型过度依赖上下文，基于物体的常见邻居而非物体本身的视觉特征进行预测时，就会产生失效模式，我们称之为“典型性偏见”（typicality bias）。尽管在前 Transformer 时代已被广泛研究，但人们常假设架构和尺度的改进会自动解决该问题，导致现代视觉技术栈中缺乏系统性的诊断。我们提供了这样一个诊断框架。我们通过对物体对的归一化点对互信息（NPMI）来度量典型性偏见，并推出了 STRANGE-Bench 基准：一个包含从典型到从不共现物体对的 17 个子层级的逼真、布局受控的评估基准。在跨越 5 个模型家族和 3 个识别任务的测试中，偏见普遍存在：当物体脱离其典型环境出现时，存在 5-11 个百分点的性能缺口，且该缺口并未随模型规模扩大而稳步缩小。为了缓解这一偏见，我们转向数据增强：现有的数据增强旨在增加视觉多样性，而非打破共现快捷路径。我们提出了锚点非典型性采样（AAS），这是一种基于粘贴增强的简单采样规则，利用 NPMI 信号倾斜训练时的共现分布朝向非典型伙伴。AAS 在保持整体性能的同时，将自然图像 COCO 划分上的典型性缺口缩小了高达 1.6 个百分点，在合成 STRANGE-Bench 上缩小了高达 23.0 个百分点。
- **PDF**: https://arxiv.org/pdf/2611.34881v1

### Diverse Alternative Reasoning Traces for Hard Math Problems
- **分数**: 4
- **链接**  https://arxiv.org/abs/2611.34928v1
- **作者**: Lukas Aichberger, Adam Golinski, Arno Blaas, Arwen Bradley, Jacob Springer, Mehrdad Farajtabar, Michael Kirchhof, Sinead Williamson
- **备注**: NeurIPS 2026 (Workshops)
- **摘要**: 对大语言模型（LLMs）进行数学推理后训练通常依赖于最终答案通过验证器检验的接受轨迹（traces）。然而，对于困难的数学问题，此类轨迹在独立蒙特卡洛（MC）采样下可能极其罕见。为了解决这一问题，我们提出了多样化替代推理轨迹（DART），这是一种轨迹挖掘方法：它从被拒绝的轨迹出发，将其拆解为推理步骤，并按位置加权不确定性进行排序；随后借助参考答案指导和元思考（meta-thought），为高排序步骤定向生成截然不同的替代候选步骤，进而补全生成新轨迹。在贪婪解码未解的 DeepMath-103K 问题上，在生成相同数量轨迹的前提下，DART 比 MC 采样多解决约 37% 的问题。每个被解决问题的估计生成成本几乎相同，而每个被接受轨迹的成本降低了 30%。在 DART 挖掘的轨迹上对 Llama-3.1-8B-Instruct 进行后训练，在跨越 MATH-500 和 AIME 基准的 6 项评估中，有 5 项取得了最高点估计。这些结果表明，通过 DART 重新审视被拒绝的轨迹可以扩大问题覆盖范围，并提供有效的后训练数据。
- **PDF**: https://arxiv.org/pdf/2611.34928v1

### A Survey of Security, Privacy, and Ethics of Large Language Models in Telecom
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34868v1
- **作者**: Joy Bose, Srinivas Adyapak
- **备注**: 5 pages, 1 figure, published in COMSNETS 2025 conference
- **摘要**: 大语言模型（LLMs）正日益融入电信领域，用于客户服务、网络分析和运营支持。虽然 LLMs 带来了效率与创新，但由于电信数据具有独特的敏感性和纵向（长期记录）特性，其部署引发了严峻的隐私、安全和伦理挑战。本文针对电信背景下 LLM 的风险与防护措施进行了综述。我们的调查引入了一个特定于电信领域的分类体系，将隐私、安全和伦理与具体应用场景相连，并概述了纵向数据隐私、跨国合规性以及可扩展安全护栏等开放性研究挑战。
- **PDF**: https://arxiv.org/pdf/2611.34868v1

### DocDUR-Net: Degradation-Aware Unified Document Image Restoration
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34860v1
- **作者**: Haowei Xu, Peirong Zhang, Xuhan Zheng, Lianwen Jin
- **备注**: Accepted to ICIG 2026
- **摘要**: 拍摄得到的文档图像常因不可控的成像条件面临多种退化问题，降低了可读性并模糊了细微的文本结构。针对单一退化的修复方法通常仅针对特定退化类型训练和部署，因此在修复前需要手动选择模型。统一修复模型虽然共享网络减轻了维护多个网络的负担，但代表性的统一文档图像修复方法仍依赖于外部任务选择，限制了文档图像的自动化修复。我们提出了 DocDUR-Net，一种退化感知的统一修复网络，可以直接从输入图像中提取修复指导信息。它引入了退化感知模块（DPM）来提取退化表征并预测退化权重，以及退化先验指导的自适应特征融合（DP-AFF）来结合可学习的退化先验与从输入中提取的退化特征。生成的指导信息注入共享修复骨干网中，无需外部任务选择即可实现自适应修复。DocDUR-Net 亦支持带显式任务选择的手动模式。在文档图像修复基准上的实验表明，DocDUR-Net 在统一方法中取得了最佳的平均 PSNR（29.405 dB）和 SSIM（0.960），同时保持了与单任务退化方法相当的竞争力。
- **PDF**: https://arxiv.org/pdf/2611.34860v1

--- 
## 📚 学科: `math.*`
_本周缺少高价值论文_

---
## 📚 学科: `astro-ph.*`
**学科总结**：本期天体物理（astro-ph）领域涵盖行星形成、星系考古与星际介质化学。研究包括原行星盘中氧气冷冻陷阱的动力学演化、UNIONS 巡天发现的四个银河系矮星系/球状星团候选体、结合高空气球与 Pandora 小型卫星进行恒星污染修正与系外行星大气观测，以及首次在星际介质中探测到反式丙烯醛的高阶异构体。

### The oxygen cold trap in protoplanetary discs
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34867v1
- **作者**: Peter Woitke
- **备注**: accepted by A&A, 22 pages, 7 figures, 3 tables, 7 appendices with further figures and tables
- **摘要**: 原行星盘中氧气的扩散传输及随后在赤道面被截留为冰的过程（即冷冻陷阱，cold trap），可以显著改变行星形成的化学环境。本文提出了一种全新的时间相关建模框架，能够在一维垂直柱中、长达数百万年的时间尺度上，自洽地模拟气相动力学化学、冰的生长与解吸、湍流扩散混合以及颗粒尺寸分布变化的冰晶颗粒引力沉降。将该模型应用于 1 至 100 au 辐射范围内的金牛 T 星盘，结果表明：一旦扩散与沉降的时间尺度之比大于 1，垂直冷冻陷阱就会成为一种有效机制，在远距离处将气相 C/O 比推高至接近 1，同时使气相 C/H 比降低多达两个数量级。由于冰晶颗粒被湍流向上卷起并在水平冰线上方升华，所有模型均演化出向上的反向通量，这阻止了冷冻陷阱的无限持续，并在约 $10^4$ 至 $10^6$ 年后建立起松弛的垂直结构。冰的形成导致粒径分布在 1 微米附近出现强峰值，包含了冰形成后盘中绝大部分凝结质量，并显著改变了颗粒的动力学行为。我们得出结论，垂直冷冻陷阱提供了一个重要的解释，即为什么用 ALMA 观测到的演化盘在外盘通常表现出较高的 C/O 比（由 C2H 和 c-C3H2 等烃类分子的强辐射推断）。然而，在我们的所有模型中，C/O 比均未超过 1，这是“一氧化碳阻断”（CO-blocking）作用的结果——在该化学过程中，一旦 C/O 接近 1，水分子的形成就会自然停止。
- **PDF**: https://arxiv.org/pdf/2611.34867v1

### Azimuth Pointing and Momentum Management for a Lightweight High-Altitude Balloon Payload
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34817v1
- **作者**: Yorgo Abou Haidar, James Richard Forbes, Andrew Higgins, Benedetto D'Agnillo, Justin Albert
- **备注**: Accepted to the 2027 IEEE Aerospace Conference
- **摘要**: ALTAIR（用于地面望远镜大气干涉减少的大气激光器）项目通过在高空气球上搭载积分球作为人工似星体校准源，为地面望远镜提供光度校准。由于积分球出射口的角光强分布近似为朗伯分布，载荷必须将其方位角保持在望远镜视线的 $\pm8^\circ$ 范围内。该条件将相对于出射口法线方向的光强分数差异限制在 1% 以下，且每次须维持至少 30 秒。本文提出了一种结合无源稳定、板载姿态确定以及利用动量轮进行有源方位角控制的指向架构，并通过悬挂枢轴处的第二个电机实现主动解饱和。碳纤维惯性杆显著降低了偏轴摆动运动，使得方位角控制可以独立处理。姿态通过板载融合角速度计、加速度计、磁力计和双天线 GNSS 载波相位测量来确定。利用基于飞行数据生成的包含电机动力学与限制、传感器噪声及风扰动的高保真载荷仿真来确定执行机构尺寸并调校控制回路。载荷电子设备、飞行软件、电源管理、控制及实时地面遥测系统均由内部自主开发。系统通过地面测试、仿真和两次实际飞行进行了评估。仅使用动量轮时，在上升段记录到了 53 个保持在目标方位角 $\pm8^\circ$ 范围内的 30 秒指向区间，均方根误差（RMSE）为 $3.7^\circ$，最长无中断窗口持续 7 分 55 秒（指向 RMSE 为 $5^\circ$）。仿真结果表明，引入枢轴电机进行动量管理可带来显著的性能提升。
- **PDF**: https://arxiv.org/pdf/2611.34817v1

### State of the UNIONS: Four Milky Way companions discovered in a systematic search for northern Local Group satellites
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34775v1
- **作者**: Simon E. T. Smith, Alan W. McConnachie, Thomas de Boer, Ken C. Chambers, Stephen Gwyn, Hendrik Hildebrandt, Jaclyn Jensen, Eugene Magnier, Nicolas F. Martin, Akshara Viswanathan, Shiyang Zhang
- **备注**: 27 pages, 7 figures in main text, 4 figures in appendix; Accepted for publication in ApJ
- **摘要**: 我们展示了在紫外近红外光学北方巡天（UNIONS）的 $gri$ 光度数据中系统搜寻发现的四个新银河系卫星体。其中两个很有可能是超暗弱矮星系，我们将其命名为牧夫座 VI（Boötes VI）和天龙座 III（Draco III）。这两个候选星系距离银心均超过 100 kpc，绝对 $V$ 波段星等（$M_V$）分别为 $-2.7^{+0.6}_{-0.5}$ 和 $-4.0\pm0.6$。它们的物理半光半径（$r_{\rm h}$）约为 50 pc，大约是具相似光度的最扩展银河系球状星团的两倍，因此是极有希望的矮星系候选者，尽管仍需化学动力学分析来最终确认分类。另外两个系统我们命名为 UNIONS 2 和 UNIONS 3。它们极其暗弱（$M_V = +0.4^{+0.6}_{-0.9}$ 和 $-0.7^{+0.6}_{-0.8}$）且结构紧凑（$r_{\rm h} = 5\,\pm\,1$ 和 $10^{+3}_{-2}$ pc），且在其目前的恒星族群中未识别出巨星。仅凭形态学测量不足以评估这两个系统中是否存在暗物质。我们讨论了在 UNIONS 2 和 UNIONS 3 中探测或否定暗物质存在的挑战，这两个系统代表了未来大天区巡天中将越来越多地被发现的最暗弱卫星体的典型特征。
- **PDF**: https://arxiv.org/pdf/2611.34775v1

### NASA's Pandora SmallSat Mission: Gaussian Processes for Simulated Stellar Heterogeneity Corrections under Imperfect Stellar Models
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34720v1
- **作者**: Zoe Ko, Peter McGill, Benjamin V. Rackham, Dániel Apai, Aishwarya R. Iyer, Jason F. Rowe, Luis Welbanks, Suman Saha, Yoav Rotman, Elisa V. Quintana, Jessie L. Dotson, Knicole D. Colón, Thomas Barclay, Christina Hedges, Emily A. Gilbert, Néstor Espinoza, Trevor O. Foote, Rae Holcomb, Benjamin J. Hord, Brett M. Morris, Joe P. Renaud
- **备注**: 21 pages, 11 figures, accepted for publication in AJ
- **摘要**: 在使用詹姆斯·韦伯空间望远镜（JWST）对环绕活跃 K 型和 M 型矮星的系外行星进行透射光谱分析时，恒星污染是阻碍准确大气表征的主要瓶颈。NASA 于 2026 年 1 月发射的 Pandora 小型卫星任务通过对宿主星进行长期同步的可见光光度与近红外光谱观测，提供了区分行星与恒星信号的数据。然而，传统的恒星污染修正依赖于恒星大气模型，容易受模型不准确性的影响。本文探讨了如何利用 Pandora 数据在无需精确宿主星模型的前提下缓解恒星污染。我们提供了一个高斯过程辅助的恒星检索框架，该框架可从现有恒星模型网格中学习随波长变化的偏差。我们将恒星污染因子直接从恒星检索传递到行星大气检索中，使大气推断能够边缘化恒星污染不确定性，而不依赖于有偏的恒星模型。使用具有真实模型不匹配的模拟 Pandora 观测进行的测试表明，该框架能稳定改善圆盘整合恒星光谱的恢复。对于类似 WASP-69 b 的系统，这种方法可以减少模型驱动的大气属性推断偏差，尽管恒星与大气参数之间的简并性可能仍会留下残余偏差。这一灵活的数据驱动框架为实现准确的恒星污染修正和更鲁棒的大气推断提供了一条很有前景的途径。
- **PDF**: https://arxiv.org/pdf/2611.34720v1

### First detection of s-cis-acroleine (sc-CH2CHCHO) in the interstellar medium
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.34691v1
- **作者**: Germán Molpeceres, Marcelino Agúndez, Carlos Cabezas, Nuria Marcelino, Gisela Esplugues, Belén Tercero, José Cernicharo
- **备注**: Accepted for publication in A&A Letters
- **摘要**: 我们报告了使用 QUIJOTE 谱线巡天在金牛座分子云（TMC-1）中首次探测到丙烯醛（CH2CHCHO）的高能量 $s$-顺式（$s$-cis）构象异构体。假设转动温度为 7.5 K，局部热力学平衡模型拟合观测谱线得到的柱密度为 $(1.0\pm0.2)\times10^{11}$~cm$^{-2}$。尽管理论能量差约为 1025 K，顺式/反式（s-cis/s-trans）的丰度比仍达到 $0.45\pm0.11$，表明存在强烈的非平衡构象分布。探索性气-尘粒化学模型指出 C3H5 + O 是丙烯醛的主要形成途径，这为解释异构体比例提供了首要考虑的反应。观测到的丰度比为限制寒冷星际云中构象特异性的形成、破坏和相互转化过程提供了全新的约束。
- **PDF**: https://arxiv.org/pdf/2611.34691v1

--- 
## 📚 学科: `stat.*`
**学科总结**：本期统计学（stat）领域聚焦于机器学习的理论基础与复杂优化。论文涵盖利用通用压缩理论解释深度学习中的“双重下降”现象、基于并行退火的迭代路径重连优化策略（I-PRP）、评估时间序列基础模型在协变量创新（Covariate Novelty）下的鲁棒性基准，以及针对单细胞转录组去卷积的理论精度上限分析。

### Cell-Type-Specific Expression Is Hard to Predict from Bulk, but It Is Still Useful
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.34166v1
- **作者**: Gadi Naveh, Amit Miller, Gal Keinan
- **备注**: Accepted at the NeurIPS 2026 Workshop on AI for Drug Discovery (AI4DD). 5 pages main text, 28 pages total
- **摘要**: 利用单细胞信息的反卷积技术可为临床组织块（bulk）RNA 队列提供细胞类型解析的特征。现有大多数方法侧重于预测 $K$ 个组成细胞类型（CT）的比例 $\pi_k$。较少有方法去预测细胞类型特异性表达（CTSE）$\mu_{kg}$（即基因 $g$ 在细胞类型 $k$ 中的表达），尽管 CTSE 能够捕捉细胞比例所遗漏的细胞状态，但近期基准测试发现其预测难度要大得多。我们通过闭形式准确率界限解释了这一差距。对于 CTSE，我们推导了单基因线性估计器的 $R^2$ 上限。对于细胞比例，跨基因汇总证据的最佳线性估计器具有闭形式的 $R^2$，且可计算的下界预测了哪些细胞类型是可学习的。我们研究了 106 个经生物学精选且后验证明具有更高可学习性得分的（细胞类型, 基因）对的定向反卷积。在非小细胞肺癌的总生存期分析中，估计难度并不能预测这些靶点的预后价值。然而，建立在反卷积特征（主要是 CTSE）上的稀疏生存模型在预测生存期方面与直接在组织块基因上建立的稀疏模型表现相当，同时能够将信号归因于特定的细胞类型。一些反卷积后的 CTSE 特征揭示了在相应组织块基因中未观察到的预后信号。
- **PDF**: https://arxiv.org/pdf/2611.34166v1

### Don't Waste the Population: Post-Anneal Refinement for Combinatorial Optimization
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.33766v1
- **作者**: Yuma Ichikawa
- **备注**: Accepted at NeurIPS 2026. 20 pages, 1 figure
- **摘要**: 并行退火器（Parallel annealers）可以生成多样的候选解种群；然而，传统的后处理通常仅对最优解进行精炼，导致大部分种群潜力未被挖掘。我们提出了迭代路径重连润色法（Iterative Path-Relinking Polish, I-PRP），这是一种确定性、免训练的方法，能在不修改底层退火过程的情况下利用这种多样性来寻找更好的解。I-PRP 选择有前景的候选解，在局部优化解之间探索成本引导的路径，并润色中间状态以发现更好的局部极小值。新发现的改进会被迭代合并入种群中以供进一步探索。我们在理论上保证了在相同种群上，I-PRP 相对于传统的单候选解润色法绝不会降低解的质量，并且能在有限次迭代内收敛。在包括 MaxCut、MaxClique 和图着色在内的具有挑战性的组合优化基准上的实验表明，多个实例的解质量取得了显著提升。对配对评估证实了性能的非劣性，而相同运行时间的对比表明，挖掘现有的种群多样性比单纯增加退火时间更为高效。这些结果确立了 I-PRP 作为并行退火的一种高效且可靠的润色精炼策略。
- **PDF**: https://arxiv.org/pdf/2611.33766v1

### Understanding Double Descent through Universal Compression
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.33759v1
- **作者**: Jiaxuan Cheng, Addison Spiegel
- **备注**: Accepted at NeurIPS 2026. 20 pages, 6 figures
- **摘要**: 许多深度学习模型展现出“双重下降”（double-descent）现象，即测试损失在插值阈值附近出现剧烈峰值，随后随着模型规模进一步扩大而发生第二次下降，这与传统偏差-方差权衡预测的 U 型曲线相悖。虽然在经典简单模型中已发现并解释了双重下降，但在现代深度学习中尽管有大量实证研究，其理论机制仍未被充分理解。我们通过通用压缩（universal compression）的新视角对双重下降进行了解释。具体而言，我们将最大似然估计（MLE）的超额测试损失上界拆解为四项之和：近似与偏移项、极小极大批次遗憾度、先验成本以及 MLE 与贝叶斯预测器之间的差距。在精确后验采样下，我们进一步证明了在正确指定的设定下，期望的 MLE 与集成模型差距下界决定了 MLE 与贝叶斯差距。在我们的实验中，与 SGD 不同，利用高斯先验的 SGLD 对贝叶斯预测器的近似没有表现出明显的插值峰值。随机均匀标签实验证实了这一差距是导致双重下降峰值的主要原因；在峰值处，SGD 的交叉熵约为 SGLD 集成交叉熵的 4 倍，而集成的交叉熵仍保持在 $\log 10$ 附近。
- **PDF**: https://arxiv.org/pdf/2611.33759v1

### CovNovBench: A Benchmark for Evaluating Time Series Foundation Models under Covariate Novelty
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.33732v1
- **作者**: Wenhao Pan, Ravi Kiran Selvam, Michael W. Mahoney, Mayank Jauhari, Mengfei Cao, Dmitry Efimov, Boris N. Oreshkin
- **备注**: 22 pages, 2 figures, 11 tables. Accepted as a poster at the NeurIPS 2026 Workshop on Foundation Models for Temporal Systems: From Forecasting to World Modeling (FMTS)
- **摘要**: 协变量感知的时序基础模型（TSFMs）以未来的输入变量（即协变量）为条件进行预测。这一能力使得它们在干预性预测中极具吸引力，例如在新的产品定价策略或新的患者治疗方案等规划行动下预测目标。我们将编码此类行动的协变量称为“干预协变量”。然而，当前的协变量感知 TSFMs 是基于历史观测模式训练的，当未来干预协变量超出历史范围时，其行为尚不明确（例如数值型干预超出了历史区间，或类型型干预采用了未曾见过的策略）。我们称这种实际中常见的设置为“协变量创新”（covariate novelty），并指出它在现有基准中尚未得到系统性体现。我们给出了协变量创新的操作化定义，并用其构建了 CovNovBench——一个包含 88,476 个评估序列的基准数据集，由 4 个基于仿真及真实世界的数据集生成或筛选而来。该基准涵盖了类型型和数值型干预协变量，以及平稳和趋势型目标。我们使用点准确率和方向准确率指标在 Zero-Shot 设置下评估了 6 个协变量感知 TSFMs。结果显示没有模型在此基准中表现出持续的可靠性：在协变量创新下，点预测误差几乎总是增加，方向性能呈非均匀变化，且表现最佳的模型随数据集和指标而异。CovNovBench 为开发在协变量创新下预测更可靠的 TSFMs 提供了系统性的测试平台。
- **PDF**: https://arxiv.org/pdf/2611.33732v1

--- 
## 📚 学科: `econ.*`
**学科总结**：本期经济学（econ）领域探索了深度学习在金融市场中的应用。研究评估了基于中国 A 股数据的 K 线图与传统技术指标在股票收益预测中的独立经济价值与增量价值，探讨了深度学习模型直接从原始价格抽取特征时技术指标的必要性。

### Do Candlestick Charts Suffice? The Incremental Economic Value of Technical Indicators in Stock Return Prediction
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.30584v1
- **作者**: Peng Liu, Yanyan Zheng
- **备注**: This paper has been published in International Review of Economics & Finance under the CC BY 4.0 international license (https://creativecommons.org/licenses/by/4.0/)
- **摘要**: 尽管技术分析在实践中仍被广泛使用，但随着深度学习模型能够直接从 OHLC（开高低收）价格数据中提取特征，手动构建技术指标的必要性正日益受到质疑。本文检验了成交量和手动构建的技术指标组的独立经济价值，以及将这些指标组添加到 OHLC K 线图中是否能带来增量经济价值。使用 2013 年至 2025 年中国 A 股 1,707 只股票的每日数据，我们构建了约 336 万个股票窗口样本，并将其编码为包含 K 线图、成交量和 7 个常用手动构建技术指标的多通道图像。主要分析在这些图像上使用了 2D CNN；补充测试将逻辑回归、1D CNN 和 LSTM 应用于相同样本的数值表征。使用十分位投资组合、夏普比率、Fama-French alpha 和正式的成对检验评估了 2021 年至 2025 年的样本外表现。实证结果得出了两个核心结论：第一，基于 OHLC、成交量和各个技术指标组分别构建的模型均产生了显著为正的高减低（high-minus-low）收益和因子调整后的 alpha，以及具有经济意义的夏普比率；在非线性模型下，仅基于 OHLC 的配置表现总体最佳。第二，在我们的实验设定中，将这些技术指标组添加到 OHLC 中并不能稳健地提升上述任何性能指标。综合来看，这些结果提供了来自中国 A 股市场关于技术指标组在多种表征和模型架构下的独立及增量经济价值的首个大规模实证证据。
- **PDF**: https://arxiv.org/pdf/2611.30584v1