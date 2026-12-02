# REV192 — BOM de Manufactura: piezas Mixtas con Orden de Producción y Orden de Compra

## Qué cambia
- Una pieza con Fabricación **Mixta** puede llevar **Orden de Producción y Orden de Compra**, en cualquier orden.
  No se bloquea al crear la primera: queda abierta hasta que tiene las dos.
- **Generar Orden de Producción** muestra las piezas Interna en Solicitado y también las Mixtas sin OP, aunque ya
  estén compradas (columna «Fab.» con «Mixta · OC ✓»).
- **Generar Orden de Compra** (Manufactura) muestra las piezas Externa en Solicitado y también las Mixtas con
  cantidad pendiente, aunque ya tengan OP (etiqueta «Mixta · OP ✓»).
- Estatus de una pieza Mixta, calculado por el sistema:
  | OP | OC | Estatus |
  |----|----|---------|
  | — | — | Solicitado |
  | ✓ | — | Orden interna |
  | — | ✓ | Comprado |
  | ✓ | ✓ | **OP + OC** (estatus nuevo) |
  | OP concluida | — / ✓ | Fabricado |
- En la tabla, debajo del estatus: **«Falta OP»** / **«Falta OC»** mientras le falte una orden, u **«OP y OC ✓»**.
- Al cancelar/eliminar una de las dos órdenes, la pieza conserva la otra: cancelar la OP de una pieza comprada la deja en
  «Comprado» (falta OP); eliminar la OC de una pieza con OP la deja en «Orden interna» (falta OC).
- Una pieza Mixta con OC ya no permite cambiar su Fabricación ni su estatus a mano (los controlan las órdenes).
- El avance de órdenes del BOM cuenta «OP + OC» como pieza ordenada.

## Sin cambios
- Piezas Interna: solo OP. Piezas Externa: solo OC.
