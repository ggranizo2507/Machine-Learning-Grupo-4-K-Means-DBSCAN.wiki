# 📚 Wiki — Developer Burnout Profiling

> **Documentación técnica completa del proyecto de aprendizaje no supervisado**
> Universidad UEES · Machine Learning · Grupo 4 · Semana 3

---

## Índice de Contenidos

| Página | Descripción |
|--------|-------------|
| **[01 · Contexto y Objetivo](01_contexto_y_objetivo)** | Problema de negocio, pregunta central y enfoque metodológico |
| **[02 · Estructura del Dataset](02_estructura_del_dataset)** | Variables, tipos, estadísticas descriptivas y diagnóstico de naturaleza |
| **[03 · Metodología](03_metodologia)** | Pipeline completo: EDA → FE → Preprocesamiento → Modelos → Validación |
| **[04 · Feature Engineering](04_feature_engineering)** | Decisiones de exclusión, variables compuestas y verificación anti-leakage |
| **[05 · Resultados K-Means](05_resultados_kmeans)** | Selección de k, perfiles descubiertos, validación y generalización |
| **[06 · Resultados DBSCAN](06_resultados_dbscan)** | Parámetros, resultado de 1 cluster, rol como detector de outliers |
| **[07 · Reducción de Dimensionalidad](07_reduccion_dimensionalidad)** | PCA (loadings, varianza) y t-SNE (fidelidad al clustering) |
| **[08 · Detección de Anomalías](08_deteccion_anomalias)** | Isolation Forest, LOF y análisis del consenso |
| **[09 · Conclusiones y Limitaciones](09_conclusiones)** | Hallazgos de negocio, limitaciones y mejoras propuestas |

---

## ⚡ Resumen Ejecutivo

Este proyecto demuestra que el aprendizaje no supervisado puede identificar **perfiles de riesgo de burnout** en desarrolladores usando únicamente variables de comportamiento y hábitos, sin necesitar la etiqueta diagnóstica.

### Hallazgos en tres líneas

1. **K-Means (k=2)** descubrió dos perfiles claros: *Sobrecargado* (alto riesgo) y *Equilibrado* (bajo riesgo), validados con test Chi² (p < 0.05).
2. **DBSCAN** confirmó que el dataset tiene densidad uniforme; su valor principal es detectar el ~5% de desarrolladores estadísticamente atípicos.
3. **Isolation Forest + LOF** identificaron un ~2.5% de consenso — candidatos prioritarios para intervención individual urgente.

### La decisión más impactante

El **feature engineering** (5 variables sin doble conteo) mejoró el Silhouette Score un +71% respecto al espacio original con redundancia. Un buen diseño del espacio de features vale más que la elección del algoritmo.

---

## 🔗 Recursos

- 📓 [Notebook en Google Colab](../KMeans_DBSCAN_anomalias_Grupo_4.ipynb)
- 📊 [Dataset en Kaggle](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples)
- 📄 [README del repositorio](../README.md)
- 📜 [Licencia MIT](../LICENSE)
