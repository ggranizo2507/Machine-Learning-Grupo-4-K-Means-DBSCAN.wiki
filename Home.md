# 🏠 Wiki — Clasificación de Perfiles de Burnout en Desarrolladores

> Documentación técnica completa del notebook `KMeans_DBSCAN_anomalias_Grupo_4.ipynb`
> **Grupo 4 · Universidad UEES · Aprendizaje No Supervisado**

---

## 🎯 Pregunta central del proyecto

> **"Queremos descubrir perfiles de burnout de desarrolladores sin decirle al modelo quién tiene burnout alto, medio o bajo."**

El análisis demuestra que es posible identificar perfiles latentes de riesgo usando exclusivamente variables de comportamiento y hábitos laborales —sin revelar al algoritmo la etiqueta `burnout_level`— y que los grupos descubiertos son estadísticamente coherentes con esa etiqueta cuando se usa como referencia externa de validación.

---

## 🗺️ Mapa de navegación

| # | Página | Contenido principal |
|---|---|---|
| 01 | [📊 Dataset](./01_Dataset.md) | Fuente, 12 variables, estadísticas descriptivas, diagnóstico sintético |
| 02 | [🚫 Selección de variables y Leakage](./02_Seleccion_Variables_Leakage.md) | Por qué se excluyen `burnout_level` y `stress_level`, experimento comparativo |
| 03 | [⚙️ Feature Engineering](./03_Feature_Engineering.md) | 3 features compuestas, espacio final de 4 variables, verificación anti-leakage |
| 04 | [🧹 Preprocesamiento](./04_Preprocesamiento.md) | Split 80/20, imputación por mediana, diagnóstico automático de scaler |
| 05 | [📐 K-Means: selección de k](./05_KMeans_Seleccion_k.md) | 4 métricas, método del codo, ranking combinado, decisión k=2 |
| 06 | [🔵 K-Means: perfiles y validación](./06_KMeans_Perfiles.md) | Heatmap de centroides, etiquetado, test Chi², interpretabilidad avanzada |
| 07 | [🌑 DBSCAN](./07_DBSCAN.md) | K-Distance Graph, maldición de la dimensionalidad, outliers |
| 08 | [📉 Reducción dimensional](./08_Reduccion_Dimensional.md) | PCA (loadings, varianza), t-SNE (vecindad local), comparativa |
| 09 | [🚨 Detección de anomalías](./09_Deteccion_Anomalias.md) | Isolation Forest, LOF, consenso IF+LOF, cruce con DBSCAN |
| 10 | [✅ Conclusiones](./10_Conclusiones.md) | Perfiles narrativos, tabla comparativa de modelos, limitaciones, recomendaciones |

---

## 🔑 Conceptos clave del proyecto

### 1. ¿Por qué aprendizaje NO supervisado?

El clustering no supervisado permite descubrir **estructura oculta en los datos** sin usar etiquetas previas. En este caso, los clusters revelan perfiles de comportamiento que se correlacionan con el burnout, pero que emergen de las *causas* observables —horas, hábitos, carga— no de la etiqueta resultado.

```
❌ Supervisado:     aprende a predecir burnout_level dado X  →  requiere etiqueta en entrenamiento
✅ No supervisado:  descubre grupos en X, luego verifica si coinciden con burnout_level
```

### 2. La distinción fundamental: causa vs. etiqueta

La variable `burnout_level` se excluye del entrenamiento por tres razones:

1. **Evitar trampa metodológica:** el modelo re-descubriría la etiqueta, no patrones latentes
2. **Simular producción real:** en campo, la etiqueta puede no estar disponible
3. **Descubrir causas, no síntomas:** el clustering debe revelar estructura en el comportamiento

### 3. Data leakage — el error más crítico evitado

`stress_level` no es una variable independiente: es una codificación determinista de `burnout_level`. Una regla de tres condiciones la predice con **99.99% de precisión**:

```
stress < 35   → Low     | stress ∈ [35.02, 69.97] → Medium | stress ≥ 70 → High
```

Incluirla equivaldría a incluir `burnout_level` codificado como número continuo. El notebook demuestra este hallazgo con código reproducible en el Paso 4.

### 4. El espacio final del modelo

Después del análisis de leakage, redundancias y feature engineering, el clustering opera con **4 variables limpias**:

| Variable | Fórmula | Qué captura |
|---|---|---|
| `caffeine_intake` | (original) | Compensación energética |
| `ratio_trabajo_descanso` | `daily_work_hours / sleep_hours` | Desequilibrio vida-trabajo |
| `carga_operativa` | `bugs_per_day + meetings_per_day` | Presión técnica + social combinada |
| `indice_recuperacion` | `sleep_hours + exercise_hours` | Capacidad de recuperación física |

---

## 📊 Resumen de resultados

| Modelo | Resultado principal | Uso recomendado |
|---|---|---|
| **K-Means (k=2)** | 2 perfiles: Alto Riesgo y Bajo Riesgo | Políticas grupales de bienestar |
| **DBSCAN** | 1 bloque denso + ~5% outliers | Confirmar outliers globales |
| **Isolation Forest** | ~5% anomalías globales | Revisión prioritaria rápida |
| **LOF** | ~5% anomalías locales | Revisión contextual por equipo |
| **Consenso IF+LOF** | ~1-2% — máxima confianza | Intervención individual urgente |

---

## ⚡ Inicio rápido

### Dependencias

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn scipy missingno
```

### Ejecución

```python
# En Google Colab — ajustar ruta antes de ejecutar
FILE_PATH = '/content/drive/My Drive/ruta/developer_burnout_dataset.csv'

# Ejecutar pasos en orden: 1 → 2 → 3 → ... → 15
# Cada paso depende del anterior — no saltar celdas
```

> El notebook incluye verificaciones de dependencias explícitas. Si se ejecuta fuera de orden, aparecerá un `AssertionError` o `RuntimeError` con instrucción de qué paso falta.

---

## 📐 Arquitectura del pipeline

```
          ┌─────────────────────────────────────────────────────────┐
          │                   RAW DATA (7,000 × 12)                 │
          └──────────────────────────┬──────────────────────────────┘
                                     │
                              PASO 3: EDA
                    (Correlaciones, diagnóstico, distribuciones)
                                     │
                       PASO 4: SELECCIÓN + FEATURE ENG.
                    (Excluir leakage · Construir features)
                                     │
                              [4 variables limpias]
                                     │
                          PASO 5: PREPROCESAMIENTO
                        (Split 80/20 · Imputar · Escalar)
                                     │
               ┌─────────────────────┴──────────────────────┐
               │                                            │
        PASOS 6–8                                      PASO 9
         K-MEANS                                       DBSCAN
        (k=2, 2 perfiles)                   (1 bloque + ~5% ruido)
               │                                            │
               └──────────────┬─────────────────────────────┘
                               │
                        PASO 10: REDUCCIÓN
                        (PCA + t-SNE + fidelidad)
                               │
                        PASO 11: ANOMALÍAS
                        (IF + LOF + consenso)
                               │
                    PASOS 12–15: CONCLUSIONES
              (Panel visual · Perfiles · Recomendaciones)
```

---

*Navegar por las páginas de la Wiki usando los enlaces de la tabla de contenidos.*
*Cada página incluye flechas de navegación al inicio y al final.*
