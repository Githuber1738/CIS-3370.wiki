
# Explanation Fidelity

## Overview

The explanation fidelity component of Project IDS Aegis evaluates how effectively the xNIDS explanation framework identifies the features responsible for the Kitsune autoencoder's anomaly predictions.

The evaluation focuses on two metrics from the original xNIDS research paper:

- Average Descriptive Accuracy (ADA)
- Mass Around Zero (MAZ)

These experiments were performed using the existing trained baseline autoencoder without retraining the model.

## Explanation Method

The project uses a sparse-group-lasso explanation method to identify influential network traffic features.

The explanation pipeline assigns importance coefficients to individual features and evaluates their contributions across the five traffic-channel groups.

The goal is to understand why the detector flags certain observations as anomalous and whether those explanations accurately represent the detector's behavior.

## Evaluation Sample

A stratified sample of 50 observations was selected for the fidelity and sparsity evaluation.

| Sample Category | Number of Observations |
| --- | ---: |
| Correctly detected attacks | 20 |
| Correctly classified benign traffic inside the attack period | 15 |
| Correctly classified benign traffic outside the attack period | 15 |
| Total | 50 |

This evaluation uses a representative sample rather than the full-dataset average reported in the original paper.

## Average Descriptive Accuracy (ADA)

ADA measures whether removing the most important features changes the detector's classification.

The evaluation process included:

1. Selecting correctly detected attack observations.
2. Ranking features according to their explanation coefficients.
3. Setting the top-ranked features to zero.
4. Recalculating reconstruction errors.
5. Measuring the percentage of observations that remained anomalous.

A lower ADA value indicates that removing important features more effectively changes the detector's classification.

## Mass Around Zero (MAZ)

MAZ measures the sparsity of the explanation coefficients.

The coefficients are normalized and evaluated to determine how much of their distribution is concentrated near zero.

A higher MAZ value indicates greater sparsity, meaning that the explanation assigns relatively low importance to many features.

However, greater sparsity does not necessarily indicate greater explanation fidelity.

## Experimental Results

| Evaluation Metric | Project Result | Original xNIDS Result |
| --- | ---: | ---: |
| ADA AUC | 1.000 | 0.316 |
| Benign anomalous rate inside attack period | 1.000 | 0.239 combined |
| Benign anomalous rate outside attack period | 1.000 | 0.239 combined |
| MAZ AUC | 0.817 | 0.774 |

The ADA remained at 100% after removing up to ten of the most important features.

Although the MAZ result was comparable to the original paper, the ADA result demonstrated a significant difference in explanation fidelity.

## Reconstruction Error Analysis

Further investigation examined the reconstruction errors before and after modifying the most important features.

| Measurement | Approximate Value |
| --- | ---: |
| Anomaly threshold | 0.00076 |
| Original attack reconstruction error | 0.173 |
| Attack error after removing top 10 features | 0.160 |
| Original benign reconstruction error | 0.00011 |
| Benign error after replacing top 10 features | 0.053 |

The original attack reconstruction error was approximately 226 times greater than the anomaly threshold.

Even after removing the ten most important features, the reconstruction error remained approximately 210 times greater than the threshold.

For benign observations, replacing the ten most important features with corresponding values from the nearest anomaly sample increased the reconstruction error to approximately 69 times the threshold.

These findings indicate that the detector's elevated reconstruction errors were distributed across many features rather than concentrated within a small subset.

## ASGL Intercept Bug

During the explanation evaluation, the team identified a bug involving the ASGL sparse-group-lasso solver.

The solver returned 116 coefficients because the intercept was included alongside the 115 feature coefficients.

The original implementation incorrectly treated all 116 coefficients as feature coefficients.

This caused:

- Incorrect feature-to-coefficient alignment.
- Incorrect traffic-channel importance calculations.
- The final feature to be excluded from the group calculations.

The issue was corrected by removing the intercept before assigning the remaining 115 coefficients to their corresponding features.

## Corrected Feature Importance

After correcting the intercept alignment, the IP channel demonstrated the highest average feature importance for the examined true-positive and false-positive samples.

However, individual-feature analysis identified two IP-to-IP features as the most influential:

- feature_58
- feature_77

The group-level and individual-feature findings are not contradictory. Group-level importance measures average importance across an entire channel, while individual-feature importance identifies the strongest individual coefficients.

The true-positive and false-positive samples also demonstrated substantial overlap in their most important features.

This supports the project's finding that certain benign and malicious observations exhibit similar statistical characteristics.

## Limitations

The explanation fidelity results must be interpreted in the context of the baseline detector's performance.

Because the reproduced detector did not achieve the same detection performance as the original xNIDS evaluation, the explanation metrics are not directly equivalent to the published results.

Additional limitations include:

- Evaluation using a sample of 50 observations rather than the complete dataset.
- Reconstruction errors distributed across numerous features.
- Large differences between reconstruction errors and the anomaly threshold.
- Limited ability to distinguish benign and malicious observations during the attack period.

A comparison against alternative explanation methods such as SHAP and LIME was explicitly deferred and was not performed.

## Conclusion

The explanation pipeline successfully generated feature-importance coefficients and enabled the evaluation of explanation fidelity and sparsity.

However, removing the most important features did not reduce reconstruction errors enough to change the detector's classifications.

The results reinforce the findings from the replication and improvement experiments: elevated reconstruction errors during the attack period are distributed across many features, making it difficult to isolate a small subset responsible for the anomaly predictions.

Although the original published fidelity results were not reproduced, the evaluation provided valuable insight into the behavior and limitations of the reproduced detector.

## Related Documentation

- [Explanation Fidelity Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)
- [Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [Explanation Source Code](https://github.com/Githuber1738/CIS-3370/tree/main/src/explain)
- [Original xNIDS Research Paper](https://www.usenix.org/conference/usenixsecurity23/presentation/wei-feng)
- [Home](https://github.com/Githuber1738/CIS-3370/wiki)
