# 05 — Reducción Dimensional: PCA y t-SNE

## El problema de visualizar en 11 dimensiones

Los clusters K-Means se calculan en el espacio original de 11 variables. Esto garantiza que el modelo use toda la información disponible, pero hace **imposible la visualización directa** — los humanos solo podemos percibir 2 o 3 dimensiones.

La reducción dimensional comprime las 11 variables en 2 dimensiones para poder graficar los clusters. El desafío es hacerlo perdiendo la menor cantidad de información posible.

Se usan dos técnicas con enfoques distintos y complementarios:

| Técnica | Tipo | Qué preserva | ¿Ejes interpretables? |
|---|---|---|---|
| **PCA** | Lineal | Varianza global del dataset | ✅ Sí — cada eje es combinación de variables originales |
| **t-SNE** | No lineal | Vecindad local entre puntos | ❌ No — los ejes no tienen significado directo |

---

## PCA — Análisis de Componentes Principales

### Cómo funciona

PCA encuentra combinaciones lineales de las variables originales (componentes principales) ordenadas de mayor a menor varianza capturada. PC1 captura la máxima varianza posible, PC2 la máxima varianza restante perpendicular a PC1, y así sucesivamente.

### Resultados en este dataset

```
PC1 captura: ~22 % de varianza
PC2 captura: ~12 % de varianza
Total 2D:    ~34.5 % de varianza
Información perdida: ~65.5 %
```

**¿Por qué tan poco?** Porque las 11 variables del dataset tienen **correlaciones bajas** entre sí (la mayoría r < 0.3). Cuando las variables son independientes, ninguna combinación lineal pequeña puede capturar mucha varianza — la información está distribuida de forma casi uniforme entre las 11 dimensiones.

Para capturar el 80 % de varianza se necesitarían **6–7 componentes principales**.

> Esto **no es un error**. Es información: el dataset no tiene redundancias grandes (excepto `daily_work_hours` ↔ `screen_time`) y cada variable aporta algo distinto.

### Interpretación de los ejes en lenguaje de negocio

Los **loadings** son los pesos de cada variable en cada componente. Un loading alto (en valor absoluto) significa que esa variable "mueve" ese eje.

#### PC1 — Eje de "Intensidad Laboral" (~22 % varianza)

Variables dominantes: `daily_work_hours`, `screen_time`, `stress_level` (loadings positivos altos)

| Posición en PC1 | Perfil del desarrollador |
|---|---|
| **PC1 alto (derecha del gráfico)** | Muchas horas de trabajo, mucho tiempo de pantalla, alto estrés → candidato a burnout severo |
| **PC1 bajo (izquierda del gráfico)** | Pocas horas, bajo estrés, equilibrio trabajo-vida → bajo riesgo |

#### PC2 — Eje de "Carga Operativa" (~12 % varianza)

Variables dominantes: `bugs_per_day`, `meetings_per_day` (loadings positivos altos)

| Posición en PC2 | Perfil del desarrollador |
|---|---|
| **PC2 alto (arriba del gráfico)** | Muchos bugs + muchas reuniones. Carga cualitativa intensa aunque las horas sean moderadas |
| **PC2 bajo (abajo del gráfico)** | Pocos bugs, pocas reuniones. Trabajo más autónomo y concentrado |

### Análisis de fidelidad dimensional

Una forma de medir cuánta información se pierde al proyectar en 2D es **re-clusterizar K-Means en el espacio PCA** y comparar con el clustering original en 11D:

```python
# Re-clusterizar en espacio 2D de PCA
km_pca = KMeans(n_clusters=K_OPTIMO, random_state=42)
labels_pca = km_pca.fit_predict(X_pca)

# Contar puntos que cambiaron de cluster (con alineación de etiquetas)
n_cambios = (labels_pca_alineados != cluster_labels_km).sum()
pct_cambios = n_cambios / len(cluster_labels_km) * 100
```

Los puntos que cambian de cluster son los **puntos fronterizos**: su asignación dependía de dimensiones que PCA no captura en 2D. Este porcentaje cuantifica exactamente cuánta información se pierde.

---

## t-SNE — t-Distributed Stochastic Neighbor Embedding

### Cómo funciona

t-SNE no maximiza la varianza como PCA. En cambio, **minimiza la diferencia** entre distribuciones de similitud entre pares de puntos en alta dimensión vs en 2D. Preserva la vecindad local: puntos cercanos en 11D quedan cercanos en 2D.

### Diferencias clave con PCA

| Aspecto | PCA | t-SNE |
|---|---|---|
| Optimiza | Varianza global | Vecindad local |
| Ejes | Interpretables (loadings) | Sin interpretación directa |
| Velocidad | Muy rápido (segundos) | Lento (~1–2 min con 7.000 registros) |
| Reproducibilidad | Determinista | Necesita `random_state` |
| Uso ideal | Análisis técnico de variables | Visualización de estructura de clusters |

### Parámetros usados

| Parámetro | Valor | Efecto |
|---|---|---|
| `perplexity` | 30 | Balance entre estructura local y global (rango típico: 5–50) |
| `learning_rate` | 200 | Velocidad de convergencia del algoritmo |
| `random_state` | 42 | Garantiza reproducibilidad |

> **Importante:** Los ejes de t-SNE no representan ninguna variable real. Las posiciones absolutas no tienen significado — solo importa la proximidad relativa entre puntos.

---

## Comparativa PCA vs t-SNE

Se realiza la misma comparación de fidelidad para t-SNE y se presenta en una tabla consolidada:

| Técnica | Varianza capturada | Puntos que cambian de cluster | Recomendación |
|---|---|---|---|
| PCA | ~34.5 % | Más alto | Análisis técnico — ¿qué variables importan? |
| t-SNE | No aplica | Menos | Visualización — ¿los clusters son separables? |

**t-SNE muestra mayor fidelidad al clustering 11D** porque preserva la vecindad local, que es exactamente lo que K-Means usa para asignar puntos a clusters.

### Cuándo usar cada uno

- **Usa PCA** cuando necesitas entender qué variables explican la variación, hacer interpretaciones de negocio sobre los ejes, o explicar el modelo a audiencias técnicas
- **Usa t-SNE** cuando necesitas mostrar visualmente que los clusters son reales y tienen separación, o presentar resultados a audiencias no técnicas que necesitan "verlo"

---

→ Anterior: [04 — DBSCAN](04-dbscan.md)  
→ Siguiente: [06 — Anomalías](06-anomalias.md)
