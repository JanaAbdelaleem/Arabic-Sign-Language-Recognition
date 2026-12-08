# DATA CARD — Arabic Sign Language Recognition

Version: 1.0
Date: December 8, 2026
Course: CpE 433 — Computer Vision
Institution: Kuwait University

## 1. Summary

This project uses two publicly available Arabic Sign
Language datasets containing 244,049 labeled images
across 32 sign classes. ASLAD-190K is used for model
development, while ArSL2018 is reserved for testing.

## 2. Motivation and Task

The objective is to recognize isolated Arabic sign
language letters from hand gesture images. The system
receives an image and predicts one of 32 classes.

The intended application is an educational and
assistive sign recognition prototype.

## 3. Sources and Licenses

### ASLAD-190K
- Images: 190,000
- Version: 3
- License: CC BY 4.0
- Authors: Boulesnane, Bellil and Ghiri
- Source: https://data.mendeley.com/datasets/2fgpn5dwgc/3
- DOI: 10.17632/2fgpn5dwgc.3
- Related paper: https://doi.org/10.1007/s00521-024-10729-7

### ArSL2018
- Images: 54,049
- Version: 1
- License: CC BY 4.0
- Authors: Latif et al.
- Source: https://data.mendeley.com/datasets/y7pckrw6z2/1
- DOI: 10.17632/y7pckrw6z2.1

## 4. Collection Process

Both datasets were downloaded from their public
repositories. No additional images were collected
by the team during the milestone stage.

ASLAD-190K was collected using two signers and two
webcams under varied capture conditions.

ArSL2018 contains signs performed by approximately
40 or more participants according to its source
documentation.

## 5. Composition and Statistics

Both datasets contain the same 32 class names.

| Class | ASLAD-190K | ArSL2018 |
|---|---:|---:|
| ain | 5448 | 2114 |
| al | 5250 | 1343 |
| aleff | 5897 | 1672 |
| bb | 5380 | 1791 |
| dal | 5227 | 1634 |
| dha | 5995 | 1723 |
| dhad | 6326 | 1670 |
| fa | 6858 | 1955 |
| gaaf | 5630 | 1705 |
| ghain | 5850 | 1977 |
| ha | 6698 | 1592 |
| haa | 7092 | 1526 |
| jeem | 6456 | 1552 |
| kaaf | 6435 | 1774 |
| khaa | 6679 | 1607 |
| la | 5784 | 1746 |
| laam | 5510 | 1832 |
| meem | 5275 | 1765 |
| nun | 5760 | 1819 |
| ra | 5612 | 1659 |
| saad | 5723 | 1895 |
| seen | 5139 | 1638 |
| sheen | 5240 | 1507 |
| ta | 6166 | 1816 |
| taa | 6081 | 1838 |
| thaa | 6083 | 1766 |
| thal | 6805 | 1582 |
| toot | 6651 | 1791 |
| waw | 5977 | 1371 |
| ya | 6354 | 1722 |
| yaa | 5511 | 1293 |
| zay | 5108 | 1374 |
| Total | 190000 | 54049 |


The original datasets have unequal class frequencies.
Balanced subsets were used for the preliminary
baseline experiment.

## 6. Labeling Procedure

The original dataset annotations were retained.
Image labels were extracted from class folders and
compared against the original CSV annotations.

Verification results:
- Matching classes: 32
- ASLAD label mismatches: 0
- ArSL2018 label mismatches: 0
- Duplicate filenames within either dataset: 0

This verifies annotation consistency, but does not
constitute an independent semantic audit of every
hand gesture.

## 7. Preprocessing and Cleaning

The baseline preprocessing pipeline includes:
- Conversion to RGB.
- Resizing to 224 x 224 pixels.
- Conversion to PyTorch tensors.
- Normalization using ImageNet statistics.

No original images were deleted. A total of 16,000
images were excluded from the revised development
splits as a separation buffer.

## 8. Dataset Splits and Leakage Control

### Original development splits

| Split | Images |
|---|---:|
| Training | 152275 |
| Validation | 37725 |

Initially, consecutive images were grouped into
blocks of 100 before splitting.

Although no groups overlapped, a boundary audit
of 100 image pairs identified:
- 29 identical perceptual hashes.
- 59 potential near-duplicates.
- Average hash distance: 2.32.

### Revised splits

| Split | Images |
|---|---:|
| Training | 135989 |
| Validation | 38011 |
| Excluded buffer | 16000 |
| Frozen test | 54049 |

Each ASLAD class was sorted numerically and divided
into contiguous training and validation sections,
with a buffer of 500 image numbers excluded.

Verification of all 32 revised class boundaries:
- Minimum numerical separation: 501.
- Identical perceptual hashes: 0.
- Potential near-duplicates: 0.
- Average hash distance: 24.5.

### Cross-dataset leakage investigation

All 54,049 ArSL2018 filenames also occur in ASLAD-190K.

A comparison of 500 randomly selected matching
filename pairs using perceptual hashing found:
- Identical hashes: 0.
- Potential near-duplicates: 0.
- Average hash distance: 30.376.

These findings support reduced leakage risk but do
not establish complete image or signer independence.
An exhaustive duplicate search was not performed,
and signer/session IDs were unavailable in the
inspected metadata.

### Frozen test set

- Dataset: ArSL2018
- Images: 54,049
- Classes: 32
- Freeze date: December 8, 2026
- File list: Splits/test_set_files.txt
- Hash file: Splits/test_set_sha256.txt
- SHA-256: 647e2e592bed2cf2ec5bdc6cb07bca6f1581eb467308ed714e96d11432ef359a

The hash was verified against the saved file list.
It verifies the list rather than the image contents.
The test set has not been used for model training
or performance evaluation.

### Preliminary baseline experiment

The initial experiment used 3,200 training images
and 640 validation images from the original splits.

The pretrained ResNet18 linear-probe baseline
achieved 57.97% validation accuracy.

These results are preliminary and may be influenced
by the identified leakage risk. Baselines were subsequently rerun using the revised splits.

## 9. Known Gaps and Biases

- ASLAD-190K contains a limited number of signers.
- Class frequencies differ in the original datasets.
- Similar gestures may be difficult to distinguish.
- Lighting, camera and background differences may
  affect recognition.
- Signer-independent validation is not guaranteed.
- Continuous signing and regional sign variations
  are not adequately represented.

## 10. Privacy, Consent and Ethics

The project uses publicly released datasets under
their published licenses.

No additional participant data was collected by
the team. Original participant consent procedures
are the responsibility of the dataset providers
and have not been independently audited.

Identifiable personal information should not be
published by the team.

## 11. Intended Use and Limitations

The datasets are intended for research and education
in isolated Arabic sign language classification.

The system is not intended to replace professional
sign language interpreters or provide reliable
translation of continuous conversations.

## 12. Access and Versioning

Datasets are stored in the ArabicSignLanguage
Google Drive project folder.

The original data can be obtained through the
public dataset links listed above.

Revised split files:
- Splits/train_split_v2.csv
- Splits/val_split_v2.csv
- Splits/excluded_buffer.csv
- Splits/test_set_files.txt
- Splits/test_set_sha256.txt

The frozen test-set list must remain unchanged
throughout the remainder of the project.


## Updated Baseline Results

The baseline experiments were repeated using the revised
dataset splits and balanced subsets of 3,200 training
images and 640 validation images.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Trivial baseline | 3.13% | 0.10% | 3.13% | 0.19% |
| ResNet18 (20 epochs) | 10.47% | 9.85% | 10.47% | 9.58% |
| ResNet18 (200 epochs) | 54.84% | 56.49% | 54.84% | 53.29% |

The extended experiment achieved 99.91% training
accuracy and 54.84% validation accuracy, indicating
overfitting and limited generalization.

Future improvements include fine-tuning, data
augmentation, and increasing the training sample size.

The frozen test set remains unused for model evaluation.
