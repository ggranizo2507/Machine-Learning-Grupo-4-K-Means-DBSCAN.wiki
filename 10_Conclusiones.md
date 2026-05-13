# ✅ 10 · Conclusiones y Recomendaciones

> [← 09 Detección de Anomalías](./09_Deteccion_Anomalias) · [🏠 Home](./Home)

---

## Recorrido completo del análisis

| Etapa | Técnica | Objetivo |
|---|---|---|
| Pasos 3–5 | EDA + Preprocesamiento | Entender datos, eliminar leakage, imputar NaN, escalar |
| Paso 6 | Selección de k | Elegir número de clusters óptimo (rango 2–12, 4 métricas) |
| Pasos 7–8 | K-Means final | Segmentar perfiles, interpretar centroides, validar con Chi² |
| Paso 9 | DBSCAN | Clustering por densidad + detección de ruido/outliers |
| Paso 10 | PCA + t-SNE | Visualizar estructura en 2D, analizar loadings, comparar fidelidad |
| Paso 11 | IF + LOF | Detectar anomalías individuales, construir consenso |
| Pasos 12–15 | Resumen + Conclusiones | Panel visual comparativo + interpretación de negocio |

---

## Tabla comparativa de modelos

| Dimensión | K-Means | DBSCAN | Isolation Forest | LOF |
|---|---|---|---|---|
| **Tipo** | Partitivo | Densidad | Detección anomalías | Detección anomalías |
| **Parámetros clave** | k=2 (ranking 4 métricas) | eps (K-Distance Graph), min_s=n_dims | contamination=0.05 | n_neighbors=20, contamination=0.05 |
| **Clusters / grupos** | 2 perfiles interpretables | 1 bloque denso uniforme | N/A | N/A |
| **Puntos de ruido/anomalías** | 0 | ~5% del train | ~5% del train | ~5% del train |
| **Silhouette train** | ~0.25 | N/A | N/A | N/A |
| **Generalización val** | Δ Silhouette < 0.05 ✅ | N/A | N/A | N/A |
| **Fortaleza principal** | Perfiles con límites claros | Outliers globales de densidad | Escalable, robusto | Anomalías contextuales |
| **Limitación principal** | Asume clusters esféricos | Alta dim. homogeneiza distancias | No distingue anomalías locales | Costoso en n grande |
| **Uso recomendado** | Políticas grupales de bienestar | Confirmar outliers globales | Revisión prioritaria rápida | Revisión contextual por equipo |

> ⚠️ **Sobre el resultado de DBSCAN (1 cluster):** No es un fallo. Es información diagnóstica: en el espacio de 4 dimensiones con distribución sintética uniforme no existen zonas de baja densidad que delimiten grupos naturales. DBSCAN confirma que los 2 perfiles de K-Means son **fronteras métricas válidas, no densidades separadas**.

---

## Los tres perfiles identificados

### 🔴 Perfil 1 — Desarrollador Sobrecargado (Alto Riesgo)

| Variable | Valor característico | Señal de riesgo |
|---|---|---|
| `ratio_trabajo_descanso` | Alto | Trabaja muchas horas en relación al tiempo de sueño |
| `carga_operativa` | Alta | Acumula bugs y reuniones diariamente |
| `indice_recuperacion` | Bajo | Duerme poco y hace poco o ningún ejercicio |
| `caffeine_intake` | Alto | Compensa la falta de energía con cafeína |

**Descripción narrativa:** Trabaja más de 10-11 horas diarias, asiste a más de 5 reuniones, produce más bugs que el promedio, duerme menos de 6 horas y apenas hace ejercicio. La cafeína es su principal mecanismo de compensación energética. La validación con `burnout_level` confirma que este cluster concentra la mayoría de los casos **High burnout**.

---

### 🟢 Perfil 2 — Desarrollador Equilibrado (Bajo Riesgo)

| Variable | Valor característico | Factor protector |
|---|---|---|
| `ratio_trabajo_descanso` | Bajo | Jornadas razonables con buen descanso nocturno |
| `carga_operativa` | Baja | Pocos bugs y reuniones moderadas |
| `indice_recuperacion` | Alto | Combina sueño adecuado con actividad física regular |
| `caffeine_intake` | Bajo-moderado | Sin necesidad de compensación energética artificial |

**Descripción narrativa:** Trabaja en torno a 6-8 horas, mantiene menos de 3-4 reuniones diarias, produce menos bugs, duerme más de 7 horas y hace ejercicio regularmente. Su índice de recuperación actúa como escudo protector. La validación confirma que este cluster concentra los casos **Low y Medium burnout**.

---

### 🚨 Perfil 3 — Desarrollador Atípico (Caso Urgente Individual)

Detectado por Isolation Forest y LOF. No es un cluster K-Means sino una categoría de excepción: el ~5% del dataset cuyos perfiles no encajan en ninguno de los dos patrones esperados. Combinaciones extremas o inusuales de variables que los sitúan fuera de la distribución normal en su vecindad o en el espacio global.

**El subconjunto de mayor confianza:** consenso IF+LOF (~1-2%) — puntos marcados por ambos métodos desde perspectivas metodológicas distintas.

---

## Diferencias clave entre modelos

### K-Means vs DBSCAN

K-Means encontró 2 clusters interpretables. DBSCAN encontró 1 solo bloque denso. Este contraste no invalida K-Means — **lo explica**: los 2 perfiles son particiones métricas válidas que K-Means impone correctamente, no densidades naturalmente separadas. En datasets con distribución uniforme sintética, K-Means es el modelo de segmentación apropiado.

### Isolation Forest vs LOF

- IF detecta outliers **globales**: puntos fáciles de aislar en el espacio completo por tener valores extremos en alguna dimensión.
- LOF detecta outliers **locales**: inusuales en relación a sus vecinos inmediatos, aunque no sean extremos a escala global.

El **consenso IF+LOF** combina ambas perspectivas: un perfil marcado por los dos métodos es un outlier robusto independiente del ángulo de análisis.

### PCA vs t-SNE

PCA captura ~35% de varianza en 2D (bajo, pero esperado) y sus ejes son interpretables en términos de negocio. t-SNE ofrece mayor fidelidad a la estructura local del clustering pero sus ejes no tienen interpretación directa. Son complementarios: PCA para analizar y comunicar, t-SNE para explorar y visualizar.

---

## Limitaciones del análisis

### 1. Origen sintético del dataset

Las distribuciones uniformes, cero outliers IQR y NaN en patrón MCAR son señales inequívocas de datos artificiales. En datos reales de campo, los clusters serán menos nítidos, el k óptimo puede cambiar y el ajuste de parámetros requerirá revisión.

**Cómo abordarlo:** replicar el análisis con datos de encuestas internas, registros de Jira/Git o calendarios de reuniones.

### 2. Correlación moderada estructural en el FE

`ratio_trabajo_descanso` e `indice_recuperacion` comparten `sleep_hours` como componente, introduciendo r ≈ 0.47. No es eliminable por diseño sin cambiar las fórmulas.

**Cómo abordarlo:** aplicar PCA sobre el espacio de features antes del clustering para comprimir esa redundancia en componentes ortogonales.

### 3. DBSCAN no segmenta en este espacio

La maldición de la dimensionalidad y la distribución uniforme impiden que DBSCAN encuentre múltiples clusters.

**Cómo abordarlo:** PCA previo reteniendo ≥75% de varianza, luego DBSCAN en el espacio reducido.

### 4. k=2 puede sub-representar la realidad

El dataset original tiene 3 niveles de burnout. k=3 no pasó el ranking porque fragmentaba grupos artificialmente en datos sintéticos.

**Cómo abordarlo:** con datos reales de campo, revisar si k=3 produce un "perfil intermedio" con identidad de negocio clara (señales tempranas antes del colapso).

### 5. Análisis transversal (snapshot estático)

El burnout es un proceso acumulativo. Un análisis de un solo momento no detecta la trayectoria temporal.

**Cómo abordarlo:** implementar el modelo como pipeline de monitoreo periódico (semanal/mensual). Un desarrollador que migra del Cluster Equilibrado al Sobrecargado en dos períodos consecutivos es una señal de alerta temprana más fiable que una foto estática.

---

## Recomendaciones de negocio

### Para el Cluster 🔴 Alto Riesgo

- Auditoría de carga de reuniones — reducir reuniones no esenciales
- Política de desconexión digital fuera del horario laboral
- Revisión de gestión de bugs — ¿hay factores organizacionales que incrementan los errores?
- Acceso a recursos de bienestar: asesoramiento, ejercicio, higiene del sueño

### Para el Cluster 🟢 Bajo Riesgo

- Documentar y replicar las prácticas de trabajo que caracterizan a este grupo
- Programas de mentoría para desarrolladores del cluster de alto riesgo

### Para los desarrolladores del consenso IF+LOF

- Revisión individual prioritaria por RRHH
- Entrevistas 1:1 para entender el contexto específico de cada caso atípico
- No extrapolar conclusiones grupales a perfiles individuales extremos

---

## Hallazgo principal

> K-Means con k=2 identifica dos perfiles estructuralmente distintos en la forma en que los desarrolladores experimentan su carga de trabajo, **sin haber utilizado `burnout_level` ni `stress_level` en ninguna etapa del entrenamiento**. La validación posterior con `burnout_level` como referencia externa confirma diferencias estadísticamente significativas entre clusters (test Chi², p < 0.05 en train y val). La diferencia entre Silhouette train y val es inferior a 0.05: los perfiles son reproducibles en datos no vistos y no son artefactos del conjunto de entrenamiento.

---

> [← 09 Detección de Anomalías](./09_Deteccion_Anomalias) · [🏠 Home](./Home)
