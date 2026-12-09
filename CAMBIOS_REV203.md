# REV203 — Purchase Orders: Excel por Job

Mismo reporte que «Excel por Job» de Work Hours, ahora en **Purchase Orders**.

## Cómo se usa
- Botón **⬇ Excel por Job** en la barra lateral de Purchase Orders.
- Agrega uno o varios Jobs (Enter, o pega varios separados por coma). Un Job **sin subíndice** (p. ej. `689`)
  incluye todos sus subíndices (689-00, 689-01…).
- Opcional: rango de fechas (por fecha del documento) e **Incluir órdenes canceladas** (por omisión no se incluyen).
- Incluye todos los años.

## Hojas del Excel
- **Resumen**: por Job — cliente, descripción, estatus, PM, número de POs, renglones, proveedores, **total USD**,
  **recepcionado USD**, **por recibir USD**, total MXN, primera y última PO. Fila de totales.
- **Por proveedor**, **Por mes** y **Por estatus**: matrices en USD (filas) × Job (columnas), con totales.
- **Detalle**: cada renglón — Job, entregar a, PO, fecha, proveedor, no. de parte, descripción, cantidad, precio,
  moneda, subtotal, tipo de cambio, subtotal USD y MXN, estatus, fecha de recepción, entrega estimada, PO SAE, CPO y
  cotización de referencia. Con filtros.

## Notas
- La conversión a USD es la misma de la vista USD de Purchase Orders (tipo de cambio del día de recepción o del
  documento). Si un renglón en MXN no tiene tipo de cambio, se avisa en el Resumen.
- Permiso: ver Purchase Orders.
- `GET /api/po/excel-jobs?jobs=&desde=&hasta=&canceladas=1`.
