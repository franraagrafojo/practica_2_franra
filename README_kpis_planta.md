# Plantilla de KPIs de planta — noviembre de 2026

Datos ficticios para una fábrica de componentes mecatrónicos, con 30 registros diarios, tres productos y dos líneas. Incluye producción total, buenas, retrabajo, scrap, paradas, energía, incidencias y fórmulas diarias para disponibilidad, rendimiento, calidad, OEE, FPY y cumplimiento del plan.

## Importar a Google Sheets

1. Descarga `datos_planta_noviembre_2026.csv` y `resumen_kpis_noviembre_2026.csv` desde este repositorio.
2. En Google Sheets, crea un libro e importa el primer CSV como una hoja. Ponle a esa pestaña el nombre exacto **Datos**.
3. Importa el segundo CSV como una hoja nueva y llámala **Resumen**. Las fórmulas del resumen hacen referencia a la pestaña `Datos`.
4. Si el asistente de importación pregunta, selecciona **coma** como separador y activa la conversión de texto a números y fórmulas.
5. Formatea las columnas que terminan en `_pct` y la columna OEE como porcentaje visual o déjalas como valores de 0 a 100 (ya están calculadas en escala porcentual; no multipliques de nuevo por 100).

## Definiciones

- **Disponibilidad** = minutos de operación / minutos planificados.
- **Rendimiento** = producción total × ciclo ideal / (minutos de operación × 60).
- **Calidad** = piezas buenas / producción total.
- **OEE** = disponibilidad × rendimiento × calidad. El OEE mensual pondera las cantidades y el tiempo del mes; no es el promedio simple de los OEE diarios.
- **Piezas a retrabajar** y **scrap** son categorías distintas; buenas + retrabajo + scrap = unidades totales.
- **FPY** (First Pass Yield) se presenta como piezas buenas / unidades totales.

El calendario incluye producción todos los días como supuesto de operación ficticio. Ajusta turnos, metas, tiempos, ciclo ideal y volúmenes según el escenario que quieras modelar.
