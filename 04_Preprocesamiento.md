# 🧹 04 — Preprocesamiento

> **Navegación:** [← Feature Engineering](03_Seleccion_Variables_Feature_Engineering) · [K-Means →](05_KMeans_Seleccion_k_y_Entrenamiento)

---

## ¿Por qué es crítico el preprocesamiento en clustering?

K-Means calcula distancias euclidianas. Si `stress_level` tuviera rango 0–100 y `meetings_per_day` rango 0–10, K-Means daría 10 veces más peso a la primera sin que eso refleje ninguna diferencia de importancia real. El escalado garantiza que todas las variables compiten en igualdad de condiciones.

---

## Pipeline de preprocesamiento — 4 etapas (Pasos 5A–5D)

```
PASO 5A  →  Split train/val  +  ColumnTransformer  +  Imputación
PASO 5B  →  Diagnóstico automático de Scaler (test Shapiro-Wilk)
PASO 5C  →  Escalado adaptativo (StandardScaler elegido)
PASO 5D  →  Verificación visual antes/después del escalado
```

---

## Paso 5A — Split train/val + Imputación

### Split

```python
X_train, X_val = train_test_split(df_model, test_size=0.20, random_state=42)
# Train: ~5,600 registros (80%)
# Val:   ~1,400 registros (20%)
```

**¿Para qué sirve el split en clustering?**

1. **Imputer y scaler honestos:** si se ajustan con todos los datos, sus parámetros incorporan información de registros que deberían ser "nuevos" para el modelo.
2. **Validación externa honesta:** al comparar los clusters con `burnout_level` al final, es más riguroso hacerlo sobre datos no vistos durante la calibración de los preprocesadores.

> ⚠️ **Regla crítica:** el `SimpleImputer` y el `StandardScaler` se ajustan con `fit` **solo en train** y se aplican con `transform` en val. Nunca `fit_transform` sobre todo el dataset junto.

### Imputación

Estrategia: **mediana** para todas las variables numéricas.

La mediana es robusta ante valores extremos futuros y produce valores enteros coherentes para variables de conteo. Con distribuciones simétricas (como en este dataset sintético), media y mediana son prácticamente equivalentes — la mediana es la elección metodológicamente más conservadora.

Las features nuevas heredan NaN de las variables originales que las componen. Como los NaN están en filas distintas (patrón MCAR), las features nuevas acumulan aproximadamente el doble de NaN (~277 por columna, ~4%). El imputer rellena todos correctamente con medianas calculadas solo desde train.

---

## Paso 5B — Diagnóstico automático de Scaler

Antes de escalar, el notebook evalúa si los datos tienen outliers significativos usando la regla IQR y el test de **Shapiro-Wilk** sobre muestras de 500 registros de train.

| Condición | Scaler seleccionado |
|-----------|---------------------|
| Sin outliers significativos + distribución simétrica | **StandardScaler** (z-score: µ=0, σ=1) |
| Outliers detectables + distribución asimétrica | RobustScaler (mediana e IQR) |

**Resultado en este dataset:** cero outliers IQR y skewness máximo 0.06 → **StandardScaler** seleccionado automáticamente.

> ⚠️ Nota sobre Shapiro-Wilk: con muestras de n=500 el test es muy sensible y rechazará H₀ (normalidad) incluso para distribuciones casi normales. En este dataset sintético siempre detecta no-normalidad (p < 0.05) — esto es correcto, pero la decisión del scaler se basa principalmente en outliers y skewness, no en el p-valor.

---

## Paso 5C — Escalado y aliases

```python
SCALER_ELEGIDO.fit(df_train_prep)      # Solo train
X_train_scaled = SCALER_ELEGIDO.transform(df_train_prep)
X_val_scaled   = SCALER_ELEGIDO.transform(df_val_prep)   # No re-ajusta

X_scaled = X_train_scaled  # Alias explícito — solo representa el split de train
```

Después del escalado: µ post-escalado train ≈ 0 y σ ≈ 1. El µ de val ≠ 0 — esto es esperado y correcto, no un error.

---

## Paso 5D — Verificación visual

Panel de histogramas comparando las distribuciones **antes** (azul) y **después** (verde) del escalado para las primeras 6 variables. Confirma que el StandardScaler centró y normalizó cada variable sin distorsionar su forma.

---

## Resultado del preprocesamiento

| Conjunto | Registros | Variables | Estado |
|----------|-----------|-----------|--------|
| X_train_scaled | ~5,600 | 4 | Imputado + escalado · para entrenar |
| X_val_scaled | ~1,400 | 4 | Imputado + escalado · para validar |

---

> **Navegación:** [← Feature Engineering](03_Seleccion_Variables_Feature_Engineering.md) · [K-Means →](05_KMeans_Seleccion_k_y_Entrenamiento.md)
