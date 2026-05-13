# 🧹 04 · Preprocesamiento

> [← 03 Feature Engineering](./03_Feature_Engineering) · [🏠 Home](./Home) · [05 K-Means selección k →](./05_KMeans_Seleccion_k)

---

## Arquitectura del preprocesamiento

```
df_model (4 variables · 7,000 registros)
         │
         ▼
  train_test_split (80% / 20% · random_state=42)
         │
    ┌────┴────┐
    │         │
X_train    X_val
(5,600)   (1,400)
    │         │
    ▼         │
SimpleImputer  │   ← fit SOLO en train
(mediana)      │
    │          │
    ├──── transform → X_train_prep
    └──── transform → X_val_prep   ← transform solo, sin refit
              │
              ▼
    Diagnóstico automático de Scaler
    (outliers IQR + skewness sobre train)
              │
    StandardScaler (o RobustScaler si aplica)
              │   ← fit SOLO en train
              │
              ├──── transform → X_train_scaled = X_scaled
              └──── transform → X_val_scaled
```

---

## Paso 5A — Split train/val

### ¿Por qué hacer split en clustering no supervisado?

Aunque el clustering no tiene variable objetivo, el split es metodológicamente necesario por dos razones:

**Razón 1 — Imputer y scaler honestos:**
Si el imputer y el scaler se ajustan con todos los datos, sus parámetros (mediana, media, desviación estándar) incorporan información de registros que deberían ser "nuevos" para el modelo. En producción, un desarrollador nuevo no debería haber influido en la calibración del preprocesador.

**Razón 2 — Validación externa honesta:**
Al comparar los clusters con `burnout_level` al final, es más riguroso hacerlo sobre datos que el modelo no usó para ajustar sus parámetros internos.

### Regla crítica del pipeline

| ✅ Correcto | ❌ Incorrecto |
|---|---|
| `imputer.fit(X_train)` → `imputer.transform(X_train)` → `imputer.transform(X_val)` | `imputer.fit_transform(X_completo)` |
| `scaler.fit(X_train)` → `scaler.transform(X_train)` → `scaler.transform(X_val)` | `scaler.fit_transform(X_completo)` |

### Parámetros del split

```python
X_train, X_val = train_test_split(
    df_model,
    test_size=0.20,
    random_state=42     # reproducibilidad
    # Sin estratificación por burnout_level — no supervisado
)

# Train : 5,600 registros (80%)
# Val   : 1,400 registros (20%)
```

> 💡 Con 7,000 registros, la distribución de clases en train y val será naturalmente equilibrada por la ley de los grandes números. En datasets pequeños sí sería recomendable estratificar incluso en clustering.

---

## Paso 5A — Imputación de NaN

### Arquitectura Pipeline

```python
num_pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='median'))
])

cat_pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='most_frequent')),
    ('encoder', OneHotEncoder(handle_unknown='ignore', sparse_output=False))
])
# OneHotEncoder incluido por compatibilidad general;
# el espacio final de este dataset es completamente numérico

preprocessor = ColumnTransformer(transformers=[
    ('num', num_pipeline, num_cols_model),
    ('cat', cat_pipeline, cat_cols_model)   # vacío en este dataset
], remainder='drop')

# ✅ CORRECTO: fit solo en train
preprocessor.fit(X_train)
X_train_prep = preprocessor.transform(X_train)
X_val_prep   = preprocessor.transform(X_val)
```

### ¿Por qué mediana y no media?

| Estrategia | Ventaja | Cuándo usar |
|---|---|---|
| **Mediana** | Robusta ante asimetría. Para variables de conteo produce valores enteros coherentes | `caffeine_intake`, `bugs_per_day`, `meetings_per_day` — variables discretas enteras |
| **Media** | Matemáticamente más simple | Solo con distribuciones perfectamente simétricas sin valores extremos |

La mediana garantiza que el valor imputado sea **estadísticamente representativo** de la distribución y coherente con la naturaleza de la variable.

### NaN en features nuevas (herencia)

Las features compuestas heredan NaN de cada variable original que las compone. Como los NaN están distribuidos en filas distintas (patrón MCAR), las features nuevas acumulan aproximadamente el doble de NaN:

```
Variables originales: ~140 NaN por columna (2.0%)
Features nuevas      : ~277 NaN por columna (4.0%)  ← combinan 2 variables con NaN
```

El imputer rellena todos estos NaN con la mediana calculada exclusivamente desde los datos de train.

### Medianas aprendidas desde train

El notebook imprime las medianas de imputación para transparencia y auditoría:

```
Variable                           mediana
caffeine_intake                    X.XXXX
ratio_trabajo_descanso             X.XXXX
carga_operativa                    X.XXXX
indice_recuperacion                X.XXXX
```

---

## Paso 5B — Diagnóstico automático de Scaler

El notebook evalúa tres criterios sobre los datos de train antes de elegir el scaler:

### Criterios evaluados

```
Variable                  Outliers IQR    % Outliers    Skewness
caffeine_intake           0               0.0%          ~0.001
ratio_trabajo_descanso    0               0.0%          ~0.012
carga_operativa           0               0.0%          ~0.003
indice_recuperacion       0               0.0%          ~0.008

Outliers totales: 0 (0.00%)
Variables con skewness > 1: 0/4
```

### Lógica de decisión automática

```python
if pct_total_out > 2 or skew_extrema > len(num_cols_model) * 0.3:
    SCALER_ELEGIDO = RobustScaler()     # ← si hay outliers o asimetría severa
else:
    SCALER_ELEGIDO = StandardScaler()   # ← si distribución es uniforme/normal
```

### Resultado para este dataset

```
✅ StandardScaler seleccionado
   Razón: distribución uniforme sintética, sin outliers IQR,
          sin variables con |skewness| > 1
```

| Scaler | Cuándo elegirlo | Fórmula |
|---|---|---|
| **StandardScaler** | Sin outliers, distribución uniforme o normal | `(x − μ) / σ` |
| **RobustScaler** | Con outliers, distribución asimétrica | `(x − mediana) / IQR` |

> 📌 Nota sobre Shapiro-Wilk: con n = 500, el test es muy sensible y rechazará H₀ (normalidad) incluso para distribuciones casi normales. El p-valor de Shapiro no es el criterio principal — los outliers IQR y el skewness son los determinantes de la decisión.

---

## Paso 5C — Escalado adaptativo

```python
SCALER_ELEGIDO.fit(df_train_prep)           # fit SOLO en train
X_train_scaled = SCALER_ELEGIDO.transform(df_train_prep)
X_val_scaled   = SCALER_ELEGIDO.transform(df_val_prep)

X_scaled = X_train_scaled   # alias explícito — representa SOLO el split de train
```

**Verificación post-escalado:**

```
μ post-escalado train : ≈ 0.000000000  (esperado: media centrada en 0)
σ post-escalado train : ≈ 1.000000000  (esperado: desviación estándar = 1)
μ post-escalado val   : ≈ ≠ 0          (esperado: val no fue usado en fit)
σ post-escalado val   : ≈ ≠ 1          (esperado)
```

La pequeña diferencia entre train y val es **señal de corrección metodológica**: el scaler fue calibrado solo con train, por lo que los datos de val no tienen media exactamente 0 ni desviación estándar exactamente 1.

---

## Paso 5D — Verificación visual ANTES vs DESPUÉS

El notebook genera histogramas comparativos para confirmar que:

1. Las formas de distribución se preservan (solo cambia la escala)
2. Los valores están centrados en 0 tras el escalado
3. No se introducen distorsiones en la transformación

---

## Resumen del preprocesamiento

| Paso | Operación | Calibrado con | Aplicado a |
|---|---|---|---|
| Split | `train_test_split(test_size=0.20)` | — | `df_model` completo |
| Imputación | `SimpleImputer(strategy='median')` | Solo train (5,600) | Train + val |
| Escalado | `StandardScaler()` | Solo train (5,600) | Train + val |
| NaN finales | 0 en ambos splits | Verificado en celda diagnóstico | — |

### Variables del espacio tras preprocesamiento

```python
FEATURES_MODEL = ['caffeine_intake',
                  'ratio_trabajo_descanso',
                  'carga_operativa',
                  'indice_recuperacion']

# X_scaled     → 5,600 × 4  (train — input de K-Means y DBSCAN)
# X_val_scaled → 1,400 × 4  (val — input de validación)
```

---

> [← 03 Feature Engineering](./03_Feature_Engineering) · [🏠 Home](./Home) · [05 K-Means selección k →](./05_KMeans_Seleccion_k)
