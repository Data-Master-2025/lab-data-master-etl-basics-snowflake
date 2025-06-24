![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# Lab Completo | Fundamentos de ETL en Snowflake 

<!-- (Módulo 1) -->

## 🎯 Objetivo

Este laboratorio tiene como objetivo comprender de forma aplicada los fundamentos del proceso ETL (Extract, Transform, Load), su importancia en la arquitectura moderna de datos, la diferencia con ELT, y cómo se lleva a cabo en Snowflake utilizando la arquitectura Medallion (Bronze ➝ Silver ➝ Gold).

## Requisitos

* Haz un ***fork*** de este repositorio.
* Clona este repositorio.

## Entrega

- Haz Commit y Push
- Crea un Pull Request (PR)
- Copia el enlace a tu PR (con tu solución) y pégalo en el campo de entrega del portal del estudiante – solo así se considerará entregado el lab

## 📚 1. ¿Qué es ETL?

**ETL** (Extract, Transform, Load) es un proceso central en la ingeniería de datos que permite mover y transformar datos desde diversas fuentes hacia un sistema destino, generalmente un Data Warehouse como Snowflake.

- **Extract (Extracción)**: Obtener datos desde sistemas fuente (ERP, CRM, sensores, etc.).
- **Transform (Transformación)**: Aplicar limpieza, normalización, reglas de negocio.
- **Load (Carga)**: Insertar los datos en un destino optimizado para análisis (Silver o Gold).

## 🔄 2. Diferencia entre ETL y ELT

| Característica | ETL Tradicional | ELT Moderno (Snowflake) |
| --- | --- | --- |
| Transformación | Se hace fuera del DWH | Se hace dentro del DWH |
| Orden | Extraer ➝ Transformar ➝ Cargar | Extraer ➝ Cargar ➝ Transformar |
| Uso | Sistemas legacy, on-premise | Arquitecturas cloud modernas |
| Ejemplo | SSIS, Talend | Snowflake, BigQuery, Redshift |

## 🛠️ 3. Herramientas comunes de ETL

- **Apache NiFi**: procesamiento visual de flujos de datos.
- **Talend / Informatica**: herramientas empresariales.
- **Airbyte / Fivetran**: ELT automatizado.
- **Apache Airflow**: orquestación de pipelines.
- **DBT (Data Build Tool)**: transformación declarativa dentro de DWH.
- **Snowflake**: permite ingestión y transformación mediante SQL y procedimientos.

## 🧱 4. Diseño de Dataset Simulado (Bronze)

> Usaremos el archivo [`B_ORDERS_RAW.csv`](./B_ORDERS_RAW.csv) con 1000 pedidos simulados que contienen:
> 
> - errores tipográficos,
> - fechas inválidas,
> - datos nulos,
> - tipos incorrectos.

### 📄 Columnas

| Columna | Descripción | Tipo Original |
| --- | --- | --- |
| ID_ORDER | Identificador del pedido | STRING |
| DTE_ORDER | Fecha del pedido (puede ser inválida) | STRING |
| ID_CUSTOMER | ID del cliente | STRING |
| ID_PART | ID del recambio | STRING |
| QTY_ORDERED | Cantidad pedida | STRING |
| AMT_TOTAL | Importe total | STRING |

## 🧼 5. Proceso ETL - Bronze ➝ Silver

### 🛢️ Bronze: Carga del archivo como está

```sql
CREATE OR REPLACE TABLE DEV_BRONZE_DB.B_LEGACY_ERP.B_ORDERS_RAW (
  ID_ORDER STRING,
  DTE_ORDER STRING,
  ID_CUSTOMER STRING,
  ID_PART STRING,
  QTY_ORDERED STRING,
  AMT_TOTAL STRING
);
```

### 🧼 Silver: Limpieza y validación

```sql
CREATE OR REPLACE TABLE DEV_SILVER_DB.S_SUPPLY_CHAIN.S_ORDERS_CLEAN AS
SELECT
  ID_ORDER,
  TRY_TO_DATE(DTE_ORDER, 'YYYY-MM-DD') AS DTE_ORDER,
  ID_CUSTOMER,
  ID_PART,
  TRY_TO_NUMBER(QTY_ORDERED) AS QTY_ORDERED,
  TRY_TO_NUMBER(AMT_TOTAL) AS AMT_TOTAL
FROM DEV_BRONZE_DB.B_LEGACY_ERP.B_ORDERS_RAW
WHERE 
  TRY_TO_DATE(DTE_ORDER, 'YYYY-MM-DD') IS NOT NULL
  AND ID_CUSTOMER IS NOT NULL
  AND ID_PART IS NOT NULL
  AND IS_NUMBER(QTY_ORDERED)
  AND IS_NUMBER(AMT_TOTAL);
```

## 🧠 6. Ejercicio

1. Identifica cuántos registros han sido descartados.
2. Analiza qué errores predominaban: fechas, nulos, cantidades no numéricas, etc.
3. Documenta qué validaciones has aplicado en Silver.
4. Diseña un posible paso hacia Gold: ¿quieres resumir pedidos por cliente? ¿segmentar por fecha?

## 🗃️ 7. Buenas prácticas en ETL

- **Ingestar sin transformar en Bronze**.
- **Usar prefijos estándar en columnas: `ID_`, `QTY_`, `DTE_`, `AMT_`...**.
- **Aplicar estandarizaciones en Silver**.
- **Evitar columnas con múltiples significados o formatos**.
- **Usar TRY_TO_ funciones en Snowflake para evitar errores de tipo**.
- **Auditar cargas: campos `AUD_TST_LOAD`, `AUD_USR_LOAD`**.

## Entregables

Dentro de tu repositorio forkeado, asegúrate de incluir los siguientes archivos:

* `bronze.sql` – Script con la creación de la tabla Bronze (`B_ORDERS_RAW`) y la carga del archivo `.csv`
* `silver.sql` – Script con la limpieza y validación de datos para la tabla Silver (`S_ORDERS_CLEAN`)
* `lab-notes.md` – Documento con una breve explicación que incluya:
  * Respuestas al ejercicio del punto 6 del lab:
    * Cuántos registros fueron descartados
    * Qué errores predominaban (fechas, nulos, valores no numéricos, etc.)
    * Qué validaciones se aplicaron en Silver
    * Una propuesta de paso hacia Gold (resumen por cliente, fecha, etc.)
* *(Opcional)* Captura de pantalla del resultado final de la tabla Silver

## 🏁 Conclusión

Has simulado un proceso ETL completo, desde un archivo crudo con errores (Bronze) hasta una tabla validada y tipada (Silver), usando buenas prácticas de nomenclatura y calidad de datos. Esta base es esencial para avanzar hacia modelos más complejos (Gold) y analítica avanzada.

- 📁 Archivo original usado: `B_ORDERS_RAW.csv`  
- 📂 Capas utilizadas: `DEV_BRONZE_DB`, `DEV_SILVER_DB`  
- 🔍 Dominio: `SUPPLY_CHAIN`  
- 🧩 Proyecto SQLDBM: `S_SUPPLY_CHAIN`