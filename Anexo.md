# 📑 Anexo: Definición de Métricas y Técnicas de Evaluación

Este anexo recoge las principales métricas y técnicas utilizadas en el desarrollo y evaluación del sistema de detección de anomalías basado en **Autoencoder + One-Class SVM**.

---

## 📊 Métricas de Evaluación

### 🔹 Precisión (Precision)
**Fórmula:**
Precision = TP / (TP + FP)


Indica la proporción de instancias clasificadas como **anomalías** que realmente lo son.

- **Alta precisión:** Pocos *falsos positivos (FP)* (bajas alarmas falsas).
- **Baja precisión:** Muchas muestras normales clasificadas erróneamente como anomalías.

---

### 🔹 Recall (Sensibilidad o Tasa de Verdaderos Positivos)
**Fórmula:**
Recall = TP / (TP + FN)


Mide cuántas **anomalías reales** han sido detectadas correctamente.

- **Alto recall:** Pocos *falsos negativos (FN)*.
- **Bajo recall:** Muchas anomalías pasan desapercibidas.

---

### 🔹 F1-Score (Media Armónica de Precision y Recall)
**Fórmula:**
F1 = 2 * (Precision * Recall) / (Precision + Recall)


Es una medida equilibrada entre **precisión y recall**.

- **Alto F1-score:** Buen balance entre precisión y recall.
- **Bajo F1-score:** Indica que uno de los dos valores (o ambos) es bajo.

---

### 🔹 AUC-ROC (Área Bajo la Curva ROC)
Evalúa la capacidad del modelo para distinguir entre normales y anomalías.

Valores interpretativos:
- `0.5` → Clasificación aleatoria.
- `0.7-0.8` → Buen modelo.
- `0.8-0.9` → Muy buen modelo.
- `0.9-1.0` → Excelente discriminación entre normales y anomalías.

---

### 🔹 Accuracy (Exactitud)
**Fórmula:**
Accuracy = (TP + TN) / (TP + TN + FP + FN)


Mide el porcentaje de predicciones correctas considerando **normales y anomalías**.

---

## 🔬 Técnicas de Análisis del Espacio Latente

### 📌 PCA (Análisis de Componentes Principales)
PCA es una técnica de reducción de dimensionalidad que transforma los datos a un espacio de menor dimensión manteniendo la **máxima varianza posible**.

---

### 📌 t-SNE (t-Distributed Stochastic Neighbor Embedding)
t-SNE es una técnica de reducción de dimensionalidad que mantiene relaciones de vecindad local, ayudando a visualizar agrupaciones de datos en el espacio latente.

---

### 📌 Matriz de Confusión
| Predicción vs Realidad | Normal (Real) | Anomalía (Real) |
|------------------------|--------------|----------------|
| **Normal (Predicho)**  | TN (True Negative) | FN (False Negative) |
| **Anomalía (Predicho)**| FP (False Positive) | TP (True Positive) |

---

## 🎯 Resumen de Métricas y Técnicas Utilizadas

| Métrica / Técnica | Propósito | Interpretación |
|------------------|-----------|----------------|
| **Precisión** | Minimizar falsos positivos | Cuántas anomalías detectadas son realmente anomalías |
| **Recall** | Minimizar falsos negativos | Cuántas anomalías reales son detectadas |
| **F1-Score** | Balance entre precisión y recall | Ideal cuando se necesita un equilibrio entre ambos |
| **AUC-ROC** | Evaluar discriminación entre clases | Un valor cercano a 1 indica mejor rendimiento |
| **Accuracy** | Medir el porcentaje total de aciertos | No siempre es fiable en datasets desbalanceados |
| **PCA** | Visualización de datos en 2D | Evalúa la separabilidad en el espacio latente |
| **t-SNE** | Agrupación de muestras similares | Evalúa la organización local de los datos |

---
