# ADR-005: Eventos entre microservicios con RabbitMQ y token de servicio

**Estado:** ACEPTADO · **Fecha:** 2026-11-29

## Contexto
Con microservicios (ADR-004), un servicio necesita reaccionar a lo que pasa en otro: el certificado (documents) se emite cuando una orden se finaliza (operations). Los servicios ya guardaban sus eventos en una tabla `outbox` en la misma transacción del cambio, pero nada los entregaba. Además, documents necesita leer datos de operations y customers **sin** un usuario de por medio.

## Decisión
1. **RabbitMQ** (en `fumiga-plagas-infra`, consola en :15672) con un exchange `topic` llamado `fumiga.events`. La clave de ruteo es el tipo del evento (p. ej. `operations.order.finalized`).
2. **Outbox + relay:** cada servicio que publica trae `spring-boot-starter-amqp` y define `fumiga.events.outbox-schema`. El `OutboxRelay` de `platform` lee cada 2 s las filas sin publicar (`FOR UPDATE SKIP LOCKED`), las publica esperando la confirmación del broker y las marca.
3. **Entrega "al menos una vez":** el consumidor guarda los ids procesados (`documents.processed_event`) y además la regla de negocio es idempotente (un certificado por orden). Un mensaje que falla se reintenta 5 veces con espera creciente; después va a una cola `.dlq` para revisarlo, sin perderse.
4. **Sobre del evento:** `{ id, type, version, occurredAt, source, data }` (`EventEnvelope`).
5. **Token de servicio:** `ServiceTokens` emite un JWT de 5 minutos con rol `SERVICE`, firmado con el mismo secreto. Solo las rutas de **lectura** que lo permiten explícitamente lo aceptan (`GET /orders/{id}`, `GET /technicians`, `GET /customers/{id}`).

## Eventos en uso
| Evento | Publica | Consume |
|---|---|---|
| `operations.order.finalized` | operations | documents (emite el certificado) |
| `operations.alert.created` / `.resolved` | operations | (notificaciones, R5) |
| `documents.certificate.issued` / `.revoked` | documents | (notificaciones, R5) |
| `billing.invoice.issued` / `.paid` | billing | (notificaciones, R5) |
| `customers.*`, `operations.order.*` | customers, operations | (aún sin consumidor) |

## Consecuencias
- (+) Un servicio caído no bloquea a los demás: los eventos esperan en la outbox o en la cola.
- (+) Probado: una orden finalizada en la app genera su certificado en 2 a 3 segundos.
- (−) Una pieza más que operar (RabbitMQ). En producción usar un servicio administrado o un clúster con volumen persistente.
- (−) El rol `SERVICE` lo puede firmar cualquier servicio con el secreto compartido. Si los servicios se separan en redes o equipos distintos, cambiar a tokens emitidos por iam (client credentials).
