---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Hi there, I'm Xinrui (Ryan) Jiang, a master's student in EE at Stanford University. Prior to that, I received my B.Eng from Fudan University. During my undergraduate study, I was fortunate to be advised by Professor <a href='https://taco-group.github.io/index.html'>Zhengzhong Tu</a> at Texas A&M University and Professor <a href='https://nmr.mgh.harvard.edu/~berkin/index.html'>Berkin Bilgic</a> at Martinos Center for Biomedical Imaging/Harvard Medical School. 

I am interested in steering generative models and agents toward what people actually intend, particularly when that intent is hard to specify. I have approached this through conditional generation, and more recently through evaluation and verification as feedback for agents in open-ended tasks such as automated research, where I see judgment, or research taste, as the central bottleneck.

# 📝 Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='sfx_completion.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Game Sound-Effect Completion with Event-Level Transformation Hints**

**Xinrui Jiang**, Heng Yu

[**Paper**](https://arxiv.org/abs/2609.39044) · [**Code**](https://github.com/Xinrui-Jiang/sfx-completion-hints)

- We complete a new game skin's ability sound effects from the base-skin audio, already-finished target assets, and a design description. A pipeline aligns 5.6K paired ability sequences from League of Legends, and a fine-tuned Stable Audio 3 model uses a signed soft mask to let designers set how much each event should change.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2025</div><img src='images/4kagent.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**4KAgent: Agentic Any Image to 4K Super-Resolution**

Yushen Zuo, Qi Zheng, Mingyang Wu, **Xinrui Jiang**, Renjie Li, Jian Wang, Yide Zhang, Gengchen Mai, Lihong V. Wang, James Zou, Xiaoyu Wang, Ming-Hsuan Yang, Zhengzhong Tu

[**Paper**](https://arxiv.org/abs/2507.07105) · [**Code**](https://github.com/taco-group/4KAgent) · [**Project Page**](https://4kagent.github.io/)

- We present 4KAgent, an agentic image super-resolution generalist designed to universally upscale any image to 4K resolution, regardless of input type, degradation level, or domain.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ISMRM 2024</div><img src='images/nlcgnet.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**NLCG-Net: A Model-Based Zero-Shot Learning Framework for Undersampled Quantitative MRI Reconstruction**

**Xinrui Jiang**, Yohan Jun, Jaejin Cho, Mengze Gao, Xingwang Yong, Berkin Bilgic

[**Paper**](https://arxiv.org/abs/2401.12004) · [**Code**](https://github.com/Xinrui-Jiang/NLCG-Net) · [**Presentation**](https://www.youtube.com/watch?v=nFp378a-ygU)

- We purposed NLCG-Net, a model-based and data-driven framework achieved via self-supervised learning, which incorporates nonlinear conjugate gradient optimization and Neural Network Regularization in a iterative manner and achieves zero-shot quantitative MRI reconstruction.
</div>
</div>

# 💻 Internships
- *2026.06 - 2026.09*, Machine Learning Engineer at [DoorDash](https://merchants.doordash.com/en-us).
  <span class="internship-summary">Agentic editing orchestrator for multi-defect video repair</span>
- *2025.03 - 2025.08*, Machine Learning Engineer at [Microsoft](https://www.microsoft.com/en-us/aprd/aboutus/team-stca).
  <span class="internship-summary">Failure-driven, self-refining LLM-as-a-Judge for large-scale generative media evaluation</span>
- *2024.01 - 2024.04*, Machine Learning Engineer at [TikTok/Bytedance](https://www.bytedance.com/en-us/).
  <span class="internship-summary">Multimodal content understanding and unsupervised mining for short-form video</span>

# 🎖 Selected Awards
- *2023.09* Suiwei Scholarship (top 1%)
- *2022.09* National Scholarship (top 1%)

# 🌟 Fun
In my spare time, I enjoy running (about 3.2 miles each time), building LEGO sets, and hanging out with my American Shorthair cat, Dafu.

<div class="fun-gallery">

  <img src="{{ site.baseurl }}/images/fun_1.jpg" alt="My LEGO collection">

  <img src="{{ site.baseurl }}/images/my_dafu.jpg" alt="My cat Dafu">

</div>

# 📌 Projects {#projects}

<div class='paper-box'><div class='paper-box-image'><div><img src='{{ site.baseurl }}/images/harbor_viewer.jpg' alt="Harbor Trajectory Viewer" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Harbor Trajectory Viewer**

[**Code**](https://github.com/Xinrui-Jiang/harbor-trajectory-viewer)

- A local web app for browsing, auditing and annotating [Harbor](https://harborframework.com) tasks and ATIF agent trajectories. It replays each run as a chat with a file tree that follows the current step, compares two runs side by side from their first divergence point, and supports per-run and per-step annotation with JSONL export.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Stanford CS 448Z</div><img src='{{ site.baseurl }}/images/cs448z_cat_chaos.jpg' alt="Cat Chaos scene" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**Physics-Based Animation and Sound**

[**Code**](https://github.com/Xinrui-Jiang/cs448z-physics-based-animation-sound) · [**Kitchen Demo**](https://github.com/Xinrui-Jiang/cs448z-physics-based-animation-sound/tree/main/hw2-kitchen-modal-sound) · [**Cat Chaos Demo**](https://github.com/Xinrui-Jiang/cs448z-physics-based-animation-sound/tree/main/hw3-cat-chaos)

- Three audiovisual simulation projects for Stanford CS 448Z. Blender rigid-body scenes export collision and animation events that drive physically based sound synthesis, covering modal impact sound, acceleration noise, bubble acoustics, glass fracture, scraping, and fire.
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><img src='{{ site.baseurl }}/images/sumforu.png' alt="SumForU" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

**SUMFORU: An LLM-Based Review Summarization Framework for Personalized Purchase Decision Support**

[**Report**](https://arxiv.org/abs/2512.11755) · [**Code**](https://github.com/Harry20030331/SumForU)

- We developed SumForU, a persona-steerable review summarization system built on Thinking Machine's Tinker platform. This system fine-tunes LLMs on Amazon 2023 reviews and optimizes for user-aligned summaries via preference-based reinforcement learning.
</div>
</div>
