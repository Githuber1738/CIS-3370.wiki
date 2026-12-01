
# Setup Instructions

## Overview

This guide provides the instructions required to configure and execute the Project IDS Aegis reproduction pipeline.

The active reproduction focuses exclusively on the Kitsune OS Scan dataset and the xNIDS explanation framework.

## Prerequisites

Before beginning, ensure the following are available:

- Python
- Git
- pip
- Kaggle account and API credentials
- Sufficient storage for the Kitsune OS Scan dataset
- Terminal or command-line environment

## Step 1: Clone the Repository

Open a terminal and execute:

```bash
git clone https://github.com/Githuber1738/CIS-3370.git
cd CIS-3370
```

## Step 2: Create a Virtual Environment

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment on macOS or Linux:

```bash
source .venv/bin/activate
```

For Windows:

```bash
.venv\Scripts\activate
```

## Step 3: Install Dependencies

Install the required Python packages:

```bash
pip install -r requirements.txt
```

The project uses several libraries, including:

- TensorFlow
- Keras
- NumPy
- Pandas
- Scikit-learn
- SciPy
- Matplotlib
- PyYAML
- PyArrow
- Kaggle
- ASGL

ASGL is pinned to version 1.0.6 because newer versions introduce API changes incompatible with the original xNIDS explanation implementation.

## Step 4: Configure Kaggle Access

Create a Kaggle API token through your Kaggle account settings.

Save the API credentials in the following location:

```text
~/.kaggle/kaggle.json
```

Keep API credentials private and do not commit them to GitHub.

## Step 5: Download the Dataset

The project requires only the OS Scan scenario from the Kitsune Network Attack Dataset.

Download the feature dataset:

```bash
kaggle datasets download -d ymirsky/network-attack-dataset-kitsune -f "OS Scan/OS_Scan_dataset.csv" --unzip -p data/kitsune/os_scan
```

Download the corresponding labels:

```bash
kaggle datasets download -d ymirsky/network-attack-dataset-kitsune -f "OS Scan/OS_Scan_labels.csv" --unzip -p data/kitsune/os_scan
```

The complete Kitsune dataset archive is approximately 17.7 GB. Downloading the entire archive is unnecessary for this reproduction.

The raw packet capture is also not required for the implemented feature-based pipeline.

## Step 6: Verify Dataset File Locations

The expected dataset directory structure is:

```text
data/
  kitsune/
    os_scan/
      OS_Scan_dataset.csv
      OS_Scan_labels.csv
```

During clean-checkout testing, the team discovered that newer Kaggle CLI versions may preserve the internal OS Scan directory when extracting downloaded files.

Check the directory:

```bash
ls data/kitsune/os_scan
```

If an additional OS Scan directory exists, execute the following commands on macOS or Linux:

```bash
mv "data/kitsune/os_scan/OS Scan/"*.csv data/kitsune/os_scan/
rmdir "data/kitsune/os_scan/OS Scan"
```

Windows users can move the two CSV files into the expected directory manually.

The dataset paths must match the configuration in `config/config.yaml`.

## Step 7: Validate Dataset Ingestion

Run the dataset ingestion module:

```bash
python -m src.ingestion.kitsune
```

Expected dataset characteristics:

| Property | Expected Value |
| --- | ---: |
| Total observations | 1,697,851 |
| Input features | 115 |
| Benign observations | 1,632,151 |
| Attack observations | 65,700 |
| Training observations | 1,000,000 |
| Testing observations | 697,851 |

The ingestion process reads the headerless feature dataset correctly and maintains alignment between observations and their corresponding labels.

## Step 8: Train the Baseline Autoencoder

Execute:

```bash
python -m src.models.kitsune_autoencoder
```

This module performs:

- Dataset loading.
- Chronological training and testing separation.
- Feature scaling.
- Autoencoder training.
- Reconstruction error calculation.
- Anomaly threshold calculation.
- Detection performance evaluation.

The trained baseline model is saved in the following location:

```text
models/kitsune_os_scan_autoencoder.keras
```

## Step 9: Generate Explanations

Select representative observations for explanation:

```bash
python -m src.explain.select_samples
```

Execute the explanation pipeline:

```bash
python -m src.explain.run_explanation
```

The explanation pipeline implements history-based input sampling and sparse-group-lasso regression to identify influential features associated with anomaly predictions.

## Step 10: Run Additional Experiments

Replication and improvement experiment implementations are located in:

```text
src/models/
```

Each experiment can be executed as an independent Python module.

For example:

```bash
python -m src.models.kitsune_ensemble
python -m src.models.kitsune_isolation_forest
python -m src.models.kitsune_real_kitnet
```

The complete experimental methodology and results are documented in the replication and improvement reports.

## Step 11: Generate Presentation Visualizations

Generate the reconstruction error timeline:

```bash
python -m scripts.visualize_timeline
```

Execute the live inference demonstration:

```bash
python -m scripts.live_inference_demo
```

Generate the performance comparison chart:

```bash
python -m scripts.visualize_comparison
```

Generate the latent feature overlap visualization:

```bash
python -m src.models.kitsune_ensemble
python -m scripts.visualize_latent_overlap
```

The ensemble model must be executed first if its required reconstruction error artifacts have not already been generated.

Generate the feature importance visualization:

```bash
python -m scripts.visualize_feature_importance
```

## Reproducibility Verification

Clean-checkout reproducibility was verified on November 30, 2026, through three independent fresh repository clones.

Each clean-checkout environment was configured using a fresh virtual environment, dependency installation, and dataset download.

| Verification | Outcome |
| --- | --- |
| Fresh repository clone | Successful |
| Dependency installation | Successful |
| Dataset download | Successful |
| Dataset ingestion | Successful |
| Baseline model training | Successful |
| Explanation pipeline | Successful |
| Dataset extraction correction | Verified |
| Replication and improvement experiments | All 16 executed |
| Reliance on local environment files | None identified |
| Hardcoded absolute paths | None identified |

The first clean-checkout test identified the Kaggle extraction directory issue. The setup instructions were updated to include the required directory correction.

The second clean-checkout test verified that the documented correction worked without additional improvisation.

The third clean-checkout test evaluated all 16 replication and improvement experiments.

Fourteen experiments reproduced their documented results exactly or within negligible numerical differences.

Two experiments, IMP-04 and IMP-09, demonstrated sensitivity to numerical differences between dependency versions. These differences affected their threshold calculations but did not change their overall experimental conclusions.

## Verified Clean-Checkout Baseline

The first two independent clean-checkout baseline runs produced identical results.

| Metric | Clean-Checkout Result |
| --- | ---: |
| Precision | 49.96% |
| Recall | 100.00% |
| False Positive Rate | 10.41% |
| True Positives | 65,700 |
| True Negatives | 566,343 |
| False Positives | 65,808 |
| False Negatives | 0 |

These results remain consistent with the previously documented deterministic baseline of 50.03% precision, 100.00% recall, and 10.38% false-positive rate.

Small differences between dependency environments are documented in the project reports.

## Reproducibility Considerations

The project implements a fixed random seed of 42 and TensorFlow deterministic operations to improve consistency between repeated training runs.

However, deterministic operations do not guarantee identical numerical results across every software version or hardware environment.

Users should document their installed dependency versions when comparing experimental results.

The verified clean-checkout environment included:

| Dependency | Version |
| --- | --- |
| TensorFlow | 2.22.0 |
| NumPy | 2.5.5 |
| Pandas | 3.1.2 |
| Kaggle CLI | 2.2.5 |
| ASGL | 1.0.6 |

## Troubleshooting

Common setup issues include:

- Incorrect dataset directory structure.
- Missing Kaggle credentials.
- Incompatible ASGL versions.
- Missing generated model files.
- Missing reconstruction error artifacts.
- Numerical differences between dependency versions.

Refer to the Troubleshooting page for additional information.

## Related Documentation

- [Project Repository](https://github.com/Githuber1738/CIS-3370)
- [Project README](https://github.com/Githuber1738/CIS-3370/blob/main/README.md)
- [Project Dependencies](https://github.com/Githuber1738/CIS-3370/blob/main/requirements.txt)
- [Project Configuration](https://github.com/Githuber1738/CIS-3370/blob/main/config/config.yaml)
- [Project Task Log](https://github.com/Githuber1738/CIS-3370/blob/main/docs/TASKS.md)
- [Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [Troubleshooting](https://github.com/Githuber1738/CIS-3370/wiki/Troubleshooting)
- [Home](https://github.com/Githuber1738/CIS-3370/wiki)
