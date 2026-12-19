# 🗓️ 周报 (2026-W49)

同步自EasyReader每周精选模块。
配合“导读+思维导图”功能阅读，效率提升80%。[立即体验EasyReader论文阅读](https://www.easyreader.com.cn/)
> 更新时间: 2026-12-06

--- 
## 📚 学科: `eess.*`
> **本期总结**：本期 EESS（电气工程与系统科学）领域精选了语音生成、大模型推理加速以及视频流理解等方向的前沿高质量研究。重点涵盖通过掩码驱动的多 Token 预测加速语音 LLM 的训练与推理（MSMTP）、利用编解码器先验指导 Token 筛查与 KV 缓存压缩以实现高效流式视频理解（CoTAC），以及无标签的零样本语音合成情感预测（EmoPilot）等突破性工作。

### Fast Training, Faster Inference: Mask-Driven Multi-Token Prediction for Speech LLMs
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.06192v1
- **作者**: Haoning Xu, Zhaoqing Li, Shuang Liu, Huimeng Wang, Youjun Chen, Wenqian Cui, Jiajun Deng, Tianzi Wang, Wang Geng, Xiang Wen, Xunying Liu
- **备注**: Accepted at AAAI 2027. Extended version including the technical appendix. 16 pages, 6 figures
- **摘要**: 语音语言模型将几秒钟的音频编码为数百个声学 Token。在一次前向传播中预测多个 Token 可以缩短合成时间，但在训练期间插入额外的预测位置会减少每条序列中真实语音的空间。我们提出了掩码驱动的语音多 Token 预测（MSMTP），它用掩码替换原始位置上的连续语音 Token 跨度。解码器学会预测下一个真实 Token，即使其部分声学历史缺失。在推理时，其原生输出头可以从最终真实位置和 K 个附加掩码中预测最多 K+1 个 Token。解码器直接提交这些预测并从缓存中移除掩码。在 VocalNet-8B 上，MSMTP 训练 4 个 epoch 耗时 116 GPU 小时，而 TiDAR 和 YLKF 适配分别耗时 161 和 467 小时。在 SEED-TTS 英中文测试中，每次前向传播预测最多 3 个语音 Token（K=2）在 NVIDIA H800 上相比自回归基线将波形合成加速了 1.34-1.77 倍。在 CosyVoice 2 上英文词错率和中文字错率分别微增 0.25 和 0.10 个百分点，在 CosyVoice 3 上分别增加 1.23 和 1.38 个百分点。在改设定下，五位听众给出的平均自然度评分达到 4.40 至 4.95 分（满分 5 分）。MSMTP 从而在单一模型中结合了更低的训练成本与更快的语音生成，无需单独草稿模型或验证阶段。
- **PDF**: https://arxiv.org/pdf/2612.06192v1

### CoTAC: Codec-Prior-Guided Token Triage and Compression for Streaming Video Understanding
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.05248v1
- **作者**: Yinghao Zeng, Qianyu Wang, Yuanchao Bai, Junjun Jiang, Xianming Liu
- **备注**: Accepted to AAAI 2027 Main
- **摘要**: 多模态大语言模型（MLLM）在视频理解方面取得了重大进展。然而，流式输入中持续累积的视觉 Token 带来了日益增长的计算和内存开销。现有大多数流式方法通常仅在视觉编码或预填后选择或压缩 Token，在在线推理期间留下了大量的前端开销。近期研究探索了自然编码视频时空冗余的编解码器先验，但这些方法往往需要高昂的训练成本，且很少针对因果流式场景设计。为解决这些局限，我们提出了 CoTAC，一种严格因果、免训练且即插即用的框架，利用编解码器先验指导采样、Token 筛查和 KV 缓存压缩。具体而言，CoTAC 根据编码成本自适应采样帧：保留所有 I 帧作为场景锚点，而在剧烈变化段密采样、静态段稀疏采样 P 帧。随后利用宏块级运动矢量将视觉 Token 分类为动态、静态细节和背景。最后，CoTAC 应用类型感知的 KV 缓存压缩以消除静态和动态记忆中的时空冗余。在相同 6K KV 缓存预算下，CoTAC 相比最有效的对比方法降低了高达 8.3% 的 GPU 显存峰值和 26.4% 的首 Token 时间（TTFT），实现了 0.429 的稳态实时因子，并在 StreamingBench（81.96%）和 OVO-Bench（62.32%）上取得了强劲的准确率。
- **PDF**: https://arxiv.org/pdf/2612.05248v1

### EmoPilot: Label-Free Emotion Cue Prediction for Zero-Shot Text-to-Speech
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.05671v1
- **作者**: Yiyang Chen, Tianze Xu, Aref Farhadipour, Sergio Burdisso, Pawel Cyrta, Volker Dellwo, Srikanth Madikeri, Ricard Marxer, Petr Motlicek
- **备注**: Accepted at the 2026 IEEE Spoken Language Technology Workshop (SLT)
- **摘要**: 现代零样本文本到语音（TTS）系统可以从简短的参考提示中克隆说话人。然而，表达性的情感控制仍依赖于用户手动提供的合适情感提示，这对于每句话可能需要不同情感表达的长文本生成来说费时费力。现有的自动尝试通过将文本映射到符号情感标签来减少手动提示；然而，这种基于标签的抽象会将细微不同的情感表达折叠到同一类别中。我们提出了 EmoPilot，一系列免标签系统，仅从目标文本或结合说话人提示来预测 TTS 后端的情感嵌入。预测器从配对的音频嵌入中学习，无需显式的情感类别或效价-唤醒度-支配度（VAD）标注目标。预测的嵌入支持音频提示检索或直接隐空间条件化。在 MSP-Podcast 与 IndexTTS2 的实验中，我们最佳的无标签检索系统实现了 0.81 的提示级余弦相似度（Prompt-CoS）和 3.42 的生成平均意见得分（G-MOS），逼近使用真实情感提示获得的 3.67 G-MOS 上限。无标签预测因而为长文本 TTS 提供了可扩展的情感表达力。
- **PDF**: https://arxiv.org/pdf/2612.05671v1

--- 
## 📚 学科: `q-bio.*`
> **本期总结**：本期 Q-Bio（定量生物学）领域精选了多篇发表于 NeurIPS 等顶级会议的高质量研究。内容涵盖循环神经网络中奖励调制学习的动力学理论、基于预训练生成模型与退火算法的测试时生物序列设计（GPA）、基于黎曼优化提取循环权重矩阵可解释 Schur 形式的方法（SchurMO）、临床流式细胞术中的跨面板预训练表征迁移能力评估，以及通过排列同源序列去噪提升蛋白质语言模型的变异效应预测性能。

### A dynamical systems theory of reward-modulated learning in linear recurrent networks
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.06281v1
- **作者**: Dimitra Maoutsa
- **备注**: 10 + 57 pages; 5 + 19 figures; Accepted at NeurIPS 2026 (main conference). Project page: https://dimitra-maoutsa.github.io/RL-lRNN-learning-dynamics/ . Contains edits to the camera-ready version. Comments are welcome
- **摘要**: 我们研究了在高维导师-学生设定下，利用线性化 REINFORCE 规则训练的线性循环网络中，循环性如何影响稀疏奖励学习。我们证明学习受学生和导师的时间响应支配，这决定了它们轨迹的联合高斯统计特性。循环性引入了时间相关性，使得获得奖励的概率转变为高斯持久性问题。我们通过转移算子的主特征值表征了其随情节长度的指数衰减，并表明根据导师和学生时间响应的对齐情况，循环性既可能增加也可能减少奖励的可用性。轨迹统计的这些变化可以加速或延迟脱离稀疏奖励高原期，而在奖励受限的体制下，脱离高原期的时间随情节长度呈指数增长。我们的结果提供了一种定量理论，揭示了学习过程中循环连接与稀疏奖励之间的相互作用。
- **PDF**: https://arxiv.org/pdf/2612.06281v1

### GPA: Generative Population Annealing for Test-Time Sequence Design with Pretrained Generative Models
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.04555v1
- **作者**: Anirban Sarkar, Alejandra Duran, Peter K Koo
- **备注**: 46 pages, 5 figures, 24 tables, accepted to the 40th Conference on Neural Information Processing Systems (NeurIPS 2026)
- **摘要**: 神谕（Oracle）指导的生物序列设计必须在不超出神谕可信的序列分布的前提下改善预测功能。我们引入了生成式种群退火（GPA），这是一种在冻结生成器和冻结神谕下进行序列设计的测试时采样器。GPA 在外层循环中使用成熟的退火顺序蒙特卡洛机制。有效样本量决定了奖励增量，之后对序列进行重加权、系统重采样，并通过生成器提供的特定模型操作进行突变。在增强子和促进子基准测试中，GPA 可扩展至数千个序列，其性能可媲美推理时采样器、基于梯度的编辑器、树搜索扩散和奖励微调生成器。在固定的推理配置下，调节终端奖励温度可以在无需针对特定奖励微调生成器的情况下产生不同的活性-保真度运行点。
- **PDF**: https://arxiv.org/pdf/2612.04555v1

### Learning interpretable Schur forms of recurrent weight matrices
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.02840v1
- **作者**: Alexander Lanine, Liana Akobian, N Alex Cayco-Gajic
- **备注**: Accepted at NeurIPS 2026 (Oral)
- **摘要**: 循环神经网络在神经科学和机器学习中广泛应用，但其权重矩阵通常显得密集且无结构，难以清晰解释。Schur 分解将任何循环权重矩阵表示为拟三角形式，从而允许将网络动力学解释为正交模式之间功能性前馈相互作用的隐电路。然而由于其组合非唯一性，其应用受到了限制。我们引入了 SchurMO（Schur 流形优化），这是一种通过正交相似变换进行黎曼优化来假设驱动地识别结构化 Schur 形式的方法。相比贪婪基线，SchurMO 能更可靠、更高效地从噪声权重矩阵中恢复基准隐基元（链式、带状和模块化结构）。将其应用于非线性循环网络能够恢复隐链式结构，在连接性与序列生成的底层动力学之间建立了联系。
- **PDF**: https://arxiv.org/pdf/2612.02840v1

### Does Cross-Panel Pretraining Transfer Under Marker Heterogeneity? A Large-Scale Empirical Study in Clinical Flow Cytometry
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.01058v1
- **作者**: Zixin Zhuang, Benjamin S. Mashford, T. Daniel Andrews
- **备注**: Accepted at NeurIPS 2026
- **摘要**: 流式细胞术是单细胞免疫分析的主要手段，但跨研究建模仍缺乏深入探索。挑战在于：不同研究测量不同的标记面板（marker panel），导致特征空间不一致，同时批次效应即使在共享标记上也存在信号偏移。我们在涵盖 525 个不同标记面板的 112 项公共研究（89,324 个样本）上预训练了一个编码器。我们在冻结编码器的设置下评估其表征质量。尽管异质性打乱了直接迁移，冻结的编码器在 5 个临床任务中的 4 个上达到或超越了域内专家编码器（包括所有 3 个全新面板的任务）。扩展性分析表明编码器容量和随机语料子采样均出现饱和，且表征在标记减少时表现出平稳退化。这些结果表明预训练编码器可作为临床细胞术数据的通用特征提取器，无需针对具体任务重新训练。
- **PDF**: https://arxiv.org/pdf/2612.01058v1

### Permuted Evolutionary Tuning Improves Protein Language Modeling for Variant Effect Prediction
- **分数**: 4
- **链接**  https://arxiv.org/abs/2612.04304v1
- **作者**: Saar Shoer, Etowah Adams, Robert Steele, Mohammed AlQuraishi
- **备注**: 40th Conference on Neural Information Processing Systems (NeurIPS 2026). Workshops: AI for Drug Discovery - Bridging the Translation Gap (AI4DD), and Generative and Experimental Perspectives for Biomolecular Design (GEM)
- **摘要**: 理解和预测蛋白质适应度是基础生物学和蛋白质设计的核心。掩码 Token 目标非常适合对氨基酸替换进行建模，但插入和缺失（Indel）会改变序列长度，难以表示。我们证明，使用新的排列同源序列到序列去噪目标对蛋白质语言模型进行持续训练，可以显著提高 ProteinGym 基准测试上的零样本变异效应预测性能。对于替换，Spearman 相关系数从 0.397 提高到 0.432，超越了最强单序列模型 ESM2 (0.414)。对于插入/缺失，提升更为显著，从 0.215 增加到 0.491，在 11 个子类别中的 7 个中超越了 PoET。
- **PDF**: https://arxiv.org/pdf/2612.04304v1

--- 
## 📚 学科: `cs.*`
> **本期总结**：本期 CS（计算机科学）领域精选了理论机器学习与自然语言处理评估相关的优质论文。研究涵盖探索高维导师-学生设定下循环神经网络在稀疏奖励强化学习中的动力学特性，以及将文本简化评估重新构建为偏好学习问题（SIMPLE Score），有效提升了无参考指标与人类感知的一致性及泛化能力。

### A dynamical systems theory of reward-modulated learning in linear recurrent networks
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.06281v1
- **作者**: Dimitra Maoutsa
- **备注**: 10 + 57 pages; 5 + 19 figures; Accepted at NeurIPS 2026 (main conference). Project page: https://dimitra-maoutsa.github.io/RL-lRNN-learning-dynamics/ . Contains edits to the camera-ready version. Comments are welcome
- **摘要**: 我们研究了在高维导师-学生设定下，利用线性化 REINFORCE 规则训练的线性循环网络中，循环性如何影响稀疏奖励学习。我们证明学习受学生和导师的时间响应支配，这决定了它们轨迹的联合高斯统计特性。循环性引入了时间相关性，使得获得奖励的概率转变为高斯持久性问题。我们通过转移算子的主特征值表征了其随情节长度的指数衰减，并表明根据导师和学生时间响应的对齐情况，循环性既可能增加也可能减少奖励的可用性。轨迹统计的这些变化可以加速或延迟脱离稀疏奖励高原期，而在奖励受限的体制下，脱离高原期的时间随情节长度呈指数增长。我们的结果提供了一种定量理论，揭示了学习过程中循环连接与稀疏奖励之间的相互作用。
- **PDF**: https://arxiv.org/pdf/2612.06281v1

### Rethinking Text Simplification Evaluation as Preference Learning
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.06254v1
- **作者**: Michele Papucci, Felice Dell'Orletta, Giulia Venturi
- **备注**: Accepted at Findings of the European Chapter of ACL (EACL) 2027
- **摘要**: 基于学习的评估指标近期成为文本简化领域的一个有前景的方向，但它们通常将评估构想为预测绝对目标（如人类质量评分、阅读等级等）。我们转而将简化评估重构为偏好学习问题，并引入了 SIMPLE Score（通过偏好学习的简化度指标），这是一种无需参考文本的已学指标，可联合预测可解释的质量得分及其不确定性。在多个评估基准上的实验表明，SIMPLE 持续优于以往指标，与人类判断实现了最强的一致性，能更好地捕捉人类对简化度的感知，并能泛化到域外场景。
- **PDF**: https://arxiv.org/pdf/2612.06254v1

--- 
## 📚 学科: `math.*`
> **本期总结**：本期 Math（数学）领域精选了数学与机器学习、非线性动力学交叉方向的高质量工作。包括系统性分析线性循环网络在 REINFORCE 规则下的转移算子主特征值与轨迹高斯统计特性，以及重新审视 Koopman 算子方法的机器学习构建，明确了状态映射回归与可观测空间闭包的区别，为数据驱动的非线性动力学建模提供了严谨的数学框架。

### A dynamical systems theory of reward-modulated learning in linear recurrent networks
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.06281v1
- **作者**: Dimitra Maoutsa
- **备注**: 10 + 57 pages; 5 + 19 figures; Accepted at NeurIPS 2026 (main conference). Project page: https://dimitra-maoutsa.github.io/RL-lRNN-learning-dynamics/ . Contains edits to the camera-ready version. Comments are welcome
- **摘要**: 我们研究了在高维导师-学生设定下，利用线性化 REINFORCE 规则训练的线性循环网络中，循环性如何影响稀疏奖励学习。我们证明学习受学生和导师的时间响应支配，这决定了它们轨迹的联合高斯统计特性。循环性引入了时间相关性，使得获得奖励的概率转变为高斯持久性问题。我们通过转移算子的主特征值表征了其随情节长度的指数衰减，并表明根据导师和学生时间响应的对齐情况，循环性既可能增加也可能减少奖励的可用性。轨迹统计的这些变化可以加速或延迟脱离稀疏奖励高原期，而在奖励受限的体制下，脱离高原期的时间随情节长度呈指数增长。我们的结果提供了一种定量理论，揭示了学习过程中循环连接与稀疏奖励之间的相互作用。
- **PDF**: https://arxiv.org/pdf/2612.06281v1

### Revisiting Machine Learning for Koopman Operator Methods
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.06148v1
- **作者**: João Böger, Oskar Bohn Lassen, Niccolò Zagli, Simon Driscoll, Francisco Camara Pereira
- **备注**: 32 pages (24 pages main text + 8 pages supplementary material). Submitted to Chaos (if published, it will be found at https://pubs.aip.org/aip/cha). Code, data, and trained models: https://doi.org/10.5281/zenodo.24783787
- **摘要**: Koopman 算子方法通过可观测量空间中的线性演化来描述非线性动力学。然而，仅凭低预测误差不足以建立有用的有限维 Koopman 表示。特别是，用 Koopman 矩阵推进可观测量与将每个预测状态重新投影回可观测量空间定义了不同的预测器。我们通过推导这两种协议如何分化，并在标准训练目标中分离状态映射回归与可观测量空间闭包的作用，正式化了这一区别。我们在七个动力学系统上比较了固定字典与学习得到的字典。在矩阵幂预测下，最佳的已学字典与最佳固定字典表现相似；在重投影下，排名因系统而异。在已知 Koopman 特征值的系统中，没有哪种字典家族能持续表现得更好，这强调了预测误差应与预测协议、闭包残差和光谱检验一同报告。
- **PDF**: https://arxiv.org/pdf/2612.06148v1

--- 
## 📚 学科: `astro-ph.*`
> **本期总结**：本期 Astro-Ph（天体物理学）领域迎来了重大成果突破，重点包括 Gaia DR4（盖亚数据发布4）的重磅发布及 28 亿天体测量概况、基于 Gaia DR4 数据探测棕矮星沙漠与巨行星/多星系统轨道架构；同时还包含结合动态尘埃模型的 z=5 高红移星系尘埃遮蔽研究、S255IR NIRS 3 吸积爆发对周星环境影响的长期多波段追踪，以及太阳活动区磁场非势性与空间天气事件识别。

### Real-time Identification of Space Weather Important Events
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.06211v1
- **作者**: P K Manoharan
- **备注**: 19 pages, 13 figures, accepted for publication in Journal of Astrophysics and Astronomy
- **摘要**: 日球物理学中的一个关键挑战是准确预测在整个日球层传播高影响空间天气扰动的强太阳爆发的时间和位置。本文回顾了在活动区内（具体在爆发起源的低日冕高度）定位磁非势性特征的方法，以增强对强爆发事件的预测能力。我们展示了与多个复杂活动区（包括 2003 年 10-11 月和 2024 年 5 月的超活跃区）爆发行为相关的磁特征。SOHO/MDI 和 SDO/HMI 对无符号磁通量的连续测量为识别强太阳爆发的发生特征提供了关键数据集。结合太阳大气的严重等离子体升温与高非势性磁场，构成了产生最强爆发（包括高速日冕物质抛射 CMEs 和强太阳高能粒子 SEP 事件）的必要条件。
- **PDF**: https://arxiv.org/pdf/2612.06211v1

### Gaia Data Release 4. Content and Properties
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.06191v1
- **作者**: Gaia Collaboration, A. G. A. Brown, A. Vallenari, J. Sahlmann, J. H. J. de Bruijne, T. Prusti, F. Arenou, C. Babusiaux, J. Bakker, A. Barbier, M. Biermann, O. L. Creevey, C. Ducourant, D. W. Evans, L. Eyer, C. Jordi, S. A. Klioner, U. Lammers, L. Lindegren, X. Luri, F. Mignard, S. Randich, P. Sartoretti, R. Smiljanic, P. Tanga, D. Teyssier, N. A. Walton, C. Aerts, C. A. L. Bailer-Jones, U. Bastian, M. Cropper, R. Drimmel, A. Hutton, F. Jansen, D. Katz, M. G. Lattanzi, C. Nicolas, C. Soubiran, F. Thévenin, F. van Leeuwen, R. Andrae, M. Audard, R. Blomme, J. Castañeda, F. De Angeli, C. Fabricius, M. Fouesneau, Y. Frémat, L. Galluccio, A. Guerrier, U. Heiter, E. Masana, R. Messineo, K. Nienartowicz, F. Pailler, P. Panuzzo, W. Roux, G. M. Seabroke, R. Sordo, G. Gracia-Abril, A. Mora, J. Portell, M. Altmann, K. Benson, J. Berthier, P. W. Burgess, D. Busonero, G. Busso, C. Cacciari, H. Cánovas, J. M. Carrasco, B. Carry, A. Cellino, N. Cheek, G. Clementini, Y. Damerdji, M. Davidson, P. de Teodoro, L. Delchambre, A. Dell'Oro, E. Fraile Garcia, D. Garabato, P. García-Lario, N. Garralda Torres, P. Gavras, R. Haigron, N. C. Hambly, D. L. Harrison, D. Hatzidimitriou, J. Hernández, D. Hestroffer, S. T. Hodgkin, B. Holl, S. Jamal, G. Jevardat de Fombelle, S. Jordan, A. Krone-Martins, A. C. Lanzafame, A. Lobel, W. Löffler, A. Lorca, O. Marchal, P. M. Marrese, A. Moitinho, P. Montegriffo, K. Muinonen, M. Nuñez Campos, I. Oreshina-Slezak, P. Osborne, E. Pancino, T. Pauwels, A. Recio-Blanco, M. Riello, A. C. Robin, T. Roegiers, L. M. Sarro, C. Siopis, M. Smith, A. Sozzetti, E. Utrilla, K. Weingrill, H. Zhao, U. Abbas, P. Ábrahám, A. Abreu Aramburu, S. Ahmed, V. S. Akhmetov, B. Alessi, D. Almeida, G. Altavilla, M. A. Álvarez, F. Anders, R. I. Anderson, E. Anglada Varela, T. Antoja, S. Baig, D. Baines, N. Bakaev, S. G. Baker, L. Balaguer-Núñez, Z. Balog, C. Barache, A. Barbieri, M. A. Barstow, S. Bartolomé, D. Bashi, J. -L. Bassilana, N. Baudeau, U. Becciani, I. Bellas-Velidis, M. Bellazzini, W. Beordo, M. Bernet, C. Bertolotto, S. Bertone, L. Bianchi, A. Binnenfeld, J. Bland-Hawthorn, T. Boch, C. Boeche, F. Boix Duran, A. Bombrun, D. Bossini, S. Bouquillon, A. Bragaglia, J. Braine, L. Bramante, E. Breedt, N. Brouillet, B. Bucciarelli, A. G. Butkevich, R. Buzzi, I. Caballero, D. Cabezas, E. Caffau, R. Cancelliere, T. Cantat-Gaudin, C. Cantero Mitjans, D. Capilla Guilarte, R. Carballo, T. Carlucci, M. I. Carnerero, L. Casamiquela, A. R. Casey, G. Cassam-Chenaï, M. Castellani, A. Castro-Ginard, V. Cesare, S. Chamarthi, P. Charlot, C. Chaudet, L. Chemin, A. Chiavassa, N. Chornay, D. Chosson, M. Chritin, W. J. Cooper, T. Cornez, A. Couanon, S. Cowell, N. Cristi-Cambiaso, M. Crosta, C. Crowley, M. Cruz Reyes, C. Dafonte, M. Dal Ponte, M. David, P. de Laverny, R. De March, J. De Ridder, G. De Somma, R. de Souza, A. de Torres, E. F. del Peloso, M. Delbo, A. Delgado, J. -B. Delisle, M. Demleitner, L. Denglos, T. E. Dharmawardena, F. Di Giacomo, P. Di Matteo, C. Diener, E. Distefano, C. Dolding, I. Dolgakov, K. Dsilva, K. El-Badry, H. Enke, J. J. Escribano, P. Esquej, M. Fabrizio, S. Faes, J. K. Faherty, S. Faigler, M. Fatović, G. Fedorets, A. Fernandez Centeno, J. Fernández-Hernández, P. Fernique, A. Fienga, F. Figueras, L. Filipello, C. Fouron, M. Gai, N. Gaillard, M. Galinier, A. Garcia-Serrano, A. Garofalo, E. Gerlach, R. Geyer, P. Giacobbe, G. Gilmore, S. Girona, G. Giuffrida, A. Gomboc, A. Gomez, J. González-Núñez, E. Gosset, M. Granvik, V. Gregori Barrera, B. Grieger, R. Guerra, R. Gutiérrez-Sánchez, J. -L. Halbwachs, S. Harnqvist, M. Haywood, A. Helmi, S. L. Hidalgo, T. Hilger, D. Hobbs, C. Hottier, H. E. Huckle, P. Huijse, J. Hurtado Moreno, M. Illingworth, Ó. Jiménez-Arranz, A. Jorissen, J. Juaristi Campillo, T. Juhasz, Z. Kaczmarek, I. N. Kallimanis, P. Kervella, S. Khanna, G. Kordopatis, A. J. Korn, Á. Kóspál, Z. Kostrzewa-Rutkowska, K. Kruszyńska, V. Lainey, S. Lambert, A. F. Lanza, C. F. P. Laporte, A. Latorre, J. -F. Le Campion, Y. Lebreton, T. Lebzelter, S. Leccia, N. Leclerc, I. Lecoeur-Taibi, G. Lecoutre, S. Liao, L. Liberato, E. Licata, T. A. Lister, Z. Liu, J. López-Miralles, C. Loup, M. Madarász, L. Mahy, K. Makan, H. Manche, R. Manick, R. G. Mann, M. Manteiga, C. P. Marcellino, J. M. Marchant, M. Marconi, D. Marín Pina, S. Marinoni, D. J. Marshall, J. Martín Lozano, L. Martin Polo, J. M. Martín-Fleitas, G. Marton, C. Mas, D. Mascarenhas, A. Masip, S. Massalkhi, T. Mazeh, P. J. McMillan, J. Meichsner, J. Merc, S. Messina, Sz. Mészáros, N. R. Millar, A. Mints, D. Mohamed, A. Mohandasan, D. Molina, R. Molinaro, L. Molnár, G. Monari, M. Monguió, A. Montero, L. Monti, R. Morbidelli, S. Moreira, T. Morel, D. Morris, N. Mowlavi, R. Mudimadugula, T. Muraveva, C. Murphy, I. Musella, Z. Nagy, N. Nardetto, C. Navarrete, B. O'Brien, A. Ogden, J. Oliveira, C. Ordenovic, O. Orenstein, I. Ortiz de Landaluce, C. Pagani, I. Pagano, J. Palacios Calatayud, L. Palaversa, P. A. Palicio, L. Pallas-Quintela, C. Panem, M. Pawlak, S. Payne-Wardenaar, S. Pearson, A. Penttilä, X. Pérez-Couto, S. Perina, J. Phillips, M. Pinamonti, F. -X. Pineau, E. Plachy, G. Plum, E. Poggio, A. Polidoro, D. Pourbaix, A. M. Price-Whelan, A. Prša, L. Pulone, M. Rainer, C. M. Raiteri, P. Ramos, M. Ramos-Lerate, M. Ratajczak, P. Re Fiorentin, C. Reylé, L. Rimoldini, C. Rios Diaz, V. Ripepi, A. Riva, H. -W. Rix, G. Rixon, N. Robichon, C. Robin, M. Romero-Gómez, J. Roquette, N. Rowell, F. Royer, D. Ruz Mieres, K. A. Rybicki, G. Sadowski, A. Sáez Núñez, A. Sagristà Sellés, L. Sairam, J. Saiz Santos, V. Sanchez Gimenez, N. Sanna, T. Santana-Ros, M. Sarasso, M. Schölch, M. Schultheis, E. Sciacca, D. Ségransan, M. Semczuk, E. Serpell, S. Shahaf, A. Siebert, L. Siltala, E. Slezak, R. L. Smart, O. N. Snaith, E. Solano, T. Soler-Terricabras, F. Solitro, D. Souami, F. Spoto, L. A. Squillante, I. A. Steele, H. Steidelmüller, M. Stuhlinger, L. Szabados, M. Szilágyi, F. Taris, M. B. Taylor, R. Teixeira, T. Tepper-Garcia, W. Thuillot, L. Tolomei, N. Tonello, F. Torra, G. Torralba Elipe, M. Trabucchi, E. Trentin, M. Tsantaki, C. Turon, A. Ulla, N. Unger, M. van Leeuwen, O. Vanel, A. Vecchiato, M. Dirk, D. Vicente, E. Villar, S. Voutsinas, M. Weiler, M. Wicker, Ł. Wyrzykowski, A. Yoldas, S. Zalma, J. Zorec, S. Zucker, A. Župić
- **备注**: Accepted for publication in A&A, 38 pages, 10 figures
- **摘要**: 我们展示了 Gaia DR4，包含亮于 G~23 的 28 亿个源的天体测量、光度测量、视向速度以及天体测量、光度及光谱时间序列数据，其中包含 20 亿个经过精选的高质量子集。前 66 个月的原始数据由 Gaia 数据处理与分析联盟完成处理。天体测量和宽带光度巡天达到了与发射前预测一致的正式不确定度。视向速度巡天包含至 G_RVS~16 的 2.5 亿条记录。在 3300 万非单星目录条目中，包含数千个潜在外行星和亚恒星伴星。18 亿个源的低分辨率分光光度测量测定了 10 亿个恒星大气和演化参数，而 RVS 光谱允许测量数百万颗恒星的 21 种化学元素的丰度。Gaia DR4 是标称任务的数据发布，也是首次包含最初设想的所有数据产品及全新产品。
- **PDF**: https://arxiv.org/pdf/2612.06191v1

### Spatially Resolved Dust Obscuration at $z=5$: Insights from Live Dust Modelling
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.06181v1
- **作者**: Changyeon Yu, J. K. Jang, Yohan Dubois, Maarten Baes, Gyeong-Hwan Byun, Francisco Rodríguez Montero, Sukyoung K. Yi
- **备注**: 14 pages, 8 figures, accepted for publication in MNRAS
- **摘要**: 尘埃吸收恒星的紫外/可见光辐射并在红外波段重新辐射，重塑了星系的光谱能量分布与观测形态。然而其相对于恒星辐射的空间分布约束较少。我们利用包含动态尘埃模型（Live Dust Model）的 NewCluster 衍生模拟，并使用蒙特卡洛辐射传输代码 SKIRT 生成代表 ALMA-CRISTAL 样本的 z=5 恒星形成主序星系的伪观测。动态尘埃模型再现了高红移星系的关键远红外特征，并预测出比紫外辐射更扩展的尘埃连续体辐射，与 CRISTAL 的测量一致。相比之下，使用固定尘埃金属比分配尘埃会产生截然不同的形态。结果表明消光不仅取决于总尘埃含量，还取决于恒星-尘埃的几何分布。
- **PDF**: https://arxiv.org/pdf/2612.06181v1

### Gaia Data Release 4 : Exploring the brown-dwarf desert and the architectures of multiple systems from stellar companions down to giant planets
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.06171v1
- **作者**: Gaia Collaboration, D. Ségransan, J. -B. Delisle, J. Sahlmann, T. Mazeh, B. Holl, C. Cantero Mitjans, F. Arenou, C. Babusiaux, A. Barbieri, M. Pinamonti, A. Sozzetti, A. G. A. Brown, A. Vallenari, J. H. J. de Bruijne, T. Prusti, J. Bakker, A. Barbier, M. Biermann, O. L. Creevey, C. Ducourant, D. W. Evans, L. Eyer, C. Jordi, S. A. Klioner, U. Lammers, L. Lindegren, X. Luri, F. Mignard, S. Randich, P. Sartoretti, R. Smiljanic, P. Tanga, D. Teyssier, N. A. Walton, C. Aerts, C. A. L. Bailer-Jones, U. Bastian, M. Cropper, R. Drimmel, A. Hutton, F. Jansen, D. Katz, M. G. Lattanzi, C. Nicolas, C. Soubiran, F. Thévenin, F. van Leeuwen, R. Andrae, M. Audard, R. Blomme, J. Castañeda, F. De Angeli, C. Fabricius, M. Fouesneau, Y. Frémat, L. Galluccio, A. Guerrier, U. Heiter, E. Masana, R. Messineo, K. Nienartowicz, F. Pailler, P. Panuzzo, W. Roux, G. M. Seabroke, R. Sordo, G. Gracia-Abril, A. Mora, J. Portell, M. Altmann, K. Benson, J. Berthier, P. W. Burgess, D. Busonero, G. Busso, H. Cánovas, J. M. Carrasco, B. Carry, A. Cellino, N. Cheek, G. Clementini, Y. Damerdji, M. Davidson, P. de Teodoro, L. Delchambre, A. Dell'Oro, E. Fraile Garcia, D. Garabato, P. García-Lario, N. Garralda Torres, P. Gavras, R. Haigron, N. C. Hambly, D. L. Harrison, D. Hatzidimitriou, J. Hernández, S. T. Hodgkin, S. Jamal, G. Jevardat de Fombelle, S. Jordan, A. Krone-Martins, A. C. Lanzafame, A. Lobel, W. Löffler, A. Lorca, O. Marchal, P. M. Marrese, A. Moitinho, P. Montegriffo, K. Muinonen, M. Nuñez Campos, I. Oreshina-Slezak, P. Osborne, E. Pancino, T. Pauwels, A. Recio-Blanco, M. Riello, A. C. Robin, T. Roegiers, L. M. Sarro, C. Siopis, M. Smith, E. Utrilla, K. Weingrill, H. Zhao, U. Abbas, P. Ábrahám, A. Abreu Aramburu, S. Ahmed, V. S. Akhmetov, B. Alessi, D. Almeida, G. Altavilla, M. A. Álvarez, F. Anders, R. I. Anderson, E. Anglada Varela, T. Antoja, S. Baig, D. Baines, S. G. Baker, L. Balaguer-Núñez, Z. Balog, C. Barache, M. A. Barstow, S. Bartolomé, D. Bashi, J. -L. Bassilana, N. Baudeau, U. Becciani, M. Bellazzini, W. Beordo, M. Bernet, C. Bertolotto, S. Bertone, L. Bianchi, A. Binnenfeld, J. Bland-Hawthorn, T. Boch, C. Boeche, F. Boix Duran, A. Bombrun, D. Bossini, S. Bouquillon, J. Braine, L. Bramante, E. Breedt, N. Brouillet, B. Bucciarelli, A. G. Butkevich, R. Buzzi, I. Caballero, D. Cabezas, E. Caffau, R. Cancelliere, T. Cantat-Gaudin, D. Capilla Guilarte, R. Carballo, M. I. Carnerero, L. Casamiquela, A. R. Casey, M. Castellani, A. Castro-Ginard, V. Cesare, S. Chamarthi, P. Charlot, C. Chaudet, L. Chemin, A. Chiavassa, N. Chornay, D. Chosson, M. Chritin, W. J. Cooper, T. Cornez, A. Couanon, S. Cowell, N. Cristi-Cambiaso, M. Crosta, C. Crowley, M. Cruz Reyes, C. Dafonte, M. Dal Ponte, M. David, P. de Laverny, R. De March, G. De Somma, R. de Souza, A. de Torres, E. F. del Peloso, M. Delbo, A. Delgado, L. Denglos, T. E. Dharmawardena, F. Di Giacomo, C. Diener, E. Distefano, C. Dolding, I. Dolgakov, K. Dsilva, K. El-Badry, H. Enke, J. J. Escribano, P. Esquej, M. Fabrizio, S. Faes, S. Faigler, M. Fatović, G. Fedorets, A. Fernandez Centeno, J. Fernández-Hernández, P. Fernique, A. Fienga, F. Figueras, L. Filipello, C. Fouron, M. Gai, N. Gaillard, M. Galinier, A. Garcia-Serrano, A. Garofalo, E. Gerlach, R. Geyer, P. Giacobbe, G. Gilmore, S. Girona, G. Giuffrida, A. Gomboc, A. Gomez, J. González-Núñez, E. Gosset, M. Granvik, V. Gregori Barrera, B. Grieger, R. Guerra, R. Gutiérrez-Sánchez, J. -L. Halbwachs, S. Harnqvist, M. Haywood, A. Helmi, S. L. Hidalgo, T. Hilger, D. Hobbs, C. Hottier, H. E. Huckle, P. Huijse, J. Hurtado Moreno, M. Illingworth, Ó. Jiménez-Arranz, A. Jorissen, J. Juaristi Campillo, T. Juhasz, Z. Kaczmarek, I. N. Kallimanis, P. Kervella, S. Khanna, G. Kordopatis, A. J. Korn, Á. Kóspál, Z. Kostrzewa-Rutkowska, K. Kruszyńska, V. Lainey, S. Lambert, A. F. Lanza, C. F. P. Laporte, A. Latorre, J. -F. Le Campion, Y. Lebreton, T. Lebzelter, S. Leccia, N. Leclerc, I. Lecoeur-Taibi, G. Lecoutre, S. Liao, L. Liberato, E. Licata, T. A. Lister, Z. Liu, J. López-Miralles, C. Loup, M. Madarász, L. Mahy, K. Makan, H. Manche, R. Manick, R. G. Mann, M. Manteiga, C. P. Marcellino, J. M. Marchant, M. Marconi, D. Marín Pina, S. Marinoni, D. J. Marshall, J. Martín Lozano, L. Martin Polo, J. M. Martín-Fleitas, G. Marton, C. Mas, D. Mascarenhas, A. Masip, S. Massalkhi, P. J. McMillan, J. Meichsner, J. Merc, S. Messina, Sz. Mészáros, N. R. Millar, A. Mints, D. Mohamed, A. Mohandasan, D. Molina, R. Molinaro, L. Molnár, G. Monari, M. Monguió, A. Montero, L. Monti, S. Moreira, D. Morris, N. Mowlavi, R. Mudimadugula, T. Muraveva, C. Murphy, I. Musella, Z. Nagy, N. Nardetto, C. Navarrete, B. O'Brien, A. Ogden, J. Oliveira, C. Ordenovic, O. Orenstein, I. Ortiz de Landaluce, C. Pagani, I. Pagano, J. Palacios Calatayud, L. Palaversa, P. A. Palicio, L. Pallas-Quintela, M. Pawlak, S. Payne-Wardenaar, S. Pearson, A. Penttilä, X. Pérez-Couto, S. Perina, J. Phillips, F. -X. Pineau, E. Plachy, G. Plum, E. Poggio, A. Polidoro, D. Pourbaix, A. Prša, L. Pulone, M. Rainer, C. M. Raiteri, P. Ramos, M. Ramos-Lerate, M. Ratajczak, P. Re Fiorentin, C. Reylé, L. Rimoldini, C. Rios Diaz, V. Ripepi, A. Riva, H. -W. Rix, G. Rixon, N. Robichon, C. Robin, M. Romero-Gómez, N. Rowell, D. Ruz Mieres, K. A. Rybicki, G. Sadowski, A. Sáez Núñez, A. Sagristà Sellés, L. Sairam, J. Saiz Santos, V. Sanchez Gimenez, N. Sanna, T. Santana-Ros, M. Sarasso, M. Schölch, M. Schultheis, E. Sciacca, M. Semczuk, E. Serpell, S. Shahaf, A. Siebert, L. Siltala, E. Slezak, R. L. Smart, O. N. Snaith, E. Solano, T. Soler-Terricabras, F. Solitro, D. Souami, F. Spoto, L. A. Squillante, I. A. Steele, H. Steidelmüller, M. Stuhlinger, L. Szabados, M. Szilágyi, F. Taris, M. B. Taylor, R. Teixeira, T. Tepper-Garcia, W. Thuillot, L. Tolomei, N. Tonello, F. Torra, G. Torralba Elipe, M. Trabucchi, E. Trentin, M. Tsantaki, C. Turon, A. Ulla, N. Unger, M. van Leeuwen, O. Vanel, A. Vecchiato, M. Dirk, D. Vicente, E. Villar, S. Voutsinas, M. Weiler, M. Wicker, Ł. Wyrzykowski, A. Yoldas, J. Zorec, S. Zucker, A. Župić
- **备注**: 47 pages, 46 figures, 19 tables. Accepted for publication in A&A (Gaia DR4 special issue) - 27 November 2026
- **摘要**: Gaia DR4 提供了 150,059 个源的天体测量轨道解，主要在 200 pc 以内，光心质量函数 <0.5 M_sun。我们设计了轨道质量统计数据以筛选出稳健的解，并使用概率标准区分暗伴星与亮伴星。我们识别出 1,016 个 Gaia 天体测量感兴趣对象（<30 M_Jup）和 2,092 个 Gaia 棕矮星天体测量感兴趣对象（30-100 M_Jup）。在 1,800 个低于 120 M_Jup 的金样本伴星中，包含 566 个 M_2<13 M_Jup 的巨行星（553 个为新发现）。伴星质量分布显示出 15-35 M_Jup 的宽广棕矮星沙漠底部。联合拟合揭示了 Gaia-14 中可能存在近共面的 ~20 M_Jup 环双星行星，以及 PDS 70 中的第三颗行星 PDS 70 e（9.2 M_Jup）。
- **PDF**: https://arxiv.org/pdf/2612.06171v1

### From the flash to the wind. Following up the environmental response to the S255IR NIRS 3 accretion burst
- **分数**: 3
- **链接**  https://arxiv.org/abs/2612.06144v1
- **作者**: A. Caratti o Garatti, B. Stecklum, R. Fedriani, R. Cesaroni, A. Sanna, L. Moscadelli, T. Giannini, V. Wolf, J. Eislöffel, M. Koutoulaki, R. Garcia Lopez
- **备注**: Accepted by A&A for publication
- **摘要**: 我们研究了 S255 NIRS 3 中吸积爆发的演化，绘制了爆发通过周星环境的传播图景并特征化了该事件引发的物理变化。通过对比源区光谱与红移喷流腔光谱，我们利用谱线和连续谱探测了不同周星区域的时间响应。源区 Brγ 和 K 波段连续谱辐射作为吸积引擎的近乎瞬时追踪器呈现指数衰减；而追踪风的 H2 辐射比爆发前阶段增加了数量级，并在爆发最大值后 12 至 15 个月达到峰值。红移腔光谱揭示了显著的分层时间滞后。爆发演化最佳建模为吸积了一个约 2.3 木星质量的紧凑天体。
- **PDF**: https://arxiv.org/pdf/2612.06144v1

--- 
## 📚 学科: `stat.*`
> **本期总结**：本期 Stat（统计学）领域精选了应用统计与机器学习交叉的前沿研究。重点关注将大语言模型的推理能力编译为持久化、无额外 LLM 调用成本的时间序列异常检测程序（LLMDP-U），以及提出具备单峰性、良校准性与顺序感知能力的深层序回归模型（UnicornNet），在最佳运输损失与概率校准之间取得了突破。

### LLMDP-U: Compiling LLM Reasoning into Persistent Time-Series Anomaly Detectors
- **分数**: 6
- **链接**  https://arxiv.org/abs/2612.05082v1
- **作者**: Ziqi Zhu, Guanghui Wang, Zhihao Lin, Hao Huang, Bing Zhu, Ziyuan Li, Yingli Liu, Zhendong Bei, Peiyang He
- **备注**: 17 pages, 4 figures. Accepted at the TS-LIMITS Workshop, NeurIPS 2026
- **摘要**: 大语言模型（LLM）可以使异常检测适应异构时间序列，但现有的基于 LLM 的检测器将模型保留在评分循环中。我们提出了 LLMDP-U，将 LLM 用作检测器编译器：从参考前缀的统计特征和数值接口出发，生成并验证特定于序列的 Python 程序，以输出多个连续异常分数。保留的程序随后在没有进一步 LLM 调用的情况下执行。在 TSB-AD-U Eval-350 上的评估中，Opus 编译的程序实现了 0.5498 的平均 VUS-PR，比无 LLM 的规范程序高出 +0.0500，并在排行榜上排名第三。这开辟了介于固定数值检测器与循环基座模型推理之间的第三种设计视角。
- **PDF**: https://arxiv.org/pdf/2612.05082v1

### Unimodal, Calibrated, and Order-Aware: A Deep Architecture for Reliable Ordinal Regression
- **分数**: 4
- **链接**  https://arxiv.org/abs/2612.05653v1
- **作者**: Guy Ben Razon, Daniel Bazar, Jonathan Svirsky, Uri Shaham
- **备注**: Accepted to Transactions on Machine Learning Research (TMLR), 2026
- **摘要**: 序回归（Ordinal regression）旨在预测具有有序可能结果集合的离散因变量。然而，尊重类别的内在顺序与产生良校准的概率估计之间常存在权衡。为了解决这一冲突，我们提出了 UnicornNet，这是首个在保证单峰性的同时满足所有三个关键特性的方法：它利用最佳运输（OT）损失对序结构建模，采用新型保持准确率的机制促进良校准的概率，并引入强制输出分布单峰性的架构设计。在六个真实图像基准和一个表格数据集上，UnicornNet 在准确率和校准指标上均达到或超越了近期深度序回归模型。
- **PDF**: https://arxiv.org/pdf/2612.05653v1

--- 
## 📚 学科: `econ.*`
> **本期总结**：本周缺少高价值论文。

_本周缺少高价值论文_