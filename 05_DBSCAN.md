# 🌑 Modelo DBSCAN

> **Pasos 9.1–9.3 del Notebook**

DBSCAN (Density-Based Spatial Clustering of Applications with Noise) descubre zonas densas automáticamente y marca como **ruido (−1)** los puntos que no pertenecen a ninguna región densa.

---

## ¿Por qué DBSCAN después de K-Means?

| Característica | K-Means | DBSCAN |
|---------------|---------|--------|
| Necesita `k` predefinido | ✅ Sí | ❌ No |
| Maneja ruido | ❌ No | ✅ Sí |
| Forma de clusters | Solo esférica | Cualquier forma |
| Asigna todos los puntos | ✅ Siempre | ❌ Puede dejar outliers |
| Parámetros | `k` | `eps`, `min_samples` |

DBSCAN complementa a K-Means: mientras K-Means **obliga** a cada punto a pertenecer a un grupo, DBSCAN identifica los que genuinamente no encajan en ningún patrón.

---

## Conceptos Clave de DBSCAN

### `eps` (radio de vecindad)
Distancia máxima para considerar dos puntos como vecinos. Si la distancia entre A y B ≤ `eps`, son vecinos.

### `min_samples` (mínimo de vecinos)
Un punto es **core point** (núcleo) si tiene al menos `min_samples` vecinos dentro del radio `eps`. Los core points forman el corazón de los clusters.

### Tipos de puntos
- **Core point:** tiene ≥ `min_samples` vecinos en radio `eps`
- **Border point:** está en el vecindario de un core point pero tiene < `min_samples` vecinos propios
- **Noise point (−1):** no es core ni border — es un outlier

---

## Paso 9.1 — K-Distance Graph para elegir `eps`

El K-Distance Graph ordena los puntos por su distancia al k-ésimo vecino más cercano (de mayor a menor). El **codo de la curva** indica el `eps` óptimo:

```
Por encima del codo: eps demasiado pequeño → demasiado ruido
Por debajo del codo: eps demasiado grande → todo queda en un cluster
```

### Detección automática del codo

```python
nbrs = NearestNeighbors(n_neighbors=min_samples).fit(X_scaled)
dists, _ = nbrs.kneighbors(X_scaled)
kth = np.sort(dists[:, min_samples - 1])[::-1]

# Segunda derivada sobre zona central (evitar artefactos de borde)
margen   = max(10, int(len(kth) * 0.05))
zona     = slice(margen, len(kth) - margen)
d2       = np.diff(np.diff(kth))
codo_rel = int(np.argmax(d2[zona])) + margen
eps_auto = round(float(kth[codo_rel]), 3)
```

### Heurística para `min_samples`

```python
MIN_SAMPLES_DBSCAN = N_DIMS  # n_dimensiones del modelo
```

**Justificación:** La heurística estándar para datasets medianos recomienda `min_samples ≥ n_dimensiones + 1`. Se evalúan tres candidatos (`N_DIMS`, `N_DIMS+2`, `N_DIMS+5`) para verificar la sensibilidad del resultado.

---

## Paso 9.2 — Modelo DBSCAN y Diagnóstico Automático

```python
dbscan_model = DBSCAN(eps=EPS_DBSCAN, min_samples=MIN_SAMPLES_DBSCAN)
dbscan_labels = dbscan_model.fit_predict(X_scaled)
```

### Diagnóstico automático del resultado

Si el resultado es 1 solo cluster, el notebook prueba automáticamente valores reducidos de `eps`:

```python
for fraccion in [0.75, 0.50, 0.35]:
    eps_test = round(EPS_DBSCAN * fraccion, 3)
    # Evaluar si el resultado cambia
```

---

## ⚠️ ¿Por qué DBSCAN puede encontrar "1 solo cluster" en este dataset?

Este resultado **no es un error** — es información valiosa.

### La maldición de la dimensionalidad (explicación simple)

Imagina separar grupos de personas en un estadio apagando todas las luces y usando solo el sonido de sus pasos:
- Con **3 personas** (pocas dimensiones): puedes distinguir grupos por el silencio entre ellos.
- Con **200 personas** (muchas dimensiones): todos los pasos se mezclan y no hay zonas de silencio que separen grupos.

Eso es exactamente lo que ocurre en el **espacio de alta dimensionalidad del modelo**: las distancias euclidianas entre todos los puntos se homogenizan. No hay zonas de "baja densidad" que separen clusters naturales.

### ¿Qué nos dice esto?

| Resultado DBSCAN | Interpretación |
|-----------------|----------------|
| 1 cluster denso | El dataset **no tiene estructura de densidad separada** en el espacio de 4 variables |
| Puntos de ruido (−1) | Desarrolladores con **perfiles estadísticamente atípicos** — los más urgentes de revisar |
| K-Means segmenta mejor | Porque K-Means **impone** particiones aunque no haya separación natural clara |

### Conclusión metodológica

- **K-Means** es el modelo adecuado para **segmentar perfiles** en este dataset.
- **DBSCAN** es valioso aquí no para clustering, sino para **detectar outliers**: los desarrolladores que no encajan en ningún patrón esperado.

### Propuesta de mejora

Si se quisiera que DBSCAN encuentre múltiples clusters:
1. Aplicar primero PCA reteniendo componentes con ≥75–80% de varianza acumulada
2. Ejecutar DBSCAN en ese espacio reducido donde las distancias son más discriminativas

---

## Paso 9.3 — Visualización DBSCAN

Se proyecta con PCA a 2D para visualizar la estructura de densidad:

```
Puntos de color   → pertenecen a un cluster denso
Puntos X (rojo)   → ruido (−1), outliers identificados por DBSCAN
```

> La proyección PCA distorsiona ligeramente las distancias originales (4D → 2D), pero permite visualizar la estructura de densidad de forma interpretable.

---

## Comparativa K-Means vs DBSCAN

| Métrica | K-Means | DBSCAN |
|---------|---------|--------|
| Algoritmo | Partitivo | Densidad |
| Requiere k | Sí (`K_OPTIMO`) | No |
| Clusters encontrados | `K_OPTIMO` | 1 (o más si hay estructura densa) |
| Puntos de ruido | 0 (ninguno) | N puntos (N%) |
| Silhouette | calculado | N/A si 1 cluster |
| Davies-Bouldin | calculado | N/A |
| Calinski-H | calculado | N/A |

### Conclusión de la comparativa

```
K-Means → segmentación de K_OPTIMO perfiles interpretables
          útil para políticas organizacionales por grupo

DBSCAN  → detecta desarrolladores con perfil atípico
          útil para intervenciones individuales urgentes

Ambos modelos son complementarios:
K-Means define grupos. DBSCAN identifica excepciones.
```

---

## Cruce DBSCAN vs Isolation Forest + LOF

En el Paso 11.2B se verifica cuántos puntos de ruido DBSCAN coinciden con las anomalías IF+LOF:

| Intersección | Interpretación |
|-------------|----------------|
| Alto solapamiento DBSCAN ∩ IF+LOF | Los tres métodos detectan los mismos atípicos → máxima confianza |
| Bajo solapamiento | DBSCAN detecta outliers de densidad; IF/LOF detecta outliers estadísticos — perspectivas complementarias |

---

← [K-Means](04_KMeans) | [Reducción de Dimensionalidad →](06_Dimensionalidad)
