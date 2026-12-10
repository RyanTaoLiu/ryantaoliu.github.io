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
  - doi: 10.1145/3763352
    venue: ACM Transactions on Graphics · SIGGRAPH Asia 2025
    role: Co-first author
    award: Best Paper Award
  - doi: 10.1145/3658212
    venue: ACM Transactions on Graphics · SIGGRAPH 2024
    role: Co-first author
---

I am a postdoctoral Research Associate at the [University of Manchester](https://www.manchester.ac.uk/). I develop computational design and optimization methods for multi-axis 3D printing, fibre-reinforced composites, and robotic manufacturing.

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
      </div>
    </article>
  {% endfor %}
</div>

[View all publications]({{ '/publications/' | relative_url }})

## Teaching and Software

I taught [Computational Fabrication with Multi-Axis 3D Printing]({{ '/teaching/vector3dp/' | relative_url }}) at SIGGRAPH Asia 2026. A follow-up workshop is planned for **22 March 2027** at the University of Manchester. [Course materials and workshop details](https://ryantaoliu.github.io/Vector3DP/)

Open-source tools include [NeuralSlicer](https://github.com/RyanTaoLiu/NeuralSlicer), [NeuralTOMO](https://github.com/RyanTaoLiu/NeuralTOMO), and [BoboSlicer](https://github.com/RyanTaoLiu/BoboSlicer). See the [portfolio]({{ '/portfolio/' | relative_url }}) for research and industry projects.

## Education

- **Ph.D. (2023–2026)**, University of Manchester. Supervised by Professor Charlie C. L. Wang. Thesis titled *Intelligent Geometric Frameworks for Integrated Design and Manufacturability in Multi-DoF Composite Fabrication*.
- **B.S. and M.S. in Computational Mathematics**, Central South University.

[CV and academic service]({{ '/cv/' | relative_url }})
