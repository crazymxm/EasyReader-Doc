# 🗓️ 周报 (2026-W45)

同步自EasyReader每周精选模块。
配合“导读+思维导图”功能阅读，效率提升80%。[立即体验EasyReader论文阅读](https://www.easyreader.com.cn/)
> 更新时间: 2026-11-08

--- 
## 📚 学科: `eess.*`
本次选入的 `eess.*`（电气工程与系统科学）学科论文共 3 篇，主要涵盖通信硬件优化、多模态触觉交互及医疗影像诊断。具体包括：利用 Core-Lock 调度机制加速 5G NR LDPC 解码器以降低延时；结合颗粒阻塞与水循环热传导设计的软度与温度调控多模态触觉接口；以及面向阿尔茨海默病检测的机器学习跨领域与跨模态泛化能力的综合综述。

### Core-Lock Scheduling for 5G NR LDPC Decoders
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08400v1
- **作者**: N. Papageorgiou, V. Paliouras
- **备注**: 4 pages, 4 figures, 1 table. Accepted for publication in the 2026 IEEE 33rd International Conference on Electronics, Circuits and Systems (ICECS 2026). \c{opyright} 2026 IEEE
- **摘要**: 在时延受限的 5G 新空口（NR）和非地面网络中，加速迭代 LDPC 解码同时保持纠错可靠性是一项关键挑战。本文提出了一种硬件高效的 Core-Lock 调度机制，该机制在每次层更新后评估核心校验和权重，以选择性地跳过扩展层。在所选阈值 $\theta=0.20$ 下，该机制与静态调度结合时可将解码时延降低高达 31.3%，与使用完整校验矩阵的其他动态方案相比可降低高达 45.5%，且不会导致块误码率（BLER）劣化。与估计的全并行全矩阵校验器相比，仅核心方法使移位器网络面积减少了 76%，XOR 门数量减少了 73%。对于具有现有早期终止功能的解码器，所提机制仅需要一个紧凑加法器树和一个比较器。
- **PDF**: https://arxiv.org/pdf/2611.08400v1

### A Multimodal Haptic Interface for Simultaneous Softness and Thermal Modulation
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08398v1
- **作者**: Joshua Brown, Fernando Bello, Lynette Jones
- **备注**: Published at EuroHaptics 2026
- **摘要**: 触觉交互（如在虚拟现实中触摸物体）涉及通过皮肤感知多种感觉。尽管存在用于单独模拟和控制这些线索的触觉显示器，但在构建可同时控制多种线索的设备方面进展甚微。本文提出了一种可同时提供软度和温度变化的触觉显示技术。评估了一款基于颗粒阻塞（particle jamming）和加热/冷却水热传递的原型显示器在改变刚度和温度方面的能力。机械评估表明可控刚度增加了 300%，而热特性分析显示出良好的表面均匀性以及 10°C 至 50°C 的可达温度范围，闭环控制保持与设定值误差在 0.2°C 以内。该工作推进了多模态触觉显示器的设计，在感知研究、医学模拟和情感触觉等领域具有应用价值。
- **PDF**: https://arxiv.org/pdf/2611.08398v1

### Improving the Clinical Generalizability of Machine Learning-Based Alzheimer's Disease Detection Across Domains and Modalities: A Comprehensive Review
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08188v1
- **作者**: Yingchao Huang, Yuhan Su, Xin Wang, Shanshan Yao
- **备注**: This paper has been accepted by the Journal of Alzheimer's Disease
- **摘要**: 目的：本综述旨在全面总结用于阿尔茨海默病（AD）检测的域适应（DA）和域泛化（DG）策略，重点探讨其提高基于机器学习的诊断系统的鲁棒性、泛化能力和临床可靠性的潜力。方法：我们对跨多种数据模态的现有 DA 和 DG 方法进行了全面的范围综述。审阅的研究按数据模态、算法框架、适应策略、临床相关性和报道的跨域性能进行组织。分析了关键方法学趋势、性能提升、局限性和剩余挑战，以明确未来的研究方向。结果：DA 和 DG 方法在跨域性能和模型鲁棒性方面展现出令人鼓舞的改进。语音、脑电图（EEG）和眼动追踪数据等新兴模态在早期、便捷和无创认知评估中展现出巨大潜力。然而，仍存在重要局限性，包括外部验证不足、可解释性有限、计算复杂度高、隐私顾虑以及扩展至日常临床实践的挑战。结论：DA 和 DG 为开发更具泛化性的机器学习 AD 检测系统提供了重要的技术路线。未来研究应优先考虑可解释、计算高效、保护隐私且经过临床验证的 DA/DG 技术。
- **PDF**: https://arxiv.org/pdf/2611.08188v1

--- 
## 📚 学科: `q-bio.*`
本次选入的 `q-bio.*`（定量生物学）学科论文共 5 篇，聚焦于 AI 在蛋白质与分子结构预测中的前沿应用及表示学习机制。研究涵盖扩散分子对接中后训练监督策略的评估；结合全原子分子动力学对蛋白质基元搭架（Motif Scaffolding）动态稳定性进行评估；揭示细胞扰动预测大模型解码器的低秩瓶颈及其置信度度量；提出基于经验贝叶斯流匹配从冷冻电镜数据重构连续蛋白质构象分布；以及探讨表示学习中状态空间与参数空间压缩的两种涌现模式。

### Geometric Relevance Is Not Sufficient: Evaluating Focused Post-Training Supervision in Diffusion Docking
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.08249v1
- **作者**: Michael Brown, Maryam Rahimimovassagh, Mehdi Yazdani-Jahromi, Sanjeda Sara Jennifer, Ivan Garibay
- **备注**: 17 pages, 5 figures; accepted at the NeurIPS 2026 AI4DD Workshop
- **摘要**: 基于扩散的分子对接需要在广泛的损坏分布中学习校正得分场，但单个构象姿态误差在结构后果上可能存在显著差异。这导致在保持广泛得分场覆盖与集中监督更具对接几何相关性的校正之间存在后训练冲突。本研究在固定预算下以 DiffDock 为对象，比较了广泛延续训练与聚焦于笛卡尔后果或条件目标一致性的扭转监督，以及宽/窄混合监督。评估分离开固定得分保真度、生成姿态质量、10 抽 1 采样能力以及置信度选择的 Top-1 对接性能。在 <5 Å 评估中，广泛延续训练在受训策略中取得了最高的平均 Top-1 成功率，而在测试预算下，聚焦或混合监督未表现出持续优势。初始模型具有更好的固定得分保真度，而评估的广泛延续模型具有更高的平均 Top-1 成功率和相同的总体 10 抽 1 恢复率。将监督集中于结构重要或更一致指定的校正上，并未持续提高返回姿态的成功率。
- **PDF**: https://arxiv.org/pdf/2611.08249v1

### Static Recovery Is Not Dynamic Stability: Dynamics-Aware Benchmarking of Protein Motif Scaffolding
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.07723v1
- **作者**: Emile de Bruyn, Moritz Schäffler, Jannik Schneider, Sebastian R. Schmidt, Chanwoong Hwang, Aleena Siji, Utkarsh Upadhyay, Stefan Bauer, Alexander Schug, Stefan Kesselheim, Artur Yakimovich, Alina Bazarova
- **备注**: Accepted at NeurIPS 2026 (Evaluations & Datasets Track). 23 pages, 10 figures, including supplementary material. The first three authors contributed equally. BILBY-PRO dataset: https://huggingface.co/datasets/HFMI-PROFOUND/BILBY-PRO ; BILBY-MD code: https://github.com/PROFOUND-HFMI/BILBY-MD
- **摘要**: 蛋白质基元搭架基准评估生成模型能否在功能关键残基周围构建支架。其结论取决于测试哪些基元以及由什么标准定义成功。现有的基准通常使用小型人工筛选的基元集和静态重折叠标准，但蛋白质功能往往依赖于构象系综和转变。在此，我们同时解决了基准范围和成功标准问题。我们推出了 BILBY-PRO，这是一个系统派生的基准，包含来自 PROSITE 关联实验结构的结构保守功能基元，涵盖 174 个 PROSITE 基元模式条目的 220 个案例。对 6 个近年提出的支架生成模型的评估揭示了目标覆盖率和独特解产率的不同模式：RFDiffusion 和 Proteina 解决的目标较多，而 ESM3 在其解决的目标上产生了更多独特的成功支架。我们进一步提出了 BILBY-MD，一个基于参考的全原子分子动力学评估框架。将其应用于来自原始 MotifBench 基准的静态解决设计，将基元漂移、支架漂移、基元接触保持和基元二面角自由能图景与参考模拟进行了对比。在 55 个静态解决的模型-问题对中，有 31 个满足我们的 MD 支持标准，仅 8 个通过了所有检查。紧凑、自包含的基元通常获得 MD 支持，而界面类或上下文依赖的基元失败率更高。因此，静态重折叠成功提供了局部基元恢复的有用证据，但不能建立完整支架的动态保真度。
- **PDF**: https://arxiv.org/pdf/2611.07723v1

### A low-rank decoder bottleneck bounds reliability in foundation-model perturbation prediction
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.05849v1
- **作者**: Zheyu Zhang, Yuanhao Huang, Fan Feng, Jie Liu
- **备注**: Accepted at NeurIPS 2026
- **摘要**: 扰动响应的基础模型预测器主要通过总体准确率进行评估。利用其预测来指导实验优先级需要评估每条预测的可靠性。我们对 STATE 中使用的状态转移（ST）解码器进行了审计，涵盖了 CRISPRi 条件下三种编码器（SE-600M、scGPT 和 Tahoe-x1）和四个细胞系。解码器的首个注意力层具有低秩输出。将该输出投影到从训练激活估计的 4-32 个固定方向上，保留了每个扰动平均皮尔逊 delta 相关性（PDC）。这种低秩注意力瓶颈通过与训练响应的距离限制了解码器的可靠性：随着扰动观察到的响应到其最近训练响应的余弦距离增加，PDC 随之下降。我们提出了预测最近邻距离（predicted-NN-distance），即预测响应到其最近训练响应的余弦距离，作为单预测的置信度得分。该得分与 PDC 的平均绝对斯皮尔曼相关系数为 0.81，接近根据观察响应获得的 0.88。在此得分上校准的阈值可以跨编码器和细胞系迁移，并且该得分对药物扰动的 PDC 仍具有预测性。
- **PDF**: https://arxiv.org/pdf/2611.05849v1

### Empirical Bayes Flow Matching for Continuous Cryo-EM Heterogeneity
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.05202v1
- **作者**: Daniel Aibinder, Azmi Haider, Dan Rosenbaum
- **备注**: Accepted at NeurIPS 2026. 20 pages, 6 figures, 5 tables. Code: https://daiyral.github.io/Empirical-Bayes-Flow-Matching-for-Continuous-Cryo-EM-Heterogeneity/
- **摘要**: 本文探讨了从间接、高噪声观测中学习高维隐变量生成先验的问题，重点关注冷冻电子显微镜（cryo-EM）中的连续异质性。在这种场景下，三维原子结构 $x \in \mathbb{R}^{3N_a}$ 从不被直接观测到，必须从由复杂非线性前向算子生成的二维投影图像 $y$ 中推断。我们提出了经验贝叶斯流匹配（EB-FM），这是一种通过蒙特卡洛随机近似期望最大化框架直接从观测中学习流匹配先验 $p_\theta(x)$ 的方法。EB-FM 在 E 步和 M 步之间交替：E 步通过引导流生成从 $p_\theta(x \mid y)$ 进行近似后验采样，同时通过随机近似维持持续的隐变量估计；M 步使用这些稳定的隐变量作为训练目标更新流模型。该方法免除了在干净数据上进行预训练的需求，并能自然适应非线性前向模型。我们在双月和 MNIST 数据的受控逆问题上验证了方法，并在已知姿态的模拟冷冻电镜数据上证明了其有效性，表明 EB-FM 可以直接在原子坐标空间中恢复蛋白质构象的连续分布。
- **PDF**: https://arxiv.org/pdf/2611.05202v1

### Invariance before structure: two modes of emergent compression in representation learning
- **分数**: 4
- **链接**  https://arxiv.org/abs/2611.07952v1
- **作者**: Hardik Rajpal, Dan Goodman
- **备注**: Extended abstract, UniReps workshop at NeurIPS 2026
- **摘要**: 学习到的表示在生物和人工神经网络中展现出显著的不变性，即使底物不同，且受到漂移、异质性和初始化的影响。为了理解这种不变性，我们提出了涌现自适应表示学习（EARL）框架，区分了学习表示中的两种涌现模式：状态空间压缩（学习到的表示对其自身未来的预测能力超越了网络单元各自预测能力的叠加）和参数空间压缩（具有不同微观参数的网络收敛到相同的表示）。我们将两者形式化为 Fisher 敏感性，并为每种模式引入了集合层面的信息论度量。在带有受训瓶颈的循环储能池网络中，参数空间压缩在训练的前几个 epoch 内迅速上升且部分独立于任务；而状态空间压缩在约 30 个 epoch 后才上升，且仅当网络开始学习任务的时间结构时才会发生。这些结果表明，对底物的不变性与任务特异性涌现结构是在学习的不同阶段获得的。
- **PDF**: https://arxiv.org/pdf/2611.07952v1

--- 
## 📚 学科: `cs.*`
本次选入的 `cs.*`（计算机科学）学科论文共 5 篇，涵盖用户行为表示解耦、物理系统不确定性量化、多组学数据合成及大模型推理优化等热门方向。具体包括：通过稀疏字典学习将用户嵌入解构为可解释行为模式的叠加；针对时变偏微分方程提出具有覆盖保证的加权保形预测方法；提出生物学启发的卵巢癌多组学合成数据集评估框架；提出 StepBack 方法通过步骤级错误定位与重采样实现高效测试时推理；以及用于虚拟现实中的软度与温度双模态触觉接口设备。

### User Embeddings are Superpositions of Interpretable Behavioral Modes
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.08487v1
- **作者**: Jonathan Kozaczuk, Zheng Dong, Noyan Evirgen, Keivan Majidi, Eddie K. H. Ng, Chris Porter, Qi Zhao, Jia Geng, Changmao Li, Brandon R. Feng
- **备注**: Accepted to NeurIPS 2026
- **摘要**: 用户嵌入是现代推荐、个性化及行为建模系统的核心组件。尽管这些嵌入能紧凑地编码丰富的行为信息，但它们本质上是密集且不可透明的，限制了可解释性。为解决这一问题，我们提出用户嵌入可以理解为可解释行为模式的稀疏叠加。线性嵌入的这种结构可直接由用户行为生成模型预测，并通过叠加假设近似扩展到深度学习表示。叠加的模式可以通过稀疏字典学习方法（如稀疏自编码器 SAE）自然恢复，且恢复出的模式可以用自然语言自动命名和查询。我们在合成数据上验证了模式恢复效果，SAE 比传统稀疏基线（包括在 Transformer 编码的嵌入上）更好地恢复了模式。随后，我们将该方法应用于来自两个真实数据集的传统和基于 Transformer 的用户嵌入。我们还展示了对应的自然语言标签如何对从未在文本上训练过的嵌入实现零样本受众检索与表征。该框架是事后且与模型无关的，无需对上游嵌入系统进行任何修改。
- **PDF**: https://arxiv.org/pdf/2611.08487v1

### Conformal Prediction for Time-Dependent PDEs
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.08409v1
- **作者**: Joshua Stiller, Annika Schneider, Eyke Hüllermeier
- **备注**: Accepted at NeurIPS 2026
- **摘要**: 不确定性量化在科学机器学习中至关重要，因为模型指导着诸如洪水预报、金融风险管理和机器热控制等安全攸关的任务。保形预测（Conformal prediction）提供了无分布的覆盖保证，但在物理和工程中常见的时变场景下，这些保证可能会失效，导致系统性覆盖不足。我们在由偏微分方程描述的时变物理系统的替代模型背景下研究了这一问题。我们证明了在函数空间设定下，任意接近时刻的分布可能是互无关系的（mutually singular），从而使得精确的覆盖保证变得不可能。我们进一步表明，在离散化设定下，分布之间的全变差距离往往随网格分辨率呈指数级快速饱和，这就需要对空间离散化施加限制以确保覆盖率。最后，对于某些设定，我们展示了如何利用有原则的加权保形预测来在不断增长的时间跨度上获得有限样本覆盖保证。
- **PDF**: https://arxiv.org/pdf/2611.08409v1

### Synthesis of Ovarian Cancer Multi-Omics Datasets: A Biology-Informed Evaluation Framework
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.08394v1
- **作者**: Déborah Boyenval, Alina Malyutina, Jaana Oikkonen, Sammeli Liikkanen, Sampsa Hautaniemi
- **备注**: Accepted at the GenAI4Health Workshop at NeurIPS 2026 and in the Findings track of ML4H 2026. Both acceptances are non-archival
- **摘要**: 配对的多组学癌症队列构建成本昂贵且难以共享，这促使合成队列成为一种补充资源。随着生成模型开发的加速，我们的焦点从提出另一种架构转向定义评估标准，以确定合成数据是否保留了生物学相关的结构。我们介绍了一个生物学启发且患者无关的评估框架，用于评估配对 RNA 表达和拷贝数变异（CNV）图谱的生成，并将其应用于纵向 DECIDER 高级别浆液性卵巢癌队列。该框架以真实训练数据与留出数据之间的一致性为参考，结合补充的训练数据近邻诊断，评估模态特有保真度以及 RNA 和 CNV 对之间的一致性。我们改编了三种基于变分自编码器的多组学整合架构来生成配对图谱。在多项保真度和一致性度量上领先的模型同样展现出最强的训练数据近邻性。该协议和案例研究为社区比较未来的多组学生成器提供了参考。
- **PDF**: https://arxiv.org/pdf/2611.08394v1

### StepBack: Step-Level Error-Localized Resampling for Efficient Test-Time Reasoning
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08403v1
- **作者**: Yang Ouyang, Jung-Eun Kim
- **备注**: NeurIPS 2026
- **摘要**: 自一致性（SC）是一种广泛用于改进思维链推理的解码策略，但它需要在预设预算下采样许多完整的推理轨迹。其高效变体主要通过提前停止全轨迹采样或在问题间分配采样数量来降低成本。本文提出了 StepBack，一种用于高效测试时推理的步骤级错误定位重采样方法。给定一小组草稿轨迹，StepBack 使用轻量信号定位可能的首次出错位置，然后重采样被检测出的错误步骤及其后续步骤，随后进行多数答案投票。在七个数学推理和多跳 QA 基准测试中，StepBack 平均达到了与 SC 相当的准确率，同时减少了高达 41.26% 的 token 使用量。此外，基于其特性，StepBack 可以与自适应推理方法（如 Adaptive Consistency）相结合，进一步提高其推理效率。
- **PDF**: https://arxiv.org/pdf/2611.08403v1

### A Multimodal Haptic Interface for Simultaneous Softness and Thermal Modulation
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08398v1
- **作者**: Joshua Brown, Fernando Bello, Lynette Jones
- **备注**: Published at EuroHaptics 2026
- **摘要**: 触觉交互（如在虚拟现实中触摸物体）涉及通过皮肤感知多种感觉。尽管存在用于单独模拟和控制这些线索的触觉显示器，但在构建可同时控制多种线索的设备方面进展甚微。本文提出了一种可同时提供软度和温度变化的触觉显示技术。评估了一款基于颗粒阻塞（particle jamming）和加热/冷却水热传递的原型显示器在改变刚度和温度方面的能力。机械评估表明可控刚度增加了 300%，而热特性分析显示出良好的表面均匀性以及 10°C 至 50°C 的可达温度范围，闭环控制保持与设定值误差在 0.2°C 以内。该工作推进了多模态触觉显示器的设计，在感知研究、医学模拟和情感触觉等领域具有应用价值。
- **PDF**: https://arxiv.org/pdf/2611.08398v1

--- 
## 📚 学科: `math.*`
本次选入的 `math.*`（数学）学科论文共 4 篇，涵盖优化理论、在线凸优化、算子理论与递归论。研究成果包括：提出针对 Bures-Wasserstein 空间的加速近端梯度法（BW-FISTA），实现 $O(k^{-2})$ 的极小化极大最优收敛率；在带记忆和时变约束的在线凸优化中引入基于延迟等价的乐观算法；对算子半群的拓扑传递性与超循环性进行刻画；以及构建了将图灵度数反序嵌入 Arthur-Nimue-Merlin 度数的保序嵌入。

### An Accelerated Proximal Gradient Method for Bures-Wasserstein Space
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.08468v1
- **作者**: Jakob Nylöf, Sloan Nietert, Julien Pallage, Giancarlo Ferrari-Trecate, Daniel Kuhn, John Lygeros
- **备注**: Submitted on September 2 to the Geometric Distributional Deep Learning workshop at NeurIPS 2026, accepted
- **摘要**: 我们研究了高斯测度 Bures-Wasserstein (BW) 空间上的复合优化问题。我们的主要发现是，一类有用的 BW 问题可以提升到仿射运输映射的欧几里得空间中，从而使得提升后的问题可以使用加速近端梯度法高效求解。对于其光滑和非光滑分量分别允许凸光滑和凸近端仿射提升的目标函数，我们的算法 BW-FISTA 在 $k$ 次迭代后实现了极小化极大最优目标间隙 $O(k^{-2})$。我们在势能和相互作用能以及常见的谱正则化项上验证了这些正则性条件，并在适当的噪声模型下处理了随机梯度。作为主要应用，我们考虑了具有对数凹、对数光滑目标的凸高斯变分推断。在此，产生的熵项通过高效、精确的近端步骤进行处理，我们将先前的速率 $O(k^{-1})$ 提升至 $O(k^{-2})$。我们在合成实验中数值验证了这一理论提升。
- **PDF**: https://arxiv.org/pdf/2611.08468v1

### Dynamic Optimistic Constrained OCO with Memory via Delay Equivalence
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.08302v1
- **作者**: Mohammed Abdullah, George Iosifidis, Salah Eddine Elayoubi, Tijani Chahed
- **备注**: Accepted at the 40th Conference on Neural Information Processing Systems (NeurIPS 2026)
- **摘要**: 带记忆和时变约束的在线凸优化（COCO-M）是近年提出的一种框架，刻画了有状态在线学习与带预算约束的非随机控制的动态特性。尽管其表达能力强，但 COCO-M 仍未得到充分研究。本文在全面尺度上解决该问题，提出了一种乐观算法，引入不可信预测以控制通用动态后悔度（dynamic regret）和累积约束违反。分析利用了从记忆到延迟的强力约简，并将依赖状态的梯度视为延迟反馈。我们建立了首个既适应环境非平稳性（路径长度 $P_T$）又适应预测精度的界，同时解除了先前如函数可分性等苛刻假设。在此过程中，我们为记忆到延迟约简以及带时变约束的延迟 OCO 导出了具有独立学术价值的结果。所提框架保证了亚线性的最坏情况界，且随预测精度提高而改善，在完美预测下达到 $\mathcal O(1)$ 的后悔度。
- **PDF**: https://arxiv.org/pdf/2611.08302v1

### Hypercyclic and topologically transitive semigroups of composition operators (revised and extended version)
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08320v1
- **作者**: Mohammad Javaheri
- **备注**: This is a revised and extended version of a published article
- **摘要**: 设 $X$ 为可分局部紧度量空间，$E\neq\{0\}$ 为赋范空间，$G$ 为 $X$ 的连续自映射半群。$G$ 中的每个 $\varphi$ 在具有紧开拓扑的连续函数空间 $C(X,E)$ 上诱导复合算子 $C_\varphi f=f\circ\varphi$。我们通过结合 $G$ 的逃逸性质（run-away property）与近似单射形式，刻画了算子半群 $\widehat{G}=\{C_\varphi:\varphi\in G\}$ 的拓扑传递性；并证明当 $E$ 可分时，$\widehat{G}$ 是拓扑传递的当且仅当它是超循环的（hypercyclic）。特别地，如果 $G$ 的每个元素都是单射且 $G$ 具有逃逸性，则 $\widehat{G}$ 是拓扑传递的，且当 $E$ 可分时是超循环的。对于单个映射 $\varphi$，我们得到：$C_\varphi$ 是超循环的 $\iff C_\varphi$ 是拓扑传递的 $\iff \varphi$ 是单射且逃逸的；而 $C_\varphi$ 是混合的 $\iff \varphi$ 是单射且强逃逸的。
- **PDF**: https://arxiv.org/pdf/2611.08320v1

### An order-reversing embedding of Turing degrees into Arthur-Nimue-Merlin degrees (short version)
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08319v1
- **作者**: Jean Abou Samra, David A. Madore
- **备注**: 18 pages, comments welcome. Conference version of arXiv:2603.19946, accepted at CSL 2027
- **摘要**: Arthur-Nimue-Merlin 度数是图灵度数的一种推广，由 Kihara 提出，用于切实描述有效 Topos 上 Lawvere-Tierney 拓扑偏序集（等价于有效 Topos 的子 Topos）。它们通过一种三玩家博弈来定义，该博弈在预言机查询中同时引入了天使与魔鬼非确定性。我们构建了一个将图灵度数及其偏序反转后嵌入 Arthur-Nimue-Merlin 度数的保序嵌入，其像称为“共图灵度数”（co-Turing degrees）；随后我们研究了这些共图灵度数与 Arthur-Nimue-Merlin 度数中（自然嵌入的）图灵度数之间的偏序关系。
- **PDF**: https://arxiv.org/pdf/2611.08319v1

--- 
## 📚 学科: `astro-ph.*`
本次选入的 `astro-ph.*`（天体物理学）学科论文共 5 篇，涵盖行星形成、恒星自转、太阳无线电暴及双周期变星分析。研究包括：在带磁化风的原行星盘中探讨尘埃演化及流体不稳定性对微行星形成的影响；优化 Hipparcos 扫描几何系统误差消除方法并探讨其对 Gaia 星表天体测量学的启示；利用 Gaia DR3 重估系外行星宿主恒星自转减缓现象；基于多波段成像解算太阳二型无线电暴与双重 CME 冲击波源区特征；以及针对麦哲伦云双周期变星（DPV）探究长周期相关的食中心光度变化。

### Evolution of Dust In Protoplanetary Disks With Magnetized Winds
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08484v1
- **作者**: Olcay Goksu, Ralph Pudritz, Timmy Delage
- **备注**: 23 pages, 13 Figures. Accepted for publication in the Astrophysical Journal
- **摘要**: 观测与理论日益表明原行星盘呈现弱湍流状态，这意味着磁化盘风可能在角动量输运和长期演化中起主导作用。然而，风主导盘中的尘埃演化仍缺乏深入理解。特别地，风主导演化能否创造出具有增高尘气质量比的区域以通过流不稳定性形成微行星尚不明确。我们构建了一个包含湍流吸积、风驱动吸积和风驱动质量损失的参数化混合盘演化模型。研究发现在风主导盘中，尽管环境比湍流主导盘更有利于尘埃生长和聚集，但适合流不稳定性发生的条件仅在内侧数个天文单位（au）内且极端的条件下出现（如极弱湍流 $\alpha_{\text{turb}}=10^{-5}$ 以及风驱动质量损失与吸积率相当）。结果表明在数个 au 之外，文献中考量的参数化风驱动演化模型本身并不能自发产生适合流不稳定性形成微行星的条件。
- **PDF**: https://arxiv.org/pdf/2611.08484v1

### Mitigating scanning-induced systematics in Hipparcos and implications for Gaia astrometry
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08282v1
- **作者**: Avraham Binnenfeld, Sahar Shahaf, Richard I. Anderson, Hans-Walter Rix, Shay Zucker
- **备注**: 6 pages, 5 figures. Accepted for publication in Astronomy & Astrophysics
- **摘要**: 像 Hipparcos 和 Gaia 这样的空间天体测量任务依赖于一维扫描策略，该策略将测量信号与观测时间和扫描几何耦合在一起，容易引入虚假周期性。我们提出了相位距离相关（PDC）周期图的非参数扩展，用于在周期搜索阶段量化并减少对扫描几何的依赖。利用 Hipparcos 数据，我们识别出与特征扫描律时间尺度相关的重现周期性，并证明扫描角控制统计量显著抑制了这些周期性。随后我们将该方法应用于 Gaia DR4 预发布历元天体测量数据，成功抑制了多个源中重现的约 54 天特征，同时独立已知的轨道信号仍可被检测。该方法提供了扫描角依赖性的诊断手段。
- **PDF**: https://arxiv.org/pdf/2611.08282v1

### The slower rotation of planet-hosting stars revisited
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08267v1
- **作者**: Avraham Binnenfeld, Amitay Sussholz, Simchon Faigler, Tsevi Mazeh
- **备注**: 4 pages, 5 figures. Accepted for publication in MNRAS
- **摘要**: 此前研究结合 Kepler 光度测量的自转周期、Gaia 早期版本的恒星参数以及 NASA 系外行星档案，得出系外行星宿主恒星自转速度统计上慢于无已知行星恒星的结论。本文利用更新的基于 Gaia DR3 的恒星参数目录和最新的系外行星目录重新审视该结论。我们对演化状态、金属丰度和距离施加最小样本裁剪，并将恒星自转周期建模为仅依赖于有效温度的函数。对于每颗恒星，我们导出其观测周期与温度预期周期的比值，并比较宿主恒星与非宿主恒星的比值分布。对于短于 20 天的周期，宿主恒星的该比值分布显著向长周期偏移，其中位数比非宿主恒星高出约 15% ($p_{\text{KS}} = 2.4 \times 10^{-4}$)。
- **PDF**: https://arxiv.org/pdf/2611.08267v1

### Source Imaging of the Multiple Type-II Solar Radio Bursts and their Multiple CME-Shock Signatures in the Corona
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08195v1
- **作者**: V. Vasanth
- **备注**: Accepted for publication in The Astrophysical Journal
- **摘要**: 本研究报告了 2011 年 10 月 01 日 LEARMONTH 无线电光谱仪在 180 - 25 MHz 频率范围内观测到的多次 II 型太阳无线电暴的米波成像，该事件包含来自相邻活动区两次日冕物质抛射（CME）产生的两个日冕冲击波。两个 CME 被 STEREO 和 LASCO 良好观测。研究结合 AIA 211 处的 EUV 图像与无线电成像数据，揭示了无线电源与日冕冲击波结构位置的对应关系。研究展示了由两个 CME 产生的两个日冕冲击波激发多次 II 型无线电暴的可能性，并应用球锥模型和三维蒙特卡洛光线追踪代码修正了投影与散射效应。
- **PDF**: https://arxiv.org/pdf/2611.08195v1

### Photometric eclipse-center variations over the long cycles of Magellanic double-periodic variables
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.08112v1
- **作者**: Ronald Mennickent
- **备注**: Accepted for publication in Astronomy and Astrophysics
- **摘要**: 双周期变星（DPV）是具有轨道调制和未知来源的长周期的相互作用双星。本文在麦哲伦云 DPVs 中寻找依赖于长周期的食中心变化，并测试改变吸积盘亮度是否能在固定合相时产生类似偏移。分析了 OGLE 对 109 个食 DPV 候选体的光度测量。在 separados 的长相位区间内，通过对局部光通量极小值进行轮廓拟合（$Q$）和移动固定模板（$T$）来测量食中心。在 49 个数据充足的系统中，27 个表现出至少一种 $Q$ 或 $T$ 调制。结果表明，依赖于长周期的光度食中心变化发生在相当比例的可评估 DPV 系统中，周恒星亮度变化可以产生此类偏移。
- **PDF**: https://arxiv.org/pdf/2611.08112v1

--- 
## 📚 学科: `stat.*`
本次选入的 `stat.*`（统计学）学科论文共 2 篇，涵盖函数式物理系统的不确定性量化与金融高频数据波动率预测。具体包括：研究偏微分方程描述的时变物理系统中保形预测的覆盖失效机制，并建立加权保形预测的有限样本覆盖保证；以及提出神经网络实现度量（NRM），将高频日内数据的聚合过程与下游波动率预测目标相结合，实现端到端的加权聚合与精确归因。

### Conformal Prediction for Time-Dependent PDEs
- **分数**: 6
- **链接**  https://arxiv.org/abs/2611.08409v1
- **作者**: Joshua Stiller, Annika Schneider, Eyke Hüllermeier
- **备注**: Accepted at NeurIPS 2026
- **摘要**: 不确定性量化在科学机器学习中至关重要，因为模型指导着诸如洪水预报、金融风险管理和机器热控制等安全攸关的任务。保形预测（Conformal prediction）提供了无分布的覆盖保证，但在物理和工程中常见的时变场景下，这些保证可能会失效，导致系统性覆盖不足。我们在由偏微分方程描述的时变物理系统的替代模型背景下研究了这一问题。我们证明了在函数空间设定下，任意接近时刻的分布可能是互无关系的（mutually singular），从而使得精确的覆盖保证变得不可能。我们进一步表明，在离散化设定下，分布之间的全变差距离往往随网格分辨率呈指数级快速饱和，这就需要对空间离散化施加限制以确保覆盖率。最后，对于某些设定，我们展示了如何利用有原则的加权保形预测来在不断增长的时间跨度上获得有限样本覆盖保证。
- **PDF**: https://arxiv.org/pdf/2611.08409v1

### Neural Realized Measures: Forecast-Supervised Intraday Aggregation for Volatility Forecasting
- **分数**: 3
- **链接**  https://arxiv.org/abs/2611.07287v1
- **作者**: Brian Sing Fan Chan, Jennifer So Kuen Chan
- **备注**: 9 pages, 3 figures, 5 tables. Accepted at the ACM International Conference on AI in Finance (ICAIF 2026), Milan, Italy
- **摘要**: 高频波动率预测通常将测量与预测分离：日内观测首先使用固定的聚合规则压缩为每日实现度量（realized measure），然后将结果统计量传递给预测模型。因此，传统流程将度量构建视为与预测无关的前处理。我们探讨聚合阶段本身能否从下游预测目标中进行学习，同时保留已建立实现度量的统计结构。我们提出了神经网络实现度量（NRM），这是一种保留基元、受预测监督的聚合框架，它保留了原始特定度量的日内贡献，但用正的、均值归一化的上下文相关权重代替了均匀聚合。在 Heston 模拟和六种加密货币的 5 分钟数据实证中，NRM 在多个模型下表现出更优的波动率预测精度（QLIK 降低 7%~9%）。
- **PDF**: https://arxiv.org/pdf/2611.07287v1

--- 
## 📚 学科: `econ.*`
_本周缺少高价值论文_