# ADR-006: Alta de usuarios con clave temporal mientras no haya correo

**Estado:** REEMPLAZADO por [ADR-007](ADR-007-correo-y-notifications.md) (se conserva como respaldo con `FUMIGA_MAIL_ENABLED=false`) · **Fecha:** 2026-11-29

## Contexto
RN-IAM-04 pide alta **por invitación** (enlace por correo) y HU-IAM-001 recuperar la clave por correo. El dueño aún no ha elegido proveedor de correo (SendGrid, Amazon SES, SMTP…). Sin usuarios no se puede usar la app del técnico ni el portal del cliente.

## Decisión
1. El administrador crea el usuario en **Usuarios y accesos** (rol, y el técnico o el cliente con sus sedes).
2. iam genera una **clave temporal** de 12 caracteres (sin letras ambiguas) que se muestra **una sola vez** al administrador; se guarda solo su hash.
3. El usuario entra con ella y el sistema lo **obliga a cambiarla** (`mustChangePassword`), con la política RN-IAM-05.
4. "Restablecer clave" hace lo mismo y cubre HU-IAM-001 de forma provisional.

## Consecuencias
- (+) Se pueden crear accesos hoy, sin depender de un proveedor externo.
- (−) El administrador entrega la clave por fuera del sistema (en persona, WhatsApp…). Debe hacerlo por un medio confiable.
- **Cuando haya correo:** se agrega el envío de la invitación y del enlace de recuperación (las tablas `iam.invitation` ya existen) y este ADR pasa a REEMPLAZADO. El resto del flujo (cambio obligatorio, política) se mantiene.
