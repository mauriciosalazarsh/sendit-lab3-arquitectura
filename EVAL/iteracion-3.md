# EVAL — Iteración 3

**Registro de la iteración**

| Campo | Valor |
| :--- | :--- |
| Versión de requerimientos evaluada | v3 (vigente en /Requerimientos/) |
| Fecha | 2026-08-26 |
| Modelo usado | Claude (Fable 5), siguiendo los prompts de /Agents/README.MD |
| Motivo de la iteración | Feedback del profesor: el analista de cumplimiento es "nice to have" y no es un usuario del día a día; en su lugar hay un **operario** |
| Resultado | **PASSED — Calidad 96%** |

**Cambios evaluados respecto de v2:** la persona Jorge (analista de cumplimiento) fue reemplazada por **Víctor, operario del agente de cobro** (/Personas/victor.md). Nuevos RF-19 (verificación en ventanilla), RF-20 (liquidación del agente) y RF-21 (protección del operario). Los RF de cumplimiento (RF-01, RF-15–RF-18) permanecen en el sistema, re-mapeados a la restricción regulatoria (stakeholders). Los RF de María y Rosa no cambiaron.

---

## Paso 1 — Evaluaciones por persona

### María (remitente)

Sus requerimientos no cambiaron entre v2 y v3; la evaluación se repitió y el resultado coincide con la iteración 2.

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 | RF-04, RF-06, RF-07, RF-14 | 5 | Cotización garantizada 10 min antes de confirmar y un solo cobro ante reintentos; verificable comparando cotización, comprobante y cargo. |
| N2 | RF-08, RF-09, RF-13 | 5 | Estados con historial y horas, aviso de cada cambio incluido el cobro, devolución si no se cobra; verificable en el historial. |
| N3 | RF-02, RF-03, RF-05 | 5 | MFA con sesión atada al dispositivo, bloqueo por canal alterno y step-up con espera para beneficiarios; verificable intentando operar sin segundo factor. |

Subtotal Criterio 1: 15/15 · Criterio 2: 4/4 · Puntaje bruto: 19/19 · Score: **10.0/10**
Brechas detectadas: ninguna sobre mis necesidades.

### Rosa (receptora)

Sus requerimientos no cambiaron entre v2 y v3; la evaluación se repitió y el resultado coincide con la iteración 2.

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 | RF-10 | 5 | SMS a mi celular básico cuando la remesa está lista, con monto, remitente y dónde cobrar; verificable con una remesa de prueba. |
| N2 | RF-11, RF-12 | 5 | Cobro en agente con DNI + código, con validación definida; verificable en el punto de cobro. |
| N3 | RF-05, RF-11 | 5 | Código de un solo uso con vencimiento que no viaja completo en el SMS y solo paga junto a mi documento; verificable intentando cobrar con código sin documento. |

Subtotal Criterio 1: 15/15 · Criterio 2: 4/4 · Puntaje bruto: 19/19 · Score: **10.0/10**
Brechas detectadas: ninguna sobre mis necesidades.

### Víctor (operario de agente de cobro)

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 (saber en segundos si pago o no) | RF-19, RF-11 | 5 | RF-19 me da respuesta pagable/no pagable en un paso, con monto exacto y motivo del rechazo, sobre la validación DNI + código de RF-11 (y RNF-08 exige < 2 s); verificable cronometrando una verificación en ventanilla. |
| N2 (pago registrado y caja que cuadra sola) | RF-20, RF-14, RF-18 | 5 | RF-20 registra el pago al confirmar, emite comprobante doble y abona monto + comisión a mi liquidación; RF-18 cuadra a diario lo pagado contra lo abonado; verificable comparando mi cierre de caja contra el reporte. |
| N3 (no quedar expuesto) | RF-21, RF-07, RF-17 | 5 | RF-21 cierra la remesa pagada en el sistema central (reintentos rechazados en cualquier agente), registra los intentos fallidos y prohíbe pagar sin autorización en línea; verificable intentando cobrar dos veces el mismo código. |

Subtotal Criterio 1: 15/15
Criterio 2: 2/4 — mi flujo de ventanilla (verificar → pagar → comprobante) está completo, pero **qué hago cuando mi cierre no cuadra** no está definido: a quién reclamo, con qué evidencia y en qué plazo SendIt me responde y me repone.
Puntaje bruto: 17/19
Score: **8.9/10**

Brechas detectadas: definir el flujo de discrepancias de liquidación del agente (canal de reclamo, evidencia requerida, SLA de resolución y reposición). No bloquea mis necesidades: es la cola de mi flujo de trabajo.

---

## Paso 2 — Reporte Eval-Spec

Verificación: puntajes en valores válidos; las justificaciones de 5 puntos citan RF existentes en v3 e indican cómo verificar; no hubo ajustes.

| Persona | Criterio 1 (/15) | Criterio 2 (/4) | Bruto (/19) | Score (/10) |
| :--- | :--- | :--- | :--- | :--- |
| María | 15 | 4 | 19 | 10.0 |
| Rosa | 15 | 4 | 19 | 10.0 |
| Víctor | 15 | 2 | 17 | 8.9 |
| **PROMEDIO** | | | | **(10.0 + 10.0 + 8.9) / 3 = 28.9 / 3 = 9.6** |

Calidad = 9.6 × 10 = **96%**
Estado: **PASSED** — promedio 9.6 ≥ 8/10 y ninguna persona bajo 7/10 (mínimo: Víctor con 8.9).

**Brechas priorizadas** (no bloquean la aprobación; quedan para una futura iteración)

| # | Impacto | Brecha | Acción sugerida |
| :--- | :--- | :--- | :--- |
| 1 | Bajo | Flujo de discrepancias de liquidación del agente | Extender RF-20: canal de reclamo del agente, evidencia y SLA de resolución/reposición |
| 2 | Bajo | (Heredada de iteración 2) Priorización de la cola de revisión de cumplimiento | Extender RF-16: orden por riesgo y SLA por tipo de alerta |

El conjunto de personas queda alineado con el feedback del profesor (tres usuarios del día a día: remitente, receptora, operario) y los requerimientos v3 se mantienen sobre el umbral de 8/10.
