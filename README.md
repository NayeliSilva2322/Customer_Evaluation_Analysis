

readme_content = """# Telecom X - Parte 2: Predicción de Churn de Clientes

## Descripción
Este proyecto busca **predecir la cancelación (churn) de clientes** en una compañía de telecomunicaciones usando técnicas de machine learning. Se identifican las variables más relevantes que influyen en la decisión de los clientes de continuar o cancelar sus servicios.

## Estructura del Proyecto
- `data/`: contiene datos originales y tratados (`telecom_churn_clean.csv`).
- `notebooks/`: cuaderno principal con análisis y modelos (`TelecomX_Churn_Analysis.ipynb`).
- `visuals/`: gráficos de correlación, importancia de variables y curvas de aprendizaje.
- `README.md`: documentación del proyecto.

## Preparación de Datos
- Variables categóricas: contratos, métodos de pago, servicios.
- Variables numéricas: tenure, MonthlyCharges, TotalCharges.
- Codificación de variables categóricas (One-Hot) y normalización de variables numéricas.
- Separación en conjuntos de entrenamiento y prueba.
- Balanceo de clases con SMOTE y ADASYN.

## Modelos y Evaluación
Se entrenaron modelos: Dummy Classifier, Decision Tree, KNN, Random Forest y XGBoost.  
Métricas utilizadas: accuracy, precision, recall, f1-score.  
Se verificó el overfitting mediante curvas de aprendizaje.

## Importancia de Variables por Modelo
| Feature | Decision Tree | KNN | Random Forest | XGBoost |
|---------|---------------|-----|---------------|---------|
| OnlineSecurity | 0.178 | 0.060 | 0.096 | 0.423 |
| tenure | 0.159 | 0.150 | 0.148 | 0.000 |
| MonthlyCharges | 0.154 | 0.085 | 0.128 | 0.000 |
| Contract_TwoYear | 0.078 | 0.077 | 0.075 | 0.094 |
| Contract_OneYear | 0.077 | 0.064 | 0.075 | 0.055 |

## Detección de Overfitting
- KNN y Random Forest: buen balance entre entrenamiento y validación.  
- XGBoost: requiere ajustes de regularización.  
- Decision Tree: evidencia de overfitting leve.

## Resultados de Modelos
| Modelo | Accuracy | F1-score | Overfitting |
|--------|---------|----------|-------------|
| Dummy Classifier | 0.34 | 0.17 | No |
| Decision Tree | 0.64 | 0.64 | Sí |
| KNN | 0.76 | 0.76 | No |
| Random Forest | 0.73 | 0.73 | No |
| XGBoost | 0.71 | 0.72 | Leve |

## Ejecución
1. Instalar dependencias:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn xgboost
