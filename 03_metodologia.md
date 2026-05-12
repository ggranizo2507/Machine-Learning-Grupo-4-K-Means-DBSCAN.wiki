# 03 · Metodología

## Pipeline Completo

```
┌─────────────────────────────────────────────────────────┐
│  DATOS CRUDOS (7,000 registros × 12 variables)          │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  PASO 3: EDA                                            │
│  • Distribuciones, NaN, correlaciones Pearson/Spearman  │
│  • Diagnóstico de naturaleza sintética                  │
│  • Poder discriminatorio visual por variable            │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  PASO 4: SELECCIÓN DE VARIABLES + FEATURE ENGINEERING   │
│  • Exclusión de 6 variables (TARGET, leakage, ruido)    │
│  • Construcción de 3 features compuestas                │
│  • Verificación anti-leakage (R² < 0.75)                │
│  • Verificación de doble conteo                         │
│  • Espacio final: 5 variables                           │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  PASO 5: PREPROCESAMIENTO CON SPLIT HONESTO             │
│  • Split: 80% train / 20% val (sin estratificar)        │
│  • Imputación mediana (fit solo en train)               │
│  • Diagnóstico automático de scaler                     │
│  • Escalado adaptativo (StandardScaler en este dataset) │
└──────────────────────┬──────────────────────────────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
     ┌─────────┐  ┌─────────┐  ┌─────────────────┐
     │  K-MEANS │  │ DBSCAN  │  │  IF + LOF       │
     │  Paso 6-8│  │ Paso 9  │  │  Paso 11        │
     └────┬────┘  └────┬────┘  └────────┬────────┘
          │            │                │
          └────────────┴────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  PASO 10: REDUCCIÓN DE DIMENSIONALIDAD                  │
│  • PCA: varianza, loadings, scatter 2D                  │
│  • t-SNE: vecindad local, comparativa con PCA           │
└──────────────────────┬──────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────┐
│  PASOS 12-14: CONCLUSIONES Y REFLEXIÓN                  │
│  • Resumen comparativo de todos los modelos             │
│  • Validación con burnout_level (test Chi²)             │
│  • Limitaciones y mejoras propuestas                    │
└─────────────────────────────────────────────────────────┘
```

## Principios Metodológicos Aplicados

### 1. Exclusión estricta del TARGET

`burnout_level` y `stress_level` fueron excluidas **antes** de cualquier operación sobre los datos. El objetivo es descubrir estructura en las causas, no redescubrir la etiqueta.

> La regla de tres umbrales `stress_level → burnout_level` alcanza 99.99% de precisión. Incluir esta variable equivaldría a entrenar el modelo con la respuesta correcta.

### 2. Split honesto en clustering

Aunque K-Means no tiene variable objetivo, el preprocesador (imputador + escalador) se ajustó exclusivamente con los datos de entrenamiento. Esto garantiza que:
- Las medianas de imputación no están contaminadas por datos de validación
- La comparación train/val al final es metodológicamente honesta

### 3. Diagnóstico automático del scaler

Antes de escalar, el notebook evalúa automáticamente:
- Porcentaje de outliers IQR en train
- Skewness de cada variable

**Decisión:** `RobustScaler` si hay outliers o asimetría severa; `StandardScaler` si la distribución es uniforme. En este dataset sintético sin outliers: `StandardScaler`.

### 4. Cuatro métricas para selección de k

En lugar de confiar en una sola métrica, se evaluaron cuatro y se construyó un ranking combinado:

| Métrica | Mejor valor | Qué mide |
|---------|------------|---------|
| Inercia (Codo) | Punto de quiebre | Compactación intra-cluster |
| Silhouette | Máximo | Cohesión vs separación |
| Davies-Bouldin | Mínimo | Similitud entre clusters |
| Calinski-Harabasz | Máximo | Ratio varianza inter/intra |

### 5. Validación posterior con el TARGET

Una vez entrenado el modelo, `burnout_level` se usa **únicamente** como referencia de validación externa:
- Tablas de distribución por cluster
- Test Chi² para significancia estadística

Esto no es entrenamiento supervisado — es verificación posterior de coherencia.

## Herramientas

| Librería | Versión | Uso principal |
|----------|---------|--------------|
| pandas | ≥ 2.0 | Manipulación de datos |
| numpy | ≥ 1.24 | Operaciones numéricas |
| scikit-learn | ≥ 1.4 | Todos los modelos ML |
| matplotlib / seaborn | ≥ 3.7 / 0.12 | Visualizaciones |
| plotly | ≥ 5.0 | Gráficos interactivos |
| missingno | ≥ 0.5 | Visualización de NaN |
| scipy | ≥ 1.11 | Test de normalidad |

## Entorno de Ejecución

El notebook fue desarrollado y probado en **Google Colab**, que proporciona:
- Python 3.10+
- GPU/TPU disponibles (no requerida para este proyecto)
- Integración directa con Google Drive para carga de datos

---

← [Dataset](02_estructura_del_dataset) | [Feature Engineering →](04_feature_engineering)
