# Flu Shot Learning: Predict H1N1 and Seasonal Flu Vaccines

Este repositorio contiene el trabajo realizado para la competencia [Flu Shot Learning](https://www.drivendata.org/competitions/66/flu-shot-learning/page/211/) organizada por DrivenData.  
El objetivo es **predecir la probabilidad de que una persona se vacune contra la gripe H1N1 y la gripe estacional**, utilizando datos de la Encuesta Nacional sobre la Gripe H1N1 de 2009 en EE. UU.

---

## 📌 Descripción del problema
- **Clasificación multietiqueta**:
  - `h1n1_vaccine`: recibió la vacuna contra la gripe H1N1 (0 = No, 1 = Sí).  
  - `seasonal_vaccine`: recibió la vacuna contra la gripe estacional (0 = No, 1 = Sí).  
- Cada fila representa un encuestado con 35 variables predictoras (demográficas, conductuales, opiniones y condiciones médicas).  
- El archivo de envío debe contener **probabilidades** (no etiquetas binarias) para cada vacuna.

---

## 🛠️ Metodología
1. **Exploración de datos (EDA)**  
   - Proporciones de vacunación:  
     - ~20% recibió la vacuna H1N1.  
     - ~50% recibió la vacuna estacional.  
   - **Moderado desbalance de clases** en H1N1.  
   - Correlación entre objetivos: coeficiente Phi ≈ 0.37 → relación positiva moderada.

2. **Preprocesamiento**  
   - Selección de variables numéricas (21 columnas).  
   - Imputación de valores faltantes con la **mediana**.  
   - Escalado con **StandardScaler** (Z-score).  
   - Uso de **ColumnTransformer** y **Pipeline** para reproducibilidad.

3. **Modelado**  
   - Modelo base: **Regresión Logística** con regularización L2.  
   - Implementación con `MultiOutputClassifier` de scikit-learn.  
   - División en entrenamiento y validación con `train_test_split`.

4. **Evaluación**  
   - Métrica: **ROC AUC** promedio entre ambas etiquetas.  
   - Se utilizó `roc_auc_score` con `average="macro"`.

---

## 📊 Métricas encontradas
- **Distribución de clases**:  
  - H1N1: 21% vacunados, 79% no vacunados.  
  - Estacional: 46% vacunados, 54% no vacunados.  
- **Correlación entre objetivos**: Phi ≈ 0.37.  
- **Modelo base (Logistic Regression)**:  
  - AUC ROC ≈ 0.75 para H1N1.  
  - AUC ROC ≈ 0.82 para estacional.  
  - Promedio ≈ **0.785** (benchmark inicial).

---

## 🔍 Insights importantes
- **Preocupación por H1N1 (`h1n1_concern`)**: mayor preocupación → mayor probabilidad de vacunarse.  
- **Opiniones sobre eficacia y riesgo**: fuertes predictores de vacunación.  
- **Edad y demografía**:  
  - La vacuna estacional correlaciona con edad (mayores tienden a vacunarse más).  
  - La vacuna H1N1 no sigue el mismo patrón.  
- **Recomendación médica (`doctor_recc_*`)**: gran influencia en la decisión de vacunarse.  
- **Factores conductuales** (uso de mascarilla, lavado de manos, evitar reuniones) aportan señal predictiva.

---

## 🚀 Próximos pasos
- Incluir **variables categóricas** mediante codificación (One-Hot, Target Encoding).  
- Probar modelos más complejos: **Random Forest, XGBoost, LightGBM**.  
- Optimización de hiperparámetros con **GridSearchCV** o **Bayesian Optimization**.  
- Validación cruzada para mayor robustez.

---

👉 Este README resume el trabajo inicial y sienta las bases para futuras mejoras en el modelado y predicción de vacunación contra la gripe H1N1 y estacional.
