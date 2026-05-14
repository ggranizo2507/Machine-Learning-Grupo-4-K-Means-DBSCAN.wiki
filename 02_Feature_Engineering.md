# ⚙️ Feature Engineering y Selección de Variables

> **Pasos 4A–4C del Notebook**

El feature engineering transforma las variables individuales del dataset en representaciones que capturan **relaciones y desequilibrios** entre ellas — que es exactamente lo que genera burnout en la práctica.

---

## ¿Por qué hacer Feature Engineering?

El dataset original captura variables de comportamiento de forma individual. Sin embargo, el burnout no surge de una sola variable — surge de **combinaciones y desequilibrios**:

- Trabajar 10 horas durmiendo 8 ≠ trabajar 10 horas durmiendo 4
- Tener 20 bugs con 5 reuniones ≠ tener 20 bugs sin reuniones
- Dormir 6 horas haciendo ejercicio ≠ dormir 6 horas sin moverse

El feature engineering construye variables que capturan esas relaciones, dándole al modelo una representación más rica del problema.

---

## Paso 4A — Variables Excluidas del Modelo

### Resumen de exclusiones con criterio expandido

| Variable | Razón de exclusión | Evidencia |
|----------|-------------------|-----------|
| `burnout_level` | TARGET — incluirla sería hacer trampa | Por definición del problema |
| `stress_level` | Codificación determinista del target | 99.99% accuracy con 3 umbrales |
| `age` | Sin poder discriminatorio | r < 0.02 con todas las demás |
| `experience_years` | Sin poder discriminatorio | r < 0.02 con todas las demás |
| `screen_time` | Redundante con `daily_work_hours` | r = 0.93 |
| `commits_per_day` | Sin poder discriminatorio | r = −0.01; distribución idéntica en todos los cuartiles |

### Verificación de la exclusión de `stress_level`

```
Regla: stress ≤ 35 → Low | stress < 70 → Medium | stress ≥ 70 → High

Rangos observados por burnout_level:
  Low    → stress min=0.00,  max=35.00
  Medium → stress min=35.02, max=69.97
  High   → stress min=70.01, max=100.00

Precisión de la regla: 99.99% (6,721 de 6,722 casos)
```

Los rangos son **mutuamente excluyentes y sin solapamiento**. Incluir `stress_level` equivale exactamente a incluir `burnout_level` codificado como número continuo.

---

## Paso 4B — Nuevas Variables (Feature Engineering)

### Criterio de diseño

Cada variable nueva debe:
1. Tener **interpretación de negocio clara**
2. Capturar algo que las variables originales no capturan individualmente
3. **No introducir nueva redundancia** con el resto del espacio

### Variables creadas

#### `ratio_trabajo_descanso`
```python
ratio_trabajo_descanso = daily_work_hours / sleep_hours
```

| Aspecto | Detalle |
|---------|---------|
| **Qué captura** | Desequilibrio entre carga laboral y recuperación nocturna |
| **Interpretación** | Un desarrollador con ratio=3.5 trabaja 3.5 horas por cada hora de sueño |
| **Por qué no suma** | La división captura el desequilibrio relativo, no la carga absoluta |
| **Nota técnica** | `sleep_hours` tiene mínimo garantizado de 4h — no hay riesgo de división por cero |

#### `carga_operativa`
```python
carga_operativa = bugs_per_day + meetings_per_day
```

| Aspecto | Detalle |
|---------|---------|
| **Qué captura** | Presión técnica + interrupción social combinadas |
| **Interpretación** | Bugs generan frustración; reuniones generan interrupción del flujo. Juntos representan la carga cognitiva real del día |
| **Por qué no multiplica** | Ambas variables son independientes y se acumulan, no se amplifican mutuamente |

#### `indice_recuperacion`
```python
indice_recuperacion = sleep_hours + exercise_hours
```

| Aspecto | Detalle |
|---------|---------|
| **Qué captura** | Capacidad de recuperación física total |
| **Interpretación** | Consolida los dos únicos factores **protectores** del dataset en un solo indicador de bienestar |
| **Relevancia** | Son las únicas variables con correlación negativa con burnout |

### Variable descartada: `productividad_neta`

```python
# ← NO se implementa
productividad_neta = commits_per_day - bugs_per_day
```

**Razón del descarte:** `commits_per_day` tiene r = −0.01 con burnout. Solo añade ruido. `bugs_per_day` ya está capturada dentro de `carga_operativa` con mayor señal.

---

## Criterio de Exclusión de Variables Originales por Doble Conteo

Cuando una variable original es **sumando directo** de una feature compuesta, se excluye para evitar doble peso en las distancias euclidianas de K-Means:

| Variable original | Sumando en | Decisión |
|------------------|-----------|----------|
| `daily_work_hours` | `ratio_trabajo_descanso` (numerador) | 🚫 Excluir |
| `sleep_hours` | `ratio_trabajo_descanso` e `indice_recuperacion` | 🚫 Excluir |
| `meetings_per_day` | `carga_operativa` | 🚫 Excluir |
| `exercise_hours` | `indice_recuperacion` | 🚫 Excluir |
| `bugs_per_day` | Parte de `carga_operativa` | 🚫 Excluir (r=0.897 con carga_operativa) |
| `commits_per_day` | — | 🚫 Excluir (r=−0.01 con burnout) |

> **Nota:** El espacio final **NO tiene doble conteo**. Verificado programáticamente en el Paso 4B.

---

## Espacio Final del Modelo (4 variables)

| Variable | Tipo | Rol en el modelo |
|----------|------|-----------------|
| `caffeine_intake` | 📌 Original | Indicador de compensación energética |
| `ratio_trabajo_descanso` | 🆕 Nueva | Desequilibrio vida-trabajo |
| `carga_operativa` | 🆕 Nueva | Presión técnica + social combinada |
| `indice_recuperacion` | 🆕 Nueva | Capacidad de recuperación física |

### Impacto medido del Feature Engineering (k=2)

| Espacio | Silhouette | Davies-Bouldin | Calinski-H |
|---------|-----------|----------------|------------|
| 7 variables con doble conteo | 0.147 | 2.250 | 1,032 |
| **4 variables sin doble conteo** | **0.252** | **1.541** | **2,131** |

La eliminación del doble conteo mejora las tres métricas simultáneamente.

---

## Paso 4C — Correlación del Espacio Final

Se verifican las correlaciones dentro del espacio final del modelo para detectar redundancia residual:

```
Umbral de redundancia crítica: r > 0.70
Resultado: NINGÚN par supera r = 0.70
```

| Par de variables | Pearson r | Nivel |
|-----------------|-----------|-------|
| `ratio_trabajo_descanso` ↔ `indice_recuperacion` | ~0.46–0.53 | ⚠️ Moderada — consecuencia estructural del FE |
| Resto de pares | < 0.40 | ✅ Sano |

**Interpretación:** La correlación moderada entre `ratio_trabajo_descanso` e `indice_recuperacion` es una **limitación estructural esperada** del diseño del FE: `sleep_hours` es componente de ambas. No es redundancia eliminable sin perder información valiosa.

---

## Verificación Anti-Leakage de las Features Nuevas

```
R² features nuevas → burnout_level:  ~0.35 (35%)
R² stress_level   → burnout_level:   0.83 (83%)  ← umbral de leakage

Resultado: ✅ Las features nuevas capturan señal sin reconstruir el target.
```

Las variables compuestas tienen correlación con burnout (señal real), pero están muy por debajo del umbral de leakage que representaría `stress_level`.

---

← [EDA](01_EDA) | [Preprocesamiento →](03_Preprocesamiento)
