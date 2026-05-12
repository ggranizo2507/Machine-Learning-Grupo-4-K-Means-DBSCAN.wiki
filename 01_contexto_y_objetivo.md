# 01 · Contexto y Objetivo

## El Problema

El burnout en desarrolladores de software es una crisis silenciosa en la industria tecnológica. Las organizaciones habitualmente lo detectan tarde — cuando el empleado ya ha presentado renuncia o experimenta consecuencias de salud graves.

La pregunta que guía este proyecto es:

> **"¿Podemos descubrir perfiles de burnout de desarrolladores sin decirle al modelo quién tiene burnout alto, medio o bajo?"**

## Enfoque: Causas, no Etiquetas

La mayoría de los modelos de predicción de burnout toman el camino supervisado: aprenden de etiquetas históricas (`burnout_level = High`) para predecir casos futuros. Este enfoque tiene dos limitaciones prácticas:

1. Las etiquetas de burnout frecuentemente no están disponibles en tiempo real.
2. Los modelos supervisados aprenden *a reconocer* el burnout, no *a entender sus causas*.

Este proyecto adopta un enfoque diferente: **aprendizaje no supervisado sobre las causas**, no sobre la etiqueta resultante.

### Variables de causa (entran al modelo)

Las variables que describen comportamiento y hábitos observables:
- Horas de trabajo diarias
- Calidad del sueño
- Carga operativa (bugs, reuniones)
- Hábitos de recuperación (ejercicio, cafeína)

### Variables de resultado (solo para validación)

- `burnout_level`: usado únicamente al final para verificar si los clusters descubiertos coinciden con el diagnóstico real.
- `stress_level`: excluido porque es una codificación numérica determinista de `burnout_level` (predice el nivel con 99.99% de precisión mediante tres umbrales simples).

## Objetivo Formal

Aplicar cuatro familias de modelos no supervisados para:

1. **Segmentar** desarrolladores en perfiles latentes de riesgo (K-Means)
2. **Detectar** estructura por densidad e identificar outliers (DBSCAN)
3. **Visualizar** la estructura en dimensión reducida (PCA + t-SNE)
4. **Señalar** individuos estadísticamente atípicos para intervención urgente (Isolation Forest + LOF)

## Implicación Práctica

Si los clusters formados a partir de causas de comportamiento coinciden con los niveles reales de burnout, una organización podría **detectar riesgo de burnout de forma anticipada** usando solo variables observables en tiempo real — sin esperar a que el empleado declare un nivel de burnout.

---

← [Inicio](Home) | [Dataset →](02_estructura_del_dataset)
