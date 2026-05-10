# 02 — EDA y Preprocesamiento

## Por qué el EDA es el paso más crítico

El EDA (Análisis Exploratorio de Datos) no es un trámite previo al modelado — es la etapa donde se toman las decisiones que más impactan los resultados. Un modelo es tan bueno como los datos que recibe y las decisiones que se tomaron sobre ellos.

En este análisis el EDA responde cuatro preguntas concretas:
1. ¿Qué tipo de datos tenemos y en qué rango están?
2. ¿Hay valores faltantes? ¿Cuántos y dónde?
3. ¿Cómo se distribuyen las variables? ¿Hay asimetría o outliers?
4. ¿Hay correlaciones entre variables que generen redundancia?

---

## Paso 3A — Estadísticas descriptivas

Se ejecuta `df_raw.info()` y `df_raw.describe()` para obtener:

- Tipos de datos de cada columna (todas `float64` excepto `burnout_level` que es `object`)
- Conteo de valores no nulos por columna
- Media, desviación estándar, mínimo, cuartiles y máximo de cada variable numérica

**Hallazgo clave:** `count = 6.860` en todas las variables numéricas (7.000 − 140 filas con NaN). Esto confirma que el patrón de valores faltantes es uniforme — todas las columnas tienen exactamente 140 NaN, en las mismas filas.

---

## Paso 3B — Diagnóstico de valores nulos

Se construye una tabla diagnóstica con:

| Columna | NaN | % NaN | Estrategia |
|---|---|---|---|
| Todas las numéricas | 140 | 2.0 % | Mediana |
| `burnout_level` | 140 | 2.0 % | Moda / excluida |

**Visualizaciones generadas:**
- Barras de completitud por columna (verde = >90 %, naranja = 70–90 %, rojo = <70 %)
- Gráfico de porcentaje de NaN por columna
- Matriz `missingno` — muestra visualmente en qué filas hay NaN

**Patrón MCAR (Missing Completely At Random):** Los valores faltantes están distribuidos aleatoriamente, sin relación con el valor de otras variables. Esto hace que la imputación con mediana sea estadísticamente válida.

---

## Paso 3C — Distribuciones de variables numéricas

Se grafican histogramas para las 11 variables numéricas, marcando la **media** (línea roja) y la **mediana** (línea naranja).

**Interpretación de la diferencia media-mediana:**
- Si coinciden → distribución simétrica → StandardScaler apropiado
- Si difieren significativamente → distribución asimétrica → evaluar RobustScaler

**Hallazgo:** Las distribuciones son notablemente uniformes (característica de dataset sintético). La diferencia media-mediana es mínima en todas las variables, lo que anticipa el diagnóstico automático de scaler.

---

## Paso 3D — Mapa de calor de correlaciones

Se calcula la matriz de correlación de Pearson entre las 11 variables numéricas y se visualiza como heatmap triangular con paleta RdYlGn.

### Correlaciones significativas encontradas

| Par de variables | r | Significado |
|---|---|---|
| `daily_work_hours` ↔ `screen_time` | **+0.93** | Redundancia casi perfecta — miden lo mismo |
| `daily_work_hours` ↔ `stress_level` | **+0.60** | Horas = predictor más fuerte de estrés |
| `screen_time` ↔ `stress_level` | **+0.55** | Cadena causal: pantalla → estrés |
| `bugs_per_day` ↔ `stress_level` | **+0.49** | Carga operativa eleva el estrés |
| `meetings_per_day` ↔ `stress_level` | **+0.35** | Reuniones generan estrés adicional |
| `sleep_hours` ↔ `stress_level` | **−0.25** | Sueño protege contra el estrés |
| `age` / `experience_years` con todo | **< 0.03** | No predicen burnout en este dataset |

**Implicación crítica:** La correlación `daily_work_hours` ↔ `screen_time` de r=0.93 introduce **redundancia real** en el espacio de features. Mantener ambas le da el doble de peso al eje de horas en K-Means. Se documenta como limitación y se propone mejora.

---

## Paso 4 — Selección de variables

Se excluyen del modelo:

- `burnout_level` — variable TARGET (data leakage)
- Cualquier columna de identificación (`id`, `employee_id`, `name`, `date`) — no existen en este dataset, pero el código los busca y excluye si los encuentra

**Variables que entran al modelo:** las 11 numéricas restantes.

---

## Paso 5 — Preprocesamiento

### 5A — ColumnTransformer + OneHotEncoder

Se usa una arquitectura de pipeline limpia:

```python
# Pipeline numérico: imputar con mediana
num_pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='median'))
])

# Pipeline categórico: imputar con moda + OneHotEncoder
cat_pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='most_frequent')),
    ('encoder', OneHotEncoder(handle_unknown='ignore', sparse_output=False))
])

# Combinar ambos
preprocessor = ColumnTransformer(transformers=[
    ('num', num_pipeline, num_cols_model),
    ('cat', cat_pipeline, cat_cols_model)
])
```

**¿Por qué OneHotEncoder y no LabelEncoder?**

LabelEncoder convierte categorías en números enteros (por ejemplo: Low=0, Medium=1, High=2), lo que introduce un **orden artificial** que no existe entre las categorías. Esto distorsiona las distancias euclidianas que K-Means y DBSCAN usan para calcular similitudes. OneHotEncoder crea una columna binaria independiente por categoría, eliminando el problema.

> En este dataset específico no hay variables categóricas entre las features (solo `burnout_level` que está excluida), por lo que el bloque OHE no genera columnas adicionales. Pero la arquitectura está lista para datasets con variables categóricas.

### 5B — Verificación visual antes/después de imputar

Se grafican histogramas comparativos para las columnas que tenían NaN, verificando que la imputación con mediana no deformó la distribución. La mediana se marca con línea vertical para confirmar el valor usado.

### 5C — Diagnóstico automático de Scaler

Antes de escalar se evalúan tres criterios para cada variable:

| Criterio | Herramienta | Umbral |
|---|---|---|
| Outliers | Método IQR (Q1 − 1.5·IQR, Q3 + 1.5·IQR) | > 2 % de valores |
| Asimetría | Skewness | \|skew\| > 1 |
| Normalidad | Test Shapiro-Wilk (muestra de 500) | p-valor < 0.05 |

**Decisión automática:**
- Si > 2 % de outliers O > 30 % de variables con skewness alto → **RobustScaler** (usa mediana e IQR, resistente a extremos)
- En caso contrario → **StandardScaler** (z-score estándar: media 0, desviación 1)

En este dataset: 0 outliers IQR en todas las variables → **StandardScaler seleccionado**.

### 5D — Escalado adaptativo

Se aplica el scaler seleccionado automáticamente sobre el dataset imputado. Se verifica que post-escalado la media ≈ 0 y la desviación ≈ 1.

**¿Por qué escalar?** K-Means y DBSCAN calculan distancias euclidianas. Si `stress_level` va de 0 a 100 y `commits_per_day` va de 0 a 10, la primera variable dominaría artificialmente las distancias. El escalado pone todas las variables en la misma escala.

---

→ Anterior: [01 — Contexto y Dataset](01-contexto-y-dataset.md)  
→ Siguiente: [03 — K-Means](03-kmeans.md)
