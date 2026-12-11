# Análisis de clientes de ConnectaTel

Proyecto de análisis de datos con Python y pandas para entender cómo usan el servicio los clientes de ConnectaTel (llamadas, mensajes y minutos) y proponer mejoras en los planes.

## Objetivo
Limpiar los datos de usuarios y de uso, detectar valores extremos y segmentar a los clientes por nivel de uso y por edad.

## Qué incluye el análisis
1. Carga y revisión inicial de los datos.
2. Limpieza: valores inválidos en `age` (-999) y `city` ("?"), fechas imposibles en `reg_date`, y análisis de valores ausentes en `usage` (MAR según el tipo de registro).
3. Estadística descriptiva y distribución porcentual por tipo de plan (Basico y Premium).
4. Histogramas por plan y boxplots con el método IQR para identificar outliers.
5. Segmentación por uso (Bajo, Medio, Alto) y por edad (Joven, Adulto, Adulto Mayor).
6. Insight ejecutivo con recomendaciones para el negocio.

## Hallazgos principales
- El 73,6 % de los clientes tiene uso medio, el 19,5 % bajo y el 7,0 % alto.
- Hay outliers a la derecha en mensajes, llamadas y minutos de llamada. Son valores posibles de usuarios muy activos, por lo que se conservaron.
- La edad casi no cambia el nivel de uso.

## Herramientas
Python, pandas, seaborn, matplotlib y Jupyter Notebook.

## Cómo ejecutarlo
Abre el notebook `S7 Version-Estudiante-Project-ConnectaTel.ipynb` y ejecuta las celdas en orden con los datasets del proyecto.
