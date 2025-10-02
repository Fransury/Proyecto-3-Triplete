# 🛒 ¡Llena ese carrito! — Análisis de pedidos en Instacart

Este proyecto forma parte de mi portafolio de **Data Analytics**. El objetivo es analizar datos de la plataforma de entregas de comestibles **Instacart**, similar a Uber Eats o Door Dash, para comprender patrones de compra, limpieza de datos y comportamiento de clientes.  

El dataset contiene información sobre pedidos, productos, pasillos y departamentos, y ha sido modificado para incluir valores faltantes y duplicados con el fin de practicar técnicas de **preprocesamiento y análisis exploratorio de datos (EDA)**.  

---

## 🎯 Objetivos del Proyecto

1. **Preprocesamiento de Datos**
   - Identificar y tratar valores nulos.
   - Eliminar duplicados.
   - Unificar y relacionar las tablas del dataset.

2. **Análisis Exploratorio (EDA)**
   - Estudiar los patrones de compra por día de la semana y hora del día.
   - Identificar los productos más populares y los más reordenados.
   - Analizar los pasillos y departamentos con mayor volumen de ventas.

3. **Conclusiones**
   - Extraer hallazgos clave sobre el comportamiento de clientes.
   - Generar insights que podrían ayudar a mejorar estrategias de marketing y logística.

---

## 📂 Dataset

El conjunto de datos incluye **cinco tablas** principales:

- **instacart_orders.csv** → información de pedidos (usuario, día, hora, repetición).  
- **products.csv** → catálogo de productos.  
- **order_products.csv** → relación entre pedidos y productos añadidos al carrito.  
- **aisles.csv** → categorías de pasillos.  
- **departments.csv** → departamentos generales de víveres.  

---

## 🛠️ Herramientas y Tecnologías

- **Lenguaje:** Python (Pandas, NumPy)  
- **Visualización:** Matplotlib, Seaborn  
- **Entorno:** Jupyter Notebook  
- **Análisis:** Limpieza de datos, EDA, detección de duplicados y nulos, visualizaciones  

---

## 📈 Etapas del Análisis

1. **Revisión y comprensión del dataset**  
   - Exploración de las tablas.  
   - Identificación de inconsistencias.  

2. **Preprocesamiento**  
   - Tratamiento de valores nulos.  
   - Eliminación de duplicados.  
   - Unificación de datasets mediante claves (`order_id`, `product_id`, etc.).  

3. **Análisis exploratorio**  
   - Visualización de patrones de compra.  
   - Identificación de productos más reordenados.  
   - Análisis por pasillos y departamentos.  

4. **Conclusiones y hallazgos**  
   - Resumen de insights clave.  
   - Posibles recomendaciones para el negocio.  

---

## 🔑 Resultados esperados

- Identificación de **productos más populares** y **categorías clave**.  
- Insights sobre **horarios y días de mayor demanda**.  
- Patrones de **reordenamientos recurrentes**.  
- Dataset limpio y listo para futuros modelos de predicción o segmentación.  

---

## 🚀 Conclusión

Este proyecto muestra cómo aplicar técnicas de **limpieza, integración y análisis exploratorio de datos** en un caso realista de comercio electrónico.  
Los hallazgos permiten comprender mejor el comportamiento de los clientes y sirven como base para futuras decisiones estratégicas en plataformas de delivery como **Instacart**.  
