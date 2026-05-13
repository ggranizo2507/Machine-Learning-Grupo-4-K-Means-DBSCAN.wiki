# 🚨 09 · Detección de Anomalías: Isolation Forest y LOF

> [← 08 Reducción Dimensional](./08_Reduccion_Dimensional) · [🏠 Home](./Home) · [10 Conclusiones →](./10_Conclusiones)

---

## ¿Por qué detectar anomalías?

Los clusters de K-Means y DBSCAN agrupan **perfiles típicos**. Las anomalías son desarrolladores cuyo perfil es estadísticamente inusual: no encajan bien en ningún patrón esperado. Identificarlos tiene valor directo para RRHH y gestión del equipo.

---

## Estrategia: combinar dos métodos y buscar consenso

El notebook usa dos algoritmos con perspectivas metodológicas distintas:

| Método | Perspectiva | Fortaleza |
|---|---|---|
| **Isolation Forest (IF)** | Outliers globales — fáciles de aislar en el espacio completo | Escala bien, rápido en datasets grandes, robusto |
| **LOF (Local Outlier Factor)** | Outliers locales — inusuales respecto a su vecindario | Detecta anomalías contextuales aunque no sean extremas globalmente |

**Lógica de consenso:**
- Si un punto es marcado por **ambos métodos** → mayor confianza de que es una anomalía real
- Si solo uno lo marca → caso borde que requiere revisión contextual
- Parámetro `contamination=0.05` → se asume ~5% de anomalías en el dataset

---

## Paso 11.1 — Isolation Forest

### ¿Cómo funciona?

Isolation Forest construye árboles de decisión aleatorios. Los puntos que se **aislan en pocas divisiones** son anómalos: son los más fáciles de separar del resto porque tienen valores extremos en alguna variable.

Un desarrollador normal necesita muchas divisiones para quedar aislado (está rodeado de puntos similares). Un desarrollador atípico queda aislado rápidamente (pocos puntos se parecen a él en el espacio de features).

```python
iso_forest = IsolationForest(contamination=0.05, random_state=42)
df_train_resultado['Anomaly_IF'] = iso_forest.fit_predict(X_scaled)

# Etiquetas: 1 = normal, -1 = anomalía
```

### Resultado esperado

```
Anomalías detectadas: ~280 (5.0% del train)
Normales            : ~5,320 (95.0% del train)
```

---

## Paso 11.2 — LOF (Local Outlier Factor)

### ¿Cómo funciona?

LOF compara la **densidad local** de cada punto con la de sus vecinos. Un punto con densidad mucho menor que sus vecinos recibe un LOF score alto → es un outlier local.

A diferencia de IF, LOF detecta anomalías **relativas al contexto**: un punto puede ser normal globalmente pero anómalo dentro de su vecindad inmediata.

```python
lof_model = LocalOutlierFactor(n_neighbors=20, contamination=0.05)
df_train_resultado['Anomaly_LOF'] = lof_model.fit_predict(X_scaled)
lof_scores = -lof_model.negative_outlier_factor_

# lof_scores > 1: anomalía; mayor score = más anómalo
```

### Parámetros

| Parámetro | Valor | Significado |
|---|---|---|
| `n_neighbors` | 20 | Número de vecinos para estimar densidad local |
| `contamination` | 0.05 | Proporción esperada de anomalías |

---

## Consenso IF + LOF

```python
Consenso = (Anomaly_IF == -1) AND (Anomaly_LOF == -1)

n_if     = ~280  (5.0%)  → outliers globales
n_lof    = ~280  (5.0%)  → outliers locales
n_ambos  = ~70–140 (1–2%) → consenso — mayor confianza
```

### Interpretación por categoría

| Categoría | Descripción | Acción recomendada |
|---|---|---|
| **Normal** (~90%) | Dentro del comportamiento esperado de su cluster | Intervención grupal por perfil K-Means |
| **Solo IF** (~2-3%) | Outlier global pero no local en su vecindad | Revisar en contexto de equipo |
| **Solo LOF** (~2-3%) | Inusual respecto a sus vecinos pero no extremo globalmente | Revisar con líder técnico directo |
| **Consenso IF+LOF** (~1-2%) | Anómalo desde ambas perspectivas — **máxima confianza** | **Intervención individual urgente** |

---

## Paso 11.2B — Cruce DBSCAN ruido vs IF/LOF

El notebook verifica cuántos de los puntos marcados como **ruido por DBSCAN** coinciden con las anomalías de IF y LOF:

```
Ruido DBSCAN total       : N  (N%)
Ruido DBSCAN ∩ IF        : X  (X% del ruido)
Ruido DBSCAN ∩ LOF       : Y  (Y% del ruido)
Ruido DBSCAN ∩ IF ∩ LOF  : Z  (Z% del ruido) ← triple consenso
```

**Interpretación:**
- Alta coincidencia (>50%) → los tres métodos convergen en los mismos desarrolladores atípicos
- Baja coincidencia → DBSCAN detecta outliers de densidad global; IF/LOF detectan outliers estadísticos. Ambas perspectivas son válidas y complementarias.

---

## Paso 11.3 — Análisis LOF: perfil de las anomalías

El análisis compara el perfil promedio de tres grupos:

| Grupo | `ratio_trabajo` | `carga_op.` | `indice_recup.` | `caffeine` |
|---|---|---|---|---|
| **Normal** | moderado | moderada | moderado | moderado |
| **Anomalía LOF** | extremo en alguna dim. | — | — | — |
| **Consenso IF+LOF** | muy extremo en alguna dim. | — | — | — |

El análisis de desviación relativa identifica **qué variables empujan más a cada desarrollador** fuera del comportamiento esperado:

```python
desviaciones = ((anom_means - norm_means) / norm_means * 100).sort_values(key=abs)
# Variable con mayor % desviación → causa principal de la anomalía
```

---

## Paso 11.4 — Panel visual completo

El panel de 4 gráficas permite un diagnóstico completo:

| Gráfica | Contenido |
|---|---|
| **Scatter PCA** | Normales (verde) vs Solo IF (naranja) vs Solo LOF (azul) vs Consenso (rojo X) |
| **LOF Score por cluster** | Boxplot de scores — ¿en qué cluster se concentran más anomalías? |
| **Variables clave: comparativa** | Barras por variable para cada grupo (normal, anomalía LOF, consenso) |
| **Anomalías por cluster** | Barras agrupadas: IF vs LOF vs Consenso por cluster K-Means |

---

## Resumen del Paso 11

| Componente | Resultado |
|---|---|
| **IF anomalías** | ~5% del train — outliers globales |
| **LOF anomalías** | ~5% del train — outliers locales |
| **Consenso IF+LOF** | ~1-2% — intervención prioritaria individual |
| **Cruce con DBSCAN** | Verifica convergencia entre métodos |
| **Valor de negocio** | Complementa la segmentación K-Means con detección individual |

---

> [← 08 Reducción Dimensional](./08_Reduccion_Dimensional) · [🏠 Home](./Home) · [10 Conclusiones →](./10_Conclusiones)
