# 🗓️ 周报 (2026-W47)

同步自EasyReader每周精选模块。
配合“导读+思维导图”功能阅读，效率提升80%。[立即体验EasyReader论文阅读](https://www.easyreader.com.cn/)
> 更新时间: 2026-11-22

--- 
## 📚 学科: `eess.*`
本周`eess.*`（电气工程与系统科学）领域筛选了5篇高质量论文，内容涵盖能源管理系统、语音处理、医学成像、边云协作计算以及信息安全。研究重点包括：比利时电气化住宅中高级能源管理系统（EMS）的实际经济效益评估；结合语言语义建模提升多语言语音中的目标提取性能；基于物理启发的端到端深度学习在磁共振弹性成像（MRE）剪切波速估计中的应用；利用多智能体强化学习（MARL）解决边云连续体中的边缘卸载；以及针对图像加密领域中NPCR安全指标缺陷的深刻审计与检测试验。

### Should Belgians Install an Advanced Energy Management System in Their Electrified Dwelling ?
- **分数**: 4
- **链接**: https://arxiv.org/abs/2611.26441v1
- **作者**: Julian Ruddick, Cedric De Cauwer, Thierry Coosemans, Maarten Messagie
- **备注**: Full version including appendices A-C, which are not part of the 11-page proceedings version. Published at ACM BuildSys '26 under CC BY 4.0. 17 pages, 10 figures, 13 tables. Data: https://doi.org/10.5281/zenodo.18417982
- **摘要**: 随着比利时住宅电气化和更复杂的电价模式普及，在电气化住宅中安装高级能源管理系统（EMS）的潜在收益引发关注。为了回答这个问题，我们模拟了500套代表性的比利时住宅，其中化石能源系统被可控电力技术所替代：空气源热泵供暖、电热水器提供生活热水、家用充电桩为电动汽车充电。光伏系统按当前普及率分配。我们评估了两种高级EMS：模型预测控制（MPC）和基于决策树的机器学习方法TreeC。将它们与模拟默认运行的基于规则的控制器（RBC）以及具有完美预测能力的MPC（MPC P，作为上限）进行比较。在2023年真实合同（含每小时电价和每月峰值电价）下评估其性能。相比RBC，TreeC、MPC和MPC P的年均节省费用分别为82.5欧元、116.6欧元和177.4欧元。所有EMS提供相似的热舒适度（26-31 Kh）。MPC节省更多，而TreeC实现了更高的电动汽车充电完成率（93.3%对MPC的88.8%），且500套住宅的总负荷更平滑。然而相比于EMS的购买（280-680欧元）和订阅（0-360欧元/年）成本，节省金额仍然较为有限，这不利于其大规模应用。本文的数据和代码见 https://github.com/EVERGi/should_belgians_install_advanced_ems_paper。
- **PDF**: https://arxiv.org/pdf/2611.26441v1

### Language-Oriented Semantic Modeling for Target Language Extraction
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26317v1
- **作者**: Mehmet Sinan Yıldırım, Ke Zhang, Shuai Wang, Haizhou Li
- **备注**: Published in APSIPA ASC 2026
- **摘要**: 目标语言提取（TLE）旨在从多语言混合语音中分离出特定目标语言的语音。现有方法主要依赖带有语言身份标签的声学建模，这仅能提供粗糙的类别指导。在这项工作中，我们提出了一种面向语言的语义建模框架，利用特定语言的语义表示来增强声学提取。通过语言感知提示条件调节和参数高效微调，使预训练语音语义模型能从混合语音中生成聚焦于目标语言的语义表示。这些表示捕捉了声学的高层语义结构，并被整合到提取模型中，提供超出身份标签的结构化语义指导。在CommonVoiceMix数据集上的实验表明，引入语义表示相比仅声学的基线方法取得了持续的改进，SI-SDR提升高达1.16 dB。
- **PDF**: https://arxiv.org/pdf/2611.26317v1

### Physics-Informed Deep Learning for Shear Wave Speed Estimation in MR Elastography
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26111v1
- **作者**: Stefan Martin, Jakob Schattenfroh, Patrick Schuenke, Felix Frederik Zimmermann, Ingolf Sack, Christoph Kolbitsch, Andreas Kofler
- **备注**: 13 pages (incl. cover page), 6 figures, 2 tables. Accepted version of the article published in IEEE Transactions on Biomedical Engineering. Please cite the published version (DOI: 10.1109/TBME.2026.3666306). Code: https://github.com/Stef-Martin/E2E-MRE
- **摘要**: 目的：磁共振弹性成像（MRE）是一种用于映射体内组织生物力学特性（包括剪切波速 SWS）的非侵入性成像技术，但其数据采集速度慢且波反演属于适定性差的问题。我们没有依赖人工设计的图像先验，而是提出了一种将图像重建与 MRE 反演相结合的数据驱动方法，以从欠采样 k 空间数据中稳健地估计 SWS。方法：我们受物理启发（Physics-Informed）的重建框架包含两个模块：一个基于模型的神经网络（NN）正则化重建模块和一个从重建图像计算 SWS 的相位梯度反演（k-MDEV）模块。将这两个模块串联起来建立了一种端到端可训练的方法，可以直接从测量的 k 空间数据估计 SWS。我们在回顾性高欠采样的脑部 MRE 数据上评估了该方法，并与基于全变分（TV）最小化的方法进行了对比。我们评估了端到端训练（以定性图像和 SWS 图为目标）相比预训练（仅以定性图像为目标）的影响，并将该方法应用于体内数据。结果：与 TV 相比，我们的方法显著地将 NRMSE 降低了 30%。端到端训练比分离的图像重建和 SWS 计算提升了 SWS 估计性能。结论：在高达 19 倍的加速因子下仍能实现准确的 SWS 定量。我们的方法显著优于 TV，凸显了在这个具有挑战性的 MR 问题中进行数据驱动正则化的必要性。此外，我们的方法成功泛化到了体内数据。意义：我们展示了首个用于直接从 k 空间估计 SWS 图的端到端可训练 MRE 重建方法。基于 NN 的重建能够为动态研究、功能成像和实时临床反馈提供快速的硬度映射。
- **PDF**: https://arxiv.org/pdf/2611.26111v1

### Coordinated Offloading: Cooperative Multi-Agent Reinforcement Learning for the Edge-Cloud Continuum
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.25932v1
- **作者**: Muhammad Rafid, Golshan Famitafreshi, Vasilis Avgerinos, Kostas Ramantas, Christos Verikoukis
- **备注**: 6 pages, 5 figures, 1 table. Accepted at IEEE GLOBECOM 2026
- **摘要**: 边云连续体系统中对智能、低延迟服务日益增长的需求，对动态且高效的任务卸载提出了新挑战。我们提出了一种在部分可观测条件下用于分布式任务卸载的多智能体强化学习（MARL）框架，其中每个设备仅将其一部分计算卸载到目标边缘服务器，同时在本地执行剩余部分（部分卸载）。该问题被形式化为马尔可夫决策过程（MDP），每个设备在部分可观测的系统状态下独立学习最优策略。针对非凸性、高维状态空间和连续动作空间，我们开发了一种基于多智能体优势权重 Actor-Critic（AWAC）增强型近端策略优化（PPO）的计算卸载算法。该方法结合了 PPO 的稳定策略更新与受 AWAC 启发的优势权重机制，在训练期间强调更高质量的动作。为了在无需设备间通信的情况下促进协作，采用了与系统成本一致的共享全局奖励。大量仿真表明，与 DDPG 和 DQN 等基线方法相比，该方法收敛迅速，系统总成本显著降低。
- **PDF**: https://arxiv.org/pdf/2611.25932v1

### Passing NPCR Without Diffusion: Exact Signatures, a Detection Benchmark and an Audit of Published Image Ciphers
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.25561v1
- **作者**: Mua'ad Alfarajat
- **备注**: Accepted for publication in the Journal of Information Security and Applications. This is the submitted version; the accepted manuscript will replace it once the article's DOI is available. 31 pages, 5 figures, 16 tables. Code and records: https://doi.org/10.5281/zenodo.22796547
- **摘要**: 像素改变率（NPCR）即由单像素明文改变引起的密文字节变化比例，几乎在所有图像密码中被报告作为扩散的证据，目标值为 99.61%。有几种机制可以产生接近该值的数值，但均值无法反映是哪种机制。我们将三种体制进行了区分：无传播、基于加法或异或进行的一轮前后链式线性运算、以及独立密文。对于第二种情况，存在确切的计算规律。在最低有效位（LSB）改变后，其均值渐进地与独立密文参考值匹配，但在没有抵消的情况下其离散度要大 5 到 20 倍。在仿真中，Wu、Noonan 和 Agaian 提出的单边 NPCR 检验在 2-4% 的论文中标记了一轮加法、混合及 S 盒链式结构；若双向读取，相同的五个数值可标记至少 99.9% 的情况。双边检验承担检测功能；离散度和其它签名则有助于诊断结构。随后我们审计了 21 个已发表的方案。计算结果在所有试验中都与一个已发表扩散层重新实现匹配，并解释了其报告的数据表；签名显示两个方案的印刷规范无法产生其报告的值；并发现我们自己的三个方案报告了明文与密文对照值，在两个选择图像攻击下破译；另有 10 个方案的加密材料会随明文或每次加密改变，因此其 NPCR 主要反映了这种改变。我们发布了一个检查器将签名应用于已发表的数据表，用以说明数据表在既定假设下的测量内容；它并不证明安全性。
- **PDF**: https://arxiv.org/pdf/2611.25561v1

--- 
## 📚 学科: `q-bio.*`
本周`q-bio.*`（定量生物学）领域精选了2篇高水平论文，聚焦于神经回路具身模拟与医学图像AI中的不确定性估计。第一项研究开发了大鼠生物力学身体模型Rat v2和基于脊髓神经网络架构的Rat NCAP，实现了无模仿学习的自然步态生成与神经回路机制解析；第二项研究提出了CALIFUSE框架，通过利用不同病理基座模型的表示异质性与一致性，显著提升了全滑片图像（WSI）分类中不确定性估计与模型校准度。

### Neural Circuit Architectural Priors for Rat Locomotion
- **分数**: 4
- **链接**: https://arxiv.org/abs/2611.23364v1
- **作者**: Nikhil X. Bhattasali, Jaron Cui, Lerrel Pinto, Grace W. Lindsay
- **备注**: NeurIPS 2026. 10 pages main text, 41 pages total, 7 figures in main text. Code and videos: https://rat-ncap.github.io/
- **摘要**: 动物通过其神经网络、身体与环境之间的持续相互作用来产生行为。具身仿真通过在生物学上真实的设定中测试神经回路模型来研究这些相互作用。最近的努力已经模拟了多种动物，并且关于生物接地神经架构的新兴工作已开始将实验数据中的回路连接性和单单元动力学整合到人工神经网络中，从而引入更强的归纳偏置以及与生物学更贴近的机制对齐。我们如何才能开发出支持研究日益复杂的身体和神经回路的具身仿真？在这项工作中，我们通过在模拟身体、神经架构和训练基础设施方面的协同推进来解决这一挑战。我们推出了 Rat v2，这是一个用于模拟大鼠行为的高效且灵活的生物力学身体。为了控制这一身体，我们开发了 Rat NCAP，这是一种基于哺乳动物脊髓回路的用于运动的生物接地神经架构，它包含了细胞类型特异性的连接性以及一种新型的屈肌-伸肌神经机械接口。为了优化回路参数，我们开发了 GPU 加速的仿真和训练基础设施。该模型学会了在不同速度下运动并在步态之间切换，无需模仿学习，同时产生了与实验数据一致的运动统计数据、运动学和细胞类型特异性的神经活动。分析表明，神经机械接口显著影响了可训练性和步态质量，并且体外（in silico）细胞类型消融重现了已知的步态表型，并预测了渐进扰动下的步态变化。这些发现共同支持了这样一种观点，即中间抽象层级的具身仿真可以同时重现复杂行为，并为产生行为的神经回路提供机制见解。
- **PDF**: https://arxiv.org/pdf/2611.23364v1

### When Foundation Models Disagree: Representational Heterogeneity for Calibrated Uncertainty in Whole-Slide Image Classification
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26159v1
- **作者**: Yekai Shen, Yuqian Wang, Zishun Liao, Rongsheng Wang, Wenting Chen, S. Kevin Zhou, Qingsong Yao
- **备注**: accepted by IEEE BIBM 2026
- **摘要**: 病理基座模型为全滑片图像（WSI）分类提供了强大的特征表示，然而其预测结果所附带的置信度仍难以被信任。现有的不确定性估计方法通常在单一特征空间内起作用，从而忽略了基座模型表示选择本身所引发的不确定性。本工作提出了 CALIFUSE，这是一个面向校准的框架，它融合了多个病理基座模型，专门用于不确定性估计。与以准确率为导向的融合不同，CALIFUSE 将跨编码器的表示异质性解读为显式的置信度信号。切片级决策共识与通过 J-S 散度量化的块级证据一致性相结合，从而使预测稳定性和细粒度证据一致性共同指导估计。基座模型编码器保持冻结状态。针对每个基座模型仅训练一个特定任务的 nnMIL 分类器；CALIFUSE 随后在推理时估计置信度，而无需训练额外的融合模块。在基于多种基座模型组合的七个 WSI 分类任务上进行的评估表明，相比于最强单编码器基线和朴素集成平均，该框架在保持具竞争力的平衡准确率的同时，显著提升了校准度、误分类检测和选择性预测能力。
- **PDF**: https://arxiv.org/pdf/2611.26159v1

--- 
## 📚 学科: `cs.*`
本周`cs.*`（计算机科学）领域挑选了3篇兼具学术前沿与应用价值的论文。前两篇聚焦于3D/4D生成与世界模型：`Plan4D`提出了基于模型拼接的生成式4D世界模型，结合视频生成与3D重建先验，实现了可规划的复杂动作预测与密集4D几何生成；`Direct3D-V3`抛弃了传统的VAE隐空间，直接在原生SDF体素域中构建扩散Transformer，大幅提升了3D几何生成的局部细节与重建一致性。第三篇则是针对交通系统工程的社会技术分析，评估了德国区域铁路改革30年的经验教训与未来体制改革方向。

### Plan4D: Generative Plannable 4D Worlds
- **分数**: 5
- **链接**: https://arxiv.org/abs/2611.26516v1
- **作者**: Hangwei Zhang, Rujing Dang, Ruimin Lin, Jiahong Wu, Xiangxiang Chu, Chuanxia Zheng
- **备注**: NeurIPS 2026, Project Page: https://fogradio.github.io/plan4d-project
- **摘要**: 大多数用于未来预测的世界模型优先考虑生成视频的美学质量，但由于缺乏显式的 4D 建模，仅能提供较弱的物理接地和有限的时间几何一致性。在本文中，我们推出了 plan4d，这是迈向构建可规划生成式 4D 世界模型的一个可能的新里程碑，该模型能根据观察到的场景上下文和文本指定的动作，预测未来的 RGB 视频以及包含深度、相机位姿、点云和场景流的密集 4D 几何。由于包含成对动作和密集 4D 标注的训练数据天然匮乏，plan4d 利用了基础视频生成器和 3D 重建器的互补先验。具体而言，我们提出了一种模型拼接架构，将 Depth Anything 3 与 LongCat-Video 相结合，并使用辅助 DPT 头部对其进行增强以预测场景流。得到的模型允许我们在动态 3D 场景中规划并生成复杂、长程且细粒度的动作，同时大幅提升生成未来视频的视觉保真度和几何准确性。在合成和真实数据集上的广泛实验表明，plan4d 在环境反应的生成式 4D 建模中取得了 SOTA 性能。
- **PDF**: https://arxiv.org/pdf/2611.26516v1

### Direct3D-V3: Latent-Free Diffusion Transformers in the Native Voxel Domain
- **分数**: 4
- **链接**: https://arxiv.org/abs/2611.26511v1
- **作者**: Shuang Wu, Jiachen Qian, Youtian Lin, Feihu Zhang, Philip Torr, Yao Yao, Xun Cao
- **备注**: The Project Page is: https://dreamtechai.github.io/Direct3D-V3. The Paper is published in ACM TOG (SIGGRAPH Asia 2026)
- **摘要**: 原生 3D 生成很大程度上建立在隐扩散（Latent Diffusion）之上，最近的进展集中在更强的变分自编码器（VAE）和日益复杂的隐表示上（从向量集、三平面到结构化稀疏体素）。尽管它们的架构存在差异，但这些方法都共享相同的前提：几何形态首先被压缩到隐空间中，然后才由生成器进行建模。我们采取了不同的路线，提出了 Direct3D-V3——一个在原生体素域中运行的无隐空间扩散 Transformer（DiT）框架，它完全抛弃了 VAE，在训练和采样期间直接对原始 SDF 体素网格进行建模。为了使这种直接体素公式在几何上可靠，我们在相邻体素上引入了隐式流形正则化以抑制非水密表面，并通过 Marching Cubes 将预测的 SDF 网格转换为网格模型（Mesh），从而使渲染的法线损失可以直接监督模型预测的 SDF。为了改善条件图像与生成几何之间的对齐，Direct3D-V3 还将预测条件图像的相机参数作为辅助任务，鼓励 DiT 学习从图像观测到 3D 形状的映射。这种无隐设计消除了重建瓶颈，在原生体素域的目标下统一了训练，并产生了具有显著更丰富局部细节的网格。预测的相机和原生 SDF 体素输出进一步使 Direct3D-V3 可扩展到生成式重建，其中扩散与法线引导的精细化交织在一起，以提升与观测视图的对齐，同时生成先验补全未观测到的区域。
- **PDF**: https://arxiv.org/pdf/2611.26511v1

### A Success Model at the End of Its Life Cycle: 30 Years of Regionalised Regional Rail in Germany
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26583v1
- **作者**: Lukas Iffländer
- **备注**: English translation followed by the German original (Erfolgsmodell am Lebenszyklusende: 30 Jahre Regionalisierung des Schienenpersonennahverkehrs). 15 pages, 6 figures. Extended version with full reference list of an article published in abridged form in BAHN-REPORT 5/2026. English translation prepared with AI assistance and reviewed by the author
- **摘要**: 1996年1月1日，德国将区域铁路客运服务的责任从联邦政府下放到各州。三十年后的今天，人公里翻了一番，竞争性招标显著降低了运营成本，使区域化成为德国铁路改革中最成功的要素。然而，其组织模式已达到了生命周期的终点：目前招标平均仅收到1.3份竞标；26个发包机构和约60个运输协会维持着重叠的结构；车辆采购反复将风险转嫁给乘客；且自欧洲法院于2026年废除德国轨道使用费上限以来，资金已无法覆盖订购的服务量。本文回顾了区域化的动机和结果，指出了三个结构性设计缺陷，并主张进行第二次改革：合并管理机构、标准化车辆、在修复的市场模式与一体化公共运营之间做出抉择，以及将资金与实际基础设施成本演变相挂钩。
- **PDF**: https://arxiv.org/pdf/2611.26583v1

--- 
## 📚 学科: `math.*`
_本周缺少高价值论文_

## 📚 学科: `astro-ph.*`
本周`astro-ph.*`（天体物理学）精选了5篇涵盖星系演化、系外行星大气、恒星族群及超新星的高质量论文。研究亮点包括：利用LoTSS深空数据发现星系存在依赖恒星质量的最小射电光度，揭示弱AGN活动的普遍性；通过JWST凌星光谱反演评估参数化假设对系外行星族群化学成分推断的影响；应用主成分分析于泊松采样恒星族群模型，精确提取未分辨星系中冷巨星的光谱特征；深入探讨棒状星系垂直谐振与分界线轨道的长期演化机制以解释花生/X型核球的形成；以及对IIb型超新星SN 2017gkk进行多波段观测分析，确定其前身星性质与抛射物参数。

### Every galaxy is a radio source: a stellar-mass dependent minimum 150 MHz luminosity identified in the LoTSS Deep Fields
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26618v1
- **作者**: Shravya Shenoy, Daniel J. B. Smith, Martin J. Hardcastle, Soumyadeep Das, Marina I. Arnaudova, Kenneth J. Duncan, Luke R. Holden, Huub J. A. Röttgering
- **备注**: 8 pages, 1 figure. Accepted for publication in MNRAS
- **摘要**: LOFAR双米星空调查（LoTSS）深空领域的第二个数据释放包含了现存最深的宽场 150 MHz 拼接图，覆盖了 ELAIS-N1 视场。结合这些射电观测以及利用 Prospector 得出的 113,228 个近红外选出星系的恒星形成率（SFR）和恒星质量估计，我们重新审视了星系 150 MHz 辐射光度（$L_{150\rm{MHz}}$）、SFR 与恒星质量之间的关系。我们不仅复现了已建立的射电光度-SFR 关系及其对恒星质量的依赖性，还发现了一个独立于 SFR 的、依赖于恒星质量的最小射电光度。这种行为在低比恒星形成率（sSFR）的星系中尤为明显，其光度位于预期恒星形成星系占主导的 $L_{150\rm MHz} \sim 10^{20}-10^{22}$ W Hz$^{-1}$ 范围内。非恒星辐射与超大质量黑洞的低水平吸积（即弱活动星系核 AGN）相一致，跨越了有效爱丁顿吸积率 $λ_{\rm Edd} \sim 10^{-5}-10^{-4}$，这表明由吸积引起的射电辐射是普遍存在且实际上连续发生的。结合恒星形成驱动和吸积驱动辐射的双成分模型重现了观测到的趋势，表明 AGN 活动会使基于射电的 SFR 估计产生偏差。本工作探测到的低射电光度为未来利用 LOFAR 2.0 和平方公里阵列（SKA）等设施常规观测此类族群提供了首次窥探。
- **PDF**: https://arxiv.org/pdf/2611.26618v1

### Demographic inference in exoplanet chemistry is shaped by retrieval assumptions
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26548v1
- **作者**: Dwaipayan Dubey, Karan Molaverdikhani, Barbara Ercolano, Surya Shivaprasad, Fabian Grübel, Rosa Arenales-Lope
- **备注**: 52 Figures, 10 Tables, Accepted in Communications Chemistry
- **摘要**: 理解系外行星大气的化学多样性对于将大气成分与行星形成历史相联系至关重要。大气中的 C/O 比可以提供关于行星在盘雪线附近跨气体和固体吸积如何及在何处形成的线索。由于行星迁移会改变轨道距离进而改变平衡温度（$T_{eq}$），因此研究不同行星族群中的 C/O 比可以揭示其形成和演化。随着 JWST 观测精度的提高，假设分子丰度与高度无关的标准大气反演方法的局限性变得显而易见。我们展示了 20 颗具有已发表 JWST 凌星光谱的系外行星的大气反演（在有数据的情况下包含了互补的 HST 光谱），涵盖气态巨行星、温和海王星和温和/亚海王星，以测试族群层面的化学推断如何依赖于反演假设。自由化学反演展示出视觉上非单调的 C/O-$T_{eq}$ 分布，但这种表面上的模式在统计上并不稳健，且对样本组成敏感。当分子丰度受到非平衡模型网格约束时，推断的 C/O 分布变得更加受限，这表明族群层面的化学趋势强烈依赖于所采用的反演参数化。多颗热木星收敛到低 C/O（$\leq$ 0.05），而较冷且多云的行星保留了宽泛的后验分布，反映了其光谱有限的信息含量。我们的结果表明，除非对样本选择、残差结构、先验敏感性和化学假设进行显式测试，否则应谨慎解释从自由化学反演中推断出的族群级化学趋势。
- **PDF**: https://arxiv.org/pdf/2611.26548v1

### Eigenspectra of Poisson-sampled stellar population models: Statistical fingerprints of cool giant stars in unresolved early-type galaxies
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26421v1
- **作者**: Anastasia Gvozdenko, Russell J. Smith
- **备注**: 18 pages (4 extra pages in appendix), 16 figures. Accepted for publication in MNRAS
- **摘要**: 未分辨星系的光携带了其深层恒星族群的印记，但隔离特定恒星类型的贡献仍具有挑战性。如果存在同一族群的多个光谱（例如来自高分辨率积分场光谱仪 IFU 观测），则可以利用随机采样变化提取超出积分光所携带的信息。我们开发了一种主成分分析（PCA）方法，应用于泊松采样的恒星族群模型，以探查老星系中最明亮的冷巨星。在所有波长（0.45--2.4\,$μ$m）以及探索的所有年龄和金属丰度范围内，泊松采样变化均由单个主成分支配。这一主导成分通常描述了族群中最质量巨大且最冷的巨星。在红外波段，它类似于积分光谱，因为后者已经由此类恒星支配；即便如此，来自较热恒星的所有特征都被大幅抑制。相比之下，在光学波段，该方法揭示了在积分光中处于次要地位的冷 M 型巨星贡献。某些波段存在第二个 PCA 成分，这与沿巨星分支的光谱变化有关。我们的模型预测在很大程度上对年龄或初始质量函数不敏感，但对金属丰度表现出一定依赖性，反映了巨星分支温度和形状的变化。该方法可以以纯数据驱动的方式应用于 IFU 观测；与我们预测的对比将为测试早型星系恒星族群模型中不确定成分提供新途径。
- **PDF**: https://arxiv.org/pdf/2611.26421v1

### Peanut/X-shaped bulges: Returning to the vertical resonance and separatrix
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26416v1
- **作者**: Sergei A. Rusakov, Viktor D. Zozulia, Natalia Ya. Sotnikova, Anton A. Smirnov
- **备注**: 6 pages, 10 figures, accepted in the A&A Letters
- **摘要**: 我们通过在笛卡尔空间和作用力-角变量空间（$θ_\text{res} = θ_z - θ_R, \, J_z$）中分析构成盒状/花生状/X状（BP/X）核球骨架的纯谐振轨道，研究了 $N$ 体银河系棒的垂直结构和演化。我们表明，该骨架的主要骨干由与不稳定 8 字形谐振轨道相关的分界线（separatrix）轨道组成。我们首次考察了分界线的长期行为，展示了它如何沉入相空间底部并收缩。结果，参与平坦棒的“新鲜”轨道捕获到垂直谐振中，在分界线附近穿过它并产生轨道拥挤。这种拥挤追踪了 BP/X 核球最厚的部分，并勾勒出其 X 结构射线端的轮廓。轨道的上升导致这些区域中相空间势能和几何形状的变化。随着时间的推移，当上升停止时，演化减缓并停止。
- **PDF**: https://arxiv.org/pdf/2611.26416v1

### SN 2017gkk: A moderately luminous and fast evolving Type IIb supernova
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.26306v1
- **作者**: Brajesh Kumar, D. K. Sahu, Avinash Singh, Jiewei Zhao, G. C. Anupama, Xueling Du, Mridweeka Singh, Hrishav Das, Amrit Dutta, Gitika Rameshan, Rishabh Singh Teja, Yang Yang
- **备注**: 23 Pages, 14 Figures, 7 Tables, Accepted for publication in ApJ
- **摘要**: 我们展示了发生在 NGC 2748 中的 IIb 型超新星 SN 2017gkk 的光学成像（$BVRI$ 波段）和低分辨率光学光谱跟测。这些观测包括自 $V$ 波段峰值以来约 218 天内的 31 个测光光度历元和 17 个光谱历元。光变曲线分析推断，该超新星在爆发后约 13 天达到最大光度，绝对星等为 $M_\mathrm{V}$ = --17.01 $\pm$ 0.07 mag。SN 2017gkk 的伪辐射光度峰值为 $L_{\rm bol}=(8.37\pm0.19)\times10^{41}\,\mathrm{erg\,s^{-1}}$。在最大光度后的 25 至 80 天之间，SN 2017gkk 在 $V$ 波段表现出 $2.35\pm0.06~\mathrm{mag\times(100d)^{-1}}$ 的快速衰减率。光球相光谱由 H$α$ P Cygni 轮廓主导（持续至约 69 天），在 $V$ 波段最大值后约 90 天逐渐消退并消失。随后在约 20 天后出现 \ion{He}{1} 线，并在过渡相期间占据主导。SN 2017gkk 的星云相光谱表明其前身星质量相对较低，前超新星质量 $M_{\mathrm{preSN}}\gtrsim3\,M_\odot$，零龄主序质量 $M_{\mathrm{ZAMS}}\approx\,12\,\mathrm{M_\odot}$，且有可能处于双星系统中。光变曲线的解析建模推断出较低的抛射物质量 $M_{\mathrm{ej}}=1.38^{+0.48}_{-0.31}\, M_\odot$，相对较低的爆炸能量 $E_\mathrm{KE}=0.69_{-0.17}^{+0.25}\times10^{51}\,\mathrm{erg}$，以及合成的 $^{56}$Ni 质量 $M_{\mathrm{Ni}}=0.076_{-0.024}^{+0.032}\, M_\odot$。
- **PDF**: https://arxiv.org/pdf/2611.26306v1

--- 
## 📚 学科: `stat.*`
本周`stat.*`（统计学）领域挑选了5篇涵盖因果推断、理论机器学习、概率赋权、分类理论与流行病学统计的优质论文。重点内容包括：提出了能在极弱忠实性假设下有效控制假阳性发现率（FDR）的$m$-保守PC因果发现算法；解析了两层神经网络SGD训练中教师子空间外正交参数导致的方差膨胀与泛化受损机制；建立了基度量未知设定下对抗平滑在线概率赋值的紧确遗憾界；系统综述了标签噪声下二分类的PAC理论、样本复杂度与ERM计算界限；以及应用因果中介/溢出模型分析了南非家庭网络财富对不同年龄段人口死亡率的保护性溢出效应。

### Causal Discovery with False Positive Error Control
- **分数**: 6
- **链接**: https://arxiv.org/abs/2611.25376v1
- **作者**: Erik Jahn, Venkat Chandrasekaran, Frederick Eberhardt, Leonard Schulman
- **备注**: Accepted at NeurIPS 2026. 26 pages, 8 figures, 1 table, including appendices
- **摘要**: 因果发现方法生成关于因果关系的基于数据的假设，这些假设可能成为新的科学发现或为下游干预决策提供信息。在这种设定下，因果断言的假阳性可能比假阴性产生更严重的后果。然而，极少有方法能在因果发现中控制假阳性错误率，且现有的错误保证通常是渐进式的，并需要强版本的忠实性（faithfulness）假设。我们引入了 $m$-保守 PC 算法，并证明在极其微弱的忠实性假设下，它能在线性高斯设定中控制错误发现率（FDR）。在我们的框架中，因果图的假阳性错误是基于其所包含的条件独立性信息来定义的，从而建立了一种对错误邻接关系和错误边定向均进行惩罚的度量。参数 $m$ 量化了算法复杂度与所需忠实性假设强度之间的权衡。$m$-保守 PC 算法结合了无向图学习、用于条件独立性检验的 Benjamini-Yekutieli 式过程，以及将未解决或矛盾的边方向标记为模糊的保守定向步骤。即便在可能存在随机条件独立性检验错误的有限样本设定下，我们的算法也能产生有效的输出并保持错误率保证。
- **PDF**: https://arxiv.org/pdf/2611.25376v1

### Decomposing SGD Dynamics in Neural Networks: Teacher-Induced Spikes and Variance Inflation
- **分数**: 4
- **链接**: https://arxiv.org/abs/2611.24908v1
- **作者**: Samet Demir, Zafer Dogan
- **备注**: NeurIPS 2026, 36 pages, 4 figures
- **摘要**: 我们研究了在多索引教师模型上通过随机梯度下降（SGD）训练的两层神经网络，重点关注正交于教师子空间的第一层参数如何影响泛化。我们将第一层权重分解为与教师对齐的信号成分和正交补成分，并在比例极限下分析了它们与第二层共同的 SGD 动力学。我们证明，尽管对补成分的 SGD 更新最初是各向同性的，但训练动力学会在补 Gram 矩阵中诱导出依赖于教师的谱尖峰（spectral spikes）。这种浮现的各向异性提供了一种具体的机制，表示方差由此被放大，泛化性能随之下降。为了隔离这种效应，我们引入了分解动力学（Decomposed Dynamics），这是一种解析可解的替代模型，其渐进测试误差动力学与 SGD 的动力学一致。在带 ReLU 激活的受试者（student）仿真中，冻结正交补的方向相比于对其进行训练改善了泛化性能。最后，我们表明信号成分会迅速与第二层权重对齐，揭示了即使在这种浅层设定中也存在强烈的跨层耦合。总之，我们的结果为教师子空间之外的特征学习如何损害泛化给出了动力学解释。
- **PDF**: https://arxiv.org/pdf/2611.24908v1

### Sequential Probability Assignment against Smoothed Adversaries with Unknown Base Measure
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.25514v1
- **作者**: Ziyi Liu, Daniel M. Roy
- **备注**: NeurIPS 2026
- **摘要**: 平滑在线学习近来被作为一种绕过完全对立（adversarial）设定中硬度结果的途径而被研究，后者可能过于悲观。在该框架中，对手被限制为从相对于某个固定基度量 $μ$ 具有有界密度的分布中生成上下文。先前的研究做出了 $μ$ 对学习者已知的强假设（除了 Block 等人(2024) 和 Blanchard(2025) 等少数例外）。本文中，我们在 $μ$ *未知* 的更通用设定下，研究了平滑且规范良好数据上的序列概率赋值（即带对数损失的在线学习），且未施加 Block 等人及 Blanchard 工作中的李普希茨条件。我们证明了针对自适应和平滑对立对手的遗憾上界：自适应上界受经验 $\ell_\infty$ Hellinger 熵控制，而无记忆（oblivious）上界将此依赖改善为经验 $\ell_2$ Hellinger 熵——后者已被证明表征了独立同分布（i.i.d.）数据学习的复杂度（Bilodeau 等人, 2023）。这两个上界均通过基于截断经验 Hellinger 覆盖的算法获得。我们还提供了一个通用的下界补充这些结果，表明我们的上界对某些自然类是本质紧确的，这表明在 $μ$ 已知和未知的范畴之间，平滑在线学习的难度存在分离。
- **PDF**: https://arxiv.org/pdf/2611.25514v1

### Fundamentals for Binary Classification Under Label Noise
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.25372v1
- **作者**: Dimitrios I. Diochnos
- **备注**: 59 pages, 6 figures, 3 tables. Preprint of a chapter published in the book Mathematics and Artificial Intelligence (Springer)
- **摘要**: 本章综述了标签噪声下二分类的基础性成果。标签噪声下的二分类涉及在类别标签部分错误的采样数据集上训练模型，这会导致性能下降和误分类。我们在概率近似正确（PAC）框架内区分了数据毒化攻击与噪声过程，并形式化了随机分类噪声、Massart 噪声和恶意分类噪声。这些模型捕捉了不同的对抗强度和数据生成现实。随后我们突出了若干核心思想和代表性结果。特别地，我们解释了为何随机分类噪声保留了假设的期望排序，从而支持使用经验风险最小化（ERM）原则进行学习；样本复杂度如何依赖于噪声率；以及为什么学习算法通常需要腐败水平的上界，以及在随机分类噪声情况下如何从数据中估计该上界。我们还讨论了噪声下 ERM 的计算层面，并在恶意噪声模型（其中对手权力更大，不仅可以影响样本标签还可以影响样本实例）中介绍了一种典型的负面结果技术——诱导分布法。最后，我们给出了相关工作的索引，并借助 NCAR/NAR/NNAR 视角的分类法组织了经典的标签噪声模型。
- **PDF**: https://arxiv.org/pdf/2611.25372v1

### Networked wealth and mortality in the Agincourt Health and Demographic Surveillance System, 2009--2018
- **分数**: 3
- **链接**: https://arxiv.org/abs/2611.25337v1
- **作者**: Keletso Makofane, Eric Tchetgen Tchetgen, Mary T. Bassett, Lisa F. Berkman
- **备注**: 26 pages, 1 figure, 1 box, supplementary appendices S1-S4. Accepted for publication in the American Journal of Epidemiology (manuscript AJE-00063-2023) in 2023 following peer review; final manuscript submitted January 2025; not yet published
- **摘要**: 背景：尽管嵌入在社交网络中的资源似乎能影响健康，但以往的研究尚未直接评估这种关系。利用南非 Agincourt 健康与人口调查系统的数据，我们检验了家庭财富对家庭网络内死亡率的溢出效应。方法：我们分析了 2009 年至 2018 年的队列数据，以估计家庭财富对死亡的平均总效应（ATE），并将其分解为平均直接效应（ADE）和平均溢出效应（ASE）。我们分别对所有死亡、儿童死亡（<5岁）、早逝（15-59岁）和老年人死亡（60岁以上）估计了这些量。结果：在研究期间，共有 8750 人死亡。总体而言，家庭财富每增加一个标准差，产生的 ATE 为 -0.61%（95% CI: -0.74 至 -0.48, P<0.001），ADE 为 -0.53%（95% CI: -0.63 至 -0.42, P<0.001），ASE 为 -0.08%（95% CI: -0.18 至 0.01, P=0.075）。对于早逝率，这些效应估计值分别为 -0.37%（95% CI: -0.47 至 -0.26, P<0.001）、-0.29%（95% CI: -0.37 至 -0.21, P<0.001）和 -0.08%（95% CI: -0.15 至 0.00, P=0.038）。结论：结果为家庭财富对跨家庭关系的早逝保护效应提供了证据。
- **PDF**: https://arxiv.org/pdf/2611.25337v1

--- 
## 📚 学科: `econ.*`
_本周缺少高价值论文_