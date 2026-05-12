# 02 · Estructura del Dataset

## Ficha Técnica

| Atributo | Valor |
|----------|-------|
| **Fuente** | [Kaggle — Developer Burnout Prediction Dataset](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) |
| **Registros** | 7,000 |
| **Variables** | 12 (11 numéricas + 1 categórica) |
| **Valores nulos** | 140 por columna (~2.0% — patrón MCAR) |
| **Naturaleza** | Sintético (generado artificialmente) |

## Variables

### Variables Numéricas Continuas

| Variable | Rango | Media | Descripción |
|----------|-------|-------|-------------|
| `age` | 20 – 44 | 32.1 | Edad del desarrollador (años) |
| `daily_work_hours` | 4.0 – 14.0 | 9.0 | Promedio de horas de trabajo por día |
| `sleep_hours` | 4.0 – 9.0 | 6.5 | Promedio de horas de sueño por día |
| `screen_time` | 5.2 – 18.9 | 12.0 | Tiempo frente a pantalla por día (horas) |
| `exercise_hours` | 0.0 – 2.0 | 1.0 | Tiempo diario de ejercicio físico (horas) |
| `stress_level` | 0.0 – 100.0 | 53.7 | Puntuación de estrés calculada |

### Variables Numéricas de Conteo (Discretas)

| Variable | Rango | Media | Descripción |
|----------|-------|-------|-------------|
| `experience_years` | 0 – 19 | 9.6 | Años totales de experiencia |
| `caffeine_intake` | 0 – 7 | 3.5 | Bebidas con cafeína por día |
| `bugs_per_day` | 0 – 19 | 9.5 | Bugs producidos por día (promedio) |
| `commits_per_day` | 0 – 29 | 14.5 | Commits de código por día |
| `meetings_per_day` | 0 – 9 | 4.5 | Reuniones diarias |

### Variable Objetivo (Categórica)

| Variable | Categorías | Distribución |
|----------|-----------|-------------|
| `burnout_level` | Low / Medium / High | Low: 22.8% · Medium: 49.8% · High: 25.5% |

## Diagnóstico de Naturaleza Sintética

El análisis exploratorio reveló tres señales claras de que el dataset fue generado artificialmente:

### 1. Skewness próximo a cero

En datos reales, el skewness típico supera |0.5|. En este dataset, el skewness máximo observado fue **0.06** en todas las variables. Las distribuciones son casi perfectamente simétricas, lo que no ocurre en mediciones reales de comportamiento humano.

### 2. Cero outliers IQR

Se detectaron **0 outliers** por el criterio IQR en las 11 columnas numéricas. En cualquier organización real con 7,000 desarrolladores existirían casos extremos genuinos (alguien que trabaja 16h/día, alguien con 0 horas de ejercicio durante meses, etc.).

### 3. Patrón de NaN uniforme

Exactamente 140 NaN por columna (2.0% en cada una), distribuidos de forma independiente entre columnas (patrón MCAR perfecto). En datos reales, los valores faltantes tienen patrones estructurales relacionados con el proceso de recolección.

### Implicaciones para el Análisis

Estas características afectan los resultados de dos formas:

- **Clustering menos nítido:** Sin extremos naturales ni distribuciones asimétricas, las fronteras entre clusters son más difusas. El Silhouette Score bajo (0.145) es una consecuencia directa, no un fallo del modelo.
- **DBSCAN no puede segmentar:** La distribución uniforme en 7 dimensiones hace que todas las distancias euclidianas sean similares, impidiendo que DBSCAN encuentre zonas de baja densidad entre grupos.
- **Los resultados no son directamente generalizables** a datos reales de organizaciones sin validación adicional.

## Tratamiento de Valores Faltantes

| Tipo de variable | Estrategia de imputación | Justificación |
|-----------------|--------------------------|---------------|
| Numéricas | Mediana (calculada solo sobre train) | Robusta ante distribuciones simétricas y preserva valores enteros en variables de conteo |
| Categóricas | Moda | Estándar para variables nominales |

> **Regla crítica aplicada:** El `SimpleImputer` se ajustó **exclusivamente** con los datos de entrenamiento (80%) y se aplicó con `transform()` sobre el conjunto de validación (20%). Esto garantiza que las medianas de imputación no estén contaminadas por datos que el modelo no debería haber visto.

---

← [Contexto](01_contexto_y_objetivo) | [Metodología →](03_metodologia)
