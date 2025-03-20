# 🛠️ Historial de Desarrollo del Proyecto

## LAOCOONTE: IDS para Detección de Anomalías en Tráfico de Red usando Autoencoder CNN 1D y One-Class SVM

---

## 📌 1. Introducción

### 🎯 Objetivo
Desarrollar un sistema eficiente de detección de anomalías en tráfico de red, con especial atención en **ataques DDoS**, combinando:

- **Autoencoder Convolucional (CNN 1D)** para extracción efectiva de representaciones latentes.
- **One-Class SVM (OCSVM)** para la detección de anomalías a partir de los embeddings generados por el autoencoder.

### 🚀 Motivación
- **Reducir falsos positivos**, evitando alarmas innecesarias.
- **Mejorar la detección de ataques críticos**, incrementando **precisión** y **recall**.

---

## 🛠️ 2. Fases del Proyecto

### 🔹 2.1 Selección y Procesamiento del Dataset

#### 📂 Dataset utilizado: **CICIDS2017**
- Tráfico de red etiquetado con eventos **benignos y maliciosos**.
- Preprocesamiento realizado:
  - **Eliminación de columnas irrelevantes** (IP de origen/destino, timestamps).
  - **Selección de características numéricas relevantes**.
  - **Normalización** con `MinMaxScaler`.

#### 🔄 División del dataset:
| Conjunto | Propósito |
|----------|----------|
| `X_train` | Entrenamiento del Autoencoder y OCSVM (*solo tráfico benigno*). |
| `X_val` | Validación y ajuste de hiperparámetros del Autoencoder. |
| `X_test, y_test` | Evaluación final del modelo completo. |

---

### 🔹 2.2 Diseño del Autoencoder CNN 1D (Iteraciones Detalladas)

#### ✅ **Versión inicial (v0)**
- **Arquitectura básica:** Capas `Conv1D` con mínima regularización.
- **Resultados:**
  - **PCA y t-SNE** mostraron **alta superposición** entre clases.
  - **Necesidad de ajustes** para mejorar la separabilidad.

📊 **Visualización PCA (v0)**
📊 **Visualización t-SNE (v0)**

---

#### ✅ **Versión 1 (v1)**
- **Mejoras introducidas:**
  - `BatchNormalization` y `Dropout (0.2)`.
  - **Activación `LeakyReLU`** para mejorar estabilidad.
- **Resultados:**
  - **Leve mejora en PCA**.
  - **t-SNE sin cambios significativos**.

📊 **Visualización PCA (v1)**
📊 **Visualización t-SNE (v1)**

---

#### ✅ **Versión 2 (v2)**
- **Cambios adicionales:**
  - **Aumento de la complejidad** con más capas.
  - **Dropout más alto** para mayor regularización.
- **Resultados:**
  - **PCA mostró separación mejorada**.
  - **t-SNE sin cambios notables**.

📊 **Visualización PCA (v2)**
📊 **Visualización t-SNE (v2)**

---

#### ✅ **Versión 3 (v3)**
- **Ajustes adicionales:**
  - **Dropout (0.3) fijo en todas las capas**.
  - **BatchNormalization en todas las capas**.
- **Resultados:**
  - **Agrupamiento más estable en PCA**.
  - **Persisten ligeras superposiciones**.

📊 **Visualización PCA (v3)**
📊 **Visualización t-SNE (v3)**

---

#### ✅ **Versión 4 (v4, versión actual)**
- **Mejoras clave:**
  - **Reducción de la dimensionalidad latente** (de `8` a `4`).
  - **Regularización `L2` en capas convolucionales** (`kernel_regularizer=l2(1e-4)`).
  - **Learning rate dinámico** (`ExponentialDecay + ReduceLROnPlateau`).
  - **Añadida métrica `SSIM`** para mejorar la evaluación de reconstrucción.
- **Resultados:**
  - **PCA v4:** Mejor separación hasta ahora.
  - **t-SNE v4:** Sin mejora significativa.
  - **Histograma de errores de reconstrucción** muestra diferencias más marcadas.

📊 **Visualización PCA (v4)**
📊 **Visualización t-SNE (v4)**
📊 **Histograma de errores de reconstrucción (v4)**

---

### 🔹 2.3 Evaluación Inicial del Autoencoder (v0)
**Métricas iniciales:**
| Métrica | Valor |
|---------|------|
| **Precision** | `86.8%` |
| **Recall** | `73.3%` |
| **F1-Score** | `79.5%` |
| **AUC-ROC** | `81.4%` |

**Problema detectado:** **Demasiados falsos positivos.**
**Decisión:** **Complementar con One-Class SVM para mejorar precisión.**

---

## 📊 3. Implementación del Pipeline Autoencoder + One-Class SVM

### 🏗️ **Idea central**
- **Usar embeddings latentes del Autoencoder** como input para el **One-Class SVM**.
- **OCSVM entrenado solo con tráfico normal**, para detectar desviaciones en el espacio latente.

### 📈 **Resultados híbridos iniciales**
| Métrica | Resultado |
|---------|----------|
| **Precisión en anomalías** | `99%` |
| **Recall** | `70%` |
| **F1-Score** | `82.1%` |
| **AUC-ROC** | `83.2%` |

📌 **Conclusión actual:**  
✔️ **Precisión excelente (99%)**,  
⚠️ **Recall aún mejorable (70%)**.

---

## 🔧 6. Estrategia Actual y Decisiones Pendientes

### 🎯 **Estrategia actualizada**
- **Optimización de OCSVM** mediante **búsqueda exhaustiva de hiperparámetros** (`nu`, `gamma`).
- **Seguimiento visual constante** con PCA, t-SNE y métricas de evaluación.
- **Reducción progresiva de la dimensionalidad latente** sin perder información crítica.

### 📝 **Próximos pasos**
✅ **Ajustar hiperparámetros de OCSVM** para maximizar recall.  
✅ **Validar resultados finales** con nuevas métricas.  
✅ **Implementar validación cruzada** para mayor robustez estadística.

---

## 🚩 7. Retos Pendientes Identificados
📌 **Aumentar recall sin perder precisión**.  
📌 **Optimizar visualización t-SNE** para mejor análisis del embedding.  
📌 **Garantizar robustez del modelo en distintos tipos de anomalías**.  

---

## 📅 8. Estado Actual del Proyecto (al 19/03/2025)
✅ **Autoencoder optimizado hasta versión 4**.  
✅ **One-Class SVM en proceso de ajuste fino**.  
✅ **Próximamente: Evaluación final del pipeline completo**.  

---

## 🖼️ 9. Galería Visual Resumida

| Versión | PCA | t-SNE | Observaciones |
|---------|------|------|--------------|
| **v0** | 📊 | 📊 | Separabilidad baja, ajustes necesarios. |
| **v1** | 📊 | 📊 | Leve mejora en PCA. |
| **v2** | 📊 | 📊 | PCA con mejor separación. |
| **v3** | 📊 | 📊 | Estabilidad mejorada. |
| **v4** | 📊 | 📊 | Mejor agrupación en PCA, aún retos en t-SNE. |

---

