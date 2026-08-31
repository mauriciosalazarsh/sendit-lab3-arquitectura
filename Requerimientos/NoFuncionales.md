### Requerimientos No Funcionales — SendIt

Cada requerimiento indica un valor medible y la condición en que se mide. Un requerimiento sin número no se puede verificar. Los dos atributos de calidad que dominan este sistema son **seguridad** y **consistencia de datos** (estamos moviendo dinero).

#### Seguridad

**RNF-01 — Autenticación y sesiones**
El acceso exige MFA (RF-02). Las sesiones expiran a los 15 minutos de inactividad; 5 intentos fallidos de acceso bloquean el ingreso por 30 minutos y notifican al usuario. Las operaciones sensibles (nuevo beneficiario, envío sobre el límite configurado, cambio de datos de contacto) exigen re-autenticación (step-up).

**RNF-02 — Cifrado y protección de datos**
Todo el tráfico va cifrado con TLS 1.3. Los datos en reposo (PII, documentos KYC, datos financieros) se cifran con AES-256. Los datos de tarjeta nunca se almacenan en SendIt: se tokenizan en una pasarela certificada PCI DSS. Ningún dato sensible aparece en logs.

**RNF-03 — Control de acceso interno**
El personal de SendIt accede con roles de mínimo privilegio: un analista ve solo lo necesario para su cola de revisión; nadie puede modificar saldos o estados manualmente sin un flujo de aprobación de dos personas. Todo acceso interno queda auditado (RF-17).

#### Consistencia de datos

**RNF-04 — Integridad financiera**
Ninguna operación puede perder ni duplicar dinero: los movimientos se registran en un libro contable de doble partida cuya suma debe cuadrar en todo momento (invariante verificada de forma continua). Las operaciones de dinero son transacciones ACID y todos los endpoints de dinero son idempotentes (RF-07). Resultado esperado: 0 remesas perdidas o duplicadas.

**RNF-05 — Reconciliación**
La reconciliación diaria (RF-18) debe cubrir el 100% de las operaciones del día y cerrar con diferencias en 0 o con cada diferencia alertada dentro de las 24 horas.

**RNF-06 — Recuperación ante fallas**
Ante caída del sistema: RTO de 15 minutos y **RPO de 0 para datos financieros** (réplica síncrona: ninguna transacción confirmada al usuario puede perderse). Una remesa interrumpida a mitad de proceso debe retomar o revertir sola, nunca quedar en un estado intermedio invisible.

#### Desempeño y disponibilidad

**RNF-07 — Disponibilidad**
Las funciones críticas (cotizar, enviar, consultar estado, autorizar cobro en agente) deben estar disponibles el 99.95% del tiempo, medido mensualmente.

**RNF-08 — Latencia**
Cotización en menos de 1 segundo (p95). Confirmación de envío en menos de 3 segundos (p95). Notificación de cambio de estado entregada en menos de 30 segundos. Autorización de cobro en agente en menos de 2 segundos (p95).

**RNF-09 — Tiempo de entrega de la remesa**
En el corredor piloto, una remesa que pasa el screening automático debe quedar Disponible para cobro en menos de 15 minutos desde el pago, en el 95% de los casos.

#### Escala y cumplimiento

**RNF-10 — Escalabilidad**
El sistema debe soportar 100 mil usuarios al lanzamiento, 1 millón al año 1 y 10 millones al año 3, manteniendo RNF-07 y RNF-08 en cada etapa, considerando picos de quincena y fin de mes de 10× el tráfico promedio.

**RNF-11 — Cumplimiento regulatorio**
El screening de sanciones responde en menos de 2 segundos por operación. El KYC automático resuelve en menos de 5 minutos y la revisión manual en menos de 24 horas. La bitácora de auditoría se retiene 10 años y es inalterable.

#### Cobertura de las metas del enunciado

| Meta del enunciado | Requerimiento |
| :--- | :--- |
| Enviar remesas entre países | RF-04, RF-06, RF-11, RF-12 |
| Seguridad (tema muy importante) | RNF-01, RNF-02, RNF-03, RF-02, RF-03, RF-05, RF-11 |
| Consistencia de datos (es dinero) | RNF-04, RNF-05, RNF-06, RF-07, RF-18 |
| Usuario modelo bien identificado | María (remitente) — ver /Personas |
