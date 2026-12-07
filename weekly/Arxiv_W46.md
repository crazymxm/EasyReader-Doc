# 🗓️ 周报 (2026-W46)

同步自EasyReader每周精选模块。
配合“导读+思维导图”功能阅读，效率提升80%。[立即体验EasyReader论文阅读](https://www.easyreader.com.cn/)
> 更新时间: 2026-11-15

--- 
## 📚 学科: `eess.*`
**学科总结**：本期 EESS 学科共精选 5 篇论文，涵盖电力电子、建筑能源控制、工业智能制造及无人机通信技术。研究内容涉及集成式车载与无线电动汽车双向充电调制策略、电池测试仪中直流偏置正弦电流控制的改进单输入空间矢量方法、多区域建筑局部控制中邻近热传递对节能评估的偏差影响分析、基于深度学习的工业拧紧过程异常检测与错误分类（ScrewSense），以及针对无人机信道预测器快速适应的测量校准合成预训练方法。论文均被 IEEE、ASHRAE、CIRP 等权威国际会议接收，呈现出软硬件结合与工程实用性强等特点。

### A Modulation Strategy for Bidirectional Integrated Onboard and Wireless EV Charging
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.16950v1
- **作者**: Manveer Aujla, Gavin Feher, Caniggia Viana
- **备注**: 7 pages, 9 figures. Accepted version of a paper presented at the 2026 IEEE Energy Conversion Congress and Expo (ECCE), Vancouver, Canada
- **摘要**: 集成式电动汽车充电器通过在车载充电器（OBC）和无线充电器（WC）之间共享功率变换硬件来降低成本。先前提出的基于双主动桥（DAB）的 OBC/WC 架构在 OBC 和 WC 之间共享整流级；然而，实现其无线运行所需的调制策略尚未见报道。本文详细介绍了一种能够使这种集成 OBC/WC 拓扑成功运行的调制策略。该策略对 OBC 采用差模运行，对 WC 采用共模运行。在 OBC 模式下，共享的全桥为有线功率传输产生差模电压，同时理想情况下在无线充电路径上产生零共模电压。在 WC 模式下，同一个全桥为无线功率传输产生共模电压，同时理想情况下在车载充电路径上产生零差模电压。该方法保留了传统的 DAB 相移功率控制，并在有线和无线充电模式下实现了双向功率传输，且无需额外的接触器。本文根据所得方波电压幅值推导了 OBC 变压器和 WC 线圈的设计考量。离线 PLECS 仿真验证了在 $\pm$7.4 kW 下的功率跟踪和解耦充电器运行。使用 PLECS RT Box 和外部德州仪器（TI）微控制器的硬件在环（HIL）仿真进一步验证了所提调制方法的有效性。
- **PDF**: https://arxiv.org/pdf/2611.16950v1

### Improved Single-Input Space Vector for DC-Biased Sinusoidal Current Control in Battery Cyclers
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.16926v1
- **作者**: Manveer Aujla, Philip Lewoc, Harminderjit S. Toor, Ahmad Ali, Caniggia Viana, Narayan C. Kar
- **备注**: 8 pages, 17 figures. Accepted version of a paper presented at the 2026 IEEE Energy Conversion Congress and Expo (ECCE), Vancouver, Canada
- **摘要**: 本文针对基于两相交错 Buck 变换器的电池循环测试仪，提出了用于电流控制的单输入空间矢量（SISV）概念的改进方法。测试仪受到控制以输出带有直流偏置的正弦电流，从而能够研究二次谐波纹波对锂离子电池老化的影响。本文引入了一种改进的 SISV 生成方案，以跟踪同时包含直流和正弦分量的电流参考值，并提出了一种阻抗角补偿方法，在不干扰直流跟踪的情况下实现 d 轴和 q 轴控制的解耦。此外，还引入了一种 dq 相位图可视化方法，用于评估 SISV 和比例-积分-谐振（PIR）控制方法的暂态性能。仿真和实验结果验证了使用 PIR 控制以及采用不同解耦方案的 SISV 控制对直流偏置正弦电流的跟踪能力。相位图框架能够直观评估 SISV 和 PIR 控制方法的暂态性能，并支持控制器调谐以获得期望的轨迹。结果证明了基于 SISV 的电流控制作为电池循环测试仪应用中 PIR 控制替代方案的可行性。所提出的改进支持开发能够同时控制直流和正弦电流分量的电池循环测试仪。
- **PDF**: https://arxiv.org/pdf/2611.16926v1

### Adjacent Heat Transfer Effects Can Bias Savings Estimates When Controlling Only Part of a Multi-Zone Building
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.16866v1
- **作者**: Arash J. Khabbazi, Kevin J. Kircher
- **备注**: 10 pages. Accepted at the 2027 ASHRAE Winter Conference
- **摘要**: 先进暖通空调（HVAC）控制的现场演示通常仅在大型建筑内的少数热区域运行，并仅报告这些区域的节能效果。最近的一项理论证明指出，这种做法会高估整栋建筑的节能额，因为从相邻未控区域吸收的热量是由这些区域的设备支付的，并没有被计算在内。这一误差随着受控区域与未控区域之间的热导率增高、受控区域在测试期间运行温度降幅加大、以及邻近区域供热价格上涨而显著放大。对于包含一个受控区域和一个相邻区域、单一热价且价格变化平缓的情形，相对误差简化为两个热导率的比值，该指标可在演示开始前评估。本文测试了这种简化方法的适用边界。在印第安纳州西拉法叶 90 天的供暖季中，仿真模拟了一栋每层包含一个热区域的双层住宅，一楼采用退避预测模型预测控制（MPC），二楼采用设定点控制，涵盖了四种电力资费（分时电价或单一电价）与供暖设备（热泵或电阻加热）的组合。理论中的精确修正公式在所有情况下均恢复了真实节能额，并且根据受控区域温度、价格和建筑参数计算出的完整定理在所有情况下都再现了实测相对误差。导热率比值在所有四种情况下都构成了该误差的上界，在单一电价下结合非常紧密（误差 3% 以内），在分时电价下结合较松散（此时控制器的节能主要来自热质量移峰填谷而非降低温度）。
- **PDF**: https://arxiv.org/pdf/2611.16866v1

### ScrewSense: Mapping the Invisible - Anomaly Detection and Error Classification in Screwdriving Processes
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.16789v1
- **作者**: Tobias Lettner, Tatyana Ivanovska, Anwar Al Assadi, Christian Bergler
- **备注**: Accepted manuscript, 59th CIRP Conference on Manufacturing Systems (CMS 2026). 6 pages, 8 figures, 3 tables
- **摘要**: 拧紧系统产生的过程数据量日益增加，结合计算能力、数据存储和算法的发展，促进了人工智能在该领域的应用。准确检测和分类螺钉拧紧错误对于确保产品质量、避免制造中高昂的返工成本以及通过促进螺钉连接产品的维护、复用和回收来支持可持续性至关重要。在此背景下，机器学习方法为基于窗口的方法或包络线等传统监控技术提供了极具前景的替代方案。本研究探讨了深度学习技术在拧紧过程异常检测和错误分类中的应用。数据集由捕获扭矩和旋转角等过程参数的多变量时间序列组成。对于异常检测，研究分析了向量量子化变分自编码器（VQ-VAE）的嵌入空间；在错误分类方面，评估了四种不同的模型架构。结果验证了异常检测的有效性，并确认深度学习模型能够区分超越传统二分类的多类错误范畴。这扩展了传统监控方法的能力，准确率最高可达 100%。此外，研究还评估了真实世界的数据材料，进一步证明了模型的鲁棒性。总体而言，结果表明所开发的模型具有较强的泛化能力和在工业螺钉拧紧过程中的实用潜力，消除了错误识别所需的专家知识，并显著减少了人工投入和分析时间。
- **PDF**: https://arxiv.org/pdf/2611.16789v1

### Measurement-Calibrated Synthetic Pretraining for Rapid Adaptation of UAV Channel Predictors
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.16646v1
- **作者**: Qiuheng Zhou, Wei Jiang, Donglin Wang, Hans D. Schotten
- **备注**: 6 pages. Accepted version of a paper presented at the 2026 IEEE 104th Vehicular Technology Conference (VTC2026-Fall), Boston, MA, USA
- **摘要**: 无线无人机（UAV）信道的变化速度可能快于特定路线信道数据的采集速度，因此信道预测器往往必须仅根据简短的目标飞行校准片段进行快速适应。本文研究了测量校准的合成预训练，将其作为离线源先验以实现信道状态信息（CSI）预测器的快速适应。合成数据源根据仅飞行功率演化、时间形状变化、频率选择性和相位扰动进行校准，随后与实测源飞行数据微调相结合，再进行目标飞行适应。在按时间顺序保留的飞行划分测试中，合成到真实（S2R）微调减少了在低数据体制下达到实用预测所需的实测数据量。对于提前 50 ms 的预测，该方法仅需 50 个实测训练窗口（约 0.5 秒的 10 ms 间隔受监督窗口）即可超越最新的信道估计持久性基线，而从头开始训练则需要 600 个窗口。目标前缀适应研究进一步表明，轻量级门控循环单元（GRU）预测器可以通过单个预测层更新 Epoch 重用预训练的源先验，从而使测量校准的合成预训练成为稀缺目标飞行测量的高效重用先验。
- **PDF**: https://arxiv.org/pdf/2611.16646v1

--- 
## 📚 学科: `q-bio.*`
**学科总结**：本期 q-bio 学科精选 5 篇顶会高水平论文（ICML 和 NeurIPS），集中在蛋白质语言模型、分子生成与神经表征领域。研究包括揭示蛋白质语言模型在字母表重标记下无法保持接触预测的局限性、构建基于物理与语言模型引导的 PDB 级蛋白质突变效应图谱 MutAtlas、提出用于分子偶联物集成的耦合目标导向离散流方法 CupOFMoCA、揭示脑机接口跨受试者神经表示对齐中“脱敏但不等同于几何对齐”的几何不变量现象，以及展示包含 3.2 万亿 Token 训练的分子相互作用基座模型 Bonbon 涌现出的多层级零样本生物学预测能力。

### Protein Language Models Fail To Capture Contact Predictions Under Invariant Relabeling
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.16881v1
- **作者**: Paarth Batra, Aryan Keluskar
- **备注**: Accepted to the ICBINB - Failure Modes of AI in Biology Workshop at NeurIPS 2026. 15 pages, 6 figures
- **摘要**: 蛋白质语言模型（pLM）能从单序列输入生成高度准确的接触图。人们通常将这种准确性视为这些模型隐式学习了不变共演化统计数据的证据，即提取了与传统基于比对方法（如 Potts）相同的信号。在这项工作中，我们围绕氨基酸字母表的全局双射重标记构建了一个诊断框架。这种变换置换了残基字母，同时保持所有比对层面的信息、列熵和残基对编辑距离不变。伪似然 Potts 模型和逆协方差估计器在这种变换下保持不变，但 pLM 未能通过该测试。在多种架构（ESM-2、MSA Transformer、AMPLIFY）和模型规模（8M 至 3B 参数）下，pLM 的接触图在任意重标记下都会发生崩溃。通过汉明距离对照和生物化学分组干预，我们试图隔离导致这种退化的潜在原因，发现这些模型依赖于显式的规范残基身份（“字母表锚定”），而不是纯粹的共演化统计数据。增加模型规模虽然提高了模型对生物化学类别的敏感度，但其性能在重标记下依然退化。我们的发现揭示了 pLM 与传统共演化模型计算接触图方式之间的差距。更广泛地看，本工作展示了如何通过保持传统模型Provably不变的诊断扰动来暴露隐藏的表征偏置，并防止生物学建模中对神经网络黑盒的过度依赖。
- **PDF**: https://arxiv.org/pdf/2611.16881v1

### MutAtlas: A PDB-Wide Energy-Guided Atlas of Protein Mutation Effects
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.16361v1
- **作者**: Ruihan Guo, Chaoran Cheng, Zhanghan Ni, Neil He, Bangji Yang, Ge Liu
- **备注**: Accepted at the 43rd International Conference on Machine Learning (ICML 2026)
- **摘要**: 蛋白质突变效应预测是蛋白质工程和疾病变异解释的基础，然而实验测量的突变数据虽然准确但极其稀缺。为了提供可扩展的补充突变信号，我们构建了一个覆盖全 PDB 范围的突变增强数据集，该数据集穷举了实验解析的蛋白质结构上的单位点替换，并对齐了来自基于物理的能量模型、蛋白质语言模型和逆折叠模型的突变信号。在大规模统一突变偏好表征下的分析表明，各模型在突变分布的一致性、集中度和替换模式上存在显著差异，表明模型间的的分歧是普遍存在的，反映了相互冲突的归纳偏置而非随机噪声。受这些观察的启发，我们提出了一种无监督的多源突变偏好蒸馏框架，该框架从相对突变偏好中学习，同时对跨源分歧进行显式建模。在训练过程中无需使用任何实验突变标签，我们的方法在 ProteinGym 上取得了优于所有评估的零样本基线和朴素多源融合策略的最佳综合性能。我们公开了数据集和评估流程，以支持蛋白质突变效应的可复现研究。
- **PDF**: https://arxiv.org/pdf/2611.16361v1

### CupOFMoCA: Coupled Objective-Guided Discrete Flows for Molecular Conjugate Assembly
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.16099v1
- **作者**: Ruoxi Rosie Zhang, Ziang Li, Jiatao Gu, Pranam Chatterjee
- **备注**: Published at NeurIPS 2026. (Proceedings of the 40th Conference on Neural Information Processing Systems, Sydney, Australia)
- **摘要**: 分子偶联物（包括 PROTAC 和多肽药物偶联物 PDC）的功能依赖于多个耦合组件的共同行为，然而大多数生成方法独立设计这些组件并在生成后才进行拼接。这种分阶段流程忽略了跨组件的相互依赖性，往往会产生化学上无效、超出经验偶联物分布或在组装后失去功能的偶联物。在这项工作中，我们提出了分子偶联物组装的耦合目标导向离散流（CupOFMoCA），这是一种在偶联物生成过程中强制执行跨组件化学约束的离散生成方法。CupOFMoCA 将导向更新限制在化学上可行的偶联物状态，并利用分子设计目标重新赋予局部转移权重。在三个 PDC 系统中，耦合生成在有效多肽中实现了 100% 的偶联有效性，并在全有效集上获得相当的预测结合得分的前提下，比匹配的事后过滤大幅提高了有效产率。在三个 PROTAC 系统的三种子评估中，CupOFMoCA 在两个系统上实现了最高的组装有效性，并且每秒生成的组装有效分子数量多于所评估的基线模型。我们进一步采用事后 DegradeMaster 打分和显式溶剂分子动力学评估了生成的 PROTAC，支持了其预测活性和构象特性。这些结果表明 CupOFMoCA 是一种高效的分子偶联物生成器，可通过组装与分子特性的协调控制支持药物开发。
- **PDF**: https://arxiv.org/pdf/2611.16099v1

### Alignment De-Identifies Without Aligning: A Congruence-Invariant Relational Gap in Cross-Subject Neural Representations
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.15204v1
- **作者**: Anna Notaro, Letizia Rossato, Sadasivan Puthusserypady
- **备注**: 23 pages (12 pages main text and references, 11 pages appendix), 2 figures. Accepted at NeurIPS 2026, NeurReps Workshop
- **摘要**: 在脑机接口中，受试者间变异性仍是限制跨用户解码性能的主要挑战。受试者级对齐被广泛用于提高神经解码器的跨受试者迁移，然而通常仅通过解码准确率进行评估，无法确定对齐后的表征是否共享了更多与任务相关的结构。因此，我们区分了准确率所混淆的两个问题：对齐是否消除了受试者特异性信息，以及它是否使不同个体间任务条件的关系组织更为相似。基于三个运动想象脑电（EEG）数据集，试验被表示为协方差矩阵，并通过将每个受试者的平均协方差重新中心化到公共参考点来进行对齐。受试者特异性信息通过受试者识别探针进行量化，而关系结构则利用基于条件均值和仿射不变黎曼距离计算的表征异质性矩阵（RDM）来评估。我们证明了重新中心化保持了该距离，从而使生成的 RDM 保持不变。与该结果一致的是，重新中心化将所有数据集的受试者识别准确率从 0.96 降至随机猜想水平，同时仅在数值精度范围内改变了 RDM。关系结构中的跨受试者一致性显著高于零，但低于估计器的噪声上限下限。在训练过程中引入显式相似性正则化器也未能增加未见数据的一致性：受试者间差异的表观减少是由可靠性上限下降解释的，而非改善了对齐。这些发现表明，消除受试者身份并不等同于对齐关系几何。更广泛地说，对齐声明必须相对于用于评估它们的距离和统计量的组合不变量来进行解释。
- **PDF**: https://arxiv.org/pdf/2611.15204v1

### Emergent Biological Capabilities in a Foundation Model for Molecular Interactions
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.14504v1
- **作者**: Adi Mashiach
- **备注**: Accepted at NeurIPS 2026 (Main Track, Oral)
- **摘要**: 在大型未标记语料库上训练的基座模型展现出涌现能力，即超出训练目标的新任务能力。我们将这一范式扩展到多模态生物学，推出了分子相互作用基座模型 Bonbon，该模型在约 3.2 万亿 Token 的配对蛋白-配体序列上进行了训练。从单一表征空间出发，Bonbon 在不同层次的分辨率上展现出三种零样本涌现能力：功能层级（作用机制）、残基层级（结合位点定位，包括正构/别构判别）和化学键层级（共价与非共价结合）。这三种能力均能泛化到分布外复合物。Bonbon 仅在蛋白质-配体序列上训练，没有任何特定任务的监督，也没有结构坐标。我们在 42M 到 1.6B 参数的六个模型规模上进行了受控缩放实验；即使预训练损失平滑下降，评估的每种能力在最大规模上都出现了连续指标上的骤升。这表明仅凭基于损失的缩放定律不足以预测零样本涌现能力何时显现。本文报道的能力是在 1:2000 的参数与 Token 比例下训练后涌现的，以适应配对生物相互作用数据的稀疏性。同样的冻结表征在预测结合和亲和力方面的速度比共折叠方法快五个数量级。在跨越七个蛋白质家族的九个疾病靶点的预测性湿实验验证中，Bonbon 对全新化合物实现了 61.5% 的剂量响应命中率，产生了此前未报道抑制这些蛋白质的结构新颖分子，包括针对分布外靶点的分子。
- **PDF**: https://arxiv.org/pdf/2611.14504v1

--- 
## 📚 学科: `cs.*`
**学科总结**：本期 CS 学科精选 5 篇前沿顶会论文（含 NeurIPS Spotlight），涵盖强化学习、计算机视觉、半监督学习及神经符号学习。研究重点包括针对单边可验证奖励的单向负向策略优化（NOPO）、用于解码器视角合成模型快速高保真渲染的测试时烘焙（TTB）技术、将半监督学习建模为程序搜索的 AgentSSL 及其评价基准 ProgramSelectBench、利用分析连通性场指导的积木重建模型 BrickFlow，以及在连续投资组合配置中内化投资指令的神经符号强化学习方法。

### Negative-Only Policy Optimization for One-Sided Verifiable Rewards
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.17287v1
- **作者**: Jiacheng Xu, Shuo He, Fuxiang Zhang, Chaojie Wang, Bo An
- **备注**: Accepted at NeurIPS 2026 (Spotlight)
- **摘要**: 具有可验证奖励的强化学习（RLVR）通常依赖于能够可靠判断采样解是否正确的验证器。然而在许多现实场景中，完整的验证往往不可用，廉价的检查只能证伪错误。我们将这种制度形式化为单边可验证性（OSV）：已验证的负样本是可靠的反例，但已验证的正样本仅仅是未被证伪的候选者，可能包含大量假阳性。这种不对称性使得标准 RLVR 不不可靠，因为强化已验证的正样本会直接奖励通过局部检查的捷径策略。为解决该问题，我们提出了单向负向策略优化（NOPO），该方法将已验证的正样本视为未标记数据，仅通过抑制可信的已验证负样本来更新策略。具体而言，NOPO 将参考相对负向抑制损失与组级适配器结合，后者根据未被证伪响应的比例来缩放每次更新。在单元测试、约束检查和 LLM 自验证器实验中，当预知 Oracle 奖励不可用时，NOPO 在代码、逻辑和数学基准测试中的 pass@k 均显著优于基线。这些收益在推理阶段扩展和跨基准迁移下保持稳定。
- **PDF**: https://arxiv.org/pdf/2611.17287v1

### TTB: Test-time Baking for Efficient Rendering of Decoder-only View Synthesis Models
- **分数**: 5
- **链接**: https://arxiv.org/abs/2611.17331v1
- **作者**: Chin-Yang Lin, Ryo Hachiuma, Jaesung Choe, Min-Hung Chen, Yu-Chiang Frank Wang, Yen-Yu Lin, Wei-Chen Chiu, Yu-Lun Liu, Cheng Sun
- **备注**: NeurIPS 2026 (Spotlight). Project page: https://test-time-baking.github.io
- **摘要**: 具有 KV 缓存的纯解码器大视角合成模型（LVSM）近期通过从神经网络直接回归新视角而无需重建 3D 几何，取得了 SOTA 级别的质量，而测试时训练（TTT）层虽然节省了计算量却牺牲了质量。我们提出了测试时烘焙（TTB），这是一种将跨视角注意力中的全局场景信息“烘焙”到轻量级 MLP 中的策略，从而实现快速且高保真的新视角解码。第一个关键是重新利用 TTT 的快重 MLP，显式地从输入-输出对中学习跨视角注意力映射，而不是完全替代注意力，从而在达到与 TTT 相同渲染效率的同时获得显著更高的质量。第二个关键解决了上下文预填与新视角渲染之间的模态失配问题：我们将上下文 Token 解耦为仅含摄像机的上下文渲染 Token（作为 TTB 输入）和包含图像内容的上下文真实 Token（作为 TTB 映射目标），确保烘焙好的 MLP 免受上下文与新视角处理之间的模态泛化挑战。我们的方法在多个基准测试中实现了高达 **23 倍** 的渲染加速，且渲染质量与现有最高水平相当。
- **PDF**: https://arxiv.org/pdf/2611.17331v1

### AgentSSL: Can MLE Agents Leverage Unlabeled Data?
- **分数**: 4
- **链接**: https://arxiv.org/abs/2611.17323v1
- **作者**: Ethan Lin, Akanksha Sarkar, Ziang Liu, Kristin Branson, Jennifer J. Sun
- **备注**: NeurIPS 2026. Project Website: https://codiscovery.ai/AgentSSL
- **摘要**: 将机器学习系统应用于新领域会在有标记数据获取和手动流程工程两方面带来瓶颈。虽然最近的 MLE Agent 在自动化流水线设计方面展现出前景，但它们几乎完全在全监督设置下接受研究，在有标记数据稀缺但无标记数据丰富的现实体制下尚未经受测试。在这项工作中，我们提出了 Agentic 半监督学习（AgentSSL），将 SSL 形式化为程序搜索问题，并研究 Agent 在有限监督下如何探索该空间。我们发现，即使在弱反馈和对等计算资源下，Agent 也能合成融合并适配既有 SSL 技术的代码，在 12 个设置中的 8 个设置上超越了最强的人工工程基线（最高提升 +21.8%）。然而，我们的结果指出程序选择是 AgentSSL 的关键瓶颈，当根据 Agent 的反馈指标进行选择时，性能下降高达 47%。为了系统研究这一瓶颈，我们推出了 ProgramSelectBench，这是一个包含 16,977 个 Agent 生成及人工设计的 SSL 程序的大规模基准，并评估了无监督和主动程序选择方法。我们还在真实世界的生态检测任务上评估了 AgentSSL，凸显了迁移 Agent 发现的策略超越受控基准的机遇与挑战。
- **PDF**: https://arxiv.org/pdf/2611.17323v1

### BrickFlow: Connectivity-Guided Brick Reconstruction
- **分数**: 4
- **链接**: https://arxiv.org/abs/2611.17321v1
- **作者**: Peter Kulits, Cordelia Schmid
- **备注**: NeurIPS 2026
- **摘要**: 给定一组乐高（LEGO）积木零件和搭建好对象的图像，我们的任务是推断每个零件的位姿以组装该对象。与传统 3D 重建不同，这样做需要满足离散的物理约束，这些约束提供了结构，但也使得问题具有组合性质且对细微位姿误差高度敏感。为了学习零件如何组装的先验知识，我们在程序化生成的组装体上训练了一个集合条件的 SE(3) 流模型。随后我们仅使用 1% 的数据微调该模型以注入图像条件。然而，尽管学习到的流捕获了全局结构，但它并未显式强制连通性。针对这一点，我们引入了一种解析连通场引导，在测试阶段将预测拉向连通的组装体。通过该方法，我们展示了模型规模、预训练和引导带来的构建质量提升。我们已将模型和数据开源以供研究使用。
- **PDF**: https://arxiv.org/pdf/2611.17321v1

### Internalizing Investment Mandates: A Neurosymbolic RL Approach to Portfolio Allocation
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.17329v1
- **作者**: Zeynep Yıldız, Satchit Chatterji, Ercan Atam, Erman Acar
- **备注**: Accepted at ICAIF '26
- **摘要**: 机构投资组合根据投资政策声明运行，这些声明规定了资产配置约束，且通常以市场机制信息为条件。深度强化学习已被证明可以优化财务表现，但通常无法强制执行规则合规性，使其不适合实际部署。现有的神经符号方法（如概率逻辑策略梯度 PLPG）通过可微符号监督提供满足约束的强化学习（RL），但假设操作空间是有限且离散的。我们提出了一种受 PLPG 启发的连续配置方法，使用重参数化蒙特卡洛采样来估计策略自身执行动作满足投资指令的概率，并将其添加到训练目标中。在推理阶段没有事后强制机制拦截动作，合规性完全由 Agent 自主学习。在未经任何修正、直接对确定性均值动作进行审计时，该策略将六规则机制条件指令的违规率从无约束 RL 的 96-98% 以及奖励惩罚基线的 33.4% 降低至 4.8%，表明连续动作神经符号策略可以实质性地内化符号投资指令。
- **PDF**: https://arxiv.org/pdf/2611.17329v1

--- 
## 📚 学科: `math.*`
**学科总结**：本期 Math 学科精选 1 篇发表于 Springer 系列讲座丛书的综述/讲义论文。该研究探讨了现代调和分析与拉姆齐理论（Ramsey theory）中随机性与结构之间的张力，即“大”集合在何种程度上能够避免特定的结构配置，以及这些模式在何种条件下必然出现。论文从平移不变线性模式与稀疏子集距离集两个互补视角出发，系统阐述了调和分析、几何测度论及欧氏拉姆齐理论交叉领域的最新进展与核心方法。

### Patterns, Distances, and Structure in Sparse Sets
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.17198v1
- **作者**: Paige Bright
- **备注**: 30 pages, 3 figures. To appear in the Springer volume 'Discrete Harmonic Analysis' in the Bolyai Society Lecture Notes Series
- **摘要**: 现代调和分析中一个与拉姆齐理论（Ramsey theory）有着紧密联系的核心主题是随机性与结构之间的张力：一个“大”集合在多大程度上可以避免指定的构型，以及此类模式何时必然出现？其答案精细地取决于对“大小”的测量方式，豪斯多夫维数、傅里叶维数和密度等不同概念会导致截然不同的现象。在本迷你课程中，我们通过两个互补的视角探讨这一主题。一方面，我们研究平移不变线性模式，这是一类自然的欧式拉姆齐型构型；另一方面，我们研究欧氏空间稀疏子集的距离集，它们编码了点对的度量构型。这些结果共同阐明了一个统一的原理：虽然稀疏集合可以避免单个构型，但足够强的分析或几何条件将强制涌现拉姆齐型结构。课程将强调核心思想、方法和实例，旨在为进入调和分析、几何测度论和欧式拉姆齐理论交叉领域的最新进展提供一个易于理解的切入点。讲座由 Malabika Pramanik 主讲。
- **PDF**: https://arxiv.org/pdf/2611.17198v1

--- 
## 📚 学科: `astro-ph.*`
**学科总结**：本期 astro-ph 学科精选 5 篇高质量论文，涉及 AI 审稿基准、极低温传感器读出、大尺度宇宙网结构及恒星物理。亮点研究包括构建真实论文注入错误的 AI 同行评审基准及多 Agent 审稿系统 Skepthical；多频信号波峰因数优化算法以提升微波动力学感应探测器（MKID）动态范围；发现 Shapley 超星系团方向射电 AGN 喷流与宇宙网大尺度结构的平行对齐现象；利用 TESS 数据对食双星 V521 Dra 主星黑子演化与差速自转的研究；以及麦哲伦云造父变星周光关系非演化效应与低振幅变率的经验关联。

### Auditing AI peer reviewers: a benchmark on real scientific papers
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.17052v1
- **作者**: Íñigo Zubeldia, Boris Bolliet, Francisco Villaescusa-Navarro, Pablo Villanueva-Domingo, Miles Cranmer
- **备注**: Accepted at NeurIPS 2026
- **摘要**: 基于 LLM 的同行评审已用于生产规模，但其评估仍然有限。我们推出了一个基准，向真实论文中注入四种类型（通用问题、数学、数值、引用）和三个严重级别的客观可定位错误，并测量每个审稿人按错误类型和严重程度划分的检测率，以及在干净副本上的假阳性率。我们还提出了 Skepthical，这是一个多 Agent 审稿系统，通过检索被引论文来验证引用支撑的论点、用计算机代数验证数学、用执行代码验证数值主张。我们将该基准应用于天体物理学和机器学习（ML）两个语料库（各 15 篇近期 arXiv 预印本），共注入 357 个错误，并评估了 12 个审稿系统：6 个单 LLM 审稿人、2 个 Claude Code 配置、3 个公开可用的审稿人以及 Skepthical。模型的选择对检测率影响最大：在相同 Prompt 下，三个前沿 LLM 在两个语料库的总检测率上相差约 50 个百分点。工具和脚手架在能够补充模型自身无法提供的内容时会有所帮助。特别是在天体物理学方面，Claude Code 在数学和数值检测上比单次 Claude 调用有所改善，而强制引用检索使 Skepthical 获得了所有系统中最高的引用错误检测率。然而，在 ML 领域并未观察到这种引用领先优势，因为模型似乎对文献更熟悉，且 Skepthical 的引用检测率在统计上与最佳单 LLM 无异。大多数系统的假阳性率低于 10%，但因 Prompt、模型和脚手架而异，其中数学标记是假阳性的主要来源。评估流程、注入的错误和裁决日志已作为基准公开发布。
- **PDF**: https://arxiv.org/pdf/2611.17052v1

### Crest factor optimization of multi-tone signals generated for low-temperature sensor readout
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.17207v1
- **作者**: L. H. Arnaldi
- **备注**: Accepted version. \c{opyright} 2023 IEEE. 6 pages, 5 figures
- **摘要**: 微波动力学感应探测器（MKID）是一种不断发展的低温探测器技术，在射电天文学和宇宙微波背景（CMB）表征方面具有巨大潜力。本文回顾了需要复用大型此类低温探测器阵列（~10,000 像素）的实验的一般读出性能要求。重点在于适当激励和读出这些大型探测器阵列的波峰因数优化过程。展示了一种优化载波相位生成的算法，以获得低波峰因数，有利于电子链动态范围的利用。
- **PDF**: https://arxiv.org/pdf/2611.17207v1

### Parallel alignment of radio AGN jets and large cosmic web structures in the direction of the Shapley supercluster
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.17202v1
- **作者**: I. Baronchelli, T. Venturi, V. Casasola, P. Merluzzi, C. Burigana, G. Busarello, M. Bonato, O. Smirnov, T. Ronconi, M. Massardi, E. Liuzzo
- **备注**: Accepted for publication in A&A. 13 pages (+5 pages of appendix), 9 figures (+4 in appendix)
- **摘要**: 目标：我们研究了夏普利超星系团（SSC）区域附近射电活动银河核（AGN）喷流的大尺度潜在对齐现象，及其与已识别宇宙网关联结构的关系。方法：我们分析了 28 个射电 AGN，分为在连接 SSC 核心星系团的弥散 X 射线细丝结构南北两侧具有可比天区覆盖的两个样本。我们测量了平均喷流位置角（PA），并将其与光谱红移结合，以评估沿视线方向对齐的持续性。结果：我们检测到射电 AGN 喷流与前景 X 射线细丝（定向为 PA $\sim$ 115$^\circ$ $\pm$ 10$^\circ$）存在显着的大尺度对齐。北部（PA $\sim$ 117$^\circ$）和南部（PA $\sim$ 129$^\circ$）样本均与该轴线对齐，总体统计显著性达到 4.5 $\sigma$（上下限：6.1$\sigma$, 3.8 $\sigma$）。尽管投影对齐高度显著，但稀疏的光谱覆盖（7 个源跨越 0.048 $\lesssim$ z $\lesssim$ 0.55）表明这种空间一致性可能延伸到 SSC（z $\sim$ 0.048）之外，暗示跨越显著更大宇宙尺度的视线关联。结论：观察到的对齐不能仅靠局域动力学过程解释。这些发现可能表明宇宙网大尺度结构或物质塌缩的偏好方向对超大质量黑洞自转轴存在持久影响，凸显了 AGN 喷流形态与底层暗物质分布之间的联系。这种对齐代表了欧几里得（Euclid）等巡天在精密宇宙学中必须予以考虑的重要系统误差。
- **PDF**: https://arxiv.org/pdf/2611.17202v1

### Starspots on eclipsing giant stars II.: TESS continuous viewing zone giant V521 Dra
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.17080v1
- **作者**: A. Haris, B. Seli, K. Oláh, S. Rappaport, J. S. Thomsen, M. Turkki, T. Hackman, M. Tuomi, K. Yakut, A. Casasbuenas, M. A. Díaz, J. H. Terwel, B. N. Hauptmann, R. Gagliano, T. L. Jacobs, M. H. Kristiansen, H. M. Schwengeler, M. Omohundro, I. Terentev, B. Powell, V. Kostov, Zs. Kővári
- **备注**: Accepted for publication in Astronomy & Astrophysics (18 pages, 17 figures)
- **摘要**: 食双星是恒星天体物理学的绝佳实验室。通过分析食光变曲线中的调制，我们可以探测其表面非均匀性。食映射技术使我们能够利用伴星穿越黑子恒星表面的凌日过程详细扫描恒星黑子。当观测到多个连续的食时，该方法还可揭示黑子特性的演化并提供恒星差速自转的证据。我们研究了 V521 Dra 的磁活动，这是一个潮汐锁定食双星，包含红巨星主星和主序星副星（均为 K 光谱型），轨道周期 4.27 天。这是一个非凡的系统，拥有 TESS 约 5.3 年的 2 分钟采样率连续观测数据。这为了解数年内无中断块中的磁活动提供了极其珍贵的高精度光度学视角。我们旨在约束 V521 Dra A 黑子图样演化。我们使用食映射和解析黑子建模两种方法来研究主星的黑子活动，并组合食光变曲线建模、视向速度数据、光谱能量分布分析及整体轨道光变曲线正向建模等方法约束系统的天体物理参数。该恒星在食内和食外光变曲线部分均表现出强烈的黑子诱导调制。我们在 203 次主食中识别出 540 个黑子食信号。食映射揭示了多达四个黑子的存在。黑子经度在时间上连续漂移，表明存在差速自转。食映射数据中的黑子在漂移中展现出不同的角速度，暗示主星对流层中存在近表面剪切。结合时间序列光谱和光谱能量分布，我们约束了该双星系统的天体物理参数。
- **PDF**: https://arxiv.org/pdf/2611.17080v1

### Non-evolutionary effects on period change in Magellanic Cepheids. III. Empirical connection with additional low-amplitude variability
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.17079v1
- **作者**: Rajeev Singh Rathour, Radosław Smolec, Vincent Hocdé, Nicolas Nardetto, Oliwia Ziółkowska, Igor Soszyński, Andrzej Udalski
- **备注**: Accepted for publication in A&A. 15 pages (including 4 appendices), 10 figures, 5 tables
- **摘要**: 经典造父变星中的 O-C 方法追踪了演化及较短时间尺度（非演化）的周期变化。在先前的研究中，我们在约 33% 的麦哲伦云经典造父变星中发现了不规则周期变化，但排除了显示额外低振幅变率的造父变星。本文旨在确立包含此类变率的第一泛音造父变星在其周期变化行为上是否与普通第一泛音造父变星群体存在差异。我们利用 OGLE 光度学数据分析了周期比为 $P_{\rm x}/P_{\rm 1O} \sim 0.60-0.65$ 或 $P_{\rm 1O}/P_{\rm x} \sim 0.68$ 的 544 颗麦哲伦云造父变星，并参照前期研究对其 O-C 图进行分类和表征。我们在 339 颗第一泛音造父变星中检测到不规则周期变化（大麦哲伦云 195 颗，小麦哲伦云 144 颗），发生率约为 75.5%，相比先前的单模式第一泛音样本（约 68.1%）呈统计显著上升。合并后的第一泛音发生率达到约 69.7%。这首次建立了第一泛音造父变星中额外低振幅变率与不规则周期变化之间的经验联系。在固定脉动周期下，不规则强度与主脉动振幅呈负相关，但与额外信号振幅无关，这表明额外的周期性标记了一种弱饱和脉动状态，而非驱动不规则性的主因。我们还在 37% 的 3 类样本中检测到逐周期（C2C）周期变化，其抖动大约是无布拉日科效应 RRc 型变星的 7 倍，且随脉动周期的缩放关系更为平缓。
- **PDF**: https://arxiv.org/pdf/2611.17079v1

--- 
## 📚 学科: `stat.*`
**学科总结**：本期 Stat 学科精选 2 篇发表于顶会（EMNLP 与 NeurIPS Spotlight）的高质量论文，聚焦于因果表征与优化器动态学。第一篇从因果机制出发，系统评估了不变风险最小化（IRM）在文本分类中处理标签生成特征、混淆因素及选择偏差等多种伪相关快捷方式的能力；第二篇从功能缩放定律（FSL）视角解释了 SignSGD 相较于传统 SGD 的优势机制，揭示了梯度噪声平滑 Sign 算子所诱导的预条件效应及其在硬任务和大批次训练中的数据效率表现。

### Disentangling Spurious Correlations: How IRM Handles Diverse Shortcuts in Text Classification
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.17107v1
- **作者**: Paul Grunenwald, Benoît Crabbé, Guillaume Wisniewski, Pirmin Lemberger
- **备注**: 21 pages. Published at EMNLP 2026 (Main Conference)
- **摘要**: 在自然语言处理（NLP）中，通过经验风险最小化（ERM）训练的模型常常利用伪相关（如方言标记）而牺牲鲁棒的语言特征，从而降低其分布外（OOD）泛化能力。不变风险最小化（IRM）旨在通过识别在不同环境间保持稳定的预测关系来消除此类快捷方式，但其在 NLP 中的实用价值仍存在争议。我们使用一个因果驱动的框架，在三种快捷方式生成机制下评估 IRM：标签生成特征、混淆因素和选择偏差。我们的结果表明，IRM 在所评估的因果和反因果结构中均成功排除了快捷方式，包括在有限的环境变化和递增的标签噪声情况下。随后，我们将分析从受控合成伪影扩展到两个约束较少的现实设置：Bias in Bios 中的性别-职业关联和 ActorCorr 中富有语义的演员姓名快捷方式。这些实验表明，不变学习可以缓解更现实的文本快捷方式，而语义上有意义的特征则需要仔细调优不变性惩罚项。
- **PDF**: https://arxiv.org/pdf/2611.17107v1

### When and How SignSGD Outperforms SGD: A Functional Scaling Law Perspective
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.16560v1
- **作者**: Zilin Wang, Binghui Li, Jia-Nan Wang, Lean Wang, Jinbo Wang, Lei Wu
- **备注**: Accepted at NeurIPS 2026 as a spotlight paper
- **摘要**: 我们研究了 Sign 算子如何与梯度噪声相互作用，从而塑造基于符号优化器的学习动态和缩放行为。在具有对角特征的幂律核回归中，我们建立了通用学习率调度下 SignSGD 的功能缩放定律（FSL）。FSL 通过两个过程描述学习动态：信号学习与噪声遗忘。其核心机制是噪声诱导的预条件效应：梯度噪声平滑了 Sign 算子，诱导出有效的预条件 SGD。噪声-曲率对齐使这种预条件作用能够将有效黑塞矩阵从 $\mathbf{H}$ 转化为 $\mathbf{H}^{1/2}$。由此产生的动态展现出比 SGD 更快的信号学习，但噪声遗忘速度较慢。这种权衡产生了与 SGD 的分体制比较结果：(i) 在硬任务体制下，SignSGD 实现了更高的科学数据效率；(ii) 在易任务体制下，两种优化器实现相同的数据效率，但 SignSGD 能在更大的批次规模下保持该效率，在固定数据预算下需要更少的优化步骤。幂律核回归实验支持了所提机制及预测的缩放行为。LLM 预训练实验进一步表明，相比原始 SGD FSL，SignSGD FSL 能更好地捕获基于符号优化器的损失动态对批次规模的依赖性。
- **PDF**: https://arxiv.org/pdf/2611.16560v1