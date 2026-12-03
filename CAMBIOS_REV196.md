# REV196 — Revocar venta registrada y asignación (awarded) de una cotización

## Qué hace
- Botón **↩ Revocar venta / asignación** en el panel de la cotización (visible si está asignada o con venta registrada,
  para el Administrador o quien tenga control total de Ventas / CPO).
- Antes de revocar muestra exactamente qué se deshará:
  - **Cotización:** deja de estar asignada (awarded) y sin venta registrada; vuelve a quedar abierta.
  - **Venta(s) (CPO)** creadas para la cotización: se eliminan.
  - **Jobs** creados con la venta: van a la **Papelera de Jobs** (recuperables, con su carpeta).
  - **PT / SV:** si se creó con esta venta y solo tenía esos Jobs, se elimina; si es un PT/SV existente, solo se le
    retiran los Jobs de esta venta.
  - **Configurar Proyecto:** se retiran esos Jobs (y la configuración si se queda sin Jobs).
- Pide **motivo** y **contraseña**. Queda registro en la cotización (quién, cuándo, motivo, qué se eliminó) y un respaldo
  completo de lo eliminado (catálogo `revocaciones_venta`).

## Cuándo no deja revocar
Si los Jobs ya tienen movimientos, se bloquea y dice cuáles: renglones de Purchase Orders, órdenes de compra,
Work Hours, salidas de material, órdenes de cobro (o hitos de cobro cumplidos), reasignaciones de inventario,
renglones de requisición u órdenes de producción. Hay que cancelarlos o moverlos primero.

## Técnico
- `GET /api/workflow/revocar/<q_row>` (vista previa y bloqueos) · `POST /api/workflow/revocar` {q_row, motivo, password}.
- Se identifica lo creado por la venta por el número de cotización (CPO, Jobs y PT/SV llevan `q_number`).
