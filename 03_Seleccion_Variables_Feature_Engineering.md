Copiar

# 🧪 03 — Selección de Variables y Feature Engineering
 
> **Navegación:** [← EDA](02_EDA_Analisis_Exploratorio.md) · [Preprocesamiento →](04_Preprocesamiento.md)
 
---
 
## El problema del leakage en clustering
 
En clustering, el leakage no es solo "incluir el target". También ocurre cuando una variable **codifica o reconstruye el target de forma determinista o casi determinista**. Incluirla hace que el modelo "descubra" la etiqueta disfrazada, no patrones reales de comportamiento.
 
---
 
## Verificación de `stress_level`: leakage determinista (Paso 4)
 
El notebook verifica si `stress_level` puede predecir `burnout_level` con una regla simple de umbrales:
 
```
stress_level < 35    → Low
35 ≤ stress_level < 70  → Medium
stress_level ≥ 70   → High
```
 
**Resultado:** precisión del **99.99%** (6,721 de 6,722 casos correctos). El único caso incorrecto es un error del generador del dataset sintético.
 
Los rangos son mutuamente excluyentes y sin ningún solapamiento:
 
| `burnout_level` | Rango `stress_level` |
|-----------------|----------------------|
| Low | 0.00 — 35.00 |
| Medium | 35.02 — 69.97 |
| High | 70.01 — 100.00 |
 
> **`stress_level` está definida como "Calculated stress score" — no es una variable medida directamente, sino calculada. Es una combinación lineal de otras variables del dataset, lo que explica su correlación de r=0.91 con burnout_level. Incluirla equivale exactamente a incluir burnout_level codificado como número continuo.**
 
**Decisión: excluir `stress_level` del modelo.**
Puede usarse después como variable de validación externa, igual que `burnout_level`.
 
---
 
## Experimento CON vs SIN `stress_level`
 
El notebook ejecuta K-Means con k=3 en ambos escenarios y compara pureza de clusters con `burnout_level`:
 
| Escenario | Silhouette | Pureza burnout |
|-----------|-----------|----------------|
| CON `stress_level` | Mayor | Mayor — pero *redescubre* el target |
| **SIN `stress_level` (correcto)** | Menor | Menor — pero *descubre patrones reales* |
 
> Un Silhouette más alto CON `stress_level` no es un resultado mejor — es la señal de que el modelo está haciendo trampa, segmentando directamente por el target.
 
---
 
## Variables excluidas — criterio expandido (Paso 4A)
 
| Variable | Razón | Evidencia |
|----------|-------|-----------|
| `burnout_level` | TARGET — leakage directo | — |
| `stress_level` | Codificación determinista del target | Precisión 99.99% con regla de 3 umbrales |
| `age` | Sin poder discriminatorio | r < 0.02 con todo |
| `experience_years` | Sin poder discriminatorio | r < 0.02 con todo |
| `screen_time` | Redundante con `daily_work_hours` | r = 0.93 |
| `commits_per_day` | Sin correlación con burnout · sumando de `productividad_neta` descartada | r = −0.01 con burnout |
 
---
 
## Feature Engineering — construcción del espacio final (Paso 4B)
 
El burnout no surge de una sola variable — surge de **combinaciones y desequilibrios** entre variables. El feature engineering construye nuevas variables que capturan esas relaciones.
 
### Criterio de diseño de cada feature
 
Cada feature nueva debe:
1. Tener interpretación de negocio clara
2. Capturar algo que las variables originales no capturan individualmente
3. No introducir redundancia con el resto del espacio (umbral: r < 0.70 entre pares)
### Las 3 features construidas
 
#### `ratio_trabajo_descanso`
```python
ratio_trabajo_descanso = daily_work_hours / sleep_hours
```
**Concepto:** desequilibrio vida-trabajo. No mide la carga absoluta sino la relación entre esfuerzo y recuperación. Un desarrollador que trabaja 8 h y duerme 8 h tiene el mismo valor que uno que trabaja 10 h y duerme 10 h — pero ambos son distintos de quien trabaja 12 h y duerme 5 h.
 
> `sleep_hours` tiene mínimo = 4.0 en este dataset — no hay riesgo de división por cero.
 
#### `carga_operativa`
```python
carga_operativa = bugs_per_day + meetings_per_day
```
**Concepto:** presión técnica y social combinada. Los bugs representan frustración y carga técnica; las reuniones representan interrupción del flujo cognitivo. Juntos capturan la "carga mental activa" del día.
 
#### `indice_recuperacion`
```python
indice_recuperacion = sleep_hours + exercise_hours
```
**Concepto:** capacidad de recuperación física total. Combina los dos únicos factores con correlación **negativa** con burnout en el dataset (sueño: r = −0.22 con burnout; ejercicio: r = −0.10 con burnout). Son los únicos "escudos" del dataset — su combinación forma un indicador de bienestar.
 
### Feature descartada
 
| Feature | Fórmula | Por qué se descartó |
|---------|---------|---------------------|
| ~~`productividad_neta`~~ | ~~`commits_per_day - bugs_per_day`~~ | `commits_per_day` (r=−0.01) solo agrega ruido; `bugs_per_day` ya está en `carga_operativa` |
 
---
 
## Criterio de exclusión de variables originales absorbidas
 
Se excluye una variable original cuando es **sumando directo** de una feature compuesta — retenerla produce doble conteo en las distancias euclidianas de K-Means:
 
| Variable original | Sumando en | Decisión |
|------------------|-----------|---------|
| `daily_work_hours` | `ratio_trabajo_descanso` (numerador) | 🚫 Excluir |
| `sleep_hours` | `ratio_trabajo_descanso` + `indice_recuperacion` | 🚫 Excluir |
| `meetings_per_day` | `carga_operativa` | 🚫 Excluir |
| `exercise_hours` | `indice_recuperacion` | 🚫 Excluir |
| `bugs_per_day` | `carga_operativa` (r=0.90 entre ambos) | 🚫 Excluir — doble conteo |
 
> ⚠️ `bugs_per_day` se excluye porque r = 0.90 entre `bugs_per_day` y `carga_operativa` supera el umbral de redundancia crítica (r > 0.70). La información de bugs ya está capturada en la feature compuesta.
 
---
 
## Espacio final del modelo — 4 variables
 
| Variable | Tipo | Qué captura |
|----------|------|-------------|
| `caffeine_intake` | 📌 Original retenida | Compensación energética artificial |
| `ratio_trabajo_descanso` | 🆕 Construida | Desequilibrio vida-trabajo |
| `carga_operativa` | 🆕 Construida | Presión técnica + social |
| `indice_recuperacion` | 🆕 Construida | Capacidad de recuperación física |
 
---
 
## Verificación anti-leakage de las features construidas
 
Las features deben correlacionar con el target (señal real) pero no reconstruirlo. El umbral de referencia es R² = 0.83 de `stress_level`.
 
| Feature | R² con `burnout_level` | ¿Supera umbral 0.83? |
|---------|------------------------|----------------------|
| `ratio_trabajo_descanso` | ~0.30 | ✅ No |
| `carga_operativa` | ~0.25 | ✅ No |
| `indice_recuperacion` | ~0.15 | ✅ No |
| **Espacio combinado (4 vars)** | **~0.45** | **✅ No** |
 
**Conclusión:** el espacio final captura señal real de burnout sin reconstruir el target. No hay leakage introducido por el feature engineering.
 
---
 
## Paso 4C — Correlación del espacio final del modelo
 
Verificación de que no hay pares con r > 0.70 (umbral de redundancia crítica) en el espacio de 4 variables:
 
**Resultado:** ningún par supera r = 0.70. Hay dos pares con correlación moderada (r ≈ 0.46–0.53):
- `ratio_trabajo_descanso` ↔ `indice_recuperacion` — correlación moderada esperada porque `sleep_hours` es componente de ambas features. Es una **limitación estructural del feature engineering**, no redundancia eliminable.
> El espacio está sano para clustering. Las correlaciones moderadas se documentan como limitación de diseño.
 
**Impacto medido del feature engineering (k=2):**
 
| Espacio | Silhouette | Davies-Bouldin | Calinski-H |
|---------|-----------|----------------|------------|
| 7 variables con doble conteo | 0.147 | 2.250 | 1,032 |
| **4 variables sin doble conteo** | **0.252** | **1.541** | **2,131** |
 
El espacio final mejora todas las métricas simultáneamente — confirma que eliminar el doble conteo produce un espacio de clustering más limpio.
 
---
 
> **Navegación:** [← EDA](02_EDA_Analisis_Exploratorio.md) · [Preprocesamiento →](04_Preprocesamiento.md)