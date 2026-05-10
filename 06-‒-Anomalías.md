# 06 — Detección de Anomalías: Isolation Forest y LOF

## Por qué detectar anomalías en este contexto

Los clusters de K-Means y DBSCAN agrupan los **perfiles típicos**: el desarrollador sobrecargado promedio, el desarrollador equilibrado promedio. Pero en la gestión de equipos, los casos más urgentes suelen ser los **atípicos**: desarrolladores cuyo perfil no encaja en ningún patrón conocido.

Estos perfiles anómalos pueden representar:

- Desarrolladores que **sub-reportan estrés** aunque trabajen muchas horas (posible riesgo no detectado)
- Perfiles con **combinaciones inusuales** de variables (alto estrés + pocas horas, o muchos commits pero bajo stress)
- **Errores de datos** o situaciones laborales muy particulares que merecen revisión individual

Se usan dos métodos con enfoques complementarios para reducir falsos positivos.

---

## Isolation Forest

### Cómo funciona

Isolation Forest construye árboles de decisión aleatorios iterativamente. En cada árbol, selecciona aleatoriamente una variable y un valor de corte para dividir los datos.

**Principio clave:** los puntos anómalos se **aíslan en pocas divisiones** porque tienen valores extremos en alguna variable — son los más fáciles de separar del resto. Los puntos normales requieren muchas divisiones para quedar aislados.

El **anomaly score** es inversamente proporcional al número promedio de divisiones necesarias para aislar el punto.

### Parámetros

```python
IsolationForest(
    contamination=0.05,    # Asume que ~5% del dataset son anomalías
    random_state=42        # Reproducibilidad
)
```

`contamination=0.05` define el umbral de decisión. Este valor puede ajustarse según el criterio de negocio: si RR.HH. quiere revisar más casos, se aumenta; si los recursos son limitados, se reduce.

### Fortalezas y limitaciones

| Fortaleza | Limitación |
|---|---|
| Rápido — escala bien con 7.000 registros | Detecta anomalías **globales** — un punto puede ser normal en su vecindario aunque sea extremo globalmente |
| Robusto — no asume distribución de los datos | El parámetro `contamination` es subjetivo |
| Funciona bien en alta dimensionalidad | No distingue por qué un punto es anómalo |

---

## LOF — Local Outlier Factor

### Cómo funciona

LOF compara la **densidad local** de cada punto con la de sus vecinos. Un punto es anómalo si tiene una densidad local significativamente menor que la de sus vecinos — está en una zona "vacía" relativa a su entorno.

**Diferencia clave con Isolation Forest:** LOF detecta anomalías **relativas al contexto local**, no globales. Un punto puede ser perfectamente normal en el dataset completo pero anómalo dentro de su vecindario.

### Parámetros

```python
LocalOutlierFactor(
    n_neighbors=20,        # Número de vecinos para estimar densidad local
    contamination=0.05     # Misma proporción esperada de anomalías
)
```

`n_neighbors=20` es el balance entre sensibilidad local (poco vecinos) y estabilidad (muchos vecinos).

### Fortalezas y limitaciones

| Fortaleza | Limitación |
|---|---|
| Detecta anomalías **locales** que IF no ve | Más sensible al parámetro `n_neighbors` |
| Considera el entorno de cada punto | Más lento que IF para datasets grandes |
| Distingue entre "outlier global" y "outlier local" | No escala tan bien en alta dimensionalidad |

---

## Estrategia de consenso IF + LOF

Se ejecutan ambos métodos de forma independiente y se comparan sus resultados:

```python
df_resultado['Anomaly_IF']  = if_model.fit_predict(X_scaled)    # 1=normal, -1=anomalía
df_resultado['Anomaly_LOF'] = lof_model.fit_predict(X_scaled)   # 1=normal, -1=anomalía

# Consenso: marcado como anomalía por AMBOS métodos
df_resultado['Consenso_IF_LOF'] = (
    (df_resultado['Anomaly_IF'] == -1) & (df_resultado['Anomaly_LOF'] == -1)
).astype(int)
```

### Interpretación del consenso

| Combinación | Interpretación | Acción recomendada |
|---|---|---|
| IF=−1 y LOF=−1 | **Consenso** — anomalía con alta confianza | Revisión individual urgente con RR.HH. |
| Solo IF=−1 | Extremo globalmente, normal en su vecindario | Revisión secundaria |
| Solo LOF=−1 | Normal globalmente, anómalo en su vecindario local | Investigar contexto de equipo |
| IF=1 y LOF=1 | Normal en ambas perspectivas | Sin acción específica |

---

## Resultados obtenidos

| Método | Anomalías detectadas | Porcentaje |
|---|---|---|
| Isolation Forest | ~350 desarrolladores | ~5 % |
| LOF | ~350 desarrolladores | ~5 % |
| **Consenso IF+LOF** | **~175 desarrolladores** | **~2.5 %** |

### Perfil de las anomalías

Las anomalías de consenso muestran un patrón contraintuitivo: **menor `stress_level` y menos `meetings_per_day`** que la población normal. Esto puede indicar:

- **Sub-reporte de estrés:** desarrolladores que no reconocen o no declaran su nivel real de estrés
- **Condiciones laborales muy distintas:** trabajo remoto extremo, equipos muy pequeños, proyectos con dinámicas inusuales
- **Perfiles de alta resiliencia:** combinaciones de variables que normalmente generarían burnout pero no lo hacen en estos casos

Estos son los perfiles más interesantes para una conversación 1:1 con RR.HH. porque **no encajan en ningún patrón esperado**.

---

## Visualización LOF: panel de 4 gráficas

Se genera un panel con cuatro vistas complementarias:

1. **Scatter PCA:** puntos normales (azul) vs anomalías LOF (naranja) vs consenso IF+LOF (rojo) — muestra dónde están los outliers en el espacio 2D
2. **LOF Score vs Cluster K-Means:** distribuye el score de anomalía por cluster — revela si algún cluster concentra más outliers
3. **Comparativa de variables clave:** barras comparando medias de variables principales entre normales, anomalías LOF y consenso
4. **Distribución de anomalías por cluster:** qué porcentaje de cada cluster K-Means está marcado como outlier

---

→ Anterior: [05 — PCA y t-SNE](05-pca-tsne.md)  
→ Siguiente: [07 — Perfiles y Conclusiones](07-perfiles-y-conclusiones.md)
