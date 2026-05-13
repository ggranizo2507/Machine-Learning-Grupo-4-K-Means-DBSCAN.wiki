# 📊 01 · Dataset

> [🏠 Home](./Home) · **01 Dataset** · [02 Selección de Variables y Leakage →](./02_Seleccion_Variables_Leakage)

---

## Fuente y dimensiones

| Atributo | Valor |
|---|---|
| **Nombre** | Developer Burnout Prediction Dataset |
| **Origen** | [Kaggle — asifxzaman](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) |
| **Registros** | 7,000 |
| **Variables** | 12 (11 numéricas + 1 categórica target) |
| **NaN por columna** | ~140 (~2.0%) |
| **Naturaleza** | Sintético (ver diagnóstico más abajo) |

---

## Diccionario de variables

| Variable | Tipo | Rango aproximado | Descripción |
|---|---|---|---|
| `age` | Continua (discreta práctica) | 18–60 años | Edad del desarrollador |
| `experience_years` | Continua (discreta práctica) | 0–30 años | Años totales de experiencia en programación |
| `daily_work_hours` | Continua | 4–14 horas | Horas promedio de trabajo por día |
| `sleep_hours` | Continua | 4–10 horas | Horas promedio de sueño diario |
| `caffeine_intake` | Discreta entera | 0–10 bebidas | Bebidas con cafeína consumidas por día |
| `bugs_per_day` | Discreta entera | 0–30 bugs | Bugs producidos diariamente |
| `commits_per_day` | Discreta entera | 0–30 commits | Commits de código por día |
| `meetings_per_day` | Discreta entera | 0–10 reuniones | Reuniones diarias |
| `screen_time` | Continua | 4–16 horas | Tiempo total frente a pantalla por día |
| `exercise_hours` | Continua | 0–3 horas | Tiempo de ejercicio físico diario |
| `stress_level` | Continua calculada | 0–100 puntos | Puntuación de estrés calculada *(ver Paso 4)* |
| `burnout_level` | Categórica | Low / Medium / High | **Variable objetivo — TARGET** |

### Clasificación por comportamiento en histograma

El dataset contiene dos grupos de variables con comportamiento visual distinto:

| Tipo | Variables |
|---|---|
| **Continuas** — histograma suave | `daily_work_hours`, `sleep_hours`, `screen_time`, `exercise_hours`, `stress_level` |
| **Conteo discreto entero** — histograma escalonado | `caffeine_intake`, `bugs_per_day`, `commits_per_day`, `meetings_per_day`, `age`, `experience_years` |

> Los histogramas escalonados de las variables discretas son correctos, no un error de los datos.

---

## Distribución del target `burnout_level`

El dataset tiene distribución balanceada entre las tres clases (resultado de su generación sintética):

| Clase | Frecuencia aprox. | % |
|---|---|---|
| Low | ~2,333 | ~33.3% |
| Medium | ~2,333 | ~33.3% |
| High | ~2,333 | ~33.3% |

> Esta distribución perfectamente uniforme es en sí misma una señal de dataset sintético.

---

## Diagnóstico de naturaleza sintética (Paso 3D)

El notebook ejecuta un diagnóstico automático de tres señales que distinguen datos reales de datos sintéticos. Las tres confirman la naturaleza artificial de este dataset.

### Señal 1 — Skewness cercano a cero

En datos reales de comportamiento laboral, las variables suelen tener asimetría `|skew| > 0.5` (distribuciones sesgadas a la derecha por valores extremos). En este dataset:

```
Variable              Skewness   Veredicto
daily_work_hours      +0.01      🤖 Sintético (|skew| < 0.5)
sleep_hours           −0.02      🤖 Sintético
bugs_per_day          +0.03      🤖 Sintético
caffeine_intake        0.00      🤖 Sintético
... (todas similares, máximo global: 0.06)
```

### Señal 2 — Cero outliers IQR

Con 7,000 registros de comportamiento humano, es estadísticamente imposible no tener ningún outlier genuino:

```
Variable              Outliers IQR
daily_work_hours      0
sleep_hours           0
bugs_per_day          0
meetings_per_day      0
... (TODAS: 0 outliers)

→ Total: 0 outliers en todo el dataset
```

### Señal 3 — NaN en patrón MCAR

Los valores faltantes están distribuidos de forma completamente aleatoria e independiente entre columnas (Missing Completely At Random). En datos reales, los NaN suelen tener causas sistemáticas correlacionadas.

```
NaN por columna: exactamente ~140 (2.0%)
Filas con 1 NaN  : 1,352
Filas con 2 NaN  :   146
Filas con 3 NaN  :    12
Filas sin NaN    : ~5,490

Pares con NaN exactamente en las mismas filas: 0 de todos los pares
→ Patrón MCAR confirmado
```

---

## Implicaciones del diagnóstico para el modelo

| Implicación | Detalle práctico |
|---|---|
| **Scaler elegido** | StandardScaler (sin outliers ni asimetría → RobustScaler no es necesario) |
| **Fronteras de cluster** | Serán difusas — no hay extremos naturales que delimiten grupos |
| **k óptimo** | Puede ser diferente al k con datos reales de campo |
| **Generalización** | Los resultados no deben trasladarse directamente a poblaciones reales sin recalibración |
| **Valor del análisis** | El pipeline metodológico es completamente válido y reproducible en datos reales |

---

## Correlaciones clave identificadas en el EDA (Paso 3F–3H)

### Correlaciones muy altas (redundancia)

| Par | r Pearson | Acción |
|---|---|---|
| `daily_work_hours` ↔ `screen_time` | **+0.93** | Eliminar `screen_time` — redundante |
| `stress_level` ↔ `burnout_level` (ordinal) | **+0.91** | Excluir — leakage determinista |

### Correlaciones moderadas-altas (señal relevante)

| Variable | r con `burnout_level` (ordinal) | Interpretación |
|---|---|---|
| `daily_work_hours` | +0.55 | Predictor más fuerte individual |
| `bugs_per_day` | +0.46 | Carga operativa → estrés |
| `meetings_per_day` | +0.32 | Interrupciones cognitivas |
| `sleep_hours` | −0.22 | Factor protector principal |
| `caffeine_intake` | +0.18 | Señal de compensación energética |
| `exercise_hours` | −0.10 | Segundo factor protector |

### Correlaciones nulas (sin señal)

| Variable | r con `burnout_level` | Decisión |
|---|---|---|
| `commits_per_day` | −0.01 | 🚫 Excluir — sin discriminación en ningún cuartil |
| `age` | +0.01 | 🚫 Excluir |
| `experience_years` | −0.02 | 🚫 Excluir |

### Resultado Pearson vs Spearman (Paso 3H)

Ningún par de variables presentó diferencia `|Spearman − Pearson| > 0.10` (diferencia máxima observada: 0.009). Conclusión: **Pearson es suficiente para este dataset** — las relaciones son predominantemente lineales, consecuencia directa de la distribución uniforme sintética.

---

## Estadísticas descriptivas rápidas

| Variable | Media aprox. | Rango típico |
|---|---|---|
| `age` | ~37 años | 22–55 |
| `experience_years` | ~10 años | 1–25 |
| `daily_work_hours` | ~9 h/día | 4–14 |
| `sleep_hours` | ~6 h/día | 4–10 |
| `caffeine_intake` | ~3 bebidas | 0–10 |
| `bugs_per_day` | ~10 bugs | 0–30 |
| `commits_per_day` | ~13 commits | 0–30 |
| `meetings_per_day` | ~4 reuniones | 0–10 |
| `screen_time` | ~11 h/día | 4–16 |
| `exercise_hours` | ~0.8 h/día | 0–3 |
| `stress_level` | ~52 puntos | 0–100 |

---

> [← Home](./Home) · [02 Selección de Variables y Leakage →](./02_Seleccion_Variables_Leakage)
