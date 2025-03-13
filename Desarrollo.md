# LAOCOONTE: Proyecto de Detección de Anomalías en Tráfico de Red con Autoencoder y One-Class SVM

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

### Decisiones tomadas hasta ahora:
- Se ha decidido utilizar un modelo híbrido (Autoencoder + OCSVM) debido a la mejora significativa en la reducción de falsos positivos frente al uso exclusivo del autoencoder.
- Se ha guardado el modelo OCSVM en formato .pkl para futuras predicciones rápidas e integraciones.
### Próximos pasos recomendados:
- Realizar un ajuste fino adicional en parámetros del OCSVM (nu, gamma) para optimizar el recall.
- Evaluar diferentes arquitecturas o técnicas de reducción dimensional en el autoencoder.
- Probar la solución en un entorno más próximo a producción, considerando flujos de tráfico en tiempo real.