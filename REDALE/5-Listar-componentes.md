# L — Listar los componentes

Diagramación de la arquitectura en base a todo lo mapeado en los pasos previos. Se muestran las dos iteraciones del diseño.

## Iteración 1 — Arquitectura base (descartada como diseño final)

Diagrama mínimo para la carga estimada (500 RPS pico): balanceador, app servers y una base de datos.

```mermaid
flowchart TB
    U["Remitente (app móvil / web)"] --> LB["Load Balancer"]
    LB --> AS1["Application Server"]
    LB --> AS2["Application Server"]
    AS1 --> DB[("PostgreSQL")]
    AS2 --> DB
    AS1 -. "llamada síncrona" .-> PSP["Pasarela de pagos"]
    AS1 -. "llamada síncrona" .-> PARTNER["Corresponsal en destino"]
```

**Por qué no basta:** el dinero se mueve con llamadas síncronas a sistemas externos dentro del request del usuario. Si el corresponsal falla después del débito, la remesa queda en un estado inconsistente (viola RNF-04) y el reintento puede duplicar el cobro. Además no hay redundancia de BD (viola RNF-06) ni componentes de cumplimiento (viola RF-15/RF-16).

## Iteración 2 — Arquitectura final

Building blocks aplicados según la tabla del curso: API Gateway (auth + rate limiting), Load Balancer (más de un app server), Cache Redis (cotizaciones y sesiones), Message Queue (el pipeline de dinero puede y debe ser asíncrono), Primary/Replica DB (lecturas de seguimiento superan a las escrituras), Object Storage (KYC).

```mermaid
flowchart TB
    subgraph Clientes
        U["Remitente (app móvil / web)"]
        AG["Agente de cobro (POS / portal)"]
        AN["Analista de cumplimiento (back-office)"]
    end
    U --> WAF["WAF + CDN"]
    AG --> WAF
    AN --> WAF
    WAF --> GW["API Gateway (authn MFA, rate limit, Idempotency-Key)"]
    GW --> LB["Load Balancer"]
    LB --> APP["App Servers x3 (monolito modular)"]

    subgraph Monolito modular
        APP --> MID["Módulo Identidad y KYC"]
        APP --> MCOT["Módulo Cotización FX"]
        APP --> MREM["Módulo Remesas (máquina de estados)"]
        APP --> MCUMP["Módulo Cumplimiento"]
    end

    MCOT --> REDIS[("Redis: FX, sesiones, OTP")]
    MID --> S3[("Object Storage cifrado: KYC, comprobantes")]
    MREM --> PG[("PostgreSQL Primary + Réplica síncrona: remesas, ledger, auditoría")]
    PG --> PGR[("Read Replicas: seguimiento y reportes")]

    MREM -- "outbox" --> MQ[["Message Queue (eventos de la saga)"]]
    MQ --> W1["Worker Débito (pasarela)"]
    MQ --> W2["Worker Screening AML / sanciones"]
    MQ --> W3["Worker Payout (corresponsal)"]
    MQ --> W4["Worker Notificaciones (push / SMS / email)"]
    MQ --> W5["Worker Reconciliación diaria"]

    W1 --> PSP["Pasarela de pagos (PCI DSS, tokenización)"]
    W2 --> LISTAS["Proveedor listas sanciones / PEP"]
    W2 --> MCUMP
    W3 --> PARTNER["Corresponsales: bancos y redes de agentes"]
    W4 --> SMS["Gateway SMS (Rosa, sin app)"]
    W5 --> PARTNER
    W5 --> PSP
    MID --> IDV["Proveedor verificación de identidad (KYC)"]
    MCOT --> FX["Proveedor de tipo de cambio"]
    PSP -- "webhook" --> GW
    PARTNER -- "webhook" --> GW
```

## Inventario de componentes

| Componente | Qué hace en SendIt | Requerimiento que sostiene |
| :--- | :--- | :--- |
| WAF + CDN | Filtra ataques, sirve estáticos de la app | RNF-02 |
| API Gateway | Autenticación MFA, rate limiting, validación de Idempotency-Key | RF-02, RF-07, RNF-01 |
| Load Balancer | Distribuye entre los 3 app servers (N+1 del paso E) | RNF-07 |
| App servers (monolito modular) | Camino síncrono: registro, cotización, creación de remesa, consultas | RF-01–RF-08 |
| PostgreSQL primary + réplica síncrona | Fuente de verdad financiera: remesas, ledger doble partida, auditoría; RPO 0 | RNF-04, RNF-06 |
| Read replicas | Lecturas de seguimiento y reportes sin cargar al primary | RNF-08 |
| Redis | Cotizaciones FX, sesiones, rate limiting, OTPs | RF-04, RNF-08 |
| Object storage cifrado | Documentos KYC y comprobantes | RF-01, RNF-02 |
| Message queue + outbox | Pipeline de la saga de dinero; sin eventos perdidos ni duplicados | RNF-04, RF-07 |
| Workers (débito, screening, payout, notificaciones, reconciliación) | Cada paso del movimiento de dinero, aislado y reintentable | RF-09–RF-11, RF-15, RF-16, RF-18 |
| Integraciones externas | Pasarela PCI, proveedor KYC, FX, listas de sanciones, corresponsales, SMS | RF-01, RF-04, RF-11, RF-15 |
| Back-office de cumplimiento | Cola de revisión y decisiones del analista | RF-16, RF-17 |

## Flujo de datos principal (remesa feliz)

1. María cotiza → Módulo Cotización lee FX de Redis → cotización garantizada 10 min (RF-04).
2. María confirma con Idempotency-Key → Módulo Remesas crea la remesa `creada` + asientos + evento outbox **en una sola transacción**.
3. Worker Débito captura el pago en la pasarela → remesa `pagada` (asientos de débito).
4. Worker Screening cruza listas y reglas AML → pasa → `en_proceso` (si dispara regla → `retenida` + caso a la cola de revisión de cumplimiento).
5. Worker Payout ordena el pago al corresponsal → `disponible_cobro`; genera código de un solo uso.
6. Worker Notificaciones: push a María (RF-09) y SMS a Rosa con instrucciones (RF-10).
7. Rosa cobra en la ventanilla de Víctor: él verifica DNI + código (respuesta pagable/no pagable, RF-19), entrega el efectivo y confirma → `cobrada` → push final a María y abono a la liquidación del agente (RF-20).
8. Esa noche, Worker Reconciliación cuadra el día contra pasarela y corresponsal (RF-18).
