# 🏠 Wiki — Clasificación de Perfiles de Burnout en Desarrolladores

> **Proyecto Grupo 4 | Aprendizaje No Supervisado | UEES**

Bienvenido a la Wiki del proyecto. Esta documentación explica en detalle cada etapa del pipeline de análisis aplicado al dataset de burnout de desarrolladores.

---

## 🗺️ Mapa de la Wiki

| Página | Contenido |
|--------|-----------|
| [📊 EDA — Análisis Exploratorio](01_EDA.md) | Distribuciones, correlaciones, diagnóstico sintético |
| [⚙️ Feature Engineering](02_Feature_Engineering.md) | Selección de variables, exclusiones y variables nuevas |
| [🧹 Preprocesamiento](03_Preprocesamiento.md) | Split, imputación, escalado adaptativo |
| [🔵 Modelo K-Means](04_KMeans.md) | Selección de k, entrenamiento, validación |
| [🌑 Modelo DBSCAN](05_DBSCAN.md) | K-Distance Graph, parámetros, maldición de la dimensionalidad |
| [📐 Reducción de Dimensionalidad](06_Dimensionalidad.md) | PCA, t-SNE, comparativa |
| [🚨 Detección de Anomalías](07_Anomalias.md) | Isolation Forest, LOF, consenso |
| [📋 Conclusiones](08_Conclusiones.md) | Resumen integrado, hallazgos, limitaciones |

---

## 🎯 Pregunta Central del Proyecto

> *"Queremos descubrir perfiles de burnout de desarrolladores sin decirle al modelo quién tiene burnout alto, medio o bajo."*

El modelo se entrena **sin `burnout_level` ni `stress_level`**. Estas variables se usan exclusivamente al final, como referencia de validación externa.

---

## 🧠 Concepto Central: Aprendizaje No Supervisado

El aprendizaje no supervisado permite encontrar **estructura oculta en los datos** sin contar con etiquetas predefinidas. En este proyecto:

- **Clustering (K-Means, DBSCAN):** Agrupa desarrolladores según similitud en sus patrones de comportamiento.
- **Reducción de dimensionalidad (PCA, t-SNE):** Proyecta el espacio multivariable en 2D para visualización e interpretación.
- **Detección de anomalías (IF, LOF):** Identifica individuos estadísticamente atípicos que no encajan en ningún patrón esperado.

---

## 🔑 Decisiones Metodológicas Fundamentales

### ¿Por qué excluir `stress_level`?

`stress_level` no es una variable independiente. Es una **codificación numérica determinista** de `burnout_level`:

| `burnout_level` | Rango de `stress_level` |
|----------------|------------------------|
| Low | 0.00 — 35.00 |
| Medium | 35.02 — 69.97 |
| High | 70.01 — 100.00 |

Una regla de tres condiciones la predice con **99.99% de accuracy** (6,721 de 6,722 casos). Incluirla equivale a introducir el target dentro del modelo.

### ¿Por qué hacer split en clustering?

Aunque el clustering no tiene variable objetivo, el split es importante para:
1. **Imputer y scaler honestos:** sus parámetros no deben incorporar información de datos de validación.
2. **Validación externa honesta:** comparar clusters con `burnout_level` sobre datos no vistos durante el ajuste del preprocesador.

---

## 🏗️ Arquitectura General del Pipeline

```
Dataset Raw
    │
    ├── EDA (Análisis Exploratorio)
    │     └── Diagnóstico de datos + Selección de variables
    │
    ├── Feature Engineering
    │     └── Exclusiones + Variables compuestas
    │
    ├── Preprocesamiento
    │     └── Split + Imputación + Escalado
    │
    ├── K-Means ──────────────────────────► Perfiles de Burnout
    │     └── Selección k + Entrenamiento + Validación
    │
    ├── DBSCAN ──────────────────────────► Outliers de Densidad
    │     └── K-Distance + Parámetros
    │
    ├── PCA + t-SNE ─────────────────────► Visualización 2D
    │
    └── Isolation Forest + LOF ──────────► Anomalías Individuales
```

---

## 📂 Dataset

- **Fuente:** [Kaggle](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples)
- **Tamaño:** 7,000 registros × 12 variables
- **Naturaleza:** Sintético (distribuciones uniformes, sin outliers IQR, NaN al 2% MCAR)

---

## 👥 Equipo

| Integrante | Rol |
|-----------|-----|
| Eduardo Alejandro Ceballos Jijón | Grupo 4 — UEES |
| Guillermo Leonidas Granizo Veintimilla | Grupo 4 — UEES |
| José Farid Ulloa Manzur | Grupo 4 — UEES |
| Christian Xavier Valle Maridueña | Grupo 4 — UEES |
