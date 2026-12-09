# REV202 — Requisición de Compra ▸ Buscar en Stock: reasignar también desde Consignación

## Problema
La búsqueda en Stock y Consignación mostraba las existencias de ambos inventarios, pero la sección «Generar
reasignación» solo listaba lo que había en Stock: los materiales con existencia únicamente en Consignación no
aparecían y no se podían reasignar.

## Corrección
- La sección de reasignación lista los renglones con existencia en **Stock y/o Consignación**, con dos cantidades por
  renglón: **Stock** y **Consig.** Por omisión se toma primero de Stock y lo que falte de Consignación, sin pasar de lo
  pendiente (avisa en rojo si la suma lo excede).
- Al **Reasignar**, en una sola acción:
  - lo de Stock genera una **orden RA** y se descuenta de Stock;
  - lo de Consignación genera una **orden CRA** y se descuenta de Consignación;
  - ambos quedan en **Apartados** para el Job (marcados como consignación los que vienen de ahí);
  - el renglón de la requisición descuenta lo reasignado y registra cada orden con su origen (Stock / Consignación);
    los cubiertos completos quedan «Reasignado».
- Permisos: crear en **Reasignaciones** (Stock) y/o crear en **Reasignaciones Consignación**; si el usuario solo tiene
  uno, solo se habilita esa columna.
- El servidor vuelve a validar: no reasigna más de lo pendiente ni de lo disponible, ni renglones que «Ya no vienen».

## Técnico
- `POST /api/requisiciones/reasignar-stock`: cada renglón acepta `quantity` (Stock) y `quantity_consignacion`.
  Respuesta con `order_number` (RA) y `order_number_consignacion` (CRA).
- `consignacion.crear_orden()`: la creación de órdenes CRA se extrajo a una función reutilizable (la ruta
  `/api/consignacion/reasignaciones` la usa sin cambios de comportamiento).
