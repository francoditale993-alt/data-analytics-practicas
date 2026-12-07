# 🛒 Proyecto RetailPro - Análisis de Datos y SQL

Este repositorio contiene la documentación y los scripts SQL desarrollados para el proyecto **RetailPro** (cursada de Data Analytics en Coderhouse), integrando la creación de la base de datos, uniones relacionales y consultas de negocio.

## 🛠️ Herramientas y Tecnologías Utilizadas
* **Base de Datos:** SQL Server / T-SQL (SQL Server Express)
* **Entorno de Desarrollo:** SQL Server Management Studio (SSMS)
* **Visualización / BI:** Power BI Desktop
* **Control de Versiones:** Git & GitHub

## 📂 Archivos del Repositorio

| Archivo | Módulo / Categoría | Descripción |
| :--- | :--- | :--- |
| `ventas_tech_db.sql` | Base de Datos | Script de creación de la base de datos `Ventas_Tech_DB`, tablas dimensionales (`clientes`, `productos`, `categorias`) y tabla de hechos (`ventas`). |
| `m5_consultas_joins.sql` | Módulo 5 | Consultas de integración relacional mediante `INNER JOIN` para consolidar la vista base del modelo. |
| `m4_consultas_negocio.sql` | Módulo 4 | Consultas analíticas para extraer métricas clave: resumen ejecutivo mensual, ranking de productos y clientes recurrentes. |

## 🚀 Cómo Ejecutar los Scripts SQL
1. Clonar este repositorio o descargar los archivos `.sql`.
2. Abrir **SQL Server Management Studio (SSMS)** conectado a tu instancia local.
3. Ejecutar los scripts en el siguiente orden estricto para respetar las dependencias:
   1. `ventas_tech_db.sql` (crea la estructura y carga los registros).
   2. `m5_consultas_joins.sql` (genera las vistas unificadas).
   3. `m4_consultas_negocio.sql` (ejecuta los reportes de negocio).
