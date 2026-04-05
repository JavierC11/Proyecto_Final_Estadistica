Caso 1: Diagnóstico y Predicción de Fallos en Infraestructura Crítica

Objetivo: Modelar la confiabilidad de componentes de red en un entorno de banca electrónica para estimar el tiempo hasta el próximo fallo técnico.

Fase 1 (Limpieza): Realizar un análisis exploratorio de datos (EDA) para identificar valores atípicos mediante el método IQR y tratar datos faltantes en los registros de mantenimiento mediante imputación simple o k-vecinos (KNN).
Fase 2 (Modelado): Ajustar los tiempos entre fallas (TBF) observados a una distribución de probabilidad (Exponencial o Weibull) para cuantificar la probabilidad de supervivencia del componente.
Fase 3 (Predicción): Implementar un modelo de regresión lineal para predecir la vida residual del hardware basado en variables operativas como la temperatura y la carga de tráfico.
Entregable: Informe con la probabilidad de fallo en los próximos 6 meses y sustento técnico del modelo predictivo.




Caso 2: Optimización de Rendimiento y Latencia en Microservicios

Objetivo: Analizar el comportamiento de las peticiones a una API bancaria para optimizar los tiempos de respuesta y detectar cuellos de botella mediante correlación.

Fase 1 (EDA): Caracterizar la distribución de las latencias y el volumen de peticiones usando histogramas y diagramas de caja para detectar sesgos.
Fase 2 (Simulación): Modelar la llegada de peticiones por segundo utilizando una distribución de Poisson y realizar simulaciones de Monte Carlo para predecir el comportamiento bajo condiciones de estrés.
Fase 3 (Inferencia y Relación): Ejecutar pruebas de hipótesis (t-Student o Wilcoxon) para comparar el rendimiento entre dos versiones del servicio. Utilizar la correlación cruzada para identificar el desfase (lag) temporal entre los picos de carga en la base de datos y el incremento de latencia en el frontend.
Entregable: Propuesta de umbrales de alerta basados en intervalos de confianza al 95%.




Caso 3: Análisis de Disponibilidad y Detección de Anomalías Transaccionales

Objetivo: Evaluar la seguridad operativa de un sistema de transferencias electrónicas mediante el modelado de tasas de error y regresión múltiple.

Fase 1 (Calidad): Identificar transacciones sospechosas (anomalías) utilizando técnicas de análisis de outliers para asegurar la integridad de la base de datos.
Fase 2 (Modelado): Utilizar la distribución Binomial para calcular la probabilidad de que ocurra un número específico de fallos en un lote de "n" transacciones.
Fase 3 (Modelos Predictivos): Desarrollar un modelo de regresión lineal múltiple que explique el éxito de las transacciones en función de variables como el ancho de banda, la carga del servidor y la hora del día. Evaluar el modelo mediante métricas de error (MAE, RMSE) y el coeficiente de determinación .
Entregable: Diagnóstico de la estabilidad del sistema y validación de las métricas de error del modelo predictivo.

Estructura Técnica Obligatoria para la Entrega

Para los tres casos, el proyecto grupal deberá entregarse en dos semanas cumpliendo con:

Jupyter Notebook: Código en Python documentado usando las librerías numpy, pandas, matplotlib, seaborn y scipy.stats.
Sustento Estadístico: Justificación de la elección de cada distribución y prueba utilizada.
Interpretación Técnica: Traducción de los p-valores y coeficientes en una decisión de negocio para la maestría.
