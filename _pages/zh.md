---
layout: single
title: "刘韬"
permalink: /zh/
author_profile: true
representative_papers:
  - doi: 10.1145/3811393
    title: 层合复合材料的结构与半连续铺层协同优化
    conference: SIGGRAPH 2026
    role: 第一作者
    image_alt: 半连续织物铺层的优化结果与制造样件
    summary: 将结构拓扑与近等厚的半连续织物铺层一并优化，并建模铺层边界处的层间各向异性。与平面铺层试件相比，优化后的层合复合材料刚度最高提升 43.8%。
  - doi: 10.1145/3730922
    title: 纤维增强复合材料的结构、曲面层与纤维路径协同优化
    conference: SIGGRAPH 2025
    role: 共同第一作者，署名第一
    image_alt: 纤维增强复合材料的结构、曲面层与路径优化结果
    summary: 用三个神经隐式场分别描述结构形状、曲面层与纤维方向，在同一框架中兼顾力学性能和多轴打印约束。与依次优化结构和制造过程的方法相比，试件的破坏载荷最高提升 33.1%。
    award: 曼彻斯特大学工程学院月度论文奖（Monthly Paper Award）
  - doi: 10.1145/3658212
    title: 面向多轴 3D 打印的神经隐式切片
    conference: SIGGRAPH 2024
    role: 共同第一作者，署名第一
    image_alt: 神经隐式切片生成的曲面层与多轴 3D 打印样件
    summary: 用神经网络学习空间变形，再从隐式场中提取非平面打印层。该方法适用于不同几何表示，可利用场梯度优化局部打印方向，减少支撑并改善打印方向与设计要求的匹配。
  - doi: 10.1145/3763352
    title: 基于空间曲线的多轴 DLP 3D 打印切片
    conference: SIGGRAPH Asia 2025
    role: 共同第一作者
    image_alt: 多轴 DLP 打印设备、切片结果与实物样件
    summary: 以空间曲线控制各层的方向和打印平台运动，缓解大悬垂与阶梯纹问题。通过机器人多轴数字光处理（DLP）打印实验验证了复杂几何体的制造效果。
    award: SIGGRAPH Asia 2025 技术论文最佳论文奖（Best Paper Award）
    award_url: https://asia.siggraph.org/2025/program/award-winners/
  - doi: 10.1145/3763355
    title: 面向混合增减材制造的逆操作工艺规划
    conference: SIGGRAPH Asia 2025
    role: 共同第一作者
    image_alt: 混合增减材制造的逆向规划过程与加工样件
    summary: 从目标形状反向推导加工步骤，为增材沉积与减材加工生成可执行的操作序列，并通过制造实验验证规划结果。
  - doi: 10.1016/j.compositesb.2025.112154
    title: 主应力引导的高覆盖率空间连续纤维打印路径
    role: 共同第一作者
    image_alt: 主应力引导的连续纤维路径与打印实验
    summary: 由主应力方向生成间距近似均匀的连续纤维路径，并改善孔洞周围等应力集中区域的纤维覆盖。实验中的纤维覆盖率达到 87.5% 至 90.6%，与较稀疏路径制造的试件相比，破坏载荷最高提升 84.6%。
---

我是**刘韬（Tao Liu）**，在英国曼彻斯特大学担任**博士后研究人员（Research Associate）**。我的研究聚焦于**智能制造、机器人辅助设计与制造、复合材料设计与制造优化**，并涉及计算几何、拓扑优化、神经隐式表示与多轴增材制造。

## 研究概况

{% assign sole_first_papers = site.publications | where: 'author_role', 'first-author' %}
{% assign listed_first_coauthored = site.publications | where: 'author_role', 'first-author-cofirst' %}
{% assign listed_first_papers = sole_first_papers | concat: listed_first_coauthored %}
{% assign other_cofirst_papers = site.publications | where: 'author_role', 'cofirst' %}
{% assign first_author_papers = listed_first_papers | concat: other_cofirst_papers %}
{% assign first_author_tog = first_author_papers | where_exp: "paper", "paper.venue contains 'ACM Transactions on Graphics'" %}
{% assign first_author_composites = first_author_papers | where: "venue", "Composites Part B: Engineering" %}
本站收录 **{{ site.publications.size }} 篇学术论文**，其中**第一作者或共同第一作者 {{ first_author_papers.size }} 篇**（署名第一 {{ listed_first_papers.size }} 篇）。这 {{ first_author_papers.size }} 篇论文包括 *ACM Transactions on Graphics* **{{ first_author_tog.size }} 篇**（CCF A 类、中科院一区 Top）和 *Composites Part B: Engineering* **{{ first_author_composites.size }} 篇**（中科院一区 Top）。

以共同第一作者获得 **SIGGRAPH Asia 2025 技术论文最佳论文奖（Best Paper Award）**。该届会议共收到 1,106 篇技术论文投稿，5 篇获奖，约占投稿总数的 **0.45%**。[会议获奖名单](https://asia.siggraph.org/2025/program/award-winners/) · [曼彻斯特大学获奖记录](https://research.manchester.ac.uk/en/prizes/best-paper-award-acm-siggraph-asia-2025/)

## 教育与科研经历

- **现任博士后研究人员**，英国曼彻斯特大学，合作教授为 Charlie C. L. Wang。
- **2023–2026 年**在英国曼彻斯特大学攻读生产与制造工程博士。博士论文为 *Intelligent Geometric Frameworks for Integrated Design and Manufacturability in Multi-DoF Composite Fabrication*。
- **2020 -- 2023**：科研助理，中南大学；研究数值几何处理、RBF 曲面重建与大规模自适应晶格结构建模/切片。
- **2017 -- 2020**：理学硕士，计算数学，中南大学。
- **2013 -- 2017**：理学学士，信息与计算科学，中南大学。

## 代表作

<div class="selected-publications">
  {% for entry in page.representative_papers %}
    {% assign doi_url = entry.doi | prepend: 'https://doi.org/' %}
    {% assign paper = site.publications | where: 'paperurl', doi_url | first %}
    {% assign paper_link = paper.projecturl | default: paper.paperurl %}
    <article class="selected-publication">
      <a class="selected-publication__image" href="{{ paper_link }}">
        <img src="{{ paper.header.teaser | prepend: '/images/' | relative_url }}" alt="{{ entry.image_alt | escape }}" loading="lazy">
      </a>
      <div class="selected-publication__content">
        <h3><a href="{{ paper_link }}">{{ entry.title }}</a></h3>
        <p class="selected-publication__original-title" lang="en">{{ paper.title | escape }}</p>
        <p class="selected-publication__authors">{{ paper.authors | escape | replace: 'Tao LIU', '<strong>Tao LIU</strong>' }}</p>
        <p class="selected-publication__venue">
          {% if entry.conference %}
            <em>ACM Transactions on Graphics</em> · {{ entry.conference }} · CCF A 类 · 中科院一区 Top
          {% else %}
            <em>{{ paper.venue }}</em> · {{ paper.date | date: '%Y' }} · 中科院一区 Top
          {% endif %}
          · {{ entry.role }}
        </p>
        {% if entry.award %}
          <p class="selected-publication__award">
            {% if entry.award_url %}<a href="{{ entry.award_url }}">{{ entry.award }}</a>{% else %}{{ entry.award }}{% endif %}
          </p>
        {% endif %}
        <p class="selected-publication__summary">{{ entry.summary }}</p>
      </div>
    </article>
  {% endfor %}
</div>

### 近期合作论文

- [连续纤维增强复合材料的拓扑与工具路径协同优化](https://doi.org/10.1016/j.compositesb.2026.114436) · *Composites Part B: Engineering*，中科院一区 Top，2026 年 12 月在线发表，编入 2027 年卷期。通过控制标量场奇点，协同优化复合材料的结构拓扑与连续纤维路径。
- [混合增减材制造中的可扩展、畸变感知工艺规划](https://yongxue-chen.github.io/hybManuFieldOpt/) · *ACM Transactions on Graphics*，SIGGRAPH Asia 2026，CCF A 类、中科院一区 Top。用连续场描述制造中间状态，在规划增材和减材操作时同时考虑变形、结构强度与加工时间。
- [基于神经隐式场的多轴制造工艺规划](https://neelotpal-d.github.io/Implicit_MultiAxis/) · *Computer-Aided Design*，2026 年，CCF B 类、中科院三区。在同一优化过程中生成曲面层与工具路径，并直接考虑刀具或打印头的碰撞约束。

[查看全部论文]({{ '/publications/' | relative_url }})

CCF 等级按刊载期刊标注，中科院分区采用 2025 年版大类分区。[CCF 推荐目录](https://www.ccf.org.cn/Academic_Evaluation/CGAndMT/) · [TOG](https://www.ablesci.com/journal/detail?id=nr01pV) · [Composites Part B](https://www.ablesci.com/journal/detail?id=5kw0j5) · [Computer-Aided Design](https://www.ablesci.com/journal/detail?id=pe99Ep)

## 科研项目与开源软件

- **Broetje-Automation GmbH / Airbus**：连续碳纤维 3D 打印的矢量场引导工具路径规划。
- **英国国家复合材料中心（NCC）**：非平面连续纤维增材制造设计工具评估。
- **IAA Starter Fund / BambuLab UK**：面向消费级增材制造的智能切片软件技术转化。
- 开源软件：[NeuralSlicer](https://github.com/RyanTaoLiu/NeuralSlicer)、[NeuralTOMO](https://github.com/RyanTaoLiu/NeuralTOMO)、[BoboSlicer](https://github.com/RyanTaoLiu/BoboSlicer)。

## 学术服务与教学

近期审稿期刊包括{{ site.data.cv.service.recent_journal_reviews | join: '、' }}。

担任 ACM SIGGRAPH / SIGGRAPH Asia、ACM Symposium on Computational Fabrication、Computer-Aided Design、Computer Aided Geometric Design、IEEE Transactions on Visualization and Computer Graphics、Eurographics、Pacific Graphics、CAD/Graphics、Computers \& Graphics、Graphical Models、Advances in Engineering Software 等国际会议与期刊审稿人。

曾担任曼彻斯特大学助教，参与 *Introduction to Programming 1*、*Fundamentals of Computer Architecture*、*Graphics & Virtual Environments*、*Additive Manufacturing & 3D Product Modelling* 与 *Experimental Methods* 等课程教学。

在吉隆坡 [SIGGRAPH Asia 2026 多轴 3D 打印课程]({{ '/teaching/vector3dp/' | relative_url }})中，我讲授设计与制造协同优化，并共同带领学员使用 Vector3DP 进行切片、工具路径规划和 G-code 生成。后续工作坊计划于 **2027 年 3 月 22 日**在曼彻斯特大学 Nancy Rothwell Building 举办。[课程资料和后续安排](https://ryantaoliu.github.io/Vector3DP/)
