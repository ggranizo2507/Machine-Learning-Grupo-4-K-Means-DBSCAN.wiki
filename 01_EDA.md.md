# 📊 Análisis Exploratorio de Datos (EDA)

> **Pasos 3A–3H del Notebook**

El EDA tiene un propósito concreto: tomar **decisiones fundamentadas** sobre qué variables entran al modelo, qué scaler usar y qué estructura tiene el dataset antes de tocar cualquier modelo.

---

## 3A — Estructura General del Dataset

```python
df_raw.info()
df_raw.describe()
```

| Dimensión | Valor |
|-----------|-------|
| Filas | 7,000 |
| Columnas | 12 |
| Variables numéricas | 11 |
| Variables categóricas | 1 (`burnout_level`) |
| NaN por columna | ~140 (2.0% exacto) |

---

## 3B — Diagnóstico de Valores Faltantes

Los valores nulos se distribuyen de forma **dispersa e independiente** entre columnas (patrón MCAR — Missing Completely At Random):

- 1,352 filas tienen 1 NaN
- 146 filas tienen 2 NaN
- 12 filas tienen 3 NaN
- **Ninguna fila está completamente vacía**

**Estrategia de imputación:** mediana por columna numérica (no la media, para preservar la naturaleza discreta de las variables de conteo como `caffeine_intake`, `bugs_per_day`, etc.).

> ⚠️ La imputación se aplica en el Paso 5 dentro del pipeline, con `fit` exclusivamente sobre datos de train.

---

## 3C — Distribuciones de Variables

Las variables del dataset se dividen en dos grupos con comportamiento visual distinto en histogramas:

| Tipo | Variables |
|------|-----------|
| **Continuas** | `daily_work_hours`, `sleep_hours`, `screen_time`, `exercise_hours`, `stress_level` |
| **Conteo discreto** | `caffeine_intake`, `bugs_per_day`, `commits_per_day`, `meetings_per_day`, `age`, `experience_years` |

Las variables discretas producen **histogramas escalonados** — esto es correcto, no un error.

---

## 3D — ¿Dataset Real o Sintético?

Tres señales confirman que el dataset fue generado artificialmente:

### Señal 1: Skewness próximo a cero
```
Datos reales → |skew| > 0.5 en la mayoría de variables laborales
Este dataset → skewness máximo: 0.06 en todas las variables
```

### Señal 2: Cero outliers IQR
```
Datos reales → siempre tienen algunos outliers
Este dataset → 0 outliers en las 11 columnas numéricas
```

### Señal 3: Patrón NaN uniforme
```
Datos reales → NaN agrupados en ciertos momentos o sujetos
Este dataset → NaN distribuidos al 2.0% exacto e independiente por columna (MCAR)
```

**Implicaciones para el modelo:**
- El scaler elegido es **StandardScaler** (sin outliers ni asimetría)
- Las fronteras entre clusters serán **difusas** (sin extremos naturales)
- Los resultados no se generalizan directamente a datos reales

---

## 3E — Poder Discriminatorio del Target

Se analiza `burnout_level` (sin usarla en el modelo) para identificar visualmente qué variables la diferencian mejor:

| Variable | Correlación r con burnout | Decisión |
|----------|--------------------------|----------|
| `stress_level` | **+0.91** | 🚫 Leakage determinista |
| `daily_work_hours` | **+0.55** | ✅ Incluir |
| `screen_time` | **+0.50** | 🚫 Redundante (r=0.93 con daily_work_hours) |
| `bugs_per_day` | **+0.46** | ✅ Incluir (en carga_operativa) |
| `meetings_per_day` | **+0.32** | ✅ Incluir (en carga_operativa) |
| `sleep_hours` | **−0.22** | ✅ Incluir (factor protector) |
| `caffeine_intake` | **+0.18** | ✅ Incluir |
| `exercise_hours` | **−0.10** | ✅ Incluir (en indice_recuperacion) |
| `commits_per_day` | **−0.01** | 🚫 No discrimina |
| `age` | **+0.01** | 🚫 No discrimina |
| `experience_years` | **−0.02** | 🚫 No discrimina |

> **Nota metodológica:** La correlación mostrada es Pearson sobre `burnout_level` codificado ordinalmente (Low=0, Medium=1, High=2). Es una aproximación exploratoria válida para comparación visual, no una medida formal.

---

## 3F — Mapa de Calor de Correlaciones

El heatmap de Pearson sobre el dataset completo revela las relaciones más importantes:

| Par de variables | Correlación r | Interpretación |
|-----------------|---------------|----------------|
| `daily_work_hours` ↔ `screen_time` | **+0.93** | Prácticamente miden lo mismo → redundancia |
| `daily_work_hours` ↔ `stress_level` | **+0.60** | Mayor predictor individual de estrés |
| `screen_time` ↔ `stress_level` | **+0.55** | Cadena causal: pantalla → carga → estrés |
| `bugs_per_day` ↔ `stress_level` | **+0.49** | Carga operativa independiente de horas |
| `meetings_per_day` ↔ `stress_level` | **+0.35** | Interrupciones → estrés |
| `sleep_hours` ↔ `stress_level` | **−0.25** | Relación protectora |

### ⚠️ Implicación para el modelo

La alta correlación `daily_work_hours` ↔ `screen_time` (r=0.93) significa que el espacio de variables tiene **redundancia real**. Mantener ambas inflaría artificialmente la importancia del "eje de horas de trabajo" en K-Means.

**Acción:** `screen_time` se excluye antes del clustering.

---

## 3G — Diagnóstico `commits_per_day`

Se verifica empíricamente si `commits_per_day` discrimina burnout:

```
Correlación commits_per_day ↔ burnout_level: r = -0.01

Distribución burnout por cuartil de commits:
  Q1 (pocos commits):  High=26.1%  Medium=49.9%  Low=24.0%
  Q2:                  High=26.0%  Medium=49.9%  Low=24.1%
  Q3:                  High=26.1%  Medium=49.9%  Low=24.0%
  Q4 (muchos commits): High=25.5%  Medium=49.9%  Low=24.6%
```

**Conclusión:** Los porcentajes de burnout son prácticamente idénticos en todos los cuartiles. `commits_per_day` **no discrimina en absoluto** y se excluye.

---

## 3H — Correlación de Spearman vs Pearson

Spearman detecta relaciones monotónicas (no solo lineales). La comparativa revela:

```
Pares con diferencia |Spearman - Pearson| > 0.10: NINGUNO
Diferencia máxima en todo el dataset: 0.009
```

**Interpretación:** En este dataset sintético con distribuciones uniformes y sin outliers, las relaciones son predominantemente lineales. **Pearson es suficiente.**

> Esta comparativa es metodológicamente correcta como paso de validación. En datos reales con asimetría y outliers genuinos, la diferencia podría ser relevante.

---

## Resumen del EDA: Decisiones Accionables

| Variable | Decisión | Razón principal |
|----------|----------|-----------------|
| `burnout_level` | 🚫 Excluir del modelo | TARGET — usarla sería hacer trampa |
| `stress_level` | 🚫 Excluir | Codificación determinista del target (99.99%) |
| `age` | 🚫 Excluir | r < 0.02 con todo |
| `experience_years` | 🚫 Excluir | r < 0.02 con todo |
| `screen_time` | 🚫 Excluir | Redundante (r=0.93 con daily_work_hours) |
| `commits_per_day` | 🚫 Excluir | r=−0.01 con burnout; sin discriminación |
| `daily_work_hours` | ✅ Al modelo (vía FE) | Mayor poder individual |
| `sleep_hours` | ✅ Al modelo (vía FE) | Factor protector principal |
| `bugs_per_day` | ✅ Al modelo (vía FE) | Carga técnica |
| `meetings_per_day` | ✅ Al modelo (vía FE) | Interrupción cognitiva |
| `caffeine_intake` | ✅ Al modelo | Compensación energética |
| `exercise_hours` | ✅ Al modelo (vía FE) | Segundo factor protector |

---

← [Inicio](00_Inicio.md) | [Feature Engineering →](02_Feature_Engineering)
