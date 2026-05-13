# 🔵 06 · K-Means: Perfiles y Validación

> [← 05 K-Means selección k](./05_KMeans_Seleccion_k) · [🏠 Home](./Home) · [07 DBSCAN →](./07_DBSCAN)

---

## Paso 7A — Entrenamiento del modelo final

```python
kmeans_final = KMeans(n_clusters=2, init='k-means++',
                      n_init=20, max_iter=500, random_state=42)
cluster_labels_km = kmeans_final.fit_predict(X_scaled)   # X_scaled = X_train_scaled
```

El modelo se entrena **exclusivamente sobre los datos de train** (5,600 registros). Los datos de validación se predicen usando `kmeans_final.predict(X_val_scaled)` sin reentrenamiento.

### Métricas del modelo final

| Métrica | Train | Val | Diferencia |
|---|---|---|---|
| **Silhouette** | ~0.25 | ~similar | < 0.05 ✅ |
| **Davies-Bouldin** | ~1.54 | — | — |
| **Calinski-H** | ~2,131 | — | — |

La diferencia Silhouette train/val < 0.05 confirma que el modelo **generaliza correctamente** y no está sobreajustado al split de entrenamiento.

---

## Paso 7B — Heatmap de centroides

El heatmap muestra los valores **estandarizados** (z-score) de cada variable en los centroides de cada cluster. Es la visualización más importante para interpretar qué define a cada perfil.

### Guía de lectura del heatmap

| Color | Significado |
|---|---|
| 🟢 Verde intenso | Esa variable está **muy por encima** del promedio global en ese cluster |
| 🔴 Rojo intenso | Esa variable está **muy por debajo** del promedio global |
| ⚪ Blanco/amarillo | Valor cercano al promedio global — no es característica distintiva |

### Patrón esperado con k=2

| Variable del modelo | Cluster Alto Riesgo | Cluster Bajo Riesgo |
|---|---|---|
| `ratio_trabajo_descanso` | 🟢 Alto (jornadas largas, poco sueño) | 🔴 Bajo (equilibrio trabajo-descanso) |
| `carga_operativa` | 🟢 Alta (muchos bugs + reuniones) | 🔴 Baja (carga moderada) |
| `indice_recuperacion` | 🔴 Bajo (poco sueño y ejercicio) | 🟢 Alto (buena recuperación física) |
| `caffeine_intake` | 🟢 Alto (compensación energética) | 🔴 Bajo-moderado |

> ⚠️ Los números exactos de z-score y la asignación de "Cluster 0" vs "Cluster 1" dependen de la ejecución concreta. Siempre leer el heatmap para determinar qué cluster es de alto riesgo.

---

## Paso 8 — Etiquetado con criterio de negocio

### Identificación automática del cluster de mayor riesgo

```python
# El cluster con mayor ratio_trabajo_descanso = Alto Riesgo
cluster_alto = perfil_clusters['ratio_trabajo_descanso'].idxmax()
cluster_bajo = perfil_clusters['ratio_trabajo_descanso'].idxmin()

ETIQUETAS = {
    cluster_alto: '🔴 Alto Riesgo — alta carga, bajo índice de recuperación',
    cluster_bajo: '🟢 Bajo Riesgo — carga moderada, buenos hábitos'
}
```

> ⚠️ El etiquetado automático usa `ratio_trabajo_descanso` como criterio de ordenación porque tiene el mayor poder de separación entre clusters. Si al analizar el heatmap del Paso 7B otra variable discrimina mejor, se puede cambiar la clave de ordenación. El etiquetado automático es un punto de partida, no una conclusión definitiva.

---

## Paso 8 — Validación con `burnout_level` como referencia externa

Aunque `burnout_level` no se usa para entrenar, sí se usa después para verificar si los clusters tienen coherencia con la realidad.

### Distribución de `burnout_level` por cluster

```python
pd.crosstab(df_train_resultado['Cluster_KMeans'],
            df_train_resultado['burnout_level'],
            normalize='index') * 100
```

**Patrón esperado:**

| Cluster | % Low | % Medium | % High | Interpretación |
|---|---|---|---|---|
| 🔴 Alto Riesgo | bajo | medio | **alto** | Cluster concentra burnout High ✅ |
| 🟢 Bajo Riesgo | **alto** | medio | bajo | Cluster concentra burnout Low ✅ |

Si la distribución fuera uniforme en ambos clusters (~33%/33%/33%) significaría que el modelo no capturó los patrones reales.

### Test Chi² (validación estadística)

```python
chi2, p_valor, dof, _ = chi2_contingency(tabla_contingencia)
```

| Dataset | Chi² | p-valor | Conclusión |
|---|---|---|---|
| **Train** | significativo | < 0.05 | ✅ Los clusters diferencian significativamente `burnout_level` |
| **Validación** | significativo | < 0.05 | ✅ El patrón generaliza a datos no vistos |

**Interpretación del p-valor:**
- p < 0.05 → la distribución de `burnout_level` es distinta entre clusters → el modelo capturó patrones reales
- p ≥ 0.05 → la distribución es similar en todos los clusters → el modelo no logró separar bien los grupos

---

## Paso 8A — Interpretabilidad avanzada

### 8A.1 — Tamaño por cluster

Verifica si los grupos son balanceados o hay clusters muy pequeños que podrían ser artefactos del split.

### 8A.2 — Perfil promedio en escala original

Tabla de medias por cluster en la escala original de las variables (no estandarizada), útil para comunicar resultados a equipos sin formación técnica:

| Variable | Cluster Alto Riesgo | Cluster Bajo Riesgo |
|---|---|---|
| `caffeine_intake` | ~X bebidas/día | ~Y bebidas/día |
| `ratio_trabajo_descanso` | ~X.X | ~Y.Y |
| `carga_operativa` | ~X unidades | ~Y unidades |
| `indice_recuperacion` | ~X.X horas | ~Y.Y horas |

### 8A.3 — Radar Chart

Gráfico polar con los centroides normalizados al rango [0,1] para cada cluster. Permite ver visualmente la **forma del perfil multivariable** de cada grupo.

- Valores cercanos a 1 en el eje de una variable → esa variable está en el extremo superior para ese cluster
- La forma del radar describe el perfil de comportamiento del desarrollador típico de cada grupo

### 8A.4 — Boxplots por cluster

Permite ver la **dispersión** dentro de cada cluster y el **solapamiento** entre clusters en cada variable.

Un solapamiento elevado en una variable indica que esa variable no es suficientemente discriminante por sí sola — el cluster se define por la combinación de variables, no por ninguna individual.

---

## Resumen del Paso 7–8

| Componente | Resultado |
|---|---|
| Modelo entrenado | `KMeans(n_clusters=2, n_init=20, random_state=42)` |
| Datos de entrenamiento | X_train_scaled (5,600 registros) |
| Generalización | Diferencia Silhouette train/val < 0.05 ✅ |
| Perfil 1 | 🔴 Alto Riesgo — alta carga, baja recuperación |
| Perfil 2 | 🟢 Bajo Riesgo — carga moderada, buena recuperación |
| Validación estadística | Test Chi² p < 0.05 en train y val ✅ |

---

> [← 05 K-Means selección k](./05_KMeans_Seleccion_k) · [🏠 Home](./Home) · [07 DBSCAN →](./07_DBSCAN)
