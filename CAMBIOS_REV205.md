# rev205 — Portal de firmas: centros de costo activos

## Qué cambia
- **Nueva solicitud ▸ 2 · Job(s) o centro(s) de costo**: la lista muestra dos grupos, *Jobs en WIP* y
  *Centros de costo activos* (Control de costo ▸ Centros de costo, con `activo` = sí). El buscador encuentra
  también por ID, nombre, tipo o responsable del centro de costo. Se pueden mezclar Jobs y centros de costo.
  Las etiquetas de centros de costo se ven en morado.
- **Resultado de un centro de costo**: presupuesto anual (USD) contra lo ejercido en el año en curso
  (compras, reasignaciones y mano de obra, igual que el reporte del centro de costo) → disponible, y
  "Disponible después" de la cotización. Si el centro no tiene presupuesto, se avisa y se muestra lo ejercido.
- **Mezcla de Jobs y centros de costo**: consolidado (Target / presupuesto, Compras / ejercido,
  Ahorro / disponible) y tabla por renglón. La composición del Target Compras solo suma los Jobs.
- Validación en el servidor: cada elemento debe ser un Job en WIP o un centro de costo activo.
- La solicitud guarda `centros_costo` (lista); `jobs` y `job` incluyen los IDs de los centros.
  En el detalle, la Hoja de autorización (PDF), los correos, el registro y los folios para OC se ven igual que un Job.
- El renglón "En este portal" del balance de un centro de costo cuenta las solicitudes que lo incluyen.
