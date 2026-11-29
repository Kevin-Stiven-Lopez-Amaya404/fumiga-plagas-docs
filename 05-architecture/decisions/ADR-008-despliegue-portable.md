# ADR-008: Despliegue portable con Docker Compose y HTTPS automático

**Estado:** ACEPTADO · **Fecha:** 2026-11-29

## Contexto
Falta decidir dónde se publica (VPS, Railway, Render, AWS...). No queremos atarnos a un proveedor antes de saber costos y volumen, pero el sistema debe quedar listo para salir.

## Decisión
1. Cada microservicio y la web tienen su **Dockerfile** (multi-etapa, usuario sin privilegios, zona America/Bogota).
2. `fumiga-plagas-infra/deploy/` trae el **docker-compose de producción**: Postgres, RabbitMQ, migraciones (`--contexts=prod`: nunca datos de prueba), 6 servicios, web, gateway nginx y **Caddy** (HTTPS de Let's Encrypt automático). Solo se exponen 80/443.
3. Gateway: el mismo mapa de rutas que en desarrollo + **límite de 10 intentos/min por IP** en login y recuperación de clave (429).
4. Archivos subidos (fotos, firmas, planos) en **volúmenes de Docker**; `respaldo.sh` hace a diario `pg_dump` + copia de volúmenes y guarda 14 días.
5. Secretos solo en `deploy/.env` (fuera de git). Primer administrador: `crear-admin.sh` + "¿Olvidaste tu clave?".

## Consecuencias
- (+) Corre igual en cualquier servidor Linux con Docker (≈ 4 GB de RAM recomendados): el proveedor se elige después sin tocar código.
- (+) HTTPS y renovación sin intervención.
- (−) Un solo servidor: si se cae, se cae todo. Aceptable al inicio; escalar = mover Postgres a un servicio gestionado y los archivos a S3/MinIO.
- (−) Los respaldos deben copiarse **fuera** del servidor (tarea del operador).
