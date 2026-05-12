# 📊 01 — Dataset y Variables
 
> **Navegación:** [← Home](Home.md) · [EDA →](02_EDA_Analisis_Exploratorio.md)
 
---
 
## Origen
 
| Atributo | Detalle |
|----------|---------|
| **Nombre** | Developer Burnout Prediction Dataset |
| **Fuente** | [Kaggle — asifxzaman](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) |
| **Registros** | 7,000 desarrolladores |
| **Variables** | 12 (11 numéricas + 1 categórica target) |
| **Valores faltantes** | ~140 NaN por columna (~2%) |
 
---
 
## Las 12 variables del dataset
 
| Variable | Tipo | Descripción completa | Rol en el modelo |
|----------|------|----------------------|------------------|
| `age` | Numérica | Edad del desarrollador en años | ❌ Excluida (r < 0.02 con todo) |
| `experience_years` | Numérica | Años totales de experiencia en programación | ❌ Excluida (r < 0.02 con todo) |
| `daily_work_hours` | Numérica | Promedio de horas de trabajo por día | → Entra como numerador de `ratio_trabajo_descanso` |
| `sleep_hours` | Numérica | Promedio de horas de sueño por día | → Entra en `ratio_trabajo_descanso` e `indice_recuperacion` |
| `caffeine_intake` | Numérica discreta | Número de bebidas con cafeína consumidas por día | ✅ Original retenida en el modelo |
| `bugs_per_day` | Numérica discreta | Promedio de bugs producidos por día | → Entra en `carga_operativa` |
| `commits_per_day` | Numérica discreta | Número de commits realizados por día | ❌ Excluida (r = −0.01 con burnout) |
| `meetings_per_day` | Numérica discreta | Reuniones atendidas diariamente | → Entra en `carga_operativa` |
| `screen_time` | Numérica | Tiempo total frente a pantalla (h/día) | ❌ Excluida (r = 0.93 con `daily_work_hours`) |
| `exercise_hours` | Numérica | Tiempo en ejercicio físico por día | → Entra en `indice_recuperacion` |
| `stress_level` | Numérica | Puntuación de estrés calculada (0–100) | ❌ Excluida (codificación determinista del target) |
| `burnout_level` | Categórica | **TARGET** — Low / Medium / High | ❌ No entra al modelo · Solo validación posterior |
 
---
 
## Naturaleza del dataset: sintético
 
El análisis detectó **tres señales inequívocas** de que el dataset fue generado artificialmente. Este diagnóstico es fundamental porque afecta la interpretación de todos los resultados.
 
### Señal 1 — Skewness cercano a cero
 
En todas las variables numéricas, la asimetría máxima observada es **0.06**. En datos reales de comportamiento laboral, el skewness típico supera 0.5: hay desarrolladores con jornadas extremas, personas que no van a reuniones, patrones de sueño muy dispares. La uniformidad artificial del dataset produce distribuciones casi perfectamente simétricas.
 
### Señal 2 — Cero outliers IQR
 
Ninguna de las 11 variables numéricas presenta un solo outlier bajo la regla IQR (Q1 − 1.5·IQR, Q3 + 1.5·IQR). En datos reales, siempre existen valores extremos genuinos.
 
### Señal 3 — Patrón NaN MCAR uniforme
 
Los valores faltantes están distribuidos de forma completamente aleatoria e independiente: exactamente el 2% en cada columna, sin que las filas con NaN en una variable coincidan con las de otra. Los datos reales tienen causas sistemáticas de no-respuesta.
 
### Implicaciones para el análisis
 
| Consecuencia | Descripción |
|--------------|-------------|
| Clusters más nítidos | Sin outliers extremos, las fronteras de los clusters son artificialmente claras |
| Fronteras deterministas en `stress_level` | Permite detectar el leakage con total precisión (Paso 4) |
| Parámetros no directamente transferibles | K óptimo, eps de DBSCAN y umbrales de anomalías deben recalibrarse con datos reales |
| Métricas más favorables | Silhouette de 0.25 con datos sintéticos equivale a 0.15–0.18 con datos reales |
 
> **El análisis metodológico es correcto. Los valores exactos de las métricas no son directamente extrapolables a datos de campo.**
 
---
 
## Naturaleza de las variables y sus histogramas
 
El dataset tiene dos grupos con comportamiento distinto en los histogramas:
 
| Tipo | Variables | Forma del histograma |
|------|-----------|----------------------|
| Continuas | `daily_work_hours`, `sleep_hours`, `screen_time`, `exercise_hours`, `stress_level` | Campana aproximada |
| Conteo discreto entero | `caffeine_intake`, `bugs_per_day`, `commits_per_day`, `meetings_per_day`, `age`, `experience_years` | Escalonado — es correcto, no un error |
 
---
 
## Patrón de NaN
 
El dataset tiene 140 NaN por columna, distribuidos de forma dispersa:
 
- 1,352 filas tienen exactamente 1 NaN
- 146 filas tienen 2 NaN
- 12 filas tienen 3 NaN
Son valores individuales faltantes, no filas completamente vacías. La estrategia correcta es imputación por **mediana** (variables numéricas), aplicada en el Paso 5 dentro del pipeline — nunca antes del split.
 
---
 
> **Navegación:** [← Home](Home.md) · [EDA →](02_EDA_Analisis_Exploratorio.md)