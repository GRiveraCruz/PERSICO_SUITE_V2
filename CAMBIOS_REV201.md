# REV201 — Cotizaciones: documentos de entrada / salida y reenvío de correo por cambio en la oferta

## Panel de documentos de la cotización
- Se divide en dos secciones, cada una con su zona para subir archivos y su lista:
  - **📥 Documentos de entrada**: lo que manda el cliente (RFQ, planos, especificaciones). Es la carpeta de siempre de
    la cotización: los documentos ya subidos aparecen aquí.
  - **📤 Documentos de salida**: lo que entrega Persico (oferta, cotización enviada). Se guardan en la subcarpeta
    `SALIDA` de la cotización.
- Descargar y eliminar funcionan en cada sección.
- Los nombres de archivo se limpian al subir (no se aceptan rutas como `..\archivo`).

## ✉ Reenvío de correo (documentos de salida)
- Botón junto a «Documentos de salida» (activo cuando hay al menos un documento de salida).
- Ventana para elegir:
  - **destinatarios**: los usuarios con el aviso nuevo **«Cambio en una oferta (reenvío de documentos de salida)»**
    activo en su perfil (Admin ▸ Usuarios), y **otros correos** escritos a mano (p. ej. el cliente);
  - **qué documentos** de salida se envían (todos marcados por omisión);
  - un **mensaje** opcional (qué cambió).
- El correo «Cambio en la oferta Q-AAAA-NNN · Cliente» lleva los datos de la cotización, el mensaje y los
  **documentos de salida adjuntos**. Si en total pasan de 9 MB, los que no caben se envían como **enlace de descarga
  firmado** (funciona sin usuario del ERP, para destinatarios externos).
- Queda registro de cada reenvío en la cotización (fecha, quién, destinatarios y archivos); la ventana muestra los
  últimos.
- Permiso: crear/editar cotizaciones o Administrador. Requiere el correo configurado (Config ▸ Correo).

## Técnico
- `GET/POST /api/quotes/upload|files/<qnum>?tipo=entrada|salida` (sin `tipo` = entrada, como antes).
- `GET/POST /api/quotes/<qnum>/reenviar-salida` · enlace público firmado `/cot/<qnum>/<token>/<archivo>`.
- El envío de correo admite adjuntos con Brevo, Resend, SendGrid y Postmark.
- La lista de avisos válidos del perfil se toma ahora de la lista general de avisos (antes estaba repetida a mano).
