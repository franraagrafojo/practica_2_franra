# Plantilla de KPIs de planta — noviembre de 2026

Datos ficticios para una fábrica de componentes mecatrónicos, con 30 registros diarios, tres productos y dos líneas. Incluye producción total, buenas, retrabajo, scrap, paradas, energía, incidencias y fórmulas diarias para disponibilidad, rendimiento, calidad, OEE, FPY y cumplimiento del plan.

## Importar a Google Sheets

1. Descarga `datos_planta_noviembre_2026.csv` y `resumen_kpis_noviembre_2026.csv` desde este repositorio.
2. En Google Sheets, crea un libro e importa el primer CSV como una hoja. Ponle a esa pestaña el nombre exacto **Datos**.
3. Importa el segundo CSV como una hoja nueva y llámala **Resumen**. Las fórmulas del resumen hacen referencia a la pestaña `Datos`.
4. Si el asistente de importación pregunta, selecciona **coma** como separador y activa la conversión de texto a números y fórmulas.
5. Formatea las columnas que terminan en `_pct` y la columna OEE como valores de 0 a 100. No multipliques de nuevo por 100.

## Usar con Google Data Studio (Looker Studio)

Google Data Studio ahora se llama **Looker Studio**. La forma recomendada de conectar estos datos es mediante Google Sheets:

1. Completa la importación anterior y comprueba que las pestañas se llaman exactamente **Datos** y **Resumen**.
2. En Looker Studio, crea un informe y elige **Añadir datos** → **Google Sheets**.
3. Selecciona el libro y conecta primero la pestaña **Datos**. Activa la primera fila como encabezados y comprueba que el rango incluya todas las filas; permite que Looker Studio detecte los tipos de campo.
4. Revisa los tipos en la fuente de datos: `fecha` debe ser **Fecha**; nombres de producto y línea, **Texto**; cantidades, minutos, energía y demás medidas, **Número**. Si `fecha` aparece como texto, corrige el formato en Sheets y actualiza la fuente de datos.
5. Para informes mensuales o tarjetas agregadas, conecta también la pestaña **Resumen** como una fuente independiente. Usa **Datos** para gráficos diarios y filtros por fecha, producto o línea. Evita combinar ambas pestañas en una misma tabla si no necesitas una combinación explícita.
6. Si actualizas los datos o las columnas, actualiza los campos de la fuente en Looker Studio. Comparte el informe y el libro de Sheets con los permisos adecuados para que los lectores puedan acceder a los datos.

### Porcentajes y agregaciones

Los campos `_pct` y OEE están calculados en escala de 0 a 100. Looker Studio suele mostrar los porcentajes como valores decimales (por ejemplo, `0,95` como `95 %`); por eso, **no marques directamente estos campos como tipo Porcentaje**, pues se mostrarían multiplicados por 100. Puedes dejarlos como números y añadir el sufijo `%` al formato visual, o crear campos calculados divididos por 100 y configurar esos campos como porcentaje.

Para un KPI mensual, no uses el promedio simple de los porcentajes diarios. Calcula las razones a partir de sus totales: disponibilidad = suma de minutos de operación / suma de minutos planificados; rendimiento = suma de producción total × ciclo ideal / (suma de minutos de operación × 60); calidad = suma de piezas buenas / suma de producción total; y OEE = disponibilidad × rendimiento × calidad. Si el ciclo ideal varía entre registros, calcula el numerador como suma de producción total × ciclo ideal. Revisa que la agregación de cada campo en Looker Studio coincida con su significado (por ejemplo, suma para cantidades y minutos, no suma para porcentajes).

## Definiciones

- **Disponibilidad** = minutos de operación / minutos planificados.
- **Rendimiento** = producción total × ciclo ideal / (minutos de operación × 60).
- **Calidad** = piezas buenas / producción total.
- **OEE** = disponibilidad × rendimiento × calidad. El OEE mensual pondera las cantidades y el tiempo del mes; no es el promedio simple de los OEE diarios.
- **Piezas a retrabajar** y **scrap** son categorías distintas; buenas + retrabajo + scrap = unidades totales.
- **FPY** (First Pass Yield) se presenta como piezas buenas / unidades totales.

El calendario incluye producción todos los días como supuesto de operación ficticio. Ajusta turnos, metas, tiempos, ciclo ideal y volúmenes según el escenario que quieras modelar.
