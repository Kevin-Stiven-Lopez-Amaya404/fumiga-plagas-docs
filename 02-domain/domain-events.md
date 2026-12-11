# 02 · Eventos de dominio

Formato del sobre del evento (igual al `event-envelope` de code-sena): `{ id, type, version, occurredAt, source, data }`. Los eventos se publican con el patrón **Outbox** (se guardan en la misma transacción que el cambio y luego se envían).

| Evento | Lo publica | Lo consumen | Para qué |
|---|---|---|---|
| `customers.customer.created` / `.deactivated` | customers | operations, billing, iam | Copias de solo lectura; cancelar órdenes futuras (RN-CUS-03) |
| `customers.station.changed` | customers | operations | Mantener el alcance de las órdenes |
| `customers.contract.activated` | customers | operations, billing | Generar órdenes recurrentes (RN-OPS-04) y facturas (RN-BIL-01) |
| `operations.order.scheduled` | operations | notificaciones | Avisar al técnico y al cliente |
| `operations.order.started` | operations | notificaciones | "El técnico llegó" (lo pide el cliente en Configuración) |
| `operations.order.finalized` | operations | **documents**, notificaciones | Emitir el certificado (RN-DOC-01) |
| `operations.alert.created` / `.resolved` | operations | notificaciones | Avisar al cliente y al administrador |
| `operations.license.expiring` | operations | notificaciones | Aviso de vencimiento del CAP (RN-OPS-02) |
| `operations.stock.low` | operations | notificaciones | Aviso de reposición (RN-OPS-10) |
| `operations.order.en-route` | operations | notificaciones | Correo "el técnico va en camino" (seguimiento en vivo; el cliente puede apagarlo, HU-CLI-007) |
| `operations.customer.monthly-summary` | operations | notificaciones | Resumen del mes anterior por empresa, el día 1 a las 7:00 (uno por empresa y mes; el cliente puede apagarlo, HU-CLI-007) |
| `documents.certificate.issued` | documents | notificaciones | Enviar el PDF al cliente |
| `documents.certificate.expiring` | documents | notificaciones | Avisos de 30 y 15 días (RN-DOC-07) |
| `billing.invoice.issued` / `.overdue` | billing | notificaciones | Cobranza |
