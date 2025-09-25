# 6. Preguntas #
### Cuantos registros fueron descartados? ###
Registros en bronce: 1000  
Registros en silver: 743  
Se han descartado 257 
### Analiza qué errores predominaban: fechas, nulos, cantidades no numéricas, etc. ###
TRY_TO_DATE no es fecha: 90  
ID_CUSTOMER vacio: 43  
ID_PART vacio: 0  
QTY_ORDER no es numero: 56  
AMT_TOTAL no es numero: 92  
### Documenta qué validaciones has aplicado en Silver ###
Hemos validado lo siguiente:
- Que TRY_TO_DATE sea una fecha
- Que ID_CUSTOMER contenga datos
- Que ID_PART contenga datos
- Que QTY_ORDERED sea un numero
- Que AMT_TOTAL sea un numero
### Diseña un posible paso hacia Gold: ¿quieres resumir pedidos por cliente? ¿segmentar por fecha?
<pre>
// posible gold para resumir por cliente
  CREATE OR REPLACE TABLE G_ORDERS_GROUPED AS
  SELECT
  ID_CUSTOMER,
  COUNT(DISTINCT ID_ORDER) AS NUM_ORDERS,
  SUM(QTY_ORDERED) AS TOTAL_QTY,
  SUM(AMT_TOTAL) AS TOTAL_AMOUNT
  FROM S_ORDERS_CLEAN
  GROUP BY ID_CUSTOMER;
  </pre>
