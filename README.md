# BonkAnalytics-SQL-S6

Repositorio correspondiente al encargo individual de la **Experiencia 2 – Semana 6** de la asignatura **Consulta de Bases de Datos**, desarrollado sobre Oracle Cloud / Oracle SQL Developer para el caso de negocio **BANK OF BONK**.

---

### Estructura del Repositorio
* `PRY2205_Exp2_S6_Actividad.sql`: Script SQL completo con las sentencias de consulta compuesta, inserción masiva, actualización correlacionada y verificación transaccional.

---

### Resumen Técnico de Casos Implementados

1. **Caso 1 – Reportería de Clientes (Operadores SET y Subconsultas):**
   * Identificación dinámica de tarjetas BCARD activas durante el año calendario anterior (`EXTRACT(YEAR FROM SYSDATE) - 1`).
   * Uso de subconsulta con operador de conjunto **`INTERSECT`** para filtrar simultáneamente tarjetas con una cantidad mínima paramétrica de transacciones (`&min_transacciones`) y operaciones de *Avance* o *Súper Avance en Efectivo*.
   * Clasificación geográfica por macrozona (`Zona Norte`, `Zona Centro`, `Zona Sur`), cálculo de porcentaje de disponibilidad controlando división por cero (`NULLIF`) y ordenamiento multinivel.

2. **Caso 2 – Resumen de Compra (DML `INSERT` con Agregación y Joins):**
   * Carga consolidada en la tabla `RESUMEN_COMPRA_AVANCE_PUNTOS` para clientes inscritos en los últimos 10 años calendario anteriores al año en curso.
   * Uso de `LEFT JOIN` para incluir clientes con tarjeta BCARD sin movimientos en el período analizado (asignando `$0` y categoría `SIN CATEGORIA`).
   * Categorización dinámica por tramos de gasto acumulado (`SIN CATEGORIA`, `BRONCE`, `PLATA`, `SILVER`, `GOLD`, `PLATINUM`) y confirmación de transacción mediante `COMMIT`.

3. **Caso 3 – Cálculo de Puntos (DML `UPDATE` con Subconsulta Correlacionada):**
   * Actualización de la columna `PUNTOS` aplicando la regla de fidelización (**250 puntos por cada $10.000 acumulados**, redondeados a entero).
   * Cálculo ejecutado mediante **subconsulta correlacionada** en la cláusula `SET`, restringiendo el beneficio mediante subconsulta en `WHERE` exclusivamente a clientes categorizados con al menos una tarjeta BCARD cuyo cupo de compra sea igual o superior a `$1.000.000`.
