# REV200 — Requisiciones: los renglones que «Ya no vienen» en el BOM no se compran ni se apartan

## Problema
Al generar una OC desde el BOM, la lista de materiales y la validación de existencias incluían renglones que ya no
vienen en la última carga del BOM (etiqueta roja «Ya no viene»). Si había existencia, el sistema pedía apartarlos /
reasignarlos, generando apartados de material que nunca se va a usar.

## Corrección
- **Generar Orden de Compra** (BOM de compra): ya no lista los renglones «Ya no viene». Debajo de la ayuda se indica
  cuántos se dejaron fuera y qué hacer (cancelarlos o volver a incluirlos en el BOM).
- **Buscar en Stock ▸ Reasignar**: tampoco los ofrece para reasignar/apartar.
- **Manufactura**: tampoco se ofrecen para Orden de Compra ni para Orden de Producción.
- **Servidor** (aunque se intente por otra vía):
  - una OC con un renglón «Ya no viene» se rechaza con el mensaje correspondiente;
  - una reasignación desde Stock no toma esos renglones.
- Si el renglón vuelve a aparecer en una carga posterior del BOM, se puede comprar y apartar de nuevo, como siempre.
