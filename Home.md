# 🏠 Wiki — Clasificación de Perfiles de Burnout en Desarrolladores
 
> **Aprendizaje No Supervisado · K-Means · DBSCAN · Isolation Forest · LOF**
> Universidad de Especialidades Espíritu Santo (UEES) · Grupo 4
 
---
 
## ¿Qué encontrarás en esta wiki?
 
Esta wiki documenta cada etapa del análisis de aprendizaje no supervisado aplicado al dataset *Developer Burnout Prediction*: las decisiones tomadas, el razonamiento detrás de ellas, los resultados obtenidos y sus limitaciones. Está escrita para ser útil tanto al lector técnico que quiere reproducir el análisis como al lector de negocio que quiere entender los hallazgos.
 
---
 
## 🗺️ Mapa de navegación
 
| # | Página | Qué cubre |
|---|--------|-----------|
| — | **[Home](Home.md)** | Esta página — presentación y navegación |
| 1 | **[Dataset y Variables](01_Dataset_y_Variables.md)** | Origen, 12 variables, naturaleza sintética del dataset |
| 2 | **[EDA — Análisis Exploratorio](02_EDA_Analisis_Exploratorio.md)** | Distribuciones, NaN, correlaciones Pearson y Spearman (Pasos 3A–3H) |
| 3 | **[Selección de Variables y Feature Engineering](03_Seleccion_Variables_Feature_Engineering.md)** | Exclusiones justificadas, verificación de leakage, 3 features construidas (Paso 4) |
| 4 | **[Preprocesamiento](04_Preprocesamiento.md)** | Split train/val, imputación, diagnóstico de scaler, escalado (Paso 5) |
| 5 | **[K-Means — Selección de k y Entrenamiento](05_KMeans_Seleccion_k_y_Entrenamiento.md)** | Ranking de 4 métricas, k=2, heatmap de centroides, validación (Pasos 6–8) |
| 6 | **[DBSCAN — Clustering por Densidad](06_DBSCAN_Clustering_por_Densidad.md)** | K-Distance Graph, resultado de 1 cluster, interpretación diagnóstica (Paso 9) |
| 7 | **[Reducción Dimensional: PCA y t-SNE](07_Reduccion_Dimensional_PCA_tSNE.md)** | Varianza, loadings, fidelidad, cuándo usar cada técnica (Paso 10) |
| 8 | **[Detección de Anomalías: IF y LOF](08_Deteccion_Anomalias_IF_LOF.md)** | Isolation Forest, LOF, consenso, cruce con DBSCAN (Paso 11) |
| 9 | **[Perfiles Identificados y Resultados](09_Perfiles_Identificados_y_Resultados.md)** | 3 perfiles, tabla comparativa de modelos, resumen ejecutivo (Pasos 12–15) |
| 10 | **[Limitaciones y Recomendaciones](10_Limitaciones_y_Recomendaciones.md)** | 5 limitaciones documentadas con propuestas de abordaje |
 
---
 
## 🎯 Pregunta central y principio metodológico
 
> **"Queremos descubrir perfiles de burnout de desarrolladores sin decirle al modelo quién tiene burnout alto, medio o bajo."**
 
**Principio rector:**
 
```
Entrenamiento  →  Solo variables de comportamiento y hábitos
                  (sin burnout_level, sin stress_level)
                  
Validación     →  burnout_level como referencia externa posterior
                  para confirmar coherencia de los clusters
```
 
Esto garantiza que los clusters representan **patrones reales descubiertos** por el modelo, no una reconstrucción disfrazada del target.
 
---
 
## 🔑 Decisión más importante del notebook
 
La exclusión de `stress_level` — que a primera vista parece una variable de comportamiento útil — se justifica con evidencia cuantitativa irrefutable: una regla de tres umbrales predice `burnout_level` con **precisión del 99.99%** usando solo `stress_level`. Sus rangos son mutuamente excluyentes y sin solapamiento:
 
| `burnout_level` | Rango `stress_level` |
|-----------------|----------------------|
| Low | 0.00 — 35.00 |
| Medium | 35.02 — 69.97 |
| High | 70.01 — 100.00 |
 
Incluir `stress_level` equivale a incluir el target codificado como número continuo.
 
---
 
## 📊 Resumen de resultados en una tabla
 
| Modelo | Rol | Resultado clave |
|--------|-----|-----------------|
| **K-Means (k=2)** | Segmentación | 2 perfiles interpretables · Silhouette ≈ 0.252 · Generaliza (Δ < 0.05) |
| **DBSCAN** | Confirmación + outliers | 1 cluster: confirma fronteras métricas · ~5% ruido |
| **PCA** | Visualización / análisis | ~35% varianza en 2D · PC1 = intensidad laboral · PC2 = recuperación |
| **t-SNE** | Visualización local | Mayor fidelidad a la vecindad local del clustering original |
| **Isolation Forest** | Anomalías globales | ~5% outliers · perspectiva global |
| **LOF** | Anomalías locales | ~5% outliers · perspectiva local vs vecindad |
| **Consenso IF+LOF** | Urgentes individuales | ~1–2% · mayor confianza · candidatos para intervención |
 
---
 
*Navega a cualquier página del menú para profundizar en cada etapa.*