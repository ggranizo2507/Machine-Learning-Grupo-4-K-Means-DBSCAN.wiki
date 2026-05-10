# 📚 Wiki — Clasificación de Perfiles de Burnout en Desarrolladores

> **Universidad:** UEES · **Asignatura:** Machine Learning · **Grupo:** 4

Bienvenido a la documentación técnica completa del proyecto. Esta wiki explica en detalle cada decisión metodológica, cada modelo implementado y cada resultado obtenido.

---

## 🗂️ Páginas de la Wiki

| # | Página | Contenido |
|---|---|---|
| 01 | [Contexto y Dataset][[01 ‒ Contexto y Dataset]] | El problema del burnout, por qué aprendizaje no supervisado, descripción de variables |
| 02 | [EDA y Preprocesamiento](02-eda-y-preprocesamiento) | Estadísticas, valores nulos, correlaciones, OneHotEncoder, diagnóstico automático de Scaler |
| 03 | [K-Means](03-kmeans) | Selección de k con 4 métricas, ranking combinado, centroides, etiquetado, validación |
| 04 | [DBSCAN](04-dbscan) | K-Distance Graph, maldición de la dimensionalidad, rol como detector de outliers |
| 05 | [PCA y t-SNE](05-pca-tsne) | Loadings, interpretación de ejes, comparativa de fidelidad dimensional |
| 06 | [Anomalías](06-anomalias) | Isolation Forest, LOF, estrategia de consenso, perfil de anomalías |
| 07 | [Perfiles y Conclusiones](07-perfiles-y-conclusiones) | Perfiles identificados, reflexión comparativa, recomendaciones de negocio |
| 08 | [Limitaciones y Mejoras](08-limitaciones-y-mejoras) | 6 limitaciones con código de mejora ejecutable |

---

## ⚡ Resumen ejecutivo en 60 segundos

**Problema:** ¿Podemos segmentar automáticamente 7.000 desarrolladores en perfiles de riesgo de burnout sin usar la etiqueta de clasificación?

**Respuesta:** Sí. K-Means con k=2 identifica dos perfiles claramente diferenciados:
- 🔴 **Perfil Sobrecargado** — alto estrés, muchas horas, poco sueño → alto riesgo
- 🟢 **Perfil Equilibrado** — estrés moderado, hábitos saludables → bajo riesgo

**Hallazgo adicional:** ~175 desarrolladores (2.5 %) marcados por consenso Isolation Forest + LOF no encajan en ningún patrón — son los casos más urgentes de atención individual.

**Limitación principal:** Silhouette Score bajo (~0.14) por variables estadísticamente independientes → mejora posible con pipeline PCA→KMeans.

---

## 🧭 Mapa de decisiones del proyecto

```
¿Cuántos datos? 7.000 × 11 variables numéricas
       │
       ▼
¿Correlaciones? Sí — daily_work_hours ↔ screen_time (r=0.93) → documentada como limitación
       │
       ▼
¿Scaler? StandardScaler — diagnóstico automático: 0 outliers IQR
       │
       ▼
¿Cuántos clusters? k=2 — ranking combinado de 4 métricas en rango 2-12
       │
       ▼
¿K-Means o DBSCAN? Ambos — complementarios:
   K-Means → segmenta los 7.000 desarrolladores en perfiles
   DBSCAN  → detecta los ~350 con perfil atípico (1 cluster + ruido en 11D)
       │
       ▼
¿Cómo visualizar? PCA (interpretable) + t-SNE (fiel) — comparativa cuantitativa
       │
       ▼
¿Casos urgentes? Consenso IF+LOF → ~175 developers marcados por ambos métodos
```

---

## 📊 Métricas clave de referencia

| Métrica | Valor |
|---|---|
| Dataset | 7.000 registros × 12 variables |
| Variables en el modelo | 11 (excluye `burnout_level`) |
| Valores nulos (NaN) | 140 filas (2 %) — imputados con mediana |
| k óptimo K-Means | 2 |
| Silhouette Score | ~0.14 |
| PCA varianza 2D | ~34.5 % |
| DBSCAN resultado | 1 cluster + ~5 % ruido |
| Anomalías consenso IF+LOF | ~2.5 % ≈ 175 desarrolladores |

---

## 🔗 Recursos

- [README del repositorio](../README.md)
- [Notebook en Google Colab](https://colab.research.google.com) *(subir manualmente)*
- [Dataset en Kaggle](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples)
- [Documentación scikit-learn — Clustering](https://scikit-learn.org/stable/modules/clustering.html)

