---
layout: default
title: Predicción del precio de viviendas a partir de su descripción (NLP)
permalink: /02_python/nlp_precios_viviendas/
---

# Predicción del precio de viviendas a partir de su descripción — NLP en Python

## Resumen
Comparación de tres modelos de **Procesamiento del Lenguaje Natural (NLP)** que estiman el **precio de una vivienda** usando únicamente el **texto de su anuncio**, en español.

El proyecto recorre tres generaciones de técnicas: un método clásico (**TF-IDF + LinearSVR**), una red neuronal con *word embeddings* (**Word2Vec + CNN**) y un *transformer* preentrenado en español (**BETO**) ajustado mediante *fine-tuning*.

---

## Objetivo
- Medir cuánta información sobre el precio contiene la **descripción** de un anuncio
- Comparar los tres enfoques con **el mismo conjunto de test** y las mismas métricas
- Determinar qué modelo es **más recomendable**, teniendo en cuenta también su coste computacional

---

## Datos (proyecto académico)
- Dataset de anuncios de viviendas: **11.822 registros y 2 columnas** (descripción y precio)
- Variable objetivo: precio de la vivienda (problema de **regresión**), con mediana de **620.000 €** y máximo de **23 millones de €**
- Registros utilizados: **11.757**, tras eliminar 65 sin descripción
- **942 registros** repiten una descripción que ya aparece en otro anuncio

---

## Metodología
1. **Preprocesamiento del texto**: corrección de errores de codificación, paso a minúsculas, eliminación de correos, URLs, números y *stopwords* en español, y tokenización con NLTK.
2. **Exploración**: nube de palabras, palabras más frecuentes y bigramas.
3. **División train/test agrupada** (80/20) con `GroupShuffleSplit`: las descripciones idénticas quedan siempre en el mismo conjunto, para **evitar fuga de información**. Resultado: 9.421 registros de entrenamiento y 2.336 de test.
4. **TF-IDF + LinearSVR**: pipeline con transformación logarítmica del precio y **GridSearchCV** de 24 combinaciones con validación cruzada `GroupKFold` de 5 particiones.
5. **Word2Vec + CNN**: embeddings Skip-Gram de 100 dimensiones entrenados con los propios anuncios y red convolucional (`Conv1D` de 128 filtros, *pooling*, capa densa de 64 neuronas y *dropout*).
6. **BETO**: *fine-tuning* de `dccuchile/bert-base-spanish-wwm-cased` durante 3 épocas en GPU, conservando los pesos con menor error de validación.

---

## Resultados

| Modelo | MAE | RMSE | R² |
|---|---|---|---|
| **TF-IDF + LinearSVR** | **427.982 €** | **900.609 €** | **0,488** |
| BETO + fine-tuning | 496.551 € | 947.112 € | 0,434 |
| Word2Vec + CNN | 683.325 € | 1.278.915 € | -0,032 |

- **TF-IDF + LinearSVR** es el mejor modelo en las tres métricas y también el más sencillo.
- **BETO** obtiene un rendimiento intermedio, cercano al del modelo clásico.
- **Word2Vec + CNN** no consigue captar la relación entre el texto y el precio: su R² es negativo.

---

## Capturas

### Palabras más frecuentes en los anuncios
![Nube de palabras de las descripciones]({{ '/02_python/nlp_precios_viviendas/screenshots/01_nube_palabras.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

Tras la limpieza predominan los términos que describen el inmueble y su ubicación: *piso*, *vivienda*, *madrid*, *planta*, *cocina* o *salón*.

### Bigramas más frecuentes
![Bigramas más frecuentes]({{ '/02_python/nlp_precios_viviendas/screenshots/02_bigramas.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

Las parejas de palabras aportan contexto que se pierde con palabras sueltas, como *barrio salamanca* o *piso exterior*. La mejor configuración de TF-IDF combina palabras y bigramas.

### Entrenamiento de la CNN
![Evolución del MAE de la CNN]({{ '/02_python/nlp_precios_viviendas/screenshots/03_entrenamiento_cnn.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

El error seguía bajando al llegar a la última de las 15 épocas, por lo que la red todavía tenía margen de aprendizaje.

### Comparativa de los tres modelos
![Comparativa de MAE, RMSE y R² de los tres modelos]({{ '/02_python/nlp_precios_viviendas/screenshots/04_comparativa_modelos.png' | relative_url }}){: style="max-width: 100%; height: auto;"}

En MAE y RMSE es mejor el valor más bajo; en R², el más alto.

---

## Conclusiones
- **Más complejidad no implica mejores resultados**: con estos datos, el enfoque clásico supera a la red neuronal y al *transformer*, con menor coste computacional.
- La descripción por sí sola explica **cerca de la mitad de la variabilidad del precio** (R² 0,488).
- El error medio sigue siendo alto para valorar una vivienda concreta. Los precios extremos del dataset pueden haber dificultado el aprendizaje.

---

## Entregables
- [Notebook — Prediccion_Precios_NLP.ipynb (GitHub)](https://github.com/lucia-ferreno-pico/Portfolio/blob/main/02_python/nlp_precios_viviendas/Prediccion_Precios_NLP.ipynb)
- [Ver notebook en nbviewer](https://nbviewer.org/github/lucia-ferreno-pico/Portfolio/blob/main/02_python/nlp_precios_viviendas/Prediccion_Precios_NLP.ipynb)
- [Abrir notebook en Colab](https://colab.research.google.com/github/lucia-ferreno-pico/Portfolio/blob/main/02_python/nlp_precios_viviendas/Prediccion_Precios_NLP.ipynb)

## Stack
`Python`, `Google Colab (GPU T4)`, `pandas`, `NLTK`, `scikit-learn`, `Gensim (Word2Vec)`, `TensorFlow / Keras`, `PyTorch`, `Hugging Face Transformers (BETO)`, `Matplotlib / Seaborn`

## Notas
- Proyecto académico (Programa Profesional en Inteligencia Artificial y Data Science, UNIR).
- El dataset no se incluye en el repositorio, por lo que el notebook se puede consultar con sus resultados, pero no volver a ejecutar.
