## Trabajo de Pipelines de Preprocesamiento sobre el Conjunto de Datos de Heart Disease

**Autor:** Juan David Montoya Agudelo

### Descripción del Proyecto

Este proyecto realiza un análisis exploratorio de datos (EDA) y el diseño de un pipeline de preprocesamiento sobre el conjunto de datos de Heart Disease (Fuente: Kaggle).

El objetivo principal es identificar patrones y relaciones entre variables clínicas que puedan ayudar en la predicción de enfermedades cardíacas, aplicando técnicas de limpieza, transformación y normalización de datos.

Durante el análisis se abordan los siguientes aspectos:

+ Identificación de los tipos de variables (numéricas, categóricas nominales y ordinales).

+ Detección y tratamiento de valores faltantes.

+ Análisis de rangos, distribución y presencia de valores atípicos.

+ Imputación, codificación y escalado de variables.

+ Implementación de un pipeline automatizado para el preprocesamiento, adaptable a tareas de modelado supervisado.

## Archivos

+ EDA.ipynb: Cuaderno Jupyter con el análisis exploratorio de datos (EDA).

+ Pipeline.ipynb: Cuaderno Jupyter con la construcción e implementación del pipeline de preprocesamiento.

+ heart.csv: Conjunto de datos de enfermedades cardíacas utilizado en el análisis.

+ README.md: Este archivo README con la descripción del proyecto.

## Conclusiones

El análisis del conjunto de datos de Heart Disease permitió:

+ Identificar las variables con mayor relación con la presencia de enfermedad cardíaca, como edad, colesterol, presión arterial en reposo (trestbps), tipo de dolor en el pecho (cp) y frecuencia cardíaca máxima alcanzada (thalach).

+ Detectar y tratar valores faltantes mediante imputación basada en la media o moda, según el tipo de variable.

+ Escalar las variables numéricas para evitar sesgos en el entrenamiento de modelos.

+ Codificar variables categóricas utilizando OneHotEncoder y OrdinalEncoder, según su naturaleza.

+ Implementar un pipeline reproducible que automatiza el preprocesamiento y mejora la preparación de los datos para futuros modelos predictivos.

+ Este trabajo proporciona una base sólida para el desarrollo de modelos de clasificación binaria, orientados a determinar la probabilidad de que un paciente presente enfermedad cardíaca.