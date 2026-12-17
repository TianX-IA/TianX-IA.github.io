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

Hi, I'm Tian Xia, a master's student in Computational Science and Engineering at Harvard University, where I work with Prof. [Qianqian Wang](https://qianqianwang68.github.io/) and Prof. [Yilun Du](https://yilundu.github.io/). I earned my B.S. in Honors Computer Science, Honors Mathematics, and Data Science at the University of Michigan, Ann Arbor, where Prof. [Joyce Chai](https://web.eecs.umich.edu/~chaijy/) advised my honors thesis at the [SLED Lab](https://sled.eecs.umich.edu/). Outside of research, I enjoy skiing, karting, and flying to different cities to explore.


# Research

I study how visual models represent the structure and motion of the physical world. I started with video generation, where an object can change appearance from frame to frame even when each frame looks plausible. That led me to 3D reconstruction from unposed images and then to tracking how objects move in world coordinates, even when the camera is moving. I'm interested in how robots can use those motion cues to manipulate unfamiliar objects and update what they know through interaction.

I also study how feedback shapes what multimodal models learn. In clinical vision–language modeling, I ask how feedback can help a model rank patients with a condition above those without it using chest X-rays and health records.

# Publications 

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2026 (Spotlight)</div><img src='images/mose3-figure1.png' alt="MoSE3 Figure 1: dense SE(3) predictions for rigid, articulated, and non-rigid motion" width="100%" loading="lazy"></div></div>
<div class='paper-box-text' markdown="1">

[MoSE3: Learning World-Space SE(3) at Every Pixel](https://mose3-tracker.github.io/)

Jiahuan Cheng\*, Zhiyi Li\*, **Tian Xia**\*, Ruojin Cai, Yilun Du, Qianqian Wang

MoSE3 estimates per-pixel 3D rotation and translation in world coordinates from a single video. I built the Art-Kubric simulation pipeline for articulated motion and led benchmark design and data-mixture ablations.

\[[**Project**](https://mose3-tracker.github.io/)\]\[[**Arxiv**](https://arxiv.org/abs/2610.03716)\]\[[**Paper**](https://arxiv.org/pdf/2610.03716)\]\[[**Code**](https://github.com/mose3-tracker/MoSE3)\]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/ranking-pe.png' alt="Ranking-PE overview of multimodal clinical diagnosis and ranking-aware evaluation" width="100%" loading="lazy"></div></div>
<div class='paper-box-text' markdown="1">

[Ranking-PE: Ranking-Aware Prompt Evolution for Clinical Vision–Language Models](https://ranking-pe.github.io/)

**Tian Xia**, Minghao Liu, Yiqing Liang, Laixi Shi, Jiayun Wang

I developed pairwise feedback for prompt evolution to improve disease ranking when positive cases are rare and evaluated it using patient-disjoint data.

\[[**Project**](https://ranking-pe.github.io/)\]\[[**Arxiv**](https://arxiv.org/abs/2609.40361)\]\[[**Paper**](https://ranking-pe.github.io/assets/paper.pdf)\]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">3D-LLM/VLA @ CVPR 2025</div><img src='images/Sab3r.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
  
[SAB3R: Semantic-Augmented Backbone in 3D Reconstruction](https://uva-computer-vision-lab.github.io/sab3r/)

Xuweiyi Chen\*, **Tian Xia**\*, Sihan Xu, Jianing Yang, Joyce Chai, Zezhou Cheng

We distilled semantic features from 2D vision models into a 3D reconstruction model. I designed the Map-and-Locate evaluation to test whether the reconstructed scenes support locating objects described in natural language.

\[[**Project**](https://uva-computer-vision-lab.github.io/sab3r/)\]\[[**Arxiv**](https://www.arxiv.org/abs/2506.02112)\]\[[**Paper**](https://arxiv.org/pdf/2506.02112)\]\[[**Code**](https://github.com/UVA-Computer-Vision-Lab/sab-3r)\]\[[**Poster**](/assets/posters/sab3r-poster.pdf)\]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TMLR 2024</div><img src='images/UniCtrl.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
  
[UniCtrl: Improving the Spatiotemporal Consistency of Text-to-Video Diffusion Models via Training-Free Unified Attention Control](https://unified-attention-control.github.io/)

**Tian Xia**\*, Xuweiyi Chen\*, Sihan Xu

We used training-free attention control to keep objects recognizable across generated video frames while preserving motion. I designed the evaluation to measure appearance consistency and motion separately.

\[[**Project**](https://unified-attention-control.github.io/)\]\[[**Arxiv**](https://arxiv.org/abs/2403.02332)\]\[[**Paper**](https://arxiv.org/pdf/2403.02332)\]\[[**OpenReview**](https://openreview.net/forum?id=x2uFJ79OjK)\]\[[**Code**](https://github.com/XuweiyiChen/UniCtrl)\]
</div>
</div>

# Honors and Awards
- *2025:* Outstanding Achievement in Mathematics Awards 
- *2024:* Evelyn O. Bychinsky Awards
- *2024:* James B. Angell Scholar
- *2023, 2024:* M.S. Keeler Department of Mathematics Merit Scholarships
- *2022, 2023:* University Honors

# Education {#educations}
- *Aug. 2025 – Present*, S.M. in Computational Science and Engineering, Harvard University (cross-registered at MIT)
- *Aug. 2022 – May 2025*, B.S. in Honors Computer Science, Honors Mathematics, and Data Science, University of Michigan, Ann Arbor

# Talks
- *2024.10*, Open Vocabulary 3D Querying with Unposed Images @ SLED.
  
<span class='anchor' id='course-projects'></span>

# Side Projects

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CS 1440R Course Projects</div><img src='images/cs1440-frontier.png' alt="Frontier selection and feedback in reflective prompt evolution" width="100%" loading="lazy"></div></div>
<div class='paper-box-text' markdown="1">

[Frontier Construction Shapes Reflective Prompt Evolution in LLM Negotiation](assets/course-projects/cs1440-report.pdf)

\[[**Paper**](assets/course-projects/cs1440-report.pdf)\]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AC 209B Course Projects</div><img src='images/artist-augmentation-pipeline.png' alt="Artist-specific data augmentation pipeline using SDXL, LoRA, and ControlNet" width="100%" loading="lazy"></div></div>
<div class='paper-box-text' markdown="1">

[Generative Data Augmentation for Artist Authorship Attribution](assets/course-projects/cs1090b-report.pdf)

\[[**Paper**](assets/course-projects/cs1090b-report.pdf)\]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">CS 2050 Course Projects</div><img src='assets/course-projects/cs2050/hero_pattern.png' alt="Pattern produced by the Gray-Scott reaction-diffusion simulation" width="100%" loading="lazy"></div></div>
<div class='paper-box-text' markdown="1">

[Parallel Gray-Scott Reaction-Diffusion](assets/course-projects/cs2050/index.html)

\[[**Report**](assets/course-projects/cs2050/index.html)\]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AM 205 Course Projects</div><img src='images/am205-least-squares.png' alt="Gauss-Newton and Levenberg-Marquardt convergence from different initial parameters" width="100%" loading="lazy"></div></div>
<div class='paper-box-text' markdown="1">

[Nonlinear Least Squares: Gauss-Newton and Levenberg-Marquardt](assets/course-projects/am205-paper.pdf)

\[[**Paper**](assets/course-projects/am205-paper.pdf)\]\[[**Code**](https://github.com/TianX-IA/AM205Project)\]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EECS 545 Course Projects</div><img src='images/eecs545-attention.png' alt="Attention manipulation pipeline for hallucination mitigation in vision-language models" width="100%" loading="lazy"></div></div>
<div class='paper-box-text' markdown="1">

[Attention Manipulation for Hallucination Mitigation](assets/course-projects/eecs545-paper.pdf)

\[[**Paper**](assets/course-projects/eecs545-paper.pdf)\]\[[**Poster**](assets/course-projects/eecs545-poster.pdf)\]
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EECS 442 Course Projects</div><img src='images/442.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
  
[Rethink the Noise Prior of Initialization Gap in Video Diffusion Models](EECS_442_project.pdf)

\[[**Paper**](EECS_442_project.pdf)\]

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">EECS 486 Course Projects</div><img src='images/486.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
  
[What is on People’s Minds?](EECS_486_project.pdf)

\[[**Paper**](EECS_486_project.pdf)\]\[[**Poster**](EECS_486_poster.pdf)\]

</div>
</div>

<span class='anchor' id='other-projects'></span>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">TransferWiki</div><img src='images/transferwiki.com_.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">
[TransferWiki](https://transferwiki.com/) - Collaborator
  
</div>
</div> 

<div style="display: none;">
<a href="https://clustrmaps.com/site/1c3xy"  title="ClustrMaps"><img src="//www.clustrmaps.com/map_v2.png?d=KGoDhh2MGlq2_aRXVHwc96dxN6LKB_mtZnT3ozSASwQ&cl=ffffff" /></a>
</div>
