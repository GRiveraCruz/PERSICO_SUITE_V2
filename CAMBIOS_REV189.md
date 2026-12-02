# REV189 — Avisos por correo: flujo «Registrar Venta» y salidas de material

## Registro de una venta (CPO) y creación de Job / PT / SV
- El botón **Registrar Venta** de la cotización usa un flujo propio (`/api/workflow/award`) que crea la CPO, los Jobs y el PT/SV
  en una sola operación; ese flujo no disparaba avisos. Ahora envía:
  - «Cotización ganada» (solo si la cotización no estaba marcada como ganada antes del flujo, para no duplicar).
  - «Venta registrada» con los datos de la CPO.
  - «Nuevo Job» por cada Job creado.
  - «Nuevo PT» / «Nuevo SV» cuando el flujo crea uno nuevo o asigna uno existente.

## Salida de material generada
- Se envía **siempre a quien genera la salida** (correo de su perfil), además de los usuarios suscritos a ese aviso.
- La salida guarda ahora quién la generó (`created_by`).

## Salida de material surtida
- Se envía **siempre a quien generó la salida**, además de los suscritos.
- Salidas creadas antes de esta versión: se busca al usuario por el nombre del solicitante.

## Notas
- El usuario necesita tener su correo capturado en su perfil (Admin ▸ Usuarios).
- En la tarjeta del usuario se aclara que sus propias salidas le llegan aunque no marque el aviso.

## Requisición de Manufactura
- El BOM de Manufactura se arma sobre todo con **planos PDF** y con **«Guardar cambios»** de su tabla; esas dos rutas no
  enviaban aviso (solo la carga por Excel). Ahora, con el aviso «Requisición de compra subida o actualizada»:
  - **Planos subidos** → correo con la lista de piezas: DETAIL#, revisión, movimiento (nueva / nueva revisión / reemplazo),
    tipo, material y acabado. Los archivos con error no se incluyen.
  - **Guardar cambios** (cualquier BOM que use ese botón) → correo con los renglones modificados.
  - La carga por Excel (plantilla DETAILS) sigue avisando como antes.
