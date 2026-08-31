# SendIt — Sistema de Remesas Internacionales

Lab 3 — Arquitectura de Software. Diseño top-down aplicando el framework **R.E.D.A.L.E.**

### Definición del Problema

Millones de migrantes envían dinero a sus familias en otros países. Hoy lo hacen por canales caros y opacos:

* **Comisiones y tipo de cambio ocultos:** el remitente no sabe cuánto va a llegar exactamente al otro lado hasta que la familia cobra. Entre comisión fija, margen cambiario y cobros del corresponsal, puede perder 8–12% del envío.
* **Incertidumbre durante el envío:** una vez entregado el dinero, el remitente pierde visibilidad. No sabe si ya llegó, si está retenido o si su madre ya lo cobró; termina confirmando por WhatsApp.
* **Fraude y robo de cuentas:** estamos hablando de dinero. Una cuenta comprometida significa que un tercero puede vaciar los ahorros del remitente o cobrar una remesa ajena. La seguridad no es un extra: es requisito de existencia del negocio.
* **Dinero que no puede "perderse":** un débito sin pago, un pago duplicado o un estado inconsistente entre nuestro sistema y el corresponsal es inaceptable. La consistencia de datos es tan crítica como la seguridad.
* **El receptor no siempre está bancarizado:** en el país de destino, quien cobra muchas veces no tiene cuenta bancaria ni smartphone; necesita cobrar en efectivo en un punto cercano.

### Alcance del Sistema

Corredor piloto: **EE.UU. / España → Perú** (USD/EUR → PEN), con miras a abrir más corredores en LatAm.

| Qué SÍ cubre el sistema | Qué NO cubre el sistema |
| :--- | :--- |
| Registro y verificación de identidad (KYC) del remitente | No es una billetera de ahorro ni paga intereses |
| Cotización garantizada (tipo de cambio + comisión) antes de confirmar | No hace préstamos ni adelantos |
| Envío, seguimiento por estados y notificaciones | No opera criptomonedas |
| Entrega por depósito en cuenta o efectivo en red de agentes | No maneja la logística física del efectivo del agente |
| Cumplimiento: screening de sanciones, reglas AML, auditoría, reconciliación | No reemplaza los sistemas internos del banco corresponsal |

### Usuarios y Clientes

**Usuarios** (operan el sistema en su día a día):

* **Remitente** — el usuario modelo. Migrante que trabaja en el extranjero y envía dinero a su familia cada mes. El sistema existe para él/ella: todo el diseño parte de sus necesidades. Ver [Personas/maria.md](Personas/maria.md).
* **Receptor** — familiar en el país de destino que cobra la remesa. Interactúa por SMS y en el punto de cobro; puede no tener la app. Ver [Personas/rosa.md](Personas/rosa.md).
* **Operario del agente de cobro** — atiende la ventanilla donde se paga la remesa en efectivo: verifica, paga con su caja y liquida contra SendIt. Ver [Personas/victor.md](Personas/victor.md). *(En la iteración 3 reemplazó al analista de cumplimiento, que por feedback del profesor es "nice to have" y no un usuario del día a día — ver [Personas/jorge.md](Personas/jorge.md), conservado como registro.)*

**Clientes o Stakeholders** (deciden o supervisan, no lo usan a diario):

* Gerencia de SendIt (modelo de negocio: comisión por envío + margen cambiario transparente).
* Reguladores financieros de cada país (en Perú, SBS) y auditores externos. El cumplimiento KYC/AML entra al diseño como **restricción regulatoria** de estos stakeholders (RF-01, RF-15–RF-18), no como persona usuaria.
* Bancos y redes de agentes corresponsales que ejecutan el pago en destino.

### Supuestos

* SendIt opera con licencias de transferencia de fondos en origen y convenios con corresponsales en destino; el detalle legal está fuera del alcance del diseño.
* El fondeo del remitente es con tarjeta de débito o cuenta bancaria propia (no efectivo en origen).
* Ticket promedio de remesa: ~200 USD. Los envíos se concentran en quincena y fin de mes (picos de carga).
* El receptor puede cobrar en efectivo presentando su documento de identidad en un agente afiliado.

---

## Entregables del lab

| Entregable | Ubicación |
| :--- | :--- |
| R — Requerimientos (funcionales y no funcionales, markdown) | [Requerimientos/](Requerimientos/) · [REDALE/1-Requerimientos.md](REDALE/1-Requerimientos.md) |
| E — Estimar (servidores, almacenamiento, ancho de banda) | [REDALE/2-Estimar.md](REDALE/2-Estimar.md) |
| D — Diseñar el servicio (arquitectura, API, SQL vs NoSQL, seguridad) | [REDALE/3-Disenar-el-servicio.md](REDALE/3-Disenar-el-servicio.md) |
| A — Armar el modelo de datos | [REDALE/4-Armar-modelo-de-datos.md](REDALE/4-Armar-modelo-de-datos.md) |
| L — Listar los componentes (diagramas) | [REDALE/5-Listar-componentes.md](REDALE/5-Listar-componentes.md) |
| E — Escalar (patrones por nivel de carga) | [REDALE/6-Escalar.md](REDALE/6-Escalar.md) |
| EVAL de requerimientos (umbral 8/10) | [EVAL/](EVAL/) |
| Personas modelo y agentes de evaluación | [Personas/](Personas/) · [Agents/](Agents/) |

## Iteraciones del diseño

El diseño se trabajó en dos iteraciones, visibles en cada entregable:

| | Iteración 1 | EVAL / hallazgo | Iteración 2 |
| :--- | :--- | :--- | :--- |
| Requerimientos | v1: envío y cobro básicos, autenticación solo con contraseña | **EVAL 6.3/10 — FAILED** ([EVAL/iteracion-1.md](EVAL/iteracion-1.md)): la receptora sin app no se entera de nada, el cobro solo con DNI es inseguro, no hay MFA ni bloqueo de cuenta, falta reconciliación | v2: +RF de notificación SMS a receptora, código de cobro de un solo uso, MFA + step-up + bloqueo, reconciliación diaria e idempotencia → **EVAL 9.6/10 — PASSED** ([EVAL/iteracion-2.md](EVAL/iteracion-2.md)) |
| Personas y requerimientos v3 | Tercera persona: analista de cumplimiento (Jorge) | Feedback del profesor: el analista es "nice to have", no un usuario del día a día; en su lugar hay un **operario** | v3: entra Víctor (operario del agente de cobro) con RF-19/20/21 de ventanilla y liquidación; cumplimiento pasa a restricción regulatoria → **EVAL 9.6/10 — PASSED** ([EVAL/iteracion-3.md](EVAL/iteracion-3.md)) |
| Diseño del servicio | Monolito 3-tier; débito y pago en una sola transacción síncrona contra el corresponsal | Riesgo de doble débito y estados inconsistentes si el corresponsal falla a mitad de la operación | Pipeline event-driven: saga + outbox + ledger de doble partida + máquina de estados ([REDALE/3-Disenar-el-servicio.md](REDALE/3-Disenar-el-servicio.md)) |
| Componentes | Diagrama base (LB + app servers + BD) | El dinero no puede depender de un solo servidor ni de llamadas síncronas externas | Diagrama final con colas, workers, réplicas e integraciones desacopladas ([REDALE/5-Listar-componentes.md](REDALE/5-Listar-componentes.md)) |
