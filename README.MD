# Proyecto Integrador M4 - FinanceGuard

## Predicción y Segmentación de Churn Bancario

## Contexto del proyecto

FinanceGuard es un banco digital que ha experimentado un crecimiento importante en los últimos años. Sin embargo, la empresa enfrenta un problema relevante: una tasa anual de abandono de clientes, conocida como **churn**, cercana al 20%.

El churn representa un desafío importante para el negocio, ya que la pérdida de clientes puede afectar directamente la rentabilidad, la estabilidad y el crecimiento de la entidad. Por este motivo, el objetivo del proyecto es aplicar técnicas de **Machine Learning** para analizar el comportamiento de los clientes, predecir qué usuarios tienen mayor probabilidad de abandonar el banco y generar recomendaciones que apoyen estrategias de retención.

Este proyecto combina modelos supervisados para predicción de churn y técnicas no supervisadas para segmentación de clientes.

---

## Autor

**Nombre:** Luis Crespo  
**Rol:** Data Science Junior / analista de datos junior 
**Correo:** luiscrespods@gmail.com  

---

## Objetivo del proyecto

Desarrollar y comparar modelos de Machine Learning para predecir el abandono de clientes bancarios, complementando el análisis con técnicas de segmentación que permitan identificar grupos de clientes con mayor riesgo de churn.

---

## Descripción de los avances

### Avance 1: Regresión Logística y Fundamentos

En el primer avance se realizó el análisis exploratorio inicial del dataset, revisando la estructura de los datos, valores nulos, duplicados, variables demográficas, variables financieras y distribución de la variable objetivo `Exited`.

También se prepararon los datos mediante codificación de variables categóricas, escalamiento de variables numéricas y división en entrenamiento y prueba. Finalmente, se entrenó una **Regresión Logística** como modelo baseline para tener un primer punto de comparación.

El modelo obtuvo un accuracy aceptable, pero presentó bajo recall para la clase 1, lo que indica dificultad para detectar clientes que realmente abandonan el banco.

---

### Avance 2: Modelos avanzados, optimización y Stacking

En el segundo avance se entrenaron modelos supervisados más avanzados para mejorar la predicción de churn. Se utilizaron algoritmos como **Random Forest, XGBoost, LightGBM, CatBoost y Stacking**.

Además, se aplicó **Grid Search** para optimizar hiperparámetros de XGBoost. Los modelos fueron comparados utilizando métricas como Accuracy, Precision, Recall, F1-score y ROC-AUC.

Los resultados mostraron que los modelos avanzados superaron al baseline de Regresión Logística. CatBoost destacó por su desempeño general, LightGBM por su mayor recall y Stacking por su equilibrio entre precision y recall.

---

### Avance 3: Aprendizaje No Supervisado

En el tercer avance se aplicaron técnicas de aprendizaje no supervisado para segmentar clientes y encontrar patrones ocultos en la base de datos.

Se utilizó **K-Means** para crear segmentos de clientes, seleccionando el número de clusters mediante el método del codo y Silhouette Score. También se aplicó **DBSCAN** para detectar posibles outliers y se usaron técnicas de reducción de dimensionalidad como **PCA** y **t-SNE** para visualizar los grupos.

El análisis permitió identificar un segmento con mayor tasa de churn, asociado principalmente a clientes de Alemania, lo que puede ayudar a FinanceGuard a enfocar estrategias de retención más específicas.

---

## Insights principales

- El dataset presenta desbalance de clases, con mayor proporción de clientes activos que clientes que abandonan.
- La Regresión Logística funcionó como modelo baseline, pero tuvo bajo recall para detectar churn.
- Los modelos avanzados mejoraron el desempeño predictivo.
- CatBoost obtuvo el mejor desempeño general en ROC-AUC.
- LightGBM logró detectar más clientes que abandonan, aunque con menor precision.
- Stacking mostró un buen equilibrio entre precision y recall.
- El análisis no supervisado permitió identificar segmentos diferenciados de clientes.
- El segmento asociado principalmente a Alemania presentó la mayor tasa de churn.

---

## Recomendaciones

Se recomienda utilizar modelos avanzados para apoyar la detección temprana de clientes con riesgo de abandono. CatBoost puede ser una buena opción cuando se busca mayor desempeño general, mientras que LightGBM puede ser útil cuando el objetivo principal es detectar la mayor cantidad posible de clientes en riesgo.

También se recomienda priorizar estrategias de retención para el segmento con mayor tasa de churn, especialmente los clientes pertenecientes al Cluster 0. Este grupo podría recibir campañas personalizadas, beneficios especiales o contacto proactivo por parte del banco.

---

## Tecnologías utilizadas

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- K-Means
- DBSCAN
- PCA
- t-SNE
- Git
- GitHub

---

## Estructura del repositorio

```text
ProyectoM4_Luis_Crespo/
│
├── Data/
│   ├── Churn_Modelling.csv
│   └── diccionario_de_variables.xlsx
│
├── Documentacion/
│   └── Reporte_Modelos.pdf
│
├── Notebooks/
│   ├── 1_EDA_RegresionLogistica.ipynb
│   ├── 2_GradientBoosting_Optimizacion.ipynb
│   └── 3_AprendizajeNoSupervisado.ipynb
│
└── README.md