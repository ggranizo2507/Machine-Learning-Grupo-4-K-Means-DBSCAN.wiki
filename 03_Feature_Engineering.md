# ⚙️ 03 · Feature Engineering

> [← 02 Selección/Leakage](./02_Seleccion_Variables_Leakage) · [🏠 Home](./Home) · [04 Preprocesamiento →](./04_Preprocesamiento)

---

## Principio rector

> El burnout no surge de una sola variable — surge de **combinaciones y desequilibrios** entre variables.

Las variables originales capturan comportamientos individuales (horas trabajadas, horas de sueño, bugs producidos). El feature engineering construye **representaciones que capturan las relaciones** entre esas variables, dando al modelo una visión más rica del problema.

---

## Criterios de diseño de cada feature

Cada feature nueva debe cumplir tres condiciones:

1. **Interpretación de negocio clara** — debe poder explicarse en términos comprensibles para RRHH o un líder técnico
2. **Capturar algo genuinamente nuevo** — que las variables originales no capturan individualmente
3. **No introducir nueva redundancia** — verificado formalmente con correlaciones post-FE (Paso 4C)

---

## Features construidas (Paso 4B)

### 1. `ratio_trabajo_descanso`

```python
ratio_trabajo_descanso = daily_work_hours / sleep_hours
```

**Qué captura:** el desequilibrio entre la carga de trabajo y el tiempo de recuperación nocturna. Un ratio alto significa muchas horas de trabajo con poco sueño — el patrón clásico de agotamiento progresivo.

**Por qué no usar `daily_work_hours` y `sleep_hours` por separado:** de forma individual, 10 horas de trabajo son sostenibles si hay 9 horas de sueño. El ratio captura la *tensión* entre ambas dimensiones, que las variables solas no expresan.

> ⚠️ El denominador `sleep_hours` tiene un mínimo garantizado de 4.0 h en este dataset. No hay riesgo de división por cero.

---

### 2. `carga_operativa`

```python
carga_operativa = bugs_per_day + meetings_per_day
```

**Qué captura:** la presión técnica y social combinada en un solo día de trabajo.

- `bugs_per_day` → frustración técnica, deuda cognitiva, sensación de ineficiencia
- `meetings_per_day` → fragmentación del tiempo, interrupción del flujo de trabajo, presión social

Juntas representan la **carga cognitiva real** del día: cuánto debe gestionar el desarrollador más allá de escribir código.

---

### 3. `indice_recuperacion`

```python
indice_recuperacion = sleep_hours + exercise_hours
```

**Qué captura:** la capacidad de recuperación física del desarrollador. Consolida en un solo indicador los **dos únicos factores protectores del dataset** — las dos variables con correlación negativa con `burnout_level`.

Un índice alto indica un desarrollador con buenas estrategias de recuperación. Un índice bajo indica ausencia de amortiguadores contra el estrés acumulado.

---

### Feature descartada: `productividad_neta`

```python
# productividad_neta = commits_per_day - bugs_per_day  ← DESCARTADA
```

**Razón del descarte:** `commits_per_day` tiene r = −0.01 con `burnout_level` (confirmado en Paso 3G). Incluirla en una feature compuesta solo añade ruido. `bugs_per_day` ya está capturada dentro de `carga_operativa` con mayor limpieza semántica.

---

## Criterio de exclusión de variables originales absorbidas

Una vez creadas las features compuestas, las variables que son **sumandos directos** de alguna feature se excluyen para evitar doble conteo en las distancias euclidianas.

| Variable original | Sumando directo de | Decisión |
|---|---|---|
| `daily_work_hours` | `ratio_trabajo_descanso` (numerador) | 🚫 Excluir |
| `sleep_hours` | `ratio_trabajo_descanso` + `indice_recuperacion` | 🚫 Excluir |
| `meetings_per_day` | `carga_operativa` | 🚫 Excluir |
| `exercise_hours` | `indice_recuperacion` | 🚫 Excluir |
| `bugs_per_day` | r = 0.897 con `carga_operativa` (= bugs + meetings) | 🚫 Excluir — redundancia crítica |

**Por qué esto importa:** K-Means calcula distancias euclidianas. Si `bugs_per_day` y `carga_operativa` están ambas en el espacio, la información de los bugs tiene doble peso. Los clusters resultantes están sesgados artificialmente hacia esa dimensión.

---

## Espacio final del modelo (4 variables)

| Variable | Origen | Rol en el modelo |
|---|---|---|
| `caffeine_intake` | 📌 Original retenida | Indicador de compensación energética artificial |
| `ratio_trabajo_descanso` | 🆕 Construida | Desequilibrio vida-trabajo |
| `carga_operativa` | 🆕 Construida | Presión técnica + social combinada |
| `indice_recuperacion` | 🆕 Construida | Capacidad de recuperación física |

---

## Impacto medido del feature engineering

La mejora es simultánea en las tres métricas de calidad del clustering (k=2):

| Espacio | Silhouette | Davies-Bouldin | Calinski-H |
|---|---|---|---|
| 7 variables con doble conteo | 0.147 | 2.250 | 1,032 |
| **4 variables sin doble conteo (espacio final)** | **0.252** | **1.541** | **2,131** |

- Silhouette sube (mejor separación entre clusters)
- Davies-Bouldin baja (menos similitud entre clusters)
- Calinski-H sube (mejor ratio varianza inter/intra cluster)

---

## Verificación anti-leakage de las features nuevas (Paso 4B)

Las features nuevas deben capturar señal real de burnout sin *reconstruir* el target. El notebook verifica este criterio con una regresión lineal:

```
R² features nuevas → burnout_level : ~0.45  (45%)
R² stress_level    → burnout_level :  0.83  (83%) ← umbral de leakage

✅ R² = 0.45 — muy por debajo del umbral de stress_level (0.83)
   Las features nuevas capturan señal de burnout sin reconstruirlo.
   No hay leakage introducido por el feature engineering.
```

Correlación individual de cada feature nueva con `burnout_level` (codificado ordinal, solo referencia exploratoria):

| Feature nueva | r con burnout_level |
|---|---|
| `ratio_trabajo_descanso` | ~+0.55 |
| `carga_operativa` | ~+0.52 |
| `indice_recuperacion` | ~−0.25 |

---

## Diagnóstico de correlaciones del espacio final (Paso 4C)

Después de construir el espacio final, el notebook verifica que no existan correlaciones críticas entre las 4 variables (umbral: r > 0.70 = redundancia crítica):

```
Par de variables                          Pearson    Nivel
ratio_trabajo_descanso ↔ indice_recup.   ~0.47      ⚠️ Moderada — consecuencia estructural del FE
carga_operativa ↔ caffeine_intake         ~0.18      ✅ Baja
carga_operativa ↔ ratio_trabajo_descanso  ~0.22      ✅ Baja

Resultado: ningún par supera r = 0.70 — espacio sano para clustering
```

**Por qué existe la correlación moderada entre `ratio_trabajo_descanso` e `indice_recuperacion`:** ambas incluyen `sleep_hours` como componente (`sleep_hours` aparece en el denominador de `ratio_trabajo_descanso` y en la suma de `indice_recuperacion`). Esta correlación es una **limitación estructural del diseño del feature engineering**, no una redundancia eliminable. No supera el umbral crítico de 0.70.

---

> [← 02 Selección/Leakage](./02_Seleccion_Variables_Leakage) · [🏠 Home](./Home) · [04 Preprocesamiento →](./04_Preprocesamiento)
