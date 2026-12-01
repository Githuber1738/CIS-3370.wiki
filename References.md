
# References

## Overview

This page contains the academic research papers, datasets, source code, technical documentation, and project reports used throughout Project IDS Aegis.

## Primary Research Paper

### xNIDS (USENIX Security 2023)

Wei et al. (2023). Explaining Deep Learning-based Network Intrusion Detection Systems for Active Intrusion Responses.

This paper serves as the primary research target for the project. The reproduction focuses on the Kitsune detector evaluated using the OS Scan attack scenario.

- [Official xNIDS Research Paper](https://www.usenix.org/conference/usenixsecurity23/presentation/wei-feng)
- [Original xNIDS GitHub Repository](https://github.com/CactiLab/code-xNIDS)
- [Original Kitsune Reference Script](https://github.com/CactiLab/code-xNIDS/blob/main/Scripts/kitsune.py)
- [Archived Research Paper](https://github.com/Githuber1738/CIS-3370/blob/main/docs/xNIDS_sec23summer_77-wei-prepub.pdf)
- [Corrected Research Paper](https://github.com/Githuber1738/CIS-3370/blob/main/docs/xNIDS_authors-site-corrected-copy.pdf)

## Supporting Research Paper

### Kitsune (NDSS 2018)

Mirsky et al. (2018). Kitsune: An Ensemble of Autoencoders for Online Network Intrusion Detection.

This research introduces the original Kitsune intrusion detection system and its KitNET anomaly detection algorithm.

- [Archived Kitsune Research Paper](https://github.com/Githuber1738/CIS-3370/blob/main/docs/Kitsune_NDSS2018_original_paper.pdf)
- [Original Kitsune Implementation](https://github.com/ymirsky/Kitsune-py)
- [Original KitNET Implementation](https://github.com/ymirsky/KitNET-py)

## Dataset References

### Kitsune Network Attack Dataset

The Kitsune OS Scan scenario is the sole active dataset used in the final reproduction and improvement experiments.

- [Kitsune Dataset - UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/516/kitsune+network+attack+dataset)
- [Kitsune Dataset - Kaggle](https://www.kaggle.com/datasets/ymirsky/network-attack-dataset-kitsune)

NSL-KDD and CIC-DoS2017 remain historical or reference materials within the repository and are not part of the final Kitsune reproduction results.

## Original Author Discussions

The following discussions provide additional context regarding the limitations and availability of the public xNIDS implementation.

- [Issue 7 - Explanation Implementation](https://github.com/CactiLab/code-xNIDS/issues/7)
- [Issue 8 - Dataset Availability](https://github.com/CactiLab/code-xNIDS/issues/8)
- [Issue 10 - Explanation Method Implementation](https://github.com/CactiLab/code-xNIDS/issues/10)
- [Issue 14 - Defense Rule Generation](https://github.com/CactiLab/code-xNIDS/issues/14)

These discussions helped establish the differences between the published research methodology and the publicly available demonstration code.

## Project Research Reports

The following reports document the team's experimental methodology, results, corrections, and conclusions.

| Document | Description |
| --- | --- |
| [Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md) | Baseline reproduction, six replication attempts, diagnostics, and reproducibility findings |
| [Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md) | Nine improvement experiments and their outcomes |
| [Explanation Fidelity Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md) | Explanation methodology, feature importance, ADA, and MAZ evaluation |
| [Project Task Log](https://github.com/Githuber1738/CIS-3370/blob/main/docs/TASKS.md) | Project history, responsibilities, decisions, and progress |
| [Project README](https://github.com/Githuber1738/CIS-3370/blob/main/README.md) | Project overview, repository structure, and execution instructions |
| [Final Presentation](https://github.com/Githuber1738/CIS-3370/blob/main/Project_Aegis_Final.pptx) | Project presentation deck |

## Technical Documentation

The following documentation provides reference material for the programming languages, libraries, and tools used throughout the project.

### Programming and Machine Learning

- [Python Documentation](https://docs.python.org/3/)
- [TensorFlow Documentation](https://www.tensorflow.org/api_docs)
- [Keras Documentation](https://keras.io/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [NumPy Documentation](https://numpy.org/doc/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [SciPy Documentation](https://docs.scipy.org/doc/scipy/)

### Explainable Artificial Intelligence

- [ASGL Python Package](https://pypi.org/project/asgl/1.0.6/)

The project uses ASGL version 1.0.6 to maintain compatibility with the sparse-group-lasso API required by the original xNIDS implementation.

### Data Visualization

- [Matplotlib Documentation](https://matplotlib.org/stable/)

### Development and Project Management

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)
- [Kaggle](https://www.kaggle.com/)

## Project Source Code

- [IDS Aegis GitHub Repository](https://github.com/Githuber1738/CIS-3370)
- [Dataset Ingestion](https://github.com/Githuber1738/CIS-3370/tree/main/src/ingestion)
- [Model Implementations](https://github.com/Githuber1738/CIS-3370/tree/main/src/models)
- [Explanation Pipeline](https://github.com/Githuber1738/CIS-3370/tree/main/src/explain)
- [Visualization and Utility Scripts](https://github.com/Githuber1738/CIS-3370/tree/main/scripts)
- [Experimental Artifacts](https://github.com/Githuber1738/CIS-3370/tree/main/artifacts)
- [Project Configuration](https://github.com/Githuber1738/CIS-3370/blob/main/config/config.yaml)
- [Project Dependencies](https://github.com/Githuber1738/CIS-3370/blob/main/requirements.txt)

## Course Information

- University of the Incarnate Word
- CIS 3370 - Intrusion Detection Systems
- Fall 2026
- Project IDS Aegis

## Navigation

- [Home](https://github.com/Githuber1738/CIS-3370/wiki)
- [Project Overview](https://github.com/Githuber1738/CIS-3370/wiki/Project-Overview)
- [Results](https://github.com/Githuber1738/CIS-3370/wiki/Results)
- [Conclusion and Future Work](https://github.com/Githuber1738/CIS-3370/wiki/Conclusion-and-Future-Work)
