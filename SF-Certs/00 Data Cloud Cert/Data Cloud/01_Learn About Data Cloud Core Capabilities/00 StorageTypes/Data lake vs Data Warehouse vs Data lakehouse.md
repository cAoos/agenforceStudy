| Característica                | **Data Warehouse**                        | **Data Lake**                                  | **Data Lakehouse**                                 |
| ----------------------------- | ----------------------------------------- | ---------------------------------------------- | -------------------------------------------------- |
| **Tipo de datos**             | Estructurados                             | Estructurados, semiestructurados y no estruct. | Todos los tipos de datos                           |
| **Formato de almacenamiento** | Tablas relacionales (SQL)                 | Archivos crudos (CSV, JSON, imágenes, etc.)    | Archivos crudos + soporte para tablas              |
| **Esquema**                   | Schema-on-write                           | Schema-on-read                                 | Combina ambos: schema-on-read + schema-on-write    |
| **Costo**                     | Alto (almacenamiento y procesamiento)     | Bajo (almacenamiento más económico)            | Medio (optimiza almacenamiento y procesamiento)    |
| **Velocidad de análisis**     | Alta (optimizado para consultas)          | Baja (requiere procesamiento previo)           | Alta (optimizado como un warehouse)                |
| **Flexibilidad**              | Baja (estructurado y controlado)          | Alta (datos en cualquier forma)                | Alta (estructura flexible con gobernanza)          |
| **Gobernanza y control**      | Alta (datos bien definidos)               | Baja (difícil control de calidad)              | Alta (estructura y control mejorado)               |
| **Usuarios objetivo**         | Analistas de negocio, BI                  | Científicos de datos, ingenieros de datos      | Ambos perfiles (BI + Ciencia de Datos)             |
| **Ejemplos de uso**           | Reportes, dashboards, KPIs                | Machine Learning, almacenamiento masivo        | BI + ML + dashboards en una misma plataforma       |
| **Tecnologías comunes**       | Snowflake, Redshift, BigQuery, SQL Server | Hadoop, Amazon S3, Azure Data Lake             | Databricks, Delta Lake, Snowflake (Lakehouse mode) |

### ¿Por qué son conceptos diferentes?

- **Data Warehouse** fue creado para análisis estructurado, con datos limpios y precisos.
- **Data Lake** surge con el auge del Big Data para guardar grandes volúmenes de información sin importar su formato.
- **Data Lakehouse** aparece como evolución de ambos, buscando la **versatilidad del Data Lake** con el **rendimiento y control del Warehouse**.