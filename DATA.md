# Dataset dossier

## Main study: PhiUSIIL Phishing URL dataset
* **Source:** UCI Machine Learning Repository, dataset id 967 (https://archive.ics.uci.edu/dataset/967), loaded in Colab with `ucimlrepo.fetch_ucirepo(id=967)`.
* **Owner / authors:** A. Prasad and S. Chandra. Paper: *Computers & Security*, art. 103545, 2024, doi 10.1016/j.cose.2023.103545. Donated March 2024.
* **Version / access date:** as served by UCI in December 2026 (no version tag).
* **Licence:** **to be confirmed by the author on the UCI page** before any redistribution. This repository contains no data.
* **One example =** one URL string with a binary label (source: 1 = legitimate, 0 = phishing; flipped to 1 = malicious in our code). 235,795 URLs: 134,850 legitimate, 100,945 phishing (42.8 % malicious).
* **Preprocessing:** drop scheme and leading `www.`, prefix `http://`; ASCII only, ≤150 characters; remove duplicates and URLs with both labels; sample 50,000 per class (random_state 0); draw QR codes (5×5 px/module, 57×57 canvas); keep only codes that decode to the same URL (99.6 % of both classes → 99,586 images).
* **Splits:** fold = MD5(host) mod 5 (no host shared between folds); train 59,454 / validation 20,152 / test 19,980. No URL and no test host occurs in training.
* **Known limits / bias:** benign and phishing URLs come from different sources, so text models may learn source style; labels come from public lists; URLs may be outdated; normalisation removes scheme / `www.` hints; QR images are synthetic renders of the URLs.
* **Safety:** only URL strings are used; URLs are never opened or visited.

## Study A (replication): Hugging Face `JPxxx/url-benchmark-dataset`
Apache-2.0 according to its dataset card (accessed December 2026); folds provided by the dataset; 50,000 URLs per class; 99,427 scan-verified images. Same pipeline.
