# 🚨 Detección de Anomalías: Isolation Forest y LOF

> **Pasos 11.1–11.4 del Notebook**

Los clusters K-Means y DBSCAN agrupan perfiles típicos. Las **anomalías** son desarrolladores cuyo perfil es estadísticamente inusual: no encajan bien en ningún patrón esperado. Identificarlos es de alto valor para RRHH y gestión del equipo.

---

## Estrategia: Dos Métodos, Un Consenso

Se aplican dos métodos complementarios y se cruzan los resultados:

| Método | Enfoque | Fortaleza |
|--------|---------|-----------|
| **Isolation Forest** | Árboles de aislamiento aleatorios | Escala bien, rápido en datasets grandes |
| **LOF** | Densidad local vs vecinos | Detecta anomalías **locales** (relativas al entorno) |

### Lógica del consenso

```
Si un punto es marcado por AMBOS métodos → mayor confianza de anomalía real
Si solo uno lo marca → posible caso borde, requiere revisión
```

---

## Paso 11.1 — Isolation Forest

### ¿Cómo funciona?

Isolation Forest construye árboles de decisión aleatorios. Los puntos que se **aislan en pocas divisiones** son anómalos: son los más fáciles de separar del resto porque tienen valores extremos en alguna variable.

```python
iso_forest = IsolationForest(contamination=0.05, random_state=42)
df_train_resultado['Anomaly_IF'] = iso_forest.fit_predict(X_scaled)
```

### Parámetro `contamination`

```
contamination=0.05 → se asume que ~5% del dataset son anomalías
```

Este parámetro es un **hiperparámetro de negocio**, no técnico: debe calibrarse según la capacidad de RRHH para revisar casos individualmente.

### Salida

| Etiqueta | Significado |
|----------|-------------|
| **1** | Normal |
| **−1** | Anomalía detectada |

---

## Paso 11.2 — LOF (Local Outlier Factor)

### ¿Cómo funciona?

LOF compara la **densidad local** de cada punto con la de sus vecinos. Un punto con densidad mucho menor que sus vecinos recibe un LOF score alto → es un outlier **local**.

```python
lof_model = LocalOutlierFactor(n_neighbors=20, contamination=0.05)
df_train_resultado['Anomaly_LOF'] = lof_model.fit_predict(X_scaled)
lof_scores = -lof_model.negative_outlier_factor_
```

### Diferencia clave con Isolation Forest

| Aspecto | Isolation Forest | LOF |
|---------|-----------------|-----|
| Perspectiva | Outliers **globales** (extremos en toda la distribución) | Outliers **locales** (inusuales dentro de su vecindad) |
| Ejemplo | Un desarrollador con valores extremos en todo el espacio | Un desarrollador normal globalmente pero atípico entre sus pares más cercanos |

### Interpretación del LOF Score

```
LOF Score = 1   → densidad similar a sus vecinos (normal)
LOF Score >> 1  → densidad mucho menor que vecinos (outlier local)
```

---

## Paso 11.2B — Cruce DBSCAN vs IF+LOF

Se verifica cuántos puntos de ruido DBSCAN coinciden con las anomalías IF+LOF:

| Intersección | Interpretación |
|-------------|----------------|
| `Ruido DBSCAN ∩ IF` | Confirmación por dos métodos distintos |
| `Ruido DBSCAN ∩ LOF` | Confirmación por dos perspectivas distintas |
| `Ruido DBSCAN ∩ IF ∩ LOF` | **Máxima confianza** — tres métodos coinciden |

```python
solapamiento_3 = (mask_dbscan_ruido & mask_if_anomalia & mask_lof_anomalia).sum()
```

---

## Paso 11.3 — Análisis Detallado de Anomalías LOF

Se analizan las variables que más se desvían de la media para entender **por qué** cada desarrollador es anómalo:

### Grupos de anomalías típicas

| Grupo | Patrón típico | Implicación |
|-------|-------------|-------------|
| Bajo stress + pocas horas | Combinación inusual en el dataset | Posible sub-reporte o outlier de datos |
| Alto stress sin burnout alto | Resiliencia atípica | Perfil de interés para RRHH |
| Extremos en productividad | Muchos bugs O muchos commits con patrón anómalo | Revisar carga y calidad |

---

## Paso 11.4 — Panel de Visualización

El panel de 4 gráficas consolidado muestra:

| Gráfica | Contenido |
|---------|-----------|
| **Scatter PCA** | Normal vs solo-IF vs solo-LOF vs Consenso IF+LOF |
| **LOF Score por cluster** | Boxplots del score anómalo por cada cluster K-Means |
| **Variables clave** | Barras comparativas: Normal / Anomalía LOF / Consenso |
| **Anomalías por cluster** | Cuántos de cada método hay en cada cluster |

---

## Clasificación de Casos por Prioridad

| Categoría | Criterio | Acción recomendada |
|-----------|---------|-------------------|
| **Máxima prioridad** | Consenso IF+LOF | Revisión 1-a-1 inmediata |
| **Alta prioridad** | Ruido DBSCAN + consenso IF+LOF | Entrevista individual urgente |
| **Revisión secundaria** | Solo IF | Análisis en segunda instancia |
| **Vigilancia** | Solo LOF | Atípico local — monitoreo cercano |

---

## Diferencia entre Métodos: ¿Cuándo Usar Cada Uno?

### Isolation Forest
✅ Usar cuando:
- Se necesita rapidez en datasets grandes
- El interés es en outliers que se desvían del patrón global
- Se quiere una lista ordenada por score de anomalía (usando `decision_function`)

### LOF
✅ Usar cuando:
- Los clusters tienen densidades muy distintas entre sí
- Interesa detectar anomalías **relativas al contexto** del desarrollador
- Se sospecha que hay subestructuras locales dentro de los clusters

### Consenso IF+LOF
✅ Usar siempre como validación cruzada:
- Los casos detectados por ambos son los más confiables
- Reduce falsos positivos de cualquiera de los dos métodos individuales

---

## Limitación: `contamination` como Hiperparámetro Subjetivo

```
contamination=0.05 → asume que 5% del dataset son anomalías
```

En el contexto de burnout laboral, este porcentaje es una **hipótesis**, no un dato empírico. Alternativa más robusta:

```python
# Usar score continuo en lugar de umbral binario
iso_forest_scores = iso_forest.decision_function(X_scaled)
# Ordenar por score y revisar manualmente el punto de corte
```

---

← [Reducción de Dimensionalidad](06_Dimensionalidad) | [Conclusiones →](08_Conclusiones)
