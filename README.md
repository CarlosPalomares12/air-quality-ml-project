# Predicción de Calidad del Aire (Air Quality Assessment)

## Descripción del Proyecto
Este proyecto de Machine Learning busca clasificar y predecir la calidad del aire en 4 categorías (Good, Moderate, Poor, Hazardous) utilizando datos de concentración de gases, material particulado y factores del entorno. 

## Características del Dataset
El conjunto de datos consta de 5,000 registros completamente limpios. Los predictores se dividen en dos enfoques:
* **Químicos:** PM2.5, PM10, NO2, SO2, CO.
* **Entorno y Clima:** Temperatura, Humedad, Proximidad a zonas industriales y Densidad de población.

## Modelos Implementados y Rendimiento
Se implementaron y compararon tres algoritmos de clasificación multiclase, optimizados y evaluados mediante Validación Cruzada (5-Folds):

1. **Regresión Logística:** 93% de precisión.
2. **Árboles de Decisión:** 92% de presición.
3. **Random Forest (100 estimadores):** **95% de precisión (Modelo Definitivo).**

## Conclusiones Principales
A través del análisis de los modelos, se determinó que la concentración de material particulado y gases químicos tiene un peso predictivo significativamente mayor que las variables demográficas o espaciales al momento de estimar el riesgo real en la toxicidad del aire.
A través de la comparación de los distintos modelos, se llegó a la conclusión que para este caso en partícular, Random Forest es la mejor técnica a usar en comparación a las otras dos.

---
*Proyecto desarrollado en Jupyter Notebook utilizando Python.*
