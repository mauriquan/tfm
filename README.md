# TFM: Predicción de Cancelaciones Hoteleras

Este repositorio contiene el código y los resultados del Trabajo Fin de Máster de **Sebastián Benavides Guzmán**, titulado *"Predicción de Cancelaciones en Reservas Hoteleras: Machine learning con validación temporal y backtest de política de overbooking"*.

## Contenido

- `TFM.ipynb` – Notebook principal que incluye:
  - Análisis exploratorio (EDA)
  - Preprocesado y pipeline
  - Validación temporal rolling trimestral
  - Modelado (Regresión Logística vs. SGD)
  - Calibración de probabilidades
  - Backtest de overbooking y análisis de sensibilidad
- `data/` – Carpeta donde **deben colocarse los datos** para ejecutar el notebook (ver instrucciones abajo).
- `outputs/` – Archivos generados por el modelo:
  - `model_cancel_prob.joblib`: pipeline completo serializado (preprocesado + modelo LogReg + calibrador Platt).
  - `scored_reservations.csv`: reservas con probabilidad de cancelación predicha.
  - `daily_overbooking_recommendations.csv`: recomendaciones de overbooking día a día por hotel.
  - `model_metadata.json`: metadatos del modelo (fecha, versión, features esperadas).

## Datos

El dataset utilizado es el **Hotel Booking Demand Dataset**, disponible públicamente en Kaggle:  
[https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)

El notebook ya tiene configurada la ruta `data/hotel_bookings.csv` para cargar los datos.

## Ejecución

1. Clona este repositorio o descarga los archivos.
2. Asegúrate de tener instaladas las dependencias necesarias (las celdas iniciales del notebook incluyen la instalación vía `pip` si es preciso).
3. Coloca el archivo de datos en `data/` como se indica arriba.
4. Ejecuta el notebook en orden (se recomienda Jupyter Notebook o JupyterLab).

## Autor

**Sebastián Benavides Guzmán**  
Trabajo Fin de Máster – 19 de febrero de 2026  
Tutores: Carlos Ortega y Santiago Mota