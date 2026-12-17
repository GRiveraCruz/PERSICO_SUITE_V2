# rev208 — Stock y Consignación: el Excel se descarga en el formato de importación

- El botón **Excel** de *Stock* y de *Consignación* ya no descarga el respaldo crudo (id, created_at, …):
  descarga el inventario con las columnas que lee **Importar Excel**:
  `FABRICANTE, NUMERO DE PARTE, DESCRIPCION, ULTIMO COSTO, MONEDA (solo Stock), EXISTENCIA, UNIDAD,
  SECCION, CAJA, ETIQUETA, RECUPERACION`.
  - Obligatorias en rojo, encabezado fijo y filtros; costos y existencias como números; MONEDA = USD
    (la Suite guarda los costos en USD).
  - Segunda hoja *Instrucciones* (la primera hoja es la que se importa).
  - Se puede editar y volver a importar con *Acumular* o *Reemplazar*. Probado: descargar → reimportar
    deja el inventario igual.
- En los modales *Importar Excel* de ambos módulos: enlaces **Plantilla vacía** e **Inventario actual en
  este formato**.
- El CSV, el respaldo completo (Administración) y `?crudo=1` siguen dando el respaldo crudo.
