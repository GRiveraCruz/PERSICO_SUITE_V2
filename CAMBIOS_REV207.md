# rev207 — Terminal de Almacén: el PIN del kiosco no se reconocía

## Causa
La Suite validaba el PIN calculando el mismo HMAC que el kiosco, con el secreto
`KIOSCO_PIN_SECRET` o la llave de sincronización. Si el kiosco usa un secreto distinto
(otra `KIOSCO_PIN_SECRET`, o su `SYNC_API_KEY` no es exactamente igual a la `ATTENDANCE_SYNC_KEY`
de la Suite), ningún PIN coincidía.

## Corrección
- Se prueban todos los secretos posibles (`KIOSCO_PIN_SECRET`, `ATTENDANCE_SYNC_KEY`, `SYNC_API_KEY`
  y el de omisión del kiosco).
- Si aun así no coincide, la Suite **le pregunta al kiosco** con su propio inicio de sesión por PIN
  (`POST {ATTENDANCE_URL}/api/workers/login-pin`). Así funciona sin importar el secreto, siempre
  que la Suite tenga `ATTENDANCE_URL` (la URL del kiosco).
- `GET /api/almacen-terminal/ping` informa cuántos PIN hay registrados y si `ATTENDANCE_URL` está configurada
  (lo muestra `2_probar.bat` de la terminal v1.0.2).
