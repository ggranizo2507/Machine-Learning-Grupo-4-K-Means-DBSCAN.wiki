# 04 — DBSCAN: Clustering por Densidad

## Cómo funciona DBSCAN

DBSCAN (Density-Based Spatial Clustering of Applications with Noise) parte de un principio diferente al de K-Means: en lugar de asignar todos los puntos a clusters, **identifica zonas de alta densidad** y etiqueta como ruido los puntos que no pertenecen a ninguna.

### Tipos de puntos en DBSCAN

| Tipo | Definición | Etiqueta |
|---|---|---|
| **Core point** | Tiene al menos `min_samples` vecinos dentro del radio `eps` | Pertenece a un cluster |
| **Border point** | Es vecino de un core point pero no tiene suficientes vecinos propios | Pertenece al cluster del core point más cercano |
| **Noise point** | No es core ni border — está aislado | Etiqueta = **−1** |

---

## Por qué se usa DBSCAN después de K-Means

K-Means y DBSCAN tienen fortalezas complementarias. No son competidores — son herramientas con propósitos distintos:

| Característica | K-Means | DBSCAN |
|---|---|---|
| ¿Necesita definir k? | ✅ Sí (obligatorio) | ❌ No — lo descubre |
| ¿Maneja ruido? | ❌ No — fuerza asignación | ✅ Sí — etiqueta como −1 |
| Forma de clusters | Solo esférica | Cualquier forma arbitraria |
| ¿Sensible a outliers? | ✅ Sí — distorsionan centroides | ❌ No — los aísla del modelo |
| Parámetros principales | `k` | `eps`, `min_samples` |

En este análisis:
- **K-Means** se usa para **segmentar** toda la población en perfiles accionables
- **DBSCAN** se usa para **detectar** los desarrolladores con perfiles estadísticamente atípicos

---

## Parámetros clave y cómo se eligieron

### `eps` — Radio de vecindad

Es la distancia máxima para que dos puntos sean considerados vecinos. Se elige mediante el **K-Distance Graph**:

**Proceso:**
1. Para cada punto, calcular la distancia a su k-ésimo vecino más cercano
2. Ordenar estas distancias de mayor a menor
3. Graficar — la curva resultante tiene forma de codo
4. El punto del codo es el `eps` óptimo

**Lógica del codo:**
- Por encima del codo: eps demasiado pequeño → casi todos los puntos son ruido
- Por debajo del codo: eps demasiado grande → todo queda en un solo cluster

El código detecta el codo automáticamente usando la segunda derivada de la curva.

### `min_samples` — Mínimo de vecinos

Se usa la heurística estándar: `min_samples = 5`. Para datasets con más dimensiones se recomienda aumentarlo, pero 5 es el valor de referencia para datasets medianos.

---

## El resultado: 1 cluster + ruido

El resultado de DBSCAN en este dataset es:

```
Clusters hallados: 1
Puntos de ruido:   ~350 (≈5 % del dataset)
```

Esto **no es un fallo del modelo**. Es un hallazgo informativo que dice algo importante sobre la estructura del dataset.

---

## La maldición de la dimensionalidad: por qué DBSCAN no encuentra múltiples clusters

### La intuición

Imagina que intentas encontrar grupos de personas en un estadio apagando todas las luces y usando únicamente el sonido de sus pasos:

- Con **3 personas** (pocas dimensiones): puedes distinguir grupos por el silencio entre ellos
- Con **200 personas** (muchas dimensiones): todos los pasos se mezclan y no hay zonas de silencio que separen grupos

Eso es exactamente lo que ocurre en **11 dimensiones**: las distancias euclidianas entre todos los pares de puntos tienden a homogeneizarse. No hay zonas de "baja densidad" que separen clusters naturales. DBSCAN ve una única nube continua y densa.

### La matemática

En alta dimensionalidad, la relación entre la distancia al vecino más lejano y al más cercano tiende a 1:

```
lim(d→∞) [dist_max − dist_min] / dist_min → 0
```

Esto hace que todos los puntos queden a distancias similares entre sí, y el concepto de "densidad local" pierde poder discriminativo.

### Implicación para el análisis

| Resultado DBSCAN | Qué significa |
|---|---|
| 1 cluster denso | El dataset tiene densidad uniforme en 11D — no hay separación natural por densidad |
| ~5 % de ruido | Aproximadamente 350 desarrolladores con perfiles estadísticamente atípicos — los más urgentes de revisar |
| K-Means segmenta mejor | K-Means impone particiones aunque no haya separación natural — es la herramienta correcta para segmentar |

---

## Visualización: clusters y puntos de ruido

Para visualizar los resultados de DBSCAN en 2D se usa PCA (los datos están en 11D y no son visualizables directamente):

- Cada color representa un cluster (en este caso, solo el cluster 0 en azul)
- Las **cruces rojas (×)** representan los **puntos de ruido** — desarrolladores con perfil atípico
- La proyección PCA distorsiona ligeramente las distancias pero permite una visualización interpretable

---

## Propuesta de mejora: DBSCAN con PCA previo

Si se desea que DBSCAN encuentre múltiples clusters significativos, la solución es reducir dimensiones antes de aplicarlo:

```python
# Paso 1: Reducir a 4 componentes PCA (~70 % varianza)
pca_previa = PCA(n_components=4, random_state=42)
X_reducido = pca_previa.fit_transform(X_scaled)

# Paso 2: Recalcular K-Distance Graph en el espacio reducido
nbrs_red = NearestNeighbors(n_neighbors=5).fit(X_reducido)
dist_red, _ = nbrs_red.kneighbors(X_reducido)

# El codo será más pronunciado → eps más discriminativo
# Paso 3: Aplicar DBSCAN en el espacio reducido
dbscan_mejorado = DBSCAN(eps=EPS_NUEVO, min_samples=5)
labels_mejorados = dbscan_mejorado.fit_predict(X_reducido)
```

En el espacio reducido las distancias son más discriminativas porque se elimina la "dilución" de información que ocurre en 11D.

---

→ Anterior: [03 — K-Means](03-kmeans.md)  
→ Siguiente: [05 — PCA y t-SNE](05-pca-tsne.md)
