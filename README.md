# Arabic Sign Language Recognition

## Project Overview
This project aims to classify 32 Arabic sign language
letters using computer vision and deep learning.

## Datasets
- ASLAD-190K: 190,000 images.
- ArSL2018: 54,049 images.

## Revised Dataset Splits

| Split | Images |
|---|---:|
| Training | 135,989 |
| Validation | 38,011 |
| Excluded buffer | 16,000 |
| Frozen test | 54,049 |

A 500-image separation buffer was introduced to
reduce data leakage risk.

See DATA_CARD.md for dataset details, verification
procedures, and limitations.

## Methodology
- Image preprocessing: RGB, resizing and normalization.
- Pretrained ResNet18 feature extraction.
- Linear classification layer.
- Evaluation using accuracy, macro precision,
  macro recall and macro F1-score.

## Milestone Results

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Trivial baseline | 3.13% | 0.10% | 3.13% | 0.19% |
| ResNet18 (20 epochs) | 10.47% | 9.85% | 10.47% | 9.58% |
| ResNet18 (200 epochs) | 54.84% | 56.49% | 54.84% | 53.29% |

Experiments used 3,200 training images and
640 validation images.

These are validation results, not test results.

## Frozen Test Set

The ArSL2018 test set contains 54,049 images.
It remains unused for model training and evaluation.

SHA-256 of the frozen file list:

647e2e592bed2cf2ec5bdc6cb07bca6f1581eb467308ed714e96d11432ef359a

## How to Run

1. Download the datasets listed in DATA_CARD.md.
2. Place them in the ArabicSignLanguage folder.
3. Open VisionProject.ipynb using Google Colab.
4. Mount Google Drive.
5. Use the revised splits and baseline experiment cells.

## Next Steps

- Increase training dataset size.
- Apply data augmentation.
- Fine-tune ResNet18.
- Integrate MediaPipe.
- Implement Grad-CAM visualization.
- Evaluate the final model on the frozen test set.
- Measure real-time inference performance.

## Course

CpE 433 - Computer Vision
Kuwait University
Fall 2026
