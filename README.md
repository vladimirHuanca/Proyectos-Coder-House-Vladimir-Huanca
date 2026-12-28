
> --##############----Preentrega Proyectos Coder House----##############--

# RetailPro — Consultas SQL sobre Ventas_Tech_DB (Módulos 3 a 5)

Proyecto de la certificación **Data Analyst**. Construye en SQL Server la base `Ventas_Tech_DB` de **TechStore** (una cadena de tiendas de tecnología) y responde preguntas de negocio con consultas de agregación y JOINs.

**Autor:** Vladimir Nicolas Huanca Grimaldes

## Contenido del repositorio

```
repositorio/
├── M3/
    └──ventas_tech_db.sql
├── M4/
    └──m4_consultas_negocio.sql
├── README.md
└── RetailPro/
    ├── ventas_tech_db.sql         (M3)
    ├── m4_consultas_negocio.sql   (M4)
    ├── m5_consultas_joins.sql     (M5)
    └── evidencias/                (capturas de SSMS)
```

| Módulo | Archivo | Qué contiene |
|---|---|---|
| M3 | `ventas_tech_db.sql` | Crea la base y 4 tablas normalizadas (`categorias`, `clientes`, `productos`, `ventas`) con PK y FK, carga 25 registros y valida las cargas. Es repetible. |
| M4 | `m4_consultas_negocio.sql` | 4 consultas de agregación (resumen mensual, ranking de productos, clientes recurrentes, productos contra el promedio) y un bloque con 3 hallazgos. |
| M5 | `m5_consultas_joins.sql` | 4 consultas con JOINs y `UNION ALL` (vista base, clientes sin ventas, productos sin ventas, consolidado por período), cada una con propósito y hallazgo. |

## Requisitos

- SQL Server 2016 o superior (por `DROP TABLE IF EXISTS`)
- SQL Server Management Studio (SSMS)

## Cómo ejecutar

Abrí cada archivo en SSMS y ejecutalo completo (**F5**), en este orden:

1. **`ventas_tech_db.sql`**: crea la base `Ventas_Tech_DB` si no existe, elimina las tablas en orden inverso a sus dependencias, las crea, carga los datos y corre 4 consultas de validación. Se puede ejecutar varias veces seguidas sin errores.
2. **`m4_consultas_negocio.sql`**: empieza con `USE Ventas_Tech_DB;`.
3. **`m5_consultas_joins.sql`**: empieza con `USE Ventas_Tech_DB;`.

Los scripts de M4 y M5 trabajan sobre las tablas que crea M3, por eso M3 se ejecuta primero.

## Resultados esperados

Con los datos de M3, cada script debe devolver esto.

### M3 — Validación

| Consulta | Filas esperadas |
|---|---|
| `SELECT * FROM categorias` | 4 |
| `SELECT * FROM clientes` | 5 |
| `SELECT * FROM productos` | 6 |
| `SELECT * FROM ventas` | 10 |

### M4 — Consultas de negocio

**Consulta 1 — Resumen mensual**

| mes | total_facturado | cantidad_pedidos | ticket_promedio |
|---|---|---|---|
| 3 | 6444.00 | 10 | 644.40 |

**Consulta 2 — Top 5 de productos**

| id_producto | unidades_vendidas | total_facturado |
|---|---|---|
| 1 | 3 | 3600.00 |
| 3 | 3 | 1350.00 |
| 5 | 3 | 390.00 |
| 6 | 4 | 380.00 |
| 2 | 13 | 364.00 |

**Consulta 3 — Clientes recurrentes**

| id_cliente | cantidad_pedidos | total_gastado |
|---|---|---|
| 1 | 2 | 2640.00 |
| 5 | 2 | 2100.00 |
| 3 | 2 | 674.00 |
| 2 | 2 | 520.00 |
| 4 | 2 | 510.00 |

**Consulta 4 — Productos por encima o por debajo del promedio** (el promedio de facturación por producto es 1074.00)

| id_producto | total_facturado | comparacion_promedio |
|---|---|---|
| 1 | 3600.00 | Por encima |
| 3 | 1350.00 | Por encima |
| 5 | 390.00 | Por debajo |
| 6 | 380.00 | Por debajo |
| 2 | 364.00 | Por debajo |
| 4 | 360.00 | Por debajo |

### M5 — Consultas con JOINs

**Consulta 1 — Vista base (10 filas, suma de `total_venta` = 6444.00)**

| fecha_venta | id_cliente | nombre_cliente | ciudad_cliente | nombre_producto | categoria_producto | cantidad | precio_unitario | total_venta |
|---|---|---|---|---|---|---|---|---|
| 2024-03-05 | 1 | María López | Buenos Aires | Laptop Pro 15 | Computación | 2 | 1200.00 | 2400.00 |
| 2024-03-06 | 2 | Carlos Ruiz | Córdoba | Mouse Inalámbrico | Accesorios | 5 | 28.00 | 140.00 |
| 2024-03-07 | 3 | Ana Gómez | Rosario | Monitor 4K 27 | Computación | 1 | 450.00 | 450.00 |
| 2024-03-08 | 1 | María López | Buenos Aires | Auriculares BT Pro | Audio | 2 | 120.00 | 240.00 |
| 2024-03-10 | 4 | Pedro Sanz | Mendoza | SSD Externo 1TB | Almacenamiento | 3 | 130.00 | 390.00 |
| 2024-03-11 | 2 | Carlos Ruiz | Córdoba | Teclado Mecánico | Accesorios | 4 | 95.00 | 380.00 |
| 2024-03-12 | 5 | Laura Torres | Tucumán | Laptop Pro 15 | Computación | 1 | 1200.00 | 1200.00 |
| 2024-03-13 | 3 | Ana Gómez | Rosario | Mouse Inalámbrico | Accesorios | 8 | 28.00 | 224.00 |
| 2024-03-14 | 4 | Pedro Sanz | Mendoza | Auriculares BT Pro | Audio | 1 | 120.00 | 120.00 |
| 2024-03-15 | 5 | Laura Torres | Tucumán | Monitor 4K 27 | Computación | 2 | 450.00 | 900.00 |

**Consulta 2 — Clientes sin ventas:** 0 filas (los 5 clientes compraron al menos una vez).

**Consulta 3 — Productos sin ventas:** 0 filas (los 6 productos tuvieron al menos una venta).

**Consulta 4 — Consolidado por período**

| canal | cantidad_ventas | total_canal |
|---|---|---|
| Del 05 al 10 de marzo | 5 | 3620.00 |
| Del 11 al 15 de marzo | 5 | 2824.00 |

## Cumplimiento de la consigna

| Módulo | Requisito | Dónde se verifica |
|---|---|---|
| M3 | Script con 4 secciones (DROP, CREATE, INSERT, VALIDACIÓN) | Comentarios `SECCIÓN 1` a `SECCIÓN 4` en `ventas_tech_db.sql` |
| M3 | Repetible | `IF DB_ID(...) IS NULL` y `DROP TABLE IF EXISTS` en orden inverso a las dependencias |
| M3 | PK en las 4 tablas y FK en `productos` y `ventas` | Sección 2 del script |
| M3 | Precios en `DECIMAL(10,2)`, nunca `FLOAT` | `precio` y `precio_unitario` |
| M3 | 25 registros y validación 4 / 5 / 6 / 10 | Sección 3 y sección 4, tabla de resultados de M3 |
| M4 | 4 consultas con alias en español y `MONTH()`, `TOP 5`, `HAVING`, `WITH` + `CASE WHEN` | `m4_consultas_negocio.sql` |
| M4 | Bloque de 3 hallazgos al final | Final de `m4_consultas_negocio.sql` |
| M5 | `INNER JOIN` de 4 tablas, `LEFT JOIN ... IS NULL` y `UNION ALL` con `GROUP BY` | `m5_consultas_joins.sql` |
| M5 | Comentario de propósito antes y `-- Hallazgo:` después de cada consulta | `m5_consultas_joins.sql` |

## Notas

- **Motor:** SQL Server. Los scripts usan `TOP` y `MONTH()`; en PostgreSQL o MySQL habría que usar `LIMIT` y `EXTRACT(MONTH FROM fecha_venta)`.
- **Alcance de los datos:** las 10 ventas son de un único mes (marzo de 2024). Por eso el resumen mensual de M4 tiene una sola fila y las consultas 2 y 3 de M5 devuelven 0 filas; es lo esperado con estos datos.
