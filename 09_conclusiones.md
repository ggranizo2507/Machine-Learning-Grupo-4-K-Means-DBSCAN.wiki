# 09 · Conclusiones y Limitaciones

## Conclusiones Principales

### 1. El objetivo fue cumplido

Sin usar `burnout_level` ni `stress_level`, K-Means identificó dos perfiles con diferencias estadísticamente significativas en su distribución de burnout real (p < 0.05 en test Chi², tanto en train como en validación). El modelo descubrió estructura a partir de **causas de comportamiento**, no de la etiqueta.

### 2. k=2 es el número óptimo de clusters

Tres de cuatro métricas lo respaldan (Silhouette, Codo, Calinski-Harabasz). k=3 fragmenta arbitrariamente uno de los dos grupos naturales sin agregar valor real — la diferencia de Davies-Bouldin entre k=2 y k=3 es menor al umbral de significancia práctica.

### 3. El feature engineering fue la decisión más impactante

El espacio de 5 variables compuestas sin doble conteo produjo métricas de clustering entre **+41% y +106%** superiores al espacio con redundancia. Un buen diseño del espacio de features vale más que la elección del algoritmo.

### 4. Los modelos son complementarios, no competidores

| Modelo | Pregunta que responde | Aplicación |
|--------|----------------------|------------|
| **K-Means** | ¿A qué perfil pertenece este desarrollador? | Políticas grupales diferenciadas |
| **DBSCAN** | ¿Quién no encaja en ningún patrón de densidad? | Alertas de perfiles atípicos colectivos |
| **IF + LOF** | ¿Quién es inusual en múltiples dimensiones? | Lista de prioridad para revisiones individuales urgentes |
| **PCA** | ¿Qué variables concentran más información? | Reducir encuestas a las variables más discriminativas |

### 5. La naturaleza sintética impone un límite interpretativo

Los resultados demuestran el principio metodológico, pero no deben generalizarse directamente a entornos reales sin validación con datos auténticos de desarrolladores.

## Limitaciones del Proyecto

### ⚠️ Limitación 1 — Dataset sintético

**Evidencia:** Skewness máximo 0.06 · 0 outliers IQR · NaN exactamente al 2% por columna

**Consecuencia:** Clusters con fronteras difusas, Silhouette bajo, DBSCAN sin estructura de densidad

**Cómo abordarla:** Validar el modelo con datos reales. Aplicar bootstrapping para estimar variabilidad de asignaciones.

---

### ⚠️ Limitación 2 — Correlación estructural en las features compuestas

**Evidencia:** `sleep_hours` aparece en `ratio_trabajo_descanso` e `indice_recuperacion`, generando r ≈ 0.46–0.53 entre ellas

**Consecuencia:** Sesgo leve en el peso del "eje sueño" en el espacio de clustering

**Cómo abordarla:** Aplicar PCA como preprocesamiento previo al clustering para eliminar esta correlación estructural antes de calcular distancias euclidianas.

---

### ⚠️ Limitación 3 — k=2 puede subestimar la granularidad real

**Evidencia:** `burnout_level` tiene tres categorías (Low/Medium/High). k=2 colapsa "Medium" con uno de los extremos.

**Consecuencia:** El perfil intermedio no está capturado como cluster propio

**Cómo abordarla:** Con datos reales y mayor variabilidad, k=3 podría emerger como óptimo. Explorar **Gaussian Mixture Models (GMM)**, que producen probabilidades de pertenencia en lugar de asignaciones duras, más apropiadas para perfiles intermedios.

---

### ⚠️ Limitación 4 — DBSCAN no segmenta en este espacio

**Evidencia:** 1 solo cluster independientemente del eps explorado

**Consecuencia:** DBSCAN no puede usarse como segmentador de perfiles en este dataset

**Cómo abordarla:** Aplicar PCA reteniendo 4–5 componentes (~75–80% de varianza) y ejecutar DBSCAN en ese espacio reducido donde las distancias son más discriminativas.

---

### ⚠️ Limitación 5 — Ausencia de variables contextuales

**Variables no disponibles:** Tipo de empresa · Lenguaje de programación · Modelo de trabajo (remoto/presencial) · Tamaño del equipo · Dominio del proyecto

**Consecuencia:** Los perfiles no capturan factores organizacionales que son determinantes en el burnout real

**Cómo abordarla:** En un diseño de estudio real, incorporar estas variables como features adicionales o como factores de estratificación para analizar si los perfiles difieren según el contexto organizacional.

## Síntesis Final

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   El aprendizaje no supervisado NO necesita etiquetas para      │
│   encontrar estructura real en los datos.                       │
│                                                                 │
│   Con solo 5 variables de comportamiento y hábitos, el modelo  │
│   reprodujo la separación de burnout que existe en la realidad. │
│                                                                 │
│   Implicación práctica directa:                                 │
│   Una organización podría detectar perfiles de riesgo de        │
│   burnout ANTES de que el burnout sea declarado, con variables  │
│   observables en tiempo real (horas, reuniones, calidad del    │
│   sueño, hábitos de ejercicio).                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Mejoras Propuestas

| Mejora | Impacto esperado | Complejidad |
|--------|-----------------|-------------|
| Validar con datos reales de 3–5 organizaciones | Alta — generalización del modelo | Alta |
| PCA previo al clustering para eliminar correlaciones estructurales | Media — mejora de Silhouette | Baja |
| GMM en lugar de K-Means para probabilidades de pertenencia | Media — captura perfil "Medium" | Media |
| DBSCAN en espacio PCA (4–5 componentes) | Media — segmentación no esférica | Baja |
| Incorporar variables contextuales (tipo empresa, tamaño equipo) | Alta — perfiles más ricos | Media |

---

← [Detección de Anomalías](08_deteccion_anomalias) | [Inicio →](Home)
