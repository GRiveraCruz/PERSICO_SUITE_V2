# Guía: envío de correos sin el servidor de correo de la empresa

Persico Suite (y el kiosco, a través de la Suite) envía correos con un **proveedor de correo
transaccional por API**. No hace falta usar el servidor de correo de la empresa ni sus credenciales.

## Opción recomendada: Brevo (gratis hasta 300 correos al día)
**No requiere cambiar el DNS de la empresa:** basta con verificar un buzón remitente.

1. **Crea un buzón remitente** que controles, por ejemplo una cuenta Gmail
   `notificaciones.persico@gmail.com`. También sirve tu correo de trabajo, si puedes recibir en él un
   correo de verificación.
2. **Crea una cuenta en https://www.brevo.com** (plan gratuito).
3. **Verifica el remitente:** en **Senders, Domains & Dedicated IPs ▸ Senders ▸ Add a sender**, escribe
   el nombre "Persico Suite" y el correo del paso 1. Brevo envía un correo con un enlace de verificación
   a ese buzón; ábrelo.
4. **Genera la llave de API:** en **SMTP & API ▸ API Keys ▸ Generate a new API key**. Cópiala; empieza
   con `xkeysib-`.
5. **En Railway, servicio de Persico Suite ▸ Variables:**
   - `CORREO_API_KEY` = la llave del paso 4
   - `CORREO_REMITENTE` = el correo verificado del paso 3
   - `CORREO_REMITENTE_NOMBRE` = `Persico Suite` (opcional)
   - `CORREO_RESPONDER_A` = correo para respuestas (opcional, p. ej. el de Compras)
   - `FIRMAS_URL` = dirección pública del portal, p. ej. `https://<suite>.up.railway.app/firmas`
     (opcional; se usa en el botón de los correos)
6. **Prueba:** en la Suite, **Config ▸ Correo (notificaciones) ▸ Enviar prueba**.

**Entrega:** con un remitente de Gmail, algunos correos pueden llegar a spam las primeras veces. Pide a
los destinatarios marcar "No es spam". Para la mejor entrega, más adelante sistemas puede autenticar el
dominio `persico.mx` en Brevo (registros DNS), sin cambiar nada en el ERP.

## Otros proveedores (misma configuración, distinta llave)
- `CORREO_PROVEEDOR=resend` (https://resend.com) · `sendgrid` · `postmark`.
- **Estos tres exigen verificar un dominio** (registros DNS), salvo en sus modos de prueba.

## Kiosco
- **Variables en Railway, servicio del kiosco:** `SUITE_URL` y `SYNC_API_KEY`, las mismas que ya usa
  con la Suite. Opcional: `KIOSCO_URL` (dirección pública del kiosco, para el botón de los correos).
- **Destinatarios:** en el kiosco, **Notificaciones**, captura el **correo** de cada contacto y usa
  "✉ Probar correo".

## Qué se envía hoy
| Origen | Aviso | Para |
|---|---|---|
| Portal de firmas | Nueva solicitud de firma | firmantes con correo |
| Portal de firmas | Solicitud autorizada / rechazada | solicitante (y firmantes, si se rechaza) |
| Kiosco | Solicitud de permiso | contactos de Notificaciones con correo |
| Kiosco | Registro condicionado pendiente | contactos de Notificaciones con correo |
| Kiosco | Dispositivo por autorizar | contactos de Notificaciones con correo |

**Por qué API y no SMTP:** Railway puede bloquear el SMTP saliente; la API por HTTPS siempre sale.
