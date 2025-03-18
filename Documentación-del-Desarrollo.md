# LAOCOONTE: IDS para Detección de Anomalías en Tráfico de Red basado en Autoencoder y One-Class SVM

## 1. Introducción
Este proyecto tiene como objetivo la detección de anomalías en tráfico de red, con especial interés en ataques tipo DDoS. Se ha diseñado un sistema basado en **Autoencoder con capas convolucionales** para extraer características útiles y posteriormente clasificar las anomalías utilizando un clasificador **One-Class SVM** (OCSVM).

## 2. Fases del Proyecto

### 2.1. Selección y Procesamiento del Dataset
Se utilizó un dataset público etiquetado con tráfico benigno y ataques. Las tareas realizadas fueron:
- Eliminación de columnas irrelevantes (direcciones IP, timestamps, etc.).
- Selección de características numéricas relevantes.
- Normalización utilizando MinMaxScaler.
- División del dataset en conjuntos de entrenamiento, validación y prueba, utilizando únicamente tráfico benigno para entrenamiento.

### 2.2. Diseño e Implementación del Autoencoder
Se implementó un **Autoencoder convolucional** con las siguientes características:
- Capas convolucionales (Conv1D).
- Capas de Dropout para regularización.
- Arquitectura simétrica para la decodificación.

#### Resultados Iniciales:
La evaluación inicial del modelo, basada en el umbral del error de reconstrucción (MAE), mostró métricas mejorables:
- **Precision:** 86.8%
- **Recall:** 73.3%
- **F1-Score:** 79.5%
- **AUC-ROC:** 81.4%
- **Latencia promedio:** 0.2 ms por muestra

Se identificó un número significativo de falsos positivos, lo cual motivó buscar una solución adicional.


### Optimización: Combinación con One-Class SVM
Decidimos aprovechar la capacidad del autoencoder para extraer embeddings latentes significativos y complementar esta técnica con un clasificador especializado en detección de anomalías, el One-Class SVM.

#### Procedimiento implementado con OCSVM:
Se utilizaron embeddings latentes generados por el autoencoder entrenado.
El OCSVM se entrenó exclusivamente con tráfico normal (embeddings latentes de entrenamiento).
Posteriormente, se realizó una validación del modelo híbrido con muestras tanto benignas como maliciosas.
#### Resultados del modelo híbrido Autoencoder + OCSVM (tras ajuste fino):
- **Precisión (detección de anomalías):** 99%
- **Recall:** 70%
- **F1-Score:** 82.1%
- **AUC-ROC:** 83.2%
- **Latencia promedio por muestra:** 0.8103 ms
#### Matriz de Confusión y tasas relativas:
- **True Positives (TP):** 175637 (55.29%)
- **False Positives (FP):** 2,005 (0.63%)
- **True Negatives (TN):** 63,005 (19.84%)
- **False Negatives (FN):** 77,035 (24.24%)

La combinación del autoencoder con OCSVM ha mostrado una precisión excelente y una muy baja tasa de falsos positivos (0.63%), lo cual es crítico en aplicaciones de detección de anomalías para reducir falsas alarmas. Sin embargo, existe margen de mejora en el recall, ya que la tasa de falsos negativos es aún considerable (24.24%).

Para solucionar esto, se realizaron múltiples iteraciones y ajustes en el autoencoder convolucional para mejorar las representaciones latentes, evaluando visualmente los resultados mediante PCA y t-SNE.

### Iteraciones y Resultados:
#### Primera Versión del Autoencoder (Versión 0)
- Arquitectura inicial con poca regularización.
- Resultados iniciales aceptables, pero las representaciones latentes estaban parcialmente superpuestas.

Necesidad evidente de mejoras en la separabilidad.

Visualización PCA (v0)

Visualización t-SNE (v0)

#### Segunda Versión (Versión 1)
- Se añadieron capas adicionales (BatchNormalization, Dropout).
- Introducción de activación LeakyReLU para robustez.

##### Resultados:
- Mejor separación inicial en PCA, pero aún superposición notable.
- t-SNE no mostró diferencias significativas.

##### Conclusión: Mejora parcial; necesario ajustar más profundamente.
Gráficos:
Visualización PCA (v1)
Visualización t-SNE (v1)

#### Versión 2:
Modificaciones adicionales en profundidad de red y ajustes en parámetros del entrenamiento (mayor Dropout).

Resultados:
PCA reveló una separación más clara entre grupos de datos normales y anomalías.
Sin mejora clara en la visualización t-SNE.

Conclusión: Avance notable en PCA, recomendando seguir ajustando.
Gráficos</strong>:
Visualización PCA (v2)
Visualización t-SNE (v2)

#### Versión 3:
Mayor énfasis en regularización y estabilidad de entrenamiento (BatchNormalization en todas las capas y Dropout estabilizado al 0.3).

##### Resultados:
Representaciones latentes PCA visiblemente más agrupadas, aunque persiste algo de solapamiento.
t-SNE sin mejoras notorias frente a versiones previas.

##### Conclusión: 
Resultados prometedores, pero aún no ideales; la estabilidad mejoró.
##### Gráficos:

Visualización PCA (v3)
Visualización t-SNE (v3)

#### Versión 4, actualmente en ejecución:
- Reducción significativa de la dimensionalidad del espacio latente (de 8 a 4).
- Regularización L2 en capas convolucionales (kernel_regularizer=l2(1e-4)).
- Learning rate dinámico (ExponentialDecay + ReduceLROnPlateau).
- Métrica adicional SSIM para monitoreo de calidad estructural de las reconstrucciones.

##### Hipótesis:
- Se espera mayor compresión y menos dispersión en PCA.
- Mejora significativa en discriminación visual y métrica de las reconstrucciones.


#### Combinación Autoencoder + OCSVM
Se implementó un pipeline combinando el autoencoder con un OCSVM entrenado sobre los embeddings latentes
Resultados combinados (versión anterior):
- AUC-ROC: 0.802
- Accuracy global: 70%
- Precisión en anomalías: alta (99%), pero con recall mejorable (64%).

##### Conclusión: buenos resultados preliminares, pero todavía susceptibles de mejora mediante ajustes adicionales del autoencoder.

### 🎯 Decisiones y Estrategia adoptada:
#### Enfoque principal: 
- Ajustar primero el autoencoder para mejorar representaciones latentes antes de refinar el OCSVM.
- Priorizamos visualización y análisis mediante PCA y t-SNE como guía para optimización del espacio latente.
- Incrementamos progresivamente la complejidad y regularización del modelo para estabilizar el entrenamiento.

### 🚩 Retos pendientes:
- Finalizar y evaluar la ejecución actual (versión 4) para verificar mejoras reales.
- Encontrar el balance óptimo entre compresión y pérdida de información en representaciones latentes.
- Mejorar la métrica recall para las anomalías en la combinación autoencoder + OCSVM.


### 🖼️ Galería de Resultados (resumen visual):
Versión | Visualización PCA | Visualización t-SNE | Observaciones
-- | -- | -- | --
v0 | 📊 | 📊 | Separabilidad baja, ajustes necesarios.
v1 | 📊 | 📊 | Mejora leve en PCA.
v2 | 📊 | 📊 | PCA claramente mejor, resultados prometedores.
v3 | 📊 | 📊 | Estabilidad incrementada, aunque aún mejorable.
v4 | (pendiente) | (pendiente) | Esperamos mejoras adicionales en agrupamiento.

Última actualización: 18 de marzo de 2025.
