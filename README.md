# Prediciendo tarifas de taxis con regresión lineal múltiple

Regresión Lineal Múltiple para estimar costos de transporte en tiempo real. Incluye análisis exploratorio (EDA), ingeniería de características y evaluación de métricas estadísticas con Python.

## Resumen del proyecto
Utilizando datos de 2017 de la Comisión de Taxis y Limusinas (TLC) de la Ciudad de Nueva York, se desarrolló un modelo de regresión lineal múltiple para estimar la tarifa de los taxis amarillos (`fare_amount`) antes de iniciar el viaje. El objetivo es proporcionar transparencia financiera tanto a conductores como a pasajeros. El modelo final logró un **coeficiente de determinación ($R^2$) de 0.868**, demostrando una alta precisión basada en la distancia, duración y ubicación del trayecto.

**Partes interesadas:** La Comisión de Taxis y Limusinas de NYC (TLC) y los usuarios de servicios de transporte privado.

**Problema empresarial:** El cliente requería un estimador confiable que permitiera a los pasajeros prever gastos y a los conductores optimizar sus rutas según la rentabilidad esperada.

## Comprensión de los datos
El conjunto de datos original consta de aproximadamente 22,699 registros de viajes a lo largo de un año. Para mejorar la capacidad predictiva, se realizó un proceso de ingeniería de características centrado en:

* **Marcos Temporales:** Se identificaron y categorizaron horarios pico (lunes a viernes de 06:00 a 10:00 y de 16:00 a 20:00 horas).
* **Outliers** Tratamiento de observaciones atípicas.
* **Ingeniería de variables:** * `mean_distance`: Captura la distancia media para grupos de viajes con los mismos puntos de origen y destino.
    * `mean_duration`: Captura la duración media entre los mismos puntos de recogida y entrega.
* **Otras variables:** Número de pasajeros, `VendorID` (proveedor del servicio) y ubicación de origen/destino.

**Limitaciones:** Los datos no incluyen factores externos en tiempo real como accidentes de tráfico o condiciones climáticas extremas que podrían alterar la duación real del viaje.



## Modelización y evaluación
Se implementó un modelo de **Regresión Lineal Múltiple**, validando previamente los supuestos de linealidad e independencia. Una vez construido el modelo se validaron las consiciones de normalidad y homocedasticidad.

| Métrica | Valor |
| :--- | :--- |
| **R-cuadrado ($R^2$)** | 0.868 |
| **MAE (Error Absoluto Medio)** | $2.13 |
| **RMSE (Raíz del Error Cuadrático Medio)** | $3.78 |

El modelo muestra un desempeño sobresaliente, explicando casi el 87% de la varianza en las tarifas de taxi.

## Conclusión
El modelo es una solución viable para ser integrada en aplicaciones móviles de transporte, permitiendo generar presupuestos automáticos con un margen de error promedio de apenas \$2.13 USD.

**Recomendaciones:**
1.  **Despliegue:** Integrar el modelo en la plataforma de la TLC para ofrecer tarifas estimadas al usuario final.
2.  **Transparencia:** Utilizar los datos de `mean_duration` para mostrarle a los usuarios cómo el tráfico en horas pico afecta su tarifa final.

**Pasos Futuros:**
* Incorporar datos actualizados de 2025 (por ejemplo) para ajustar el modelo a la inflación y nuevas estructuras tarifarias.
* Explorar modelos no lineales (como XGBoost o Random Forest Regressor) para comparar si es posible reducir aún más el margen de error en viajes de larga distancia.

