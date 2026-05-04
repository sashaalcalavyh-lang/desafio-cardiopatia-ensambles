# Predicción de Cardiopatía con Modelos de Ensamble

Proyecto de Machine Learning enfocado en detectar presencia de cardiopatía utilizando modelos de ensamble.

## Objetivo
Predecir si un paciente presenta cardiopatía a partir de variables clínicas y médicas.

## Dataset
Se utilizaron registros de:

- Cleveland
- Hungary
- Switzerland

Total registros:
720 pacientes

## Proceso realizado
- Carga y limpieza de datos
- Tratamiento de valores nulos
- Análisis exploratorio
- Matriz de correlación
- Entrenamiento de modelos:
  - AdaBoost
  - Gradient Boosting
  - XGBoost
- Optimización con GridSearchCV
- Curvas ROC
- Feature Importance

## Resultado final
El mejor modelo fue:

**AdaBoost optimizado**

Métricas finales:

- Accuracy: 84%
- Precision: 83.5%
- Recall: 84.9%
- F1-score: 84.2%

## Tecnologías utilizadas
- Python
- Pandas
- Numpy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Jupyter Notebook

## Autor
Sasha Alcalá
