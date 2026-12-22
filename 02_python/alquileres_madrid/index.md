---
layout: default
title: Análisis y predicción de alquileres de viviendas en Madrid
permalink: /02_python/alquileres_madrid/
---

# Análisis y predicción de alquileres de viviendas en Madrid — Machine Learning en Python

## Resumen
Limpieza, análisis exploratorio y modelado de **9.229 anuncios de alquiler de la Comunidad de Madrid** para estimar el **precio mensual** de una vivienda (regresión) y predecir si **tiene balcón** (clasificación).

Es la **segunda fase** de un proyecto más amplio: un sistema de IA para evaluar candidatos a inquilinos, clasificado como de **alto riesgo** en la fase anterior. Esta fase estudia solo las viviendas, no utiliza datos de solicitantes, y toma como guía el **artículo 10 del Reglamento (UE) 2024/1689** de Inteligencia Artificial, sobre datos y gobernanza de datos.

---

## Objetivo
- Detectar **nulos, errores e inconsistencias** y preparar los datos para el modelado, siguiendo la metodología **CRISP-DM**
- Aplicar criterios de **calidad y minimización de datos** al elegir qué variables conservar
- Identificar qué características se relacionan más con el **precio del alquiler**
- Comparar varios modelos de **regresión** y de **clasificación**

---

## Datos (proyecto académico)
- Dataset de anuncios de alquiler de 2022: **9.229 registros y 32 columnas**
- Dataset final: **7.893 registros y 23 columnas**, el 85,5 % de los anuncios iniciales
- Variables objetivo: `price` (**regresión**) y `balcony` (**clasificación binaria**)
- Variables predictoras: superficie, planta, habitaciones, baños, armarios empotrados, ascensor, garaje, tipo de vivienda, distrito y código postal

---

## Metodología
1. **Minimización de datos**: eliminación de identificadores, enlaces, títulos y nombres de los anunciantes.
2. **Limpieza**: conversión de tipos y fechas, eliminación de plantas imposibles (por encima de la 52) y de superficies de 0 m², e imputación de la fianza con un mes, el mínimo legal. Se descartan variables con muchos nulos, como el año de construcción (68,7 %) o la orientación (52,2 %).
3. **Análisis exploratorio**: distribuciones, valores atípicos y correlaciones. Los precios altos se conservan porque corresponden a viviendas de zonas exclusivas.
4. **Preprocesamiento**: `Pipeline` y `ColumnTransformer` con imputación, `StandardScaler` y `OneHotEncoder`. División train/test 80/20: 6.314 y 1.579 registros.
5. **Regresión**: regresión lineal, KNN (7 vecinos) y árboles de decisión con profundidades de 2 a 19.
6. **Clasificación**: regresión logística, KNN, árbol de decisión y Random Forest, con validación cruzada de 4 particiones y una segunda prueba con **clases balanceadas**.

---

## Resultados

### Regresión: precio mensual del alquiler

| Modelo | MAE | RMSE | R² | MAPE |
|---|---|---|---|---|
| **KNN (7 vecinos)** | **423 €** | 779 € | 0,696 | **22,5 %** |
| Árbol de decisión (profundidad 12) | 434 € | 803 € | 0,676 | 23,9 % |
| Árbol de decisión (profundidad 9) | 450 € | **777 €** | **0,698** | 25,1 % |
| Regresión lineal | 487 € | 791 € | 0,686 | 27,1 % |

- **KNN** es el modelo elegido: tiene el menor error medio, tanto en euros como en porcentaje.
- El árbol de profundidad 9 lo iguala prácticamente en R² y RMSE, pero su error medio es mayor.

### Clasificación: ¿tiene balcón?

| Modelo (validación cruzada) | Accuracy | Recall macro | F1 macro |
|---|---|---|---|
| **Random Forest balanceado** | 0,774 | **0,618** | **0,617** |
| Árbol de decisión | 0,762 | 0,593 | 0,592 |
| Random Forest | 0,813 | 0,575 | 0,587 |
| Árbol de decisión balanceado | 0,751 | 0,589 | 0,586 |
| KNN | 0,806 | 0,561 | 0,569 |
| Regresión logística balanceada | 0,627 | 0,613 | 0,548 |
| Regresión logística | **0,822** | 0,513 | 0,482 |

- **Random Forest con clases balanceadas** obtiene el mejor F1 y el mejor recall.
- El *accuracy* engaña: solo el 17 % de los anuncios de test tiene balcón, así que responder siempre "no" ya acertaría el 83 %.

---

## Capturas

### Precio y superficie
![Relación entre superficie construida y precio del alquiler]({{ '/02_python/alquileres_madrid/screenshots/01_precio_superficie.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

El alquiler sube con los metros construidos, pero con mucha dispersión en las viviendas grandes. El gráfico es anterior a la eliminación de los registros con 0 m².

### Correlación entre variables
![Matriz de correlación entre las variables]({{ '/02_python/alquileres_madrid/screenshots/02_correlacion.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

Las variables más relacionadas con el precio son la **superficie (0,74)**, los **baños (0,68)** y las **habitaciones (0,48)**.

### Comparación de clasificadores
![F1 de los cuatro clasificadores en validación cruzada]({{ '/02_python/alquileres_madrid/screenshots/03_comparativa_clasificacion.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

F1 de los cuatro modelos antes de balancear las clases. El árbol de decisión y Random Forest quedan por delante.

### Matriz de confusión
![Matriz de confusión del árbol de decisión]({{ '/02_python/alquileres_madrid/screenshots/04_matriz_confusion.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

Árbol de decisión sin balancear sobre el conjunto de test (0 = sin balcón, 1 = con balcón). Detecta 89 de los 274 anuncios con balcón.

---

## Conclusiones
- La **superficie y el número de baños** son las características más relacionadas con el precio del alquiler.
- KNN explica cerca del **70 % de la variabilidad del precio**. Su error medio de 423 € al mes sirve como orientación, no como tasación.
- Las características disponibles **no bastan para predecir bien el balcón**: incluso el mejor modelo se queda en un F1 de 0,617.
- Con clases desbalanceadas hay que mirar **recall y F1**, no solo el *accuracy*.

---

## Entregables
- [Notebook — Analisis_Alquileres_Madrid.ipynb (GitHub)](https://github.com/lucia-ferreno-pico/Portfolio/blob/main/02_python/alquileres_madrid/Analisis_Alquileres_Madrid.ipynb)
- [Ver notebook en nbviewer](https://nbviewer.org/github/lucia-ferreno-pico/Portfolio/blob/main/02_python/alquileres_madrid/Analisis_Alquileres_Madrid.ipynb)

## Stack
`Python`, `pandas`, `NumPy`, `scikit-learn`, `Matplotlib`, `Seaborn`, `Plotly`

## Notas
- Proyecto académico (Programa Profesional en Inteligencia Artificial y Data Science, UNIR).
- El dataset no se incluye en el repositorio, por lo que el notebook se puede consultar con sus resultados, pero no volver a ejecutar.
- En la versión publicada del notebook se han retirado las direcciones, los enlaces y los nombres de los anunciantes.
