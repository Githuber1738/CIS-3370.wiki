
# Troubleshooting

## Overview

Throughout Project IDS Aegis, the team encountered technical, methodological, and reproducibility challenges while attempting to reproduce the Kitsune detector and xNIDS explanation framework.

This page documents the problems encountered, the solutions implemented, and the systematic investigation into why the original published detection performance could not be reproduced.

## Technical Issues and Resolutions

### 1. Dataset Identification

**Problem:** The Kitsune Network Attack Dataset contains nine different attack scenarios, and the complete dataset archive is approximately 17.7 GB.

**Investigation:** The team examined the original xNIDS reference implementation and confirmed that the OS Scan scenario was used for the Kitsune evaluation.

**Resolution:** Downloaded only the OS Scan feature and label files through Kaggle.

**Outcome:** Successfully acquired the correct dataset without downloading unnecessary attack scenarios.

### 2. Dataset Header and Label Alignment

**Problem:** The original reference implementation reads the headerless feature dataset using the default Pandas header behavior. This incorrectly treats the first observation as a column header and causes feature-label misalignment.

**Resolution:** Modified the ingestion process to read the feature dataset using `header=None`.

**Outcome:** Successfully aligned all 1,697,851 feature observations with their corresponding labels.

### 3. Feature Scaling and Numerical Instability

**Problem:** Fitting preprocessing scalers exclusively on the training data caused extreme extrapolation when processing previously unseen test values. Reconstruction errors reached approximately 10^26.

**Resolution:** Fitted RobustScaler and MinMaxScaler using the combined training and testing features, without using attack labels.

**Outcome:** Reconstruction errors returned to a numerically manageable range.

**Limitation:** Although attack labels were not used, this approach exposes preprocessing to the test feature distribution. This methodological limitation is documented in the reproduction report.

### 4. ASGL Library Compatibility

**Problem:** Newer versions of the ASGL library no longer provide the same programming interface used by the original xNIDS implementation.

**Resolution:** Pinned ASGL to version 1.0.6 in `requirements.txt`.

**Outcome:** Restored compatibility with the sparse-group-lasso explanation implementation.

### 5. ASGL Cross-Validation Performance

**Problem:** Parallel cross-validation generated numerous operating system processes on Windows, resulting in excessive execution times.

**Resolution:** Disabled parallel execution and reduced the cross-validation parameter grid.

**Outcome:** Improved execution performance while maintaining functional explanation generation.

### 6. Git Ignore Configuration

**Problem:** The original `models/` exclusion pattern in `.gitignore` also matched the `src/models/` directory, preventing model implementation files from being tracked correctly.

**Resolution:** Changed the exclusion pattern to `/models/`.

**Outcome:** Model source code became trackable while generated model files remained excluded.

### 7. ASGL Intercept and Feature Alignment

**Problem:** The ASGL regression implementation returned 116 coefficients for an input containing 115 features.

The additional coefficient represented the regression intercept rather than a network traffic feature.

Treating the intercept as a feature coefficient shifted the feature importance assignments and produced incorrect traffic-channel interpretations.

**Investigation:** The team examined the pinned ASGL implementation to identify how the intercept was included in the coefficient vector.

**Resolution:** Removed the intercept coefficient before mapping the remaining 115 coefficients to their corresponding input features.

**Outcome:** Corrected feature-level and channel-level importance calculations.

Earlier conclusions identifying MAC-IP as the dominant average channel were corrected. The updated analysis identified IP as the leading average channel, while IP-to-IP contained highly influential individual features.

### 8. TensorFlow Training Reproducibility

**Problem:** Although the project defined a random seed of 42, TensorFlow model initialization and dropout operations were not consistently seeded.

**Resolution:** Implemented random seed initialization and deterministic TensorFlow operations.

```python
keras.utils.set_random_seed(42)
tf.config.experimental.enable_op_determinism()
```

**Outcome:** Repeated baseline training runs produced identical results within the same verified environment.

The corrected deterministic baseline achieved:

- Precision: 50.03%
- Recall: 100.00%
- False Positive Rate: 10.38%

### 9. LSTM Window-Size Interpretation

**Problem:** Initial LSTM experiment results suggested that increasing the sequence window from 5 to 15 observations substantially increased the false-positive rate.

**Investigation:** The experiments were repeated after implementing deterministic training.

**Resolution:** Corrected the reported results and retracted the earlier window-size interpretation.

**Outcome:** Both tested window sizes produced approximately the same false-positive rate of 27.2%.

The corrected findings indicate that neither tested sequence window improved performance over the baseline.

### 10. Kaggle Dataset Extraction

**Problem:** During clean-checkout testing on November 30, 2026, the team discovered that Kaggle CLI version 2.2.5 preserved the internal OS Scan directory when extracting the downloaded files.

The files were placed in:

```text
data/kitsune/os_scan/OS Scan/
```

However, the project configuration expected the files directly inside:

```text
data/kitsune/os_scan/
```

**Resolution:** Updated the setup documentation to include the following directory correction when necessary:

```bash
mv "data/kitsune/os_scan/OS Scan/"*.csv data/kitsune/os_scan/
rmdir "data/kitsune/os_scan/OS Scan"
```

**Outcome:** A second independent clean-checkout test confirmed that the documented correction worked successfully.

## Systematic Failure Analysis

The team investigated five major categories of potential reproduction failure.

| Failure Category | Investigation | Conclusion |
| --- | --- | --- |
| Dataset discrepancy | Verified the OS Scan scenario against the original xNIDS reference code and confirmed dataset dimensions. | Incorrect dataset selection was ruled out. |
| Training-data composition | Resampled benign observations across the complete dataset timeline. | False positives decreased, but recall collapsed. Changing training composition alone was insufficient. |
| Undocumented hyperparameters | Evaluated model performance after each epoch from 1 through 15. | Training duration did not meaningfully explain the performance gap. |
| Architecture mismatch | Tested Isolation Forest, a per-channel autoencoder ensemble, and the original KitNET implementation. | The tested alternative architectures and algorithms did not resolve the gap. |
| Evaluation methodology | Applied the original Kitsune fixed-FPR evaluation protocol. | Evaluation methodology affected the operating point but did not reproduce the published performance. |

These investigations provided evidence that the performance gap was not attributable solely to an incorrect dataset, training duration, or the selected model architecture.

## Root Cause of the Unsuccessful Reproduction

The baseline model was trained using the first 1,000,000 chronological observations, all of which were benign.

However, benign network traffic occurring during the attack period exhibited statistical characteristics that closely resembled malicious traffic.

Because the model had not encountered this condition during training, it generated elevated reconstruction errors for many benign observations occurring alongside the attack.

This produced a substantial number of false positives.

The primary limitation identified by the experiments was the combination of:

- Chronological training-data coverage.
- Statistical overlap between benign and malicious traffic.
- Limited discriminatory information in the available feature representation.

## Fixed-FPR Evaluation

The original Kitsune research evaluates detection performance at a false-positive rate of 0.001.

The team applied this evaluation protocol directly to the reproduced baseline model.

| Metric | Reproduced Result |
| --- | ---: |
| Precision | 66.49% |
| Recall | 1.91% |
| False Positive Rate | 0.10% |

Although the target false-positive rate was achieved, recall decreased substantially.

This demonstrated that changing the decision threshold did not resolve the underlying detection limitation.

## Additional Root-Cause Diagnostics

### Label Granularity

The team investigated whether every observation within the attack period had been incorrectly assigned an attack label.

The dataset contained 65,700 attack-labeled observations distributed across 34,069 separate contiguous attack-label runs.

Approximately 25.1% of observations within the overall attack span were labeled malicious.

This ruled out blanket labeling of the entire attack period as an explanation for the observed false positives.

### Entity-Level Aggregation

The team investigated whether anomaly scores could be grouped by source IP address, MAC address, or network flow.

The processed dataset contains 115 statistical features but does not retain raw network entity identifiers.

Consequently, direct entity-level aggregation was not possible using the available feature and label files.

Recovering this information would require additional processing of the original packet capture.

This remains a potential direction for future research.

## Clean-Checkout Reproducibility Verification

On November 30, 2026, the team conducted three independent clean-checkout tests.

### First Clean Checkout

- Created a fresh repository clone and virtual environment.
- Installed project dependencies.
- Downloaded the required dataset files.
- Identified and corrected the Kaggle extraction directory issue.
- Successfully executed ingestion, baseline training, sample selection, and explanation generation.

### Second Clean Checkout

- Created another independent repository clone.
- Verified the documented dataset extraction correction.
- Repeated dataset ingestion and baseline model training.
- Produced baseline results identical to the first clean-checkout run.

### Third Clean Checkout

- Created a third independent repository clone.
- Executed all 16 replication and improvement experiments.
- Confirmed that 14 experiments reproduced their documented results exactly or within negligible numerical differences.
- Identified dependency-sensitive threshold variations in IMP-04 and IMP-09.

## Remaining Numerical Sensitivity

Two improvement experiments demonstrated sensitivity to small numerical differences between dependency environments.

### IMP-04: Ratio-Based Post-Filtering

The calculated ratio cutoff changed from 1.057 to 0.959.

The historical experiment suppressed 4,991 flagged observations, while the clean-checkout experiment suppressed only 2.

The overall conclusion remained unchanged: the ratio-based filtering rule did not provide a reliable distinction between benign and malicious traffic.

### IMP-09: Adaptive Local Threshold

The optimal tested threshold multiplier changed from 4.5 to 6.0.

Despite this numerical variation, adaptive thresholding remained ineffective compared with the baseline at comparable operating points.

These differences are documented as limitations of the two threshold-sensitive approaches.

## Troubleshooting Summary

The project successfully resolved technical issues involving dataset ingestion, feature alignment, numerical stability, library compatibility, source-code tracking, explanation coefficients, deterministic training, and dataset extraction.

The complete documented pipeline was successfully executed in a fresh environment.

However, resolving these technical issues did not reproduce the original published detection benchmarks.

The unsuccessful performance reproduction was investigated through 16 experiments and two additional root-cause diagnostics.

The evidence supports the conclusion that the primary performance limitation arises from the available feature representation and the chronological training-data coverage under the tested experimental conditions.

## Related Documentation

- [Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [Explanation Fidelity Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)
- [Project Task Log](https://github.com/Githuber1738/CIS-3370/blob/main/docs/TASKS.md)
- [Setup Instructions](https://github.com/Githuber1738/CIS-3370/wiki/Setup-Instructions)
- [Results](https://github.com/Githuber1738/CIS-3370/wiki/Results)
- [Conclusion and Future Work](https://github.com/Githuber1738/CIS-3370/wiki/Conclusion-and-Future-Work)
- [Home](https://github.com/Githuber1738/CIS-3370/wiki)
