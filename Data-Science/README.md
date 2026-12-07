# Proyecto Final: Predicción de riesgo crediticio

Proyecto final del curso de **Data Science** (Coderhouse) · Mateo Di Benedetto

¿Podemos predecir si un solicitante caerá en **default** (no devolverá el préstamo) a partir de sus datos personales, las características del préstamo y su historial crediticio, para ayudar al banco a decidir a quién otorgar crédito?

## Contenido

| Archivo | Descripción |
|---|---|
| [`Proyecto_Final_Credit_Risk.ipynb`](Proyecto_Final_Credit_Risk.ipynb) | Notebook completo: carga, limpieza, EDA, preprocesamiento, modelado y conclusiones |
| `data/credit_risk_dataset.csv` | Dataset *Credit Risk Dataset* (Kaggle): 32.581 préstamos, 12 variables |

## Resultados principales

- **Modelo elegido:** Random Forest, con **F1 = 0,83** y **precision = 0,98** sobre el conjunto de test (frente a F1 = 0,62 de la Regresión Logística).
- **Variables más importantes:** porcentaje del ingreso que representa el préstamo, ingreso anual y calificación del préstamo (A–G).
- **Recomendación:** usar el modelo como apoyo a los analistas de crédito, eligiendo el umbral de decisión según la estrategia del banco.

## Cómo ejecutarlo

Requiere Python 3 con `pandas`, `numpy`, `matplotlib`, `seaborn` y `scikit-learn` (incluidos en Anaconda). Abrir el notebook desde esta carpeta y ejecutar **Restart → Run All**: el dataset se carga con una ruta relativa (`data/credit_risk_dataset.csv`).
