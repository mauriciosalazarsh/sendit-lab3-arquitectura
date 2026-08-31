# E — Estimar

Cálculos de las necesidades del sistema para funcionar de forma idónea y sin degradación, siguiendo los tres cálculos del framework: servidores, almacenamiento y ancho de banda.

## Entradas

| Entrada | Valor | Origen |
| :--- | :--- | :--- |
| Usuarios totales | 100K al lanzamiento → 1M al año 1 → 10M al año 3 | RNF-10 |
| Usuarios activos mensuales (MAU) | 40% → 400K (sobre 1M, año 1) | Supuesto de industria remesas |
| Remesas por usuario activo | 2 por mes | Supuesto (envío quincenal) |
| Ticket promedio | 200 USD | Supuesto del README |
| Pico de carga | 10× el promedio (quincena y fin de mes) | RNF-10 |

**Volumen de remesas (año 1):** 400K MAU × 2 = 800,000 remesas/mes ≈ **27,000 remesas/día** (~1.9 remesas por segundo en el pico de 10×).

**Requests por día:**

| Fuente de tráfico | Cálculo | Req/día |
| :--- | :--- | ---: |
| Envío de remesa (login, cotizar, confirmar, pagar) | 27K remesas × 20 req | 540K |
| Seguimiento de estado | 27K remesas × 10 consultas | 270K |
| Sesiones de navegación sin envío | 400K MAU × 5 sesiones/mes ÷ 30 × 15 req | ~1,000K |
| **Total** | | **~1.8M req/día** |

RPS promedio = 1.8M / 86,400 ≈ **21 RPS** → pico 10× ≈ **210 RPS** → con margen de seguridad 2×: diseñar para **~500 RPS**.

Logins por segundo: 66K sesiones/día + 27K envíos/día ≈ 93K logins/día ≈ 1 login/s promedio, ~11/s en pico.

## Cálculo 1 — Estimar servidores requeridos

1. **Un CPU core** de un app server (API con I/O a BD, validaciones y llamadas externas) → **20 requests/segundo**.
2. **Un servidor de 16 cores** → 16 × 20 = **320 requests/segundo**.
3. **Para 500 RPS de pico** → 500 / 320 = 1.6 → **2 servidores**, más 1 de redundancia (N+1) = **3 app servers** (año 1).

A esto se suman workers asíncronos para el pipeline de pagos (ver paso L): 2 servidores de workers bastan porque el volumen es 27K remesas/día (~0.3 remesas/segundo en promedio).

## Cálculo 2 — Estimar almacenamiento requerido

1. **Tipos de datos:** transacciones (remesa + asientos contables + eventos de estado), documentos KYC (imágenes), auditoría/logs.
2. **Espacio por tipo:**

| Tipo de dato | Cálculo | Espacio |
| :--- | :--- | ---: |
| Transacción completa (remesa + 6 asientos ledger + eventos + comprobante) | ~10 KB × 800K/mes | 8 GB/mes ≈ **96 GB/año** |
| KYC por usuario (doc frente/reverso + selfie, comprimidos) | ~3 MB × 1M usuarios (una vez) | **3 TB acumulado año 1** |
| Auditoría y logs de acceso | ~50 GB/mes | **600 GB/año** |

3. **Total año 1:** 96 GB + 3 TB + 600 GB ≈ **3.7 TB** → con réplicas y backups (×3): **~11 TB**.

Conclusión: el almacenamiento transaccional es pequeño (cabe en un PostgreSQL bien administrado); lo pesado son los documentos KYC, que van a **object storage** cifrado, no a la base de datos.

## Cálculo 3 — Estimar ancho de banda requerido

1. **Entrada por día:** dominada por subida de KYC: ~3,000 registros nuevos/día × 3 MB = 9 GB/día. El resto es JSON de API: 1.8M req × 2 KB ≈ 3.6 GB/día. Total ≈ **13 GB/día**.
2. **Salida por día:** respuestas JSON: 1.8M req × 5 KB ≈ 9 GB/día + comprobantes/notificaciones ≈ **10 GB/día**.
3. **Ancho de banda:** entrada = 13 GB / 86,400 s ≈ **0.15 MB/s** promedio (~1.5 MB/s en pico). Salida ≈ **0.12 MB/s** promedio (~1.2 MB/s en pico).

## Conclusión del paso

SendIt **no es un problema de volumen** (ni YouTube ni Twitter): 500 RPS de pico y ~4 TB/año se atienden con pocos servidores. El costo real está en los atributos de calidad: **cada request mueve dinero**, así que la arquitectura se diseña alrededor de la consistencia (ledger, idempotencia, RPO 0) y la seguridad (MFA, cifrado, screening), no alrededor del throughput. Esto guía las decisiones del paso D.

---

**Iteración 1 → 2:** la primera estimación solo contaba requests de envío (540K/día) y dio ~6 RPS promedio, lo que sugería "un servidor basta". Al incluir seguimiento y navegación (3.3× más tráfico), el pico 10× de quincena y la redundancia N+1 exigida por RNF-07, el dimensionamiento subió a 3 app servers + 2 workers.
