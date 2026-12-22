---
layout: default
title: Predicción del precio de viviendas en Madrid
permalink: /06_aws/prediccion_precios_madrid/
---

# Predicción del precio de viviendas en Madrid — AWS SageMaker (Machine Learning de extremo a extremo)

## Resumen
Modelo de regresión que estima el **precio de venta de una vivienda en Madrid** a partir de sus características: superficie, zona, habitaciones, baños, planta y ascensor.

El proyecto cubre el **ciclo de vida completo de un modelo de Machine Learning en AWS SageMaker**: análisis exploratorio, preparación de datos, entrenamiento con AutoML, evaluación, registro, despliegue (batch y tiempo real) y monitorización.

---

## Objetivo
Construir una herramienta de apoyo a la valoración inmobiliaria que permita:

- Obtener una **estimación orientativa del precio** de una vivienda
- Apoyar la decisión del **precio de publicación** de un anuncio
- Analizar cómo influyen la **superficie, la ubicación y las habitaciones** en el precio
- Reducir la dependencia de valoraciones exclusivamente manuales

---

## Datos (proyecto académico)
- Dataset de anuncios de viviendas de la Comunidad de Madrid: **11.826 registros y 14 columnas**
- Variable objetivo: `PrecioActual` (problema de **regresión**)
- Variables seleccionadas (8): `zona`, `PrecioActual`, `metros`, `habitaciones`, `baños`, `planta`, `ascensor`, `localizacion`
- Variables eliminadas: `provincia` (valor único), `titulo`, `descripcion`, `tags`, `Enlace` y `PrecioAnterior` (riesgo de fuga de información y gran cantidad de ceros)

---

## Metodología
1. **EDA con SageMaker Data Wrangler**: informes de Data Quality & Insights, Target Leakage, correlación de características, Bias Report y Quick Model (XGBoost, R² 0,816 en validación como línea base).
2. **Ingeniería de características**: selección de columnas, imputación por **mediana aproximada** en variables numéricas (`metros`, `habitaciones`, `baños`) y categoría `DESCONOCIDO` en las categóricas. Resultado: **0 % de valores ausentes** sin eliminar registros.
3. **Entrenamiento con SageMaker Canvas / Autopilot** (Standard build): comparación automática de **9 modelos candidatos** (AutoGluon) minimizando el MSE.
4. **Evaluación y registro**: métricas de error, importancia de variables, análisis de sesgo por zona y registro de la versión 1 en **SageMaker Model Registry**.
5. **Despliegue**: inferencia **batch** sobre 2.339 registros (Canvas Predict) y **endpoint en tiempo real** (SageMaker Hosting, `ml.m5.large`) con respuestas de ~350–600 ms.
6. **Monitorización**: métricas de CPU, memoria y disco del endpoint, logs en **Amazon CloudWatch** y evidencias organizadas por fases en **Amazon S3**.

---

## Resultados

| Métrica | Quick Model (línea base) | Modelo final (Canvas) |
|---|---|---|
| R² | 0,816 | **0,856** |
| MAE | ~224.000 € | **199.241 €** |
| RMSE | ~554.000 € | **435.672 €** |

- El modelo final mejora la línea base en todas las métricas y explica el **85,6 % de la variabilidad** del precio.

---

## Predicción en tiempo real

El modelo se desplegó en un **endpoint de SageMaker** que funciona como una "máquina de predicción": se introducen las características de una vivienda y devuelve al momento su precio estimado, sin volver a entrenar el modelo.

Se ha consultado la misma vivienda en tres zonas: 60 m², 3 habitaciones, exterior, en primera planta y con ascensor.

### Barrio de Salamanca: 650.728 €
![Predicción del endpoint para una vivienda en Barrio de Salamanca]({{ '/06_aws/prediccion_precios_madrid/screenshots/05_prediccion_barrio_salamanca.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

### Centro: 469.877 €
![Predicción del endpoint para una vivienda en Centro]({{ '/06_aws/prediccion_precios_madrid/screenshots/06_prediccion_centro.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

La barra morada es la predicción nueva y la gris, la consulta anterior (Barrio de Salamanca).

### Carabanchel: 280.360 €
![Predicción del endpoint para una vivienda en Carabanchel]({{ '/06_aws/prediccion_precios_madrid/screenshots/07_prediccion_carabanchel.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

### Comparación
Al cambiar solo la zona se ve cuánto pesa la ubicación:

| Zona | Precio estimado | Tiempo de respuesta |
|---|---|---|
| Barrio de Salamanca | **650.728 €** | 595 ms |
| Centro | **469.877 €** | 388 ms |
| Carabanchel | **280.360 €** | 350 ms |

La misma vivienda se estima en más del doble en Barrio de Salamanca que en Carabanchel.

---

## Capturas

### Importancia de las variables
![Importancia de las variables]({{ '/06_aws/prediccion_precios_madrid/screenshots/01_importancia_variables.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

Las variables más influyentes son **metros (53 %)** y **zona (22 %)**, seguidas de ascensor (11 %) y habitaciones (6 %). La superficie y la ubicación explican la mayor parte del precio.

### Precio real vs. predicho
![Precio real vs. predicho]({{ '/06_aws/prediccion_precios_madrid/screenshots/02_real_vs_predicho.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

Comparación de las 2.339 predicciones batch con su precio real. Los puntos se concentran sobre la diagonal en todo el rango de precios, con mayor dispersión en las viviendas más baratas.

### Error absoluto medio por zona
![MAE por zona]({{ '/06_aws/prediccion_precios_madrid/screenshots/03_mae_por_zona.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

El error crece con el precio de la zona: unos **40–60 k€** en Villaverde, Usera o Puente de Vallecas frente a unos **250 k€** en Barrio de Salamanca o Retiro.

### Sesgo de la predicción por zona
![Sesgo por zona]({{ '/06_aws/prediccion_precios_madrid/screenshots/04_sesgo_por_zona.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

El modelo tiende a **sobreestimar en las zonas más asequibles** e **infraestimar en las más caras**. Es un patrón a tener en cuenta antes de usarlo como herramienta de valoración.

---

## Entregables
- [Memoria del proyecto (PDF)]({{ '/06_aws/prediccion_precios_madrid/Proyecto_Hito4_Lucia_Ferreno_Pico.pdf' | relative_url }})
- [Notebook — Notebook_Modelo_SageMaker_Autopilot.ipynb (GitHub)](https://github.com/lucia-ferreno-pico/Portfolio/blob/main/06_aws/prediccion_precios_madrid/Notebook_Modelo_SageMaker_Autopilot.ipynb)
- [Ver notebook en nbviewer](https://nbviewer.org/github/lucia-ferreno-pico/Portfolio/blob/main/06_aws/prediccion_precios_madrid/Notebook_Modelo_SageMaker_Autopilot.ipynb)
- [Flujo de preparación de datos — data_wrangler_flow.py (GitHub)](https://github.com/lucia-ferreno-pico/Portfolio/blob/main/06_aws/prediccion_precios_madrid/data_wrangler_flow.py)

## Stack
`Amazon S3`, `SageMaker Data Wrangler`, `SageMaker Canvas / Autopilot (AutoGluon)`, `SageMaker Model Registry`, `SageMaker Hosting`, `Amazon CloudWatch`, `Excel`

## Notas
- Proyecto académico (Programa Profesional en Inteligencia Artificial y Data Science, UNIR).
