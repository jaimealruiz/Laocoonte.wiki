# Project Development History

---

## 1. Introduction

### Objective
Develop an efficient anomaly detection system for network traffic, focusing primarily on **DDoS attacks**, by combining:

- **CNN-based Autoencoder (1D CNN)** to extract meaningful latent representations.
- **One-Class SVM (OCSVM)** for anomaly detection based on latent embeddings.

### Motivation
- **Minimize false positives**, avoiding unnecessary alerts.
- **Boost accuracy in detecting critical threats**, enhancing both **precision** and **recall**.

---

## 2. Project Phases

### 2.1 Dataset Selection and Processing

#### Dataset: **CICIDS2017**
- Network traffic labeled as **benign or malicious**.
- **Preprocessing steps:**
  - Removed irrelevant features (IP addresses, timestamps).
  - Selected relevant numerical features.
  - Normalized features using `MinMaxScaler`.

#### Data Splits:
| Subset              | Purpose                                             |
|---------------------|-----------------------------------------------------|
| **X_train**         | Training Autoencoder & OCSVM *(benign traffic only)*|
| **X_val**           | Hyperparameter tuning and validation                |
| **X_test, y_test**  | Final performance evaluation                        |

---

### 2.2 CNN Autoencoder Iterations (Detailed)

#### **Version 0 (Baseline)**
- Simple CNN with minimal regularization.
- PCA and t-SNE visualizations showed high overlap between classes.

**[PCA (v0)](./results/cae+ocsvm/PCA_ae_v0.png)**  
**[t-SNE (v0)](./results/cae+ocsvm/t-SNE_ae_v0.png)**  

#### 🔵 **Version 1**
- Added `BatchNormalization`, `Dropout (0.2)`, and `LeakyReLU`.
- Slight PCA improvement, negligible impact on t-SNE.

**[PCA (v1)](./results/cae+ocsvm/PCA_ae_v1.png)**  
**[t-SNE (v1)](./results/cae+ocsvm/t-SNE_ae_v1.png)**  

#### 🔵 **Version 2**
- Increased complexity (more layers, higher dropout rate).
- Improved PCA separation; t-SNE stable.

**[PCA (v2)](./results/cae+ocsvm/PCA_ae_v2.png)**  
**[t-SNE (v2)](./results/cae+ocsvm/t-SNE_ae_v2.png)**  

#### 🔵 **Version 3**
- Uniform dropout (0.3), full `BatchNormalization`.
- Stable PCA clusters; minor overlap remains.

**[PCA (v3)](./results/cae+ocsvm/PCA_ae_v3.png)**  
**[t-SNE (v3)](./results/cae+ocsvm/t-SNE_ae_v3.png)**  

#### **Version 4 (Optimized Current Version)**
- Reduced latent space dimensions (`8 → 4`).
- Added `L2 regularization` (`kernel_regularizer=l2(1e-4)`).
- Implemented dynamic learning rate (`ExponentialDecay`, `ReduceLROnPlateau`).
- Monitored reconstruction with `SSIM`.

**[PCA (v4)](./results/cae+ocsvm/PCA_ae_v4.png)**  
**[t-SNE (v4)](./results/cae+ocsvm/t-SNE_ae_v4.png)**  
**[Reconstruction Error Histogram (v4)](./results/cae+ocsvm/histograma_errores_reconstruc_v4.png)**  

---

### 2.3 Initial Autoencoder Evaluation (v0)
| Metric     | Result |
|------------|--------|
| Precision  | 86.8%  |
| Recall     | 73.3%  |
| F1-Score   | 79.5%  |
| AUC-ROC    | 81.4%  |

- **Issue:** High false-positive rate.
- **Decision:** Incorporate One-Class SVM for improvement.

---

## 3. Autoencoder + One-Class SVM Pipeline

### Implementation Strategy
- Latent embeddings from the Autoencoder fed into OCSVM.
- OCSVM trained exclusively on normal data, to detect deviations in the latent space.

### Initial Hybrid Results
| Metric              | Result |
|---------------------|--------|
| Precision (anomaly) | 99%    |
| Recall              | 70%    |
| F1-Score            | 82.1%  |
| AUC-ROC             | 83.2%  |

- **Conclusion:** High precision but recall needed improvement.

---

## 4. Hyperparameter Optimization (OCSVM)

Performed exhaustive grid search for optimal (`nu`, `gamma`).

#### Best Hyperparameters:
- **nu:** `0.05`
- **gamma:** `scale`

### Final Optimized Results:
| Metric                | Result |
|-----------------------|--------|
| Precision             | 98%    |
| Recall                | 73%    |
| F1-Score              | 84%    |
| AUC-ROC               | 0.8389 |
| Accuracy              | 77%    |

### Final Confusion Matrix:
|                    | Normal (actual) | Anomaly (actual) |
|--------------------|-----------------|------------------|
| Normal (predicted) | 61,707 (TN)     | 68,585 (FN)      |
| Anomaly (predicted)| 3,303 (FP)      | 184,087 (TP)     |

---

## 5. Next Steps & Strategy
- **Further optimization** to maximize recall.
- Validate using **cross-validation** for robustness.
- Consider **ensemble methods** to enhance performance.

---

## 6. Remaining Challenges
- Increase recall without sacrificing precision.
- Improve interpretability with optimized t-SNE visualizations.
- Test robustness against diverse anomalies.

---

## 7. Current Project Status (as of March 19, 2025)
- Autoencoder optimized up to **version 4**.
- OCSVM fully optimized.
- Comprehensive pipeline evaluation completed successfully.

---

## 8. Visualization Gallery (Summary)

| Version | PCA | t-SNE | Reconstruction | Comments |
|---------|-----|-------|----------------|----------|
| **v0**  | 📊  | 📊    |                | Baseline: High overlap |
| **v1**  | 📊  | 📊    |                | Slight PCA improvement |
| **v2**  | 📊  | 📊    |                | Good PCA separation |
| **v3**  | 📊  | 📊    |                | Increased stability |
| **v4**  | 📊  | 📊    | 📊             | Best latent representation |

---

_Last updated: March 19, 2025._
