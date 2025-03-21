# Appendix: Definition of Metrics and Evaluation Techniques

This appendix outlines the main metrics and techniques used in the development and evaluation of the **Autoencoder + One-Class SVM** anomaly detection system.

---

## Evaluation Metrics

### Precision
**Formula:**
Precision = TP / (TP + FP)

Indicates the proportion of instances classified as **anomalies** that are actually anomalies.

- **High precision:** Few *false positives (FP)* (low false alarms).
- **Low precision:** Many normal samples are mistakenly classified as anomalies.

---

### Recall (Sensitivity or True Positive Rate)
**Formula:**
Recall = TP / (TP + FN)

Measures how many **actual anomalies** were correctly detected.

- **High recall:** Few *false negatives (FN)*.
- **Low recall:** Many anomalies go undetected.

---

### F1-Score (Harmonic Mean of Precision and Recall)
**Formula:**
F1 = 2 * (Precision * Recall) / (Precision + Recall)

A balanced measure between **precision and recall**.

- **High F1-score:** Good balance between precision and recall.
- **Low F1-score:** Indicates that either one (or both) is low.

---

### AUC-ROC (Area Under the ROC Curve)
Evaluates the model’s ability to distinguish between normal and anomalous instances.

Interpretation of values:
- `0.5` → Random classification.
- `0.7-0.8` → Good model.
- `0.8-0.9` → Very good model.
- `0.9-1.0` → Excellent discrimination between normal and anomalous instances.

---

### Accuracy
**Formula:**
Accuracy = (TP + TN) / (TP + TN + FP + FN)

Measures the percentage of correct predictions, considering **both normal and anomalous instances**.

---

## Latent Space Analysis Techniques

### PCA (Principal Component Analysis)
PCA is a dimensionality reduction technique that transforms the data into a lower-dimensional space while preserving **maximum variance**.

---

### t-SNE (t-Distributed Stochastic Neighbor Embedding)
t-SNE is a dimensionality reduction technique that preserves local neighborhood relationships, helping to visualize data clustering in the latent space.

---

### Confusion Matrix
| Prediction vs Reality | Normal (Actual) | Anomaly (Actual) |
|----------------------|---------------|----------------|
| **Normal (Predicted)**  | TN (True Negative) | FN (False Negative) |
| **Anomaly (Predicted)** | FP (False Positive) | TP (True Positive) |

---

## Summary of Metrics and Techniques Used

| Metric / Technique | Purpose | Interpretation |
|------------------|-----------|----------------|
| **Precision** | Minimize false positives | How many detected anomalies are actually anomalies |
| **Recall** | Minimize false negatives | How many real anomalies are detected |
| **F1-Score** | Balance between precision and recall | Ideal when an equilibrium between both is needed |
| **AUC-ROC** | Evaluate class separation | A value close to 1 indicates better performance |
| **Accuracy** | Measure the overall correctness | Not always reliable in imbalanced datasets |
| **PCA** | Data visualization in 2D | Assesses separability in the latent space |
| **t-SNE** | Clustering of similar samples | Evaluates local organization of the data |

---
