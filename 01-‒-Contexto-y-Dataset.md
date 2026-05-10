# 01 - Contexto del Problema y Dataset

## El problema: burnout en equipos de software

El **burnout laboral** no es solo un problema individual de bienestar — es un riesgo organizacional medible. En la industria del software, su impacto incluye:

- Reducción de la velocidad de entrega (30–50 %)
- Elevación de la rotación de talento (costo: 6–9 meses de salario por reemplazo)
- Degradación de la calidad del código y aumento de la deuda técnica
- Deterioro del clima de equipo y la colaboración

Las organizaciones necesitan **detectar el riesgo de forma proactiva**, antes de que el agotamiento se manifieste abiertamente.

---

## Por qué aprendizaje no supervisado

Este proyecto elige deliberadamente un enfoque **no supervisado** en lugar de uno supervisado. La razón es estratégica:

| Situación | Enfoque supervisado | Enfoque no supervisado (este proyecto) |
|---|---|---|
| Datos de entrenamiento | Necesita `burnout_level` como etiqueta | No usa `burnout_level` en el entrenamiento |
| En producción | Requiere la etiqueta para nuevos empleados | Funciona solo con variables de comportamiento |
| Objetivo | Predecir la etiqueta | Descubrir perfiles latentes en las causas |

> **La etiqueta `burnout_level` se reserva exclusivamente para validación posterior.** Si los clusters descubiertos coinciden con los niveles reales de burnout, el modelo es coherente con la realidad. Eso no es trampa — es verificación.

---

## El dataset

| Atributo | Valor |
|---|---|
| **Nombre** | Developer Burnout Prediction Dataset |
| **Fuente** | [Kaggle — asifxzaman](https://www.kaggle.com/datasets/asifxzaman/developer-burnout-prediction-dataset7000-samples) |
| **Registros** | 7.000 desarrolladores |
| **Variables** | 12 (11 features + 1 target) |
| **Naturaleza** | Dataset sintético — distribuciones uniformes, sin outliers naturales |

### Variables detalladas

| # | Variable | Descripción | Rango aproximado |
|---|---|---|---|
| 1 | `age` | Edad del desarrollador | 20–44 años |
| 2 | `experience_years` | Años de experiencia laboral | 0–19 años |
| 3 | `daily_work_hours` | Horas de trabajo diarias | variable |
| 4 | `sleep_hours` | Horas de sueño por noche | variable |
| 5 | `caffeine_intake` | Consumo de cafeína (tazas/día) | variable |
| 6 | `bugs_per_day` | Bugs reportados o resueltos por día | variable |
| 7 | `commits_per_day` | Commits al repositorio por día | variable |
| 8 | `meetings_per_day` | Reuniones por día | variable |
| 9 | `screen_time` | Horas frente a pantalla | variable |
| 10 | `exercise_hours` | Horas de ejercicio semanal | 0–2 h |
| 11 | `stress_level` | Nivel de estrés (escala 0–100) | 0–100 |
| 12 | `burnout_level` | **TARGET** — Low / Medium / High | categórica |

### Distribución del target

| Nivel | Registros | Porcentaje |
|---|---|---|
| Medium | 3.485 | ~49.8 % |
| High | 1.782 | ~25.5 % |
| Low | 1.593 | ~22.8 % |
| NaN (excluidos) | 140 | ~2.0 % |

---

## Por qué se excluye `burnout_level` del modelo

Incluir la variable objetivo en el entrenamiento constituye **data leakage**: el modelo encontraría trivialmente la separación que ya existe en la etiqueta, en lugar de descubrir patrones genuinos en las causas del burnout.

El flujo correcto es:

```
1. Entrenar el modelo SIN burnout_level  →  descubrir clusters por causas
2. Comparar clusters con burnout_level   →  validar coherencia del modelo
```

Esto reproduce exactamente el escenario de producción: se detectan perfiles de riesgo basándose en los hábitos laborales observables del desarrollador, sin necesitar que un experto haya clasificado previamente su nivel de burnout.

---

## Consideraciones de diseño aplicadas

| # | Consideración | Justificación técnica |
|---|---|---|
| 1 | `burnout_level` excluida | Variable TARGET — incluirla sería data leakage |
| 2 | Tratamiento completo de NaN | 140 filas (2 %) con patrón MCAR → imputación con mediana es la estrategia correcta |
| 3 | Rango k ampliado a 2–12 | Un rango amplio con 4 métricas reduce el riesgo de elegir un k subóptimo |

---

→ Siguiente: [02 — EDA y Preprocesamiento](02-eda-y-preprocesamiento.md)
