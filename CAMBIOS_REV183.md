# rev183 — Portal de firmas de cotizaciones (/firmas)

## Qué es
- **Sitio aparte para subir cotizaciones y pedir firmas electrónicas de autorización**, en la dirección
  **`/firmas`** del mismo servidor (por ejemplo `https://<dominio-de-la-suite>/firmas`).
  - Tiene su **propio inicio de sesión, usuarios y contraseñas**, independientes de Persico Suite.
  - Si se quiere una dirección propia (p. ej. `firmas.persico.mx`), basta con apuntar un dominio
    personalizado al mismo servicio de Railway.
- **Toma de la Suite** los Jobs en WIP y el balance comercial de cada Job (misma fórmula que el Job
  Report / resultado operativo).

## Perfiles
| Perfil | Puede |
|---|---|
| **Administrador** | todo: usuarios, subir cotizaciones, firmar (si se le asigna), ver todo el registro, cancelar |
| **Solicitante** | subir cotizaciones y generar solicitudes de firma; ve las que creó; cancela las suyas pendientes |
| **Firmante** | ver las solicitudes asignadas, autorizar o rechazar, agregar notas |

## Primer acceso
- **Opción A:** un administrador de Persico Suite inicia sesión en la Suite y abre `/firmas`; la pantalla
  le permite crear el primer Administrador del portal.
- **Opción B:** variables del servidor `FIRMAS_ADMIN_USER` y `FIRMAS_ADMIN_PASSWORD` (solo se usan si el
  portal aún no tiene usuarios).
- **Después,** el Administrador da de alta a solicitantes y firmantes (pestaña Usuarios).

## Flujo
1. **Solicitante o Administrador sube la cotización** (PDF, Word, Excel o imagen, máx. 15 MB), con
   proveedor, folio y concepto.
2. **Elige el Job** de la lista de Jobs en **WIP**.
3. **Se muestra el balance comercial del Job:** venta (CPO), base (presupuesto disponible), ejercido
   (mano de obra, compras, servicios, recuperaciones), resultado operativo y %, y las cotizaciones del
   portal ya autorizadas o pendientes para ese Job.
4. **Captura el valor** (USD o MXN con tipo de cambio del día) y ve el **impacto**: resultado operativo
   después de esta cotización (en rojo si el Job quedaría en pérdida). Agrega **notas** y **ajustes**:
   omitir ítem, seleccionar opción, aumentar o reducir cantidad (cantidad actual y nueva) u otro.
5. **Selecciona a los firmantes** (usuarios Firmante o Administrador activos).
6. **Envía la solicitud.** Queda con folio **SF-000001…** y el balance se guarda tal como estaba ese día.

## Firma
- **Pestaña "Por firmar"** con contador de pendientes del firmante.
- **En la solicitud:** documento (visor del PDF), datos, ajustes, balance al crear y botón para ver el
  balance actualizado, firmas, notas y bitácora.
- **Autorizar o rechazar con la contraseña del firmante.** El rechazo **exige la causa**.
  - Deben autorizar **todos** los firmantes (en cualquier orden) → **Autorizada**.
  - **Un rechazo** cierra la solicitud → **Rechazada**.
- **Cada firma guarda:** decisión, fecha y hora, nota, IP y una **huella SHA-256** (folio, documento,
  monto, moneda, Job, firmante, decisión, fecha y nota). El documento también guarda su SHA-256.
- **Notas adicionales:** cualquier participante puede agregar notas.
- **Hoja de autorización** imprimible / PDF con todo lo anterior.

## Registro de cotizaciones
- **Pestaña "Registro"** con búsqueda y filtros por estatus y Job, totales en USD y **exportación CSV**.
  - Administrador: todas. Solicitante: las suyas y donde es firmante. Firmante: las asignadas.

## Seguridad
- **Contraseñas** con bcrypt; mínimo 8 caracteres con letras y números; cada usuario puede cambiar la
  suya.
- **Bloqueo de 10 min** tras 5 intentos fallidos (también al firmar).
- **La sesión expira** tras 4 h sin actividad.
- **Bitácora de accesos** (correctos y fallidos, con IP) visible para el Administrador.
- **Protección contra envíos desde otros sitios** (encabezado obligatorio en todas las operaciones).
- **Las rutas de la Suite no cambian** y siguen exigiendo su propia sesión.

## Almacenamiento
- **Usuarios, solicitudes y accesos:** en la base (fotos `firmas:*`) o en `DATA_DIR/FIRMAS/*.json` en
  modo JSON.
- **Documentos:** en `DATA_DIR/FIRMAS/<folio>/` y, con base de datos, también una copia en la base
  (`firmasdoc:<folio>`) por si el disco se reinicia.

## Probado
- **Primer administrador** desde la sesión de la Suite; sin encabezado → rechazado.
- **Altas:** solicitante y 2 firmantes.
- **Solicitudes:**
  - Job cerrado, sin firmantes o "reducir" sin cantidad → rechazadas con mensaje;
  - SF-000001 en USD y SF-000002 en MXN (TC 18.40).
- **Firmas:**
  - contraseña incorrecta → no firma; firmar dos veces → rechazado;
  - rechazo sin causa → pide la causa;
  - 2 autorizaciones → **Autorizada**; 1 rechazo → **Rechazada**.
- **Permisos y vistas:** un firmante no puede crear (403) ni ver solicitudes ajenas (404); hoja de
  autorización, CSV y archivo PDF correctos.
- **Pantalla:** nueva solicitud con balance e impacto, contador "Por firmar 1", firma desde el modal →
  Autorizada.
