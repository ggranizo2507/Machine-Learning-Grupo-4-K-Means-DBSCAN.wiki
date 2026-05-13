# 📐 05 · K-Means: Selección del k óptimo

> [← 04 Preprocesamiento](./04_Preprocesamiento) · [🏠 Home](./Home) · [06 K-Means Perfiles →](./06_KMeans_Perfiles)

---

## ¿Qué es K-Means?

K-Means es un algoritmo de clustering **partitivo**: divide el espacio de datos en k grupos asignando cada punto al centroide más cercano (distancia euclidiana) y luego recalcula los centroides de cada grupo. Repite este proceso hasta convergencia.

**Limitaciones conocidas:**
- Necesita `k` definido de antemano
- Asume clusters de forma esférica y tamaño similar
- Sensible a la inicialización (mitigado con `k-means++` y múltiples inicializaciones `n_init`)
- No detecta ruido ni outliers — todos los puntos quedan asignados a algún cluster

**Por qué K-Means es el modelo adecuado para este problema:** una vez determinado k, produce perfiles interpretables con centroides en escala original que pueden comunicarse a equipos de negocio sin formación técnica.

---

## Paso 6A — Evaluación rango k = 2 a 12

El notebook evalúa todos los valores de k entre 2 y 12 con cuatro métricas:

| Métrica | Dirección óptima | Qué mide |
|---|---|---|
| **Inercia (Método del Codo)** | Punto de quiebre | Suma de distancias² de cada punto a su centroide. Mide compacidad interna. Siempre baja al subir k — por eso se busca el codo, no el mínimo. |
| **Silhouette Score** | Máximo [−1, +1] | Cohesión interna vs separación entre clusters. +1 = clusters perfectamente separados. 0 = solapados. Negativo = mal asignados. |
| **Davies-Bouldin Index** | Mínimo [0, ∞) | Similitud promedio entre cada cluster y el más parecido. Menor = clusters más distintos entre sí. |
| **Calinski-Harabasz Score** | Máximo [0, ∞) | Ratio varianza inter-cluster / varianza intra-cluster. Mayor = mejor separación relativa a compacidad interna. |

---

## Paso 6B — Detección automática del codo

```python
# Segunda derivada de la inercia → punto de máximo cambio de curvatura
diffs2 = np.diff(np.diff(inercias))
codo_k = ks[np.argmax(np.abs(diffs2)) + 2]
```

El índice se desplaza +2 para compensar la reducción de longitud del array por el doble `diff`.

---

## Paso 6B.1 — Ranking combinado

Las tres métricas de calidad (Silhouette, Davies-Bouldin, Calinski-Harabasz) se normalizan al rango [0,1] y se combinan en un score único:

```python
# Normalización con MinMaxScaler
# Silhouette y Calinski: mayor es mejor → invertir para que menor score = mejor ranking
# Davies-Bouldin: menor es mejor → usar directo

Sil_norm = 1 - MinMaxScaler(Silhouette)
DB_norm  = MinMaxScaler(Davies_Bouldin)
CH_norm  = 1 - MinMaxScaler(Calinski)

Score_Combinado = (Sil_norm + DB_norm + CH_norm) / 3
```

El k con **menor Score_Combinado** es el candidato óptimo por ranking.

---

## Paso 6C — Selección automática de k

El notebook implementa un mecanismo de votación con ajuste de Davies-Bouldin:

```python
# Votación inicial
votos = Counter([k_sil, k_db, k_ch])

# Ajuste Davies-Bouldin
# Si la diferencia entre el DB en k=2 y el DB mínimo es < 0.05,
# Davies-Bouldin no tiene ventaja práctica real → se excluye del voto
UMBRAL_DB = 0.05
if abs(db_k2 - db_min) < UMBRAL_DB:
    votos_ajustados = Counter([k_sil, k_ch])   # sin DB
else:
    votos_ajustados = votos

# Selección final
if votos_ajustados.most_common(1)[0][1] >= 2:
    K_OPTIMO = votos_ajustados.most_common(1)[0][0]
else:
    K_OPTIMO = int(df_met.loc[df_met['Score_Combinado'].idxmin(), 'k'])
```

---

## Resultado: k = 2 óptimo

### Comparativa k=2 vs k=3

El notebook incluye una comparativa explícita para confirmar que k=3 no agrega valor real:

| Métrica | k=2 | k=3 | Δ (k=3 − k=2) | Interpretación |
|---|---|---|---|---|
| Silhouette | mayor | menor | negativo | k=3 separa peor los clusters |
| Davies-Bouldin | menor | mayor | positivo | k=3 produce clusters más similares entre sí |
| Calinski-H | mayor | menor | negativo | k=3 pierde separación relativa |

Las **tres métricas empeoran simultáneamente** al pasar de k=2 a k=3.

### ¿Por qué k=3 no funciona en este dataset?

k=3 fragmenta uno de los dos grupos naturales en mitades arbitrarias. Con distribución uniforme sintética, no hay un tercer grupo densamente diferenciado en el espacio de comportamiento. En datos reales de campo, k=3 podría estar justificado si el "perfil medio" tiene identidad de negocio clara (señales tempranas de burnout antes del colapso).

### Interpretación de negocio del k=2

Con las variables de comportamiento y hábitos (sin leakage), los desarrolladores se separan en dos perfiles reales:

```
🔴 Perfil Sobrecargado — Alto Riesgo:
   alta carga operativa · bajo índice de recuperación
   alto ratio trabajo/descanso · alta compensación con cafeína

🟢 Perfil Equilibrado — Bajo Riesgo:
   carga moderada · buenos hábitos de descanso y ejercicio
   ratio trabajo/descanso saludable · cafeína moderada
```

---

## Parámetros finales del modelo K-Means

```python
kmeans_final = KMeans(
    n_clusters  = K_OPTIMO,    # k=2
    init        = 'k-means++', # inicialización inteligente (no aleatoria pura)
    n_init      = 20,          # 20 inicializaciones aleatorias → mejor convergencia
    max_iter    = 500,         # máximo de iteraciones por inicialización
    random_state = 42          # reproducibilidad
)
```

---

## Tabla completa de métricas (rango k=2..12)

Los valores exactos dependen del espacio de features definido en el Paso 4B y pueden variar entre ejecuciones. La tabla se imprime en la salida del Paso 6A. La estructura esperada es:

```
  k |      Inercia |  Silhouette |   Davies-B |      Calinski
─────────────────────────────────────────────────────────────
  2 |   X,XXX.XX  |     0.XXX  |      X.XX  |     X,XXX.X
  3 |   X,XXX.XX  |     0.XXX  |      X.XX  |     X,XXX.X
  4 |   X,XXX.XX  |     0.XXX  |      X.XX  |     X,XXX.X
  ...
 12 |   X,XXX.XX  |     0.XXX  |      X.XX  |     X,XXX.X

→ k=2 domina en Silhouette y Calinski-H
→ Davies-Bouldin confirma k=2 o la diferencia con k óptimo es < 0.05
```

---

> [← 04 Preprocesamiento](./04_Preprocesamiento) · [🏠 Home](./Home) · [06 K-Means Perfiles →](./06_KMeans_Perfiles)
