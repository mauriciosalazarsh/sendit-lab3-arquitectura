# EVAL — Iteración 1

**Registro de la iteración**

| Campo | Valor |
| :--- | :--- |
| Versión de requerimientos evaluada | v1 (borrador inicial) |
| Fecha | 2026-08-26 |
| Modelo usado | Claude (Fable 5), siguiendo los prompts de /Agents/README.MD |
| Resultado | **FAILED — Calidad 63%** |

**Contenido de la v1 evaluada** (ver historial en /Requerimientos/Funcionales.md): registro con KYC (RF-01), autenticación solo con contraseña (RF-02 v1), cotización garantizada (RF-04), beneficiarios sin confirmación reforzada (RF-05 v1), creación y fondeo (RF-06), estados (RF-08), notificaciones al remitente (RF-09), cobro en efectivo solo con DNI (RF-11 v1), depósito en cuenta (RF-12), cancelación (RF-13), comprobante (RF-14), screening (RF-15), reglas AML (RF-16), auditoría (RF-17). No existían: bloqueo de cuenta, idempotencia, SMS a la receptora, código de cobro de un solo uso, reconciliación diaria.

---

## Paso 1 — Evaluaciones por persona

### María (remitente)

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 (saber cuánto llega antes de confirmar) | RF-04, RF-06, RF-14 | 5 | RF-04 garantiza monto destino, TC y comisión por 10 min antes de confirmar; verificable comparando cotización vs. cobrado. |
| N2 (saber dónde está mi dinero) | RF-08, RF-09 | 5 | RF-08 define estados con hora y RF-09 me notifica cada cambio incluido el cobro; verificable en el historial. |
| N3 (que nadie más mueva mi dinero) | RF-02 (v1) | 1 | Solo hay contraseña: no existe segunda barrera ni forma de bloquear mi cuenta si me roban el celular. |

Subtotal Criterio 1: 11/15
Criterio 2: 4/4 — el flujo cotizar → confirmar → pagar → seguir estados → aviso de cobro está completo (RF-04, RF-06, RF-08, RF-09).
Puntaje bruto: 15/19
Score: **7.9/10**

Brechas detectadas: falta un RF de segundo factor obligatorio y un RF de bloqueo inmediato de cuenta desde un canal alterno al celular.

### Rosa (receptora)

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 (enterarme sola por SMS, sin app) | — | 0 | RF-09 notifica solo al remitente; ningún requerimiento me avisa a mí, sigo dependiendo de que mi hija me llame. |
| N2 (cobrar en efectivo sin cuenta) | RF-11 (v1) | 5 | RF-11 define cobro en agente afiliado presentando DNI; verificable en el punto de cobro. |
| N3 (que nadie más cobre mi remesa) | RF-11 (v1) | 1 | Solo se exige DNI: un documento falsificado o un cómplice del agente bastan; no hay código de un solo uso que me proteja. |

Subtotal Criterio 1: 6/15
Criterio 2: 2/4 — existe el cobro, pero el paso "cómo me entero yo de que puedo ir a cobrar y con qué" no está definido.
Puntaje bruto: 8/19
Score: **4.2/10**

Brechas detectadas: crear un RF de notificación por SMS a la receptora (sin app) y reforzar RF-11 con un código de cobro de un solo uso además del DNI.

### Jorge (analista de cumplimiento)

| Necesidad | Requerimientos evaluados | Puntos | Justificación |
| :--- | :--- | :--- | :--- |
| N1 (nadie opera sin KYC ni pasar por listas) | RF-01, RF-15 | 5 | RF-01 impide enviar sin KYC aprobado y RF-15 cruza listas en registro y en cada envío antes de mover dinero; verificable por operación. |
| N2 (retener sospechosas antes del pago) | RF-16 | 5 | RF-16 aplica reglas antes del pago y manda la operación a mi cola con la decisión registrada; verificable con casos de fraccionamiento. |
| N3 (reconstruir todo y cuadrar con corresponsales) | RF-17 | 1 | La auditoría existe, pero no hay reconciliación contra corresponsales: las diferencias se seguirían detectando semanas después. |

Subtotal Criterio 1: 11/15
Criterio 2: 2/4 — la cola de revisión existe, pero no está definido qué pasa después de mi decisión (cómo se libera o devuelve el dinero retenido).
Puntaje bruto: 13/19
Score: **6.8/10**

Brechas detectadas: crear un RF de reconciliación diaria automática con corresponsales y pasarelas, y definir el flujo posterior a la decisión del analista.

---

## Paso 2 — Reporte Eval-Spec

Verificación: los tres puntajes usan valores válidos (0/1/5 y 0/2/4); las justificaciones de 5 puntos citan RF existentes en v1 e indican cómo verificar; no hubo ajustes.

| Persona | Criterio 1 (/15) | Criterio 2 (/4) | Bruto (/19) | Score (/10) |
| :--- | :--- | :--- | :--- | :--- |
| María | 11 | 4 | 15 | 7.9 |
| Rosa | 6 | 2 | 8 | 4.2 |
| Jorge | 11 | 2 | 13 | 6.8 |
| **PROMEDIO** | | | | **(7.9 + 4.2 + 6.8) / 3 = 18.9 / 3 = 6.3** |

Calidad = 6.3 × 10 = **63%**
Estado: **FAILED** — el promedio 6.3 está bajo el umbral de 8/10 y Rosa (4.2) y Jorge (6.8) están bajo el piso de 7/10.

**Brechas priorizadas**

| # | Impacto | Brecha | Acción sobre los requerimientos |
| :--- | :--- | :--- | :--- |
| 1 | Alto — la receptora queda fuera del sistema | Rosa/N1: nadie le avisa que puede cobrar | Crear **RF-10**: SMS a la receptora al quedar Disponible para cobro, sin requerir app |
| 2 | Alto — riesgo directo de robo de remesas | Rosa/N3: el DNI solo no protege el cobro | Reforzar **RF-11**: código de cobro de un solo uso, con vencimiento, exigido junto al DNI |
| 3 | Alto — riesgo de robo de cuentas | María/N3: sin MFA ni bloqueo | Reforzar **RF-02** (MFA obligatorio) y crear **RF-03** (bloqueo inmediato por canal alterno); reforzar **RF-05** (step-up en beneficiarios) |
| 4 | Medio — diferencias con corresponsales invisibles | Jorge/N3: sin reconciliación | Crear **RF-18**: reconciliación diaria con reporte y alerta el mismo día |
| 5 | Medio — dobles cobros ante reintentos | Consistencia del flujo de pago | Crear **RF-07**: idempotencia en todas las operaciones de dinero |

Decisión: corregir los requerimientos (v2) y repetir la evaluación en la iteración 2.
