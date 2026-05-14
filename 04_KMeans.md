# 🔵 Modelo K-Means

> **Pasos 6–8 del Notebook**

K-Means es el modelo principal de segmentación. Agrupa desarrolladores en *k* clusters minimizando la suma de distancias euclidianas al cuadrado de cada punto a su centroide.

---

## Paso 6 — Selección del k Óptimo

### ¿Por qué no usar un k arbitrario?

K-Means requiere que se especifique el número de clusters de antemano. Elegirlo sin criterio puede producir:
- **k muy pequeño:** clusters demasiado heterogéneos — mezcla perfiles distintos
- **k muy grande:** clusters artificiales — fragmenta grupos naturales

### Rango evaluado: k = 2 a 12

Se prueban **11 valores** de k con cuatro métricas complementarias:

| Métrica | Mejor valor | Qué mide |
|---------|-------------|---------- |
| **Inercia (Codo)** | Punto de quiebre | Suma de distancias² al centroide. Siempre decrece al subir k — el "codo" indica cuándo dejar de ganar |
| **Silhouette Score** | Máximo ∈ [−1, +1] | Cohesión interna vs separación entre clusters. Cercano a +1: clusters bien separados |
| **Davies-Bouldin** | Mínimo ∈ [0, ∞) | Similitud promedio entre cada cluster y su más similar. Menor es mejor |
| **Calinski-Harabasz** | Máximo ∈ [0, ∞) | Ratio varianza entre-clusters / varianza intra-cluster. Mayor es mejor |

### Detección automática del codo

```python
diffs2 = np.diff(np.diff(inercias))
codo_k = ks[np.argmax(np.abs(diffs2)) + 2]
```

Se calcula la segunda derivada de la inercia. El punto donde es máxima en valor absoluto indica el mayor cambio de curvatura — el codo real.

### Ranking combinado

Las métricas se normalizan al rango [0,1] para hacerlas comparables:

```python
# Silhouette y Calinski-H: mayor es mejor → invertir (menor score = mejor)
df_met['Sil_norm'] = 1 - MinMaxScaler().fit_transform(df_met[['Silhouette']])
# Davies-Bouldin: menor es mejor → directo
df_met['DB_norm']  = MinMaxScaler().fit_transform(df_met[['Davies_Bouldin']])
# Score combinado
df_met['Score_Combinado'] = (Sil_norm + DB_norm + CH_norm) / 3
```

El k con **menor Score_Combinado** es el candidato óptimo.

---

## Paso 6C — Decisión Final: k Óptimo

La selección sigue una lógica de **votación ajustada**:

1. Cada métrica "vota" por su k óptimo: Silhouette, Davies-Bouldin, Calinski-H
2. Si Davies-Bouldin tiene diferencia < 0.05 entre su k óptimo y k=2, se considera que no hay ventaja práctica real y se excluye del voto
3. Si hay mayoría de votos → k ganador
4. Si no hay mayoría → el ranking combinado desempata

### ¿Por qué k=2 es el resultado típico?

Con 4 variables limpias (sin leakage) en un dataset sintético de distribuciones uniformes, los desarrolladores se separan en **dos perfiles fundamentales**:

- 🔴 **Perfil de Alto Riesgo:** alta carga operativa, bajo índice de recuperación, alto ratio trabajo/descanso
- 🟢 **Perfil Equilibrado:** carga moderada, buenos hábitos de descanso y ejercicio

k=3 **fragmenta** uno de los dos grupos naturales en mitades arbitrarias, bajando las métricas de calidad.

### Comparativa k=2 vs k=3

| Métrica | k=2 | k=3 | Interpretación |
|---------|-----|-----|----------------|
| Silhouette | mayor | menor | k=3 fragmenta un grupo natural |
| Davies-Bouldin | menor | mayor | k=3 produce clusters más similares entre sí |
| Calinski-H | mayor | menor | k=3 pierde separación entre grupos |

---

## Paso 7A — Entrenamiento Final K-Means

```python
kmeans_final = KMeans(
    n_clusters=K_OPTIMO,
    init='k-means++',    # Inicialización inteligente (mejor que random)
    n_init=20,           # 20 inicializaciones → elegir la mejor
    max_iter=500,
    random_state=42
)
cluster_labels_km = kmeans_final.fit_predict(X_scaled)
```

### ¿Por qué `k-means++`?

La inicialización estándar (aleatoria) puede converger a óptimos locales pobres. `k-means++` selecciona los centroides iniciales de forma que estén bien distribuidos, acelerando la convergencia y mejorando la solución final.

### Validación en datos no vistos

```python
cluster_labels_val = kmeans_final.predict(X_val_scaled)

Silhouette train: X.XXXX
Silhouette val:   X.XXXX
Diferencia:       < 0.05  ✅ Modelo generaliza correctamente
```

Una diferencia Silhouette train/val menor a 0.05 indica que el clustering captura patrones reales, no ruido del conjunto de entrenamiento.

---

## Paso 7B — Heatmap de Centroides

El heatmap muestra los valores **estandarizados** de cada variable en cada centroide:

```
Verde intenso  → variable muy por encima del promedio global
Rojo intenso   → variable muy por debajo del promedio global
Blanco/amarillo → cercano al promedio global
```

### Guía de interpretación

| Variable en centroide | Alto (verde) | Bajo (rojo) |
|----------------------|-------------|------------|
| `ratio_trabajo_descanso` | Jornadas largas + poco sueño | Equilibrio trabajo-descanso |
| `carga_operativa` | Muchos bugs + muchas reuniones | Carga técnica baja |
| `indice_recuperacion` | Mucho sueño + ejercicio regular | Sin recuperación |
| `caffeine_intake` | Alta compensación energética | Bajo consumo de cafeína |

---

## Paso 8 — Etiquetado y Validación

### Etiquetado automático por centroides

```python
# El cluster de mayor ratio_trabajo_descanso → perfil de alto riesgo
cluster_alto = perfil_clusters['ratio_trabajo_descanso'].idxmax()
cluster_bajo = perfil_clusters['ratio_trabajo_descanso'].idxmin()
```

Las etiquetas se asignan dinámicamente según los valores reales de los centroides, sin valores hardcodeados.

### Validación con `burnout_level` (referencia externa)

Esta es la única vez que `burnout_level` entra al análisis, y es **exclusivamente para validar**:

| Pregunta | Respuesta esperada |
|---------|-------------------|
| ¿El Cluster Alto Riesgo tiene mayoría de burnout=High? | Sí → el modelo capturó el patrón real |
| ¿El Cluster Equilibrado tiene mayoría de burnout=Low? | Sí → coherencia con la realidad |
| ¿La distribución es similar en train y val? | Sí → el modelo generaliza |

### Test Chi² de independencia

```python
chi2, p_valor, dof, _ = chi2_contingency(tabla_cruzada)
```

- **p < 0.05:** Los clusters diferencian significativamente `burnout_level` → el modelo capturó estructura real
- **p ≥ 0.05:** La distribución es similar en todos los clusters → el modelo no logró separar bien

---

## Paso 8A — Interpretabilidad Avanzada

El notebook genera cuatro vistas complementarias para cada perfil:

| Visualización | Qué revela |
|--------------|-----------|
| **Tamaño por cluster** | Si los grupos son balanceados o si hay clusters muy pequeños |
| **Perfil promedio** | Medias por cluster en escala original para comparación directa |
| **Radar chart** | Forma visual del perfil multivariable de cada cluster |
| **Boxplots** | Dispersión y solapamiento entre clusters por variable |

---

## Métricas Finales K-Means

| Métrica | Train | Val | Estado |
|---------|-------|-----|--------|
| Silhouette | calculado | calculado | ✅ si Δ < 0.05 |
| Davies-Bouldin | calculado | calculado | — |
| Calinski-H | calculado | N/A | — |
| Inercia | calculado | N/A | — |

> Los valores exactos se generan en ejecución. Ver salida del Paso 7A.

---

← [Preprocesamiento](03_Preprocesamiento) | [DBSCAN →](05_DBSCAN)
