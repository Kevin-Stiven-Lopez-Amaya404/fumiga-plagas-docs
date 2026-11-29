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
| **R0** Base técnica | ✅ Hecho | HU-ADM-002 y HU-IAM-001 resueltas de forma provisional con clave temporal (ADR-006); el envío por correo queda para cuando haya proveedor |
| **R1** Clientes, estaciones, técnicos y productos | ✅ Hecho (HU-ADM-003…007) | Imagen del plano de la sede (por ahora solo se guarda la posición X/Y), PDF del contrato (requiere MinIO), crear el acceso al portal al dar de alta un cliente (depende de HU-ADM-002), contratos OpenAPI de `customers` y `operations` (solo existe `iam.yaml`) |
| **R2** Órdenes, agenda y servicio en campo | ✅ Hecho (HU-ADM-008…010, HU-TEC-002…009). Backend en `fumiga-plagas-operations-service`, agenda y detalle en `fumiga-plagas-web`, app del técnico sin conexión en `fumiga-plagas-mobile` | Probar en un teléfono físico (cámara y QR reales); contrato OpenAPI de `operations`; copiar fotos a almacenamiento permanente del teléfono (hoy esperan en caché) |
| **R3** Certificados y portal del cliente | ✅ Hecho: certificados (HU-ADM-011, HU-ADM-014, HU-PUB-001) en `documents-service` con emisión automática por evento (ADR-005), PDF con QR y verificación pública; portal del cliente en la app (HU-CLI-001, 002, 003, 005, 007) | Avisos de vencimiento del certificado (RN-DOC-07) y preferencias de notificación (HU-CLI-007): necesitan correo o push; filtrar por sedes asignadas al usuario (RN-IAM-02, hoy filtra por empresa) |
| **R4** Alertas y facturación | ✅ Hecho: alertas (HU-ADM-012, RN-OPS-08/09/13), facturación (HU-ADM-013, `billing-service`), alertas y solicitud de revisión o servicio desde la app (HU-CLI-004, HU-CLI-006) | Confirmar IVA y plazo de pago (RN-BIL-04/05); "brecha estructural" de RN-OPS-08 (campo nuevo en el formulario) |
| **R5** Notificaciones e indicadores | 🟡 Dashboard del administrador ✅ (HU-ADM-015) | Correo y push (necesita proveedor); invitar usuarios por correo (HU-ADM-002 hoy va con clave temporal, ADR-006) |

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
