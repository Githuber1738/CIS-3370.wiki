
# Model Architecture

## Overview

Project IDS Aegis implements an autoencoder-based network intrusion detection system to reproduce the Kitsune detector evaluated in the xNIDS research paper.

The baseline architecture follows the dense autoencoder provided in the original xNIDS reference implementation.

The model uses unsupervised anomaly detection to learn normal network behavior and identify observations that deviate from learned patterns.

## System Pipeline

The project follows the following processing pipeline:

1. Load the Kitsune OS Scan dataset.
2. Validate feature and label alignment.
3. Prepare training and testing datasets.
4. Scale the network traffic features.
5. Train the autoencoder on benign traffic.
6. Reconstruct testing observations.
7. Calculate reconstruction errors.
8. Apply the anomaly threshold.
9. Evaluate detection performance.
10. Generate feature-level explanations.

## Baseline Autoencoder

An autoencoder is a neural network designed to reconstruct its input.

The encoder compresses the input into a lower-dimensional representation, while the decoder attempts to reconstruct the original input.

The model learns normal network behavior by minimizing reconstruction errors during training.

Observations that differ significantly from learned normal behavior may produce higher reconstruction errors and be classified as anomalous.

## Neural Network Architecture

The baseline model uses the following architecture:

115 -> 256 -> 128 -> 64 -> 128 -> 256 -> 115

| Layer | Neurons | Activation |
| --- | ---: | --- |
| Input | 115 | None |
| Encoder Layer 1 | 256 | ReLU |
| Encoder Layer 2 | 128 | ReLU |
| Bottleneck | 64 | ReLU |
| Decoder Layer 1 | 128 | ReLU |
| Decoder Layer 2 | 256 | ReLU |
| Output | 115 | Sigmoid |

The model contains 141,747 trainable parameters.

Dropout with a rate of 0.1 is applied after each hidden layer to reduce the risk of overfitting.

## Training Configuration

| Hyperparameter | Value |
| --- | --- |
| Learning approach | Unsupervised learning |
| Input dimensions | 115 |
| Output dimensions | 115 |
| Bottleneck dimensions | 64 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Loss function | Mean Squared Error |
| Epochs | 10 |
| Batch size | 5,000 |
| Dropout rate | 0.1 |
| Random seed | 42 |
| Training observations | 1,000,000 |
| Testing observations | 697,851 |

## Data Preprocessing

The dataset contains 115 statistical network traffic features.

Two scaling methods are applied before model training:

- RobustScaler
- MinMaxScaler

The scalers were fitted using combined training and testing features without classification labels to prevent extreme numerical extrapolation.

Although this approach prevented numerical instability, exposure to the test feature distribution remains a methodological limitation.

The training dataset contains only benign observations.

## Reconstruction Error

The autoencoder attempts to reconstruct each observation using the patterns learned during training.

Reconstruction error measures the difference between the original input and the reconstructed output.

The project uses Mean Squared Error (MSE) to calculate reconstruction error.

A low reconstruction error generally indicates that an observation resembles the learned training patterns.

A high reconstruction error indicates that an observation differs from those patterns.

However, a high reconstruction error does not necessarily indicate malicious activity.

## Anomaly Threshold

The anomaly threshold is calculated using the reconstruction errors from the training dataset.

Threshold = Mean Training Error + 2 x Standard Deviation

Observations are classified according to the following rule:

| Condition | Classification |
| --- | --- |
| Reconstruction error at or below threshold | Benign |
| Reconstruction error above threshold | Anomalous |

Unlike the original xNIDS reference script, which calculates its threshold using testing reconstruction errors, this implementation calculates the baseline threshold using training reconstruction errors only.

## Alternative Model Architectures

Several alternative architectures and detection strategies were evaluated during the replication and improvement phases.

| Architecture or Strategy | Purpose |
| --- | --- |
| Dense autoencoder | Baseline reproduction |
| Per-channel autoencoder ensemble | Evaluate separate traffic-channel reconstruction errors |
| Isolation Forest | Evaluate an alternative anomaly detection algorithm |
| Supervised hybrid | Evaluate classification using channel-level errors |
| Original KitNET | Evaluate the original Kitsune detector implementation |
| LSTM autoencoder | Investigate temporal network traffic patterns |
| Conditional autoencoder | Incorporate recent network context |

None of the tested alternatives meaningfully closed the performance gap between the reproduced detector and the published xNIDS benchmarks.

## Explanation Framework

The project implements an xNIDS-style explanation pipeline using sparse-group-lasso regression.

The explanation pipeline identifies influential features associated with anomaly predictions.

The 115 features are organized into five traffic-channel groups:

| Traffic Channel | Features |
| --- | ---: |
| MAC-IP | 15 |
| IP | 15 |
| Jitter | 15 |
| IP-to-IP | 35 |
| Socket-to-Socket | 35 |
| Total | 115 |

The explanation framework evaluates feature importance at both the individual-feature and traffic-channel levels.

Explanation fidelity and sparsity are evaluated using Average Descriptive Accuracy (ADA) and Mass Around Zero (MAZ).

## Reproducibility Configuration

To improve experimental reproducibility, the team implemented:

- A fixed random seed of 42.
- Keras random seed configuration.
- TensorFlow deterministic operations.

These corrections addressed inconsistencies caused by random weight initialization, dropout, and nondeterministic numerical operations.

Independent deterministic baseline runs produced identical classification counts.

Subsequent clean-checkout testing identified numerical variations in two threshold-based improvement experiments, IMP-04 and IMP-09. These variations are documented in the improvement report.

## Model Limitations

The baseline autoencoder was trained exclusively on benign traffic occurring before the attack period.

During testing, some benign observations occurring alongside malicious activity produced reconstruction errors similar to actual attacks.

This resulted in elevated false positives.

The experimental findings suggest that overlapping statistical characteristics within the available feature representation limit the detector's ability to distinguish certain benign and malicious observations under the tested conditions.

## Related Documentation

- [Baseline Autoencoder Source Code](https://github.com/Githuber1738/CIS-3370/blob/main/src/models/kitsune_autoencoder.py)
- [Model Source Code Directory](https://github.com/Githuber1738/CIS-3370/tree/main/src/models)
- [Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [Dataset Notes](https://github.com/Githuber1738/CIS-3370/wiki/Dataset-Notes)
- [Explanation Fidelity](https://github.com/Githuber1738/CIS-3370/wiki/Explanation-Fidelity)
- [Home](https://github.com/Githuber1738/CIS-3370/wiki)
