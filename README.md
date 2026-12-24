# What do image-based QR phishing detectors really learn?

Course project (MSc AI & Data Analytics, Palestine Ahliya University – Introduction to Deep Learning, guided research study).
Author: **[Ayat Ibrahim AbuSheikha]** · Supervisor: **[Dr.Hayitham Hijazi]**

**Question.** Does a CNN that classifies QR-code *images* as benign / malicious learn more than QR size and URL length? How robust is it to camera-like distortions and tiny pixel attacks that keep the code scannable?

**Short answer (main study, PhiUSIIL data).** On a test set matched on QR size and URL length, size-only and length-only models fall to chance (50.0 % / 51.0 %), the ResNet-18 models keep 66.9–67.7 % (95 % CI ≈ ±0.9), character counts reach 69.1 % and URL text 80.7 %. See `paper/` and `results/`.

## Run it in 3 steps
1. Open `notebooks/01_main_study_PhiUSIIL.ipynb` in Google Colab and choose **Runtime → Change runtime type → T4 GPU**.
2. Run all cells (**Runtime → Run all**). The data are downloaded inside Colab through the `ucimlrepo` package (UCI dataset id 967); nothing is stored on your computer and no URL is ever opened. A full run with the seed study takes about 3 hours; set `N_PER_CLASS = 5000` in the first cell for a 10-minute test.
3. Read the tables in `results/` and the figures in `figures/` (the notebook writes them there; the copies in this repository are from the run reported in the paper).

## Contents
| Path | What |
|---|---|
| `notebooks/01_main_study_PhiUSIIL.ipynb` | Main study (executed, with outputs). Data → QR images → baselines → ResNet-18 A/B + module CNN G → shortcut test → statistics → distortions → attacks → seeds |
| `notebooks/02_study_A_replication_HF_benchmark.ipynb` | Study A (first dataset, Hugging Face URL benchmark), used as external replication |
| `notebooks/03_study_A_scaling.ipynb` | Study A: effect of more training data on the over-fitting gap |
| `config.yaml` | All settings of the main run (also in the first notebook cell) |
| `results/*.csv` | Saved result tables of the main run |
| `figures/` | Figures of the main run |
| `paper/`, `poster/` | Paper (short and complete version) and A0 poster |
| `DATA.md` | Dataset dossier |
| `LIMITATIONS.md` | Limits, ethics, AI-assistance disclosure |
| `CONTRIBUTION_LOG.md` | Who did what (fill in) |

## Main results (set 3 = matched on QR size and URL length, n = 10,284)
| Model | Accuracy [95 % CI] | 3 seeds (mean ± std) |
|---|---|---|
| QR size only | 0.500 | – |
| URL length only | 0.510 | – |
| Character counts | 0.691 | – |
| URL text (TF-IDF) | 0.807 | – |
| A: ResNet-18 | 0.669 [0.660, 0.678] | 0.673 ± 0.004 |
| B: ResNet-18 + distortion training | 0.677 [0.668, 0.686] | 0.674 ± 0.003 |
| G: CNN on module matrix | 0.602 [0.593, 0.612] | 0.643 ± 0.035 |

## Reproducibility notes
* Colab T4, PyTorch + torchvision (ImageNet ResNet-18 weights), OpenCV (QR encoder/decoder), scikit-learn. GPU training is not bit-wise reproducible; the seed study quantifies this.
* Distortion and attack results use seed 0 only (1,000 and 500 images). Attacks are 10-step, white-box, non-adaptive.
* Trained weights are written by the notebook to `results/weights/` (not included here because of size).

## Citation and licences
Code: MIT (see `LICENSE`). **Check the licence of the PhiUSIIL dataset on its UCI page before publishing anything that redistributes data** – this repository does not redistribute it. External code and models used: OpenCV, PyTorch/torchvision ResNet-18 (ImageNet weights), scikit-learn, ucimlrepo. See `CITATION.cff` and the reference list of the paper.
