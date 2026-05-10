# 03 — K-Means: Selección de k y Resultados

## Cómo funciona K-Means

K-Means es un algoritmo de partición que agrupa puntos minimizando la distancia de cada uno a su centroide asignado. Opera en cuatro pasos iterativos:

1. **Inicialización:** coloca k centroides en el espacio (k-means++ los ubica de forma dispersa para evitar mínimos locales)
2. **Asignación:** cada punto se asigna al centroide más cercano (distancia euclidiana)
3. **Actualización:** cada centroide se mueve al promedio de todos sus puntos asignados
4. **Convergencia:** repite hasta que los centroides no se mueven o se alcanza `max_iter`

**Resultado:** cada desarrollador queda asignado a un cluster (0, 1, 2...). Los números son arbitrarios — el significado lo asigna el analista interpretando los centroides.

---

## Por qué se necesita elegir k de antemano

K-Means exige que el analista especifique el número de clusters **antes de entrenar**. Elegir mal este valor produce segmentaciones que no reflejan la estructura real de los datos:

- k muy pequeño → grupos heterogéneos que mezclan perfiles distintos
- k muy grande → grupos casi idénticos sin valor interpretativo

Para elegir k con evidencia objetiva se evalúan **4 métricas complementarias** en el rango k=2 a k=12.

---

## Paso 6A — Evaluación de k=2 a k=12 con 4 métricas

| Métrica | Dirección óptima | Qué mide |
|---|---|---|
| **Inercia (Codo)** | Menor + punto de quiebre | Suma de distancias cuadradas de cada punto a su centroide. Siempre baja al aumentar k — por eso se busca el codo, no el mínimo absoluto. |
| **Silhouette Score** | Mayor (rango −1 a +1) | Para cada punto: (distancia al cluster más cercano − distancia a su propio cluster) / máximo. Cercano a 1 = clusters bien separados. |
| **Davies-Bouldin Index** | Menor (mín = 0) | Similitud promedio entre cada cluster y el más parecido a él. Menor = clusters más distintos entre sí. |
| **Calinski-Harabasz Score** | Mayor | Ratio de varianza entre clusters vs varianza dentro de clusters. Mayor = clusters más compactos y separados. |

---

## Paso 6B — Panel visual de 4 métricas

Se generan 4 gráficos en un panel 2×2:
- Curva de inercia con el codo marcado (detectado por segunda derivada)
- Curva Silhouette con el máximo marcado
- Curva Davies-Bouldin con el mínimo marcado
- Curva Calinski-Harabasz con el máximo marcado

---

## Paso 6C — Ranking combinado y selección automática

Para evitar depender de una sola métrica, se construye un **ranking combinado**:

```python
# Cada k recibe un ranking (posición) en cada métrica
df_met['R_Sil']  = df_met['Silhouette'].rank(ascending=False)
df_met['R_DB']   = df_met['Davies_B'].rank(ascending=True)
df_met['R_CH']   = df_met['Calinski'].rank(ascending=False)
df_met['R_Iner'] = df_met['Inercia'].rank(ascending=True)

# Score combinado: menor = mejor k
df_met['Score_Combinado'] = df_met['R_Sil'] + df_met['R_DB'] + df_met['R_CH'] + df_met['R_Iner']
```

El k con menor score combinado es el seleccionado. En caso de empate, Silhouette tiene prioridad como métrica principal.

**Resultado:** `k = 2` como óptimo — ambas métricas principales (Silhouette y Davies-Bouldin) convergen en k=2.

---

## Paso 7 — Entrenamiento final K-Means

```python
kmeans_final = KMeans(
    n_clusters=K_OPTIMO,
    init='k-means++',
    n_init=20,
    max_iter=500,
    random_state=42
)
cluster_labels_km = kmeans_final.fit_predict(X_scaled)
```

- `n_init=20` → 20 reiniciaciones con distintos puntos de inicio, se conserva la mejor
- `max_iter=500` → número máximo de iteraciones por ejecución

**Métricas del modelo final:**

| Métrica | Valor | Interpretación |
|---|---|---|
| Silhouette | ~0.14 | Moderado — solapamiento esperado con variables independientes |
| Davies-Bouldin | mínimo para k=2 | Los clusters son tan distintos entre sí como es posible con estos datos |
| Calinski-Harabasz | alto para k=2 | Buena relación varianza entre/dentro de clusters |

**¿Por qué el Silhouette es bajo (~0.14)?**  
Porque las 11 variables tienen correlaciones bajas entre sí (la mayoría r < 0.3). Sin correlaciones fuertes no hay "ejes naturales" que separen los grupos con nitidez geométrica. Esto es una característica del dataset, no un fallo del modelo.

---

## Paso 7B — Heatmap de centroides

El centroide de cada cluster es el punto promedio de todos sus miembros. El heatmap de centroides muestra los valores **estandarizados** de cada variable en cada cluster:

- 🟢 **Verde intenso** → esa variable está por encima del promedio global en ese cluster
- 🔴 **Rojo intenso** → esa variable está por debajo del promedio global
- ⚪ **Blanco/amarillo** → cercano al promedio global (no es característica distintiva del cluster)

Este gráfico es la base para el etiquetado con criterio de negocio.

---

## Paso 8 — Etiquetado con criterio de negocio

Los clusters no tienen nombre automático. El analista los interpreta leyendo el heatmap:

### Cómo leer el heatmap para etiquetar

| Cluster | Variables verdes (altas) | Variables rojas (bajas) | Etiqueta sugerida |
|---|---|---|---|
| **Cluster 0** | `sleep_hours`, `exercise_hours`, `commits_per_day` | `stress_level`, `daily_work_hours`, `meetings_per_day` | 🟢 Perfil Equilibrado — bajo riesgo |
| **Cluster 1** | `stress_level`, `daily_work_hours`, `screen_time`, `bugs_per_day` | `sleep_hours`, `exercise_hours` | 🔴 Perfil Sobrecargado — alto riesgo |

> **Importante:** Las etiquetas deben actualizarse cada vez que se ejecuta el notebook, ya que los números de cluster pueden asignarse en distinto orden.

### Validación contra `burnout_level`

Aunque `burnout_level` no se usó en el entrenamiento, se compara con los clusters para verificar coherencia:

```python
# Distribución de burnout_level por cluster (en porcentaje)
pd.crosstab(df_resultado['Cluster_KMeans'], df_resultado['burnout_level'],
            normalize='index') * 100
```

Si el Cluster Sobrecargado concentra la mayoría de registros con `burnout_level = 'High'`, el modelo capturó el patrón real sin haber visto la etiqueta. **Esto es validación posterior, no entrenamiento supervisado.**

---

## Paso 8A — Interpretabilidad avanzada

Se generan 4 visualizaciones adicionales para una comprensión profunda de los clusters:

| Visualización | Qué revela |
|---|---|
| **Barras de tamaño** | Si los grupos son balanceados o hay clusters muy pequeños (posibles outliers) |
| **Tabla de perfil promedio** | Medias de cada variable por cluster en escala original (interpretable en unidades reales) |
| **Radar chart** | Forma visual del perfil multivariable de cada cluster normalizado entre 0 y 1 |
| **Boxplots por cluster** | Distribución de cada variable en cada grupo — revela solapamiento y outliers internos |

---

→ Anterior: [02 — EDA y Preprocesamiento](02-eda-y-preprocesamiento.md)  
→ Siguiente: [04 — DBSCAN](04-dbscan.md)
