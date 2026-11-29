# 02 · Mapa de dominios

Cada dominio (bounded context) tiene su propio **slug**, que se usa en todas las capas: `<slug>-db`, `<slug>-service` y su módulo de frontend. Es la misma regla de code-sena (ADR-005 §2), aplicada a 5 dominios.

| Slug | Dominio | Es dueño de | Pantallas principales |
|---|---|---|---|
| `iam` | Identidad y acceso | Usuarios, roles, sesiones, invitaciones | Logins, Usuarios y accesos, Recuperar contraseña |
| `customers` | Clientes | Clientes, sedes, contactos, planes y contratos, **estaciones y plano** | Clientes, Detalle/Nuevo cliente, Estaciones y plano, Mi perfil (cliente) |
| `operations` | Operación de campo | Órdenes, agenda y recurrencia, técnicos y carnés, inspecciones, aplicaciones, fotos, firmas, **alertas**, **inventario de productos** | App del técnico completa; Órdenes, Agenda, Técnicos, Alertas y Productos (admin); Servicios, Alertas e Indicadores (cliente) |
| `documents` | Certificados y documentos | Certificados, PDF, verificación pública por QR | Reportes y certificados (admin y cliente), Verificación QR pública |
| `billing` | Facturación | Facturas mensuales por plan y estado de pago | Facturación |

**Capacidad transversal:** las **notificaciones** (correo y push) se construyen primero como un adaptador de salida dentro de cada servicio. Solo pasan a ser `notification-service` si más de dos dominios las necesitan con lógica propia (criterio de ADR-005 §3 de code-sena).

## Cómo se relacionan
```
customers ──(cliente, sede, estaciones, plan)──► operations ──(OrdenFinalizada)──► documents
    │                                                 │
    └──────────(plan, cuota)──────────► billing        └──(AlertaCreada)──► notificaciones
iam ── autentica a todos (JWT con rol y, si es cliente, su customerId y sus sedes)
```
- `operations` **no modifica** clientes ni estaciones; los consulta (o mantiene una copia de solo lectura actualizada por eventos).
- `documents` emite el certificado **solo** al recibir `OrdenFinalizada`.
- `billing` genera la factura mensual desde el plan vigente de `customers`.
