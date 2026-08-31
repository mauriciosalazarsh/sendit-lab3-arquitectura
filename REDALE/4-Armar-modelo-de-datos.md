# A — Armar el modelo de datos

Tablas, campos y opciones de almacenamiento según lo decidido en el paso D: **PostgreSQL** para todo lo financiero, **object storage** para documentos KYC, **Redis** para cache.

## Tablas SQL (PostgreSQL)

**tabla: users**
campos:
- id (UUID, PK)
- nombre, apellidos
- email, telefono
- pais_residencia
- password_hash
- mfa_secret (cifrado)
- estado_kyc (pendiente | aprobado | rechazado | en_revision)
- estado_cuenta (activa | bloqueada)
- fecha_creacion

**tabla: kyc_documents**
campos:
- id (PK)
- user_id (FK → users)
- tipo (doc_frente | doc_reverso | selfie)
- object_storage_url (referencia al archivo cifrado)
- resultado_verificacion, proveedor, fecha

**tabla: devices**
campos:
- id (PK)
- user_id (FK → users)
- huella_dispositivo, so_version
- fecha_registro, ultimo_acceso
- confiable (bool)

**tabla: beneficiaries**
campos:
- id (PK)
- user_id (FK → users)
- nombre_completo, tipo_documento, num_documento
- pais, medio_entrega (efectivo | cuenta_bancaria)
- datos_cuenta (cifrado, opcional)
- fecha_alta, activo_desde (alta + 30 min, RF-05)

**tabla: quotes**
campos:
- id (PK)
- user_id (FK)
- moneda_origen, moneda_destino
- monto_origen, tipo_cambio, comision, monto_destino
- valida_hasta (creacion + 10 min, RF-04)

**tabla: remittances**
campos:
- id (PK)
- user_id (FK → users), beneficiary_id (FK → beneficiaries)
- quote_id (FK → quotes) — congela TC y comisión
- estado (creada | pagada | en_proceso | retenida | disponible_cobro | cobrada | devuelta)  ← máquina de estados RF-08
- idempotency_key (UNIQUE, RF-07)
- partner_id (FK → partners), referencia_partner
- fecha_creacion, fecha_ultimo_estado

**tabla: remittance_events**  *(historial de la máquina de estados)*
campos:
- id (PK)
- remittance_id (FK → remittances)
- estado_anterior, estado_nuevo
- actor (usuario | sistema | analista | partner)
- fecha_hora

**tabla: ledger_accounts**  *(cuentas contables: fondos de clientes, comisiones, cuentas por pagar a corresponsales…)*
campos:
- id (PK)
- tipo, moneda, nombre

**tabla: ledger_entries**  *(doble partida — RNF-04: la suma de débitos = suma de créditos por transacción)*
campos:
- id (PK)
- transaction_id (agrupa los asientos de una operación)
- account_id (FK → ledger_accounts)
- remittance_id (FK → remittances)
- debe, haber (exactamente uno > 0)
- moneda, fecha
- *(append-only: sin UPDATE ni DELETE; los errores se corrigen con asientos de reversa)*

**tabla: payments**  *(fondeo del remitente)*
campos:
- id (PK)
- remittance_id (FK)
- pasarela, token_medio_pago (nunca el PAN — RNF-02)
- monto, moneda, estado (autorizado | capturado | devuelto)
- referencia_pasarela, fecha

**tabla: payouts**  *(entrega en destino)*
campos:
- id (PK)
- remittance_id (FK)
- tipo (efectivo | deposito)
- codigo_cobro_hash (RF-11 — se guarda el hash, nunca el código en claro)
- codigo_expira, codigo_usado (bool)
- agente_id (FK → agents) / banco_destino
- estado, fecha_confirmacion

**tabla: compliance_cases**  *(cola de revisión — RF-16)*
campos:
- id (PK)
- remittance_id / user_id (FK)
- regla_disparada, score_riesgo
- estado (abierto | aprobado | rechazado | info_solicitada)
- analista_id, decision_motivo, fecha_decision

**tabla: audit_log**  *(RF-17 — append-only, retención 10 años)*
campos:
- id (PK)
- actor_tipo, actor_id
- accion, entidad, entidad_id
- datos_antes, datos_despues (JSON)
- ip, fecha_hora

**tabla: reconciliation_runs / reconciliation_diffs**  *(RF-18)*
campos:
- fecha_corte, fuente (pasarela | corresponsal)
- total_registros, total_cuadrados
- por diferencia: remittance_id, tipo_diferencia, monto, estado_resolucion

**tabla: partners**  *(corresponsales y redes de agentes)*
campos:
- id (PK), nombre, pais, tipo (banco | red_agentes), api_config, activo

**tabla: agents**  *(puntos de cobro operados por personas como Víctor — RF-19/RF-20)*
campos:
- id (PK)
- partner_id (FK → partners)
- nombre, ubicacion, comision_pct, activo

**tabla: agent_settlements**  *(liquidación y cierre diario del agente — RF-20)*
campos:
- id (PK)
- agent_id (FK → agents)
- fecha_corte
- total_pagado, total_comision, total_abonado
- estado (cuadrado | con_diferencia)
- fecha_abono

## Otros tipos de almacenamiento

| Almacenamiento | Qué guarda | Por qué |
| :--- | :--- | :--- |
| **Object storage (S3) cifrado** | Imágenes KYC (~3 TB año 1), comprobantes PDF, archivos de auditoría archivados | Binarios grandes fuera de la BD; la BD solo guarda la URL y metadata |
| **Redis (cache)** | Tipos de cambio vigentes, sesiones activas, contadores de rate limiting, OTPs temporales | Lecturas de alta frecuencia y datos volátiles; permite cotizar en < 1 s (RNF-08) |
| **Cola de mensajes** | Eventos del pipeline de remesas (outbox → workers), jobs de notificación | Desacopla el movimiento de dinero de los sistemas externos (paso D) |

---

**Iteración 1 → 2:** la v1 del modelo guardaba el saldo como un campo `monto` en `remittances` y el código de cobro en claro. La v2 introduce el **ledger de doble partida** (`ledger_accounts` + `ledger_entries` append-only) como única fuente de verdad del dinero, el **hash** del código de cobro con expiración y uso único, la **idempotency_key** única por remesa y el par `reconciliation_*` — consecuencias directas de RNF-04, RF-07, RF-11 y RF-18.
