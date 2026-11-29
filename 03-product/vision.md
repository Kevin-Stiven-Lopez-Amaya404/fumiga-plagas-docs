# 03 · Visión y backlog

## Visión
> Que cada visita de Fumiga Plagas quede **registrada estación por estación** y termine en un **certificado verificable el mismo día**, y que el cliente pueda ver en su celular el estado de su control de plagas para presentarlo en sus auditorías.

**Indicadores de éxito:**
- El certificado se emite en menos de 1 hora desde que termina la visita.
- El 100 % de las órdenes cerradas tiene firma del cliente y fotos.
- Ninguna orden se asigna a un técnico con CAP vencido.
- Las alertas críticas se atienden en menos de 24 h.

## Estado (2026-11-29)
| Entrega | Estado | Pendiente dentro de la entrega |
|---|---|---|
| **R0** Base técnica | ✅ Hecho | HU-ADM-002 (invitar usuarios) y HU-IAM-001 (recuperar contraseña): requieren envío de correo |
| **R1** Clientes, estaciones, técnicos y productos | ✅ Hecho (HU-ADM-003…007) | Imagen del plano de la sede (por ahora solo se guarda la posición X/Y), PDF del contrato (requiere MinIO), crear el acceso al portal al dar de alta un cliente (depende de HU-ADM-002), contratos OpenAPI de `customers` y `operations` (solo existe `iam.yaml`) |
| **R2** Órdenes, agenda y servicio en campo | ✅ Hecho (HU-ADM-008…010, HU-TEC-002…009). Backend en `fumiga-plagas-operations-service`, agenda y detalle en `fumiga-plagas-web`, app del técnico sin conexión en `fumiga-plagas-mobile` | Probar en un teléfono físico (cámara y QR reales); contrato OpenAPI de `operations`; copiar fotos a almacenamiento permanente del teléfono (hoy esperan en caché) |

## Backlog por épicas y entregas
| Entrega | Épica | Dominio | Resultado |
|---|---|---|---|
| **R0** | Base técnica | todos | Repos, CI, base de datos con Liquibase, plantilla hexagonal, login y roles |
| **R1** | Clientes y estaciones | customers | El admin crea clientes, sedes, planes, contratos y estaciones (con QR imprimible) |
| **R1** | Técnicos y productos | operations | El admin registra técnicos con su CAP, y productos con sus lotes |
| **R2** | Órdenes y agenda | operations | El admin crea órdenes (con recurrencia) y las asigna en la agenda |
| **R2** | Servicio en campo (sin conexión) | operations | El técnico inspecciona, aplica productos, toma fotos, recoge firmas y cierra la orden |
| **R3** | Certificados | documents | Certificado PDF con QR y página pública de verificación |
| **R3** | Portal del cliente | customers, operations, documents | El cliente ve sus servicios, certificados, alertas e indicadores |
| **R4** | Alertas | operations | Alertas automáticas y manuales, y visitas correctivas |
| **R4** | Facturación | billing | Factura mensual por plan y control de pagos |
| **R5** | Notificaciones e indicadores | transversal | Correo y push; dashboard del administrador |
| Después | Factura electrónica DIAN, seguimiento GPS en vivo, pagos en línea | — | — |
