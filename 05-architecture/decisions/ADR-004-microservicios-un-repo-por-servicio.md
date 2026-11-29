# ADR-004: Microservicios, un repositorio por servicio

**Estado:** ACEPTADO · **Fecha:** 2026-11-29 · **Reemplaza a:** [ADR-001](ADR-001-topologia-y-dominios.md) (solo la topología; el método se mantiene)

## Contexto
ADR-001 eligió un monolito modular en un solo repositorio. El 2026-11-29 el dueño decidió: *"todo va a ser construido por microservicios, esa es la metodología"*, con un repositorio por pieza, para trabajar ordenado como code-sena.

## Decisión
1. **Un microservicio por dominio**, cada uno desplegable por separado, en Java 17 + Spring Boot 3, con DDD + hexagonal (`<dominio>-core` puro, `<dominio>-adapters`, `<dominio>-app`).
2. **Una base de datos por servicio:** cada servicio es dueño de su esquema y de su repo de migraciones `fumiga-plagas-<dominio>-db`. Ningún servicio lee el esquema de otro.
3. **Comunicación:** HTTP síncrono por la API pública del otro servicio (p. ej. operations → customers para datos de sede y estaciones), y eventos con Outbox para lo asíncrono.
4. **Seguridad:** iam-service emite el JWT; los demás lo validan con el mismo secreto (`FUMIGA_JWT_SECRET`).
5. **Gateway único** en :8080 (nginx en `fumiga-plagas-infra`). La web y el móvil solo conocen el gateway.
6. **Contract-first:** los OpenAPI viven en `fumiga-plagas-contracts` y se cambian ahí primero.

## Repositorios (https://github.com/Kevin-Stiven-Lopez-Amaya404)
| Repo | Qué es | Puerto |
|---|---|---|
| `fumiga-plagas-docs` | Esta documentación (fuente de verdad) | – |
| `fumiga-plagas-contracts` | OpenAPI por servicio | – |
| `fumiga-plagas-infra` | Docker Compose: Postgres, RabbitMQ, Liquibase por servicio, gateway | 8080 |
| `fumiga-plagas-iam-db` / `fumiga-plagas-iam-service` | Identidad y acceso, JWT | 8091 |
| `fumiga-plagas-customers-db` / `fumiga-plagas-customers-service` | Clientes, sedes, planes, estaciones | 8092 |
| `fumiga-plagas-operations-db` / `fumiga-plagas-operations-service` | Técnicos, productos, órdenes, alertas, tablero, app de campo | 8093 |
| `fumiga-plagas-documents-db` / `fumiga-plagas-documents-service` | Certificados PDF con QR, verificación pública, datos de la empresa | 8094 |
| `fumiga-plagas-billing-db` / `fumiga-plagas-billing-service` | Cuentas de cobro mensuales y pagos | 8095 |
| `fumiga-plagas-web` | Portal del administrador | 5173 |
| `fumiga-plagas-mobile` | App de técnico y cliente | 8081 (Expo web) |

Así nacieron `documents` y `billing` (2026-11-29): `fumiga-plagas-<dominio>-db` + `fumiga-plagas-<dominio>-service` + ruta en el gateway. Los eventos entre servicios se describen en [ADR-005](ADR-005-eventos-rabbitmq.md).

## Consecuencias
- (+) Cada servicio se construye, prueba y despliega solo; los límites del dominio quedan forzados por la red.
- (−) Más repos y más piezas que arrancar en local (ver `fumiga-plagas-infra/README.md`).
- (−) `platform` (filtro JWT, errores, outbox) está **copiado** en cada servicio. Cuando cambie seguido, se publica como librería.
- (−) operations reenvía el JWT del administrador al llamar a customers. Si llega a llamar fuera de una petición (tareas programadas), hace falta un token de servicio emitido por iam.
- Postgres es un solo servidor en desarrollo con un esquema por servicio; en producción puede ser una base por servicio sin cambiar código (solo `FUMIGA_DB_URL`).
