# Egyptian Hieroglyph Classification Across Writing Styles

## Project Overview

This project investigates the classification of Egyptian hieroglyphic symbols across different writing styles using handcrafted visual features and classical machine learning algorithms.

The main objective is to evaluate how effectively traditional machine learning models can recognize hieroglyphic symbols, particularly when tested on writing styles that were not included in the training data.

The project focuses on **Histogram of Oriented Gradients (HOG)** for feature extraction and compares multiple classical machine learning approaches.

## Research Question

To what extent can classical machine learning methods classify Egyptian hieroglyphs across diverse writing styles using handcrafted visual features?

## Dataset

- **Dataset:** MMM (Multi-Style Egyptian Hieroglyph Dataset).
- **Images:** Approximately 16,015.
- **Writing styles:** 10.
- **Classes:** 516 distinct labels in the downloaded version used in this project.

The dataset contains hieroglyphic images collected from different writing styles.



## Methodology

### 1. Image Preprocessing

The preprocessing pipeline includes:

1. Extracting class labels from image filenames.
2. Extracting writing-style labels from parent directory names.
3. Converting images to grayscale.
4. Resizing images to 64 × 64 pixels.
5. Normalizing pixel values to the range [0, 1].

### 2. Feature Extraction

**Histogram of Oriented Gradients (HOG)** is used to extract visual features representing the shapes and edge orientations of hieroglyphic symbols.

HOG configuration:

| Parameter | Value |
|---|---|
| Image size | 64 × 64 |
| Orientations | 9 |
| Pixels per cell | 8 × 8 |
| Cells per block | 2 × 2 |
| Feature vector size | 1,764 |

### 3. Machine Learning Algorithms

The project investigates classical machine learning algorithms:

- Linear Support Vector Machine (SVM)
- Decision Tree
- Random Forest (Bagging)

Principal Component Analysis (PCA) is also explored for dimensionality reduction.

No deep learning algorithms are used.

## Experimental Setup

Two evaluation protocols are considered.

### A. Stratified Random Split

- 80% training data.
- 20% testing data.
- Random state: 42.
- Stratification is used to preserve class proportions.

This experiment evaluates classification performance when training and testing samples may contain images from the same writing styles.

### B. Leave-One-Style-Out (LOSO)

In each fold:

1. One writing style is held out for testing.
2. The remaining writing styles are used for training.
3. Classes absent from the training set are excluded from the corresponding test fold.
4. The process is repeated for all 10 writing styles.

This protocol evaluates the ability of models to generalize to previously unseen writing styles.

Learned preprocessing operations, including scaling and PCA, are fitted on training data only within each fold to prevent data leakage.

## Evaluation Metrics

The following metrics are used:

- Accuracy
- Macro-F1 Score
- Weighted-F1 Score

Macro-F1 is particularly important because the dataset contains an imbalanced class distribution.

## Preliminary Experimental Results

### 1. Stratified Random Split

| Model | Accuracy | Macro-F1 |
|---|---:|---:|
| Linear SVM | 87.04% | 80.02% |
| Decision Tree | 49.39% | 21.58% |

The Linear SVM achieved substantially better performance than the single Decision Tree under the random split protocol.

### 2. Leave-One-Style-Out (LOSO)

| Model | Mean Accuracy | Mean Macro-F1 |
|---|---:|---:|
| Linear SVM | 59.74% | 34.53% |
| Linear SVM + PCA (90% variance) | 59.50% | 35.17% |
| Linear SVM + PCA (60 components) | 57.63% | 34.92% |

The results indicate a substantial performance drop when evaluating on unseen writing styles, highlighting the difficulty of cross-style hieroglyph classification.

The PCA experiments show only marginal changes in Macro-F1 compared with the HOG + Linear SVM baseline.

> Results are preliminary and may be updated as additional experiments are completed.

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Scikit-learn
- Scikit-image
- Matplotlib
- Pillow (PIL)



## Research Contribution

This project provides a systematic experimental investigation of handcrafted HOG features and classical machine learning algorithms for Egyptian hieroglyph classification.

A particular focus is placed on cross-style generalization, comparing conventional random evaluation with Leave-One-Style-Out validation to better understand the limitations of models when encountering unseen writing styles.

## Project Status

**Status:** Research and experimental evaluation in progress.

Additional ensemble learning experiments and final research documentation are being developed.

## Authors
# BISHOY NABIL ATTIA
# ABDELRHMAN EHAB
# ABDELRHMAN HESHAM

## Acknowledgments

We acknowledge the creators of the MMM dataset and the researchers whose work has contributed to Egyptian hieroglyph recognition.
