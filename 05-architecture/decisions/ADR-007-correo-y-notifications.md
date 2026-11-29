# ADR-007: Correo con Gmail SMTP y microservicio `notifications`

**Estado:** ACEPTADO · **Fecha:** 2026-11-29 · **Reemplaza:** ADR-006

## Contexto
El dueño eligió enviar el correo desde la cuenta Gmail de la empresa. Varios servicios necesitan enviar correos (iam: invitaciones y recuperación de clave; documents: aviso de certificado por vencer, RN-DOC-07; luego operations). Duplicar SMTP y plantillas en cada servicio rompe ADR-004.

## Decisión
1. Nace **`notifications`** (repos `fumiga-plagas-notifications-service` y `-db`, puerto 8096, esquema `notifications`). No tiene API de negocio: **solo escucha eventos** de `fumiga.events` (ADR-005) en la cola `notifications.events` (+ `.dlq`).
2. Eventos con correo: `iam.user.invited`, `iam.password.reset-requested`, `documents.certificate.expiring`. Agregar un correo = una plantilla en `EmailTemplates` + su enlace en la cola.
3. **Idempotente** por id de evento (`notifications.processed_event`) y con **bitácora** de cada envío (`notifications.email_log`: enviado o fallido). Si el SMTP falla: 5 reintentos y luego `.dlq`.
4. iam (RN-IAM-04): el usuario nuevo queda `INVITED` sin clave; recibe un enlace de **un solo uso** (`/activar/<token>`, 72 h). "¿Olvidaste tu clave?" envía `/restablecer/<token>` (1 h) y **siempre responde igual** (no revela qué correos existen). En la base solo se guarda el **hash SHA-256** del token (256 bits aleatorios).
5. SMTP por variables: en desarrollo **Mailpit** (`localhost:1025`, bandeja en http://localhost:8025, nada sale a internet); en producción `smtp.gmail.com:587` + STARTTLS + **contraseña de aplicación** de Google en `FUMIGA_SMTP_PASSWORD` (nunca la clave normal ni en el repo).

## Consecuencias
- (+) Un solo lugar para el correo; cambiar a SendGrid/SES es solo cambiar variables SMTP.
- (+) El administrador ya no maneja claves de otras personas.
- (−) Gmail limita ~500 destinatarios/día: suficiente para el volumen actual; si crece, migrar a un proveedor transaccional.
- (−) Un servicio más que operar.
