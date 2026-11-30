# rev181 — Stock: último costo en pesos por omisión (con su conversión a USD)

## Qué cambia en el modal "Ingresar / Actualizar Stock"
- **El "Último costo" se captura por omisión en MXN** (selector **MXN | USD** junto al importe).
- **Debajo se muestra el tipo de cambio y la conversión:** `TC 18.4000 ≈ US$4.6669 USD`.
  - El TC es el **FIX del día** registrado en Finanzas ▸ Tipo de Cambio (o el último día hábil) y se
    puede ajustar.
  - Si se elige **USD**, la conversión se muestra en pesos: `≈ $85.87 MXN`.
- **Al abrir un material existente,** su último costo (guardado en USD) se muestra **convertido a MXN**
  con el TC del día. Si no se modifica, se conserva el **USD original exacto**, sin redondeos de ida y
  vuelta.
- **Al cambiar de moneda,** lo capturado se convierte a la otra moneda.
- **Si no hay tipo de cambio del día:**
  - el modal abre en **USD** con el costo existente;
  - para guardar un costo en MXN se pide capturar el TC.
- **El inventario se sigue valuando en USD:** se guarda `last_cost` en USD y, además,
  `costo_captura: {moneda, valor, tipo_cambio}` con lo que se capturó. Los reportes y la valuación no
  cambian.

## Probado
- **ALTECH 29011** (US$4.6669) con TC 18.40 → abre en **MXN $85.87**, "≈ US$4.6669 USD".
- **Cambiar a USD** → 4.6669 exacto, "≈ $85.87 MXN".
- **Capturar $95.50 MXN y guardar** → `last_cost` 5.1902 USD,
  `costo_captura {MXN, 95.5, TC 18.4}`; existencia 17 → 20.
- **Sin TC del día** → abre en USD y no permite guardar un costo en MXN sin TC.
