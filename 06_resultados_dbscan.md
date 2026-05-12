# 06 · Resultados DBSCAN

## ¿Por Qué DBSCAN Después de K-Means?

K-Means **obliga** a cada punto a pertenecer a un cluster. DBSCAN hace lo contrario: **descubre zonas densas automáticamente** y marca como ruido (−1) los puntos que no pertenecen a ninguna región densa. Esto hace a los dos modelos complementarios:

| Característica | K-Means | DBSCAN |
|----------------|---------|--------|
| Necesita definir k | ✅ Sí | ❌ No |
| Maneja ruido | ❌ No | ✅ Sí |
| Forma de clusters | Esférica | Cualquier forma |
| Parámetros | `k` | `eps`, `min_samples` |

## Selección de Parámetros

### min_samples

La heurística teórica correcta es `min_samples ≥ n_dimensiones + 1`. Con 5 variables en el espacio final: `min_samples = 5`.

Se evaluaron tres candidatos (5, 7, 10) usando el K-Distance Graph.

### eps — K-Distance Graph

El K-Distance Graph ordena los puntos por su distancia al k-ésimo vecino más cercano (de mayor a menor). El **codo de la curva** indica el eps óptimo:

- Por encima del codo: eps demasiado pequeño → demasiado ruido
- Por debajo del codo: eps demasiado grande → todo queda en un mismo cluster

## Resultado: 1 Solo Cluster Denso

DBSCAN encontró **1 único cluster denso** independientemente del valor de eps explorado (eps original, ×0.75, ×0.50, ×0.35). Este resultado no es un error.

### Diagnóstico de la Maldición de la Dimensionalidad

Con 5–7 dimensiones y distribución uniforme, las distancias euclidianas entre todos los puntos se homogenizan. No hay zonas de "baja densidad" que separen grupos naturales. DBSCAN ve una única nube continua.

Las tres señales del dataset sintético anticipaban este resultado:

| Señal | Dato | Implicación para DBSCAN |
|-------|------|------------------------|
| Skewness máximo | 0.06 | Sin zonas de baja densidad entre grupos |
| Outliers IQR | **0** en todas las columnas | Nube continua sin extremos naturales |
| Distribuciones | Uniformes | Distancias euclidianas homogéneas |

### Analogía Intuitiva

Imagina separar grupos de personas en un estadio apagando las luces y usando solo el sonido de sus pasos.

- Con 3 personas (pocas dimensiones): puedes distinguir grupos por el silencio entre ellos.
- Con 200 personas (muchas dimensiones): todos los pasos se mezclan y no hay zonas de silencio que separen grupos.

## El Valor Real de DBSCAN en Este Proyecto

Aunque DBSCAN no puede segmentar perfiles en este dataset, tiene un propósito concreto y valioso:

```
┌─────────────────────────────────────────────────────────┐
│  Detectar el ~5% de desarrolladores con perfil          │
│  estadísticamente atípico que no encajan en ninguna     │
│  zona densa del espacio de features.                    │
│                                                         │
│  Estos son los candidatos prioritarios para             │
│  intervención individual urgente en RRHH.               │
└─────────────────────────────────────────────────────────┘
```

## Comparativa Final K-Means vs DBSCAN

| Dimensión | K-Means | DBSCAN |
|-----------|---------|--------|
| Algoritmo | Partitivo | Densidad |
| Clusters encontrados | 2 | 1 |
| Puntos de ruido | 0 (ninguno) | ~5% del train |
| Silhouette | 0.1451 | N/A (1 cluster) |
| Propósito en este análisis | Segmentar perfiles | Detectar outliers de densidad |

> **Conclusión:** Ambos modelos son complementarios, no competidores. K-Means define los grupos; DBSCAN identifica las excepciones.

### Propuesta de Mejora

Para que DBSCAN encuentre múltiples clusters en este dataset, se podría aplicar primero **PCA reteniendo 4–5 componentes** (~75–80% de varianza) y luego DBSCAN en ese espacio reducido, donde las distancias son más discriminativas.

---

← [K-Means](05_resultados_kmeans) | [Reducción de Dimensionalidad →](07_reduccion_dimensionalidad)
