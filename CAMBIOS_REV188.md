# REV188 — Portal de firmas: Solicitantes como firmantes

## Qué cambia
- **Cualquier perfil puede ser firmante.** Al crear una solicitud, la lista de firmantes ahora incluye a los usuarios
  *Solicitante* además de *Firmante* y *Administrador* (solo usuarios activos).
- **Nadie firma su propia solicitud.** Quien crea la solicitud no aparece en la lista; si se envía de todos modos, el servidor
  lo descarta, y la firma también se rechaza en el servidor ("No puedes firmar tu propia solicitud").
- La pestaña **"Por firmar"** aparece ahora para todos los perfiles (antes no la veían los Solicitantes) y es la vista inicial.
- Texto de perfiles en *Usuarios* actualizado: "Cualquier perfil puede ser elegido como firmante".

## Correos (sin cambios en reglas, ahora alcanzan a Solicitantes)
- Al crear una solicitud → correo a cada firmante asignado (sea cual sea su perfil) con correo registrado.
- Al cerrarse (Autorizada / Rechazada) → correo a quien la solicitó; si se rechaza, también a los demás firmantes.
- No se envía correo al solicitante al crear su propia solicitud.

## Archivos
- `app.py`: `fp_usuarios_list`, `fp_crear`, `fp_firmar`.
- `static/firmas.html`: pestañas, lista de firmantes, vista inicial, textos.
