# rev204 — Portal de firmas: una solicitud para uno o varios Jobs

## Qué cambia
- **Nueva solicitud ▸ 2 · Job(s) en WIP**: lista con casillas y buscador (número, cliente o descripción).
  Se pueden marcar uno o varios Jobs; los elegidos aparecen como etiquetas (clic para quitar).
- **Resultado comercial**: con varios Jobs se muestra **consolidado** (Target Compras, Purchase Orders, ahorro,
  composición del target y cotizaciones del portal, sin contar dos veces una misma solicitud) y una **tabla por Job**.
  Los Jobs sin Target Compras se listan aparte y no suman al ahorro (sus compras tampoco se restan del ahorro).
  El impacto "Ahorro comercial después" usa el consolidado.
- La solicitud guarda `jobs` (lista) y `job` ("689-01, 691-00"); el cliente y la descripción reúnen los de todos los Jobs.
- **Detalle, Hoja de autorización (PDF), correos, registro CSV y folios para OC** muestran todos los Jobs.
  La hoja incluye la tabla por Job.
- **Registro de cotizaciones**: el filtro por Job encuentra la solicitud en cualquiera de sus Jobs.
- El balance de cada Job (`/firmas/api/balance/<job>`) cuenta las solicitudes multi-Job en las que aparece.
  Esa ruta acepta varios Jobs separados por coma (`/firmas/api/balance/689-01,691-00`).
- Validación: todos los Jobs deben estar en WIP; si alguno no, se indica cuál.

## Compatibilidad
Las solicitudes anteriores (un solo Job) se leen igual. La firma electrónica (SHA-256) sigue usando el texto de `job`.
