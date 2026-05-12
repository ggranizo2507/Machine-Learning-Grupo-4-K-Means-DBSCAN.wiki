# 08 · Detección de Anomalías

## Estrategia: Consenso entre Dos Métodos

Los clusters K-Means y DBSCAN agrupan perfiles típicos. Las **anomalías** son desarrolladores cuyo perfil es estadísticamente inusual: no encajan bien en ningún patrón esperado.

La estrategia adoptada usa **dos métodos complementarios** y analiza su consenso:

| Método | Enfoque | Detecta mejor |
|--------|---------|--------------|
| **Isolation Forest** | Árboles de aislamiento aleatorios | Outliers **globales** — valores extremos en el espacio completo |
| **LOF** | Densidad local vs vecinos | Outliers **locales** — inusuales dentro de su vecindad |

> Si un punto es marcado por **ambos métodos** → mayor confianza de que es anomalía real.

Ambos configurados con `contamination = 0.05` (se asume ~5% de anomalías).

## Isolation Forest

Construye árboles de decisión aleatorios. Los puntos que se **aislan en pocas divisiones** son anómalos — son los más fáciles de separar del resto porque tienen valores extremos en alguna variable.

| Resultado | Valor |
|-----------|-------|
| Anomalías detectadas | ~5% del train |
| Normales | ~95% del train |

## LOF — Local Outlier Factor

Compara la **densidad local** de cada punto con la de sus vecinos. Un punto con densidad mucho menor que sus vecinos recibe un LOF score alto → es un outlier local.

A diferencia de Isolation Forest, LOF detecta anomalías **relativas al contexto**: un punto puede ser normal globalmente pero anómalo dentro de su vecindad.

| Parámetro | Valor | Justificación |
|-----------|-------|--------------|
| `n_neighbors` | 20 | Balance entre sensibilidad local y robustez |
| `contamination` | 0.05 | Consistente con Isolation Forest |

## Tres Categorías de Desarrolladores Atípicos

```
🟡 Solo IF  →  Anómalo a nivel global, normal en su vecindad local
               (caso borde global — revisar con menor prioridad)

🔵 Solo LOF →  Normal a nivel global, inusual dentro de su grupo
               (perfil contextualmente raro — análisis de entorno)

🔴 IF + LOF →  Anómalo desde AMBAS perspectivas
               (máxima confianza — INTERVENCIÓN PRIORITARIA)
```

## Resultados del Consenso

| Categoría | Porcentaje aproximado | Prioridad de intervención |
|-----------|----------------------|--------------------------|
| Solo IF | ~2.5% | Baja-Media |
| Solo LOF | ~2.5% | Media |
| **Consenso IF+LOF** | **~2.5%** | **Alta — Urgente** |

## Interpretación de Negocio

Los desarrolladores del consenso IF+LOF representan **casos que no encajan en ningún patrón conocido** desde múltiples perspectivas. Pueden presentar combinaciones inusuales como:

- Alto estrés sin muchas horas de trabajo → posible presión invisible no capturada por las variables disponibles
- Alta productividad junto con indicadores de agotamiento → perfil de "high performer en riesgo"
- Bajo consumo de cafeína con muy bajo índice de recuperación → patrón desconectado de lo esperado

> Estos son los casos más interesantes para Recursos Humanos: su atipicidad puede revelar situaciones que las variables actuales no capturan completamente.

## Cruce con Ruido DBSCAN

Los puntos de ruido DBSCAN (−1) deberían coincidir parcialmente con las anomalías de IF y LOF, ya que ambos capturan "lo que no encaja". El cruce en el Paso 9.2B del notebook cuantifica este solapamiento:

- Si >50% del ruido DBSCAN coincide con consenso IF+LOF → los tres métodos señalan los mismos desarrolladores
- Si el solapamiento es bajo → cada método detecta anomalías desde perspectivas genuinamente distintas (ambas válidas)

---

← [Reducción de Dimensionalidad](07_reduccion_dimensionalidad) | [Conclusiones →](09_conclusiones)
