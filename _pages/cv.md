---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<!-- PDF: build cv/Abdulaziz_Alfaraj_CV_web.tex in the phd-applications repo (no phone number, no GA) and copy it here -->
[View CV (PDF)]({{ base_path }}/files/Abdulaziz_Alfaraj_CV.pdf){: .btn .btn--inverse target="_blank" rel="noopener"}

Education
======
* **M.S. in Computer Science**, King Fahd University of Petroleum and Minerals (KFUPM), expected 08/2027
  * As part of the Emerging Professor Program
  * ICS 611: Combinatorial, Approximation & Probabilistic Algorithms
  * ICS 590: Deep Reinforcement Learning
  * ICS 500: Research Methods & Experiment Design in Computing
* **B.S. in Computer Science**, KFUPM, 2021–2026
  * First Honors; GPA 3.781/4.00 (major GPA 3.802/4.00)
  * Concentration in Artificial Intelligence and Machine Learning

Research experience
======
* **Exact Maximum-Weight Matching in General Graphs**, KFUPM, 08/2025–present
  * Supervisor: Dr. Ahmed Al-Herz
  * Implemented three exact maximum-weight matching algorithms in C++: Edmonds' blossom algorithm organized as in Galil–Micali–Gabow, Gabow's supporting-forest data structures, and the Duan–Pettie–Su Hybrid scaling algorithm for perfect matching
  * Designed a controlled comparison on 99 archive and generated graphs, with up to 55 million vertices, varying graph family, order, density, and weight range, with LEMON as an independent correctness oracle
  * First-author paper: [arXiv:2611.36531](https://arxiv.org/abs/2611.36531); code on [GitHub](https://github.com/AzizFaraj/maximum-weight-matching)

* **WaveFlow-UIE: Underwater Image Restoration**, KFUPM, 01/2026–05/2026
  * Supervisor: Dr. Muzammil Behzad
  * Built a single-pipeline wavelet-domain flow-matching model with a physics-prior branch; about 4× faster inference than the WF-Diff diffusion baseline, with competitive perceptual quality (LPIPS, FID)
  * Benchmarked against five published methods on six underwater datasets under a unified evaluation protocol
  * First-author paper, submitted to Scientific Reports: [arXiv:2611.15457](https://arxiv.org/abs/2611.15457)

Preprints & manuscripts
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>

Honors & awards
======
* **Emerging Professor Program (EPP) Scholarship**, KFUPM, 2025–present
  * One of a few students nominated each year from Computer Science and Software Engineering
  * Full financial sponsorship for doctoral study
* **First Honors**, KFUPM, 2026
* **Dean's List**, College of Computing and Mathematics, KFUPM, Fall 2025 and Spring 2026

Teaching & service
======
* **Grader**, ICS 353: Design & Analysis of Algorithms, KFUPM, 08/2025–05/2026
  * Selected for two consecutive terms to grade theoretical assignments for a 100+ student course
  * Gave written feedback on proof technique and algorithmic reasoning
* **ICS Ambassador**, Department of Information & Computer Science, KFUPM, 02/2025–05/2026
  * Hosted academic visitors and represented the department at formal events and campus tours

Other experience
======
* **CS & AI Team Lead**, Autonomous Misting Drone System (senior project), KFUPM, 08/2025–05/2026
  * Led the CS & AI sub-team of an autonomous UAV misting system for outdoor heat-stress mitigation, with a real-time vision stack on an NVIDIA Jetson Orin Nano and a fine-tuned YOLO model for crowd density estimation
  * Optimized the edge inference pipeline to 0.94 mAP@0.5 with under 45 ms decision latency
* **Software Engineering Intern**, TGT Diagnostics, 06/2025–08/2025
  * Built an automated tool for bi-directional conversion between LAS and Excel formats
  * Built a Python module to detect wellbore casing corrosion and generate analytical plots

Skills
======
* **Programming:** C++, Python, Java, SQL
* **Tools:** Git, Linux, Slurm (HPC clusters), LaTeX
* **Languages:** Arabic (native), English (IELTS Academic 7.0)
