# IDS Aegis — xNIDS Reproduction Project

## University of the Incarnate Word
**Course:** CIS 3370 — Intrusion Detection Systems  
**Semester:** Fall 2026  
**Team:** Jediah Mayberry, Kennedy Hill, and Isabella Gonzalez

## Introduction

IDS Aegis is a cybersecurity research project focused on reproducing the methods presented in *xNIDS: Explaining Deep Learning-based Network Intrusion Detection Systems for Active Intrusion Responses*, published at USENIX Security 2023.

Our project focuses specifically on the Kitsune intrusion detection system using the OS Scan scenario from the Kitsune Network Attack Dataset. The objective is to evaluate the effectiveness of deep learning-based intrusion detection and investigate how explainable artificial intelligence can help identify the network features responsible for anomaly detection.

## Project Status

The team successfully implemented the data ingestion pipeline, autoencoder-based intrusion detection model, and xNIDS-style explanation method.

Although the original paper's detection performance could not be reproduced exactly, the team conducted 16 experimental investigations and two additional root-cause diagnostics to identify potential reasons for the performance differences.

The results provide valuable insight into the limitations of anomaly detection, training data coverage, and explainability in network security.

## Wiki Navigation

- [[Project Overview](https://github.com/Githuber1738/CIS-3370/wiki/Home/Project-Overview)](Project-Overview)
- [[Dataset Notes](https://github.com/Githuber1738/CIS-3370/wiki/Home/Dataset-Notes)](Dataset-Notes)
- [[Model Architecture](https://github.com/Githuber1738/CIS-3370/wiki/Home/Model-Architecture)](Model-Architecture)
- [[Setup Instructions](https://github.com/Githuber1738/CIS-3370/wiki/Home/Setup-Instructions)](Setup-Instructions)
- [[Results](https://github.com/Githuber1738/CIS-3370/wiki/Home/Results)](Results)
- [[Improvement Experiments](https://github.com/Githuber1738/CIS-3370/wiki/Home/Improvement-Experiments)](Improvement-Experiments)
- [[Explanation Fidelity](https://github.com/Githuber1738/CIS-3370/wiki/Home/Explanation-Fidelity)](Explanation-Fidelity)
- [[Troubleshooting](https://github.com/Githuber1738/CIS-3370/wiki/Home/Troubleshooting)](Troubleshooting)
- [[Team and Roles](https://github.com/Githuber1738/CIS-3370/wiki/Home/Team-and-Roles)](Team-and-Roles)
- [[Conclusion and Future Work](https://github.com/Githuber1738/CIS-3370/wiki/Home/Conclusion-and-Future-Work)](Conclusion-and-Future-Work)
- [[References](https://github.com/Githuber1738/CIS-3370/wiki/Home/References)](References)

## Project Resources

- [[GitHub Repository](https://github.com/Githuber1738/CIS-3370)](https://github.com/Githuber1738/CIS-3370)
- [[Original xNIDS Research Paper](https://www.usenix.org/conference/usenixsecurity23/presentation/wei-feng)](https://www.usenix.org/conference/usenixsecurity23/presentation/wei-feng)
- [[Final Presentation](https://github.com/Githuber1738/CIS-3370/blob/main/Project_Aegis_Final.pptx)](https://github.com/Githuber1738/CIS-3370/blob/main/Project_Aegis_Final.pptx)