<h1><span>Explanation Fidelity and Sparsity</span></h1><h2><span>Explainable Intrusion Detection</span></h2><p><span>A major objective of the xNIDS framework is to explain why a deep learning-based intrusion detection system classifies network activity as anomalous.</span></p><p><span>The team implemented an explanation pipeline that evaluates the importance of individual network features and feature groups.</span></p><h2><span>Explanation Methodology</span></h2><p><span>The explanation pipeline uses the following techniques:</span></p><ol start="1"><li><p><span>Relevant history identification.</span></p></li><li><p><span>Feature perturbation through randomized sampling.</span></p></li><li><p><span>Reconstruction error evaluation.</span></p></li><li><p><span>Sparse-group-lasso regression.</span></p></li><li><p><span>Feature importance calculation.</span></p></li></ol><p><span>Sparse-group-lasso regression produces coefficients representing the estimated contribution of individual features to the model's reconstruction error.</span></p><h2><span>Evaluation Population</span></h2><p><span>The explanation evaluation was conducted using 50 selected observations.</span></p>
Sample Category | Number
-- | --
Correctly detected attack observations | 20
Correctly classified benign observations inside the attack period | 15
Correctly classified benign observations outside the attack period | 15
Total | 50

<p><span>These results should not be interpreted as evidence that the reproduced explanation framework outperformed the original research. The underlying detector performance differs substantially, and the evaluation uses a smaller sample population.</span></p><h2><span>Feature Importance Findings</span></h2><p><span>Following correction of a coefficient-alignment issue, the IP feature group demonstrated the highest average importance.</span></p><p><span>At the individual-feature level, two IP-to-IP features demonstrated the largest coefficients:</span></p><ul><li><p><span>feature_58</span></p></li><li><p><span>feature_77</span></p></li></ul><p><span>True-positive and false-positive observations exhibited similar feature importance patterns, providing additional evidence of statistical similarities between benign and malicious traffic.</span></p><h2><span>Limitations</span></h2><p><span>A comparison against alternative explanation frameworks such as SHAP or LIME was deferred due to project scope and time constraints.</span></p><h2><span>Supporting Documentation</span></h2><p><a href="https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md"><span>Explanation Fidelity and Sparsity Report</span></a></p># Explanation Fidelity and Sparsity

## Explainable Intrusion Detection

A major objective of the xNIDS framework is to explain why a deep learning-based intrusion detection system classifies network activity as anomalous.

The team implemented an explanation pipeline that evaluates the importance of individual network features and feature groups.

## Explanation Methodology

The explanation pipeline uses the following techniques:

1. Relevant history identification.
2. Feature perturbation through randomized sampling.
3. Reconstruction error evaluation.
4. Sparse-group-lasso regression.
5. Feature importance calculation.

Sparse-group-lasso regression produces coefficients representing the estimated contribution of individual features to the model's reconstruction error.

## Evaluation Population

The explanation evaluation was conducted using 50 selected observations.

| Sample Category | Number |
|---|---:|
| Correctly detected attack observations | 20 |
| Correctly classified benign observations inside the attack period | 15 |
| Correctly classified benign observations outside the attack period | 15 |
| Total | 50 |

## Average Descriptive Accuracy (ADA)

ADA evaluates whether removing highly ranked features changes the detector's classification.

A lower ADA curve indicates that removing important features more effectively changes anomalous predictions.

The reproduced ADA curve remained at 100% across the evaluated feature removal range. The reconstruction errors remained substantially above the anomaly threshold even after the ten highest-ranked features were removed.

## Mass Around Zero (MAZ)

MAZ evaluates explanation sparsity by measuring how strongly feature importance coefficients are concentrated near zero.

Higher MAZ values indicate greater sparsity in the explanation coefficients.

## Evaluation Results

| Metric | Reproduced Result | Original Paper |
|---|---:|---:|
| ADA AUC | 1.000 | 0.316 |
| MAZ AUC | 0.817 | 0.774 |
| Benign Anomalous Rate | 1.000 | 0.239 |

These results should not be interpreted as evidence that the reproduced explanation framework outperformed the original research. The underlying detector performance differs substantially, and the evaluation uses a smaller sample population.

## Feature Importance Findings

Following correction of a coefficient-alignment issue, the IP feature group demonstrated the highest average importance.

At the individual-feature level, two IP-to-IP features demonstrated the largest coefficients:

- feature_58
- feature_77

True-positive and false-positive observations exhibited similar feature importance patterns, providing additional evidence of statistical similarities between benign and malicious traffic.

## Limitations

A comparison against alternative explanation frameworks such as SHAP or LIME was deferred due to project scope and time constraints.

## Supporting Documentation

[[Explanation Fidelity and Sparsity Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)