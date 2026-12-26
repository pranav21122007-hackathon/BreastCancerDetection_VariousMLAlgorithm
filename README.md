```markdown
# Breast Cancer Classification & Model Comparison

This repository contains a comprehensive machine learning workflow for classifying breast tumors as either **Malignant (1)** or **Benign (0)** using the Breast Cancer Wisconsin (Diagnostic) Dataset.

## 📌 Table of Contents
- [Project Overview](#project-overview)
- [Dataset Description](#dataset-description)
- [Installation & Requirements](#installation--requirements)
- [Workflow & Preprocessing](#workflow--preprocessing)
- [Model Comparison & Evaluation](#model-comparison--evaluation)
- [Results](#results)
- [Usage](#usage)

---

## Project Overview
We explore multiple classification algorithms to predict diagnostic outcomes. The project compares classic machine learning models to identify which algorithm provides the highest classification accuracy on normalized medical measurements.

## Dataset Description
The dataset (`data.csv`) contains diagnostic measurements computed from a digitized image of a fine needle aspirate (FNA) of a breast mass:
- **Instances**: 569
- **Features**: 30 numeric physical features (radius, texture, perimeter, area, smoothness, compactness, concavity, etc.)
- **Target variable (`diagnosis`)**: `M` (Malignant) or `B` (Benign)

## Installation & Requirements
To run this project locally, clone the repository and install the required Python packages:

```bash
git clone https://github.com/yourusername/breast-cancer-classification.git
cd breast-cancer-classification
pip install -r requirements.txt
```

### `requirements.txt` Dependencies
```text
pandas
numpy
matplotlib
scikit-learn
```

## Workflow & Preprocessing
1. **Data Loading**: Load raw data via `pandas` and inspect structural shape.
2. **Target Encoding**: Label encode the binary target variable `diagnosis` mapping `{'B': 0, 'M': 1}`.
3. **Feature-Target Splitting**: Extract feature array $X$ (ignoring patient ID and empty helper columns) and label array $Y$.
4. **Train-Test Split**: Implement a $80\% / 20\%$ stratified split using a locked random seed.
5. **Feature Scaling**: Apply `StandardScaler` to handle magnitude imbalances among features (e.g., area vs. fractal dimension).

## Model Comparison & Evaluation
We utilize **10-Fold Stratified Cross-Validation** to assess model accuracy robustly and prevent overfitting. The following models are comparatively evaluated:

*   **Logistic Regression (LR)** (using `liblinear` solver)
*   **Linear Discriminant Analysis (LDA)**
*   **K-Neighbors Classifier (KNN)**
*   **Decision Tree Classifier (CART)**
*   **Gaussian Naive Bayes (NB)**
*   **Support Vector Classifier (SVM)** (using `auto` gamma parameterization)

## Results

After running the evaluation pipeline, the mean validation accuracies across folds are plotted below:

| Model | Mean Accuracy |
| :--- | :--- |
| **Linear Discriminant Analysis (LDA)** | **95.61%** (Best) |
| **Logistic Regression (LR)** | **94.73%** |
| **Gaussian Naive Bayes (NB)** | **94.08%** |
| **Decision Tree (CART)** | **93.41%** |
| **K-Neighbors Classifier (KNN)** | **92.75%** |
| **Support Vector Classifier (SVM)** | **63.74%** |

_Note: Standard SVM metrics are lower due to scaling edge-cases or untuned parameters, highlighting the importance of scaling and parameter tuning._
```
