# TravelBooking Turismo — Análisis de Ventas con Power Query y Excel

Proyecto de limpieza, transformación y análisis de datos realizado con **Power Query**, **tablas dinámicas** y **dashboards en Excel**, a partir de un caso práctico simulado para una agencia de viajes ficticia (*TravelBooking Turismo*).

## Objetivo

Integrar tres orígenes de datos independientes (clientes, productos/servicios y ventas), limpiarlos y normalizarlos, y construir un modelo de análisis único que permita generar tablas dinámicas, un dashboard interactivo y conclusiones de negocio.

## Fuentes de datos originales

| Archivo | Formato | Contenido |
|---|---|---|
| `G4_TravelBooking_Clientes.xlsx` | Excel | Datos de clientes (nombre, provincia, segmento) |
| `G4_TravelBooking_Productos.csv` | CSV | Catálogo de productos/servicios (categoría, proveedor, precio) |
| `G4_TravelBooking_Ventas.json` | JSON | Registro de operaciones/ventas |

Los tres orígenes incluían **errores intencionados** para practicar la limpieza de datos:
- Registros duplicados
- Valores vacíos
- Códigos de cliente/producto inexistentes
- Formatos inconsistentes (fechas, texto, números)
- Categorías y provincias sin normalizar
- Precios vacíos o negativos
- Unidades negativas
- Fechas futuras

## Proceso de trabajo (Power Query)

1. **Importación** de los tres orígenes (Excel, CSV, JSON) mediante Power Query.
2. **Limpieza y normalización**: eliminación de duplicados, tratamiento de valores nulos, corrección de formatos de fecha y texto, estandarización de categorías y provincias, validación de precios y unidades.
3. **Combinación (merge)** de la tabla de operaciones con clientes y productos mediante los identificadores correspondientes (`IdCliente`, `IdProducto`).
4. **Creación del modelo de análisis** (`Datos_Analisis`): tabla única y consolidada con toda la información necesaria para el análisis (cliente, provincia, segmento, producto, categoría, proveedor, unidades, precio, canal, responsable e importe).

## Análisis y visualización

A partir del modelo de análisis se construyeron:

**8 tablas dinámicas**, incluyendo:
- Facturación total por año/mes
- Facturación por comercial responsable
- Número de clientes y facturación por provincia
- Facturación por categoría de producto
- Facturación por canal de venta
- Ticket medio y KPIs generales

**Dashboard interactivo** con 6 gráficos y segmentadores (slicers):
- Facturación por categoría (gráfico de anillos)
- Evolución de ventas por mes (línea temporal)
- Facturación por segmento de cliente (barras)
- Facturación por canal de venta (circular)
- Facturación por comercial (barras)
- % de facturación por provincia (barras)

  <img width="1513" height="582" alt="Captura de pantalla 2026-07-08 093253" src="https://github.com/user-attachments/assets/ae112ab3-6cf5-44b6-9a5f-9471f5378114" />

**KPIs principales del dashboard:**
- Facturación total: **1.295.892,87 €**
- Nº de ventas: **160**
- Nº de clientes: **59**
- Ticket medio: **9.126,01 €**

## Estructura del archivo final

El libro `Analisis_de_TravelBooking.xlsx` contiene las siguientes hojas:

| Hoja | Contenido |
|---|---|
| `Dashboard` | Panel visual con KPIs, gráficos y segmentadores |
| `Modelo Analisis` | Tablas dinámicas |
| `Datos_Analisis` | Modelo de datos consolidado (resultado de Power Query) |
| `Ventas` | Datos de ventas limpios |
| `Productos` | Catálogo de productos limpio |
| `Clientes` | Datos de clientes limpios |

## Herramientas utilizadas

- Microsoft Excel
- Power Query (ETL: extracción, transformación y carga)
- Tablas dinámicas y segmentadores
- Gráficos dinámicos

## Contenido del repositorio

```
├── Datasets/
│   ├── G4_TravelBooking_Clientes.xlsx    # Origen: clientes (sin procesar)
│   ├── G4_TravelBooking_Productos.csv    # Origen: productos (sin procesar)
│   └── G4_TravelBooking_Ventas.json      # Origen: ventas (sin procesar)
├── Analisis_de_TravelBooking.xlsx        # Archivo final con modelo, tablas dinámicas y dashboard
└── README.md
```

## Autoras

Taisiia Horobets, Yelyzaveta Horobets — Proyecto realizado como práctica del curso de Data Analyst + IA Aplicada.
