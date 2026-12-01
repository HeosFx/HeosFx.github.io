---
title: "Deep Learning for MRI Analysis"
collection: talks
type: "University Project"
permalink: /talks/dl-mri-analysis
venue: "PyTorch"
location: "Improvement of a UNet network for the \"Automated Cardiac Diagnosis Challenge (MICCAI 2017)\""
---

[Link to repository](https://github.com/HeosFx/MTI865-dl-mri-diagnosis)
* **Semi-supervised UNet** (channel and spatial attention, residual connexions, dilated convolutions) trained on 204 labeled and 1,004 unlabeled slices, with patient-level splits
* **Pseudo-label filtering** (confidence > 0.97, prediction-consistency IoU > 0.85) and **Focal Tversky loss** for class imbalance: validation IoU of ∼0.82 (left ventricle) and ∼0.64 (myocardium), up from ∼0.62 and ∼0.47 for the supervised baseline
* Analysis of run-to-run variance and failure modes (pseudo-label saving bug, low-quality labels) to guide
training