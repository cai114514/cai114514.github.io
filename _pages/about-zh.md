---
permalink: /zh/
title: ""
excerpt: ""
lang: zh
author_profile: true
---

<span class='anchor' id='about-me'></span>

你好！我是**章润勋**（Runxun Zhang），目前就读于**中国科学院自动化研究所（CASIA）**攻读硕士学位，师从[魏靖伟](https://weijingwei-ai-research.github.io/zh/)副研究员。2026 年本科毕业于**中山大学**微电子科学与工程专业。

我的主要研究方向为**大语言模型智能体（LLM Agents）**与**智能体强化学习（Agentic RL）**，重点探索其在**医学人工智能**（如辅助医生阅片、智能诊疗决策）中的应用。在此之前，本科阶段曾主要从事模拟与射频集成电路（芯片）设计。完整发表记录可访问我的[谷歌学术（Google Scholar）](https://scholar.google.com/citations?user=VK4upJIAAAAJ)主页。

欢迎学术交流与项目合作，联系邮箱：zhangrunxun2026[at]ia.ac.cn。


<span class='anchor' id='news'></span>
# 🔥 最新动态
- *2026.11*：&nbsp;📄 关于“工具增强型医疗智能体证据治理”的新论文上线 arXiv！
- *2026.11*：&nbsp;🏅 赴广西南宁出席全国医保影像 AI 识图大赛[颁奖仪式](https://www.nhsa.gov.cn/art/2026/11/7/art_14_23329.html)并领取一等奖，接受[新华社](https://h.xinhuaxmt.com/vh512/share/13370906?docid=13370906&newstype=1001&d=13528f7&channel=weixin)采访，并受邀在北京 2026 全国放射学学术大会（CCR 2026）“群英会”作成果展示。
- *2026.10*：&nbsp;🥇 荣获 **2026 年全国医保影像 AI 识图大赛一等奖**（全国 1,332 支参赛队伍中仅 23 支获一等奖），所在赛道为赛道八（胸片·自建模型组），并夺得初赛全国第一名。
- *2026.06*：&nbsp;🎓 获评中山大学**优秀毕业生**（全校前 5%），本科毕业论文获评中山大学**优秀本科毕业论文**（全校前 5%）。
- *2026.02*：&nbsp;🎉 论文 **MorphSeek** 被计算机视觉顶级国际会议 **CVPR 2026** 录用为 **Highlight（亮点论文）**（16,092 篇有效投稿中仅录用 575 篇，前 3.6%）！
- *2025.11*：&nbsp;📄 论文 MorphSeek 上线 arXiv。
- *2025.10*：&nbsp;📄 一篇关于 CMOS 射频功率放大器的论文被国际会议 ICICM 2025 录用为**口头报告（Oral）**。
- *2024.10*：&nbsp;🏆 荣获**本科生国家奖学金**（全国前 0.2%）。

<span class='anchor' id='publications'></span>
# 📝 发表论文

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='/images/fig_cieg.jpg' alt="CIEG" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Not All Evidence Is Admissible: Evidence Governance for Tool-Augmented Medical Agents](https://arxiv.org/abs/2611.22169)
<div class="paper-zh-title">并非所有证据都可采信：面向工具增强型医疗智能体的证据治理</div>

**Runxun Zhang**, Onofrio Antonio Catalano, Jinqiao Wang, Jingwei Wei

[**arXiv**](https://arxiv.org/abs/2611.22169)

- 揭示了能调用外部医学工具的大模型智能体容易受到“证据劫持”的现象——一旦工具输出出错，模型推理就会被直接误导。为此提出 CIEG 治理框架，引入独立的“审查模块”把关哪些工具结果可以作为有效证据进入诊断。该方法无需重新训练模型，在同等参数规模下，于 MedQA、MedMCQA、NEJM 医学问答以及眼底青光眼、胸片肺炎等诊断基准上均取得最优准确率。
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CVPR 2026 Highlight</div><img src='/images/fig_morphseek.jpg' alt="MorphSeek" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MorphSeek: Fine-grained Latent Representation-Level Policy Optimization for Deformable Image Registration](https://arxiv.org/abs/2511.17392)
<div class="paper-zh-title">MorphSeek：面向可形变医学影像配准的细粒度隐空间策略优化</div>

**Runxun Zhang\***, Yizhou Liu, Dongrui Li, Bo Xu, Jingwei Wei\*

[**arXiv**](https://arxiv.org/abs/2511.17392) &nbsp; [**CVF Open Access**](https://openaccess.thecvf.com/CVPR2026?day=all) &nbsp; [**代码仓库**](https://github.com/cai114514/MorphSeek)

- **CVPR 2026 Highlight（计算机视觉顶会亮点论文）**：16,092 篇有效投稿中仅 575 篇入选（前 3.6%）。
- 针对不同时间或不同设备拍摄的医学影像难以精准对齐（影像配准）的问题，将配准过程重新建模为隐空间特征上的策略优化，并采用强化学习算法 GRPO 进行训练。在几乎不增加参数量的前提下，于脑部 OASIS、肝脏 LiTS 以及腹部 MR-CT 跨模态数据集上均取得了稳定的精度（Dice 指标）提升。
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICICM 2025 Oral</div><img src='/images/icicm_pa.jpg' alt="PA" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[A 2.4–2.6 GHz CMOS High Linearity Power Amplifier with MGTR and Harmonic Trap Techniques](https://ieeexplore.ieee.org/abstract/document/11316054)
<div class="paper-zh-title">基于多栅晶体管与谐波陷波技术的 2.4–2.6 GHz 高线性度 CMOS 功率放大器</div>

**Runxun Zhang**, Gengzhen Qi

[**IEEE Xplore**](https://ieeexplore.ieee.org/abstract/document/11316054)

- 本科阶段独立第一作者研究成果，受邀在安徽大学（合肥）举办的 ICICM 2025 国际会议上作**口头报告（Oral）**。针对无线通信芯片中射频信号放大易失真的难题，基于 65nm CMOS 工艺结合多栅晶体管与二次谐波陷波技术，显著提升了功放的信号保真度（后仿真指标：饱和输出功率 Psat 30.32 dBm，OP1dB 28.48 dBm，OIP3 38.58 dBm）。
</div>
</div>

\* 表示同等贡献。

<span class='anchor' id='projects'></span>
# 🛠 项目经历

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">全国大赛</div><img src='/images/mic2026_award_talk.jpg' alt="南宁颁奖仪式演讲" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**面向胸片筛查的多检测器协同共识算法**（2026 年全国医保影像 AI 识图大赛 · 赛道八）

中科院自动化所 X-Vision 团队算法负责人。

[**国家医保局官方报道**](https://www.nhsa.gov.cn/art/2026/11/7/art_14_23329.html) &nbsp; [**新华社专访**](https://h.xinhuaxmt.com/vh512/share/13370906?docid=13370906&newstype=1001&d=13528f7&channel=weixin) &nbsp; [**央视《朝闻天下》报道**](https://tv.cctv.com/2026/11/06/VIDEvifuK7DPw0YsV4szsTJj261106.shtml)

- 首届国家级医保影像 AI 大赛，由国家医疗保障局与广西壮族自治区人民政府联合主办，获央视新闻频道（CCTV-13）《朝闻天下》报道：全国 8 个病种赛道共 1,332 支队伍参赛，最终仅评出 23 项一等奖。
- 独立设计全流程智能识图算法：先通过解剖感知模块对胸片质量进行把关，再构建模拟医院“专家会诊”的多检测器协同框架——多个不同结构的模型各自提名疑似病灶，交由独立复核模型逐一验证，最后由仲裁模型作出综合判断，有效降低漏诊与误报。
- 在胸片自建模型组中斩获**初赛全国第 1 名**（124.37 分）和**决赛一等奖**。
- 代表团队赴南宁参加决赛答辩与颁奖典礼（由国家及自治区领导现场颁奖），接受新华社采访，并受邀出席广西科技厅主办的大赛成果转化交流会。
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">临床转化</div><img src='/images/ccr2026_experts.jpg' alt="CCR 2026 与放射学专家合影" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**从赛场走向临床：获放射学界权威专家认可**（2026 全国放射学学术大会 CCR 群英会 · 北京）

- 受邀在第 33 届全国放射学学术大会（CCR 2026，北京）“群英会”作专题成果汇报；与核心队友一同拜会中华医学会放射学分会主任委员陈敏教授、副主任委员卢洁教授并合影（如图）。
- 在 10 万例真实世界胸片筛查队列验证中，医生只需优先复核系统风险评分最高的 20% 病例，即可覆盖待评估病灶中 **93.7%–98.2%** 的阳性患者，显著减轻一线医生阅片压力。目前该系统正与东南大学附属中大医院等多家三甲医院合作推进临床示范应用。
</div>
</div>

<div class='paper-box'>
<div class='paper-box-text' markdown="1">

**多期相腹部 MRI 3D-CLIP 医学基础模型**（科研实习生，中科院自动化所紫东太初大模型中心，2025.03 – 2025.09）

- 面向多期相腹部核磁共振（MRI）肝脏局灶性病变的多模态医学基础模型（由三维影像编码器与放射报告文本编码器组成），支持下游病灶检测、分类与辅助诊断任务。
- 负责核心数据处理管线：整合来自多家医院的 MRI 影像序列，完成数据完整性校验、去重、病灶分割及跨期相影像配准。项目中遇到的医学影像配准难题，直接启发并催生了后续的 CVPR Highlight 论文 MorphSeek。
</div>
</div>

<span class='anchor' id='earlier-work'></span>
# 🧪 早期科研与芯片设计

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">台积电 65nm 流片</div><img src='/images/sar_adc_layout.jpg' alt="SAR ADC 芯片版图" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**4 通道 8 位 800 MSPS 时间交织 SAR ADC 芯片**（TSMC 65nm 工艺，2024.11 – 2026.01）

中山大学微电子科学与技术学院数模混合集成系统实验室核心成员。

- **本科期间即完成台积电（TSMC）65nm 工艺芯片流片，真实芯片已制造回片并完成实测**，完整走通从电路设计到硅片验证的全流程。
- 独立负责其中一路 8 位 200 MSPS 异步逐次逼近型模数转换器（Sub-SAR ADC）的端到端研发：涵盖电路原理图设计、前仿真、全定制芯片版图绘制（如图）及后仿真验证。
- 采用栅压自举采样开关、单调切换策略 CDAC 阵列、双尾型比较器以及改进型直通 SAR 逻辑电路。后仿真结果（TT 工艺角，27 °C，f<sub>in</sub> = 99.41 MHz）：**SNDR 48.59 dB，SFDR 54.97 dB**。
- 与两位队友协作完成四通道时间交织架构、噪声整形与通道失配校准算法。
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">射频芯片</div><img src='/images/nbiot_tx.jpg' alt="NB-IoT 射频发射机架构" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**射频发射机与功率放大器设计**（2023.12 – 2025.12）

中山大学本科科研，指导教师：[亓庚浈](https://mst.sysu.edu.cn/teacher/439)副教授。

- **NB-IoT 物联网射频发射机**（校级大创项目，如图）：负责电感负载共源共栅 AB 类功率放大器的电路设计、仿真与芯片版图绘制。
- **2.4 GHz 开关电容功率放大器**：参加第八届全国大学生集成电路创新创业大赛（IEEE 杯），后仿真饱和功率 Psat 23.54 dBm、系统效率 SE 38.03%，获华南赛区三等奖。
- **高线性度 2.4 GHz CMOS 功率放大器**（校级大创项目）：研究成果发表为上述 ICICM 2025 口头报告论文。
</div>
</div>

<span class='anchor' id='honors'></span>
# 🎖 荣誉与奖项

**竞赛获奖**

- *2026.10* 全国一等奖（决赛，1,332 支队伍中仅 23 支）及初赛第一名，2026 年全国医保影像 AI 识图大赛 · 赛道八（胸片·自建模型组）
- *2024.07* 华南赛区三等奖，第八届全国大学生集成电路创新创业大赛（IEEE 杯）
- *2024.02* 二等奖（Honorable Mention），美国大学生数学建模竞赛（MCM）
- *2023.12* 广东省二等奖，第五届全国大学生数学竞赛（广东赛区）

**奖学金与荣誉称号**

- *2026.06* 中山大学优秀毕业生（全校前 5%）
- *2026.06* 中山大学优秀本科毕业论文（全校前 5%）
- *2025.10* 中山大学本科优秀学生奖学金二等奖
- *2024.10* 本科生国家奖学金，中华人民共和国教育部（全国前 0.2%）
- *2024.10* 中山大学本科优秀学生奖学金一等奖
- *2023.10* 中山大学本科优秀学生奖学金一等奖

<span class='anchor' id='educations'></span>
# 📖 教育背景
- *2026.09 – 至今*，中国科学院自动化研究所（北京），硕士研究生。导师：[魏靖伟](https://weijingwei-ai-research.github.io/zh/)副研究员。
- *2022.09 – 2026.06*，中山大学，微电子科学与工程专业，工学学士。本科科研导师：[亓庚浈](https://mst.sysu.edu.cn/teacher/439)副教授。
