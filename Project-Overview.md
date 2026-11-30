# Project Overview

## Research Background

Network Intrusion Detection Systems (NIDS) monitor network activity to identify suspicious behavior and potential security threats. Deep learning-based intrusion detection systems can recognize complex patterns in network traffic, but their decisions are often difficult to interpret.

The xNIDS research paper addresses this challenge by introducing an explanation framework designed to identify the features responsible for intrusion detection decisions.

Our project investigates the reproducibility of this framework using Kitsune as the target intrusion detection system.

## Project Objectives

- Reproduce the Kitsune detector configuration described in the xNIDS research paper.
- Develop a functional data ingestion and preprocessing pipeline.
- Train and evaluate an autoencoder-based anomaly detection model.
- Implement the xNIDS-style explanation method.
- Compare reproduced results with the original published benchmarks.
- Investigate potential causes of performance differences.
- Evaluate alternative approaches to improving detection performance.
- Document experimental results, limitations, and technical challenges.

## Project Scope

The project initially explored NSL-KDD and CIC-DoS2017. Following further research and team discussions, the final scope was narrowed to the Kitsune Network Attack Dataset, specifically the OS Scan scenario.

NSL-KDD and CIC-DoS2017 remain in the repository as historical reference material but are not part of the final reproduction experiments.

## Relationship Between xNIDS and Kitsune

Kitsune is a network intrusion detection system that uses autoencoder-based anomaly detection.

xNIDS is an explanation framework designed to interpret decisions made by deep learning-based intrusion detection systems, including Kitsune.

In this project, Kitsune serves as the target detector, while xNIDS provides the methodology used to explain its detection decisions.

## Research Outcome

The team successfully implemented the experimental pipeline but was unable to reproduce the original paper's reported combination of high precision, high recall, and low false-positive rate.

Additional experiments identified substantial statistical overlap between attack traffic and benign traffic occurring during the attack period as a likely contributing factor.

Rather than reporting an unsupported successful reproduction, this project documents the observed differences and the evidence collected throughout the investigation.