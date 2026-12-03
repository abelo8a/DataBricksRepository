# 📦 Módulo 1: Pipeline ETL E-Commerce y Métricas de Negocio

Este módulo implementa un flujo de extracción, transformación y carga (**ETL**) en Python que consume datos de carritos de compra desde una API REST, normaliza su estructura JSON anidada, aplica reglas de calidad y calcula KPIs comerciales antes de almacenar los datos en formato columnar.

---

## 🎯 Objetivos Técnicos
* **Consumo de APIs REST:** Extracción automatizada de datos transaccionales mediante `requests`.
* **Data Wrangling (*Flattening*):** Desanidamiento de estructuras JSON jerárquicas (carritos $\rightarrow$ lista de productos) a un esquema tabular plano con `Pandas`.
* **Calidad de Datos y Auditoría:** Eliminación de duplicados, filtrado de cantidades inválidas y trazabilidad mediante estampas de fecha (`fecha_extraccion`).
* **Almacenamiento Columnar:** Exportación eficiente a formato **Parquet** (compresión Snappy) listo para ingesta en capas *Bronze* de un Data Lakehouse.

---

## 📊 KPIs y Métricas Calculadas

A partir de los datos limpios, el notebook genera un resumen ejecutivo con las siguientes métricas de negocio:

| Métrica / KPI | Descripción | Lógica de Cálculo |
| :--- | :--- | :--- |
| **Ingresos Netos Totales** | Facturación real tras aplicar descuentos comerciales. | $\sum \text{total\_neto}$ |
| **Total Descuentos Otorgados** | Ahorro acumulado trasladado a los clientes. | $\sum (\text{total\_bruto} - \text{total\_neto})$ |
| **Ticket Promedio por Carrito** | Gasto neto promedio por orden de compra. | $\text{Promedio}(\sum \text{total\_neto por id\_venta})$ |
| **Top 5 Productos** | Ranking de artículos con mayor aportación al ingreso neto, incluyendo unidades vendidas y `%` de descuento promedio. | Agrupación por `producto` ordenada descendentemente por `ingreso_neto` |

---

## 🚀 Cómo Ejecutarlo

### Opción A: En la nube (Recomendada)
1. Abre el cuaderno [`modulo1_etl_ecommerce.ipynb`](./modulo1_etl_ecommerce.ipynb).
2. Haz clic en el botón **"Open in Colab"** en la parte superior.
3. Ejecuta todas las celdas (`Entorno de ejecución > Ejecutar todas`).

### Opción B: Entorno Local (Jupyter / PyCharm)
1. Instala las dependencias necesarias:
   ```bash
   pip install requests pandas pyarrow
   ```
2. Inicia Jupyter Notebook o abre el archivo en tu IDE y ejecuta las celdas secuencialmente.
3. El script generará el archivo `ventas_ecommerce_clean.parquet` en tu directorio de trabajo.
