# REV199 — Configurar Proyecto ▸ Presupuesto: PM, gerentes y administradores editan las fechas

## Problema
Con el permiso por niveles de la pestaña Presupuesto (rev179), un usuario con nivel **Ver** tenía toda la pestaña
en solo lectura, incluidas las **fechas del proyecto**. Los Project Managers con ese nivel ya no podían cambiar
F. Inicio, Run Off interno, Run Off cliente ni F. Envío.

## Corrección
- Las **fechas de cada Job** (F. Inicio, Run Off interno, Run Off cliente, F. Envío) las pueden modificar y guardar:
  - **Administradores**,
  - **Project Managers** (rol PROJECT MANAGER),
  - **Gerentes** (roles GENERAL MANAGEMENT, OPERATION MANAGER y FINANCE MANAGER),
  - y quien tenga nivel **Crear** o **Control total** en Presupuesto (como antes),
  aunque su nivel en Presupuesto sea solo **Ver**.
- El resto de la pestaña sigue según el nivel: presupuestos, horas, % de ahorro y milestones de pago quedan en solo
  lectura con **Ver** (el servidor los conserva aunque se intenten enviar).
- La pestaña muestra «Solo lectura, salvo las fechas del proyecto…» y el botón **Guardar** aparece para estos usuarios.
- Otros perfiles con **Ver** siguen sin poder modificar nada.
