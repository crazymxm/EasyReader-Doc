# 🗓️ 周报 (2026-W44)

同步自EasyReader每周精选模块。
配合“导读+思维导图”功能阅读，效率提升80%。[立即体验EasyReader论文阅读](https://www.easyreader.com.cn/)
> 更新时间: 2026-11-01

--- 
## 📚 学科: `eess.*`
**学科总结**：
本期电气与系统科学（EES）领域的选文聚焦于控制理论、非线性建模及智能医疗信号处理。研究内容涵盖了行为学视角下的约束线性二次（LQ）控制框架、针对可分离非线性最小二乘问题的非渐进置信区域构建，以及基于智能手表的无创连续血压监测模型的泛化性与长期稳定性评估。总体展示了从基础控制理论到应用信号处理的最新进展。

### A Behavioral approach to Constrained Linear Quadratic Control: Feasibility and Optimality
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40542v1
- **作者**: Soutrik Bandyopadhyay, Debasattam Pal, Shubhendu Bhasin
- **备注**: Accepted for publication at IEEE Indian Control Conference 2027
- **摘要**: 本文在行为学方法框架下开发了一个约束线性二次（LQ）最优控制框架。与依赖状态-输入表示的传统推导不同，我们的方法将系统动力学和约束条件均视为轨迹层面的对象。系统通过核表示进行建模，而不等式约束则利用在无限维凸锥上定义的行为不等式来捕捉。利用二次微分形式（QDFs）对性能指标进行编码，我们将约束LQ问题制定为轨迹上的凸变分优化。通过使用 Gateaux 微分，我们推导了平稳性和互补性条件，并证明它们可以表示为一个增广行为系统，其对自治和可控子行为的唯一分解给出了所有最优约束轨迹的完整参数化。由此产生的条件构成了 Karush-Kuhn-Tucker (KKT) 框架的行为学对应形式。数值示例说明了不等式约束对最优行为的影响。该框架为约束最优控制提供了通用的轨迹层表示，并为闭环和数据驱动的扩展开辟了途径。
- **PDF**: https://arxiv.org/pdf/2610.40542v1

### Non-Asymptotic Confidence Regions for Separable Nonlinear Models
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.39549v1
- **作者**: Szabolcs Szentpéteri, Péter Kovács, Balázs Csanád Csáji
- **备注**: Accepted for publication at the 65th IEEE Conference on Decision and Control (CDC 2026)
- **摘要**: 本文研究了可分离非线性最小二乘（SNLLS）问题的鲁棒不确定性量化。我们提出了两种识别方法：(i) 残差扰动梯度（RPG）和 (ii) 全局拟合间隙（GFG），以构建针对线性及非线性参数的无分布联合置信区域。通过利用假定的噪声组不变性（例如对称性或可交换性），我们应用随机扰动（例如符号改变或排列）建立基于重采样和排序的区域。我们证明了这两种方法都能保证非渐进精确覆盖（一类错误率）。最后，我们通过两个数值实验展示了该构造：(i) 利用具有可调衰减率的 Laguerre 多项式识别广义有限冲激响应（GFIR）系统，以及 (ii) 拟合具有可变节点和宽度的高斯径向基函数（RBF）模型。
- **PDF**: https://arxiv.org/pdf/2610.39549v1

### Evaluating Generalization and Long-Term Stability of Smartwatch-Based Cuffless Blood Pressure Monitoring
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.39394v1
- **作者**: Hongda Huang, Xiao Peng, Xiaoyu Li, Shuailong Tang, Guangpu Zhu, Xiajiao Yang, Hongwei Li, Yelei Li, Yali Zheng
- **备注**: Accepted by the 2026 IEEE EMBS International Conference on Biomedical and Health Informatics (BHI 2026)
- **摘要**: 基于智能手表的无袖带血压（BP）监测是一种非常有前景的长期心血管管理低负担解决方案，但实际部署仍受到模型复杂度高、跨数据集泛化不确定以及长期跟踪稳定性证据不足的限制。本研究提出了一种高效的信号上下文门控融合网络（SCGBPNet），用于根据光电容积脉搏波（PPG）信号估计无袖带血压。SCGBPNet 通过自注意力机制整合信号层面的特征表示，并通过紧凑的门控融合模块进一步融入受试者特有的上下文信息。在 Aurora-BP 数据集上，SCGBPNet 取得了收缩压/舒张压（SBP/DBP）平均绝对误差（MAE）为 7.08/4.90 mmHg，而在私有智能手表数据集的内部验证中为 6.44/4.89 mmHg，表明内部验证差异较小。从 Aurora-BP 到智能手表数据集的跨数据集迁移将 MAE 增加至 8.98/6.47 mmHg，表明存在显著的跨数据集性能衰减。在长期稳定性方面，在超过一个月的随访期内，该方法表现出较低的周际性能波动和每天衰减率，显示出良好的稳定性。然而，当血压大幅偏离个体基线时，估计精度会下降。这些发现表明，仅凭良好的总体 MAE 不应被解释为具备部署就绪性能的证据。评估智能手表无袖带血压监测的实际可靠性，需要在数据集设置、血压范围和基线偏离水平上进行更系统化和分层的评估。
- **PDF**: https://arxiv.org/pdf/2610.39394v1

--- 
## 📚 学科: `q-bio.*`
**学科总结**：
本期定量生物学（q-bio）选文聚焦于计算生物学验证瓶颈、行为神经科学及认知智能评估基准。研究探讨了微生物代谢组学中“计算预测快于实验验证”的瓶颈现状、发布了针对斑胸草雀群体发声归因的多模态物理验证基准（V33DA）、提出了利用神经元生物学特征组织群体动力学跨被试泛化的新框架，以及建立了评估多模态智能体在交互式认知行为实验中表现的 CogArena 基准。

### The Verification Wall in Microbial Metabolomics
- **分数**: 6
- **链接**  https://arxiv.org/abs/2610.39914v1
- **作者**: Takahiko Koyama
- **备注**: 11 pages, 2 figures. Accepted at the AI for Science workshop (NeurIPS 2026). Code and data at https://github.com/tkoyama-keio/verification-wall-metabolomics
- **摘要**: 计算方法目前提出肠道微生物代谢物结构的速度超出了任何实验室的确认能力。我们认为验证而非生成才是核心约束条件，且更好的模型无法消除这一限制。要达到该领域自身的标准来确认一个结构，意味着必须手头拥有该分子。自动化虽然可以降低单个化合物的验证成本，但成本始终与结构数量成正比，无法在不同化合物之间平摊。目前有两种替代方案，但都无法消除该要求。计算机光谱预测是对候选结构进行排序而非确认，目前最强的模型在骨架划分基准上将正确结构排在第一位的概率仅为 33.5%。根据该领域的定义，任何依赖光谱相似性的分配都是在没有标准对照品的情况下做出的。微晶衍射确实能返回结构，但它需要化合物从微量混合物中结晶出来，这是一个完全不同而非更简单的难题。我们按验证难度对 10,645 个计算推断的代谢物结构进行了排序。根据分析，5% 至 37% 的结构尚未确定任何验证路线。这一分布反映的是阈值设置的位置，而非已测得的不可验证化合物数量，且无法获取的结构集中在最具推测性的条目中。由于肠道产生的化合物远多于任何数据库的记载，这些数字甚至低估了问题的严重性。HMDB 仅记录了已被认为值得编目的化合物，而结构生成器则完全不受限制。这一观点很容易被反驳：只需展示一条能像提出结构一样快速确认结构的路线。在有人做到之前，两个问题仍然悬而未决：无人知道如何使用永远过预算不足的验证资金，也无人知道生物学家能从一个从未被确认的结构中得出什么结论。
- **PDF**: https://arxiv.org/pdf/2610.39914v1

### Who Called? V33DA: A Physically Verified Multimodal Benchmark for Vocal Attribution in Zebra Finch Groups
- **分数**: 6
- **链接**  https://arxiv.org/abs/2610.38109v1
- **作者**: Maris Basha, Yuhang Wang, Xiaoran Chen, Longbiao Cheng, Luca Yapura, Anja T. Zai, Mathieu Salzmann, Richard Hahnloser
- **备注**: Accepted at NeurIPS 2026 (Evaluations and Datasets Track). 43 pages, 3 figures. Dataset: https://huggingface.co/datasets/songbirdini/v33da ; Code: https://github.com/marisbasha/v33da
- **摘要**: 确定动物群体中的哪位成员发出了声音以及声音在何处发出，是研究社会交流的核心，但极少利用物理验证的地面真值进行评估。现有资源要么仅定位声音而不识别发声者，要么从孤立的声音中识别个体而无需依赖 3D 候选几何结构。为了弥补这一空白，我们推出了 V33DA，这是一个以数据集为中心的多模态基准，用于社群斑胸草雀的空间发声归因：它包含 33,625 个经过验证的事件，耦合了 5 通道音频与三个摄像头视角、每个可见候选者的校准 3D 姿态以及跨越 10 个个体和三次实验的每只鸟无线电遥测数据。发声者身份根据佩戴在身上的加速度计导出的振动信号进行验证；该通道对基准模型隐藏，仅作为体表参考上限。在检测到发声且已知可见候选鸟的情况下，任务是选择发声者。我们在三种机制下进行评估：针对保留录音日期中熟悉鸟类的会话不重叠测试、针对新 cohort 的保留实验迁移测试，以及针对训练中未包含其发声的鸟类的留一个体评估。参考方法揭示了域内准确率与向未见过个体的迁移之间存在一致的差距：能够利用熟悉发声身份的方法在已知发声者上表现良好，但在未见过个体上急剧退化；而保留明确空间推理能力的候选感知方法则具有明显更好的迁移性。体表参考在各种机制下均保持接近完美，确认了加速度计验证标签的内部一致性。我们发布了包含固定协议和评估方法代码的 V33DA，以及未经评估的配套验证重叠发声事件集 V33DA++。
- **PDF**: https://arxiv.org/pdf/2610.38109v1

### Neuronal Identity as an Organizational Basis for Analyzing Neural Population Dynamics
- **分数**: 6
- **链接**  https://arxiv.org/abs/2610.36745v1
- **作者**: Seungjae Han, Joshua Yedam You, Soi Kim, Minho Eom, Jinho Park, Seunghee Park, Byeongwook Lee, Young-Gyu Yoon
- **备注**: Accepted at NeurIPS 2026
- **摘要**: 单个神经元表现出多样的分子、形态和电生理特性，这些特性决定了它们在神经网络中的独特作用。尽管这些多模态特征在不同个体之间广泛共享，但它们在分析神经群体动力学中仍是未被充分利用的信息源。我们断言，这些共享的生物学属性为关联不同受试者和记录会话之间的神经动力学提供了共同参考。我们的框架利用这种结构，根据生物学属性将神经元路由到潜在组中，并通过组级表示分析群体动力学。由于这些分配锚定在跨受试者保持一致的生物学特性上，因此学习到的组织结构支持向未见过的动物迁移，而无需重新训练或建立神经元级别的对应关系。我们在幼年斑马鱼的全脑钙成像和小鼠视觉皮层的大规模电生理数据上评估了该框架。在这两个物种和记录模态中，该框架在神经解码和流形分析方面均达到了最先进的性能：它实现了对行为和刺激标签更优的解码，同时在未见过的数据上更好地保持了潜在轨迹的时间一致性和局部几何结构。实验表明，提供生物特征不仅提高了基线性能，而且我们提出的框架通过使用这些特性显式地构建群体结构（而非仅仅视其为辅助输入），取得了更强的效果。这些结果共同表明，按多模态生物特征组织神经群体为跨受试者和记录会话泛化群体动力学提供了一个有前景的框架。
- **PDF**: https://arxiv.org/pdf/2610.36745v1

### CogArena: Benchmarking Multimodal Agents on Interactive Behavioral Experiments
- **分数**: 6
- **链接**  https://arxiv.org/abs/2610.36484v1
- **作者**: Kianté Fernandez, Caitlin Chen, Jialu Zhou, Bartek Sadowski, Anthony C. Miceli, Ian Krajbich
- **备注**: 28 pages, 4 figures, 11 tables. Accepted at NeurIPS 2026 (Evaluations & Datasets Track). Code: https://github.com/kiante-fernandez/CogArena. Leaderboard: https://cog-arena.vercel.app
- **摘要**: 关于大语言模型认知能力的断言通常是通过将行为范式转化为文本提示词来测试的，这绕过了人类受试者实际参与实验时所面对的视觉界面和时间压力。同时，AI 智能体现在可以完成在线行为任务并产生类似人类的数据，这引发了关于社会和行为科学中在线数据集日益面临数据污染风险的担忧。我们推出了 CogArena，这是一个包含社会和行为科学中十个实验范式的基准。智能体通过标准网页浏览器完成实验，使用与在线人类受试者相同的视觉刺激和交互界面。三层评分程序用于评估智能体是否完成了任务、其操作的准确度，以及其数据是否表现出每种范式在人类身上稳健产生的行为特征。通过在四个多模态模型上（每个任务运行十次）的测试，我们发现完成实验与重现其行为特征是两回事。许多会话未能完成，而在完成的会话中，模型可靠地重现了部分特征，但对其他特征则完全无法重现。CogArena 提供了任务、评分代码和公开排行榜，以供提交新模型。
- **PDF**: https://arxiv.org/pdf/2610.36484v1

--- 
## 📚 学科: `cs.*`
**学科总结**：
本期计算机科学（CS）领域的论文涵盖了图像生成、异常检测、目标重识别、具身智能及医疗图像分割质控。主要创新包括解耦全局注意力与频域细节的高效 Transformer 架构（SpecSlot）、基于视觉语言模型的无训练单次零样本异常检测（RADIOlogy）、应对真实复杂场景的行李跨视角重识别研究、结合符号先验与神经网络的长时动作预测框架（SymAnt），以及用于牙科分割校准盲区诊断的无监督质量保证引擎（HUS-QA）。

### Read, Allocate, Route: Role-Coupled Tokenization for Pixel-Space Generative Transformers
- **分数**: 4
- **链接**  https://arxiv.org/abs/2610.40647v1
- **作者**: Jiongfan Yang, Weichen Fan, Haiwen Diao, Zhongang Cai, Ziwei Liu
- **备注**: 22 pages, 10 figures; under review at ICLR 2027
- **摘要**: 像素空间生成式 Transformer 通常在每个图像块上使用一个 Token，因此捕获更细致的细节需要更多的 Token，从而使全局注意力机制的计算成本极其昂贵。我们观察到，更细致的细节并不一定需要更多的全局通信：低频结构受益于全局交换，而高频细节可以在局部建模。基于这一洞察，我们提出了 SpecSlot，一种像素空间整流流（rectified-flow）Transformer，它将输出细节与全局注意力序列的长度解耦。SpecSlot 将每个空间锚点扩展为多个槽位（slot），每个槽位分配一组不重叠的 DCT 系数频带；这实现了锚点密度与光谱细分的解耦。每个锚点中只有最低频的槽位参与全局注意力，而所有槽位都在局部进行交互。这使得模型能够在不扩大全局序列长度的情况下增加光谱细节。空间头还对光谱预测添加了局部修正，同时生成状态、目标和损失函数仍维持在像素空间。在 ImageNet-256 上，SpecSlot 在计算量匹配的情况下收敛更快且达到了与 JiT 相当的 FID。在 ImageNet-512 上，SpecSlot 在 FLOPs 减少 3.9% 的情况下将 FID 提升了 2.84，且在计算成本降低 38.2% 的情况下距离 JiT-B/16 仅差 0.69 FID。在文生图任务中，SpecSlot 在 DPG-Bench 上超越 JiT-B/8 1.06 分，且前向传播成本降低了 40.6%。
- **PDF**: https://arxiv.org/pdf/2610.40647v1

### RADIOlogy: A Single-Pass Approach to Training-Free Zero-Shot Anomaly Detection
- **分数**: 4
- **链接**  https://arxiv.org/abs/2610.40580v1
- **作者**: Joaquín Figueira, Giacomo D'Amicantonio, Egor Bondarau
- **备注**: Accepted to WACV 2027. Code available at https://github.com/jacomof/RADIOlogy
- **摘要**: 目前的零样本异常检测方法通常依赖复杂的提示学习技术或计算昂贵的滑动窗口策略，以实现精细的视觉对齐从而检测小尺度异常。这种依赖源于标准 CLIP 架构的根本局限性，即 [CLS] Token 注意力和空间 Patch 池化难以捕捉微小、局部的异常特征。虽然提示学习方法旨在弥补这一差距，但它们通常需要来自辅助数据集的大量真实分割掩码，而这在专业领域中往往难以获取。在本文中，我们展示了视觉语言模型中多头注意力池化的一种涌现特性：即插即用且出色的零样本异常定位与检测。我们将此特性转化为一种单次前向（single-pass）异常检测技术 RADIOlogy，它不需要密集的窗口化执行，性能显著优于其他免训练基线。该方法依赖于一种简单的对比评分方式，比较视觉特征与一组正常和异常提示词之间的平均相似度。此外，我们利用 RADIO 模型的凝聚特征，使用密集异常精炼流水线增强了像素级异常分割。最后，我们证明了免训练零样本异常检测这一视觉语言模型家族只需微小修改即可成功应用于医疗领域。
- **PDF**: https://arxiv.org/pdf/2610.40580v1

### Luggage re-identification: A study of strategies towards a real-world application
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40643v1
- **作者**: Quentin Dhôte, Romaric Audigier
- **备注**: 7 pages, 4 figures, 5 tables. Accepted at The 2026 IEEE International Conference on Content-Based Multimedia Indexing (IEEE CBMI)
- **摘要**: 行李重识别（ReID）是视频监控中用于法医、安全或边境管理（可疑或遗留行李识别）以及行李管理（失物招领）的关键任务。它能够在机场、火车站和边境口岸等复杂环境中，关联跨不相连摄像头视角的同一行李的观测结果。虽然现有的方法主要关注在相对干净的条件下基于外观的裁剪图像匹配，但真实世界场景的特征是频繁的遮挡、杂乱背景和拥挤人群，这些会显著降低性能。然而，利用来自不同视频流的多镜头和多视角互补性的策略却被忽视了。在本文中，我们研究了一个端到端流水线的策略，该流水线运行于多个视频流中以检测和重识别行李。我们在真实世界环境中获取的基准数据集上评估了不同变体，以解决选择和合并同一行李的不同视角与镜头，以及在不同环境数据集上训练以提高实际应用中整体 ReID 性能的问题。
- **PDF**: https://arxiv.org/pdf/2610.40643v1

### SymAnt: Grounding Long-Horizon Action Anticipation with Adaptable Symbolic Priors
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40632v1
- **作者**: Fnu Aryan, Yaqi Xie, Joseph Campbell, Woojun Kim, Kwonjoon Lee, Hossein Nourkhiz Mahjoub, Ehsan Moradi-Pari, Katia Sycara, Simon Stepputtis
- **备注**: Accepted to WACV 2027. 18 pages (8-page main paper, references, and supplementary appendix), 6 figures, 9 tables. Project page: https://aryanmangal769.github.io/symant/
- **摘要**: 随着机器人和智能系统越来越多地与人类交互，它们必须仅凭简短的观察就能预测长序列的未来动作。纯神经网络模型通常需要大量的观察才能预测未来动作，且难以解释和调整，而符号先验提供了一种结构化的替代方案。为此，我们提出了 SymAnt，一种新型神经符号方法，它将神经网络的表达能力与场景和知识图谱的结构化推理相统一。给定一段简短视频，SymAnt 在两个图谱上执行联合搜索以构建符号上下文，实现对空间关系、物体属性、可供性（affordances）和关联动作的统一推理。该符号上下文作为先验用于迭代精炼过程，从而渐进式地生成和改善未来动作序列。通过将预测锚定在符号上下文中，SymAnt 以参数高效的方式从短观察窗口预测长时动作，同时允许用户直接编辑底层知识以调整预测而无需进一步训练。通过实验，我们在五个不同的数据集（Breakfast, 50 Salads, EPIC-KITCHENS, EGTEA Gaze+, 以及 Assembly101）上证明了 SymAnt 的有效性，特别是在仅有短观察上下文可用时。
- **PDF**: https://arxiv.org/pdf/2610.40632v1

### Beyond Ground Truth: A Heuristic Unsupervised Quality Assurance Engine for Diagnosing Calibrational Blindness in Dental Segmentation
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40587v1
- **作者**: Fatematuj Johura Mim
- **备注**: Accepted at 11th IEEE Asia-Pacific Conference on Computer Science and Data Engineering (IEEE CSDE 2026), Cox's Bazar, Bangladesh. Copyright 2026 IEEE. 5 pages, 5 figures, 3 tables
- **摘要**: 在实际临床环境中，使用深度学习方法进行的牙科 X 射线图像分割存在可靠性问题。即使分割质量很差，深度学习模型对其预测也表现出高置信度（校准盲区）。此外在实际使用中，医生并没有真实标注（ground-truth）掩码来检查预测准确性。为了解决这个问题，我们提出了一个名为 HUS-QA 的简单质量检查引擎，包含三个阶段。我们在 PRAD（根尖周牙科 X 射线）数据集上对其进行训练，构建了我们的 SimCLR 自监督 ResNet-18 U-Net 模型，该模型生成分割掩码并评估其质量。我们的 HUS-QA 可以在没有 Ground-truth 掩码的情况下检查分割掩码质量。预测置信度、边缘锐度、形状连通性和面积大小惩罚是本研究考虑的简单指标。结果显示标准的置信度方法失效（r = -0.1394, p = 1.7864e-3, ROC AUC = 0.4275）。相比之下，我们的 HUS-QA 与实际 Dice 分数表现出正相关性（r = 0.4647, p = 3.7510e-28），并取得了 0.8405 的强 ROC-AUC。因此，HUS-QA 可以作为临床质量控制的实用工具。
- **PDF**: https://arxiv.org/pdf/2610.40587v1

--- 
## 📚 学科: `math.*`
**学科总结**：
本期数学（Math）领域的选文探讨了控制理论与变分优化的交叉应用。论文在行为学方法框架下对约束线性二次（LQ）最优控制问题进行了深入研究，利用二次微分形式（QDFs）与 Gâteaux 微分推导了 KKT 条件的行为学对应形式，为轨迹层面的约束控制提供了完整的理论参数化表示。

### A Behavioral approach to Constrained Linear Quadratic Control: Feasibility and Optimality
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40542v1
- **作者**: Soutrik Bandyopadhyay, Debasattam Pal, Shubhendu Bhasin
- **备注**: Accepted for publication at IEEE Indian Control Conference 2027
- **摘要**: 本文在行为学方法框架下开发了一个约束线性二次（LQ）最优控制框架。与依赖状态-输入表示的传统推导不同，我们的方法将系统动力学和约束条件均视为轨迹层面的对象。系统通过核表示进行建模，而不等式约束则利用在无限维凸锥上定义的行为不等式来捕捉。利用二次微分形式（QDFs）对性能指标进行编码，我们将约束 LQ 问题制定为轨迹上的凸变分优化。通过使用 Gateaux 微分，我们推导了平稳性和互补性条件，并证明它们可以表示为一个增广行为系统，其对自治和可控子行为的唯一分解给出了所有最优约束轨迹的完整参数化。由此产生的条件构成了 Karush-Kuhn-Tucker (KKT) 框架的行为学对应形式。数值示例说明了不等式约束对最优行为的影响。该框架为约束最优控制提供了通用的轨迹层表示，并为闭环和数据驱动的扩展开辟了途径。
- **PDF**: https://arxiv.org/pdf/2610.40542v1

--- 
## 📚 学科: `astro-ph.*`
**学科总结**：
本期天体物理学（astro-ph）领域的选文涵盖了高红移星系团、超大质量黑洞演化、恒星-行星系统动力学、巨型科学基础设施及中子星物态方程等方向。研究成果包括：解析高红移 X 射线腔在宇宙微波背景下的物理可见性准则、评估黑洞基本平面在超大质量端的辐射溢出证据、揭示类太阳恒星倾角在时空维度上的倾角演化特征、欧洲 Exascale 计算基础设施 SPECTRUM 技术蓝图，以及探究中子星内 Δ 重子共振对引力波旋进信号的影响。

### The Conditional CMB Visibility of High-Redshift X-Ray Cavities in Galaxy clusters
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40610v1
- **作者**: Ramananda Santra, Samik Mitra
- **备注**: 11 pages, 3 figures. Accepted for publication in ApJ. Comments are welcome
- **摘要**: 在高红移下，宇宙微波背景（CMB）既冷却相对论性轻子，又为逆康普顿（IC）X 射线辐射提供种子光子。这两种效应直接将气泡的粒子成分与用于识别空腔的软 X 射线凹陷联系起来。我们推导了一个物理标准，将轻子冷却、气泡体积、焓演化和 0.5--2 keV X 射线可见性联系起来，同时将 X 射线凹陷的内在填充与依赖于探测器的空腔恢复区分开来。对于用谱指数 $s=2.5$、最小洛伦兹因子 $100\leqγ_{\min}\leq1000$ 以及最大洛伦兹因子 $γ_{\max}=10^5$ 的幂律描述未冷却轻子群体，测试高红移星系团 SPT-CL J2215$-$3537 测得的大气需要辐射轻子中 0.6--1.2% 的压力来填补软波段亏损。在测试的 $s$、$γ_{\min}$ 和大气特性的完整范围内，所需的份额为 0.2--3.7%。相对于在相同压力下完全相同的绝热气泡，该成分的完全丧失使焓降低不到 3%。相比之下，$γ_{\min}=10$ 且 $s=3$ 的低截止控制组需要 18.9%，这表明受约束较差的低能光谱是主要的物理不确定性。对于固定的大气和光谱，所需份额按 $(1+z)^{-4}$ 缩放。压力下降轨迹表明，在焓亏损保持在 0.4% 以下的同时，X 射线亏损可以跨越设定的检测阈值；这种转变的时间取决于假定的压力历史。因此，高红移空腔的可见性取决于周围的大气和承载压力的粒子光谱。该标准为特定仪器的恢复分析提供了物理基础。
- **PDF**: https://arxiv.org/pdf/2610.40610v1

### The unresolved high-mass frontier of the black hole Fundamental Plane
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40606v1
- **作者**: Ramananda Santra, Samik Mitra, Shahram Abbassi
- **备注**: 17 pages, 7 figures. Accepted for Publications in PASP
- **摘要**: 吸积黑洞遵循将无线电和 X 射线辐射强度与黑洞质量联系起来的“基本平面”（FP）关系，但该关系在超过 $\sim10^{10}\,\Msun$ 的超大质量区段是否发生改变仍未解决。最亮星系团主星（BCG）提供了进入该区段的最直接途径，尽管早期关于射电辐射增强的断言主要依赖于非均匀的核测量和从宿主星系代理推断的黑洞质量。我们利用具有直接动力学质量测量的星系重新校准了前向 FP，并利用现有的 BCG 数据重新评估了高质量射电过量的证据。我们发现，基于归档代理质量的样本不能唯一地确立这种过量，因为推断出的信号对样本的质量校准和射电选择特性仍然敏感。使用模拟观测计划，我们进一步证明，从现有观测中测得的预测宽度使得当前样本难以检测和定位高质量过渡区。因此，现有数据没有为 FP 存在独立的高质量分支提供令人信服的证据。解决这个问题需要一个大幅扩大、均匀选择的星系样本，这些星系需具有直接测量的黑洞质量以及匹配的（最好是准同时的）核无线电和 X 射线测量。对数十个直接质量系统进行针对性的试点观测，将是确立所需精度是否可实现的关键第一步。
- **PDF**: https://arxiv.org/pdf/2610.40606v1

### Mapping Stellar Obliquity Across Space and Time
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40527v1
- **作者**: Lauren I. Biddle, Brendan P. Bowler
- **备注**: Accepted for publication in The Astronomical Journal
- **摘要**: 恒星自转角动量矢量与行星公转角动量矢量之间的夹角——恒星倾角（Stellar Obliquity）——编码了行星系统的初始条件和动力学历史。倾角随轨道距离的变化可能源于原始盘结构（例如内区和外区错配的破裂或弯曲的原行星盘），也可能源于随后与行星或外部扰动源的动力学相互作用。因此，对比不同轨道距离下的倾角可以探究这些过程的空间印记，而跨年龄的对比则能约束其时间演化。为了测试空间和时间维度上倾角演化的特征，我们对比了 114 颗单类太阳恒星的恒星自转倾角与轨道倾角，这些恒星跨越了探索不同轨道距离和年龄机制的四个样本：49 个原行星盘系统、24 个残余盘系统、21 个热木星前身（Warm Jupiter）系统和 20 个热木星（Hot Jupiter）系统。我们发现原行星盘系统的最小对齐不良率（Misalignment Rate）为 $33^{+7}_{-6}$%，残余盘系统为 $21^{+9}_{-7}$%，Warm Jupiter 系统为 $23^{+10}_{-8}$%，Hot Jupiter 系统为 $20^{+9}_{-8}$%。在所有样本中，这些变化率在 1$σ$ 误差内保持一致。最小倾角分布在轨道分离或系统年龄上均未表现出显著变化，这表明类太阳恒星的恒星倾角可能在形成时就已基本确定，后续在空间和时间上的演化非常有限。这些结果表明，形成后的倾角演化要么发生频率较低、要么仅限于微小的角度错配，或者被限制在本文未探讨的参数空间区域（如具有紧密恒星伴星系统、热宿主星、小行星以及长周期巨行星系统）。
- **PDF**: https://arxiv.org/pdf/2610.40527v1

### SPECTRUM: A Strategic Framework and Technical Blueprint for European Exascale Research Data and Compute Infrastructure
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40493v1
- **作者**: Sergio Andreozzi, Stefano Bagnasco, Florian Berberich, Tommaso Boccali, Concezio Bozzi, Luis Cifuentes, Luca dell'Agnello, Amaël Ellien, Chiara Ferrari, Luciano Gaido, Maria Girone, Hanno Holties, Hans-Christian Hoppe, Valentin Jay Blanchard, Corentin Lefevre, Kristen Lutz, Andrea Manzi, Shan Mignot, Raymond Oonk, Xavier Salazar Forn, David Southwick, John Swinbank, Jeff Wagg, Eric Wulff
- **备注**: 8 pages, 3 figures, 2 tables. Preprint of a paper submitted to the proceedings of the 28th Conference on Computing in High Energy and Nuclear Physics (CHEP 2026), to be published in EPJ Web of Conferences
- **摘要**: 高亮度大型强子对撞机（HiLumi LHC）、平方公里阵列天文台（SKA）和 LOFAR 2.0 将在未来十年内推动高能物理（HEP）和射电天文（RA）迈向 EB 级（Exabyte）数据规模，这超出了当下基础设施的能力。SPECTRUM 项目基于相同的证据链做出了两份文档响应。一份《技术蓝图》将欧洲计算与数据连续体描述为能力图谱，巩固了 HEP、RA 及相关用例中发现的差距，并在八个领域提出了技术行动建议。一份《战略研究、创新与部署议程》（SRIDA）在四个支柱中组织了 13 个优先事项，将它们映射到投资领域和欧洲资助工具，并根据三个大科学装置的时间表在路线图上进行了阶段划分。本文由这两份文档的编辑和贡献者撰写，总结了这两份文档、它们的咨询方法以及 SRIDA 预期产生的影响。
- **PDF**: https://arxiv.org/pdf/2610.40493v1

### Influence of $Δ$ resonances in hyperonic neutron stars on gravitational-wave inspiral signatures
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.40441v1
- **作者**: Athira S., Vivek Baruah Thapa, Monika Sinha
- **备注**: 16 pages, 7 figures. Accepted for publication in Phys. Rev. D
- **摘要**: 中子星内部高密物质的组成仍存在不确定性，其中非奇异 $Δ$ 重子共振的可能出现是理论不确定性的重要来源。在这项工作中，我们在基于 DDME2 参数化的密度依赖相对论均值场框架内，研究了包含 $Δ$ 重子的超子中子星的引力波特征。在该框架下，重子之间通过介子相互作用。对于 $Δ$ 重子，其相互作用至今尚不确定。我们研究了在 \(x_{σΔ}-x_{ωΔ}=0.2\) 约束下，标量和矢量 $Δ-$介子耦合的变化如何改变潮汐特性和旋进引力波信号。我们发现，$Δ-σ$ 耦合允许的变化会导致中子星潮汐特性的显著改变，这反过来在引力波波形中留下独特的印记，特别是在其频率演化、累积相位和应变振幅方面。这些波形差异是通过潮汐可变形性的变化产生的，并非 $Δ$ 共振的唯一特征。因此，在采纳的高密物质框架下，未来的引力波观测可能会约束 $Δ-$介子耦合，但这受制于与其他替代物态方程（EOS）模型的简并性。
- **PDF**: https://arxiv.org/pdf/2610.40441v1

--- 
## 📚 学科: `stat.*`
**学科总结**：
本期统计学（Stat）领域论文聚焦于高维数值积分、深度强化学习无线通信优化以及非线性模型的不确定性量化。主要成果包括借助反射扩散模型在有界凸域上实现的高维蒙特卡洛积分算法、用于 RIS 辅助无线通信无盲区被动波束赋形的深度 Q 学习框架，以及针对可分离非线性模型构建无分布假设非渐进置信区域的统计推断方法。

### Numerical Integration on Bounded Domains via Learned Reflected Diffusions
- **分数**: 4
- **链接**  https://arxiv.org/abs/2610.40499v1
- **作者**: Kirill Korolev, Artur Goldman, Timofei Gritsaev, Tigran Ramazyan, Nikita Morozov
- **备注**: NeurIPS 2026 STODY Workshop (Oral)
- **摘要**: 我们研究了有界凸域上的高维积分问题。给定一个非负被积函数 $r$，目标是在 $D\subset\mathbb R^d$ 上估计 $Z=\int_{D}r(x)\,\mathrm dx$。标准拟蒙特卡洛方法无法使其评估点适应被积函数，而有效的重要采样则需要一个能够捕捉其浓缩特性的提议分布（Proposal）。学习型扩散采样器可以提供这样的提议分布，但现有方法建立在 $\mathbb R^d$ 上，无法满足区域约束 $x\in D$。相反，我们从构造上始终保持在 $D$ 内的反射动力学构建提议分布。反射扩散逐渐将目标分布转化为 $D$ 上的均匀分布，并训练一个神经网络得分模型来逆转这一过程。反射扩散的测度变换公式给出了一个没有额外边界项的训练目标以及 $Z$ 的无偏重要采样估计量。对于重参数化梯度可能未定义或无信息的非光滑被积函数，我们在反射前利用高斯提议密度推导了训练梯度的 REINFORCE 估计量，而无需评估反射转移密度或对 $r$ 求导。我们在多个合成目标和真实世界问题上进行了评估，展示了所提方法的优异性能，以及随问题维度和蒙特卡洛估计所用点数增加的良好扩展性。
- **PDF**: https://arxiv.org/pdf/2610.40499v1

### Deep Reinforcement Learning for Blind Passive Beamforming in RIS-Assisted MIMO Systems
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.39827v1
- **作者**: Oumaïma Bounhar, Thomas Chêne, Ghaya Rekaya-Ben Othman, Oussama Damen
- **备注**: Accepted at AIxNET 2026. 6 pages. Copyright may be transferred to IEEE after publication, after which this version may no longer be accessible
- **摘要**: 可重构智能表面（RIS）是通过控制信号传播来改善毫米波（mmWave）通信的一种非常有前景的解决方案。然而，由于高维搜索空间和信令开销，选择最佳 RIS 配置仍然极具挑战性。我们提出了一种用于盲被动波束赋形的深度强化学习（DRL）框架，其中深度 Q 学习（DQL）智能体在没有信道状态信息的情况下，通过仅探测少量码字来学习自适应策略以选择近乎最优的 RIS 配置。结果表明，我们的方法在收敛性、性能和开销降低方面均优于 Q 学习（QL）和传统基线。
- **PDF**: https://arxiv.org/pdf/2610.39827v1

### Non-Asymptotic Confidence Regions for Separable Nonlinear Models
- **分数**: 3
- **链接**  https://arxiv.org/abs/2610.39549v1
- **作者**: Szabolcs Szentpéteri, Péter Kovács, Balázs Csanád Csáji
- **备注**: Accepted for publication at the 65th IEEE Conference on Decision and Control (CDC 2026)
- **摘要**: 本文研究了可分离非线性最小二乘（SNLLS）问题的鲁棒不确定性量化。我们提出了两种识别方法：(i) 残差扰动梯度（RPG）和 (ii) 全局拟合间隙（GFG），以构建针对线性及非线性参数的无分布联合置信区域。通过利用假定的噪声组不变性（例如对称性或可交换性），我们应用随机扰动（例如符号改变或排列）建立基于重采样和排序的区域。我们证明了这两种方法都能保证非渐进精确覆盖（一类错误率）。最后，我们通过两个数值实验展示了该构造：(i) 利用具有可调衰减率的 Laguerre 多项式识别广义有限冲激响应（GFIR）系统，以及 (ii) 拟合具有可变节点和宽度的高斯径向基函数（RBF）模型。
- **PDF**: https://arxiv.org/pdf/2610.39549v1

--- 
## 📚 学科: `econ.*`
**学科总结**：
本期经济学（Econ）领域的选文聚焦于机器学习、博弈论与农业经济决策的交叉研究。研究涵盖了基于梯度的学习算法在离散贝叶斯博弈（如第一价格拍卖）中的收敛机制，提出了贝叶斯半粗糙相关均衡（BSCCE）概念；同时探讨了农业机器学习决策中由于模型同质化（Monoculture）引发的系统性社会损失与风险分散策略。

### Simultaneous Gradient Learning in First-Price Auctions
- **分数**: 6
- **链接**  https://arxiv.org/abs/2610.38487v1
- **作者**: Janik Bürgermeister, Julius Durmann, Martin Bichler, Mete Şeref Ahunbay, Bary Pradelski, Marco Scarsini
- **备注**: accepted for publication at NeurIPS 2026
- **摘要**: 我们研究了离散贝叶斯博弈中的均衡学习，以第一价格拍卖作为私有信息下基于梯度学习动力学的测试平台。虽然对称独立私有价值模型在连续极限下允许唯一的贝叶斯相关均衡（BCE），但基于梯度的学习器的标准收敛保证并不适用：传统的无悔理论预测仅收敛到贝叶斯粗糙相关均衡（BCCE），即使在精细离散化下，BCCE 仍可能很大且远离竞争均衡。为了弥合这一差距，我们引入了贝叶斯半粗糙相关均衡（BSCCE）的概念，该均衡概念通过将偏离限制为与投影梯度动力学一致的保持概率变换来精炼 BCCE。我们给出了具有多项式数量变量和约束的 BSCCE 的线性规划表征，并建立了包含层级关系 $BCE \subseteq BSCCE \subseteq BCCE$。我们的主要发现是，随着贝叶斯博弈离散化的精细化，BSCCE 集合在许多情况下会收缩。即使对于 BCCE 无法浓缩的先验分布，BSCCE 多面体的直径也会缩小趋近于零，表明收敛到连续博弈中唯一的贝叶斯-纳什均衡。这些结果为在离散贝叶斯博弈中观察到的基于梯度的学习的鲁棒性给出了理论解释，表明这些动力学选择的均衡集合比标准无悔理论所预测的要小。
- **PDF**: https://arxiv.org/pdf/2610.38487v1

### Algorithmic Monoculture in Machine Learning-based Site-Specific Fertilizer Recommendation
- **分数**: 6
- **链接**  https://arxiv.org/abs/2610.36941v1
- **作者**: Abdelghani Belgaid
- **备注**: Accepted at the NeurIPS 2026 Workshop on Economics for Machine Learning (EconML)
- **摘要**: 尽管机器学习推荐模型通常被部署给相互关联的决策者，但评估时通常一次只评估一个模型。对于连续的 NPK 氮磷钾肥料处方，相关误差会在不同农场之间累积并产生系统性成本。一个包含共享与农场特有推荐误差的模型将期望社会损失与模型采用份额联系起来；当公共模型误差独立且预测风险相等时，赫芬达尔-赫希曼指数（HHI）表征了集中度效应。协方差广义公式捕捉了模型家族之间的相关性。一个双模型阈值表征了私有最优的单一模型采用在何时会被社会总福利所劣后，而凸投资组合规则限制了平均私有预测后悔度。基于摩洛哥五个谷物系统中九个模型家族的标定基准：在说明性参数和 10% 后悔上限下，受精度约束的分散化策略将所有五个系统中的模拟社会损失降低了 10.89-41.53%（平均 19.41%）。在此设定下，均匀分配减少了模拟损失，但在每个作物中都突破了后悔上限。相关敏感性表明，高度相关的模型误差会削弱分散化的收益。这些反事实结果并非对农学或货币福利的绝对估计；该框架将采用架构和误差依赖性确定为生态系统层面的评估变量。
- **PDF**: https://arxiv.org/pdf/2610.36941v1