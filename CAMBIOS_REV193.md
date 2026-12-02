# REV193 — Orden de compra: fecha estimada de entrega y folios de cotización de referencia

## Nuevos campos al generar una OC
- **Fecha estimada de entrega** (fecha). Opcional.
- **Folio(s) de cotización de referencia** — uno o varios:
  - **A mano:** escribe el folio y presiona Enter o «＋ Agregar»; se pueden pegar varios separados por coma.
  - **✍ De solicitudes de firma:** lista de solicitudes del Portal de firmas (folio SF, folio de cotización, proveedor,
    Job, concepto, monto y estatus) con casillas para elegir varias. Filtro por texto, «Solo Job …» (el Job de la OC,
    marcado por omisión) y «Solo autorizadas». Las canceladas no aparecen.
  - Cada folio se muestra como etiqueta y se quita con ×. Los ligados a una solicitud muestran su SF.
  - No se repiten folios (mayúsculas/minúsculas iguales).

## Dónde aparecen
- PDF de la OC (barra de datos): «Entrega estimada» y «Cotización(es) de referencia» (con el SF entre paréntesis).
- Correo al proveedor y aviso interno «Orden de compra emitida».
- Lista de Purchase Orders: debajo del número de PO (Cot. … · Entrega …) y el buscador encuentra la OC por folio de cotización.

## Técnico
- `POST /api/gpo`: `fecha_entrega_estimada` (AAAA-MM-DD) y `cotizaciones_ref` ([{folio, solicitud_firma}] o textos).
- `GET /api/gpo/folios-firmas`: solicitudes del portal de firmas para el selector (permiso de OC).
- Se guardan en la OC y en sus renglones de Purchase Orders.
