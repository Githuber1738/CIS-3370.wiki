# Troubleshooting and Technical Challenges

## Overview

Throughout the reproduction process, the team encountered technical and methodological challenges involving dataset acquisition, software compatibility, preprocessing, model performance, and reproducibility.

Each challenge was investigated and documented to maintain transparency throughout the research process.

## Challenge 1: Dataset Acquisition

The complete Kitsune dataset archive is approximately 17.7 GB and contains multiple attack scenarios.

**Resolution:** The team reviewed the original xNIDS reference implementation and identified OS Scan as the required scenario. Only the necessary feature and label files were downloaded through Kaggle.

## Challenge 2: Dataset Row Alignment

The original reference implementation reads a headerless feature file using default CSV header behavior. This can remove the first observation and misalign features with their corresponding labels.

**Resolution:** The ingestion pipeline explicitly loads the feature file without a header and verifies matching feature and label row counts.

## Challenge 3: Software Compatibility

The current ASGL library uses a different application programming interface than the version used in the original xNIDS implementation.

**Resolution:** ASGL was pinned to version 1.0.6 to maintain compatibility.

## Challenge 4: Explanation Processing Performance

Parallel cross-validation caused significant processing delays in the Windows environment.

**Resolution:** The team disabled parallel execution and reduced the cross-validation parameter grid. The adjusted implementation was tested using synthetic data before application to the project dataset.

## Challenge 5: Git Ignore Configuration

An incorrectly configured ignore pattern excluded source files located inside the model development directory.

**Resolution:** The ignore pattern was anchored to the root model output directory, allowing source code to be tracked correctly.

## Challenge 6: Preprocessing and Numerical Instability

Training-only scaler fitting caused extreme extrapolation when testing observations exceeded the training feature ranges.

**Resolution:** The baseline scalers were fitted using combined training and testing features to stabilize numerical values. This decision is documented as a limitation because the preprocessing stage accesses the test feature distribution.

## Challenge 7: High False-Positive Rate

The reproduced model achieved high recall but incorrectly classified a substantial number of benign observations as attacks.

**Investigation:** The team conducted multiple experiments involving alternative models, training strategies, feature transformations, and threshold adjustments.

**Finding:** Benign traffic around the attack period exhibits statistical similarities to malicious traffic. The chronological training split does not expose the model to this condition.

The tested approaches did not fully resolve this limitation.

## Challenge 8: Feature Importance Alignment

The sparse-group-lasso implementation returned an intercept alongside the 115 feature coefficients. Treating the intercept as a feature shifted the importance values and excluded the final feature.

**Resolution:** The intercept was separated from the feature coefficients before calculating feature importance.

## Challenge 9: Model Reproducibility

Initial model training runs produced slightly different results because neural network initialization and dropout were not fully deterministic.

**Resolution:** Random seeds and TensorFlow deterministic operations were implemented. Experiments were repeated, and affected conclusions were corrected.

## Challenge 10: Limited Packet-Level Information

The processed Kitsune dataset contains statistical network features but does not provide raw packet identifiers such as source IP addresses or MAC addresses.

**Limitation:** This restricts the ability to investigate traffic at the individual host or flow level using the processed dataset alone.

Future research could investigate the original packet capture files to obtain additional context.

## Troubleshooting Summary

The team successfully resolved several implementation and compatibility issues. However, the detection performance gap remained after extensive experimentation.

Documenting both resolved technical problems and unresolved research limitations is an important component of the reproduction process.