# 🏨Análisis de reservas de hotel en python

Análisis exploratorio de datos y perspectivas de cancelación

## 📌Descripción del proyecto

Este proyecto analiza un conjunto de datos real de reservas hoteleras para un City Hotel y un Resort Hotel, con el objetivo de comprender los factores que influyen en la cancelación de reservas y su impacto en los ingresos.

A través de análisis exploratorio de datos (EDA) y visualizaciones, se identifican patrones relacionados con precio, estacionalidad, tipo de hotel, país de origen y canal de reserva, generando recomendaciones de negocio basadas en datos.

El dataset proviene del artículo académico:
Nuno Antonio, Ana Almeida y Luis Nunes – Data in Brief (2019).

## 🎯Objetivos

- Analizar el comportamiento de las reservas hoteleras
- Identificar las principales causas de cancelación
- Comparar patrones entre hotel urbano y resort
- Evaluar el impacto del precio (ADR) en las cancelaciones
- Analizar estacionalidad, país de origen y canal de reserva
- Proponer estrategias para reducir cancelaciones y aumentar ingresos

## 📂Conjunto de datos

Archivo

hotel_booking.csv

Información principal:

- Más de 119.000 reservas
- Período: 2015 – 2017
- Dos tipos de hotel: City Hotel y Resort Hotel
- Variables relevantes
- is_canceled – Estado de la reserva
- adr – Tarifa diaria promedio
- hotel – Tipo de hotel
- arrival_date – Fecha de llegada
- stays_in_weekend_nights / stays_in_week_nights
- country
- market_segment
- total_of_special_requests
- children / babies

## 🛠️Tecnologías utilizadas

- Python
- Pandas / NumPy – Manipulación de datos
- Matplotlib / Seaborn – Visualización
- EDA & Data Storytelling

## 🔍Metodología

1️⃣ Limpieza y preprocesamiento

- Eliminación de columnas irrelevantes
- Manejo de valores faltantes
- Conversión de fechas a formato datetime
- Eliminación de outliers en ADR

2️⃣ Análisis Exploratorio (EDA)

- Distribución de estancias
- Tasa de cancelación global
- Cancelaciones por tipo de hotel
- Análisis de ADR:
- Canceladas vs no canceladas
- Estacionalidad:
- Meses con mayor y menor cancelación

3️⃣ Análisis geográfico

- Países con mayor número de cancelaciones
- Identificación de mercados críticos

4️⃣ Canales de reserva

- Online Travel Agencies
- Grupos
- Reservas directas

## 📊Resultados principales

- Aproximadamente 37% de las reservas son canceladas
- Las cancelaciones aumentan cuando el ADR es más alto
- Los Resort Hotels presentan mayor tasa de cancelación
- Agosto concentra el mayor volumen de reservas y cancelaciones
- Enero presenta el mayor porcentaje relativo de cancelaciones
- Portugal lidera en número de reservas canceladas
- Las agencias de viajes online concentran la mayoría de las cancelaciones

## 📈Conclusiones y recomendaciones

📉 Estrategia de precios dinámica para reducir cancelaciones

🎯 Descuentos específicos en hoteles resort durante fines de semana

📆 Campañas promocionales en meses de alta cancelación (enero)

🌍 Foco en mercados con mayor tasa de cancelación

🛎️ Mejora de servicios y experiencia del cliente

## 🚀Posibles extensiones

- Modelos de predicción de cancelación
- Análisis de Customer Lifetime Value
- Segmentación de clientes
- Dashboard interactivo (Power BI / Streamlit)
- Optimización de precios con ML
