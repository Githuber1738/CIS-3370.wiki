
# Results

## Overview

Project IDS Aegis successfully implemented the data ingestion, model training, anomaly detection, evaluation, and explanation pipelines required to investigate the Kitsune detector evaluated in the xNIDS research paper.

Although the complete pipeline was operational, the reproduced detector did not achieve the detection performance reported in the original research.

The project investigated this performance gap through systematic replication attempts, improvement experiments, and root-cause diagnostics.

## Baseline Performance

The following results represent the corrected deterministic baseline compared with the published xNIDS Table 12 benchmarks.

| Metric | Original xNIDS Paper | Reproduced Baseline |
| --- | ---: | ---: |
| Precision | 95.68% | 50.03% |
| Recall | 99.72% | 100.00% |
| False Positive Rate | 0.10% | 10.38% |

The reproduced detector successfully identified every attack observation in the testing dataset.

However, approximately half of its generated alerts corresponded to benign network traffic.

## Confusion Matrix

The baseline model was evaluated using 697,851 testing observations.

| Actual Classification | Predicted Benign | Predicted Attack |
| --- | ---: | ---: |
| Benign | 566,517 | 65,634 |
| Attack | 0 | 65,700 |

| Classification Outcome | Count |
| --- | ---: |
| True Positives | 65,700 |
| True Negatives | 566,517 |
| False Positives | 65,634 |
| False Negatives | 0 |

The absence of false negatives explains the model's 100% recall.

However, the substantial number of false positives demonstrates that high recall alone does not establish effective intrusion detection performance.

## Understanding the Evaluation Metrics

### Precision

Precision measures the proportion of generated attack alerts that correspond to actual attacks.

Precision = TP / (TP + FP)

The reproduced precision of 50.03% indicates that approximately half of the generated attack alerts were correct.

### Recall

Recall measures the proportion of actual attack observations successfully detected.

Recall = TP / (TP + FN)

The reproduced recall of 100% indicates that every labeled attack observation was detected.

### False Positive Rate

The false-positive rate measures the proportion of actual benign observations incorrectly classified as attacks.

FPR = FP / (FP + TN)

The reproduced false-positive rate of 10.38% indicates that approximately one in ten benign observations was incorrectly flagged.

## Replication Experiments

Six replication attempts were conducted to investigate potential causes of the performance gap.

| Attempt | Strategy | Precision | Recall | FPR |
| --- | --- | ---: | ---: | ---: |
| Baseline | Dense autoencoder | 50.03% | 100.00% | 10.38% |
| 1 | Full-timeline benign resampling | 49.01% | 0.64% | 0.07% |
| 2 | Epoch sweep, epoch 15 | 50.03% | 100.00% | 10.38% |
| 3 | Isolation Forest | 43.11% | 100.00% | 13.72% |
| 4 | Per-channel autoencoder ensemble | 49.95% | 100.00% | 10.41% |
| 5 | Supervised hybrid | 50.11% | 99.96% | 10.34% |
| 6 | Original KitNET implementation | 43.75% | 99.47% | 13.29% |

The table uses corrected deterministic results where applicable.

The supervised hybrid used a separate labeled calibration subset and a disjoint evaluation subset. The resampling experiment also used a modified training and testing split. These methodological differences should be considered when comparing their results with the baseline.

### Attempt 1: Training Data Resampling

Benign observations were sampled across the complete dataset timeline rather than exclusively before the attack period.

Although the false-positive rate decreased substantially, recall collapsed.

This demonstrated that exposing the model to attack-adjacent benign traffic also caused it to reconstruct many malicious observations as normal.

### Attempt 2: Training Duration

The autoencoder was evaluated across 1 to 15 training epochs.

Detection performance remained nearly unchanged despite substantial reductions in training loss.

This indicated that training duration was not the primary cause of the observed performance gap.

### Attempt 3: Isolation Forest

An Isolation Forest was implemented as an alternative anomaly detection algorithm.

The experiment produced lower precision and a higher false-positive rate than the baseline.

This indicated that the performance limitation was not exclusive to autoencoder reconstruction errors.

### Attempt 4: Per-Channel Autoencoder Ensemble

Five smaller autoencoders were implemented using the dataset's traffic-channel groups, with an additional output autoencoder combining their reconstruction errors.

The resulting performance was nearly identical to the baseline.

Separating the feature groups did not meaningfully resolve the false-positive problem.

### Attempt 5: Supervised Hybrid

A logistic regression classifier was trained using the five channel-level reconstruction errors.

This experiment introduced supervised learning as an intentional departure from the original unsupervised design.

Even with access to classification labels during fitting, the model did not meaningfully improve detection performance.

### Attempt 6: Original KitNET Implementation

The original KitNET implementation was evaluated using its documented configuration and a maximum autoencoder size of 10.

The algorithm produced 14 autoencoders through correlation-based feature clustering.

Its performance remained below the published xNIDS benchmarks.

This provided additional evidence that the performance gap was not simply caused by the team's substitute autoencoder architecture.

## Fixed False-Positive Rate Evaluation

The original Kitsune research evaluated detection performance at a false-positive rate of 0.001, equivalent to 0.10%.

The team applied this evaluation protocol to the reproduced detector.

| Metric | Published xNIDS Benchmark | Reproduced Detector |
| --- | ---: | ---: |
| Precision | 95.68% | 66.49% |
| Recall | 99.72% | 1.91% |
| False Positive Rate | 0.10% | 0.10% |

At this operating point, the reproduced detector identified only 1,256 of the 65,700 attack observations.

This diagnostic evaluation selected the threshold using the test benign-error distribution to achieve the target false-positive rate. It was not the training-calibrated threshold used in the baseline.

The results demonstrated that threshold adjustment alone could not reproduce the published combination of high recall and low false-positive rate.

## Root-Cause Analysis

The primary limitation identified during experimentation was the overlap between benign and malicious network traffic during the attack period.

The chronological training dataset contained only benign observations occurring before the attack.

Consequently, the autoencoder was not exposed to benign network behavior occurring alongside the attack.

During testing, both malicious observations and some benign observations produced elevated reconstruction errors.

The resulting overlap made it difficult for the detector to distinguish actual attacks from unusual but legitimate network activity.

The experimental results consistently supported this explanation under the tested conditions.

## Improvement Experiment Summary

Nine additional improvement experiments investigated alternative approaches, including:

- Synthetic data augmentation.
- Sequence-based modeling.
- Explanation-informed filtering.
- Targeted data augmentation.
- Differential feature transformations.
- Conditional autoencoding.
- Adaptive anomaly thresholds.

None of these approaches meaningfully closed the performance gap between the reproduced detector and the published benchmarks.

Detailed configurations, numerical results, and reproducibility corrections are documented on the Improvement Experiments page.

## Explanation Fidelity Results

The project also evaluated the xNIDS-style explanation pipeline using Average Descriptive Accuracy (ADA) and Mass Around Zero (MAZ).

| Metric | Original xNIDS Paper | Project Result |
| --- | ---: | ---: |
| ADA AUC | 0.316 | 1.000 |
| MAZ AUC | 0.774 | 0.817 |
| Benign anomalous rate | 0.239 | 1.000 |

The explanation pipeline successfully generated feature-importance coefficients.

However, removing the ten most important features did not reduce attack reconstruction errors enough to change their classifications.

This supported the finding that elevated reconstruction errors were distributed across numerous features rather than concentrated within a small subset.

The explanation evaluation used a stratified sample of 50 observations and a detector whose performance differed from the original paper. Therefore, these results should not be treated as a directly equivalent comparison.

## Reproducibility

The team identified and corrected several technical issues during the reproduction process, including:

- Incorrect CSV header handling.
- Scaler extrapolation errors.
- ASGL library compatibility issues.
- Incorrect explanation coefficient alignment.
- Unseeded TensorFlow model training.

The corrected baseline produced identical classification counts across independent deterministic runs.

Subsequent clean-checkout testing also identified environment-dependent numerical variations in IMP-04 and IMP-09.

These variations did not change the overall experimental conclusions. They are documented in the replication and improvement reports.

## Methodological Limitations

The baseline used training-derived reconstruction errors to calculate its anomaly threshold rather than the test-derived threshold used in the public xNIDS reference script.

The preprocessing scalers were fitted using combined training and testing features without classification labels to prevent extreme numerical extrapolation.

Although classification labels were not used during scaling, exposure to the test feature distribution remains a methodological limitation.

Additionally, the public xNIDS repository contains simplified demonstration code rather than a complete implementation of every component described in the paper.

The original authors also confirmed that the downstream defense-rule-generation implementation was no longer readily available. This limits reproduction of the complete xNIDS framework but does not independently explain the detector's performance gap.

## Overall Project Outcomes

| Category | Total |
| --- | ---: |
| Replication experiments | 6 |
| Improvement experiments | 9 |
| Fixed-FPR protocol evaluation | 1 |
| Total experiments | 16 |
| Additional root-cause diagnostics | 2 |

### Successful Outcomes

- Implemented an operational intrusion detection pipeline.
- Identified and corrected technical implementation issues.
- Evaluated multiple detection algorithms and architectures.
- Implemented the xNIDS-style explanation pipeline.
- Investigated the causes of elevated false positives.
- Improved experimental reproducibility.
- Documented experimental findings and limitations.

### Unsuccessful Outcomes

- Reproducing the original published detection benchmarks.
- Maintaining high recall while reducing false positives to the published target.
- Meaningfully separating attack-adjacent benign traffic from malicious traffic using the tested feature representations.
- Reproducing the original explanation fidelity results.

## Conclusion

Project IDS Aegis successfully implemented and evaluated the Kitsune intrusion detection and xNIDS-style explanation pipelines.

However, the original published performance benchmarks were not reproduced.

The experimental findings suggest that overlapping statistical characteristics between benign and malicious traffic during the attack period represent a significant limitation of the available feature representation under the tested conditions.

Rather than presenting the unsuccessful reproduction as an undocumented failure, the project provides a systematic investigation of the performance gap, supported by experimental evidence, reproducibility corrections, and transparent documentation.

## Related Documentation

- [Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [Explanation Fidelity Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)
- [Original xNIDS Research Paper](https://www.usenix.org/conference/usenixsecurity23/presentation/wei-feng)
- [Improvement Experiments](https://github.com/Githuber1738/CIS-3370/wiki/Improvement-Experiments)
- [Explanation Fidelity](https://github.com/Githuber1738/CIS-3370/wiki/Explanation-Fidelity)
- [Home](https://github.com/Githuber1738/CIS-3370/wiki)
