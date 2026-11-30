<h1><span>Experimental Results</span></h1><h2><span>Evaluation Metrics</span></h2><p><span>The intrusion detection model was evaluated using precision, recall, false-positive rate, accuracy, and F1-score.</span></p><ul><li><p><strong><span>Precision:</span></strong><span> The proportion of predicted attacks that are actual attacks.</span></p></li><li><p><strong><span>Recall:</span></strong><span> The proportion of actual attacks successfully detected.</span></p></li><li><p><strong><span>False-Positive Rate:</span></strong><span> The proportion of benign observations incorrectly classified as attacks.</span></p></li><li><p><strong><span>Accuracy:</span></strong><span> The proportion of all observations classified correctly.</span></p></li><li><p><strong><span>F1-Score:</span></strong><span> The harmonic mean of precision and recall.</span></p></li></ul><h2><span>Original Paper vs. Reproduced Results</span></h2>
Metric | Original xNIDS Paper | Initial Reproduced Baseline | Deterministic Baseline
-- | -- | -- | --
Precision | 95.68% | 50.01% | 50.03%
Recall | 99.72% | 100% | 100%
False-Positive Rate | 0.10% | 10.39% | 10.38%

<p><span>Reducing the false-positive rate to the published target caused a substantial decrease in recall.</span></p><h2><span>Root-Cause Investigation</span></h2><p><span>The team identified a concentration of elevated reconstruction errors among benign observations occurring around the attack period.</span></p><p><span>Because the chronological training dataset ends before the attack occurs, the model does not encounter this network condition during training.</span></p><p><span>The resulting statistical overlap between benign and malicious observations makes it difficult to distinguish them without sacrificing either recall or false-positive performance.</span></p><h2><span>Reproduction Outcome</span></h2><p><span>The experimental pipeline was successfully implemented and evaluated. However, the original published detection performance was not reproduced.</span></p><p><span>The team conducted additional experiments to investigate the discrepancy and evaluate alternative solutions. None of the tested approaches successfully achieved the original combination of precision, recall, and false-positive rate.</span></p><h2><span>Detailed Results</span></h2><ul><li><p><a href="https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md"><span>Kitsune Replication Report</span></a></p></li><li><p><a href="https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md"><span>Kitsune Improvement Report</span></a></p></li><li><p><a href="https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md"><span>Explanation Fidelity Report</span></a></p></li></ul># Experimental Results

## Evaluation Metrics

The intrusion detection model was evaluated using precision, recall, false-positive rate, accuracy, and F1-score.

- **Precision:** The proportion of predicted attacks that are actual attacks.
- **Recall:** The proportion of actual attacks successfully detected.
- **False-Positive Rate:** The proportion of benign observations incorrectly classified as attacks.
- **Accuracy:** The proportion of all observations classified correctly.
- **F1-Score:** The harmonic mean of precision and recall.

## Original Paper vs. Reproduced Results

| Metric | Original xNIDS Paper | Initial Reproduced Baseline | Deterministic Baseline |
|---|---:|---:|---:|
| Precision | 95.68% | 50.01% | 50.03% |
| Recall | 99.72% | 100% | 100% |
| False-Positive Rate | 0.10% | 10.39% | 10.38% |

The reproduced model successfully detected all attack observations but generated significantly more false positives than reported in the original research paper.

## Deterministic Baseline Confusion Matrix

| Actual Classification | Predicted Benign | Predicted Attack |
|---|---:|---:|
| Benign | 566,517 | 65,634 |
| Attack | 0 | 65,700 |

The model correctly identified all 65,700 attack observations. However, 65,634 benign observations were incorrectly classified as attacks.

## Fixed False-Positive Rate Evaluation

The team also evaluated the model using a fixed false-positive rate of 0.001, consistent with the evaluation approach described in the original Kitsune research paper.

| Metric | Result |
|---|---:|
| False-Positive Rate | 0.10% |
| Recall | 1.91% |
| Attacks Detected | 1,256 |
| Total Attack Observations | 65,700 |

Reducing the false-positive rate to the published target caused a substantial decrease in recall.

## Root-Cause Investigation

The team identified a concentration of elevated reconstruction errors among benign observations occurring around the attack period.

Because the chronological training dataset ends before the attack occurs, the model does not encounter this network condition during training.

The resulting statistical overlap between benign and malicious observations makes it difficult to distinguish them without sacrificing either recall or false-positive performance.

## Reproduction Outcome

The experimental pipeline was successfully implemented and evaluated. However, the original published detection performance was not reproduced.

The team conducted additional experiments to investigate the discrepancy and evaluate alternative solutions. None of the tested approaches successfully achieved the original combination of precision, recall, and false-positive rate.

## Detailed Results

- [[Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [[Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [[Explanation Fidelity Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Explanation_Fidelity.md)