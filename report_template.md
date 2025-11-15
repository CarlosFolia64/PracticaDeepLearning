# Informe — Práctica de Deep Learning (HAM10000)
Autor: Carlos  
Fecha: 2025-11-14

## 1. Descripción del problema
Explica brevemente:
- Qué es el dataset HAM10000.
- Qué se quiere predecir (clasificación en 7 tipos de lesiones cutáneas).
- Qué te pide la práctica: modelo 1D, modelo 2D, late-fusion y early-fusion.

## 2. Datos y preprocesado
### 2.1 Conjunto de datos
- Número de muestras totales.
- Número de clases y su descripción.
- Distribución de clases (indica el desbalance).

### 2.2 Variables utilizadas
- Variables tabulares: sex, age, localization (y otras si añadiste).
- Variable objetivo (diagnóstico).

### 2.3 Preprocesado
- Imputación de valores faltantes (por ejemplo en age).
- Codificación de variables categóricas (one-hot).
- Normalización/estandarización de variables numéricas.
- Preprocesado de imágenes: reescalado a [0,1], reshape a 28×28×3, reescalado posterior a 224×224 para la red preentrenada.

### 2.4 División en train/val/test
- Justifica el **split por `lesion_id`**.
- Proporciones usadas para train, validación y test.
- Indica que usas el mismo split para todos los modelos.

## 3. Modelos
### 3.1 Modelo 1D — Datos tabulares
- Arquitectura de la MLP (número de capas, neuronas, activaciones).
- Hiperparámetros: learning rate, batch size, epochs, regularización (dropout, batch norm).
- Callbacks usados (EarlyStopping, ReduceLROnPlateau).
- Motivación de las decisiones (por qué esa profundidad, etc.).

### 3.2 Modelo 2D — Imágenes (transfer learning)
- Backbone usado (por ejemplo, EfficientNetB0 preentrenada en ImageNet).
- Tipo de extracción de embeddings (GlobalAveragePooling).
- Clasificador denso sobre embeddings (capas, neuronas, activaciones).
- Técnicas de data augmentation (si las usas).
- Comentarios sobre el tamaño de input (28→224).

### 3.3 Late-fusion
- Cómo obtienes las probabilidades de cada modelo (1D y 2D).
- Cómo construyes el vector de características para la fusión (concat de probabilidades).
- Modelo meta-clasificador usado (por ejemplo, Logistic Regression o MLP pequeña).
- Justificación conceptual: por qué late-fusion puede mejorar.

### 3.4 Early-fusion
- Cómo obtienes embeddings tabulares (capa intermedia del modelo 1D).
- Cómo obtienes embeddings de imágenes (penúltima capa/GlobalAveragePooling de la red 2D).
- Cómo concatenas y qué cabeza densa añades encima.
- Comentario sobre dimensiones de los embeddings y regularización.

## 4. Resultados
Para cada modelo (1D, 2D, late-fusion, early-fusion) reporta:
- Accuracy en test.
- Macro-F1 en test.
- Matriz de confusión (o al menos algunos comentarios sobre ella).
- Observa qué clases tienen peor rendimiento.

Compara los cuatro modelos en una tabla o resumen de texto:
- ¿Cuál tiene mejor rendimiento global?
- ¿Cuál se comporta mejor en clases minoritarias?

## 5. Análisis de errores
- Describe ejemplos típicos de errores (por ejemplo, confusión entre nevus y melanoma).
- ¿Notas patrones según la parte del cuerpo, edad o sexo?
- ¿Crees que la resolución de 28×28 limita el rendimiento?

## 6. Interpretabilidad (opcional pero recomendable)
- Si has usado Grad-CAM u otra técnica, explica brevemente:
  - Cómo la aplicaste.
  - Qué casos concretos analizaste.
  - Si los mapas de activación tienen sentido clínico (de forma intuitiva, sin ser médico).

## 7. Conclusiones
- Resume qué enfoque te ha dado mejores resultados.
- Explica qué has aprendido sobre:
  - Modelos 1D vs 2D.
  - Fusiones de modelos (late vs early).
- Limitaciones de tu solución (recursos, tiempo, tamaño de input).

## 8. Trabajo futuro
- Mejoras posibles:
  - Fine-tuning parcial del backbone 2D.
  - Mejor tratamiento del desbalance (sampling, focal loss, etc.).
  - Mejoras en early-fusion (ajustar dimensiones, arquitecturas más ricas).
  - Uso de imágenes de mayor resolución original.
