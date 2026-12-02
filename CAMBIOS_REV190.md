# REV190 — Requisiciones de compra: filtro y búsqueda de piezas pedidas

## Filtro dentro del BOM (barra arriba de la tabla)
- Caja de texto que filtra al escribir por: no. de parte / DETAIL#, marca, descripción, material, acabado, proveedor,
  unidad, responsable, solicitante, comprador, revisión de plano, notas, **número de OC** y **número de reasignación**.
- Varias palabras = deben aparecer todas (p. ej. `sensor omron`).
- Filtro por estatus, con la opción **«Pendiente por comprar»** (cantidad pendiente > 0, sin Cancelados ni Homologados).
  Las opciones se ajustan al BOM (Manufactura tiene sus propios estatus).
- Muestra «N de M renglón(es)»; se combina con el filtro de cambios entre cargas. Botón **Limpiar**.
- Funciona en todos los BOMs, incluido Manufactura.

## Buscar piezas pedidas (todas las requisiciones)
- Botón **🔎 Buscar piezas pedidas** en la barra superior del módulo (no hace falta elegir Job).
- Busca en todos los Jobs, con filtros por BOM, estatus (incluye «Pendiente por comprar») y Job.
- Resultados: Job y cliente, BOM, no. de parte, marca, descripción/material, pedido, pendiente, estatus, OC/reasignaciones,
  quién la solicitó y fecha. Hasta 500 renglones en pantalla (indica el total si hay más).
- Clic en un renglón → abre esa requisición en su pestaña con el filtro puesto en esa pieza.
- **⬇ CSV** descarga los resultados (incluye comprado, reasignado, proveedor y notas).

## Técnico
- `GET /api/requisiciones/buscar?q=&tipo=&estatus=&job=` (permiso: ver Requisición de compra). Prefiltro en PostgreSQL
  sobre el texto del renglón y verificación por palabra en el servidor.
