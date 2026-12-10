# Data Card — Numerical Recognition

## 1\. Dataset Overview

Synthetic ASL Numbers is a synthetic image dataset used for single-image classification of numerical hand gestures from 1 to 10\. It is the numerical component of our Arabic Sign Language letter and American Sign Language number recognition project. The gestures represent American Sign Language (ASL), not Arabic Sign Language.

## 2\. Source and Ownership

- Publisher/account: Lexset (Kaggle).  
- Source: [https\://www\.kaggle.com/datasets/lexset/synthetic-asl-numbers](https://www.kaggle.com/datasets/lexset/synthetic-asl-numbers)  
- Collection method: downloaded from Kaggle; no original image collection by the project team.  
- License: Data files © Original Authors, as displayed on Kaggle. No specific open-source license is identified in the displayed notice. The dataset is used for an academic project; redistribution permission has not been established.

## 3\. Motivation and Intended Use

The numerical dataset replaces the word-recognition component of the project. It supports classification of static numerical hand gestures with numerical outputs displayed as 1–10.

## 4\. Data Format and Collection

Images are stored in class folders under `Train_Nums` and `Test_Nums`. The notebook accepts JPG, JPEG and PNG files. One inspected source image was RGB, 513 × 512 pixels; this does not establish the dimensions of every image. The dataset is synthetic; the exact generation procedure was not verified.

## 5\. Composition and Statistics

- Original numerical images, excluding Blank: 10,033 (9,033 training-source and 1,000 testing-source).  
- Final images after cleaning: 9,988.  
- Number of classes: 10\.

| Class | Training | Validation | Testing |
| :---- | ----: | ----: | ----: |
| 1 | 725 | 175 | 100 |
| 2 | 712 | 188 | 100 |
| 3 | 717 | 181 | 100 |
| 4 | 721 | 179 | 100 |
| 5 | 719 | 181 | 100 |
| 6 | 720 | 180 | 100 |
| 7 | 721 | 177 | 100 |
| 8 | 722 | 178 | 100 |
| 9 | 716 | 178 | 100 |
| 10 | 719 | 179 | 100 |
| Total | 7192 | 1796 | 1000 |

## 6\. Labeling Procedure

Existing folder names provide the labels. The Blank class was excluded. Numerical labels 1–10 are encoded as integers 0–9 by subtracting one. No manual relabeling is documented. Predicted class indices are mapped back to numerical labels 1–10.

## 7\. Preprocessing and Cleaning

- MD5 hashing identified 66 images involved in exact duplicates, including 33 extra copies, all in the original training partition. These extra copies were removed; no conflicting label groups were found.  
- Perceptual hashing (pHash), with Hamming distance ≤ 5, identified 12 potential train-test near-duplicate pairs. The corresponding 12 training images were removed, preserving the original test set.  
- Within the remaining training-source data, 109 potential near-duplicate pairs were detected and grouped using connected components: 8,895 groups, including 58 groups with multiple images.  
- Images are converted to RGB, resized to 224 × 224, converted to tensors and normalized using ImageNet mean \[0.485, 0.456, 0.406\] and standard deviation \[0.229, 0.224, 0.225\]. The same transformations are used for all splits. No augmentation is defined in the supplied notebook.

## 8\. Dataset Splits and Leakage Control

The original test partition was retained. The cleaned training-source partition was divided using StratifiedGroupKFold (5 folds, shuffle enabled, seed 42), keeping similar-image groups together.

- Training: 7,192 images.  
- Validation: 1,796 images.  
- Testing: 1,000 images (100 per class).  
- Exact hash overlap: train–validation \= 0; train–test \= 0; validation–test \= 0\.  
- Training–validation group overlap \= 0\.

These checks reduce leakage risk but do not guarantee the absence of all visually similar images or shared synthetic generation assets.

### Frozen Test Set

- File list: `Splits/Numbers/test_set_files.txt`.  
- Hash file: `Splits/Numbers/test_set_sha256.txt`.  
- SHA-256 of the sorted relative-path file list: `c36490ea9106631f34740efe156652e8eb907a7af4926bd5b24de88c1460c229`.  
- The notebook reported successful freezing. This hash identifies the file list, not the image bytes.  
- The test set is reserved for final evaluation, not training or hyperparameter tuning.

## 9\. Known Gaps and Biases

Synthetic images may not represent real camera conditions, natural hand variation, occlusions, lighting or backgrounds. Diversity of hand appearances and generation assets has not been quantified. ASL numerical gestures may differ from Arabic Sign Language numerical gestures. Real-world and Arabic-sign generalization are not established. The dataset excludes zero and Blank, and does not cover dynamic signs or multi-digit sequences.

## 10\. Privacy, Consent and Ethics

The dataset is described as synthetic. No direct collection from human participants by the project team is documented. The original generation assets, consent arrangements (if applicable) and license terms have not been independently verified. The model should not be presented as a complete Arabic Sign Language interpreter.

## 11\. Access, Distribution and Maintenance

The original dataset is available through the Kaggle source above, subject to the original authors’ rights. Split manifests are saved as `train.csv`, `val.csv` and `test.csv` in `Splits/Numbers/` in Google Drive. The frozen list and hash should be committed to the project repository; repository upload has not been verified. This card is intended to be merged with the letter-recognition data card without overwriting it prematurely.

## 12\. Contact and Version

- Maintainer: Modhawi Alotaibi.  
- Version: 1.0.  
- Documentation basis: `numerical_recognition(1).ipynb`, including saved outputs from dataset preparation and split verification.&nbsp;
- the ipynb file still in progress......
