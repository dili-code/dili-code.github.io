---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **Ph.D.** in Xidian University, 2023 - Present
* **M.S.** in Xidian University, 2018 - 2021
* **B.S.** in Xidian University, 2014 - 2018

Work Experience
======
* **R&D Engineer**, Baidu, 2021 - 2023

Research Interests
======
* 3D Scene Understanding & 3D Gaussian Splatting (3DGS)
* 3D Affordance Reasoning & Embodied AI
* Vision-Language Models & Cross-View Spatial Intelligence
* Hyperspectral Image Analysis, Meta-Learning & Reinforcement Learning

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
