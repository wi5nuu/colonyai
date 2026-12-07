---
title: 'ColonyAI: Automated Microbiology Plate Colony Counting with Artifact Rejection, GUM Measurement Uncertainty, and Cryptographic Audit Trails'
tags:
  - Python
  - microbiology
  - computer vision
  - YOLOv8
  - measurement uncertainty
  - ISO 17025
authors:
  - name: Wisnu Alfian Nur Ashar
    orcid: 0009-0009-5828-0221
    corresponding: true
    affiliation: 1
affiliations:
  - name: Department of Information Technology, Faculty of Computer Science, President University, Bekasi, Indonesia
    index: 1
date: 07 December 2026
bibliography: paper.bib
---

# Summary

**ColonyAI** is an open-source, full-stack scientific software platform for automated enumeration of bacterial Colony-Forming Units (CFU) on agar plates. Combining a fine-tuned five-class YOLOv8 object detector [@Jocher2023] with photometric preprocessing, area-based merged-colony estimation, ISO/IEC Guide 98-3 (GUM) expanded measurement uncertainty propagation [@JCGM2008], and a SHA-256 hash-chained audit ledger, ColonyAI transforms benchtop or mobile agar plate photographs into traceable CFU/ml reports aligned with ISO 4833-1 [@ISO4833] and ISO/IEC 17025:2017 [@ISO17025]. The platform is implemented in Python (FastAPI) and TypeScript (Next.js 14), packaged with Docker Compose, and includes an interactive analyst correction canvas, multi-tenant role-based access control (RBAC), and Laboratory Information Management System (LIMS) export endpoints.

# Statement of need

Routine microbial enumeration is foundational to food safety, water quality surveillance, pharmaceutical sterility testing, and academic microbiology research. Yet manual counting on light boxes remains slow (10–20 minutes per densely populated plate) and suffers from substantial inter-analyst variability ranging from 22.7% to 80.0% coefficient of variation (CV), particularly when confluent or merged colonies occur [@Sutton2011]. Manual transcription into spreadsheets or LIMS further introduces clerical errors that complicate ISO/IEC 17025 Section 7.11 data-integrity audits [@ISO17025].

Laboratory researchers and quality analysts need an open-source tool that not only automates colony detection under imperfect benchtop lighting, but also explicitly distinguishes viable colonies from common physical artifacts (air bubbles, dust debris, and agar cracks), propagates metrological measurement uncertainty, and preserves an immutable audit trail of both automated predictions and human corrections.

# State of the field

Existing open-source plate counting utilities—such as OpenCFU [@Geissmann2013], ImageJ/Fiji [@Schneider2012], and CellProfiler [@Stirling2021]—primarily rely on classical intensity thresholding, morphological filtering, and watershed segmentation. While effective on high-contrast laboratory images, classical pipelines frequently misclassify specular glare, bubbles, or agar cracks as colonies unless parameters are retuned per plate. Deep-learning studies using datasets such as AGAR [@Majchrowska2021] and convolutional neural networks [@Ferrari2017] have improved detection accuracy, but most research prototypes stop at raw bounding-box inference and omit explicit artifact classes, GUM uncertainty calculation, analyst override canvases, and tamper-evident audit logging. ColonyAI integrates these metrological and data-integrity requirements into a single deployable open-source platform.

# Software design

ColonyAI is structured into four modular layers:

1. **Photometric Preprocessing and Plate Localization:** Input images undergo Contrast Limited Adaptive Histogram Equalization (CLAHE) [@Zuiderveld1994] in the LAB luminance channel to stabilize contrast across uneven lighting, followed by Hough Circle Transform plate localization [@Duda1972] and homography perspective rectification.
2. **Five-Class YOLOv8 Detection and Calibration:** Fine-tuned YOLOv8n/YOLOv8s models (`800x800` inference, NMS IoU `0.45`) jointly classify `colony_single`, `colony_merged`, `bubble`, `dust_debris`, and `media_crack`. A dedicated calibration script (`ml-training/calibrate.py`) tunes per-class confidence thresholds for new agar media, and a model-swap endpoint enables zero-downtime weight updates.
3. **Metrology and Analyst Review Engine:** Merged colony clusters are decomposed via an area-based estimator (SA-001) normalized by the trimmed mean area of single colonies on the same plate, scaled to CFU/ml per ISO 4833-1 [@ISO4833], and paired with expanded GUM measurement uncertainty ($k=2$, 95% confidence interval) combining Poisson counting, pipette, dilution, and model residual components [@JCGM2008]. Analysts can inspect and adjust detections on an interactive web canvas before signing off.
4. **Zero-Trust Security and Cryptographic Audit Trail:** All uploads, inferences, manual overrides, and report sign-offs are appended to a SHA-256 hash chain ($H_n = \mathrm{SHA256}(H_{n-1} \parallel \text{payload}_n)$) backed by Argon2id authentication, JWT `jti` revocation blacklisting, ClamAV upload scanning, and four-tier RBAC (`System Admin`, `Lab Manager`, `Lab Analyst`, `Quality Auditor`).

# Research impact statement

On a curated 1,477-image benchmark (56,124 bounding-box annotations across five classes; 70/20/10 split), ColonyAI's YOLOv8s detector achieves 94.1% mAP@0.5, 94.7% precision, 92.5% recall, and 93.6% F1-score while maintaining >90% mAP@0.5 across five agar media types (PCA, VRBA, BGBB, R2A, MacConkey) at 42 ms CPU latency (8.2 ms on GPU). Compared against manual counting across 12 analysts, ColonyAI reduces inter-analyst coefficient of variation by 92.5% (from 42.7% to 3.2%) and cuts per-plate turnaround time under two minutes. An extended technical preprint documenting the full validation study and uncertainty equations is archived on Zenodo [@Ashar2026ColonyAI].

# AI usage disclosure

AI coding assistants (Claude Code and Gemini) were used during development for boilerplate scaffolding, documentation editing, and drafting test cases. All system architecture decisions, machine-learning training runs, validation experiments, security controls, and final code and manuscript text were reviewed, verified, and authored under the direct responsibility of the human author.

# Acknowledgements

This software was developed at the Faculty of Computer Science, President University, and presented at the AI Open Innovation Challenge 2026. The author thanks the maintainers of Ultralytics YOLOv8, FastAPI, Next.js, and the AGAR microbiology dataset for making their work openly available.

# References
