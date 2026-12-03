# REV194 — Centros de costo: las horas de Work Hours se reflejan en el balance

## Problema
El balance del centro de costo tomaba las horas **solo del kiosco en vivo**. Las horas registradas en **Work Hours** con
el Work Code del centro de costo (capturadas, importadas o exportadas desde Control de Horas) no aparecían.

## Corrección
- Las horas del centro de costo salen ahora de **Work Hours**, igual que en el reporte por Job:
  - **Directas:** registros con Work Code igual al centro de costo (coincidencia exacta: CC4 no toma CC40).
  - **ADMIN del personal asignado:** registros ADMIN de los trabajadores asignados al centro de costo.
- **Costo:** el costo por hora del registro (Sueldos y Salarios, cuando viene de Control de Horas); si no trae, la tarifa
  de Hourly Rates del año. Los trabajadores con horas sin costo se marcan «sin tarifa».
- Horas del kiosco **aún no exportadas** a Work Hours: se muestran como aviso (⏳ … h pendientes) y no suman al balance
  hasta exportarlas en Control de Horas — así no se cuentan dos veces.
- Aplica al detalle del centro de costo y al resumen de todos los centros.
