<h1><span>Dataset Notes</span></h1><h2><span>Dataset Selection</span></h2><p><span>The final project uses the Kitsune Network Attack Dataset, specifically the OS Scan attack scenario.</span></p><p><span>This scenario was selected after reviewing the original xNIDS reference implementation, which uses the OS Scan dataset for its Kitsune evaluation.</span></p><h2><span>Dataset Source</span></h2><p><span>The dataset was obtained through the Kaggle mirror of the original Kitsune Network Attack Dataset.</span></p><p><a href="https://www.kaggle.com/datasets/ymirsky/network-attack-dataset-kitsune"><span>Download the Kitsune Dataset</span></a></p><p><span>Only the feature and label files required for the OS Scan scenario were downloaded.</span></p><ul><li><p><span>OS_Scan_dataset.csv</span></p></li><li><p><span>OS_Scan_labels.csv</span></p></li></ul><h2><span>Dataset Characteristics</span></h2>
Characteristic | Value
-- | --
Total observations | 1,697,851
Input features | 115
Benign observations | 1,632,151
Attack observations | 65,700
Classification type | Binary
Benign label | 0
Attack label | 1

<p><span>The training dataset contains only benign traffic, allowing the autoencoder to learn normal network behavior.</span></p><h2><span>Data Preprocessing</span></h2><p><span>The preprocessing pipeline includes:</span></p><ol start="1"><li><p><span>Loading the headerless feature dataset.</span></p></li><li><p><span>Assigning consistent feature names.</span></p></li><li><p><span>Loading binary classification labels.</span></p></li><li><p><span>Verifying that feature and label row counts match.</span></p></li><li><p><span>Applying RobustScaler and MinMaxScaler.</span></p></li><li><p><span>Separating training and testing observations chronologically.</span></p></li></ol><p><span>The team corrected a row-alignment issue identified in the original reference implementation by explicitly loading the feature file without a header.</span></p><p><span>The final baseline fits the scalers using combined training and testing features to prevent extreme numerical extrapolation. This introduces exposure to the test feature distribution and is acknowledged as a methodological limitation.</span></p><h2><span>Dataset Limitations</span></h2><p><span>The processed feature dataset does not contain raw source or destination IP addresses, MAC addresses, or packet-level identifiers.</span></p><p><span>Additionally, benign traffic occurring during the attack period exhibits statistical similarities to malicious traffic. This overlap makes distinguishing the two classes difficult for the evaluated models.</span></p><h2><span>Relevant Files</span></h2><ul><li><p><code><span>src/ingestion/kitsune.py</span></code></p></li><li><p><code><span>config/config.yaml</span></code></p></li><li><p><code><span>scripts/download_kitsune.sh</span></code></p></li></ul># Dataset Notes

## Dataset Selection

The final project uses the Kitsune Network Attack Dataset, specifically the OS Scan attack scenario.

This scenario was selected after reviewing the original xNIDS reference implementation, which uses the OS Scan dataset for its Kitsune evaluation.

## Dataset Source

The dataset was obtained through the Kaggle mirror of the original Kitsune Network Attack Dataset.

[[Download the Kitsune Dataset](https://www.kaggle.com/datasets/ymirsky/network-attack-dataset-kitsune)](https://www.kaggle.com/datasets/ymirsky/network-attack-dataset-kitsune)

Only the feature and label files required for the OS Scan scenario were downloaded.

- OS_Scan_dataset.csv
- OS_Scan_labels.csv

## Dataset Characteristics

| Characteristic | Value |
|---|---:|
| Total observations | 1,697,851 |
| Input features | 115 |
| Benign observations | 1,632,151 |
| Attack observations | 65,700 |
| Classification type | Binary |
| Benign label | 0 |
| Attack label | 1 |

## Feature Groups

Kitsune represents network traffic using statistical features calculated across multiple time windows.

| Feature Group | Number of Features |
|---|---:|
| MAC-IP | 15 |
| IP | 15 |
| Jitter | 15 |
| IP-to-IP | 35 |
| Socket-to-Socket | 35 |
| Total | 115 |

The processed dataset contains statistical representations of network behavior rather than raw packet information.

## Training and Testing Split

The dataset was divided chronologically to follow the experimental setup described in the xNIDS reference implementation.

| Dataset | Total Rows | Benign | Attack |
|---|---:|---:|---:|
| Training | 1,000,000 | 1,000,000 | 0 |
| Testing | 697,851 | 632,151 | 65,700 |

The training dataset contains only benign traffic, allowing the autoencoder to learn normal network behavior.

## Data Preprocessing

The preprocessing pipeline includes:

1. Loading the headerless feature dataset.
2. Assigning consistent feature names.
3. Loading binary classification labels.
4. Verifying that feature and label row counts match.
5. Applying RobustScaler and MinMaxScaler.
6. Separating training and testing observations chronologically.

The team corrected a row-alignment issue identified in the original reference implementation by explicitly loading the feature file without a header.

The final baseline fits the scalers using combined training and testing features to prevent extreme numerical extrapolation. This introduces exposure to the test feature distribution and is acknowledged as a methodological limitation.

## Dataset Limitations

The processed feature dataset does not contain raw source or destination IP addresses, MAC addresses, or packet-level identifiers.

Additionally, benign traffic occurring during the attack period exhibits statistical similarities to malicious traffic. This overlap makes distinguishing the two classes difficult for the evaluated models.

## Relevant Files

- `src/ingestion/kitsune.py`
- `config/config.yaml`
- `scripts/download_kitsune.sh`