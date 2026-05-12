# 04 · Feature Engineering

## El Problema del Espacio Original

El dataset tiene 11 variables numéricas. Sin embargo, incluirlas todas en el modelo de clustering presenta tres problemas:

1. **Leakage conceptual:** `stress_level` es una codificación determinista de `burnout_level`.
2. **Redundancia severa:** `daily_work_hours` y `screen_time` tienen r = 0.93.
3. **Variables sin señal:** `age`, `experience_years`, `commits_per_day` tienen r < 0.02 con `burnout_level` en todos los cuartiles.

## Variables Excluidas — Criterio Expandido

| Variable | Razón | Evidencia |
|----------|-------|-----------|
| `burnout_level` | TARGET — incluirla sería hacer trampa | Por definición |
| `stress_level` | Codificación determinista del TARGET | Regla umbrales: 99.99% precisión; rangos sin solapamiento (0–35/35–70/70–100) |
| `age` | Sin poder discriminatorio | r = +0.01 con burnout en todas las pruebas |
| `experience_years` | Sin poder discriminatorio | r = −0.02 con burnout en todas las pruebas |
| `screen_time` | Duplicado de `daily_work_hours` | r = 0.93 (redundancia crítica) |
| `commits_per_day` | Sin poder discriminatorio | r = −0.01; distribución uniforme en todos los cuartiles |

## Variables Compuestas Creadas

El burnout no surge de una sola variable — surge de **desequilibrios y combinaciones**. Las tres features compuestas capturan esas relaciones:

### `ratio_trabajo_descanso = daily_work_hours / sleep_hours`

**Qué captura:** El desequilibrio entre carga laboral y recuperación nocturna.

Un desarrollador con 8h de trabajo y 8h de sueño (ratio = 1.0) tiene un perfil radicalmente distinto a uno con 12h de trabajo y 5h de sueño (ratio = 2.4), aunque sus valores individuales puedan no ser extremos.

> `sleep_hours` tiene mínimo de 4.0 en este dataset — no hay riesgo de división por cero.

### `carga_operativa = bugs_per_day + meetings_per_day`

**Qué captura:** La presión técnica y social combinada del día de trabajo.

Los bugs generan frustración y requieren diagnóstico bajo presión. Las reuniones generan interrupciones que impiden el *flow* de programación. Juntos, representan la carga cognitiva real que va más allá de las horas brutas.

### `indice_recuperacion = sleep_hours + exercise_hours`

**Qué captura:** La capacidad de recuperación física del desarrollador.

En el análisis de correlaciones, `sleep_hours` (r = −0.22) y `exercise_hours` (r = −0.10) son los **únicos dos factores con correlación negativa** con `burnout_level` — los únicos "escudos". Esta feature consolida ambos en un indicador de bienestar físico.

## Variables Excluidas por Doble Conteo

Una vez creadas las features compuestas, se excluyeron las variables originales que las componen para evitar que el modelo les dé doble peso en las distancias euclidianas:

| Variable original | Sumando en | Decisión |
|------------------|-----------|---------|
| `daily_work_hours` | `ratio_trabajo_descanso` (numerador) | 🚫 Excluida |
| `sleep_hours` | `ratio_trabajo_descanso` + `indice_recuperacion` | 🚫 Excluida |
| `meetings_per_day` | `carga_operativa` (sumando) | 🚫 Excluida |
| `exercise_hours` | `indice_recuperacion` (sumando) | 🚫 Excluida |
| `commits_per_day` | `productividad_neta` (evaluada y descartada) | 🚫 Excluida (r = −0.01) |

## Espacio Final del Modelo

| Variable | Tipo | Correlación con burnout |
|----------|------|------------------------|
| `caffeine_intake` | 📌 Original | r = +0.18 |
| `bugs_per_day` | 📌 Original | r = +0.46 |
| `ratio_trabajo_descanso` | 🆕 Nueva | r ≈ +0.50 |
| `carga_operativa` | 🆕 Nueva | r ≈ +0.48 |
| `indice_recuperacion` | 🆕 Nueva | r ≈ −0.22 |

## Verificación Anti-Leakage

Para confirmar que las features compuestas no reconstruyen el TARGET, se midió su R² conjunto con `burnout_level`:

| Espacio | R² con burnout_level |
|---------|---------------------|
| `stress_level` (leakage confirmado) | **0.8328** (83.3%) |
| Features compuestas nuevas | **< 0.40** (<40%) |

> ✅ Las features nuevas capturan señal de burnout sin reconstruirlo. No hay leakage introducido por el feature engineering.

## Impacto Medido

| Espacio | Silhouette | Davies-Bouldin | Calinski-H |
|---------|-----------|----------------|------------|
| 7 vars con doble conteo | 0.147 | 2.250 | 1,032 |
| **5 vars sin doble conteo** | **0.252** | **1.541** | **2,131** |

Mejora: **+71%** en Silhouette · **+41%** en Davies-Bouldin · **+106%** en Calinski-Harabasz.

---

← [Metodología](03_metodologia) | [K-Means →](05_resultados_kmeans)
