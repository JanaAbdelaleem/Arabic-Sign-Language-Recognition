# DATA CARD — Arabic Sign Language Number Recognition

**Version:** 1.0  **Date:** December 10, 2026  **Course:** CpE 433 — Computer Vision  **Institution:** Kuwait University
**Notebook:** `numerical_recognition.ipynb`

> Items marked **[TODO]** could not be found in the notebook and must be filled in by the team (source, license, collection details).

## 1. Summary

This dataset contains 10,033 labeled hand-sign images of the numbers 1–10 in Arabic Sign Language (10 classes). After removing 33 exact duplicates and 12 near-duplicates, 9,988 images remain, split into training (7,192), validation (1,796) and a frozen test set (1,000).

## 2. Motivation and Task

The goal is to recognize isolated Arabic Sign Language number signs from a single hand-gesture image. The model receives one RGB image and predicts one of 10 classes (1–10).

The intended application is an educational and assistive prototype, used alongside the team's Arabic Sign Language letter recognizer.

## 3. Sources and Licenses

| Field | Value |
|---|---|
| Dataset name | **[TODO]** (stored locally as `digits in sign language/archive-2`) |
| Version | **[TODO]** |
| License | **[TODO]** (e.g., CC BY 4.0, check the source page) |
| Authors | **[TODO]** |
| Source link | **[TODO]** |
| Parts used | `Train_Nums/` and `Test_Nums/`, classes `1`–`10` only |
| Parts not used | `Blank` class folder (no sign) and `numbers.jpg` (reference chart) |

The `Blank` class was excluded because the task is to recognize number signs only.

## 4. Collection Process

All images were downloaded from a public repository. The team did not collect any new images.

- Capture devices, number of signers, backgrounds and lighting: **[TODO from source documentation]**
- Signer/session IDs are **not available** in the downloaded files.

## 5. Composition and Statistics

- **Image format:** RGB JPEG/PNG. A sampled image is 513 × 512 px. Sizes were not checked for the whole dataset.
- **Balance:** The classes are almost balanced (894–900 training images per class after cleaning). Accuracy is a reasonable main metric, but macro F1 and per-class recall will also be reported.

| Class | Original train | Original test | Final train | Final val | Final test |
|---|---|---|---|---|---|
| 1 | 900 | 100 | 725 | 175 | 100 |
| 2 | 900 | 100 | 712 | 188 | 100 |
| 3 | 916 | 100 | 717 | 181 | 100 |
| 4 | 900 | 100 | 721 | 179 | 100 |
| 5 | 900 | 100 | 719 | 181 | 100 |
| 6 | 901 | 100 | 720 | 180 | 100 |
| 7 | 916 | 100 | 721 | 177 | 100 |
| 8 | 900 | 100 | 722 | 178 | 100 |
| 9 | 900 | 100 | 716 | 178 | 100 |
| 10 | 900 | 100 | 719 | 179 | 100 |
| **Total** | **9,033** | **1,000** | **7,192** | **1,796** | **1,000** |

## 6. Labeling Procedure

The team kept the original labels. Each image's label comes from the name of its class folder (`1`–`10`). The team did not relabel any images.

Quality checks:

- MD5 check on exact duplicates: **0** groups with conflicting labels (no identical image had two different labels).
- 12 near-duplicate train–test pairs were inspected visually (notebook Cell 15).
- This is a consistency check. It is not an independent audit of whether each gesture is correct.

## 7. Preprocessing and Cleaning

| Step | Method | Result |
|---|---|---|
| Exact duplicates | MD5 file hash | 66 images in duplicate groups, all in training. **33 extra copies removed** (classes 3, 6, 7). 10,033 → 10,000 |
| Train–test near-duplicates | Perceptual hash (`imagehash.phash`), Hamming distance ≤ 5 | **12 pairs** found. The 12 training images were removed and the test set was left unchanged. 10,000 → 9,988 |
| Within-training near-duplicates | pHash, distance ≤ 5 | **109 pairs** were kept and grouped (see Section 8) |

Model input pipeline: convert to RGB → resize to 224 × 224 → tensor → ImageNet normalization (mean 0.485/0.456/0.406, std 0.229/0.224/0.225). No augmentation is used in the baseline. The original files were not deleted. Removals are applied only in the split CSVs.

## 8. Dataset Splits and Leakage Control

- **Test set:** The dataset's original `Test_Nums` folder (1,000 images, 100 per class), unchanged.
- **Train / validation:** `Train_Nums` was split with `StratifiedGroupKFold` (5 folds, `shuffle=True`, seed 42). The first fold became validation, giving about an 80/20 split.
- **Split unit:** Near-duplicate group. The 109 within-training pairs were linked into connected components, giving 8,895 groups, 58 of which contain more than one image. Each group stays in a single split, so similar images cannot appear in both training and validation.

Leakage checks (Cell 20):

| Check | Result |
|---|---|
| Train–val exact-hash overlap | 0 |
| Train–test exact-hash overlap | 0 |
| Val–test exact-hash overlap | 0 |
| Train–val group overlap | 0 |
| Train–test near-duplicates (pHash ≤ 5) after cleaning | 0 (12 removed) |

**Limitation:** Signer IDs are not available, so the split cannot be checked as **signer-independent**. The same person may appear in training, validation and test sets. Near-duplicates were only checked at pHash distance ≤ 5, so more distant near-duplicates may remain.

**Frozen test set**

| Field | Value |
|---|---|
| Images / classes | 1,000 / 10 |
| Freeze date | December 10, 2026 **[confirm date of first freeze]** |
| File list | `Splits/Numbers/test_set_files.txt` (sorted relative paths) |
| Hash file | `Splits/Numbers/test_set_sha256.txt` |
| SHA-256 | `c36490ea9106631f34740efe156652e8eb907a7af4926bd5b24de88c1460c229` |

The notebook checks the saved list against the current split on every run and raises an assertion error if they differ. The hash covers the file list, not the image contents. The test set has not been used for training or model selection.

**Preliminary baseline (validation set)**

| Model | Val. accuracy |
|---|---|
| Majority class ("1") | 9.74% |
| Frozen ResNet18 (ImageNet), linear probe, Adam lr 0.001, batch 32, 10 epochs, Tesla T4 | **[TODO: training run not completed in the saved notebook]** |

## 9. Known Gaps and Biases

- The number of signers is unknown and may be small, so the model may not generalize to new signers' hand shapes, skin tones or signing styles.
- Backgrounds, lighting and camera variety are not documented. **[TODO: describe after viewing samples]**
- The test set comes from the same source as the training data, so it measures in-distribution performance, not real-world use.
- Some numbers have similar hand shapes and may be confused with each other.
- Only static numbers 1–10 are covered. Zero, multi-digit numbers, motion-based signs and regional variants are not included.
- 109 near-duplicate pairs within training suggest burst or video-like capture, so the effective dataset size is smaller than 8,988.

## 10. Privacy, Consent and Ethics

The team uses a publicly released dataset under its published license. **[TODO: confirm license]** The images show hands and may show parts of signers' bodies or faces. **[TODO: check samples]** The team did not collect any new participant data. Consent was the responsibility of the original dataset creators and was not independently audited. The team will not publish any identifiable images beyond the sample figures.

## 11. Intended Use and Limitations

**Suitable for:** research and teaching on classifying isolated Arabic Sign Language numbers (1–10).

**Not suitable for:** replacing a professional interpreter, translating continuous signing, recognizing multi-digit or motion-based numbers, or claiming signer-independent performance.

## 12. Access and Versioning

- **Storage:** Google Drive, `MyDrive/ArabicSignLanguage/digits in sign language/archive-2/`
- **Original data:** **[TODO: public link]**
- **Split files** (`MyDrive/ArabicSignLanguage/Splits/Numbers/`): `train.csv`, `val.csv`, `test.csv`, `test_set_files.txt`, `test_set_sha256.txt`
- **Reproducibility:** seed 42, pHash threshold 5, `StratifiedGroupKFold(n_splits=5)`
- **Model checkpoint path:** `MyDrive/ArabicSignLanguage/Models/Numbers/numbers_frozen_resnet18.pth`

The frozen test-set list must not change for the rest of the project.
