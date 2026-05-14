# 📐 Reducción de Dimensionalidad: PCA y t-SNE

> **Pasos 10.1–10.11 del Notebook**

Las técnicas de reducción de dimensionalidad permiten proyectar el espacio multivariable (4 dimensiones en el modelo final) en 2 dimensiones para visualización e interpretación, sin perder la información esencial sobre la estructura de los clusters.

---

## Comparativa General: PCA vs t-SNE

| Técnica | Tipo | Preserva | Ejes interpretables |
|---------|------|---------|---------------------|
| **PCA** | Lineal | Varianza global | ✅ Sí (loadings) |
| **t-SNE** | No lineal | Vecindad local | ❌ No |

Ambas técnicas son complementarias:
- **PCA** → para **analizar y explicar** qué variables definen cada cluster
- **t-SNE** → para **visualizar** la estructura local de los clusters

---

## Paso 10.1 — PCA: Análisis de Componentes Principales

PCA transforma las 4 variables del modelo en **componentes ortogonales** que maximizan la varianza capturada en orden decreciente.

```python
pca = PCA(n_components=2, random_state=42)
X_pca = pca.fit_transform(X_scaled)
```

### ¿Por qué se captura solo ~35% de varianza en 2D?

Esto **no es un error** del modelo. Ocurre porque las 4 variables del espacio final tienen **correlaciones bajas entre sí** (r < 0.70 en todos los pares, verificado en Paso 4C), lo que significa que cada variable aporta información genuinamente distinta que PCA no puede comprimir sin pérdida real.

```
Con distribuciones altamente correlacionadas (r > 0.90):
  → 2 componentes capturarían 80-90% de varianza

Con distribuciones poco correlacionadas (diseño del FE):
  → 2 componentes capturan ~63% — resultado esperado y válido
```

Para capturar el 80% de varianza se necesitarían **4–5 componentes**.

> ⚠️ Las visualizaciones 2D de PCA deben interpretarse como una **proyección parcial** — muestran la tendencia dominante, pero no representan el 65% restante de la estructura real.

---

## Paso 10.3 — Loadings: Interpretación Detallada

Los loadings cuantifican la contribución de cada variable original a cada componente:

```
Loading positivo alto en PC1 → la variable empuja hacia el perfil de sobrecarga
Loading negativo alto en PC1 → la variable empuja hacia el perfil equilibrado
Loading cercano a 0 → la variable no contribuye a ese eje
```

### Interpretación conceptual de los ejes (verificar con tabla real del Paso 10.3)

#### PC1 — Eje de "Desequilibrio Carga/Recuperación"

| Extremo | Perfil del desarrollador |
|---------|------------------------|
| **PC1 alto** | Alto `ratio_trabajo_descanso`, alta `carga_operativa`, bajo `indice_recuperacion` → **Candidato a burnout severo** |
| **PC1 bajo** | Jornadas equilibradas, baja carga operativa, buena recuperación → **Bajo riesgo** |

#### PC2 — Eje secundario

El segundo eje captura la variación residual después de extraer el eje principal. Los loadings exactos dependen de la distribución real de los datos en cada ejecución. Consultar la tabla del Paso 10.3.

---

## Paso 10.4 — Scatter PCA con Clusters K-Means

Los clusters del espacio original se proyectan sobre PC1 y PC2. Las **estrellas** marcan la posición proyectada de cada centroide.

```
Clusters bien separados en PCA → la varianza del eje 1 está correlacionada con la separación de clusters
Clusters solapados en PCA → la separación existe en dimensiones no capturadas por PC1-PC2
```

---

## Paso 10.5 — Registros que Cambiaron de Cluster tras PCA

Al re-clusterizar K-Means en el espacio 2D de PCA, algunos puntos quedan asignados a un cluster diferente al que tenían en el espacio original.

### Alineación de etiquetas

K-Means puede asignar "Cluster 0" o "Cluster 1" de forma arbitraria en cada ejecución. Para contar cambios reales, el código busca la **permutación con mayor coincidencia** entre ambas asignaciones:

```python
from itertools import permutations

best_match = 0
for perm in permutations(range(K_OPTIMO)):
    labels_permuted = np.array([perm[l] for l in labels_pca_raw])
    match = (cluster_labels_km == labels_permuted).sum()
    if match > best_match:
        best_match = match
        best_labels_pca = labels_permuted
```

### Interpretación de los cambios

Los registros que cambian de cluster al proyectar en 2D son **puntos fronterizos** entre clusters: su asignación depende de información dimensional que PCA no captura completamente.

---

## Paso 10.7 — t-SNE: Reducción No Lineal

t-SNE conserva la **estructura de vecindad local**: puntos cercanos en el espacio de 4D permanecen cercanos en 2D.

```python
tsne_model = TSNE(
    n_components=2,
    perplexity=30,      # Balance local/global (rango típico: 5-50)
    learning_rate=200,  # Velocidad de convergencia
    random_state=42
)
X_tsne = tsne_model.fit_transform(X_scaled)
```

### ⚠️ Limitaciones importantes de t-SNE

| Limitación | Detalle |
|-----------|---------|
| **Ejes sin interpretación** | No son combinaciones de variables originales — no tienen significado directo |
| **No reproducible entre ejecuciones** | Aunque `random_state=42` fija la semilla, los ejes pueden rotar o reflejarse entre versiones |
| **Costoso computacionalmente** | O(n²) en versión estándar — lento para datasets grandes |
| **Solo para visualización** | No usar para análisis cuantitativo ni para asignar nuevos puntos |

---

## Paso 10.10 — Comparativa PCA vs t-SNE

| Dimensión | PCA | t-SNE |
|-----------|-----|-------|
| Tipo de transformación | Lineal | No lineal |
| Preserva | Varianza global | Vecindad local |
| Varianza capturada | ~35% en 2D | N/A |
| Interpretación de ejes | Sí (loadings) | No |
| Velocidad | Rápida | Lenta (n grande) |
| Uso principal | Análisis + reducción | Visualización |
| Cambios de cluster al re-clusterizar | `n_c_pca` registros | `n_c_tsne` registros |

### Regla de uso

```
PCA   → para ENTENDER qué variables explican la variación (loadings)
t-SNE → para VISUALIZAR clusters y detectar estructura local
Ambos → técnicas complementarias, no excluyentes
```

---

## ¿Cuántos componentes PCA para análisis cuantitativo?

```python
pca_full = PCA().fit(X_scaled)
cumvar   = np.cumsum(pca_full.explained_variance_ratio_ * 100)
```

Para capturar el 80% de varianza, se necesitan aproximadamente **N_80 componentes** (el valor exacto depende del espacio final del modelo y se calcula en ejecución).

> ⚠️ Usar 2 componentes para visualización está bien. Para análisis cuantitativo (por ejemplo, para DBSCAN), usar los componentes que acumulen ≥80% de varianza.

---

← [DBSCAN](05_DBSCAN) | [Detección de Anomalías →](07_Anomalias)
