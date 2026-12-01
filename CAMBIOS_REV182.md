# rev182 — Reasignaciones desde la requisición: ubicación del material y lista de existencias en PDF

## 1. Ubicación del material (sección · caja de Stock)
- **"Buscar en Stock" (Requisición de Compra):** cada material muestra **📍 dónde está**, por ejemplo
  "Sección A · Caja 24A (17)". Si está en varios lugares, se listan todos con su cantidad y fabricante.
- **Cuadro "Generar reasignación":** junto a "pendiente · Stock" aparece la ubicación.
- **Orden RA generada desde la requisición:** cada partida guarda la **sección, caja y ubicación** del
  registro de Stock del que se tomó.
- **PDF de la orden de reasignación:** columna nueva **Ubicación**.
  - En órdenes anteriores (sin el dato guardado) se muestra la ubicación **actual** en Stock, marcada
    "(actual)".
- **Servidor:** `/api/requisiciones/buscar-stock` devuelve `ubicaciones` (fabricante, No. de parte,
  descripción, etiqueta, ubicación, cantidad y unidad) por cada registro con existencia.

## 2. Lista de materiales en existencia → PDF
- **En el resultado de "Buscar en Stock",** botón **"🖨 Imprimir lista de existencias (PDF)"**.
- **Hoja carta horizontal, lista para surtir:**
  - Job, tipo de BOM, fecha y usuario;
  - por material: No. de parte, marca, descripción, **pendiente**, **en Stock**, **ubicación (sección ·
    caja — cantidad)**, estatus (Existencia total / parcial) y casilla **☐ Surtido**;
  - líneas de firma: **Surtió (almacén) · Recibió · Fecha**.
- **Solo incluye materiales con existencia y aún pendientes:** no salen los que no hay en Stock ni los
  ya reasignados por completo.
- **Se guarda como PDF** con "Imprimir / Guardar como PDF".

## Probado (PostgreSQL)
- **Stock:** ALTECH 29011 (17 pzas, Sección A · Caja 24A) y SMC CQ2B20-10D (1, Sección C · Caja 7).
  Requisición Mecánico: 29011 ×5, CQ2B20-10D ×2, NOEXISTE-1 ×1.
- **Buscar en Stock** → ubicaciones correctas; el modal muestra 📍 y el botón de imprimir.
- **Lista PDF** → 2 materiales con ubicación y pendiente; **NOEXISTE no aparece**.
- **Reasignación** → RA-0000000001. Su PDF tiene la columna Ubicación (Sección A · Caja 24A y Sección
  C · Caja 7).
