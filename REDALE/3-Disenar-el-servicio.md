# D — Diseñar el servicio

Qué debemos construir y cómo: elección de arquitectura de alto nivel, tipo de persistencia y diseño de la API. En este paso se define el alcance y las expectativas de la arquitectura.

## Elección de arquitectura (con iteraciones)

**Iteración 1 — descartada.** Monolito 3-tier puro: la app llama a un solo backend que, en una misma operación síncrona, debita la tarjeta, convierte la moneda y ordena el pago al corresponsal. Se descartó al analizar fallas: si el corresponsal se cae **después** del débito y **antes** de confirmar el pago, el usuario pagó y nadie sabe si la remesa existe — exactamente el estado inconsistente que RNF-04 prohíbe. Además, reintentar la llamada completa puede duplicar el débito.

**Iteración 2 — elegida.** **Monolito modular 3-tier para el camino síncrono + pipeline event-driven para el movimiento de dinero:**

- Lo que el usuario espera en línea (login, cotizar, crear la remesa, consultar estado) se atiende síncrono en un monolito modular (equipo pequeño, MVP, dominio aún en aprendizaje — según la tabla de patrones del curso, monolito es lo correcto en esta etapa; los módulos internos con límites claros permiten extraer microservicios después).
- El movimiento de dinero (debitar → registrar en ledger → ordenar pago → confirmar) corre **asíncrono** sobre una cola de mensajes, como una **saga** con pasos compensables: cada paso es una transacción local ACID, publica su evento vía **outbox** (el evento se escribe en la misma transacción que el dato) y avanza la máquina de estados de la remesa (RF-08). Si un paso externo falla, el paso compensatorio revierte (devolución al medio de pago), nunca queda dinero "en el aire".
- Justificación con la tabla del curso: *event-driven* aplica porque el workflow es asíncrono por naturaleza (el corresponsal confirma cuando confirma) y el usuario no necesita respuesta síncrona del pago final, solo del registro de su orden.

## Persistencia: ¿SQL o NoSQL?

| Dato | Elección | Por qué |
| :--- | :--- | :--- |
| Remesas, ledger, usuarios, beneficiarios, decisiones de cumplimiento | **SQL (PostgreSQL)** | Es dinero: necesitamos ACID, integridad referencial y transacciones multi-tabla (débito + asientos + estado en un commit). La escala (~27K remesas/día) está muy dentro de lo que maneja un PostgreSQL con réplica síncrona (RPO 0, RNF-06). |
| Documentos KYC (imágenes) | **Object storage cifrado (tipo S3)** | Binarios grandes que la BD no debe cargar; la BD guarda solo la metadata y la referencia. |
| Cotizaciones FX vigentes, sesiones, rate limiting | **Cache (Redis)** | Lectura frecuente y volátil; el tipo de cambio se refresca cada pocos segundos y se lee en cada cotización (RNF-08: cotización < 1 s). |
| Auditoría (RF-17) | **Tabla append-only en SQL** (año 1) | Solo-agregado con retención de 10 años; se archiva a object storage por periodo cerrado. |

## API Design

REST con JSON (según la tabla del curso: CRUD estándar + mobile backend). Todos los endpoints que mueven dinero exigen el header **`Idempotency-Key`** (RF-07); los sensibles exigen step-up (RNF-01).

```
POST /auth/login              autenticación (contraseña + MFA)          RF-02
POST /auth/lock               bloqueo inmediato de cuenta               RF-03
POST /users                   registro                                  RF-01
POST /users/kyc               subir documentos KYC                      RF-01
GET  /quotes?from=USD&to=PEN&amount=200   cotización garantizada        RF-04
POST /beneficiaries           crear beneficiario (step-up)              RF-05
POST /remittances             crear remesa (Idempotency-Key)            RF-06, RF-07
GET  /remittances/{id}        estado actual + historial                 RF-08
POST /remittances/{id}/cancel cancelación y devolución                  RF-13
GET  /remittances/{id}/receipt  comprobante                             RF-14
POST /agents/payouts/verify   agente valida DNI + código de cobro       RF-11, RF-19
POST /agents/payouts/confirm  agente confirma la entrega del efectivo   RF-20
GET  /agents/settlement       liquidación y cierre diario del agente    RF-20
POST /webhooks/psp            confirmaciones de la pasarela de pago     (externo)
POST /webhooks/partner        confirmaciones del corresponsal           (externo)
GET  /compliance/queue        cola de revisión del analista             RF-16
POST /compliance/cases/{id}/decision   aprobar / rechazar / pedir info  RF-16
```

## Mecanismos de seguridad (hint del lab)

Defensa en capas, cada una trazable a un requerimiento:

1. **Perímetro:** WAF + rate limiting en el API Gateway; TLS 1.3 obligatorio (RNF-02).
2. **Autenticación:** contraseña + MFA (TOTP/biometría), sesión atada al dispositivo, expiración a 15 min, bloqueo tras 5 intentos (RF-02, RNF-01).
3. **Autorización por operación:** step-up para beneficiarios nuevos y montos altos; espera de 30 min para el primer envío a un beneficiario nuevo (RF-05) — neutraliza el escenario "me robaron el celular con la sesión abierta".
4. **Canal alterno de emergencia:** bloqueo de cuenta desde web o teléfono (RF-03).
5. **Datos:** AES-256 en reposo, tarjetas tokenizadas en pasarela PCI DSS — SendIt nunca almacena PAN (RNF-02); mínimo privilegio y aprobación a dos personas para acciones internas (RNF-03).
6. **Entrega:** el cobro en efectivo exige DNI + código de un solo uso con vencimiento; el SMS nunca lleva el código completo (RF-10, RF-11).
7. **Cumplimiento:** screening de sanciones y reglas AML **antes** de pagar; todo auditado en bitácora append-only (RF-15–RF-17).

## Mecanismos de consistencia (es dinero)

- **Ledger de doble partida:** todo movimiento genera asientos que suman cero; la invariante se verifica de forma continua (RNF-04).
- **Saga con outbox:** cada paso del pipeline es una transacción local + evento publicado atómicamente; sin eventos fantasma ni pasos perdidos.
- **Idempotencia extremo a extremo:** claves de idempotencia en la API y deduplicación por evento en los workers (RF-07).
- **Máquina de estados estricta:** solo transiciones válidas (RF-08); un estado terminal (Cobrada/Devuelta) es inmutable.
- **Réplica síncrona de la BD financiera:** RPO 0 (RNF-06).
- **Reconciliación diaria** contra pasarela y corresponsales con alerta el mismo día (RF-18, RNF-05).

## Alcance y expectativas de la arquitectura

Con esto queda definido: monolito modular + pipeline event-driven, PostgreSQL como fuente de verdad financiera, Redis y object storage como apoyos, API REST idempotente, seguridad en capas y consistencia por saga + ledger. El paso A detalla el modelo de datos y el paso L diagrama los componentes.
