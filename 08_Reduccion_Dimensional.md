# 📉 08 · Reducción Dimensional: PCA y t-SNE

> [← 07 DBSCAN](./07_DBSCAN) · [🏠 Home](./Home) · [09 Detección de Anomalías →](./09_Deteccion_Anomalias)

---

## Comparativa conceptual

| Técnica | Tipo | Preserva | Ejes interpretables | Velocidad |
|---|---|---|---|---|
| **PCA** | Lineal | Varianza global | ✅ Sí (loadings) | Rápida |
| **t-SNE** | No lineal | Vecindad local | ❌ No | Lenta (n grande) |

**Cuándo usar cada una:**
- **PCA** → para analizar qué variables explican la variación y comunicar con loadings
- **t-SNE** → para visualizar la estructura local de los clusters y explorar agrupamientos
- **Ambas** → son complementarias, no excluyentes

---

## Paso 10.1 — PCA a 2 componentes

```python
pca   = PCA(n_components=2, random_state=42)
X_pca = pca.fit_transform(X_scaled)   # calculado solo sobre train
```

### Varianza capturada

```
PC1 varianza     : ~23%
PC2 varianza     : ~12%
Total capturado  : ~35%
Información perdida: ~65%

Varianza acumulada:
  PC1: ~23%
  PC2: ~35%  ← elegido
  PC3: ~55%
  PC4: 100%
  Para 80%: se necesitan 3–4 componentes
```

### ¿Por qué solo ~35% de varianza en 2 dimensiones?

Esto **no es un error** del modelo. Ocurre porque las 4 variables del espacio final tienen **correlaciones bajas entre pares** (r < 0.70 en todos los pares, verificado en Paso 4C). Cada variable aporta información genuinamente distinta que PCA no puede comprimir sin pérdida real.

> Las visualizaciones 2D de PCA deben interpretarse como una **proyección parcial** — muestran la tendencia dominante pero no representan el 65% restante de la estructura real de los clusters.

---

## Paso 10.3 — Loadings: contribución de cada variable

Los loadings cuantifican cuánto contribuye cada variable original a cada componente principal.

```
Variable                    PC1          PC2      Domina
caffeine_intake           +X.XXXX (*)  +X.XXXX    PC1
ratio_trabajo_descanso    +X.XXXX (*)  -X.XXXX    PC1
carga_operativa           +X.XXXX (*)  +X.XXXX    PC1
indice_recuperacion       -X.XXXX      +X.XXXX (*) PC2

(*) = loading dominante (|loading| > 0.4)
```

### Interpretación de los ejes en lenguaje de negocio

**PC1 — "Eje de Intensidad Laboral / Desequilibrio"**

| Extremo PC1 alto (derecha) | Extremo PC1 bajo (izquierda) |
|---|---|
| Alto `ratio_trabajo_descanso` | Bajo `ratio_trabajo_descanso` |
| Alta `carga_operativa` | Baja `carga_operativa` |
| Alto `caffeine` | Bajo `caffeine` |
| → **Candidato a burnout severo** | → **Bajo riesgo** |

**PC2 — "Eje de Recuperación vs Presión"**

| Extremo PC2 alto (arriba) | Extremo PC2 bajo (abajo) |
|---|---|
| Alto `indice_recuperacion` | Bajo `indice_recuperacion` |
| → **Buenas estrategias de recuperación** | → **Sin amortiguadores contra el estrés** |

> ⚠️ Los valores exactos de loadings dependen de la ejecución concreta. Siempre validar contra la tabla del Paso 10.3 antes de comunicar conclusiones.

---

## Paso 10.5 y 10.6 — Registros que cambian de cluster tras PCA

Al re-clusterizar K-Means en el espacio 2D de PCA (solo 35% varianza), algunos puntos quedan asignados a un cluster diferente al del espacio original (4D, 100% varianza).

```python
# Alineación de etiquetas para contar cambios reales
# (K-Means puede asignar 'Cluster 0' y 'Cluster 1' en orden arbitrario)
from itertools import permutations
best_match = max((cluster_labels_km == perm_labels).sum()
                 for perm in permutations(range(K_OPTIMO)))
```

**Lectura del resultado:**
- Los puntos que cambian de cluster en PCA **se concentran en las fronteras entre clusters** — son los puntos ambiguos cuya asignación correcta depende de información dimensional que PCA no captura en 2D
- Un porcentaje alto de cambios (> 5%) indica que la pérdida de varianza de PCA es relevante para el clustering

---

## Paso 10.7 y 10.8 — t-SNE a 2 dimensiones

```python
tsne_model = TSNE(n_components=2, perplexity=30,
                  learning_rate=200, random_state=42)
X_tsne = tsne_model.fit_transform(X_scaled)
```

### Parámetros y su efecto

| Parámetro | Valor | Efecto |
|---|---|---|
| `perplexity` | 30 | Balance entre estructura local y global. Rango típico: 5–50. Valores altos → más estructura global. |
| `learning_rate` | 200 | Velocidad de convergencia del algoritmo |
| `random_state` | 42 | Reproducibilidad |

> Los ejes de t-SNE **no tienen interpretación directa**. No son combinaciones de variables originales. Solo sirven para visualización.

---

## Paso 10.10 — Comparativa PCA vs t-SNE (resumen)

| Dimensión | PCA | t-SNE |
|---|---|---|
| **Tipo** | Lineal | No lineal |
| **Preserva** | Varianza global | Vecindad local |
| **Varianza capturada** | ~35% en 2D | N/A |
| **Ejes interpretables** | ✅ Sí (loadings) | ❌ No |
| **Registros que cambian al re-clusterizar** | N% | M% |
| **Velocidad** | Rápida | Lenta (proporcional a n²) |
| **Uso principal** | Análisis, reducción, comunicación | Visualización exploratoria |

**Fidelidad al clustering original:**
- Si t-SNE tiene menos cambios que PCA → t-SNE preserva mejor la vecindad local que K-Means usó para crear los clusters
- Si PCA tiene menos cambios → la estructura de los clusters es suficientemente lineal para capturarla con PCA

Cualquiera de los dos resultados es válido — ambas técnicas son complementarias.

---

> [← 07 DBSCAN](./07_DBSCAN) · [🏠 Home](./Home) · [09 Detección de Anomalías →](./09_Deteccion_Anomalias)
