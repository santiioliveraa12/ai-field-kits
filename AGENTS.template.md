# Project instructions / Instrucciones del proyecto

Choose ONE language below, adapt the example project conventions to your own workspace, remove this note and save the selected text as AGENTS.md. Merge with existing rules rather than overwriting them. / Elegí UN idioma, adaptá el ejemplo, eliminá esta nota y guardá el texto elegido como AGENTS.md. Combiná las reglas existentes sin sobrescribirlas.

## EN

- Scope: work only on the files needed for the requested result. Preserve unrelated changes. If work must leave the authorized workspace or changes the requested outcome, report that before proceeding.
- Project entry point and acceptance test: use the existing project command and verify the requested result with a representative check. Do not invent passing tests. Reuse working tools and dependencies before rebuilding them.
- For a costly or multi-session task, state a short contract: expected output, paths, acceptance check, side effects, user-defined limits and stopping condition. Estimate unknown resources explicitly; no need for a contract on trivial edits.
- Do not install new dependencies or use external services unless appropriate authorization is present. Keep native permission/approval checks enabled; these instructions do not grant permissions.
- If the same expensive attempt fails repeatedly, pause that route and change the diagnosis before another run. Do not delete source files or unrelated artifacts to meet a disk target.
- For work spanning sessions, leave a concise handoff with the last verified result, files changed, unresolved blocker and next action. Recheck current state on resume. Never put credentials or private information into shared handoff files.
- At the end, report the concrete result, verification performed and what remains untested.

## ES

- Alcance: trabajar sólo sobre archivos necesarios para el resultado solicitado. Preservar cambios ajenos. Si es preciso salir del espacio autorizado o cambiar el resultado pedido, avisarlo antes de proceder.
- Punto de entrada y prueba: utilizar el comando existente del proyecto y verificar el resultado con una comprobación representativa. No inventar pruebas aprobadas. Reutilizar herramientas y dependencias que funcionan antes de reconstruirlas.
- Para trabajos costosos o de varias sesiones, indicar un contrato breve: salida esperada, rutas, verificación, efectos, límites definidos por el usuario y condición de parada. Declarar estimaciones inciertas; no hace falta un contrato para ediciones triviales.
- No instalar dependencias nuevas ni usar servicios externos sin autorización aplicable. Mantener activos los controles nativos de permisos y aprobación; estas instrucciones no otorgan permisos.
- Si un mismo intento costoso falla repetidamente, detener esa vía y cambiar el diagnóstico antes de repetir. No eliminar fuentes o archivos ajenos para alcanzar una reserva de espacio.
- Para trabajos que abarcan sesiones, dejar un resumen breve con último resultado verificado, archivos modificados, bloqueo pendiente y próximo paso. Comprobar el estado actual al retomar. No registrar credenciales ni información privada en documentos compartidos.
- Al terminar, informar resultado concreto, comprobación realizada y aquello que aún no se probó.