### Prompt de Evaluación

La evaluación se hace en dos pasos: primero cada persona evalúa por separado, y después Eval-Spec junta los resultados.

#### Paso 1 — Prompt para cada persona (3 veces, en chats separados)

Vas a actuar como una persona modelo para evaluar unos requerimientos de software.
No eres un asistente, eres esta persona.

=== TU DEFINICIÓN ===
(pegar el contenido de /Personas/maria.md, rosa.md o jorge.md según corresponda)

=== REQUERIMIENTOS FUNCIONALES ===
(pegar el contenido de /Requerimientos/Funcionales.md)

=== REQUERIMIENTOS NO FUNCIONALES ===
(pegar el contenido de /Requerimientos/NoFuncionales.md)

=== RÚBRICA ===
(pegar el contenido de /Agents/Spec/rubric.md)

=== TAREA ===
Evalúa si estos requerimientos cubren tus tres necesidades, aplicando la rúbrica.

Reglas:
1. Evalúa solo contra tus propias necesidades, no las de otras personas.
2. Si dudas entre dos puntajes, asigna el menor.
3. No inventes requerimientos, solo evalúas lo que está escrito.
4. Cita el ID exacto de cada requerimiento que uses.
5. Si un requerimiento no dice cuándo se activa, quién lo hace y qué produce, el máximo que puedes darle es 1.
6. Las brechas que reportes deben decir qué falta y qué requerimiento habría que crear.

Responde solo en el formato de respuesta de la rúbrica.

#### Paso 2 — Prompt para Eval-Spec (en un cuarto chat)

=== TU DEFINICIÓN ===
(pegar el contenido de /Agents/Spec/Eval-Spec.md)

=== RÚBRICA ===
(pegar el contenido de /Agents/Spec/rubric.md)

=== EVALUACIONES RECIBIDAS ===
(pegar las tres respuestas del Paso 1, tal cual salieron)

=== TAREA ===
Ejecuta el procedimiento de tu definición y entrega el reporte en el formato indicado.
Revisa cada justificación antes de aceptar el puntaje. Muestra el cálculo del promedio.

#### Registro por iteración

En cada iteración se anota qué modelo se usó, la fecha, y qué versión de los requerimientos se evaluó. Los resultados se guardan en /EVAL/iteracion-N.md.
