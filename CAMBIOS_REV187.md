# rev187 — Notificaciones por correo del ERP

## 1. Correo y avisos en el perfil de cada usuario
- **Config ▸ Administrador ▸ (usuario):** sección nueva **"✉ Correo electrónico"** con:
  - el **correo** del usuario;
  - **las casillas de los avisos que recibe** (se guardan al marcarlas).
- **Validaciones:** correo con formato válido; si hay avisos marcados, el correo es obligatorio. Los
  usuarios **inactivos** no reciben avisos.
- **Si el correo del servidor no está configurado,** se avisa en la misma sección (Config ▸ Correo).

## 2. Avisos disponibles (cada uno con sus datos en el correo)
| # | Aviso | Se envía cuando… | Contenido |
|---|---|---|---|
| 1 | Creación de una cotización | se registra una cotización | No., cliente, descripción, fecha límite, TS/KAM, quién |
| 2 | Cotización ganada | la cotización se marca como ganada (*awarded*), una sola vez | ídem |
| 3 | Registro de una venta (CPO) | se registra una CPO | CPO, PO del cliente, Job, cliente, valor, PM |
| 4 | Creación de un Job, PT o SV | se crea un Job, un PT o un SV | número, cliente, descripción/programa, PM, Jobs |
| 5 | Salida de material generada | se genera una salida | datos y **lista de materiales** (parte, marca, descripción, etiqueta, cantidad) + enlace al PDF |
| 6 | Salida de material surtida | se surte la salida | quién surtió, fecha y lista de materiales |
| 7 | Orden de cobro generada | se genera una orden de cobro | orden, Job, PT/SV, cliente, hito, PO, subtotal y total |
| 8 | Alta o baja de un trabajador | alta, **baja** o **reingreso** (cambio de estado) | trabajador, ID, puesto, área, fechas |
| 9 | Orden de producción generada | se genera una orden de producción | folio, Job, prioridad, entrega y piezas (material, acabado, cantidades) |
| 10 | Requisición subida o actualizada | se sube un BOM (nuevo o nueva versión) | Job, tipo de BOM, versión, nuevos / modificados / ya no vienen, archivo |
| 11 | Orden de compra emitida | se emite una OC | proveedor, Job, subtotal/total y partidas + enlace a la OC |

- **Sin duplicados:** los avisos solo se envían después de que la operación se guardó. Editar un
  trabajador sin cambiar su estado o volver a guardar una cotización ya ganada no reenvía.
- **Un fallo del correo nunca impide la operación.** Todo queda en la bitácora (Config ▸ Correo).

## 3. Orden de compra al proveedor
- **Catálogo de proveedores:** campo nuevo **Correo (envío de OC)**; acepta varios separados por coma.
- **Al emitir la OC:**
  - en la tarjeta del proveedor, casilla **"✉ Enviar la OC por correo al proveedor"** y el correo,
    precargado del catálogo;
  - si el proveedor no tenía correo en el catálogo, se guarda el capturado.
- **Correo al proveedor:** partidas, totales, notas y botón **"Ver orden de compra"**.
  - Es un **enlace firmado** (`/oc/<OC>/<llave>`) que abre la OC imprimible **sin iniciar sesión**;
  - con una llave alterada responde 404;
  - el remitente es la razón social de Datos fiscales.
- **Purchase Orders ▸ botón ✉** junto a PDF: reenviar la OC (vacío = correo del catálogo).
- **Cada envío queda registrado en la OC** (`envios_correo`: fecha, destinatarios y usuario).

## Variable opcional
- **`SUITE_PUBLIC_URL`:** dirección pública de la Suite para los botones de los correos. Si no se
  define, se usa la dirección desde la que se hizo la operación.

## Probado (proveedor de correo simulado con la API de Brevo)
- **Perfil:** correo inválido rechazado; 11 avisos guardados (un aviso inexistente se descarta).
- **Correos recibidos:**
  - nueva cotización y **ganada** (una sola vez aunque se guarde dos veces);
  - CPO; Job; PT; SV;
  - alta y **baja** del trabajador (un cambio de puesto no avisa);
  - OC al usuario y **al proveedor**; reenvío con el correo del catálogo.
- **Enlace de la OC:** 200; llave alterada → 404.
- **Salida generada y surtida, orden de producción, orden de cobro y requisición:** contenidos
  generados correctamente.
- **Pantalla:** perfil del usuario con correo y las 11 casillas.
