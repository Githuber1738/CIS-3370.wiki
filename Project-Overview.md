# Project Overview

## Course Context

This is our capstone project for CIS 3370: Intrusion Detection Systems at the University of the Incarnate Word. Throughout the semester, our team has worked with network intrusion detection concepts, datasets, and machine learning techniques.

Our capstone focuses on reproducing an existing network intrusion detection research study to better understand its implementation, performance, and limitations.

## What We're Reproducing

Our team is currently investigating the reproduction of **Kitsune: An Ensemble of Autoencoders for Online Network Intrusion Detection**, a research project that uses machine learning to identify unusual network activity and potential cyberattacks.

**Research Paper:** [[Kitsune: An Ensemble of Autoencoders for Online Network Intrusion Detection](https://arxiv.org/abs/1802.09089)](https://arxiv.org/abs/1802.09089)

**Original Implementation:** [[Kitsune GitHub Repository](https://github.com/ymirsky/Kitsune-py)](https://github.com/ymirsky/Kitsune-py)

**Selected Dataset:** [[Kitsune Network Attack Dataset — UCI](https://archive.ics.uci.edu/dataset/516/kitsune+network+attack+dataset)](https://archive.ics.uci.edu/dataset/516/kitsune+network+attack+dataset)

## Why This Paper

We selected Kitsune because it uses an ensemble of autoencoders to detect abnormal network traffic patterns. Unlike traditional signature-based intrusion detection systems, Kitsune uses machine learning to identify anomalies that may indicate malicious activity.

This research provides an opportunity to explore how machine learning can be applied to network security and evaluate the challenges of reproducing an existing intrusion detection system.

## Scope of Our Reproduction

Our current objective is to determine whether we can reproduce Kitsune's original intrusion detection approach and evaluate its performance using the publicly available Kitsune Network Attack Dataset.

Our planned scope includes:

- **Model:** Kitsune, an ensemble of autoencoders used for network anomaly detection.
- **Dataset:** Kitsune Network Attack Dataset from the UCI Machine Learning Repository.
- **Goal:** Investigate the feasibility of reproducing the original detection approach and comparing results with the published research.
- **Main Challenge:** Understanding how the original network environment and device-specific information, including MAC addresses, affect reproduction.
- **Potential Improvement:** Explore adaptations that could help Kitsune operate effectively across different network environments or devices.

At this stage, we have not confirmed whether an exact reproduction is possible. Our team is evaluating the available resources, dataset, and implementation requirements before proceeding with experiments.

## Previous Project Work

Earlier in the semester, our team focused on reproducing selected components of xNIDS using the ODDS model and CIC-DoS2017 dataset.

As our project developed, we shifted our primary focus toward Kitsune. Our previous dataset preparation and validation work remains part of our project history, but it does not represent completed Kitsune reproduction experiments.

## Team

Our project team consists of three members:

- Kennedy Hill
- Jediah Mayberry
- Isabella Gonzalez

See [[Team and Roles](https://github.com/Githuber1738/CIS-3370/wiki/Project-Overview/Team-and-Roles)](Team-and-Roles) for individual responsibilities and contributions.

## Current Status

**Current Phase:** Research and reproduction feasibility assessment.

Our team is currently:

- Reviewing Kitsune's research paper and original implementation.
- Investigating the available Kitsune dataset and its requirements.
- Identifying potential reproduction challenges related to network traffic and device-specific information.
- Planning how to evaluate the model if reproduction is feasible.

**Reproduction Results:** Pending.

**Future Work:** Determine reproduction feasibility, conduct experiments where possible, document findings, and investigate potential improvements.

This page will be updated as our team makes progress throughout the project.