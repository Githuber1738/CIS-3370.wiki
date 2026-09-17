# Setup Instructions

## Prerequisites

- Python 3.10+ recommended (for TensorFlow 2.15 compatibility)
- Git
- (Optional) A Kaggle account + API token if pulling the dataset via the
  `kaggle` CLI package

## Clone the repo

```bash
git clone <repo-url>
cd <repo-name>
```

## Set up a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
```

## Install dependencies

```bash
pip install -r requirements.txt
```

Current `requirements.txt`:

```
pandas>=2.0
numpy>=1.24
pyarrow>=14.0
scikit-learn>=1.3
tensorflow>=2.15
matplotlib>=3.7
seaborn>=0.12
pyyaml>=6.0
requests>=2.31
jupyter>=1.0
kaggle>=1.6
```

- `pyarrow` — reading the dataset's `.parquet` files
- `tensorflow` — building/training the ODDS LSTM model
- `scikit-learn` — preprocessing, train/test splits, evaluation metrics
- `matplotlib` / `seaborn` — plots for results
- `pyyaml` — config file parsing (see `config/`)
- `kaggle` — optional, for pulling the dataset directly via Kaggle's API
- `jupyter` — for exploratory notebooks

## Repo structure

```
.
├── config/     # shared config (see below)
├── data/       # dataset files — gitignored, not committed (see below)
├── docs/       # write-ups, task delegation log, figures
├── scripts/    # download/setup scripts (e.g. download_cic_dos2017.sh)
├── src/        # ingestion/, preprocessing/, models/ (see below)
├── requirements.txt
├── README.md
└── .gitignore
```

`src/` is organized into:
- `src/ingestion/` — dataset loaders (per dataset)
- `src/preprocessing/` — encoding, scaling, class-imbalance handling
- `src/models/` — model implementations (ODDS/LSTM, etc.)

## Config

The shared project config (`config/config.yaml`) covers all datasets used
across the course, not just this capstone:

```yaml
data:
  nsl_kdd:
    dir: data/nsl_kdd
    train: KDDTrain+.txt
    test: KDDTest+.txt
    train_20pct: KDDTrain+_20Percent.txt
    test_21: KDDTest-21.txt
  kitsune:
    dir: data/kitsune
    scenario: null   # undecided — Kitsune is an open stretch goal
  cic_dos2017:
    dir: data/cic_dos2017
    file: cicdos2017.parquet

random_seed: 42
```

Our capstone's primary target only needs the `cic_dos2017` section. The
`nsl_kdd` section is kept as a reference/possible comparison baseline;
`kitsune` is undecided.

## Getting the dataset

CIC-DoS2017 is **not committed to the repo** (see root `.gitignore`).

1. Get a Kaggle API token (kaggle.com → Account → Create New API Token).
2. Run `scripts/download_cic_dos2017.sh` (pulls from the Kaggle mirror
   `dhoogla/cicdos2017`).
3. This places `cicdos2017.parquet` under `data/cic_dos2017/`, matching the
   config above.

See [[Dataset Notes]] for the dataset's schema and label breakdown.

## Running the project

No single entry-point script yet — `src/` is organized as separate modules
(`ingestion/`, `preprocessing/`, `models/`). This section will be filled in
once a training/pipeline script exists to tie them together.

## Troubleshooting

_(Log any setup issues the team hits here, and how they were resolved.)_