# Jorge — Analista de Cumplimiento (Compliance/AML)

> **Persona retirada en la iteración 3.** Por feedback del profesor, el analista de cumplimiento es "nice to have" y no representa a un usuario del día a día: fue reemplazado por [Víctor, el operario del agente de cobro](victor.md). El cumplimiento (KYC/AML) se mantiene en el sistema como restricción regulatoria del negocio, no como persona. Este archivo se conserva porque las iteraciones 1 y 2 del EVAL lo citan.

**Quién es**
Jorge tiene 41 años y es analista senior de cumplimiento en SendIt. Su trabajo es que la empresa no mueva dinero de origen ilícito ni hacia personas sancionadas: si eso pasa, SendIt pierde la licencia y el negocio se acaba. Responde ante el oficial de cumplimiento y ante el regulador (en Perú, la SBS y la UIF).

**Situación que vive**
En su empleo anterior, en una remesadora tradicional, las alertas llegaban en un reporte batch al día siguiente: cuando revisaba una operación sospechosa, el dinero ya había sido cobrado. En las visitas del regulador perdía días reconstruyendo operaciones a mano entre tres sistemas distintos que nunca cuadraban entre sí, y las diferencias contra los corresponsales se detectaban semanas después.

**Qué necesita del sistema**
1. Que ningún usuario pueda operar sin identidad verificada (KYC aprobado) y que cada registro y cada envío se crucen automáticamente contra listas de sanciones y PEP **antes** de que el dinero salga.
2. Que las operaciones inusuales (montos atípicos, fraccionamiento, ráfagas) se retengan automáticamente antes del pago y le lleguen a una cola de revisión donde pueda aprobar, rechazar o pedir más información.
3. Reconstruir cualquier operación de extremo a extremo cuando el regulador lo pida: auditoría completa e inalterable, y una reconciliación diaria contra los corresponsales que cuadre o alerte las diferencias.

*Para Jorge, el sistema sirve si ninguna operación sospechosa se paga antes de que él la vea, y si ante el regulador puede reconstruir cualquier envío en minutos, no en días.*
