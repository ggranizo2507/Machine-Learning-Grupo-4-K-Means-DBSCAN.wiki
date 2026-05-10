# 08 — Limitaciones Técnicas y Propuestas de Mejora

> La capacidad de identificar las propias limitaciones y proponer soluciones concretas es una competencia esencial en ciencia de datos. Este documento documenta de forma honesta qué no funciona perfectamente en este análisis y exactamente cómo se podría mejorar.

---

## Limitación 1 — Redundancia entre `daily_work_hours` y `screen_time` (r = 0.93)

### El problema

Estas dos variables tienen una correlación de Pearson de **r = 0.93**, lo que significa que prácticamente miden la misma dimensión: "tiempo en modo trabajo activo". Mantener ambas en el modelo le da artificialmente **el doble de peso al eje de horas de trabajo** en el cálculo de distancias euclidianas de K-Means y DBSCAN.

**Efecto concreto:** el modelo prioriza excesivamente la variable de horas sobre variables igualmente importantes como `sleep_hours` o `exercise_hours`.

### Evidencia

```python
corr = df_raw[['daily_work_hours', 'screen_time']].corr()
print(corr)
# Output:
#                   daily_work_hours  screen_time
# daily_work_hours          1.000000     0.927...
# screen_time               0.927...     1.000000
```

### Propuesta de mejora A — Eliminar `screen_time`

```python
FEATURES_SIN_REDUNDANCIA = [f for f in FEATURES if f != 'screen_time']
df_model_mejorado = df[FEATURES_SIN_REDUNDANCIA].copy()
# Continuar el pipeline normalmente con 10 features en lugar de 11
```

### Propuesta de mejora B — Variable compuesta

```python
df['intensidad_laboral'] = (df['daily_work_hours'] + df['screen_time']) / 2
# Reemplaza ambas variables con una sola que las consolida
FEATURES_CONSOLIDADOS = [f for f in FEATURES
                         if f not in ['daily_work_hours', 'screen_time']] + ['intensidad_laboral']
```

---

## Limitación 2 — Silhouette Score bajo (~0.14)

### El problema

Un Silhouette Score de 0.14 indica que los clusters tienen **solapamiento significativo**: muchos desarrolladores están en la frontera entre grupos y podrían pertenecer a cualquiera de ellos. Los centroides están bien definidos pero las "fronteras" entre clusters son difusas.

### Causa raíz

Las 11 variables del dataset son estadísticamente independientes entre sí (correlaciones bajas). Sin correlaciones fuertes, no hay "ejes naturales" que creen separaciones claras en el espacio de features. K-Means puede encontrar clusters, pero su separación geométrica es limitada.

### Propuesta de mejora — Pipeline PCA → KMeans

Aplicar PCA antes del clustering para trabajar en un espacio más compacto donde los clusters sean más nítidos:

```python
from sklearn.decomposition import PCA
from sklearn.cluster import KMeans
from sklearn.pipeline import Pipeline
from sklearn.metrics import silhouette_score

# Pipeline PCA (6 PCs = ~80% varianza) → KMeans
pipeline_mejorado = Pipeline([
    ('pca', PCA(n_components=6, random_state=42)),
    ('kmeans', KMeans(n_clusters=K_OPTIMO, init='k-means++',
                      n_init=20, random_state=42))
])

labels_mejorados = pipeline_mejorado.fit_predict(X_scaled)

# Comparar Silhouette en espacio reducido
X_pca6 = PCA(n_components=6, random_state=42).fit_transform(X_scaled)
sil_mejorado = silhouette_score(X_pca6, labels_mejorados)

print(f'Silhouette original (11D): ~0.14')
print(f'Silhouette con PCA previo (6D): {sil_mejorado:.4f}')
# Mejora esperada: 0.14 → 0.20-0.25
```

---

## Limitación 3 — DBSCAN encuentra 1 solo cluster en 11 dimensiones

### El problema

La maldición de la dimensionalidad impide que DBSCAN distinga zonas de alta y baja densidad en un espacio de 11 dimensiones. Las distancias euclidianas se homogenizan y DBSCAN ve una nube continua en lugar de clusters separados por zonas vacías.

### Propuesta de mejora — PCA previo a DBSCAN

```python
from sklearn.decomposition import PCA
from sklearn.neighbors import NearestNeighbors
from sklearn.cluster import DBSCAN
import numpy as np

# Paso 1: Reducir a 4 componentes (~70% varianza)
pca_previa = PCA(n_components=4, random_state=42)
X_reducido = pca_previa.fit_transform(X_scaled)

# Paso 2: K-Distance Graph en espacio reducido (el codo será más pronunciado)
nbrs_red = NearestNeighbors(n_neighbors=5).fit(X_reducido)
dist_red, _ = nbrs_red.kneighbors(X_reducido)
kth_dist_red = np.sort(dist_red[:, 4])[::-1]

# Detectar codo
diffs2_red = np.diff(np.diff(kth_dist_red))
codo_idx_red = np.argmin(diffs2_red[10:-10]) + 10
eps_mejorado = round(float(kth_dist_red[codo_idx_red]), 3)

# Paso 3: DBSCAN en espacio reducido
dbscan_mejorado = DBSCAN(eps=eps_mejorado, min_samples=5)
labels_db_mejorado = dbscan_mejorado.fit_predict(X_reducido)

n_clusters_mejorado = len(set(labels_db_mejorado)) - (1 if -1 in labels_db_mejorado else 0)
n_ruido_mejorado = (labels_db_mejorado == -1).sum()

print(f'DBSCAN en 11D: 1 cluster + {(dbscan_labels == -1).sum()} ruido')
print(f'DBSCAN en 4D: {n_clusters_mejorado} clusters + {n_ruido_mejorado} ruido')
```

---

## Limitación 4 — Etiquetas de cluster no actualizadas automáticamente

### El problema

El diccionario `ETIQUETAS` en el Paso 8 del notebook contiene etiquetas hardcodeadas que no se actualizan automáticamente según los centroides reales calculados en cada ejecución. El número de cluster (0, 1, 2...) puede invertirse entre ejecuciones.

### Propuesta de mejora — Etiquetado automático basado en centroides

```python
# Calcular perfil promedio de cada cluster en escala original
perfil = df_resultado.groupby('Cluster_KMeans')[num_analisis].mean()

# Identificar clusters por stress_level (el predictor más fuerte)
cluster_alto_riesgo = perfil['stress_level'].idxmax()
cluster_bajo_riesgo = perfil['stress_level'].idxmin()

# Generar etiquetas automáticas con valores reales
ETIQUETAS_AUTO = {}
for c in range(K_OPTIMO):
    stress = perfil.loc[c, 'stress_level']
    horas  = perfil.loc[c, 'daily_work_hours']
    suenio = perfil.loc[c, 'sleep_hours']

    if c == cluster_alto_riesgo:
        ETIQUETAS_AUTO[c] = f'🔴 Alto Riesgo — stress={stress:.1f}, {horas:.1f}h/día, {suenio:.1f}h sueño'
    elif c == cluster_bajo_riesgo:
        ETIQUETAS_AUTO[c] = f'🟢 Bajo Riesgo — stress={stress:.1f}, {horas:.1f}h/día, {suenio:.1f}h sueño'
    else:
        ETIQUETAS_AUTO[c] = f'🟡 Riesgo Moderado — stress={stress:.1f}, {horas:.1f}h/día'

print('Etiquetas generadas automáticamente con valores reales:')
for k, v in ETIQUETAS_AUTO.items():
    n = (cluster_labels_km == k).sum()
    print(f'  Cluster {k}: {v}  [{n:,} devs]')
```

---

## Limitación 5 — Validación solo descriptiva, sin significancia estadística

### El problema

El análisis compara los clusters con `burnout_level` mediante tablas de distribución, pero no cuantifica si la diferencia observada es **estadísticamente significativa** o podría deberse al azar.

### Propuesta de mejora — Test Chi² de independencia

```python
from scipy.stats import chi2_contingency

# Tabla de contingencia: cluster vs burnout_level
tabla = pd.crosstab(
    df_resultado['Cluster_KMeans'],
    df_resultado['burnout_level']
)

chi2, p_valor, dof, expected = chi2_contingency(tabla)

print('Test Chi² — Independencia entre Cluster_KMeans y burnout_level')
print(f'  Chi²    = {chi2:.2f}')
print(f'  p-valor = {p_valor:.6f}')
print(f'  Grados de libertad = {dof}')
print()
if p_valor < 0.05:
    print('✅ Los clusters SÍ diferencian significativamente el nivel de burnout (p < 0.05)')
    print('   → El clustering capturó estructura real, no ruido aleatorio')
else:
    print('⚠️  Los clusters NO diferencian significativamente el nivel de burnout (p ≥ 0.05)')
    print('   → El clustering puede no estar capturando la estructura de burnout')
```

---

## Limitación 6 — Dataset sintético sin irregularidades naturales

### El problema

El dataset fue generado sintéticamente. Sus características delatan su origen artificial:

- Distribuciones perfectamente uniformes en todas las variables
- **0 outliers** detectados por el método IQR en las 11 variables (estadísticamente imposible en datos reales)
- Valores nulos en exactamente el mismo número de filas en cada columna (patrón MCAR perfecto)
- Correlaciones exactas y sin ruido

En datos reales habría: distribuciones con cola larga, outliers naturales, correlaciones ruidosas, y sesgo de respuesta en encuestas de estrés.

### Propuesta de mejora

Validar el pipeline completo con datos reales de encuestas de bienestar organizacional, como:

- Encuestas internas de RR.HH. anonimizadas
- Datasets públicos de bienestar laboral con datos de empleados reales
- Datos de plataformas como Gallup Q12, Burnout Inventory (MBI) o similares

Los modelos deberán ser más robustos al ruido, requerirán mayor atención al tratamiento de outliers, y los Silhouette Scores serán diferentes (posiblemente mayores si hay estructura real clara, o menores si el burnout es multifactorial y complejo).

---

## Resumen de propuestas de mejora

| # | Limitación | Impacto | Complejidad de implementación |
|---|---|---|---|
| 1 | Redundancia daily_work_hours / screen_time | Medio | Baja — eliminar una columna |
| 2 | Silhouette Score bajo | Alto | Media — agregar PCA al pipeline |
| 3 | DBSCAN con 1 solo cluster | Medio | Media — PCA previo a DBSCAN |
| 4 | Etiquetas no actualizadas | Bajo | Baja — código automático de etiquetado |
| 5 | Validación sin significancia estadística | Alto | Baja — agregar test Chi² |
| 6 | Dataset sintético | Alto | Alta — requiere datos reales |

---

→ Anterior: [07 — Perfiles y Conclusiones](07-perfiles-y-conclusiones.md)  
→ [Volver al README](../README.md)
