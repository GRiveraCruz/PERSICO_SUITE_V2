# REV191 — BOM de Manufactura: versión nueva al cambiar cantidades directo en el BOM

## Qué cambia
- Cuando se cambian **Qty** o **Qty mirror** directamente en la tabla del BOM de Manufactura y se guarda
  («Guardar cambios», o un cambio individual), se registra una **versión nueva del BOM** (v N+1), igual que con una carga
  de Excel.
- La versión aparece en el selector «Cambios de la carga» como **✏️ Edición directa en el BOM**, con quién y cuándo,
  y marca las piezas con el chip «Modificado · Qty / Qty mirror» (valor anterior → nuevo).
- Un mismo «Guardar cambios» genera **una sola versión** con todas las piezas cuyas cantidades cambiaron.
- Cambios que no son de cantidad (material, acabado, notas, estatus, fabricación…) no generan versión.
- Guardar el mismo valor no genera versión.
- Al guardar, la pantalla salta a la versión nueva y el aviso indica su número.
- Cada pieza guarda también el movimiento en su historial de cantidades (`cambios_cantidad`, origen «edición directa (vN)»).

## Corrección
- El guardado individual de un renglón (`PUT /api/requisiciones/<id>`) usaba la sesión compartida de la base, que la
  validación de bloqueo de requisiciones cerraba a la mitad: **los cambios de cantidad por esa vía no se guardaban**.
  Ahora usa una sesión propia con bloqueo del renglón.

## Alcance
- Solo BOM de Manufactura (como se pidió). Los BOM de compra siguen versionando únicamente con la carga de Excel.
