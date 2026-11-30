<h1><span>Improvement Experiments</span></h1><h2><span>Purpose</span></h2><p><span>Following the initial reproduction, the team conducted additional experiments to investigate the performance gap between the reproduced model and the original xNIDS research paper.</span></p><p><span>A total of 16 experimental investigations were completed, consisting of six replication experiments, nine improvement experiments, and one fixed-FPR evaluation.</span></p><h2><span>Replication Experiments</span></h2>
Experiment | Approach | Finding
-- | -- | --
1 | Resampling benign training data | Reduced false positives but severely reduced recall
2 | Training epoch sweep | Changing training duration did not resolve the performance gap
3 | Isolation Forest | Alternative anomaly detection algorithm did not improve performance
4 | Ensemble autoencoders | Per-channel reconstruction did not meaningfully improve detection
5 | Supervised hybrid model | Label-based classification did not resolve feature overlap
6 | Original KitNET implementation | Original algorithm did not reproduce the published performance

<h2><span>Fixed-FPR Experiment</span></h2><p><span>The final evaluation protocol investigation measured recall at a false-positive rate of 0.001.</span></p><p><span>At this operating point, recall decreased to approximately 1.91%, demonstrating that threshold adjustment alone could not reproduce the published performance.</span></p><h2><span>Reproducibility Corrections</span></h2><p><span>The team identified that TensorFlow training was not initially deterministic.</span></p><p><span>After implementing random seeding and deterministic operations, the LSTM models using window sizes of 5 and 15 produced nearly identical results.</span></p><p><span>The earlier conclusion that increasing the window size independently caused worse performance was therefore withdrawn.</span></p><h2><span>Overall Findings</span></h2><p><span>The experiments investigated training data composition, model architecture, alternative algorithms, temporal modeling, feature engineering, supervision, and threshold selection.</span></p><p><span>Although individual experiments produced different trade-offs, none successfully reproduced the original research benchmarks.</span></p><p><span>The collective evidence suggests that statistical overlap between benign and malicious observations is a major limitation of the evaluated feature representation and experimental setup.</span></p><p><span>This does not establish that reproduction is impossible under every potential approach. Further investigation involving raw packet data or alternative feature extraction may provide additional information.</span></p><h2><span>Supporting Documentation</span></h2><ul><li><p><a href="https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md"><span>Replication Experiments</span></a></p></li><li><p><a href="https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md"><span>Improvement Experiments</span></a></p></li></ul># Improvement Experiments

## Purpose

Following the initial reproduction, the team conducted additional experiments to investigate the performance gap between the reproduced model and the original xNIDS research paper.

A total of 16 experimental investigations were completed, consisting of six replication experiments, nine improvement experiments, and one fixed-FPR evaluation.

## Replication Experiments

| Experiment | Approach | Finding |
|---|---|---|
| 1 | Resampling benign training data | Reduced false positives but severely reduced recall |
| 2 | Training epoch sweep | Changing training duration did not resolve the performance gap |
| 3 | Isolation Forest | Alternative anomaly detection algorithm did not improve performance |
| 4 | Ensemble autoencoders | Per-channel reconstruction did not meaningfully improve detection |
| 5 | Supervised hybrid model | Label-based classification did not resolve feature overlap |
| 6 | Original KitNET implementation | Original algorithm did not reproduce the published performance |

## Improvement Experiments

| ID | Approach | Finding |
|---|---|---|
| IMP-01 | Synthetic data augmentation | No meaningful improvement |
| IMP-02 | LSTM sequence model, window size 5 | Higher false-positive rate |
| IMP-03 | Explanation-informed post-filter | No meaningful improvement |
| IMP-04 | Ratio-based post-filter | Slightly reduced false positives at the cost of recall |
| IMP-05 | Targeted data augmentation | No meaningful improvement |
| IMP-06 | LSTM sequence model, window size 15 | Higher false-positive rate |
| IMP-07 | Differential feature transformation | Removed important sustained attack signals |
| IMP-08 | Conditional autoencoder | Context conditioning did not resolve the overlap |
| IMP-09 | Adaptive local threshold | Threshold adaptation reduced detection effectiveness |

## Fixed-FPR Experiment

The final evaluation protocol investigation measured recall at a false-positive rate of 0.001.

At this operating point, recall decreased to approximately 1.91%, demonstrating that threshold adjustment alone could not reproduce the published performance.

## Reproducibility Corrections

The team identified that TensorFlow training was not initially deterministic.

After implementing random seeding and deterministic operations, the LSTM models using window sizes of 5 and 15 produced nearly identical results.

The earlier conclusion that increasing the window size independently caused worse performance was therefore withdrawn.

## Overall Findings

The experiments investigated training data composition, model architecture, alternative algorithms, temporal modeling, feature engineering, supervision, and threshold selection.

Although individual experiments produced different trade-offs, none successfully reproduced the original research benchmarks.

The collective evidence suggests that statistical overlap between benign and malicious observations is a major limitation of the evaluated feature representation and experimental setup.

This does not establish that reproduction is impossible under every potential approach. Further investigation involving raw packet data or alternative feature extraction may provide additional information.

## Supporting Documentation

- [[Replication Experiments](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [[Improvement Experiments](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)