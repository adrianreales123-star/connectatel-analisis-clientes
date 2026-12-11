# ConnectaTel Customer Analysis | Análisis de clientes de ConnectaTel

🇬🇧 [English](#english) · 🇪🇸 [Español](#español)

## English

Data analysis project with Python and pandas to understand how ConnectaTel customers use the service (calls, messages and minutes) and to propose improvements to the plans.

**What the analysis includes**
1. Data loading and review.
2. Cleaning: invalid values in `age` (-999) and `city` ("?"), impossible dates in `reg_date`, and missing-value analysis in `usage`.
3. Descriptive statistics and plan distribution (Basico and Premium).
4. Histograms by plan and boxplots with the IQR method to detect outliers.
5. Segmentation by usage (Low, Medium, High) and by age (Young, Adult, Senior).
6. Executive insights with business recommendations.

**Key findings**
- 73.6% of customers have medium usage, 19.5% low and 7.0% high.
- There are outliers on the right in messages, calls and call minutes. They are possible values from very active users, so they were kept.
- Age barely changes the usage level.

**Tools:** Python, pandas, seaborn, matplotlib, Jupyter Notebook.

**How to run it:** open `S7 Version-Estudiante-Project-ConnectaTel.ipynb` and run the cells in order with the project datasets.

## Español

Proyecto de análisis de datos con Python y pandas para entender cómo usan el servicio los clientes de ConnectaTel (llamadas, mensajes y minutos) y proponer mejoras en los planes.

**Qué incluye el análisis**
1. Carga y revisión de los datos.
2. Limpieza: valores inválidos en `age` (-999) y `city` ("?"), fechas imposibles en `reg_date` y análisis de valores ausentes en `usage`.
3. Estadística descriptiva y distribución por plan (Basico y Premium).
4. Histogramas por plan y boxplots con el método IQR para detectar outliers.
5. Segmentación por uso (Bajo, Medio, Alto) y por edad (Joven, Adulto, Adulto Mayor).
6. Insight ejecutivo con recomendaciones para el negocio.

**Hallazgos principales**
- El 73,6 % de los clientes tiene uso medio, el 19,5 % bajo y el 7,0 % alto.
- Hay outliers a la derecha en mensajes, llamadas y minutos de llamada. Son valores posibles de usuarios muy activos, por lo que se conservaron.
- La edad casi no cambia el nivel de uso.

**Herramientas:** Python, pandas, seaborn, matplotlib, Jupyter Notebook.

**Cómo ejecutarlo:** abre `S7 Version-Estudiante-Project-ConnectaTel.ipynb` y ejecuta las celdas en orden con los datasets del proyecto.
