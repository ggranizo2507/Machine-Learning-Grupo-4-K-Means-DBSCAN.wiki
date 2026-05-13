# 🌑 07 · DBSCAN — Clustering por Densidad

> [← 06 K-Means Perfiles](./06_KMeans_Perfiles) · [🏠 Home](./Home) · [08 Reducción Dimensional →](./08_Reduccion_Dimensional)

---

## ¿Por qué DBSCAN después de K-Means?

K-Means **obliga** a cada punto a pertenecer a un cluster y necesita que definamos `k` de antemano. DBSCAN hace lo contrario: **descubre zonas densas automáticamente** y marca como **ruido (−1)** los puntos que no pertenecen a ninguna región densa.

| Característica | K-Means | DBSCAN |
|---|---|---|
| Necesita `k` definido | ✅ Sí | ❌ No |
| Maneja ruido / outliers | ❌ No (todos asignados) | ✅ Sí (etiqueta −1) |
| Forma de clusters | Solo esférica | Cualquier forma |
| Parámetros principales | `k` | `eps`, `min_samples` |
| Sensible a dimensionalidad | Moderado | Alta sensibilidad |

---

## Parámetros de DBSCAN

### `eps` — radio de vecindad

Distancia máxima para considerar dos puntos como vecinos. Un punto es **core point** si tiene al menos `min_samples` vecinos dentro de su radio `eps`.

- `eps` demasiado pequeño → muchos puntos de ruido, clusters diminutos
- `eps` demasiado grande → todo queda en un único cluster enorme

### `min_samples` — mínimo de vecinos

Número mínimo de puntos dentro del radio `eps` para que un punto sea core point.

**Heurística:** `min_samples ≥ n_dimensiones + 1`
Con 4 dimensiones en el espacio final: `min_samples ≥ 5`

---

## Paso 9.1 — K-Distance Graph para elegir `eps`

El K-Distance Graph ordena todos los puntos por su distancia al k-ésimo vecino más cercano (de mayor a menor). El codo de la curva indica el `eps` óptimo.

```python
N_DIMS        = len(FEATURES_MODEL)           # 4
MS_CANDIDATOS = [N_DIMS, N_DIMS+2, N_DIMS+5]  # [4, 6, 9]

# Para cada min_samples candidato:
nbrs = NearestNeighbors(n_neighbors=ms).fit(X_scaled)
dists, _ = nbrs.kneighbors(X_scaled)
kth = np.sort(dists[:, ms - 1])[::-1]

# Detección automática del codo: segunda derivada en zona central
# (se recorta el 5% de cada extremo para ignorar artefactos de borde)
codo_rel = int(np.argmax(d2[zona])) + margen
eps_auto = round(float(kth[codo_rel]), 3)
```

El notebook genera un panel con tres K-Distance Graphs (uno por cada `min_samples` candidato) y reporta el `eps` sugerido por cada uno.

**Parámetros seleccionados:**
```
min_samples = N_DIMS  (= n_dimensiones del modelo)
eps         = codo del K-Distance Graph correspondiente
```

---

## La maldición de la dimensionalidad — por qué DBSCAN puede encontrar 1 solo cluster

### Explicación intuitiva

Imagina que intentas separar grupos de personas en un estadio **apagando todas las luces**, usando solo el sonido de sus pasos:

- Con **3 personas** (pocas dimensiones): distingues grupos por el silencio entre ellos
- Con **200 personas** (muchas dimensiones): todos los pasos se mezclan — no hay zonas de silencio que separen grupos

Eso es exactamente lo que ocurre en el espacio de features: con distribuciones uniformes en 4 dimensiones, **las distancias euclidianas entre todos los puntos se homogenizan**. No hay zonas de baja densidad que separen clusters naturales. DBSCAN ve una única nube continua.

### Confirmación automática con exploración de `eps`

Si DBSCAN produce 1 solo cluster, el notebook verifica reduciendo `eps`:

```
eps original → 1 cluster + ruido
eps × 0.75  → verificar...
eps × 0.50  → verificar...
eps × 0.35  → verificar...

Si ningún eps produce múltiples clusters estables:
→ CONFIRMADO: densidad uniforme en el espacio final del modelo
→ DBSCAN no puede segmentar; K-Means es el modelo adecuado para perfiles
```

---

## ¿Qué nos dice el resultado de 1 cluster?

| Resultado | Interpretación correcta |
|---|---|
| **1 cluster denso** | El dataset no tiene estructura de densidad separada en el espacio final. Los 2 perfiles de K-Means son fronteras métricas, no densidades separadas. |
| **Puntos de ruido (−1)** | Desarrolladores con **perfiles estadísticamente atípicos** — los más urgentes de revisar individualmente. |
| **K-Means segmenta mejor** | Porque K-Means *impone* particiones aunque no haya separación natural de densidad. |

> ⚠️ Un resultado de 1 cluster NO es un fallo de DBSCAN. Es **información diagnóstica valiosa**: confirma que los 2 perfiles de K-Means son particiones métricas válidas en un espacio sin densidades naturalmente separadas. Esto es coherente con la naturaleza sintética del dataset (distribuciones uniformes, sin outliers IQR).

---

## Comparativa final K-Means vs DBSCAN

| Dimensión | K-Means | DBSCAN |
|---|---|---|
| **Clusters encontrados** | 2 | 1 (espacio uniformemente denso) |
| **Puntos de ruido** | 0 | ~5% del train |
| **Silhouette** | ~0.25 | N/A (1 cluster) |
| **Uso en este proyecto** | Segmentación de perfiles | Detección de outliers |
| **Valor principal** | Políticas grupales de bienestar | Intervenciones individuales urgentes |

**Conclusión metodológica:**

Los dos modelos son **complementarios, no competidores**:
- K-Means define grupos → políticas organizacionales por perfil
- DBSCAN identifica excepciones → intervenciones individuales urgentes para el ~5% de outliers

---

## Propuesta de mejora si se requiere DBSCAN con múltiples clusters

Si se quisiera que DBSCAN encuentre múltiples clusters en datos reales:

1. Aplicar **PCA reteniendo los componentes que acumulen ≥75% de varianza** (3-4 componentes según tabla del Paso 10.1)
2. Ejecutar DBSCAN en ese espacio reducido donde las distancias euclidianas son más discriminativas

En datos reales con mayor variabilidad y outliers genuinos, DBSCAN en el espacio original también podría ser más efectivo que en este dataset sintético.

---

> [← 06 K-Means Perfiles](./06_KMeans_Perfiles) · [🏠 Home](./Home) · [08 Reducción Dimensional →](./08_Reduccion_Dimensional)
