# 🔍 02 — EDA — Análisis Exploratorio de Datos
 
> **Navegación:** [← Dataset](01_Dataset_y_Variables.md) · [Feature Engineering →](03_Seleccion_Variables_Feature_Engineering.md)
 
---
 
## Propósito del EDA en un proyecto no supervisado
 
En aprendizaje supervisado el EDA ayuda a entender la relación entre variables y un target conocido. En aprendizaje no supervisado, el EDA cumple una función diferente: **decidir qué variables merecen entrar al modelo antes de que el modelo vea los datos**. Cada decisión tomada aquí determina el espacio en el que operarán K-Means, DBSCAN y los detectores de anomalías.
 
El EDA del notebook abarca 8 sub-pasos (3A a 3H), todos ejecutados antes de cualquier decisión de modelado.
 
---
 
## Paso 3A — Estructura general
 
Inspección de forma (7,000 × 12), tipos de datos y estadísticas descriptivas (media, desviación estándar, cuartiles, mínimo, máximo). Confirmación de que todas las variables están en rangos coherentes con su descripción.
 
---
 
## Paso 3B — Diagnóstico de valores faltantes
 
| Hallazgo | Valor |
|----------|-------|
| Total NaN | ~1,540 (suma de todos los campos) |
| NaN por columna | ~140 (~2%) |
| Patrón | MCAR — distribución aleatoria independiente por columna |
| Estrategia | **Mediana** para todas las variables numéricas |
 
Se generan dos visualizaciones: gráfico de barras de completitud por columna y la **matriz missingno** que muestra espacialmente dónde están los valores faltantes (los blancos).
 
**¿Por qué mediana y no media?** La mediana es robusta ante la posibilidad de que en datos reales futuros aparezcan valores extremos genuinos. Con distribuciones simétricas (como las de este dataset sintético), media y mediana son prácticamente equivalentes — la mediana es la elección metodológicamente más conservadora.
 
---
 
## Paso 3C — Distribuciones de variables numéricas
 
Histogramas de las 11 variables numéricas con líneas de media (rojo) y mediana (naranja). El análisis diferencia:
 
- **Variables continuas** (`daily_work_hours`, `sleep_hours`, `screen_time`, `exercise_hours`, `stress_level`): forma de campana
- **Variables discretas de conteo** (`caffeine_intake`, `bugs_per_day`, `commits_per_day`, `meetings_per_day`, `age`, `experience_years`): histograma escalonado — esto es correcto, no un error de los datos
---
 
## Paso 3D — Diagnóstico: ¿real o sintético?
 
Verificación formal de las tres señales (skewness, outliers IQR, patrón NaN). El resultado confirma:
 
> **Conclusión: dataset sintético con distribuciones uniformes.**
> - El scaler elegido será StandardScaler (sin outliers, sin asimetría)
> - Las fronteras entre clusters serán difusas (no hay extremos naturales)
> - Los resultados no deben generalizarse directamente a datos reales
 
---
 
## Paso 3E — Distribución del target y poder discriminatorio visual
 
Análisis de cómo se distribuye `burnout_level` y boxplots por clase para cada variable numérica. **Esta visualización no alimenta el modelo** — es exploratoria y sirve para fundamentar las decisiones de feature selection del Paso 4.
 
Cada boxplot incluye la correlación de Pearson con `burnout_level` codificado ordinalmente (Low=0, Medium=1, High=2), como aproximación exploratoria válida para comparación visual (no es correlación formal con variable categórica nominal).
 
---
 
## Paso 3F — Mapa de calor de correlaciones Pearson
 
Heatmap de todas las variables numéricas originales, incluyendo `stress_level`. Objetivo: detectar redundancias y relaciones fuertes antes de diseñar el espacio del modelo.
 
### Correlaciones más importantes
 
| Par de variables | r | Implicación |
|-----------------|---|-------------|
| `daily_work_hours` ↔ `screen_time` | **+0.93** | Redundancia crítica → excluir `screen_time` |
| `daily_work_hours` ↔ `stress_level` | **+0.60** | Predictor individual más fuerte de estrés |
| `screen_time` ↔ `stress_level` | **+0.55** | Confirma la cadena: pantalla → carga cognitiva → estrés |
| `bugs_per_day` ↔ `stress_level` | **+0.49** | Carga operativa → estrés, independiente de las horas |
| `meetings_per_day` ↔ `stress_level` | **+0.35** | Interrupciones → estrés |
| `sleep_hours` ↔ `stress_level` | **−0.25** | Factor protector — más sueño reduce estrés |
| `sleep_hours` ↔ burnout | **−0.22** | Único "escudo" fuerte del dataset |
| `exercise_hours` ↔ burnout | **−0.10** | Segundo factor protector |
| `age` | **< 0.02** con todo | Sin poder discriminatorio |
| `experience_years` | **< 0.02** con todo | Sin poder discriminatorio |
| `commits_per_day` | **−0.01** con burnout | Sin información útil |
 
> **Implicación clave para el clustering:** la correlación `daily_work_hours` ↔ `screen_time` (r=0.93) introduce redundancia real. Si ambas entran al modelo, el "eje de horas de trabajo" tendrá el doble de peso en K-Means sin que refleje diferencia de importancia real.
 
---
 
## Paso 3G — Diagnóstico específico de `commits_per_day`
 
Verificación mediante tabla de contingencia por cuartiles. Resultado: el porcentaje de burnout alto es prácticamente idéntico en Q1 (26.1%), Q2 (26.0%), Q3 (26.1%) y Q4 (25.5%). La correlación es r = −0.01. `commits_per_day` no aporta ninguna información para separar los niveles de burnout.
 
---
 
## Paso 3H — Correlación de Spearman vs Pearson
 
Pearson detecta solo relaciones lineales. Spearman detecta cualquier relación monotónica. El notebook los compara para detectar relaciones no lineales relevantes que Pearson no captaría.
 
**Regla de lectura:**
- Si Pearson ≈ Spearman → relación lineal y robusta
- Si Spearman >> Pearson → hay relación real pero no lineal
- Si ambas bajas → no hay relación relevante
**Resultado en este dataset:** diferencia máxima entre ambas métricas de 0.009 en cualquier par. Las distribuciones uniformes sintéticas hacen que Pearson y Spearman sean equivalentes. Pearson es suficiente para este dataset. La comparativa es metodológicamente correcta como paso de validación — en datos reales con asimetría y outliers genuinos, la diferencia podría ser relevante.
 
---
 
## Resumen de decisiones derivadas del EDA
 
Con base en el análisis completo, el EDA concluye con las siguientes decisiones antes del Paso 4:
 
| Variable | Correlación con burnout | Decisión | Razón |
|----------|------------------------|----------|-------|
| `age` | +0.01 | 🚫 Excluir | Correlación nula con todo |
| `experience_years` | −0.02 | 🚫 Excluir | Correlación nula con todo |
| `screen_time` | +0.50 | 🚫 Excluir | Duplicado de `daily_work_hours` (r = 0.93) |
| `stress_level` | +0.91 | 🚫 Excluir | Proxy determinista del target — analizado en Paso 4 |
| `commits_per_day` | −0.01 | 🚫 Excluir | No discrimina burnout en ningún cuartil |
| `daily_work_hours` | +0.55 | ✅ Incluir → FE | Mayor poder individual → entra como numerador de `ratio_trabajo_descanso` |
| `bugs_per_day` | +0.46 | ✅ Incluir → FE | Tercera más predictiva → entra en `carga_operativa` |
| `meetings_per_day` | +0.32 | ✅ Incluir → FE | Factor de interrupción → entra en `carga_operativa` |
| `sleep_hours` | −0.22 | ✅ Incluir → FE | Factor protector principal → entra en 2 features |
| `caffeine_intake` | +0.18 | ✅ Incluir directo | Compensación energética → variable original en el modelo |
| `exercise_hours` | −0.10 | ✅ Incluir → FE | Segundo factor protector → entra en `indice_recuperacion` |
 
---
 
> **Navegación:** [← Dataset](01_Dataset_y_Variables.md) · [Feature Engineering →](03_Seleccion_Variables_Feature_Engineering.md)