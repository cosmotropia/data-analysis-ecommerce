# Análisis Exploratorio de Datos para Decisiones Comerciales

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Proyecto de análisis de datos e-commerce aplicando técnicas de EDA (Exploratory Data Analysis) sobre el dataset Olist de pedidos en Brasil. El objetivo es generar insights que permitan comprender el comportamiento de los clientes y sustentar decisiones estratégicas de ventas y marketing.

---

## Contexto del problema

**Unidad solicitante:** Dirección de Análisis Estratégico de ComercioYA

Se analiza un dataset de **~100.000 pedidos** de la industria e-commerce de Brasil (Olist Store), con información desde 2016 hasta 2018, realizados en múltiples marketplaces.

### Consideraciones del dataset
- Una orden puede tener múltiples ítems
- Cada ítem puede ser despachado por un vendedor distinto
- Los identificadores de tiendas y socios fueron reemplazados por nombres de casas de Game of Thrones (anonimización)

---

## Estructura del proyecto

```
analisis-ecommerce/
├── analysis.ipynb          # Notebook principal con el análisis completo
├── data/                   # Datasets Olist
│   ├── olist_orders_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_customers_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_sellers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   └── product_category_name_translation.csv
├── README.md
└── requirements.txt
```

---

## Metodología

El desarrollo sigue las **6 lecciones** del módulo 4 del curso de ciencia de datos:

### Lección 1: Análisis Exploratorio de Datos (EDA)
- Generación del dataset analítico
- Distinción entre variables cuantitativas y categóricas
- Detección de valores faltantes e inconsistencias (IDA)
- Documentación de primeros hallazgos

**Hallazgos principales:**
- 98% de las órdenes tienen estado `delivered`
- Valores faltantes en columnas de fechas (order_approved_at, order_delivered_carrier_date, order_delivered_customer_date)
- Tablas integradas: orders, items, customers, payments, reviews

### Lección 2: Estadística Descriptiva
- Medidas de tendencia central, dispersión y posición
- Análisis de outliers (IQR, percentiles)
- Estadísticas por variable: delivery_time, delivery_delay, payment_value, review_score

**Hallazgos principales:**
- Mediana de review_score: 5.0 | Moda: 5
- 85% de las reseñas tienen score ≥ 3
- Precio medio por pedido: ~R$ 138 | Flete medio: ~R$ 23
- Mayoría de pedidos con 1 ítem (98.666 órdenes)

### Lección 3: Correlación
- Construcción de scatterplots y matriz de correlación (Pearson)
- Detección de correlaciones espurias
- Integración de tablas en dataset analítico por orden

**Variables del dataset analítico:**
- `delivery_time`, `delivery_delay`, `total_items`, `total_items_price`, `freight`, `total_payment`, `installments`, `review_score`

**Correlaciones relevantes con review_score:**
| Variable          | Coeficiente Pearson |
|------------------|----------------------|
| delivery_delay   | **-0.267**           |
| delivery_time    | **-0.334**           |
| total_items_price| -0.035               |
| freight          | -0.090               |
| installments     | -0.031               |

### Lección 4: Regresión Lineal
- Modelo OLS múltiple para explicar `review_score`
- Predictores: delivery_delay, delivery_time, freight, total_items_price, installments
- R² ≈ 0.121 | Los coeficientes de delivery_delay y delivery_time son estadísticamente significativos (p < 0.001)

### Lección 5: Análisis Visual
- Scatterplots bivariados
- Heatmaps de correlación
- Análisis de polarización de reseñas (concentración en scores 1 y 5)

### Lección 6: Matplotlib
- Visualizaciones personalizadas con la librería base de Python

---

## Conclusiones principales

1. **El tiempo de entrega impacta la satisfacción del cliente pero no es determinante**
   - Correlación negativa entre `delivery_delay` y `review_score`
   - Retrasos grandes pueden influir reviews bajos (1-2)
   - Entregas a tiempo o anticipadas se asocian a reviews altos (4-5)      
   - Sin embargo, el impacto es moderado: la logística influye, pero no es el único factor de satisfacción

2. **Reducir el delay de envío es una palanca clave**
   - Reducir retrasos puede mejorar la experiencia del cliente
   - Promesas de entrega realistas y conservadoras ayudan a evitar insatisfacción  

3. **Polarización de reseñas**
   - Los clientes tienden a puntuar en extremos (1 o 5), con pocas valoraciones intermedias
   - El promedio de reviews puede ocultar experiencias negativas relevantes

4. **Calidad de datos**
   - Se detectaron y trataron inconsistencias: pagos `not_defined`, `payment_installments = 0`, valores faltantes en fechas
   - Outliers documentados y mantenidos para no perder información real del negocio

---

## Recomendaciones estratégicas

| Área              | Acción recomendada |
|-------------------|--------------------|
| **Logística**     | Priorizar la reducción de delivery_delay para mejorar NPS y retención |
| **Marketing**     | Enfocarse en regiones de alto volumen (SP, RJ, BH) identificadas en el análisis geográfico |
| **Experiencia**   | Monitorear el 14.7% de reviews con score < 3 para identificar patrones de insatisfacción |
| **Pagos**         | El método predominante es tarjeta de crédito (74%); considerar incentivos para otros métodos |

---

## Requisitos e instalación

### Dependencias

```bash
pip install pandas numpy matplotlib seaborn statsmodels
```

### Ejecución

1. Clonar el repositorio
2. Colocar los datasets en la carpeta `data/` (o descargar el [Olist Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) desde Kaggle)
3. Abrir `analysis.ipynb` en Jupyter Notebook o JupyterLab
4. Ejecutar las celdas en orden

---

## Fuente de datos

- **Dataset:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Período:** 2016 - 2018
- **Registro:** ~100k pedidos

---

## Autor

Proyecto desarrollado para el módulo de 4 del curso de Ciencia de Datos 

