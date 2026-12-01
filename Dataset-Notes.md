
# Dataset Notes

## Dataset Overview

Project IDS Aegis uses the Kitsune Network Attack Dataset, specifically the OS Scan scenario, to reproduce the intrusion detection and explanation methods evaluated in the xNIDS research paper.

The OS Scan scenario was selected because it is the dataset used in the original xNIDS reference implementation for evaluating Kitsune.

## Dataset Source

The dataset was obtained through the Kaggle mirror of the Kitsune Network Attack Dataset.

- [Kitsune Dataset - Kaggle](https://www.kaggle.com/datasets/ymirsky/network-attack-dataset-kitsune)
- [Original xNIDS Repository](https://github.com/CactiLab/code-xNIDS)

Only the OS Scan feature and label files were required for this reproduction.

| File | Purpose |
| --- | --- |
| OS_Scan_dataset.csv | Contains the network traffic features |
| OS_Scan_labels.csv | Contains the corresponding classification labels |

## Dataset Characteristics

| Characteristic | Value |
| --- | --- |
| Total observations | 1,697,851 |
| Features per observation | 115 |
| Attack scenario | OS Scan |
| Total benign observations | 1,632,151 |
| Total attack observations | 65,700 |
| Benign label | 0 |
| Attack label | 1 |

The dataset contains precomputed statistical features representing network traffic behavior rather than raw packet contents.

## Feature Groups

The 115 features are organized into five traffic-channel groups.

| Feature Group | Number of Features |
| --- | --- |
| MAC-IP | 15 |
| IP | 15 |
| Jitter | 15 |
| IP-to-IP | 35 |
| Socket-to-Socket | 35 |
| Total | 115 |

These features represent network traffic statistics calculated across five time windows.

## Training and Testing Split

The dataset was divided chronologically to follow the experimental setup used in the original research.

| Dataset | Total Observations | Benign | Attack |
| --- | ---: | ---: | ---: |
| Training | 1,000,000 | 1,000,000 | 0 |
| Testing | 697,851 | 632,151 | 65,700 |
| Total | 1,697,851 | 1,632,151 | 65,700 |

The first one million observations were used to train the autoencoder. All training observations were benign, allowing the model to learn normal network behavior without using attack classification labels during training.

The remaining observations were used to evaluate the model's ability to detect anomalous traffic.

## Data Preprocessing

The preprocessing pipeline included:

- Loading the feature and label CSV files.
- Correcting the header-handling issue identified in the original reference implementation.
- Verifying that feature rows and classification labels aligned correctly.
- Applying RobustScaler and MinMaxScaler to normalize the feature values.
- Preparing the chronological training and testing datasets.

The scalers were fitted on combined training and testing features without using classification labels. This prevented extreme reconstruction errors caused by out-of-range test values. However, this approach exposes preprocessing to the test feature distribution and should be acknowledged as a methodological limitation.

The anomaly threshold was calculated using training reconstruction errors only.

## Dataset Limitations

One of the most significant findings of this project was the overlap between benign and malicious traffic during the attack period.

Because the training dataset contained only benign traffic occurring before the attack, the autoencoder was not exposed to benign traffic occurring alongside malicious activity.

Consequently, some legitimate network traffic during the attack period produced reconstruction errors similar to those of actual attacks. This contributed to the elevated false-positive rate observed during testing.

Additionally, the processed dataset does not contain raw source IP addresses, destination IP addresses, or MAC addresses. This limits the ability to investigate individual network entities or aggregate observations by device identity.

## Previous Dataset Considerations

NSL-KDD, CIC-DoS2017, and ODDS were considered during earlier coursework or project planning.

However, the final reproduction and improvement experiments focused exclusively on the Kitsune OS Scan dataset.

Results from previous datasets are not included in the final Kitsune performance evaluation.

## Related Documentation

- [Kitsune Replication Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Replication.md)
- [Kitsune Improvement Report](https://github.com/Githuber1738/CIS-3370/blob/main/Kitsune_Improvement.md)
- [Model Architecture](https://github.com/Githuber1738/CIS-3370/wiki/Model-Architecture)
- [Results](https://github.com/Githuber1738/CIS-3370/wiki/Results)
- [Home](https://github.com/Githuber1738/CIS-3370/wiki)
