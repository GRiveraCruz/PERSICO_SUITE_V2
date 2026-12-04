# REV198 — Corrección: error al ingresar piezas de manufactura (clave duplicada en manuf_stock)

## Causa
Al ingresar una OC que trae la **misma pieza en dos renglones** (NORMAL y MIRROR), el sistema intentaba crear dos veces
el registro de esa pieza en el Almacén de Piezas de Manufactura dentro de la misma operación (la sesión de base de datos
no veía el registro recién creado). PostgreSQL lo rechazaba por clave duplicada (`684-00|D000184602X`).

Además, el ingreso (folio WI) se guardaba **antes** de procesar las piezas de manufactura: al fallar, quedaba un folio WI
registrado sin efecto (no sumó existencias, no actualizó apartados ni el estatus de la OC).

## Corrección
- El movimiento de almacén reutiliza el registro de la pieza si ya se creó en la misma operación; Normal y Mirror se
  suman al mismo registro.
- Las piezas de manufactura se procesan **antes** de guardar el ingreso y en una sola transacción con bloqueo por OC:
  si algo falla, no se guarda nada y se muestra un mensaje claro.
- Cada renglón de la OC se liga a su renglón de requisición por número de parte **y variante** (Normal / Mirror).
- Aplica también a salidas y devoluciones de manufactura que tengan la misma pieza repetida.

## Acción necesaria después de actualizar
Los intentos fallidos dejaron un folio **WI** en Ingresos sin efecto. Un Administrador debe borrarlo
(Ingresos ▸ el folio con la OC y hora del intento ▸ «Eliminar ingreso») y después repetir el ingreso de la OC.
Borrarlo es seguro: ese folio no movió existencias, apartados ni el estatus de la OC.
