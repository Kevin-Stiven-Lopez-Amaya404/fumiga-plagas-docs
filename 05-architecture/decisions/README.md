# 05 · Decisiones de arquitectura (ADR)

| ADR | Título | Estado |
|---|---|---|
| [ADR-001](ADR-001-topologia-y-dominios.md) | Topología: método code-sena a escala menor, opción A (monolito modular) | REEMPLAZADO por ADR-004 |
| [ADR-002](ADR-002-stack-tecnologico.md) | Stack tecnológico: **Java 17 + Spring Boot 3**, React + Vite, Expo | **ACEPTADO** 2026-11-28 |
| [ADR-003](ADR-003-modo-sin-conexion.md) | App del técnico sin conexión | **ACEPTADO** 2026-11-29 |
| [ADR-004](ADR-004-microservicios-un-repo-por-servicio.md) | **Microservicios, un repositorio por servicio** | **ACEPTADO** 2026-11-29 |
| [ADR-005](ADR-005-eventos-rabbitmq.md) | Eventos entre microservicios con **RabbitMQ** (outbox + relay) y token de servicio | **ACEPTADO** 2026-11-29 |
| [ADR-006](ADR-006-usuarios-sin-correo.md) | Alta de usuarios con **clave temporal** mientras no haya proveedor de correo | REEMPLAZADO por ADR-007 |
| [ADR-007](ADR-007-correo-y-notifications.md) | Correo con **Gmail SMTP** y microservicio **notifications** (invitación, recuperar clave, avisos) | **ACEPTADO** 2026-11-29 |
| [ADR-008](ADR-008-despliegue-portable.md) | Despliegue **portable** con Docker Compose, Caddy (HTTPS automático) y respaldos diarios | **ACEPTADO** 2026-11-29 |

Estados: PROPUESTO → ACEPTADO → (REEMPLAZADO). Un ADR aceptado no se edita: se reemplaza por uno nuevo.
