# SeaSentinel

**Intelligent Fishing Activity Detection & Maritime Trajectory Analytics**

SeaSentinel is a dual-branch hybrid machine learning system (**STAG-Net 25% + Sequence-Level XGBoost 75%**, threshold `0.232277`) designed to detect vessel fishing activity from AIS trajectory sequences across four fishing gear types (`trawlers`, `trollers`, `pole_and_line`, and `purse_seines`).

---

## Repository Contents

| File / Folder | Description |
| --- | --- |
| [`SeaSentinel Dashboard.html`](SeaSentinel%20Dashboard.html) | Standalone offline interactive web dashboard (Overview, Fleet Registry, Trajectory Map, Operations, Benchmarks, Simulator, and Power BI views). |
| [`SeaSentinalHybrid.ipynb`](SeaSentinalHybrid.ipynb) | Main Google Colab notebook for dataset auditing, STAG-Net & Sequence XGBoost training/inference, ensemble evaluation, and artifact export. |
| [`preprocessing.ipynb`](preprocessing.ipynb) | Preprocessing & feature engineering notebook that converts raw gear CSVs into sequence-ready train/test `.parquet` datasets and scalers. |
| [`Files.to.be.uploaded.zip` (Release v1.0.0)](https://github.com/SyedGMohammed75/SeaSentinel/releases/tag/v1.0.0) | Required input datasets, trained models, and scalers needed to run `SeaSentinalHybrid.ipynb` (hosted in GitHub Releases due to GitHub's 100 MB file limit). |

---

## Important: Setup Before Running `SeaSentinalHybrid.ipynb`

> [!IMPORTANT]
> **Before running any cell in `SeaSentinalHybrid.ipynb`**, download [`Files.to.be.uploaded.zip`](https://github.com/SyedGMohammed75/SeaSentinel/releases/download/v1.0.0/Files.to.be.uploaded.zip) from the [v1.0.0 Release](https://github.com/SyedGMohammed75/SeaSentinel/releases/tag/v1.0.0) and **extract/upload all 10 files inside it directly into `/content/`** (for example, in Google Colab's root `/content/` directory — **not** nested inside a subfolder).

### Quick Setup in Google Colab

Run this cell first in Colab before running any cell in `SeaSentinalHybrid.ipynb`:

```python
!wget -O /content/Files.to.be.uploaded.zip https://github.com/SyedGMohammed75/SeaSentinel/releases/download/v1.0.0/Files.to.be.uploaded.zip
!unzip -j -o /content/Files.to.be.uploaded.zip -d /content/
```

Or download [`Files.to.be.uploaded.zip`](https://github.com/SyedGMohammed75/SeaSentinel/releases/download/v1.0.0/Files.to.be.uploaded.zip), unzip it locally, and upload these 10 files directly to `/content/`:

- **Preprocessed splits:**
  - `train.parquet`
  - `test.parquet`
- **Raw AIS gear CSVs:**
  - `pole_and_line.csv`
  - `purse_seines.csv`
  - `trawlers.csv`
  - `trollers.csv`
- **Pretrained models & scalers:**
  - `SeaSentinel_Final_STAG_Net.keras`
  - `SeaSentinel_Final_XGBoost_Model.json`
  - `SeaSentinel_Final_Scaler.pkl`
  - `scaler.pkl`

---

## Viewing the Dashboard

`SeaSentinel Dashboard.html` is completely self-contained and runs offline:

1. Download or clone the repository.
2. Double-click `SeaSentinel Dashboard.html` (or open it in Chrome, Edge, or Firefox).

---

## Evaluation Summary (Held-Out Test Set)

Evaluated on **32,651** 10-step AIS sequences across **15** test vessels using the paper component-score blend (`0.25 × STAG-Net + 0.75 × Sequence XGBoost`, threshold `0.232277`):

| Metric | Score |
| --- | --- |
| Accuracy | 92.58% |
| Precision | 72.17% |
| Recall | 97.62% |
| F1-Score | 82.99% |
| Balanced Accuracy | 94.52% |
| ROC-AUC | 97.97% |
| PR-AUC | 88.82% |

---

## Disclaimer

Fishing prediction does **not** constitute proof of illegal fishing. Vessel legal status in the dataset is `Unknown / Unverified` — physical fishing maneuver predictions require verified EEZ jurisdictional, licensing, and quota records for compliance assessment.
