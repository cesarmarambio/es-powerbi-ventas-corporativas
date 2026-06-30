# Dashboard de Rendimiento de Ventas Corporativas

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](#)
[![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](#)
[![Data Engineering](https://img.shields.io/badge/Data_Engineering-2596be?style=for-the-badge)](#)

> **[Ver el Dashboard Interactivo en mi Portafolio](https://intelidatos.cl/portafolio/)**

## Resumen del Proyecto
Una solución de Inteligencia de Negocios robusta y de nivel empresarial diseñada para la Gerencia Comercial. Este dashboard proporciona visibilidad profunda sobre el rendimiento geográfico, la rentabilidad de los productos y la productividad del equipo de ventas, utilizando datos históricos para el cálculo de métricas interanuales y KPIs.

## Arquitectura Técnica
Este proyecto trasciende el uso de un simple archivo .pbix, adoptando las mejores prácticas de ingeniería de software aplicadas a Business Intelligence:

* **Control de Versiones:** Guardado en el formato moderno Power BI Project (.pbip) utilizando el Lenguaje de Definición de Modelo Tabular (TMDL). Esto permite un seguimiento granular de versiones y preparación para flujos CI/CD.
* **Modelado de Datos:** Implementación estricta de Esquema en Estrella para asegurar un rendimiento óptimo en las consultas y mantener la integridad referencial.
* **Inteligencia de Tiempo y Grupos de Cálculo:** Cuenta con una dimensión de tiempo (`di_tiempo`) generada dinámicamente mediante DAX y utiliza Calculation Groups para optimizar la creación de métricas iterativas.
* **Seguridad y Variables de Entorno:** Las rutas de los orígenes de datos están abstraídas mediante parámetros de Power Query (`CSV_DIR`), protegiendo los entornos locales y facilitando el paso a producción. La cultura de las consultas de origen está configurada específicamente para la región (`es-CL`).

## Esquema de Datos y Tipos
El modelo semántico espera la siguiente estructura de archivos planos como origen de datos. Es vital respetar los tipos de datos indicados para no quebrar las relaciones del modelo:

* **di_producto.csv:** * `product_id` (Entero)
  * `product_name` (Texto)
  * `product_cat` (Texto)
  * `short_name` (Texto)

* **di_vendedor.csv:** * `seller_id` (Entero)
  * `seller_name` (Texto)

* **di_ciudad.csv:** * `city_id` (Entero)
  * `region_id` (Entero)
  * `city_name` (Texto)

* **di_region.csv:** * `region_id` (Entero)
  * `region_sort` (Entero)
  * `region_name` (Texto)
  * `short_name` (Texto)

* **di_cliente.csv:** * `client_id` (Entero)
  * `client_name` (Texto)
  * `client_segment` (Texto)

* **fa_ventas.csv:** * `city_id` (Entero)
  * `client_id` (Entero)
  * `fecha_id` (Fecha)
  * `product_id` (Entero)
  * `sale_amount` (Decimal)
  * `sale_quantity` (Entero)
  * `sell_id` (Entero)
  * `seller_id` (Entero)

*Nota: La dimensión di_tiempo es calculada internamente en DAX y no requiere origen externo.*

## Instrucciones de Ejecución Local
Para clonar este repositorio y ejecutarlo en una máquina local:

1. Clona el repositorio: `git clone https://github.com/cesarmarambio/es-powerbi-ventas-corporativas.git`
2. Abre el archivo principal `.pbip` utilizando Power BI Desktop.
3. Ingresa al **Editor de Power Query** (Transformar Datos).
4. Actualiza el valor del parámetro `CSV_DIR` para que apunte a la ruta de tu carpeta local que contiene los archivos CSV estructurados.
5. Aplica los cambios y actualiza el modelo semántico.

---
*Desarrollado por **César Marambio** | Data Engineer & BI Specialist*