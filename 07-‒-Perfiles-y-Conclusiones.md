# 07 — Perfiles Identificados, Reflexión y Conclusiones

## Los perfiles descubiertos

Con `k=2` como óptimo, el modelo identifica dos perfiles diferenciados en el espacio de 11 variables de comportamiento laboral.

---

### 🔴 Perfil Sobrecargado — Alto Riesgo de Burnout

| Variable | Valor típico | Interpretación |
|---|---|---|
| `daily_work_hours` | Alto ≈ 10–11 h/día | Jornada extendida de forma sistemática |
| `screen_time` | Alto ≈ 10–11 h/día | Confirmado por la alta correlación con daily_work_hours |
| `stress_level` | Alto ≈ 70–80 / 100 | Estrés crónico elevado |
| `bugs_per_day` | Alto | Alta carga operativa de resolución de errores |
| `meetings_per_day` | Alto | Fragmentación del tiempo de trabajo concentrado |
| `sleep_hours` | Bajo ≈ 5–6 h/noche | Descanso insuficiente — deterioro del bienestar |
| `exercise_hours` | Bajo | Hábitos saludables deteriorados |
| `caffeine_intake` | Alto | Compensación del cansancio con estimulantes |

**Validación:** Este cluster concentra la mayoría de los registros con `burnout_level = 'High'` en el dataset. El modelo capturó el patrón real sin haber visto la etiqueta durante el entrenamiento.

**Acción recomendada para RR.HH.:**
- Revisión inmediata de la distribución de carga laboral
- Análisis de reuniones innecesarias o que pueden delegarse
- Programa de descanso activo (horarios protegidos, política de desconexión)
- Seguimiento mensual del nivel de estrés declarado

---

### 🟢 Perfil Equilibrado — Bajo Riesgo de Burnout

| Variable | Valor típico | Interpretación |
|---|---|---|
| `daily_work_hours` | Moderado-bajo ≈ 6–7 h/día | Jornada sostenible |
| `stress_level` | Bajo ≈ 30–40 / 100 | Estrés manejable |
| `sleep_hours` | Alto ≈ 7–8 h/noche | Descanso adecuado |
| `exercise_hours` | Alto | Hábitos saludables activos |
| `commits_per_day` | Moderado-alto | Alta productividad técnica sin sobrecarga |
| `meetings_per_day` | Bajo | Tiempo de trabajo concentrado y menos interrumpido |

**Validación:** Este cluster concentra la mayoría de registros con `burnout_level = 'Low'`.

**Acción recomendada para RR.HH.:**
- Mantener y proteger las condiciones actuales
- Usar como referencia para definir políticas de bienestar organizacional
- Identificar qué factores estructurales (tipo de proyecto, autonomía, horario) explican las diferencias con el Perfil Sobrecargado

---

### 🟡 Si k=3: Perfil Intermedio

Si el ranking combinado de métricas selecciona k=3, emerge un tercer perfil:

- Carga de trabajo media-alta
- Estrés moderado
- Mejor gestión del descanso que el Perfil Sobrecargado
- Posiblemente desarrolladores con mayor resiliencia, mejores condiciones de equipo, o en fases menos intensas de proyectos

**Etiqueta sugerida:** *"Riesgo Moderado — Señales tempranas, monitoreo preventivo recomendado"*

---

## Reflexión: ¿Qué diferencias clave surgieron entre los modelos?

### K-Means vs DBSCAN

| Dimensión | K-Means | DBSCAN |
|---|---|---|
| ¿Qué encontró? | 2 clusters con perfiles interpretables | 1 cluster denso + ~5 % de ruido |
| Utilidad principal | Segmentar toda la población en grupos accionables | Detectar los ~350 desarrolladores con perfiles atípicos |
| Limitación principal | Silhouette bajo (~0.14) — solapamiento entre grupos | Solo 1 cluster — densidad uniforme en 11D |
| Recomendación de uso | Intervenciones grupales (talleres, políticas por perfil) | Intervenciones individuales urgentes (entrevistas 1:1) |
| ¿Sensible a outliers? | Sí — los outliers distorsionan los centroides | No — los aísla como ruido sin afectar el modelo |

**Conclusión:** Son complementarios. K-Means define la estrategia grupal; DBSCAN identifica los casos de atención inmediata.

### PCA vs t-SNE

| Dimensión | PCA | t-SNE |
|---|---|---|
| Varianza capturada (2D) | ~34.5 % | No maximiza varianza |
| ¿Ejes interpretables? | Sí — PC1 = Intensidad Laboral, PC2 = Carga Operativa | No — los ejes no tienen significado |
| Fidelidad al clustering 11D | Menor — más puntos cambian de cluster | Mayor — preserva mejor la vecindad local |
| Velocidad | Muy rápido | ~1–2 minutos |
| Uso recomendado | Análisis técnico: ¿qué variables importan? | Visualización: ¿los clusters son reales y separables? |

**Conclusión:** PCA explica; t-SNE muestra. Usarlas juntas da la imagen completa.

### Isolation Forest vs LOF

| Dimensión | Isolation Forest | LOF |
|---|---|---|
| Detecta | Anomalías globales | Anomalías locales relativas al entorno |
| Velocidad | Más rápido | Más lento |
| Qué ve que el otro no | Extremos globales | Puntos inusuales en su vecindario aunque sean "normales" globalmente |
| Juntos (consenso) | Mayor confianza — menor tasa de falsos positivos | |

---

## Conclusiones finales del análisis

### 1. K-Means — la segmentación más útil

K-Means con k=2 produce la segmentación más interpretable y accionable del dataset. El Silhouette bajo (~0.14) es esperado y no invalida los resultados — es consecuencia directa de que las 11 variables son estadísticamente independientes entre sí. Los dos clusters tienen perfiles claramente diferenciados en las variables más importantes (`stress_level`, `daily_work_hours`, `sleep_hours`).

### 2. DBSCAN — densidad uniforme en 11D

DBSCAN confirma que el dataset no tiene "clusters naturales por densidad" — todos los puntos están igualmente distribuidos en el espacio. Esto no es un problema: refuerza que K-Means es la herramienta correcta para segmentar y que DBSCAN cumple un rol distinto (detección de outliers).

### 3. PCA — baja varianza, alta información

El 34.5 % de varianza en 2 componentes es bajo pero informativo. Confirma que las variables son independientes (dato ya detectado en el EDA) y que la proyección 2D es solo una vista parcial. Los loadings son valiosos: PC1 como "eje de intensidad laboral" es el descriptor más útil del perfil de burnout.

### 4. Anomalías — el perfil más urgente

El ~2.5 % de consenso IF+LOF (~175 desarrolladores) representa los casos que más urgentemente necesitan atención individualizada. Su perfil contraintuitivo (bajo estrés declarado + muchas horas) sugiere sub-reporte o condiciones laborales muy particulares que requieren conversación directa.

### Recomendaciones de negocio

| Acción | Basada en | Grupo objetivo |
|---|---|---|
| Monitoreo preventivo continuo | K-Means | Cluster con mayor `stress_level` promedio |
| Revisión de distribución de carga | K-Means + LOF | Cluster con mayor `daily_work_hours` |
| Entrevista 1:1 urgente con RR.HH. | Consenso IF+LOF | ~175 developers marcados por ambos métodos |
| Investigar posible sub-reporte | LOF solo | Anomalías con bajo estrés pero muchas horas |
| Replicar condiciones del Perfil Equilibrado | K-Means | Definir política de bienestar basada en datos |

---

### La lección clave del aprendizaje no supervisado

> *«Ningún modelo cuenta la historia completa por sí solo. K-Means segmenta. DBSCAN detecta densidad y outliers. PCA explica qué variables importan. t-SNE permite ver los grupos visualmente. IF y LOF identifican los casos que merecen atención urgente. El analista es quien conecta todos estos fragmentos con criterio de negocio y propone acciones concretas.»*

El verdadero valor del aprendizaje no supervisado no es el cluster en sí — son las **hipótesis de intervención** que genera: ¿a quién llamar primero?, ¿qué política implementar por grupo?, ¿qué hábitos promover? Esas preguntas no las responde el modelo; las responde el equipo humano armado con los resultados del modelo.

---

→ Anterior: [06 — Anomalías](06-anomalias.md)  
→ Siguiente: [08 — Limitaciones y Mejoras](08-limitaciones-y-mejoras.md)
