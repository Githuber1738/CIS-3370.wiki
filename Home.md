# IDS Aegis — xNIDS Reproduction Project

## University of the Incarnate Word

**Course:** CIS 3370 — Intrusion Detection Systems  
**Semester:** Fall 2026  
**Team Members:** Jediah Mayberry, Kennedy Hill, and Isabella Gonzalez

---

## Introduction

IDS Aegis is a cybersecurity research project focused on reproducing the methods presented in *xNIDS: Explaining Deep Learning-based Network Intrusion Detection Systems for Active Intrusion Responses*, published at USENIX Security 2023.

Our project focuses specifically on the Kitsune intrusion detection system using the OS Scan scenario from the Kitsune Network Attack Dataset. The objective is to evaluate the effectiveness of deep learning-based intrusion detection and investigate how explainable artificial intelligence can help identify the network features responsible for anomaly detection.

## Project Objectives

- Reproduce the Kitsune detector evaluated in the original xNIDS research paper.
- Develop a functional data ingestion and preprocessing pipeline.
- Train and evaluate an autoencoder-based intrusion detection model.
- Implement the xNIDS-style explanation methodology.
- Compare experimental results with the original published benchmarks.
- Investigate performance differences and potential improvements.
- Document research findings, technical challenges, and limitations.

## Project Status

The team successfully implemented the data ingestion pipeline, autoencoder-based intrusion detection model, and xNIDS-style explanation method.

Although the original paper's detection performance could not be reproduced exactly, the team conducted 16 experimental investigations and two additional root-cause diagnostics to identify potential reasons for the performance differences.

The results provide valuable insight into the limitations of anomaly detection, training data coverage, and explainability in network security.

## Key Experimental Results

| Metric | Original Paper | Reproduced Baseline |
| --- | --- | --- |
| Precision | 95.68% | 50.03% |
| Recall | 99.72% | 100% |
| False-Positive Rate | 0.10% | 10.38% |

The reproduced model successfully detected all attack observations but generated significantly more false positives than reported in the original research.

The team's findings suggest that statistical overlap between benign and malicious network traffic during the attack period contributed to the observed performance differences.

---

## Wiki Navigation

- [Project Overview](https://github.com/Githuber1738/CIS-3370/wiki/Project-Overview)
- [Dataset Notes](https://github.com/Githuber1738/CIS-3370/wiki/Dataset-Notes)
- [Model Architecture](https://github.com/Githuber1738/CIS-3370/wiki/Model-Architecture)
- [Setup Instructions](https://github.com/Githuber1738/CIS-3370/wiki/Setup-Instructions)
- [Results](https://github.com/Githuber1738/CIS-3370/wiki/Results)
- [Improvement Experiments](https://github.com/Githuber1738/CIS-3370/wiki/Improvement-Experiments)
- [Explanation Fidelity](https://github.com/Githuber1738/CIS-3370/wiki/Explanation-Fidelity)
- [Troubleshooting](https://github.com/Githuber1738/CIS-3370/wiki/Troubleshooting)
- [Team and Roles](https://github.com/Githuber1738/CIS-3370/wiki/Team-and-Roles)
- [Conclusion and Future Work](https://github.com/Githuber1738/CIS-3370/wiki/Conclusion-and-Future-Work)
- [References](https://github.com/Githuber1738/CIS-3370/wiki/References)

## Project Resources

- [GitHub Repository](https://github.com/Githuber1738/CIS-3370)
- [Original xNIDS Research Paper](https://www.usenix.org/conference/usenixsecurity23/presentation/wei-feng)
- [Original xNIDS Source Code](https://github.com/CactiLab/code-xNIDS)
- [Kitsune Dataset](https://www.kaggle.com/datasets/ymirsky/network-attack-dataset-kitsune)
- [Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [Explanation Fidelity Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)
- [Final Project Presentation](https://github.com/Githuber1738/CIS-3370/blob/main/Project_Aegis_Final.pptx)

---

*University of the Incarnate Word | CIS 3370 | Fall 2026*