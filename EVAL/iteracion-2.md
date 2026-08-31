# EVAL — Iteración 2

**Registro de la iteración**

| Campo | Valor |
| :--- | :--- |
| Versión de requerimientos evaluada | v2 (vigente en /Requerimientos/) |
| Fecha | 2026-08-26 |
| Modelo usado | Claude (Fable 5), siguiendo los prompts de /Agents/README.MD |
| Resultado | **PASSED — Calidad 96%** |

**Cambios evaluados respecto de v1:** nuevos RF-03 (bloqueo de cuenta), RF-07 (idempotencia), RF-10 (SMS a receptora), RF-18 (reconciliación diaria); reforzados RF-02 (MFA), RF-05 (step-up + espera de 30 min), RF-11 (código de cobro de un solo uso).

---

## Paso 1 — Evaluaciones por persona

### María (remitente)

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 (saber cuánto llega antes de confirmar) | RF-04, RF-06, RF-07, RF-14 | 5 | RF-04 garantiza monto/TC/comisión 10 min antes de confirmar y RF-07 asegura un solo cobro ante reintentos; verificable comparando cotización, comprobante y cargo. |
| N2 (saber dónde está mi dinero) | RF-08, RF-09, RF-13 | 5 | RF-08 me muestra estado e historial con horas, RF-09 me avisa cada cambio incluido el cobro, y RF-13 me devuelve el dinero si no se cobra; verificable en el historial. |
| N3 (que nadie más mueva mi dinero) | RF-02, RF-03, RF-05 | 5 | RF-02 exige segundo factor y ata la sesión al dispositivo, RF-03 me deja bloquear desde web o teléfono si me roban el celular, y RF-05 frena beneficiarios nuevos con step-up y espera; verificable intentando operar sin el segundo factor. |

Subtotal Criterio 1: 15/15
Criterio 2: 4/4 — flujo completo: registro → cotizar → confirmar → pagar → estados → aviso de cobro, con salidas definidas para cancelar y bloquear.
Puntaje bruto: 19/19
Score: **10.0/10**

Brechas detectadas: ninguna sobre mis necesidades.

### Rosa (receptora)

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 (enterarme sola por SMS, sin app) | RF-10 | 5 | RF-10 me manda SMS a mi celular básico cuando la remesa está lista, con monto, remitente y dónde cobrar; verificable enviando una remesa de prueba. |
| N2 (cobrar en efectivo sin cuenta) | RF-11, RF-12 | 5 | RF-11 define el cobro en agente con DNI + código y qué valida el agente; verificable en el punto de cobro. |
| N3 (que nadie más cobre mi remesa) | RF-05, RF-11 | 5 | El código es de un solo uso, vence, no viaja completo en el SMS y solo paga junto con mi documento; RF-05 evita que desvíen el envío a otro beneficiario; verificable intentando cobrar con código sin documento. |

Subtotal Criterio 1: 15/15
Criterio 2: 4/4 — mi flujo está completo: me llega el SMS → voy al agente → presento DNI y código → cobro; el código usado queda inutilizado.
Puntaje bruto: 19/19
Score: **10.0/10**

Brechas detectadas: ninguna sobre mis necesidades.

### Jorge (analista de cumplimiento)

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 (nadie opera sin KYC ni pasar por listas) | RF-01, RF-15 | 5 | Sin KYC aprobado no se envía (RF-01) y cada registro y envío cruza listas antes de mover dinero (RF-15); verificable por operación. |
| N2 (retener sospechosas antes del pago) | RF-16 | 5 | Reglas antes del pago, estado Retenida, cola con historial y decisión registrada con motivo; verificable con un caso de fraccionamiento. |
| N3 (reconstruir todo y cuadrar con corresponsales) | RF-17, RF-18, RF-14 | 5 | Auditoría append-only de operaciones y accesos (RF-17) más reconciliación diaria al 100% con alerta el mismo día (RF-18); verificable reconstruyendo una remesa de extremo a extremo. |

Subtotal Criterio 1: 15/15
Criterio 2: 2/4 — mi flujo de trabajo mejora (retener → revisar → aprobar/rechazar queda definido en RF-16), pero qué información veo primero en la cola y cómo se priorizan las alertas entre sí sigue sin definirse.
Puntaje bruto: 17/19
Score: **8.9/10**

Brechas detectadas: definir la priorización de la cola de revisión (orden, SLA por alerta). No bloquea mis necesidades: es mejora de mi flujo de trabajo.

---

## Paso 2 — Reporte Eval-Spec

Verificación: puntajes en valores válidos; las justificaciones de 5 puntos citan RF existentes en v2 e indican cómo verificar; no hubo ajustes.

| Persona | Criterio 1 (/15) | Criterio 2 (/4) | Bruto (/19) | Score (/10) |
| :--- | :--- | :--- | :--- | :--- |
| María | 15 | 4 | 19 | 10.0 |
| Rosa | 15 | 4 | 19 | 10.0 |
| Jorge | 15 | 2 | 17 | 8.9 |
| **PROMEDIO** | | | | **(10.0 + 10.0 + 8.9) / 3 = 28.9 / 3 = 9.6** |

Calidad = 9.6 × 10 = **96%**
Estado: **PASSED** — promedio 9.6 ≥ 8/10 y ninguna persona bajo 7/10 (mínimo: Jorge con 8.9).

**Brechas priorizadas** (no bloquean la aprobación; quedan para una futura iteración)

| # | Impacto | Brecha | Acción sugerida |
| :--- | :--- | :--- | :--- |
| 1 | Bajo | Priorización de la cola de revisión de cumplimiento | Extender RF-16: orden de la cola por riesgo y SLA por tipo de alerta |

Con los requerimientos aprobados sobre el umbral de 8/10 exigido por el lab, el diseño continúa con los pasos E-D-A-L-E del framework sobre la base de la v2.
