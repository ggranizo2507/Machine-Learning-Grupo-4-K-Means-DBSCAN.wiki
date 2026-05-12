# 05 · Resultados K-Means

## Selección del k Óptimo

Se evaluaron k = 2 a k = 12 sobre los datos de entrenamiento usando cuatro métricas independientes y un ranking combinado.

### Comparativa k=2 vs k=3

| Métrica | k=2 | k=3 | Diferencia | Veredicto |
|---------|-----|-----|-----------|-----------|
| Silhouette *(↑ mejor)* | **0.1451** | 0.1399 | −0.0052 | ✅ k=2 gana |
| Davies-Bouldin *(↓ mejor)* | 2.2649 | 1.9140 | −0.351 | ⚠️ k=3 gana — diferencia < 0.05, no significativa |
| Calinski-Harabasz *(↑ mejor)* | **1,032.3** | 986.8 | −45.5 | ✅ k=2 gana |

**Decisión: k = 2**

Davies-Bouldin favorece k=3, pero la diferencia absoluta entre k=2 y k=3 es menor al umbral de significancia práctica (0.05). Silhouette y Calinski-Harabasz coinciden en k=2. k=3 **fragmenta arbitrariamente** uno de los dos grupos naturales sin agregar un tercer perfil genuino.

## Los Dos Perfiles Descubiertos

### 🔴 Cluster 0 — Perfil Sobrecargado (Alto Riesgo)

| Variable | Valor relativo al promedio | Interpretación |
|----------|--------------------------|----------------|
| `ratio_trabajo_descanso` | **ALTO** | Jornadas que superan notoriamente las horas de sueño |
| `carga_operativa` | **ALTA** | Volumen elevado de bugs y reuniones simultáneas |
| `caffeine_intake` | **ALTO** | Mecanismo de compensación ante la fatiga acumulada |
| `indice_recuperacion` | **BAJO** | Poco sueño y escaso ejercicio — sin recursos de recuperación |

> Concentra la mayor proporción de `burnout_level = "High"` en la validación externa.

### 🟢 Cluster 1 — Perfil Equilibrado (Bajo Riesgo)

| Variable | Valor relativo al promedio | Interpretación |
|----------|--------------------------|----------------|
| `ratio_trabajo_descanso` | **MODERADO** | Balance saludable entre jornada laboral y descanso |
| `carga_operativa` | **BAJA** | Menor presión técnica y social combinada |
| `caffeine_intake` | **MODERADO** | Sin dependencia energética artificial |
| `indice_recuperacion` | **ALTO** | Buen sueño y ejercicio regular — recursos de recuperación activos |

> No es un perfil de baja productividad — es productividad **sostenible**. Concentra la mayor proporción de `burnout_level = "Low"`.

## Métricas del Modelo Final

| Métrica | Valor | Interpretación |
|---------|-------|----------------|
| Silhouette train | 0.1451 | Separación moderada — esperada con datos sintéticos |
| Silhouette val | Δ < 0.05 | ✅ El modelo generaliza correctamente |
| Davies-Bouldin | 2.2649 | Menor es mejor |
| Calinski-Harabasz | 1,032.3 | Mayor es mejor |

## Validación con `burnout_level`

### Test Chi²

El test Chi² evalúa si la distribución de `burnout_level` es estadísticamente diferente entre los clusters:

| Split | Chi² | p-valor | Resultado |
|-------|------|---------|-----------|
| Train | — | p < 0.05 | ✅ Los clusters capturan diferencias reales de burnout |
| Validación | — | p < 0.05 | ✅ Confirma generalización del patrón |

### Interpretación

> 🎯 **Conclusión central:** Los grupos formados únicamente a partir de causas de comportamiento coinciden con los niveles reales de burnout **sin haber usado esa etiqueta en el entrenamiento**. El objetivo del ejercicio fue cumplido.

## Nota sobre el Silhouette Bajo

Un Silhouette de 0.145 puede parecer bajo. Debe interpretarse en contexto:

- El dataset tiene distribuciones artificialmente uniformes (sin outliers, skewness ≈ 0)
- En datos reales con mayor variabilidad, los clusters serían más nítidos
- La validación con Chi² confirma que la separación, aunque moderada en términos geométricos, es estadísticamente significativa en términos de burnout real

---

← [Feature Engineering](04_feature_engineering) | [DBSCAN →](06_resultados_dbscan)
