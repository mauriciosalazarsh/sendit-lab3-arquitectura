### Requerimientos Funcionales — SendIt

Versión vigente: **v3** (v2 tras el EVAL de iteración 1; v3 tras el feedback del profesor sobre las personas — ver [historial](#historial-de-iteraciones)).
Cada requerimiento indica qué necesidad de las personas cubre. La numeración (N1, N2, N3) corresponde a las necesidades definidas en la carpeta /Personas.

#### A. Registro, identidad y acceso

**RF-01 — Registro con verificación de identidad (KYC)**
Al registrarse, el remitente debe ingresar sus datos, fotografiar su documento de identidad y tomarse una selfie de prueba de vida. El sistema valida la identidad contra un proveedor de verificación y no permite enviar dinero hasta que el KYC esté aprobado. El resultado (aprobado, rechazado, en revisión) se notifica al usuario.
*Cubre: restricción regulatoria (stakeholders: regulador / oficial de cumplimiento)*

**RF-02 — Autenticación con segundo factor (MFA)**
El acceso requiere contraseña más un segundo factor (biometría del dispositivo o código TOTP). El segundo factor se exige siempre en el primer acceso desde un dispositivo nuevo, y toda sesión queda asociada al dispositivo registrado.
*Cubre: María/N3*

**RF-03 — Bloqueo inmediato de cuenta**
El remitente debe poder bloquear su cuenta de inmediato desde un canal alterno al celular (portal web con sus credenciales, o línea telefónica con validación de identidad). El bloqueo congela envíos y cambios de beneficiarios, y registra quién y cuándo lo pidió.
*Cubre: María/N3* — *(nuevo en v2)*

#### B. Cotización y envío

**RF-04 — Cotización garantizada**
Antes de confirmar, el sistema muestra el monto exacto a recibir en moneda destino, desglosando tipo de cambio aplicado y comisión. La cotización queda garantizada por 10 minutos; si el usuario confirma dentro de ese plazo, el monto de destino no cambia.
*Cubre: María/N1*

**RF-05 — Gestión de beneficiarios con confirmación reforzada**
El remitente puede registrar beneficiarios (nombre, documento, país, medio de entrega). Agregar o modificar un beneficiario exige una confirmación adicional con segundo factor (step-up), y el beneficiario nuevo queda con una espera de 30 minutos antes de poder recibir el primer envío.
*Cubre: María/N3, Rosa/N3* — *(step-up y espera nuevos en v2)*

**RF-06 — Creación y fondeo de la remesa**
El remitente elige beneficiario, monto y medio de entrega, y paga con su tarjeta de débito o cuenta bancaria registrada, en un flujo de máximo 5 pasos desde la pantalla principal. Al confirmar, recibe el comprobante con el detalle de la cotización garantizada.
*Cubre: María/N1*

**RF-07 — Idempotencia de operaciones de dinero**
Si la app reintenta una operación por corte de red o doble toque, el sistema debe reconocer el reintento (clave de idempotencia por operación) y no crear envíos ni débitos duplicados. El usuario ve una sola operación con un solo cobro.
*Cubre: María/N1* — *(nuevo en v2)*

#### C. Seguimiento y entrega

**RF-08 — Estados de la remesa**
Cada remesa avanza por una máquina de estados visible para el remitente: Creada → Pagada → En proceso → Disponible para cobro → Cobrada (o Retenida / Devuelta). Cada cambio de estado registra fecha, hora y actor, y la app muestra el estado actual y el historial.
*Cubre: María/N2*

**RF-09 — Notificaciones al remitente**
El sistema notifica al remitente (push y correo) cada cambio de estado de su remesa, incluyendo la confirmación del cobro con fecha, hora y punto de cobro.
*Cubre: María/N2*

**RF-10 — Notificación por SMS a la receptora**
Cuando la remesa queda Disponible para cobro, el sistema envía un SMS al celular de la receptora (sin requerir app ni smartphone) indicando el monto, el remitente, los puntos de cobro cercanos y las instrucciones. El SMS no incluye el código de cobro completo.
*Cubre: Rosa/N1* — *(nuevo en v2)*

**RF-11 — Cobro en efectivo con código de un solo uso**
La receptora cobra en un agente afiliado presentando su documento de identidad más un código de cobro de un solo uso y con vencimiento. El agente valida documento y código en el sistema; sin la coincidencia de ambos, el pago no se libera. Al pagar, el código queda inutilizado.
*Cubre: Rosa/N2, Rosa/N3* — *(código de un solo uso nuevo en v2; en v1 bastaba el DNI)*

**RF-12 — Depósito en cuenta bancaria**
Como alternativa al efectivo, el remitente puede indicar la cuenta bancaria del beneficiario en el país destino; el sistema deposita vía el corresponsal y refleja la confirmación del banco en el estado de la remesa.
*Cubre: Rosa/N2*

**RF-13 — Cancelación y devolución**
Mientras la remesa no esté Cobrada, el remitente puede cancelarla desde la app; el sistema revierte el débito al medio de pago original y registra la devolución en el historial. Si la remesa expira sin cobrarse, la devolución es automática.
*Cubre: María/N2*

**RF-14 — Comprobante de operación**
Por cada remesa el sistema genera un comprobante descargable con montos, tipo de cambio, comisión, estados y horas, disponible en el historial del remitente.
*Cubre: María/N1, Víctor/N2*

#### D. Cumplimiento y auditoría

*Nota de la iteración 3: estos requerimientos ya no se trazan a una persona usuaria (la persona "analista de cumplimiento" fue retirada por feedback del profesor). Se mantienen porque responden a la restricción regulatoria del negocio (stakeholders: regulador, oficial de cumplimiento): sin ellos SendIt no puede operar legalmente.*

**RF-15 — Screening de sanciones y PEP**
En el registro de cada usuario y beneficiario, y en cada envío, el sistema cruza automáticamente los nombres contra listas de sanciones y PEP antes de mover el dinero. Una coincidencia retiene la operación y genera una alerta a cumplimiento.
*Cubre: restricción regulatoria*

**RF-16 — Motor de reglas AML y cola de revisión**
El sistema aplica reglas configurables (límites por operación/día/mes, montos atípicos frente al historial, fraccionamiento, ráfagas) antes del pago. Una operación que dispara reglas pasa a estado Retenida y entra a la cola de revisión, donde el analista ve el detalle del usuario, su historial y la regla disparada, y decide aprobar, rechazar o pedir información. La decisión y su motivo quedan registrados.
*Cubre: restricción regulatoria*

**RF-17 — Auditoría inmutable**
Toda operación de dinero, cambio de estado, decisión de cumplimiento y acceso a datos sensibles queda registrada en una bitácora de solo-agregado (append-only), con actor, fecha/hora y datos antes/después cuando aplique.
*Cubre: restricción regulatoria; respalda también a Víctor/N3 (registro de intentos de cobro)*

**RF-18 — Reconciliación diaria**
Al cierre de cada día el sistema concilia automáticamente sus registros contra los reportes de corresponsales y pasarelas de pago: cada remesa pagada debe cuadrar con un pago del corresponsal y cada débito con la pasarela. Las diferencias generan un reporte y una alerta a cumplimiento el mismo día.
*Cubre: restricción regulatoria; respalda también a Víctor/N2 (su liquidación cuadra contra lo pagado)* — *(nuevo en v2)*

#### E. Ventanilla del agente

*(sección nueva en v3: la persona Víctor, operario del agente de cobro, reemplazó al analista de cumplimiento)*

**RF-19 — Verificación en ventanilla**
El operario busca la remesa con el código presentado por la receptora; el sistema valida código + documento y responde en un solo paso **pagable / no pagable**, mostrando el monto exacto a entregar y el nombre de la beneficiaria. Ante rechazo, indica el motivo accionable (código vencido, remesa ya cobrada, datos no coinciden) sin exponer datos del remitente.
*Cubre: Víctor/N1*

**RF-20 — Confirmación y liquidación del pago en agente**
Al confirmar la entrega del efectivo, el sistema registra el pago con fecha, hora y agente, genera comprobante para la receptora y para el operario, y abona automáticamente el monto más la comisión del agente a su cuenta de liquidación con SendIt. El cierre diario del agente muestra lo pagado contra lo abonado y cuadra sin intervención manual.
*Cubre: Víctor/N2*

**RF-21 — Protección del operario ante errores y fraudes**
Una remesa pagada queda cerrada de inmediato en el sistema central: cualquier reintento con el mismo código es rechazado en ese y en cualquier otro agente. Los intentos de cobro rechazados quedan registrados con su motivo. Si el agente pierde conexión, el pago no procede (nunca se paga sin autorización en línea del sistema), y así ningún pago válido puede serle desconocido al operario.
*Cubre: Víctor/N3*

#### Matriz de trazabilidad

| Persona | N1 | N2 | N3 |
| :--- | :--- | :--- | :--- |
| María | RF-04, RF-06, RF-07, RF-14 | RF-08, RF-09, RF-13 | RF-02, RF-03, RF-05 |
| Rosa | RF-10 | RF-11, RF-12 | RF-05, RF-11 |
| Víctor | RF-11, RF-19 | RF-14, RF-18, RF-20 | RF-07, RF-17, RF-21 |

Ninguna necesidad queda sin al menos un requerimiento asociado. Los RF de cumplimiento (RF-01, RF-15 a RF-18) responden a la restricción regulatoria del negocio (stakeholders), no a una persona usuaria.

#### Historial de iteraciones

| Versión | Cambio | Origen |
| :--- | :--- | :--- |
| v1 | Envío y cobro básicos: RF-01, RF-04, RF-06, RF-08, RF-09, RF-11 (solo DNI), RF-12–RF-17; autenticación solo con contraseña | Borrador inicial |
| v2 | **Nuevos:** RF-03 (bloqueo de cuenta), RF-07 (idempotencia), RF-10 (SMS a receptora), RF-18 (reconciliación). **Reforzados:** RF-02 (MFA obligatorio), RF-05 (step-up + espera), RF-11 (código de un solo uso) | Brechas del [EVAL iteración 1](../EVAL/iteracion-1.md) (score 6.3/10, FAILED) |
| v3 | **Persona reemplazada:** el analista de cumplimiento (Jorge) sale como persona usuaria y entra Víctor, operario del agente de cobro. **Nuevos:** RF-19 (verificación en ventanilla), RF-20 (liquidación del agente), RF-21 (protección del operario). **Re-mapeados:** RF-01 y RF-15–RF-18 pasan a cubrir la restricción regulatoria (stakeholders) | Feedback del profesor ("el analista es nice to have; en su lugar hay un operario"); validado en [EVAL iteración 3](../EVAL/iteracion-3.md) (PASSED) |
