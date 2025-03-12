Welcome to the Laocoonte wiki!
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

### 2.3. Optimización: Incorporación de One-Class SVM
Debido a la necesidad de mejorar la clasificación de anomalías y reducir falsos positivos, se decidió incorporar un clasificador **One-Class SVM (OCSVM)** utilizando como entrada la representación latente generada por el Autoencoder. Se ha desarrollado el script necesario y actualmente se encuentra en fase de ejecución para realizar pruebas iniciales.

Aún no se han obtenido resultados definitivos con OCSVM.

## 3. Próximos Pasos
- Completar las pruebas con **OCSVM**.
- Evaluar resultados y ajustar hiperparámetros del OCSVM.
- Analizar métricas combinadas y realizar ajustes adicionales si es necesario.
- Considerar posibles mejoras o modificaciones en la arquitectura del Autoencoder en función de los resultados obtenidos.

