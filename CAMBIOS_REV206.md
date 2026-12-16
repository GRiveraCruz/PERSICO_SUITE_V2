# rev206 — API para la Terminal de Almacén

La Suite atiende a la nueva aplicación local **Terminal de Almacén** (paquete aparte,
`terminal-almacen_v1.0.zip`), instalada en la PC del almacén.

## Variables (Railway)
- `ALMACEN_TERMINAL_KEY` (obligatoria): clave compartida con la terminal (encabezado `X-Almacen-Key`).
- `ALMACEN_TERMINAL_PUESTOS` (opcional): quién es personal de almacén (texto contenido en el puesto o
  el área de Control de Personal). Por omisión `ALMAC`. Varios separados por coma; `*` = todos.
- `ALMACEN_TERMINAL_CONSUMIBLES=1` (opcional): habilita las salidas de consumibles (catálogo CN).
- El PIN se valida igual que el kiosco: HMAC con `KIOSCO_PIN_SECRET` o, si no existe, `ATTENDANCE_SYNC_KEY`.
- Requiere PostgreSQL (los PIN y el personal viven en la base).

## Rutas `/api/almacen-terminal/*` (sin sesión de la Suite; con la llave)
- `POST login` — PIN del kiosco → trabajador (tid, nombre, puesto, área, si es de almacén).
- `GET jobs` — Jobs con material apartado disponible y/o piezas de manufactura (y los WIP).
- `GET materiales?job=` — lo disponible para salida del Job (ingresos + reasignado − salidas pendientes y
  surtidas), clasificado en eléctrico / mecánico / servicios / sin clasificar (por código de catálogo
  CE/CM/CS o por No. de parte en los catálogos), piezas de manufactura (Normal / Mirror) y consumibles.
- `POST salida` — crea la salida (WO-…) con el trabajador como solicitante; **la Suite revisa lo
  disponible** dentro del candado (antes solo lo limitaba la pantalla). Guarda `origen_registro`,
  `terminal`, `solicitante_tid` y `notas`.
- `POST salida/<id>/confirmar` — PIN de personal de almacén → la salida queda Surtida (descuenta Apartados
  / Almacén de Piezas de Manufactura). Guarda `surtido_tid` y `surtido_en`.
- `GET salidas?job=` — historial de salidas del Job (persona, fecha, contenido, estatus, quién entregó).
- `GET oc?q=` y `POST ingreso` — ingreso por Orden de Compra (búsqueda por No. de PO o de SAE), solo
  personal de almacén; mismas validaciones que *Ingreso por OC* (no más de lo comprado, manufactura, USD).
- `GET ingresos?po=` — ingresos de una OC.
- Los correos `salida_generada` y `salida_surtida` se envían igual que desde la Suite.

## Cambios internos
- `POST /api/salida`, `POST /api/salida/<id>/surtir` y `POST /api/ingreso` ahora usan funciones
  comunes (`_salida_crear`, `_salida_surtir`, `_ingreso_crear`); su comportamiento en la Suite no cambia.
- Salidas con renglones `origen: "consumible"`: no cuentan contra Apartados ni contra la disponibilidad.
