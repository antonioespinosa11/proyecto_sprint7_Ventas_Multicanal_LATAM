# proyecto_sprint7_Ventas_Multicanal_LATAM
Datos de una tienda multicanal LATAM. Proceso de limpieza,análisis y gráficas.
Proyecto de ventas multicanal LATAM

## Objetivo
Analizar ventas, margen, canales, categorías, outliers y segmentos usando Python.

## Herramientas
Google Colab, Python, Pandas, Matplotlib y Seaborn.

## Pasos principales
1. Cargar datos.
2. Explorar estructura y calidad.
3. Limpiar valores nulos y textos.
4. Calcular KPIs.
5. Visualizar con Pandas y Seaborn.
6. Detectar outliers.
7. Segmentar ventas.
8. Comunicar hallazgos.

## Diccionario de datos

| Columna | Descripción |
|---|---|
| `venta_id` | Identificador único de la venta |
| `fecha` | Fecha de la venta |
| `pais`, `region`, `ciudad` | Ubicación de la operación |
| `canal` | Canal de venta: Web, App, Tienda física o WhatsApp |
| `categoria` | Categoría del producto vendido |
| `metodo_pago` | Medio de pago usado por el cliente |
| `tipo_cliente` | Cliente nuevo o recurrente |
| `unidades` | Cantidad de unidades vendidas |
| `precio_unitario` | Precio unitario antes de descuentos |
| `descuento_pct` | Porcentaje de descuento aplicado |
| `ingreso` | Valor de la venta después del descuento |
| `costo` | Costo estimado de la venta |
| `margen` | Diferencia entre ingreso y costo |
| `edad_cliente` | Edad del cliente |
| `satisfaccion` | Calificación de satisfacción de 1 a 10 |
| `dias_entrega` | Días transcurridos hasta la entrega |
| `devolucion` | Indica si la venta fue devuelta |
