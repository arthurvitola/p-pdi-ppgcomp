# p-pdi-ppgcomp

The repository implements an end-to-end computer vision and digital image processing workflow built upon a custom 10-class fruit dataset (400 original $640 \times 640$ RGB images captured across two backgrounds and two viewing angles), progressing from acquisition and annotation through augmentation, histogram equalization, U-Net semantic segmentation, and multi-class classification.

---

## Interactive Notebooks (Google Colab)

| Step | Stage | Description | Colab |
| :--- | :--- | :--- | :---: |
| 01 | Dataset Acquisition & Exploration | .tar.gz extraction, metadata inspection, and per-class image montages (640x640 PNG). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arthurvitola/p-pdi-ppgcomp/blob/main/notebooks/step01_dataset.ipynb) |
| 02 | Data Annotation | YOLO bounding-box parsing and side-by-side original vs. annotated class montages. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arthurvitola/p-pdi-ppgcomp/blob/main/notebooks/step02_annotation.ipynb) |
| 03 | Data Augmentation | 3x dataset expansion (1,200 images) via logarithmic ($\alpha=5.0$), exponential ($\beta=2.5$), and $7 \times 7$ mean convolution filters. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arthurvitola/p-pdi-ppgcomp/blob/main/notebooks/step03_augmentation.ipynb) |
| 04 | Data Normalization | YCrCb luminance histogram equalization, class mean prototypes, mean histograms, and bin-wise variance analysis. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arthurvitola/p-pdi-ppgcomp/blob/main/notebooks/step04_normalization.ipynb) |
| 05 | Object Segmentation | Conversion of manual polygon labels ($\ge 50\%$ per class) to binary masks, U-Net training (BCE + Dice), and bounding-rectangle extraction. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arthurvitola/p-pdi-ppgcomp/blob/main/notebooks/step05_segmentation.ipynb) |
| 06 | Classification & Comparison | Stratified 80/10/10 evaluation comparing an RBF-SVM on bounding-box features (HSV, RGB, HOG, Hu moments) against YOLO11n-cls on full images via ROC curves. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/arthurvitola/p-pdi-ppgcomp/blob/main/notebooks/step06_classification.ipynb) |

---

## Dataset Archives (GitHub Releases)

Due to GitHub file size limits, the compressed dataset archives (.tar.gz) are hosted under [Releases](https://github.com/arthurvitola/p-pdi-ppgcomp/releases):

* fruit_dataset.tar.gz — Original 400 images (10 classes $\times$ 10 instances $\times$ 2 views V1/V2 $\times$ 2 backgrounds B/W), YOLO bounding-box labels, manual segmentation labels, and metadata.csv.
* augmented_dataset.tar.gz — 3x augmented dataset (1,200 images), preserved YOLO bounding-box annotations, and augmented_metadata.csv.
* normalized_dataset.tar.gz — Luminance-equalized dataset (400 images) and normalized_metadata.csv.

### Class Encoding

| class_id | Class Name | Original Images | Augmented Images (3x) |
| :---: | :--- | :---: | :---: |
| 0 | apple | 40 | 120 |
| 1 | banana | 40 | 120 |
| 2 | cherry | 40 | 120 |
| 3 | green_grape | 40 | 120 |
| 4 | lemon | 40 | 120 |
| 5 | mandarin_orange | 40 | 120 |
| 6 | orange | 40 | 120 |
| 7 | peach | 40 | 120 |
| 8 | plum | 40 | 120 |
| 9 | strawberry | 40 | 120 |
---

## Repository Structure

```text
├── notebooks/
│   ├── step01_dataset.ipynb
│   ├── step02_annotation.ipynb
│   ├── step03_augmentation.ipynb
│   ├── step04_normalization.ipynb
│   ├── step05_segmentation.ipynb
│   └── step06_classification.ipynb
├── fruit_dataset/
│   ├── fruit_dataset/              # 10 class subdirectories (<id>-<seq>-<V1|V2>-<B|W>.png)
│   ├── fruit_dataset_labels/       # YOLO bounding-box annotations (.txt)
│   ├── fruit_dataset_masks/        # Binary ground-truth masks (0/1 PNG)
│   ├── fruit_dataset_masks_labels/ # CVAT YOLO-seg polygon annotations (.txt)
│   └── metadata.csv
├── augmented_dataset/
│   ├── augmented_dataset/          # 3x expanded images (original, _log, _exp, _mean)
│   ├── augmented_dataset_labels/   # Propagated YOLO bounding-box annotations
│   └── augmented_metadata.csv
├── normalized_dataset/
│   ├── <class_name>/               # Y-channel histogram-equalized images
│   └── normalized_metadata.csv
└── README.md
