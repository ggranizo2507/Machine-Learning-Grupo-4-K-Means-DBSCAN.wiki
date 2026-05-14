# 🧹 Preprocesamiento de Datos

> **Pasos 5A–5D del Notebook**

El preprocesamiento garantiza que los datos lleguen al modelo en una forma adecuada para las métricas de distancia que usan K-Means y DBSCAN, sin contaminar el proceso con información que no debería estar disponible.

---

## Paso 5A — Split Train / Validación

### ¿Por qué hacer split en clustering no supervisado?

Aunque el clustering no tiene variable objetivo, hacer split es fundamental:

| Razón | Explicación |
|-------|-------------|
| **Imputer honesto** | Si el imputer se ajusta con todos los datos, incorpora información de validación en los parámetros de imputación |
| **Scaler honesto** | La mediana y el IQR del scaler no deben "ver" los datos de validación |
| **Validación externa honesta** | Al comparar clusters con `burnout_level` al final, el resultado es más riguroso sobre datos no utilizados |

### Configuración del split

```python
X_train, X_val = train_test_split(df_model, test_size=0.20, random_state=42)
```

| Conjunto | Registros | Porcentaje |
|---------|-----------|------------|
| Train | ~5,600 | 80% |
| Val | ~1,400 | 20% |

> **Nota:** No se estratifica por `burnout_level`. En clustering no supervisado, el target no interviene en ninguna decisión del modelo. Con 7,000 registros, la ley de los grandes números garantiza representatividad natural.

### Regla crítica del pipeline

```
CORRECTO:   imputer.fit(X_train)  →  imputer.transform(X_val)
INCORRECTO: imputer.fit_transform(X_completo)
```

---

## Paso 5A (cont.) — Pipeline de Preprocesamiento

Se usa `ColumnTransformer` + `Pipeline` de scikit-learn para separar el tratamiento de variables numéricas (y categóricas si las hubiera):

```python
num_pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='median'))
])

preprocessor = ColumnTransformer(transformers=[
    ('num', num_pipeline, num_cols_model),
    ('cat', cat_pipeline, cat_cols_model)
], remainder='drop')

# ✅ CORRECTO: fit solo en train
preprocessor.fit(X_train)
X_train_prep = preprocessor.transform(X_train)
X_val_prep   = preprocessor.transform(X_val)
```

### Estrategia de imputación por variable

| Tipo de variable | Estrategia | Razón |
|-----------------|-----------|-------|
| Numéricas continuas | Mediana | Robusta ante distribuciones asimétricas |
| Numéricas de conteo (`caffeine_intake`, etc.) | Mediana | Produce valores enteros coherentes |
| Categóricas (si existieran) | Moda | Valor más frecuente |

> **Nota sobre NaN en features nuevas:** Las features compuestas heredan NaN de cada variable que las forma. Con NaN MCAR al 2% por columna, las features de dos componentes acumulan ~4% de NaN. El imputer los rellena con la mediana de train.

---

## Paso 5B — Diagnóstico Automático de Scaler

Antes de escalar, se evalúa automáticamente qué scaler es adecuado:

### Criterio de decisión

```python
if pct_total_out > 2 or skew_extrema > len(num_cols_model) * 0.3:
    SCALER_ELEGIDO = RobustScaler()    # Outliers o asimetría detectada
else:
    SCALER_ELEGIDO = StandardScaler()  # Distribución normal, sin outliers
```

| Scaler | Cuándo usar | Cómo funciona |
|--------|------------|---------------|
| **StandardScaler** | Sin outliers, distribución cercana a normal | `z = (x - μ) / σ` |
| **RobustScaler** | Con outliers o asimetría significativa | `z = (x - mediana) / IQR` |

### Resultado para este dataset

El diagnóstico (Paso 3D) confirmó que el dataset sintético tiene:
- **0 outliers IQR** en todas las columnas
- **Skewness máximo: 0.06**

→ **StandardScaler es el scaler correcto** para este dataset.

> En datos reales con outliers genuinos, el diagnóstico podría seleccionar RobustScaler automáticamente.

---

## Paso 5C — Escalado Adaptativo

```python
# ✅ CORRECTO: fit solo en train
SCALER_ELEGIDO.fit(df_train_prep)
X_train_scaled = SCALER_ELEGIDO.transform(df_train_prep)
X_val_scaled   = SCALER_ELEGIDO.transform(df_val_prep)
```

### Propiedades del escalado correcto

| Propiedad | Train | Val |
|-----------|-------|-----|
| Media post-escalado | ≈ 0.000000 | ≠ 0 (esperado) |
| Desviación estándar | ≈ 1.000000 | ≈ (varía) |

La media del conjunto de validación **no es cero exactamente** — esto es correcto. El scaler fue calibrado sobre train. Si fuera perfecto sobre val también, indicaría que val y train son idénticos o que hay data leakage.

### Alias utilizados en el notebook

```python
X_scaled  = X_train_scaled   # Alias explícito — solo el split de entrenamiento
df_scaled = pd.DataFrame(X_train_scaled, columns=FEATURES_MODEL)
```

> ⚠️ `X_scaled = X_train_scaled`. Representa el 80% de los datos (train). Para validación se usa `X_val_scaled`.

---

## Paso 5D — Verificación Visual

Se comparan las distribuciones **antes y después del escalado**:

### Lo que debe ocurrir

- Las **formas de las distribuciones** se mantienen (StandardScaler no cambia la forma, solo la escala)
- Los **valores están centrados en 0** con desviación estándar ≈ 1
- **No aparecen outliers nuevos** — si aparecieran, indicaría un error en el preprocesamiento

### Lo que NO debe ocurrir

- Que la distribución cambie de forma (eso indicaría transformación errónea)
- Que los NaN persistan después del escalado (el imputer debe haberlos eliminado)

---

## Resumen del Preprocesamiento

```
df_model (7,000 × 4)
        │
        ▼  train_test_split(test_size=0.20, random_state=42)
        │
   ┌────┴────┐
   ▼         ▼
 Train      Val
 (~5,600)  (~1,400)
   │         │
   ▼         │
 preprocessor.fit(Train)
   │         │
   ▼         ▼
 X_train_prep ← transform(Train)
 X_val_prep   ← transform(Val)
   │         │
   ▼         │
 SCALER.fit(X_train_prep)
   │         │
   ▼         ▼
 X_train_scaled (= X_scaled)
 X_val_scaled
```

**Garantías del pipeline:**
- ✅ El imputer no "vio" datos de validación
- ✅ El scaler no "vio" datos de validación
- ✅ Los NaN fueron eliminados por mediana de train
- ✅ Las distribuciones están centradas en 0, std ≈ 1
- ✅ `burnout_level` no intervino en ninguna decisión

---

← [Feature Engineering](02_Feature_Engineering) | [K-Means →](04_KMeans)
