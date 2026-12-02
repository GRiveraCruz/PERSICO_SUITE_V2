# rev186 — Envío de correos (Suite y kiosco) sin el servidor de correo de la empresa

## Cómo funciona
- **La Suite envía correos con un proveedor transaccional por API HTTPS:**
  - **Brevo** por omisión (gratis hasta 300 correos/día; solo pide verificar un buzón remitente, sin DNS);
  - también **Resend, SendGrid o Postmark** con `CORREO_PROVEEDOR`.
- **Credenciales solo en variables del servidor:** `CORREO_API_KEY`, `CORREO_REMITENTE` y opcionales
  `CORREO_REMITENTE_NOMBRE`, `CORREO_RESPONDER_A`, `FIRMAS_URL`. Ver **GUIA_CORREO.md**.
- **El kiosco envía a través de la Suite** (`POST /api/correo/externo` con `X-Sync-Key`): no necesita
  llave propia.
- **Envío en segundo plano:** si el proveedor tarda o falla, la operación del usuario no se detiene. Cada
  envío queda en la bitácora.
- **Formato:** plantilla HTML con la marca Persico y botón para abrir el portal.

## Config ▸ Correo (notificaciones) — solo administrador
- **Estado** (proveedor, remitente o qué falta), **enviar prueba** y **últimos 100 envíos**: fecha,
  origen, destinatarios, asunto y resultado o error del proveedor.

## Avisos activados
- **Portal de firmas:**
  - nueva solicitud → correo a cada **firmante** con correo, con folio, Job, proveedor, folio de la
    oferta, concepto y valor;
  - **autorizada o rechazada** → correo al **solicitante**. Si se rechaza, también a los firmantes, con la
    causa.
- **Kiosco (v2.38):** permisos, registros condicionados y dispositivos por autorizar → correo a los
  contactos de Notificaciones.

## Probado (proveedor simulado con la API de Brevo)
- **Prueba desde Config** → enviada.
- **Kiosco → Suite** sin llave → 401; con llave → enviada.
- **Portal:** nueva solicitud → correo a la firmante con correo (el firmante sin correo se omite);
  rechazo → correo al solicitante y a la firmante.
- **Bitácora** con los envíos y su resultado.
