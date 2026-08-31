# E — Escalar

La arquitectura base (paso L) cubre la carga inicial. Este paso responde: ¿qué pasa si la carga aumenta y dónde aparecen los cuellos de botella? Siguiendo el formato del curso, se grafica la arquitectura en cada nivel de carga (RNF-10: 100K → 1M → 10M usuarios).

## Nivel 1 — Lanzamiento: < 100K usuarios

Problema típico: ninguno (~50 RPS pico). La arquitectura base del paso L sobra; no sobre-diseñar.

```mermaid
flowchart TB
    U["Usuarios"] --> LB["Load Balancer"]
    LB --> APP["App Servers x3 (N+1)"]
    APP --> REDIS[("Redis: FX, sesiones")]
    APP --> PG[("PostgreSQL Primary + Réplica síncrona")]
    APP -- "outbox" --> MQ[["Message Queue"]]
    MQ --> W["Workers: débito, screening, payout, notificaciones"]
    W --> EXT["Pasarela / Corresponsales / SMS"]
```

## Nivel 2 — Año 1: 1M usuarios (~500 RPS pico)

Problema típico: los picos de quincena (10×) saturan app servers y workers de payout; las lecturas de seguimiento cargan al primary.

Solución: **autoscaling** por horario (los picos son predecibles), **read replicas** para seguimiento y reportes, **CDN** para los estáticos de la app.

```mermaid
flowchart TB
    U["Usuarios"] --> CDN["CDN (estáticos de la app)"]
    U --> LB["Load Balancer"]
    LB --> APP["App Servers (autoscaling 3 → 8 en quincena)"]
    APP --> REDIS[("Redis")]
    APP -- "escrituras" --> PG[("PostgreSQL Primary + Réplica síncrona")]
    APP -- "lecturas de seguimiento" --> RR[("Read Replicas x2")]
    PG --> RR
    APP -- "outbox" --> MQ[["Message Queue"]]
    MQ --> W["Workers (autoscaling por cola)"]
    W --> EXT["Pasarela / Corresponsales / SMS"]
    RR --> BO["Back-office cumplimiento y reportes"]
```

## Nivel 3 — Año 2: ~5M usuarios

Problema típico: las escrituras del ledger y auditoría crecen; el screening se vuelve el paso lento de la saga.

Solución: **particionar el ledger por corredor/país** (sharding funcional: una remesa nunca cruza corredores, así la partición no rompe la consistencia ACID), escalar horizontalmente los **workers de screening** (stateless, con cache local de listas), **archivar auditoría fría** a object storage.

```mermaid
flowchart TB
    U["Usuarios"] --> CDN["CDN"]
    U --> LB["Load Balancer"]
    LB --> APP["App Servers (autoscaling)"]
    APP --> REDIS[("Redis")]
    APP --> ROUTER["Router por corredor"]
    ROUTER --> PG1[("Shard USA→PER: Primary + Réplica")]
    ROUTER --> PG2[("Shard ESP→PER: Primary + Réplica")]
    ROUTER --> PG3[("Shard nuevos corredores")]
    APP -- "outbox" --> MQ[["Message Queue"]]
    MQ --> WS["Workers Screening xN (stateless + cache de listas)"]
    MQ --> W["Workers débito / payout / notificaciones"]
    W --> EXT["Pasarela / Corresponsales / SMS"]
    PG1 -. "auditoría fría por periodo cerrado" .-> S3[("Object Storage: archivo 10 años")]
    PG2 -.-> S3
```

## Nivel 4 — Año 3: 10M usuarios, múltiples corredores

Problema típico: todo a la vez — corredores con regulaciones distintas, equipos más grandes, latencia entre continentes.

Solución: **extraer microservicios** desde los módulos del monolito (primero Pagos/Ledger y Cumplimiento, que ya tienen límites claros), **multi-región** (cada corredor se sirve desde su región, con DR activo-pasivo). El núcleo event-driven ya existe, así que la extracción es evolución, no reescritura.

```mermaid
flowchart TB
    U1["Usuarios corredor América"] --> R1
    U2["Usuarios corredor Europa"] --> R2
    subgraph R1["Región us-east (corredor USA→PER)"]
        GW1["API Gateway"] --> MS1["Servicio Remesas"]
        GW1 --> MS2["Servicio Pagos/Ledger"]
        GW1 --> MS3["Servicio Cumplimiento"]
        MS1 --> MQ1[["Event Bus"]]
        MS2 --> PGA[("Ledger shard América")]
        MQ1 --> MS2
        MQ1 --> MS3
    end
    subgraph R2["Región eu-west (corredor ESP→PER)"]
        GW2["API Gateway"] --> MS4["Servicio Remesas"]
        GW2 --> MS5["Servicio Pagos/Ledger"]
        GW2 --> MS6["Servicio Cumplimiento"]
        MS4 --> MQ2[["Event Bus"]]
        MS5 --> PGE[("Ledger shard Europa")]
        MQ2 --> MS5
        MQ2 --> MS6
    end
    R1 -. "réplica DR activo-pasivo" .-> DR[("Región DR")]
    R2 -.-> DR
```

## Resumen: patrón por nivel de carga

| Nivel | Usuarios | Problema típico en SendIt | Solución |
| :--- | :--- | :--- | :--- |
| 1 — Lanzamiento | < 100K | Ninguno: ~50 RPS pico | Arquitectura base del paso L (LB + 3 app servers + primary/réplica + MQ) |
| 2 — Año 1 | 1M | Picos de quincena 10×; lecturas cargan el primary | Autoscaling + read replicas + CDN |
| 3 — Año 2 | ~5M | Escrituras de ledger; screening lento | Sharding del ledger por corredor + workers screening xN + archivo de auditoría |
| 4 — Año 3 | 10M | Todo a la vez, multi-país | Microservicios (Pagos/Ledger, Cumplimiento) + Event bus + Multi-región + DR |

## Scale out vs. scale up en SendIt

- **Scale out (horizontal):** app servers y workers — son stateless (el estado vive en PostgreSQL/Redis), así que se agregan máquinas detrás del LB según el pico de quincena y se retiran después.
- **Scale up (vertical) primero para la BD primaria:** el ledger exige transacciones ACID en un solo nodo; se sube de máquina hasta donde tenga sentido y recién después se particiona por corredor (nivel 3).

## Cuellos de botella identificados y su mitigación

| Cuello de botella | Señal | Mitigación |
| :--- | :--- | :--- |
| Escrituras al ledger en el primary | Latencia de commit sube en picos | Partición por corredor (nivel 3); réplica síncrona solo para lo financiero |
| Proveedor externo lento (corresponsal caído) | Remesas acumuladas `en_proceso` | La cola absorbe el backlog (el usuario ya tiene su confirmación); reintentos con backoff; failover a corresponsal alterno |
| Screening de sanciones (RNF-11: < 2 s) | Cola de screening crece | Workers stateless escalan horizontal; cache local de listas con actualización diaria |
| SMS/notificaciones en pico de quincena | Retraso de avisos (RNF-08: < 30 s) | Cola dedicada de notificaciones con proveedor SMS redundante |
| Base de reportes de cumplimiento | Consultas pesadas del back-office degradan producción | Read replica dedicada a back-office (nivel 2) |

## Qué NO se escala todavía

Fiel al espíritu del curso (y a la nota del profesor de no adelantar este paso): **no** se implementa hoy sharding, multi-región ni microservicios. Se deja el diseño **preparado** (módulos con límites claros, particionable por corredor, pipeline ya asíncrono) para que cada salto de escala sea una evolución y no una reescritura.

---

**Iteración 1 → 2:** el plan de escala v1 proponía microservicios desde el día uno "porque es fintech". Se descartó con la tabla del curso (startup en fase inicial → overhead operacional alto) y con el paso E: 500 RPS de pico no justifican esa complejidad; la inversión temprana se redirigió a lo que sí es crítico desde el día uno — consistencia (ledger, saga) y seguridad (MFA, screening).
