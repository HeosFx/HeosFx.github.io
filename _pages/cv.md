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
* MSc. in Engineering, Computer Science, Université de Technologie de Belfort Montbéliard, 2020 - 2025
* Exchange semester within the Master of Engineering in Information Technology (M.Eng) program, Ecole de Technologie Supérieure de Montréal, 2024 - 2024

Work experience
======
* **Master's Thesis Internship: Research Engineer for DLDHB Regional Project (Deep Learning and Historical Demography in Belfort) --- Feb 2025 - Jul 2025**
  * Designed an end-to-end HTR pipeline for 1,000 annotated historical cards, combining **layout segmentation**, page-type and ink-color **classification**, and **vision-language models for text recognition**.
  * **Trained YOLO models** on domain-specific, degraded documents: layout segmentation (mAP@0.5 of 0.973), page-type classification (no errors on the test set) and colored-ink detection.
  * **Benchmarked multimodal LLMs** (GPT-4o, Gemini, Qwen, Llama, Mistral, Claude) **against specialized HTR systems**: **3.5%** character error rate for GPT-4o vs. **30–34%** for traditional tools, and analyzed failure modes such as hallucinated outputs.
  * **Co-authored two scientific manuscripts**, one published in the ICDAR 2026 proceedings (Springer LNCS).
  * Supervisor: Prof.Dr Franck Gechter

* **Engineering internship: Developement of a virtual reality application for astronomical data visualization --- Sep 2023 - Feb 2024**
  * Defined project requirements and specifications
  * Researched and developed a VR application for the Web
  * Worked with Javascript libraries for 3D and VR development: Three.js and WebXR
  
Skills
======
* **Languages**: Python, C, C++, Java, Javascript
* **Machine learning**: PyTorch, Transformers, Spark Mllib
* **Vision & Data processing**: OpenCV, NumPy, Pandas
* **Database & Big Data**: SQL, Hadoop, Spark
* **3D Modeling & Simulation**: Unity, Blender, Three.js, WebXR

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Projects
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
