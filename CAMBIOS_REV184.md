# rev184 — Portal de firmas: resultado comercial sin el valor del CPO

## Qué cambia
- **El portal ya no muestra la venta (CPO)**, el presupuesto disponible, la mano de obra ni el resultado
  operativo del Job.
- **En su lugar muestra el resultado comercial,** igual que el Job Report:
  - **Target Compras** (Configurar Proyecto ▸ Presupuesto), con su PT/SV;
  - **Purchase Orders**: compras del Job (toda su vida) y número de OC;
  - **Ahorro comercial** = Target − compras, con "Dentro del target / Excedió el target" y %;
  - **Composición del Target Compras** por rubro: material mecánico, material eléctrico, componentes
    mayores y servicios externos, con barra y %.
- **Impacto de la cotización:** "Ahorro comercial después" = ahorro actual − esta cotización. En rojo,
  con aviso, si las compras excederían el target.
- **Si el Job no tiene Target Compras,** se avisa y solo se muestran las compras registradas.
- **Igual en:** la nueva solicitud, el detalle que ve el firmante, "Ver resultado actualizado" y la **hoja
  de autorización**.
- **Solicitudes creadas con la rev183:** el servidor ya no entrega la venta ni el resultado operativo que
  tenían guardados.

## Probado
- **Job 689-01** (PT0071): target $9,300 (mecánico $4,800 · eléctrico $4,500), 0 OC → ahorro $9,300.
  Cotización de $2,500 → **ahorro después $6,800 (73.1%)**.
- **Solicitud anterior:** su detalle y su hoja no contienen venta, CPO ni resultado operativo.
