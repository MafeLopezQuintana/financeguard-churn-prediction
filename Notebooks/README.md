# 🏦 Predicción de Fuga de Clientes — FinanceGuard

Proyecto Integrador · Módulo 4 · Data Science · Henry
**Autora:** Ma. Fernanda López Quintana

## 📌 Contexto del proyecto

FinanceGuard es un banco digital que atraviesa una tasa de churn (abandono de clientes) del **20.4%** anual. El objetivo de este proyecto es desarrollar un sistema de Machine Learning que prediga qué clientes tienen mayor probabilidad de abandonar el banco, permitiendo al equipo de retención actuar de forma anticipada y **reducir el churn del 20.4% al 15%**.

## 🎯 Objetivo de negocio

Identificar clientes en riesgo de fuga con la anticipación suficiente para que el equipo de retención pueda intervenir, optimizando el balance entre el costo de contactar clientes y el costo de perder clientes que sí iban a irse.

## 📂 Estructura del proyecto

El proyecto está organizado en 4 notebooks:

| Notebook | Contenido |
|---|---|
| `1_EDA_Regresion_Logistica.ipynb` | Análisis exploratorio de datos y modelo baseline de Regresión Logística |
| `2_Gradient_Boosting.ipynb` | Modelos de ensamble (XGBoost, LightGBM, CatBoost) y optimización |
| `3_Unsupervised_Learning.ipynb` | Clustering (K-Means, DBSCAN) y reducción de dimensionalidad (PCA) |
| `4_Extra_credit.ipynb` | Optimización del umbral de decisión con matriz de costos de negocio |

## 📊 Dataset

- **Fuente:** `Churn_Modelling.csv`
- **Registros:** 10,000 clientes
- **Columnas:** 14
- **Target:** `Exited` (1 = hizo churn, 0 = cliente activo)
- **Distribución:** 79.6% activos / 20.4% churn

## 🔍 Principales hallazgos (EDA)

- **Edad**: variable con mayor correlación individual con el churn (0.29)
- **Geografía**: Alemania presenta 32.4% de churn, el doble que Francia (16.2%) y España (16.7%)
- **Actividad del cliente**: los inactivos casi duplican la tasa de churn de los activos (26.9% vs 14.3%)
- **Número de productos**: relación no lineal — 2 productos = menor churn (7.6%), 3-4 productos = churn extremo

## 🤖 Modelado

- **Baseline:** Regresión Logística (ROC-AUC 0.77, recall churn 19% con umbral por defecto 0.5)
- **Modelo final:** Stacking Ensemble (AUC ~0.775)
- **Clustering:** K-Means (K óptimo = 3, silhouette 0.133) y DBSCAN (grupo outlier de 66 clientes con ~84.8% de churn)

## 💰 Optimización del umbral de decisión (Extra Credit)

Se optimizó el umbral de clasificación en base a una matriz de costos de negocio, en vez de usar el umbral por defecto (0.5) o maximizar accuracy.

| Métrica | Valor |
|---|---|
| Umbral óptimo | **0.23** |
| Recall | 76.2% |
| Precisión | 52.3% |
| % Clientes contactados | 29.65% |
| Costo total | $208,150 |

Este umbral permite detectar a la gran mayoría de los clientes que realmente van a abandonar el banco (recall 76.2% vs 19% del baseline), priorizando el costo de negocio de perder un cliente por sobre el costo de contactar clientes que no se iban a ir.

## 🛠️ Tecnologías utilizadas

- **Python:** pandas, numpy, scikit-learn (Pipeline, ColumnTransformer, GridSearchCV, StratifiedKFold)
- **Modelos de ensamble:** XGBoost, LightGBM, CatBoost
- **Estadística:** statsmodels
- **No supervisado:** KMeans, DBSCAN, PCA, t-SNE
- **Visualización:** matplotlib, seaborn

## 📄 Documentación adicional

- Presentación final de defensa (`.pptx`)
- Guía técnica de defensa
- Reporte ejecutivo / resumen para CEO

---

*Proyecto desarrollado como parte del Módulo 4 (Machine Learning) de la carrera de Data Science en Henry.*
