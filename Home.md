
# Project IDS Aegis

## xNIDS Reproduction and Improvement Study

**University of the Incarnate Word**

**Course:** CIS 3370 - Intrusion Detection Systems

**Semester:** Fall 2026

## Welcome

Welcome to the official GitHub Wiki for Project IDS Aegis.

This Wiki serves as the reproduction report for our intrusion detection systems capstone project. It documents the research objectives, dataset, technical implementation, experimental results, troubleshooting process, reproducibility findings, and final conclusions.

## Project Overview

Project IDS Aegis investigates the reproducibility of the research paper:

**Explaining Deep Learning-based Network Intrusion Detection Systems for Active Intrusion Responses (xNIDS), USENIX Security 2023.**

The project focuses on Kitsune, one of the intrusion detection systems evaluated within the xNIDS research framework.

The team implemented an autoencoder-based intrusion detection pipeline and an xNIDS-style explanation framework using the Kitsune OS Scan dataset.

The primary objective was to reproduce the published detection performance, investigate discrepancies, and evaluate potential improvements.

## Project Objectives

- Reproduce the Kitsune detector evaluated in the xNIDS research paper.
- Prepare and validate the Kitsune OS Scan dataset.
- Implement an autoencoder-based anomaly detection pipeline.
- Evaluate precision, recall, and false-positive rate.
- Implement the xNIDS-style explanation methodology.
- Investigate the causes of reproduction discrepancies.
- Evaluate alternative detection and improvement strategies.
- Verify clean-checkout reproducibility.
- Document experimental findings and research limitations.

## Final Project Scope

| Component | Description |
| --- | --- |
| Research framework | xNIDS |
| Target detector | Kitsune |
| Active dataset | Kitsune Network Attack Dataset |
| Attack scenario | OS Scan |
| Total observations | 1,697,851 |
| Input features | 115 |
| Training observations | 1,000,000 |
| Testing observations | 697,851 |
| Learning approach | Unsupervised anomaly detection |
| Baseline model | Dense autoencoder |
| Explanation method | History-based sampling and sparse-group-lasso regression |

NSL-KDD and CIC-DoS2017 remain historical or reference materials and are not part of the final reproduction experiments.

## Final Results

| Metric | Original xNIDS Paper | Reproduced Baseline |
| --- | ---: | ---: |
| Precision | 95.68% | 50.03% |
| Recall | 99.72% | 100.00% |
| False Positive Rate | 0.10% | 10.38% |

The reproduced baseline successfully detected every labeled attack observation but generated substantially more false positives than reported in the original research.

When evaluated at the original Kitsune target false-positive rate of 0.10%, recall decreased to 1.91%.

## Primary Research Finding

The team identified a significant overlap between the statistical characteristics of benign and malicious network traffic during the attack period.

The chronological training split exposed the model only to benign traffic occurring before the attack.

Consequently, the model incorrectly classified many benign observations occurring alongside the attack as anomalous.

Multiple alternative algorithms, architectures, training strategies, feature transformations, and thresholding methods were investigated.

None of the tested approaches successfully reproduced the original published detection benchmarks.

## Experimental Summary

| Category | Total |
| --- | ---: |
| Replication experiments | 6 |
| Improvement experiments | 9 |
| Fixed-FPR protocol evaluation | 1 |
| Total experiments | 16 |
| Additional root-cause diagnostics | 2 |
| Independent clean-checkout tests | 3 |

## Reproducibility Verification

On November 30, 2026, the project underwent three independent clean-checkout tests.

The team successfully executed the documented ingestion, baseline training, sample selection, and explanation pipeline in a fresh environment.

The first two clean-checkout baseline runs produced identical results:

| Metric | Clean-Checkout Result |
| --- | ---: |
| Precision | 49.96% |
| Recall | 100.00% |
| False Positive Rate | 10.41% |

All 16 replication and improvement experiments were subsequently evaluated using a third independent fresh repository clone.

Fourteen experiments reproduced their documented results exactly or within negligible numerical differences.

Two experiments, IMP-04 and IMP-09, demonstrated sensitivity to numerical differences between dependency versions. These variations did not change their overall experimental conclusions.

## Project Status

| Component | Status |
| --- | --- |
| Dataset acquisition and validation | Completed |
| Baseline detector implementation | Completed |
| Explanation framework implementation | Completed |
| Replication experiments | Completed |
| Improvement experiments | Completed |
| Explanation fidelity evaluation | Completed |
| Root-cause investigation | Completed |
| Clean-checkout reproducibility verification | Completed |
| Presentation materials | Prepared |
| GitHub Wiki reproduction report | Published; final review |

## Final Conclusion

Project IDS Aegis successfully implemented and verified an operational intrusion detection and explanation pipeline.

However, the original published detection performance was not reproduced.

Rather than treating the performance discrepancy as an undocumented failure, the team conducted systematic experiments to investigate its underlying causes.

The project provides a transparent record of the reproduction process, technical corrections, experimental outcomes, and limitations associated with the tested dataset and methodology.

## Wiki Navigation

| Page | Description |
| --- | --- |
| [Project Overview](https://github.com/Githuber1738/CIS-3370/wiki/Project-Overview) | Research background, objectives, and project scope |
| [Dataset Notes](https://github.com/Githuber1738/CIS-3370/wiki/Dataset-Notes) | Dataset characteristics, features, and preprocessing |
| [Model Architecture](https://github.com/Githuber1738/CIS-3370/wiki/Model-Architecture) | Detector architecture and training methodology |
| [Setup Instructions](https://github.com/Githuber1738/CIS-3370/wiki/Setup-Instructions) | Installation, execution, and reproducibility instructions |
| [Results](https://github.com/Githuber1738/CIS-3370/wiki/Results) | Detection performance and evaluation results |
| [Improvement Experiments](https://github.com/Githuber1738/CIS-3370/wiki/Improvement-Experiments) | Alternative approaches and experimental findings |
| [Explanation Fidelity](https://github.com/Githuber1738/CIS-3370/wiki/Explanation-Fidelity) | Explanation methodology, feature importance, ADA, and MAZ |
| [Troubleshooting](https://github.com/Githuber1738/CIS-3370/wiki/Troubleshooting) | Technical challenges, resolutions, and failure analysis |
| [Team and Roles](https://github.com/Githuber1738/CIS-3370/wiki/Team-and-Roles) | Team responsibilities and project management |
| [Conclusion and Future Work](https://github.com/Githuber1738/CIS-3370/wiki/Conclusion-and-Future-Work) | Final findings, limitations, and future research |
| [References](https://github.com/Githuber1738/CIS-3370/wiki/References) | Research papers, datasets, and technical resources |

## Project Resources

- [Project GitHub Repository](https://github.com/Githuber1738/CIS-3370)
- [Project README](https://github.com/Githuber1738/CIS-3370/blob/main/README.md)
- [Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [Explanation Fidelity Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)
- [Project Task Log](https://github.com/Githuber1738/CIS-3370/blob/main/docs/TASKS.md)
- [Final Presentation](https://github.com/Githuber1738/CIS-3370/blob/main/Project_Aegis_Final.pptx)
- [Original xNIDS Research Paper](https://www.usenix.org/conference/usenixsecurity23/presentation/wei-feng)
- [Original xNIDS Source Code](https://github.com/CactiLab/code-xNIDS)

## Project Team

- Jediah Mayberry
- Isabella Gonzalez
- Kennedy Hill

University of the Incarnate Word - Fall 2026
