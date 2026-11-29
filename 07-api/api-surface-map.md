# 07 · Mapa de la API

Base: `/api/v1`. El contrato detallado (OpenAPI) vivirá en `fumiga-plagas-contracts/openapi/<dominio>.yaml`; **este archivo solo lo resume**. Los errores usan el sobre `{ code, message, details[] }` con códigos como `OPS_LICENSE_EXPIRED` o `OPS_ORDER_INCOMPLETE`.

| Dominio | Método y ruta | Roles | HU |
|---|---|---|---|
| iam | `POST /auth/login` · `POST /auth/refresh` · `POST /auth/password-reset` | todos | HU-ADM-001, TEC-001, CLI-001, IAM-001 |
| iam | `GET/POST /users` · `POST /users/{id}/invitation` · `POST /invitations/{token}/accept` | admin | HU-ADM-002 |
| customers | `GET/POST /customers` · `GET/PATCH /customers/{id}` · `POST /customers/{id}/deactivate` | admin | HU-ADM-003, 004 |
| customers | `GET/POST /customers/{id}/sites` · `GET/POST /customers/{id}/contracts` · `GET /plans` | admin | HU-ADM-003 |
| customers | `GET/POST /sites/{id}/stations` · `PATCH /stations/{id}` · `GET /sites/{id}/stations/qr.pdf` | admin | HU-ADM-005 |
| customers | `GET /me/customer` · `GET /me/sites` | cliente | HU-CLI-001, 007 |
| operations | `GET/POST /technicians` · `POST /technicians/{id}/licenses` | admin | HU-ADM-006 |
| operations | `GET/POST /products` · `POST /products/{id}/lots` | admin | HU-ADM-007 |
| operations | `GET/POST /orders` (con `recurrence`) · `GET /orders/{id}` · `PATCH /orders/{id}/assignment` · `POST /orders/{id}/cancel` | admin | HU-ADM-008, 009, 010 |
| operations | `GET /schedule?week=2026-W43` | admin | HU-ADM-010 |
| operations | `GET /me/orders?date=` · `POST /orders/{id}/start` · `POST /sync` (inspecciones, aplicaciones, fotos, firmas, finalizar) | técnico | HU-TEC-002…009 |
| operations | `GET/POST /alerts` · `PATCH /alerts/{id}` · `POST /alerts/{id}/corrective-order` | admin, cliente (solo lo suyo) | HU-ADM-012, CLI-004 |
| operations | `GET /me/services` · `GET /me/services/{id}` · `GET /me/indicators?site=&month=` · `POST /me/service-requests` | cliente | HU-CLI-002, 005, 006 |
| documents | `GET /certificates` · `POST /certificates/{id}/send` · `GET /certificates/{id}/pdf` | admin, cliente (solo lo suyo) | HU-ADM-011, CLI-003 |
| documents | `GET /public/certificates/verify/{token}` | **sin sesión** | HU-PUB-001 |
| documents | `GET/PUT /settings/company` | admin | HU-ADM-014 |
| billing | `GET/POST /invoices` · `POST /invoices/{id}/payments` | admin | HU-ADM-013 |
