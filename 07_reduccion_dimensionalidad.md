# 07 · Reducción de Dimensionalidad

## PCA vs t-SNE — Características Comparadas

| Técnica | Tipo | Preserva | Ejes interpretables |
|---------|------|----------|---------------------|
| **PCA** | Lineal | Varianza global | ✅ Sí — loadings |
| **t-SNE** | No lineal | Vecindad local | ❌ No |

## PCA — Análisis de Componentes Principales

### Varianza Capturada

Con el espacio final de 5 variables limpias (sin leakage):

| Componente | Varianza individual | Varianza acumulada |
|-----------|--------------------|--------------------|
| PC1 | ~23% | ~23% |
| PC2 | ~12% | ~35% |
| Para 80% | — | 4–5 componentes |

### ¿Por Qué Solo ~35% en 2D?

Este no es un error del modelo. Las 5 variables del espacio final tienen **correlaciones bajas entre sí** (r < 0.70 en todos los pares, verificado en el Paso 4C). Esto significa que cada variable aporta información genuinamente distinta que PCA no puede comprimir sin pérdida real.

Las visualizaciones 2D de PCA son una **proyección parcial** — muestran la tendencia dominante, pero no representan el ~65% restante de la estructura real de los clusters.

### Interpretación de los Ejes

**PC1 — Eje de Desequilibrio Carga/Recuperación (~23%)**

| Extremo | Perfil del desarrollador |
|---------|-------------------------|
| **PC1 alto (derecha)** | Alto `ratio_trabajo_descanso`, alta `carga_operativa`, bajo `indice_recuperacion` → Candidato a burnout severo |
| **PC1 bajo (izquierda)** | Jornadas equilibradas, baja carga operativa, buena recuperación → Bajo riesgo |

**PC2 — Eje de Eficiencia vs Presión Social (~12%)**

| Extremo | Perfil del desarrollador |
|---------|-------------------------|
| **PC2 alto (arriba)** | Productividad neta positiva, ejercicio regular → Trabajo autónomo y eficiente |
| **PC2 bajo (abajo)** | Muchas reuniones, alto consumo de cafeína → Presión social e interrupciones constantes |

> ⚠️ Los loadings exactos deben validarse contra la tabla de la celda 10.3 del notebook, ya que los valores precisos dependen de la ejecución actual.

## t-SNE — Proyección No Lineal

t-SNE conserva la **estructura de vecindad local**: puntos cercanos en el espacio de 5D permanecen cercanos en 2D. A diferencia de PCA, no maximiza varianza sino similitud local.

### Parámetros utilizados

| Parámetro | Valor | Efecto |
|-----------|-------|--------|
| `perplexity` | 30 | Balance local/global (rango típico: 5–50) |
| `learning_rate` | 200 | Velocidad de convergencia |
| `random_state` | 42 | Reproducibilidad |

> Los ejes de t-SNE **no tienen interpretación directa** — son coordenadas arbitrarias del proceso de optimización.

## Comparativa de Fidelidad al Clustering Original

Al re-clusterizar K-Means (k=2) en el espacio 2D de cada técnica y comparar con el clustering original en 5D:

| Técnica | Registros que cambian de cluster | Fidelidad |
|---------|----------------------------------|-----------|
| PCA | Ver Paso 10.5 del notebook | Menor (pierde ~65% varianza) |
| t-SNE | Ver Paso 10.9 del notebook | Mayor (preserva vecindad local) |

t-SNE logra mayor fidelidad al clustering original, lo que confirma que los dos grupos de K-Means tienen **coherencia geométrica local real** y no son artefactos de la métrica euclidiana en alta dimensión.

## Cuándo Usar Cada Técnica

```
PCA   → Para ENTENDER qué variables explican la variación (loadings interpretables)
t-SNE → Para VISUALIZAR clusters y detectar estructura local
Ambas → Técnicas complementarias, no excluyentes
```

---

← [DBSCAN](06_resultados_dbscan) | [Detección de Anomalías →](08_deteccion_anomalias)
