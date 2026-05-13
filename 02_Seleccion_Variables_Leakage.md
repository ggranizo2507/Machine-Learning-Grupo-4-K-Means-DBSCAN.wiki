# 🚫 02 · Selección de Variables y Análisis de Leakage

> [← 01 Dataset](./01_Dataset.md) · [🏠 Home](./Home.md) · [03 Feature Engineering →](./03_Feature_Engineering.md)

---

## La decisión más crítica del proyecto

Antes de entrenar cualquier modelo, el notebook toma las decisiones de exclusión de variables más importantes del análisis. Un error aquí invalida todos los resultados posteriores.

**Regla fundamental:** en aprendizaje no supervisado orientado a descubrir perfiles latentes, el modelo debe aprender exclusivamente de variables que representan *causas* observables del comportamiento, **nunca de la etiqueta resultado**.

---

## Variables excluidas del modelo

| Variable | Razón principal | Tipo de problema |
|---|---|---|
| `burnout_level` | TARGET — incluirla es hacer trampa | Leakage directo |
| `stress_level` | Codificación determinista del target (99.99%) | Leakage indirecto |
| `screen_time` | Redundante con `daily_work_hours` (r = 0.93) | Redundancia crítica |
| `age` | Sin poder discriminatorio (r < 0.02 con todo) | Sin señal |
| `experience_years` | Sin poder discriminatorio (r < 0.02 con todo) | Sin señal |
| `commits_per_day` | No discrimina burnout en ningún cuartil (r = −0.01) | Sin señal |

---

## ¿Por qué excluir `burnout_level`?

Cuatro razones metodológicas:

1. **Es el TARGET:** representa la etiqueta resultado que queremos *comparar después*, no aprender durante el entrenamiento.
2. **Evita trampa:** el modelo re-descubriría la etiqueta, no patrones latentes de comportamiento.
3. **Simula producción real:** en campo, `burnout_level` puede no estar disponible. El modelo debe funcionar solo con variables observables.
4. **Descubre causas:** el clustering debe revelar estructura en el comportamiento (horas, hábitos), no en la clasificación resultante.

**El papel correcto de `burnout_level`:** validación externa posterior al entrenamiento, nunca como input.

---

## Análisis de data leakage: `stress_level` (Paso 4)

### ¿Por qué es un caso de leakage?

`stress_level` está definida en el dataset como una variable *calculada* ("Calculated stress score"), no medida directamente. Es probable que sea una combinación lineal de otras variables del dataset, lo que explica su correlación de r = 0.91 con `burnout_level`.

### Verificación determinista (código del Paso 4)

El notebook verifica con código si `stress_level` puede predecir `burnout_level` con una regla simple de umbrales:

```python
def regla_stress(x):
    if x < 35:    return 'Low'
    elif x < 70:  return 'Medium'
    else:         return 'High'
```

**Resultado:**

```
Regla: stress < 35 → Low | stress < 70 → Medium | stress ≥ 70 → High

Precisión: 99.99%  (6,721 de 6,722 casos correctos)
Errores  : 1       (error puntual del generador del dataset)

Rangos observados por burnout_level:
  Low    : stress ∈ [0.00,  35.00]   ← sin solapamiento
  Medium : stress ∈ [35.02, 69.97]   ← sin solapamiento
  High   : stress ∈ [70.01, 100.00]  ← sin solapamiento
```

### Conclusión del análisis

Los rangos de `stress_level` son **mutuamente excluyentes y sin solapamiento**: no es una variable con correlación alta, es la misma información que `burnout_level` expresada en escala numérica continua.

Incluir `stress_level` equivaldría exactamente a incluir `burnout_level` codificado como número continuo. El modelo no descubriría perfiles de comportamiento — segmentaría directamente por nivel de estrés, que es la misma información que la etiqueta resultado.

---

## Experimento comparativo: CON vs SIN `stress_level`

Para ilustrar el impacto, el notebook ejecuta un experimento con K-Means comparando ambos escenarios:

| k | Escenario | Silhouette | Pureza burnout |
|---|---|---|---|
| 2 | **CON stress_level** | mayor | mayor |
| 2 | **SIN stress_level** | — | — |
| 2 | **Δ (CON − SIN)** | positivo | positivo |
| 3 | **CON stress_level** | mayor | mayor |
| 3 | **SIN stress_level** | — | — |
| 3 | **Δ (CON − SIN)** | positivo | positivo |

**Lectura crítica del experimento:**
- Δ Pureza positivo → CON `stress_level`, el modelo *redescubre* `burnout_level` en lugar de patrones latentes
- Δ Silhouette positivo → CON `stress_level`, los clusters parecen más compactos, pero esto es porque está segmentando por el target, no por causas de comportamiento

> ⚠️ Un Silhouette más alto no siempre indica un modelo mejor. En este caso indica que el modelo está haciendo trampa: sus clusters son más compactos porque están definidos por una variable que replica exactamente el target.

---

## Diagnóstico de `commits_per_day` (Paso 3G)

El notebook verifica explícitamente si `commits_per_day` discrimina entre niveles de burnout:

```
Correlación commits_per_day ↔ burnout_level: r = −0.01

Distribución de burnout_level por cuartil de commits_per_day:
  Q1 (bajo)  : High 26.1% | Medium 33.2% | Low 40.7%
  Q2         : High 26.0% | Medium 33.5% | Low 40.5%
  Q3         : High 26.1% | Medium 33.4% | Low 40.5%
  Q4 (alto)  : High 25.5% | Medium 33.0% | Low 41.5%

→ Los % de burnout son prácticamente idénticos en todos los cuartiles.
  commits_per_day no discrimina en absoluto.
```

**Conclusión:** `commits_per_day` es ruido puro respecto al burnout. Se excluye del modelo.

---

## Redundancia `daily_work_hours` ↔ `screen_time`

La correlación r = 0.93 entre estas dos variables significa que prácticamente miden lo mismo: tiempo activo en modo trabajo.

**Consecuencia para K-Means:** las distancias euclidianas son la base de K-Means. Si dos variables están correlacionadas en r = 0.93, esa dimensión del espacio tiene el doble de peso en el cálculo de distancias. Los clusters resultantes están sesgados artificialmente hacia el "eje de horas de trabajo".

**Decisión:** eliminar `screen_time`. Se retiene `daily_work_hours` porque tiene mayor correlación individual con `burnout_level` (+0.55 vs +0.50).

---

## Resumen de decisiones

```
Paso 3 (EDA) → identifica candidatos a excluir con evidencia de correlaciones
Paso 4       → confirma exclusiones y añade análisis de leakage
Paso 4A      → tabla consolidada final antes del feature engineering

Variables que ENTRAN al espacio del modelo:
✅ caffeine_intake       (r = +0.18 con burnout, señal real)
✅ daily_work_hours      (r = +0.55, mayor poder individual)  ← absorbida por ratio_trabajo_descanso
✅ sleep_hours           (r = −0.22, factor protector)        ← absorbida por dos features
✅ bugs_per_day          (r = +0.46)                          ← absorbida por carga_operativa
✅ meetings_per_day      (r = +0.32)                          ← absorbida por carga_operativa
✅ exercise_hours        (r = −0.10, factor protector)        ← absorbida por indice_recuperacion

Variables que NO entran:
🚫 burnout_level         → TARGET
🚫 stress_level          → leakage 99.99%
🚫 screen_time           → redundante r=0.93
🚫 age                   → sin señal r=0.01
🚫 experience_years      → sin señal r=−0.02
🚫 commits_per_day       → sin señal r=−0.01
```

Las variables marcadas como "absorbidas" no entran directamente sino a través de features compuestas construidas en el Paso 4B (ver siguiente página).

---

> [← 01 Dataset](./01_Dataset.md) · [🏠 Home](./Home.md) · [03 Feature Engineering →](./03_Feature_Engineering.md)
