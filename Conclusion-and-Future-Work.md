# Conclusion and Future Work

## Conclusion

The IDS Aegis project investigated the reproducibility of the xNIDS research framework using the Kitsune Network Attack Dataset and its OS Scan attack scenario.

The team successfully implemented a functional intrusion detection pipeline, trained an autoencoder-based anomaly detection model, generated feature explanations, and evaluated the results against published research benchmarks.

Although the reproduced model achieved 100% recall, its precision and false-positive rate differed substantially from the original paper.

The team conducted 16 experimental investigations and two additional root-cause diagnostics to evaluate potential explanations for this discrepancy.

The results suggest that statistical similarities between benign and malicious traffic during the attack period create a significant challenge for the evaluated models.

The chronological training split further limits the model's exposure to this network condition.

## Project Accomplishments

- Successfully implemented the Kitsune data ingestion pipeline.
- Developed and evaluated an autoencoder-based intrusion detection model.
- Implemented an xNIDS-style explanation framework.
- Conducted and documented 16 experimental investigations.
- Evaluated explanation fidelity and sparsity.
- Identified and corrected technical implementation issues.
- Improved experimental reproducibility.
- Documented differences between published and reproduced results.

## Research Limitations

- The original published detection performance was not reproduced.
- The processed dataset lacks raw packet-level identifiers.
- The evaluation focuses on one Kitsune attack scenario.
- Explanation fidelity was evaluated using a limited sample population.
- Combined training and testing feature scaling introduces test-distribution exposure.
- Alternative explanation frameworks were not evaluated.
- Independent clean-environment reproduction remains to be verified.

## Future Work

Future research could investigate:

- Raw packet capture analysis.
- Host-level and flow-level feature extraction.
- Alternative training and validation strategies.
- Training-only preprocessing with controlled handling of out-of-range values.
- Additional Kitsune attack scenarios.
- Alternative explanation methods such as SHAP and LIME.
- Independent validation across different computing environments.
- Additional methods for distinguishing attack-period benign traffic from malicious activity.

## Final Reflection

An unsuccessful reproduction of published performance does not mean the research process was unsuccessful.

This project demonstrates the importance of experimental transparency, reproducibility, critical evaluation, and accurate documentation in cybersecurity research.

By investigating the performance differences rather than overlooking them, the team gained a deeper understanding of the challenges associated with deep learning-based intrusion detection and explainable artificial intelligence.