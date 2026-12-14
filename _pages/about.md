---
permalink: /
title: "Tao Liu"
author_profile: true
redirect_from:
  - /about/
  - /about.html
featured_papers:
  - doi: 10.1145/3811393
    venue: ACM Transactions on Graphics · SIGGRAPH 2026
    role: First author
    summary: Jointly optimises structural topology and manufacturable fabric layers. In physical tests, the resulting laminates were up to 43.8% stiffer than specimens made with planar layers.
  - doi: 10.1145/3730922
    venue: ACM Transactions on Graphics · SIGGRAPH 2025
    role: Co-first author
    summary: Uses neural fields to co-optimise structural topology, curved layers, and fibre directions for multi-axis printing. Test specimens carried up to 33.1% higher failure loads than specimens with sequentially optimised designs.
  - doi: 10.1145/3763352
    venue: ACM Transactions on Graphics · SIGGRAPH Asia 2025
    role: Co-first author
    award: Best Paper Award
    summary: Uses spatial curves to define layer orientations and platform motion for multi-axis digital light processing. Robotic printing experiments demonstrated reduced overhang and stair-stepping problems.
  - doi: 10.1145/3658212
    venue: ACM Transactions on Graphics · SIGGRAPH 2024
    role: Co-first author
    summary: Uses neural implicit fields to generate curved layers across different geometric representations. The field gradients guide local print directions to reduce support and improve alignment with reinforcement directions.
---

I am a postdoctoral Research Associate at the [University of Manchester](https://www.manchester.ac.uk/). My research combines computational geometry, neural implicit representations, and topology optimisation for multi-axis 3D printing and robotic manufacturing. I develop methods that account for manufacturing constraints during design and validate them by printing and testing physical composite structures.

## Selected Research

<div class="selected-publications selected-publications--compact">
  {% for entry in page.featured_papers %}
    {% assign doi_url = entry.doi | prepend: 'https://doi.org/' %}
    {% assign paper = site.publications | where: 'paperurl', doi_url | first %}
    <article class="selected-publication">
      <div class="selected-publication__image">
        <img src="{{ paper.header.teaser | prepend: '/images/' | relative_url }}" alt="" loading="lazy">
      </div>
      <div class="selected-publication__content">
        <h3><a href="{{ paper.projecturl | default: paper.paperurl }}">{{ paper.title | escape }}</a></h3>
        <p class="selected-publication__venue">{{ entry.venue }} · {{ entry.role }}</p>
        {% if entry.award %}
          <p class="selected-publication__award">{{ entry.award }}</p>
        {% endif %}
        <p class="selected-publication__summary">{{ entry.summary }}</p>
      </div>
    </article>
  {% endfor %}
</div>

[View all publications]({{ '/publications/' | relative_url }})

## Honours and Awards

- **SIGGRAPH Asia 2025 Best Paper Award** for *Curve-Based Slicer for Multi-Axis DLP 3D Printing*. Five of the 1,106 technical paper submissions received the award (about 0.45%). [Conference award list](https://asia.siggraph.org/2025/program/award-winners/) · [University award record](https://research.manchester.ac.uk/en/prizes/best-paper-award-acm-siggraph-asia-2025/)
- **Monthly Paper Award, December 2025**, School of Engineering, University of Manchester, for [NeuralTOMO](https://ryantaoliu.github.io/NeuralTOMO/).

## Academic Service

I review for ACM SIGGRAPH, SIGGRAPH Asia, Eurographics, Pacific Graphics, and the ACM Symposium on Computational Fabrication.

Recent journal reviews include {% for journal in site.data.cv.service.recent_journal_reviews %}{% if forloop.last %}and {% endif %}*{{ journal }}*{% unless forloop.last %}, {% endunless %}{% endfor %}. I also review for *IEEE Transactions on Visualization and Computer Graphics* and *Computer-Aided Design*. [Full reviewing record]({{ '/cv/#academic-service' | relative_url }})

## Industry Collaboration

I worked with **Broetje-Automation and Airbus** on vector-field-guided toolpaths for continuous carbon fibre printing, and with the **National Composites Centre** to evaluate design tools for nonplanar continuous fibre additive manufacturing. [Project portfolio]({{ '/portfolio/' | relative_url }})

## Teaching and Software

I taught [Computational Fabrication with Multi-Axis 3D Printing]({{ '/teaching/vector3dp/' | relative_url }}) at SIGGRAPH Asia 2026. A follow-up workshop is planned for **22 March 2027** at the University of Manchester. [Course materials and workshop details](https://ryantaoliu.github.io/Vector3DP/)

Open-source tools include [NeuralSlicer](https://github.com/RyanTaoLiu/NeuralSlicer), [NeuralTOMO](https://github.com/RyanTaoLiu/NeuralTOMO), and [BoboSlicer](https://github.com/RyanTaoLiu/BoboSlicer).

## Education

- **Ph.D. (2023–2026)**, University of Manchester. Supervised by Professor Charlie C. L. Wang. Thesis titled *Intelligent Geometric Frameworks for Integrated Design and Manufacturability in Multi-DoF Composite Fabrication*.
- **B.S. and M.S. in Computational Mathematics**, Central South University.

[View CV]({{ '/cv/' | relative_url }})
