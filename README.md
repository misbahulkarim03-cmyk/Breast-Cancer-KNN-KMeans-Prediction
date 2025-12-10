# Breast Cancer Diagnosis Prediction using K-Nearest Neighbors (KNN) and K-Means Clustering

## Objective
The goal of this assignment was to classify breast cancer diagnoses into two categories, Malignant (M) and Benign (B), using both the unsupervised K-Means Clustering algorithm and the supervised K-Nearest Neighbors (KNN) classifier.

## Assignment Steps and Methodology

### 1. Data Preprocessing
* **Cleaning and Encoding:** The non-informative `id` column and the empty `Unnamed: 32` column were dropped. The `diagnosis` column was converted from text to numerical labels: Malignant (M) $\rightarrow$ **1** and Benign (B) $\rightarrow$ **0**.
* **Normalization:** Min-Max Normalization was applied to all feature columns, scaling the data to a range of $[0, 1]$.
* **Data Split:** The data was split into a $80\%$ Training set and a $20\%$ Testing set.

### 2. K-Means Clustering Results ($\mathbf{k=2}$)
K-Means Clustering was applied to the full dataset. The cross-tabulation comparing the true diagnosis ($\mathbf{y}$) with the cluster labels is below:

| True Diagnosis (y) | Cluster 0 | Cluster 1 |
| :---: | :---: | :---: |
| **0 (Benign)** | 348 | 9 |
| **1 (Malignant)** | 32 | 180 |

**Interpretation:** The clusters show a strong correspondence with the true diagnosis, confirming the data's inherent separability.

### 3. K-Nearest Neighbors (KNN) Classifier ($\mathbf{k=5}$)
A KNN classifier with $\mathbf{k=5}$ was trained and evaluated.

### 4. Model Evaluation Metrics
The model was evaluated on the $20\%$ test set:

| Metric | Score |
| :---: | :---: |
| **Accuracy** | 0.9649 |
| **Precision** | 1.0000 |
| **Recall** | 0.9149 |
| **F1-score** | 0.9556 |

**Conclusion:** The KNN model achieved a high level of performance, particularly a **Precision of $\mathbf{1.00}$** for the Malignant class, indicating high reliability in positive predictions.

---
**Submission:** The full code and execution results are contained in the attached Jupyter/Colab Notebook file.
