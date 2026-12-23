# 🗓️ 周报 (2026-W51)

同步自EasyReader每周精选模块。
配合“导读+思维导图”功能阅读，效率提升80%。[立即体验EasyReader论文阅读](https://www.easyreader.com.cn/)
> 更新时间: 2026-12-20

--- 
## 📚 学科: `eess.*`
*学科总结：本期 `eess.*` 领域收录了 5 篇论文，涵盖胎儿心脏超声小结构分割（ROI-TransUNet）、工业虚拟调试与准备评估（Volvo案例）、Rydberg射频接收机的动态控制、超低功耗MCU上的在线知识蒸馏（DINOv3到轻量CNN），以及多模型架构中不确定性要求的追溯与审计（CAUSA）。整体侧重于医学图像处理、工业自动化、量子传感与边缘嵌入式系统的实际落地与优化。*

### Soft ROI Refinement for Small-Structure Segmentation in Fetal Cardiac Ultrasound
- **分数**: 4
- **链接**: https://arxiv.org/abs/2612.27958v1
- **作者**: Rui Wang, Camilla Fazi, Netzahualcoyotl Hernandez-Cruz
- **备注**: 6 pages, 4 figures. Accepted at IECBES 2026
- **摘要**: 由于散斑噪声、弱边界以及解剖结构尺度的巨大差异，胎儿心脏超声中小解剖结构的分割极具挑战性。本文提出了由软感兴趣区域（ROI）细化分支驱动的 ROI-TransUNet 框架，作为解码器侧的残差容量，专门用于提升少量弱结构的分割性能，同时不降低共享路径的效果。细化分支利用解码器特征、投影图像特征和粗略概率来定位最弱的结构，然后通过零初始化的残差头细化其 logit。我们在来自 FETUS 2026 挑战赛数据集的 1,000 张图像上进行了评估，临床团队排除了 106 张低质量图像，其余 894 张图像分为训练集（626）、验证集（89）和测试集（179）。ROI-TransUNet 达到了 $0.8007\pm0.0053$ 的 Dice 分数，比五次随机种子训练下的基线提升了 4.79%。召回率和精确度分别提高了 4.72% 和 3.26%，边界 Dice 提高了 6.45%，而 HD95 和 ASSD 分别降低了 1.92 和 0.65 像素。结果表明，解码器侧的软 ROI 细化为小结构分割提供了一种有效策略。代码开源地址：https://github.com/Ru1Wang05/Soft_ROI_Refinement
- **PDF**: https://arxiv.org/pdf/2612.27958v1

### Phase-specific evaluation of Virtual Preparation and Commissioning - Two industrial cases
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.29230v1
- **作者**: Anton Albo, Martin Fabian
- **备注**: 19 pages, 3 figures, to be published in CIRP Journal of Manufacturing Science and Technology
- **摘要**: 当在工业生产系统的实施项目中引入虚拟调试（VC）时，拟进行的验证工作需要与模型的准备以及生成的数字资产交付统筹考虑。这种更广泛的虚拟工程工作被称为虚拟准备与调试（VPC）。本文调查了沃尔沃汽车（Volvo Cars）的两个工业项目，以研究这些准备工作中的差异如何影响 VC 的结果。一个项目从最早的预研究阶段就包含了虚拟工作，并在采购文件中规定了验证和模型交付要求；在另一个项目中，承包商因可用的安装窗口缩短而引入了虚拟测试。通过对比两者的性能表现及技术范围，两个项目都按期完成了缩短后的安装计划，但第一个项目提供了更完整的验证报告并交付了可供买方复用的模型，而第二个项目在启动后需要更多的调试且模型留在承包商手中。基于这些案例，本文提出了一个特定阶段的需求框架，用于进一步的综合评估。
- **PDF**: https://arxiv.org/pdf/2612.29230v1

### Task-Specific Dynamic Control of Rydberg RF Receivers for Pulse-Delay Estimation
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.29171v1
- **作者**: Frédéric Munoz
- **备注**: 4 pages, 3 figures, 3 tables. Accepted for publication at the 21st European Conference on Antennas and Propagation (EuCAP 2027)
- **摘要**: 本文研究了用于里德伯（Rydberg）接收机中局部射频（RF）脉冲延迟估计的任务特定动态光学控制。研究采用了一个考虑光子 shot 噪声限制光学读取的四能级多普勒平均模型。利用射频局部振荡器在零中频接收微弱的高斯射频脉冲，并将信号振幅和相位视为干扰参数。在统一的 20 MHz 耦合上限约束下，独立优化了静态控制、正弦光功率调制以及开关保持（switch-and-hold）控制。在测试的 10 至 160 ns 执行器上升时间内，诊断扫描结果表明开关保持控制表现更优。对于 20 ns 的 10-90% 功率上升时间，开关保持控制将局部延迟克拉美-罗下界（Cramer-Rao bound）从 2.031 ns 降低到 1.150 ns，相对于独立优化的静态接收机，实现了 4.943 dB 的信息增益。
- **PDF**: https://arxiv.org/pdf/2612.29171v1

### On-the-fly Knowledge Distillation of Vision Foundation Models on Ultra-low-power MCUs
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.28663v1
- **作者**: Elia Cereda, Daniele Palossi
- **备注**: This work has been accepted for publication at DATE 2027. (c) 2027 EDAA
- **摘要**: 运行在克级机器人亚 100 mW 微控制器（MCU）上的小型视觉模型泛化能力较差，容易因环境漂移导致准确率下降。设备端微调可以缓解环境漂移，但需要在现场任务期间提供监督信号。本文提出了设备端知识蒸馏方案：在同一块超低功耗 GWT GAP9 MCU 上，运行于 1.07 Hz 的 23.77M 参数 DINOv3 视觉 Transformer（ViT）教师模型生成伪标签，用于实时微调运行于 140.6 Hz 的 98k 参数卷积神经网络学生模型。我们将 DINOv3 量化为逐 Token 缩放的 INT8 格式（与 FP32 相似度达 97%），并扩展了 GAP9 的部署工具链以支持学生模型训练。在无人机竞速真实门框检测数据集 PencilNet 上，设备端蒸馏使学生模型的平均准确率提升了 11.64 个百分点（从 46.21% 提升至 57.85%），接近真实标签微调的效果（58.14%），而设备端开销仅为 29.8 分钟和 148.27 焦耳。
- **PDF**: https://arxiv.org/pdf/2612.28663v1

### CAUSA: Tracing Uncertainty Requirements to Source Revisions in Multi-Model Architectures
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.28661v1
- **作者**: Johannes Mäkelburg, Maribel Acosta
- **备注**: 12 pages, 7 figures, 3 tables. Accepted at the 24th IEEE International Conference on Software Architecture (ICSA 2027). Authors' preprint
- **摘要**: 多模型架构通过不同团队拥有的相关模型来描述系统，组件属性的不确定性会沿关联路径传播。当不确定性超出规范要求时，一致性检查会检测到违规，影响分析也能识别出源头，但无法告知架构师哪个团队需要将哪些不确定性降低多少。我们提出了 CAUSA，允许团队声明限制架构量变化范围的不确定性要求。CAUSA 能够审计这些要求的矛盾与冗余，跨模型追溯每次违规至对应的源头和关联路径，量化每个源头的贡献，并判断源头不确定性的可允许修改是否能够满足要求。我们在 6 个 AADL 系统、2 个示范项目、11 个赛博物理系统及 74 个 Modelica 库系统上对 CAUSA 进行了评估，结果表明其审计能够检测到所有注入缺陷，并精确找出引发不确定性的核心源头。
- **PDF**: https://arxiv.org/pdf/2612.28661v1

--- 
## 📚 学科: `q-bio.*`
*学科总结：本期 `q-bio.*` 领域精选了 5 篇高质量论文。研究方向包括针对手写意图的脑机接口少样本跨天神经解码、大语言模型与人脑阅读脑电信号在结构维度的对齐机制分析、药物-靶点相互作用预测中的关系泛化瓶颈评估、针对冗余多通道时间序列的 ForceMixer 标记混合模型，以及基于几何感知多任务框架的抗体-抗原界面预测（EPIC）。*

### Few-Shot Cross-Day Neural Decoding of Attempted Handwriting
- **分数**: 7
- **链接**: https://arxiv.org/abs/2612.25948v1
- **作者**: Yue Chen, Menghan Li, Tatsuo S. Okubo
- **备注**: 30 pages, 7 figures. Accepted at NeurIPS 2026
- **摘要**: 皮层内脑机接口（iBCI）可以恢复运动和交流能力，但神经漂移会导致跨采集会话的性能下降，使频繁再校准变得沉重。本文在手写尝试的少样本神经解码基准 FALCON H2 上评估了跨天解码性能。我们对比了传统的联合训练方法与一种两阶段替代方案。首先，我们在不使用特定会话层的情况下，直接在汇总的会话数据上训练 GRU 解码器，极大地提升了对新会话的泛化能力，在不使用校准标签的情况下将词错误率（WER）从 26.99% 降至 12.10%。随后，我们冻结骨干网络，并使用 MAML 的变体优化紧凑输入对齐器的初始化，以进行快速会话自适应。仅需 3 个校准句子，该方法就达到了 7.41% 的 WER。结果表明，将骨干训练与元学习自适应解耦能够显著提升少样本神经解码的性能。
- **PDF**: https://arxiv.org/pdf/2612.25948v1

### Where Does the Alignment Lie? What Language Models and Reading Brains Actually Share
- **分数**: 6
- **链接**: https://arxiv.org/abs/2612.28320v1
- **作者**: Maria K. Tzevelekou, Alexandros Barmperis, George K. Matsopoulos
- **备注**: Accepted at the NewInML Workshop at NeurIPS 2026
- **摘要**: 语言模型能够预测阅读过程中记录的脑电信号，这常被解释为模型与人脑以相似方式处理语言。本文探究了究竟是模型的哪些特征促成了这种预测性对齐。我们在单词级别评估了 Pythia 和 Gemma-3 对自然阅读脑电数据（ZuCo 2.0）的预测，并使用稀疏自编码器（SAE）分解对齐信号，同时引入混淆控制与无语言基线。研究有三大主要发现：首先，不包含任何语言信息的“位置与词速”基线（PWR）预测脑电的效果不亚于所有被评估的模型；其次，在消除混淆因素控制后，显着原始得分最高的 Beta2 频段损失了 76% 的分值，说明表面效应主要反映的是词位置而非语言加工；第三，经过所有控制后保留下来的特征主要是结构性的（如句子边界和语法功能词）。因此，词级别的脑电-LLM对齐虽然真实且可解释，但其内容是结构性的而非语义性的，且并未超越无语言基线。
- **PDF**: https://arxiv.org/pdf/2612.28320v1

### Mechanism or Memorisation? Stress-Testing Relational Generalisation in Drug-Target Interaction Prediction
- **分数**: 6
- **链接**: https://arxiv.org/abs/2612.28193v1
- **作者**: Favour O. Igwezeke, Mary A. Adewunmi
- **备注**: Accepted at the NeurIPS 2026 Workshop: I Can't Believe It's Not Better (ICBINB): Failure Modes of AI in Biology
- **摘要**: 药物-靶点相互作用（DTI）模型通常在预留的相互作用上进行评估。我们提出了“关系支持”（Relational Support）评估方法，区分对单个药物/靶点的熟悉度与对它们相互关系的熟悉度。基于来自 BindingDB 的 1,584,215 个阳性相互作用，我们构建了一个包含 80,094 个相互作用的验证集，评估了三个 DTI 特征表示族（MoLFormer+ESM-2, ChemBERTa+ESM-2, Morgan指纹+ESM-2）。实验表明，高关系支持的阳性样本在平均精度指标上明显优于低关系支持的样本。近乎满分的“温启动”排名可能与缺乏关系支持区域中的系统性错误尾部共存。在 DTI 筛选中，评估关系层面的支持度有助于在实验优先级排序前识别出需要额外验证的已知对。
- **PDF**: https://arxiv.org/pdf/2612.28193v1

### ForceMixer: Interaction-Regulated Token Mixing for Redundant Multi-Channel Time Series
- **分数**: 6
- **链接**: https://arxiv.org/abs/2612.25973v1
- **作者**: Jun Ye, Yuting Li
- **备注**: Accepted at AAAI 2027. 9 pages, 3 figures, 5 tables
- **摘要**: 诸如脑电（EEG）、心电（ECG）等多通道时间序列通常由注意力机制架构进行建模。由于相邻及远处通道记录相似波形，产生了大量近乎重复的 Token，导致标准注意力机制将 Token 均匀化，稀释了关键通道携带的判别性证据。为此，我们受社会力模型启发提出了 ForceMixer。它将 Token 更新重构为受三种力作用的粒子系统：驱动力将 Token 约束在自身证据上，吸引力聚集相关 Token，斥力分离近乎重复的 Token，从而在保留全局上下文的同时避免局部证据被稀释。我们在六个多通道基准数据集上证明，ForceMixer 优于传统卷积和注意力模型，并在保持更高特征多样性的同时提供了可解释的归纳偏置。
- **PDF**: https://arxiv.org/pdf/2612.25973v1

### EPIC: Epitope-Paratope Interleaved Contact Learning for Antibody-Antigen Interface Prediction
- **分数**: 6
- **链接**: https://arxiv.org/abs/2612.23929v1
- **作者**: Yijingxiu Lu, Yin Li, Wuyu Yang, Xinyu Chen, Tianyuan Wang
- **备注**: accepted by NeurIPS 2026 AI4DD
- **摘要**: 仅凭序列预测抗体-抗原界面极具挑战性。我们提出了 EPIC，一个用于根据序列输入预测抗体-抗原接触面、抗体结合位点（paratope）和抗原表位（epitope）的几何感知多任务框架。EPIC 将预训练蛋白质语言模型表示与预测单体结构得到的序列几何信息结合，在推理阶段无需实验测定的三维结构。其几何感知交错交互模块结合了序列自注意力与局部距离、方向等几何自注意力，并利用接触门控交叉注意力促进特定抗体-抗原对的信息交换。EPIC 在 SAbDab2 和 AsEP 数据集上取得了最佳的接触 AUROC 与召回率，展示了将预训练序列表示与预测几何先验交错融合在联合预测界面中的强大能力。
- **PDF**: https://arxiv.org/pdf/2612.23929v1

--- 
## 📚 学科: `cs.*`
*学科总结：本期 `cs.*` 领域精选了 5 篇顶会（ICLR 2027）论文。研究突破包括稀疏自编码器（SAE）特征的可执行布尔函数标注、边缘端视频世界模型的缺陷自适应重锚定加速（DARC）、多模态大模型自进化学习中的证据锚定课程、结合 CRF 与扩散模型的联合离散扩散（JoDD），以及全双工口语对话模型中键值缓存（KV Cache）驱逐策略与优化（DuplexKV）。*

### Executable annotations of SAE features
- **分数**: 7
- **链接**: https://arxiv.org/abs/2612.29416v1
- **作者**: Aditya N. Singh
- **备注**: Accepted at ICLR 2027. Code: https://github.com/ansingh1214/feature-dissection
- **摘要**: 稀疏自编码器（SAE）特征在实践中通过大模型文本描述来使用。然而在自然发生率（$10^{-4}$）下重新评分时，LLM 生成的描述崩溃至 0.01-0.05 的 $F_1$ 分数，其描述的概念比特征实际发生率宽泛 40-200 倍。本研究表明，标注特征等价于在 Token 及其上下文的一热编码上学习一个布尔函数。我们在三个 GemmaScope 字典上通过在 (offset, token) 文字上学习单调线性阈值函数（LTF）来标注特征，并将其作为单 Token 检测器直接评估。该方法在自然发生率下的得分比 LLM 描述高出 5-24 倍，且能直接揭示多语言概念、模板文本与叠加态。在不需要 LLM 参与的情况下，单台 quad-GH200 节点仅需 7 小时即可完成 Gemma 字典中 14.7 万个特征的标注与评估。代码与标注已开源。
- **PDF**: https://arxiv.org/pdf/2612.29416v1

### Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring
- **分数**: 6
- **链接**: https://arxiv.org/abs/2612.29444v1
- **作者**: Umair Nawaz, Ufaq Khan, Abdelrahman M. Shaker, Muhammad Haris Khan, Salman Khan, Fahad Shahbaz Khan
- **备注**: Accepted at ICLR 2027
- **摘要**: 视频世界模型沿采样轨迹需要大量昂贵的神经网络评估。我们推出了缺陷自适应重锚定控制器（DARC），一种免训练的方法，每次新鲜评估都有双重用途：既作为预测完整模型输出的锚点，又作为被替换预测的误差反馈。DARC 利用潜在状态与时间步几何预测输出，并在累积曝光显示预测不可靠时重新锚定。它在跳过的步骤上不增加神经网络评估，保持原生调度与求解器不变。在四个世界模型家族和七个基准测试中，DARC 比以往缓存方法更快且更省电，在边缘级 Jetson AGX Thor 上实现了 2.4-3.0 倍的端到端加速，能耗降低 59-70%，在五种 GPU 平台上最高实现 3.8 倍加速且保持接近无损的质量。
- **PDF**: https://arxiv.org/pdf/2612.29444v1

### What to Trust, What to Learn: A Grounded Learning Curriculum for Self-Evolving Large Multimodal Models
- **分数**: 6
- **链接**: https://arxiv.org/abs/2612.29446v1
- **作者**: Ritesh Thawkar, Sara Ghaboura, Omkar Thawakar, Salman Khan, Fahad Shahbaz Khan, Jorma Laaksonen, Rao Muhammad Anwer
- **备注**: Accepted at ICLR 2027. Project page: https://mbzuai-oryx.github.io/Grounded-Self-Evolving-Curriculum/
- **摘要**: 在大型多模态模型的自进化范式中，提问者（Proposer）和解答者（Solver）在闭环中协作。我们揭示了两种失效模式：提问者偏见（奖励偏向无效任务）和解答者偏见（一致性监督强化了共同错误）。我们提出了一种基于证据定标的自进化课程：利用冻结的检测器将候选问题锚定在视觉证据上，构建受支持的答案集来替代解答者的共识。在 11 个标准基准上，该课程将 Qwen3.5-9B 的平均准确率从 75.58% 提升至 78.61%（CV-Bench 提升 4.85，MMBench 提升 4.80），并稳定提升了 Qwen2.5-VL-7B 和 Qwen3-VL-8B 的性能。
- **PDF**: https://arxiv.org/pdf/2612.29446v1

### Joint Discrete Diffusion
- **分数**: 6
- **链接**: https://arxiv.org/abs/2612.29437v1
- **作者**: Andreas Bjerregaard, Ole Winther
- **备注**: Accepted at ICLR 2027. Code: https://github.com/yhsure/joint-discrete-diffusion
- **摘要**: 离散扩散语言模型可以并行生成多个 Token，但在低步数下质量急剧下降。我们提出了联合离散扩散（JoDD），在冻结的扩散骨干网络上添加了一个小型线性链条件随机场（CRF）头，以实现对缺失 Token 联合分布的精确归一化、边缘化和采样。我们采用低秩上下文参数化和全显露（reveal-all）训练目标，克服了传统训练无法捕捉相邻 Token 依赖的瓶颈。在四个骨干网络（iLLaDA、Dream、MDLM 和 Duo）上，仅增加约 10 万参数的预测头即可在步数减半（吞吐量提升 1.9 倍）的情况下超越原生解码表现，人工评估也显著偏好 JoDD。
- **PDF**: https://arxiv.org/pdf/2612.29437v1

### DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models
- **分数**: 6
- **链接**: https://arxiv.org/abs/2612.29415v1
- **作者**: Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee
- **备注**: Accepted to ICLR 2027. Code: https://github.com/jungwon-choi/DuplexKV
- **摘要**: 全双工口语对话模型能同时听和说，导致键值（KV）缓存随会话时间不断增长。我们分析了 MiniCPM-o 4.5 和 Raon-SpeechChat 中的缓存占用情况，发现丢弃 Token 的代价取决于其时效性、注意力累积、内容归属（用户或智能体）。为此我们提出了 DuplexKV，这是一个轻量级 $L_0$-门控模块，在固定缓存预算下与骨干网络联合训练，结合推理时的注意力与时效性；并配合裁判驱逐微调（JET），利用 LLM 裁判对模型回答质量的评估来调优门控。在 Full-Duplex-Bench 的用户打断任务中，DuplexKV 取得了最高的裁判得分，且在长对话中优势更加明显。
- **PDF**: https://arxiv.org/pdf/2612.29415v1

--- 
## 📚 学科: `math.*`
_本周缺少高价值论文_

--- 
## 📚 学科: `astro-ph.*`
*学科总结：本期 `astro-ph.*` 领域收录了 5 篇天文学前沿论文。研究主题包括利用 Vera Rubin 望远镜与 Roman 望远镜在低红移（$z\lesssim 1$）波段对“小红点”（LRD）候选体的首次大面积搜索与形态分析、星系合并中核球引力势对超大质量黑洞生长的影响模拟、MIGHTEE 巡天极化数据第一版（DR1）发布、中等红移扩展紫外（XUV）盘星系候选体的搜寻，以及对经典 Be 星磁场上限的贝叶斯统计检视。*

### Rubin and Roman's First View of Little Red Dot Candidates at $z \lesssim 1$
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.29260v1
- **作者**: Sabrina Marcelo, Katie Auchettl, Tiziana Di Matteo, Mithi A. C. de los Reyes, Fatemeh Hafezianzadeh, Patrick LaChance, Rupert A. C. Croft, Claire McKee, Gourav Khullar, Shun Hatano
- **备注**: To be submitted to ApJL. Comments welcome! Sabrina Marcelo previously published under the name Sabrina Berger. 18 pages
- **摘要**: 低红移（$z\lesssim1$）“小红点”（LRD）天体的丰度对于检验其形成与演化机制至关重要。我们利用 Vera C. Rubin 天文台 DP2 数据在约 1500 deg² 的天区内进行了迄今最宽浅的低红移 LRD 候选体光度搜寻，共识别出 5,814 个致密候选体。在 Roman 望远镜对 20 个候选体的高分辨率成象中，14 个显示出扩展辐射，6 个仍未被解析。本研究给出了低红移 LRD 数密度的上限估计，展现了 Rubin 的大天区巡天与 Roman 的高空间分辨率结合的巨大潜力。
- **PDF**: https://arxiv.org/pdf/2612.29260v1

### The Role of the Bulge Potential in SMBH Growth during Galaxy Mergers
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.29174v1
- **作者**: Naomichi Yutani, Takayuki R. Saitoh
- **备注**: Accepted for publication in ApJ. 21 pages, 13 figures, 2 tables
- **摘要**: 我们对初始相同的星系进行了 40 次合并模拟，研究恒星引力势如何影响核区气体流入及超大质量黑洞（SMBH）的生长。结果表明，大质量核球模型在第一次近倾角过后再过近心点时能更好地保留核区气体盘，并引发后续剧烈的气体流入；而大质量星系盘模型由于潮汐扰动更容易破坏核区气体盘。SMBH 的质量增长并不随核球/盘质量比单调增加，大质量核球有助于保留气体供后期快速流入，但并不总是带来更大的最终质量增长。
- **PDF**: https://arxiv.org/pdf/2612.29174v1

### MIGHTEE polarization Data Release 1: A deep 1-GHz survey of extragalactic and Galactic polarization
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.29169v1
- **作者**: A. R. Taylor, S. Sekhar, L. Heino, J. M. Stil, L. Rudnick, S. Ranchod, M. Jarvis, F. Cavallero, W. Silima
- **备注**: 21 pages, 26 figures, to be published in MNRAS
- **摘要**: 本文介绍了 MeerKAT MIGHTEE 巡天在 XMM-LSS 和 COSMOS 天区的极化数据第一版（DR1）。在 18.77 deg² 天区内对 886-1510 MHz 频段的 117,669 个连续谱组件进行了法拉第旋转测量（RM）合成，噪声水平达到 ~2 μJy/beam。共检测到 1805 个极化辐射组件，其中约 27% 显示出法拉第复杂性。研究还揭示了银河系际介质转变相关的亚度级磁场反转。
- **PDF**: https://arxiv.org/pdf/2612.29169v1

### Astrosat UV Deep field VI: A search for XUV disk candidates at $0.45\lesssim z\lesssim0.65$
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.29003v1
- **作者**: Pushpak Pandey, Kanak Saha, Shyam N. Tandon
- **备注**: 17 pages, 12 figures, Accepted for Publication in The Astrophysical Journal
- **摘要**: 扩展紫外（XUV）辐射是星系盘持续生长的关键示踪信号。本文利用 AstroSat/UVIT 在 GOODS-South 天区的深场紫外图像，首次在红移 $z=0.45\text{--}0.65$ 范围内系统搜寻并识别出 10 个 XUV 盘星系候选体。通过正向建模拟合其紫外表面亮度轮廓并扣除 PSF 影响，精确测量了星系盘的标度长度，为研究宇宙演化历史中的星系盘生长迈出了重要一步。
- **PDF**: https://arxiv.org/pdf/2612.29003v1

### Does Magnetism Play by the Same Rules in Classical Be Stars?
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.28999v1
- **作者**: Patrick Stanley, Tali Natan, Véronique Petit, Coralie Neiner, Gregg Wade, Colin P. Folsom, Jonathan Labadie-Bartz, James MacDonald, Mary Oksala
- **备注**: 6 pages, 1 figure, Pre-print for LIAC42 conference proceeding to be published in Bulletin de la Société Royale des Sciences de Liège
- **摘要**: 大质量恒星磁场巡天（MiMeS）表明约 10% 的 O/B 型星具有强偶极磁场，但经典 Be 星中却尚未明确探测到磁场。本文通过贝叶斯统计方法重新分析了 MiMeS 中的经典 Be 星样本，计算了其磁场探测上限。通过结合合成恒星光谱与偏振数据模拟无发射线的情况，定量评估了 Be 星磁场探测难度，并探讨了 Be 星是否遵循与普通 B 型星相同的磁场规律。
- **PDF**: https://arxiv.org/pdf/2612.28999v1

--- 
## 📚 学科: `stat.*`
*学科总结：本期 `stat.*` 领域推介了 2 篇统计学与计算科学交叉的高质量论文。分别提出了应对高维多峰复杂后验分布采样的 NEEDLES 算法（应用于天文学凌星时间变分拟合），以及基于稀疏与密集检索共识锚定的重排序算法 AgreRank（基于经验 Copula 和极值理论进行了严格的统计学建模）。*

### NEEDLES: a Sampler for Extremely Multimodal Posteriors with Application to Transit Timing Variations and Beyond
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.28859v1
- **作者**: Sheng Jin, Mehdi Naqir, Hong-Fei Jia, Jian Jiao, Dong-Hong Wu, Ruoxi Zhang
- **备注**: Accepted for publication in Astronomy & Astrophysics. 12 pages, 8 figures, 2 tables
- **摘要**: 凌星时间变分（TTV）在拟合时因高维参数空间中极具多峰性的后验分布而非常困难。本文提出了 NEEDLES 采样算法，通过周期性振荡并行链的提议步长（proposal size），既能在局部峰值附近进行精细探索，又具备跳出局部极值以发现其他显著峰值的能力。我们在 TTV 数据和径向速度数据上验证了其有效性，证明其能够在单次运行中精确定位高维多峰分布的多个峰值。
- **PDF**: https://arxiv.org/pdf/2612.28859v1

### Consensus-Anchored Expansion for Noise-Resilient Re-ranking
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.27849v1
- **作者**: Nischal Subedi, Cencheng Shen
- **备注**: 24 pages. Extended version of a paper published at SIGIR 2026, with a statistical supplement. Code: https://github.com/Nischal1011/agrerank-retrieval
- **摘要**: 稠密检索器容易发生语义漂移，而稀疏检索器（如 BM25）容易遗漏同义改写。本文提出 AgreRank，利用稀疏与稠密检索的共识进行查询扩展。扩展版本补充了严格的统计学分析：将共识种子形式化为两个检索器经验 Copula 的联合上尾事件，证明了相关性富集可分解为两个似然比和类条件相关性比值。在 TREC DL 2021/2022 基准上，AgreRank 在不增加额外参数或训练的情况下显著超越了传统的重排序方法。
- **PDF**: https://arxiv.org/pdf/2612.27849v1

--- 
## 📚 学科: `econ.*`
*学科总结：本期 `econ.*` 领域推介了 1 篇数字经济学深入研究论文（Digital Privacy）。该研究建立了理论模型，定量探讨了数据驱动型与使用驱动型商业模式下企业收集与保护用户数据的激励博弈，并为数据隐私监管政策设计提供了理论依据。*

### Digital Privacy
- **分数**: 3
- **链接**: https://arxiv.org/abs/2612.25584v1
- **作者**: Itay P. Fainmesser, Andrea Galeotti, Ruslan Momot
- **备注**: 50 pages, 7 figures. Author accepted manuscript, including the online appendix
- **摘要**: 本文研究了数字企业收集和保护用户数据的经济激励。企业收集的数据能改进服务，但可能被第三方付费获取从而损害用户隐私。研究刻画了企业的收入模式如何塑造其最优数据策略：数据驱动型企业相比使用驱动型企业会收集更多数据并提供更高程度的数据保护。与社会最优策略相比，企业可能过度或不足地收集/保护数据。实现社会有效性需要结合“最低数据保护要求”与“按数据收集量征税”的双管齐下监管政策；研究同时证明仅关注数据保护的现行监管政策甚至可能损害消费者剩余和整体社会福利。
- **PDF**: https://arxiv.org/pdf/2612.25584v1