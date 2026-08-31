# R — Requerimientos

Primer paso del framework: preguntar todo lo necesario para entender qué estamos resolviendo, antes de diseñar nada.

**¿Tenemos claro el o los problemas?**
Enviar dinero entre países hoy es caro, opaco e inseguro: el remitente no sabe cuánto llegará, pierde visibilidad del dinero en tránsito, y una cuenta comprometida o un cobro mal validado significa dinero perdido. Además, mover dinero exige consistencia absoluta (nada de débitos sin pago ni pagos duplicados) y cumplimiento regulatorio (KYC/AML), o el negocio no puede operar. Detalle completo en el [README del lab](../README.md).

**¿Para quién estamos resolviendo el problema?**
El **usuario modelo es el remitente**: un migrante no técnico que envía el fruto de su trabajo a su familia cada mes (María). No diseñamos para un trader ni para un usuario bancarizado sofisticado: diseñamos para alguien que necesita simplicidad, certeza del monto y confianza. Alrededor de ella están la receptora —que puede no tener smartphone ni cuenta bancaria (Rosa)— y el operario del agente que paga la remesa en ventanilla con el efectivo de su propia caja (Víctor). El cumplimiento KYC/AML no es una persona usuaria sino una restricción regulatoria de los stakeholders (ajuste de la iteración 3, por feedback del profesor). Definiciones en [/Personas](../Personas/).

**¿Cuáles son las limitaciones?**
- Regulatorias: KYC obligatorio, screening de sanciones, reportes a reguladores, retención de auditoría por 10 años.
- De consistencia: es dinero — 0 pérdidas, 0 duplicados, RPO 0 en datos financieros.
- Del entorno: la receptora cobra en efectivo con un celular básico (SMS, no push); los corresponsales y pasarelas son sistemas externos que fallan y responden con demora.
- De negocio: corredor piloto EE.UU./España → Perú; picos de carga en quincena y fin de mes (10×).

**Salida de este paso** (en formato lista, con IDs y trazabilidad a personas):

- [Requerimientos Funcionales](../Requerimientos/Funcionales.md) — 21 RF en su versión v3
- [Requerimientos No Funcionales](../Requerimientos/NoFuncionales.md) — 11 RNF medibles

**Validación de los requerimientos (iteraciones):** los requerimientos se evaluaron con las tres personas modelo y el agente Eval-Spec (umbral del lab: 8/10).

| Iteración | Versión | Resultado |
| :--- | :--- | :--- |
| [Iteración 1](../EVAL/iteracion-1.md) | v1 | FAILED — 6.3/10 (63%) |
| [Iteración 2](../EVAL/iteracion-2.md) | v2 | PASSED — 9.6/10 (96%) |
| [Iteración 3](../EVAL/iteracion-3.md) | v3 (personas ajustadas por feedback del profesor) | **PASSED — 9.6/10 (96%)** |
