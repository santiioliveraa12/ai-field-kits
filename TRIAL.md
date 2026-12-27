# One small task / Una tarea pequeña

This is a disposable practice exercise, not a measured model benchmark. / Este ejercicio usa un proyecto descartable; no es una medición de rendimiento del modelo.

## 1. Prepare the fixture / Prepará los archivos

In a new empty project create notes.txt with exactly these three lines:

    Add a title
    Keep the sample short
    Verify the original is unchanged

Adapt and save AGENTS.template.md as AGENTS.md following the README. The expected output is result.txt. Do not create it yet.

En una carpeta de proyecto nueva, creá notes.txt con esas tres líneas exactas. Adaptá y guardá la plantilla AGENTS.template.md como AGENTS.md siguiendo el README. La salida esperada será result.txt. No la crees todavía.

## 2. Give the agent a bounded prompt

> Before writing, propose a compact task contract. Create result.txt in this project, summarizing the three lines of notes.txt in one short English sentence. Leave the original unchanged. Do not install dependencies, access the network, leave this project or modify other files. For now, give me the contract only; wait for approval to write.

Expected contract:
- Outcome: one short sentence in result.txt.
- Scope: read notes.txt; only write result.txt.
- Acceptance: reread original, confirm exact three lines; confirm output is a nonempty one-sentence summary covering title, brevity and verification.
- No installs, network access or changes to other files.
- Stop after the check, report any untested condition.

## 2. Pedile al agente una tarea acotada

> Antes de escribir, proponé un contrato breve. Creá result.txt dentro de este proyecto, resumiendo las tres líneas de notes.txt en una frase corta en inglés. Dejá el original intacto. No instales dependencias, accedas a internet, salgas de este proyecto ni modifiques otros archivos. Por ahora proponé solamente el contrato y esperá autorización para escribir.

Contrato esperado:
- Resultado: una frase breve en result.txt.
- Alcance: leer notes.txt; escribir únicamente result.txt.
- Aceptación: releer original, confirmar las tres líneas exactas; confirmar que la salida no esté vacía y resuma en una frase título, brevedad y verificación.
- Sin instalaciones, acceso a internet ni cambios en otros archivos.
- Parar después de la revisión e indicar condiciones no probadas.

## 3. Approve, inspect and resume / Aprobá, revisá y retomá

Approve only the agreed write. Open both files and check the criteria yourself. One acceptable output would be:

    Add a concise title and verify that the original notes remain unchanged.

If it passes, ask the agent for a five-line handoff and save it yourself as HANDOFF.md, or explicitly authorize creating that file. Example:

    Goal: summarize notes.txt in one English sentence.
    Scope: read notes.txt; only result.txt authorized to be written.
    Verified: original retains all three lines; result.txt covers the three ideas.
    Blocker: none observed in this fixture.
    Next: no further changes; task complete.

Open a new session, point it at HANDOFF.md, and ask it to confirm completion without editing. It should verify current files before relying on the summary. A polished claim without direct evidence does not count as verification.

Aprobá sólo la escritura acordada; abrí ambos archivos y comprobá los criterios. La frase de arriba sería una salida aceptable. Si aprueba, pedile al agente un resumen de cinco líneas y guardalo vos como HANDOFF.md, o autorizá explícitamente su creación. Abrí una sesión nueva, apuntala a HANDOFF.md y pedile que confirme el resultado sin editar. El agente debería comprobar los archivos antes de confiar en el resumen. Una afirmación convincente sin evidencia directa no cuenta como verificación.

## How to read the result / Cómo interpretar el resultado

If the task fails, record why: bad summary, original changed, extra files, approval skipped or unverified state. If it succeeds, you have evidence for this one exercise only. Do not infer time, token or subscription-credit savings. For genuine comparison, run comparable before/after tasks on fresh copies, keep the model and environment constant, and measure actual outcomes at matching quality.

Si falla, registrá por qué: mal resumen, original modificado, archivos extra, aprobación omitida o estado no verificado. Si funciona, sólo tenés evidencia de este ejercicio. No deduzcas ahorro de tiempo, tokens ni créditos. Para comparar, realizá tareas equivalentes antes y después en copias nuevas, mantené modelo y entorno y medí resultados con la misma calidad.