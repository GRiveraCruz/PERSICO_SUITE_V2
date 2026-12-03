# REV197 — Jobs: fecha de creación en el listado (solo lectura)

- Nueva columna **Creado** en el listado de Jobs (Job Register), visible para todos los perfiles, incluidos los de solo
  consulta. Se puede ordenar por ella.
- También aparece en el panel del Job, junto al subíndice («· Creado AAAA-MM-DD»).
- **No es editable para ningún usuario:** no está en el formulario de edición y el servidor ignora cualquier intento de
  cambiarla (`PUT /api/jobs/<job>` no acepta `created_at`).
- Origen de la fecha: se registra automáticamente al crear el Job (alta manual o «Registrar Venta»); en Jobs
  importados de Excel, la fecha de la columna correspondiente del archivo.
- Jobs antiguos sin fecha registrada: se muestra la fecha en que se dieron de alta en la base de datos, en gris, en
  cursiva y con asterisco (*), con una nota al pasar el cursor. Si tampoco existe, se muestra «—».
