# Setup Instructions

## Prerequisites

The following software and resources are required:

- Python
- Git
- Terminal or command-line interface
- Kaggle account and API credentials
- Sufficient memory and storage for the Kitsune dataset

## Step 1: Clone the Repository

```bash
git clone https://github.com/Githuber1738/CIS-3370.git
cd CIS-3370
```

## Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on macOS or Linux:

```bash
source .venv/bin/activate
```

For Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

## Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

The project uses the following primary Python libraries:

- Pandas
- NumPy
- Scikit-learn
- TensorFlow
- SciPy
- Matplotlib
- PyYAML
- Kaggle
- ASGL

ASGL is pinned to version 1.0.6 to maintain compatibility with the explanation implementation.

## Step 4: Download the Dataset

Configure Kaggle API credentials before downloading the required files.

```bash
kaggle datasets download -d ymirsky/network-attack-dataset-kitsune -f "OS Scan/OS_Scan_dataset.csv" --unzip -p data/kitsune/os_scan
```

```bash
kaggle datasets download -d ymirsky/network-attack-dataset-kitsune -f "OS Scan/OS_Scan_labels.csv" --unzip -p data/kitsune/os_scan
```

## Step 5: Verify Dataset Ingestion

```bash
python -m src.ingestion.kitsune
```

This verifies that the feature and label files load correctly.

## Step 6: Train and Evaluate the Model

```bash
python -m src.models.kitsune_autoencoder
```

This command trains the baseline autoencoder, saves the trained model, and displays evaluation metrics.

## Step 7: Generate Explanations

```bash
python -m src.explain.select_samples
python -m src.explain.run_explanation
```

These commands select representative detection samples and generate xNIDS-style feature explanations.

## Step 8: Generate Visualizations

```bash
python -m scripts.visualize_timeline
python -m scripts.visualize_comparison
python -m scripts.visualize_feature_importance
```

To generate the latent overlap visualization:

```bash
python -m src.models.kitsune_ensemble
python -m scripts.visualize_latent_overlap
```

## Step 9: Run the Inference Demonstration

```bash
python -m scripts.live_inference_demo
```

The demonstration displays model predictions and running evaluation metrics.

## Reproducibility Note

Dataset files and trained models are excluded from version control due to their size. They must be downloaded or regenerated locally.

The repository documents deterministic training improvements. A full clean-checkout reproducibility test on an untouched environment remains a separate verification task.