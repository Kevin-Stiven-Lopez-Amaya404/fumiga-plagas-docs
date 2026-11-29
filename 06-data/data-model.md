# 06 · Modelo de datos

Hay una base PostgreSQL con **un esquema por dominio** (ADR-001). Ningún esquema hace `JOIN` ni tiene claves foráneas hacia otro esquema: entre dominios se guarda el **ID** y, si hace falta, una copia de solo lectura actualizada por eventos (`*_ref`).

Convenciones (como en code-sena): `snake_case`; PK `id UUID`; `created_at` y `updated_at` en `timestamptz`; estados como `varchar` validados con `CHECK`; nunca se borra físicamente lo auditable (RNF-04).

## customers
```
customer          id, nit UNIQUE, legal_name, city, sector, status CHECK(active|inactive)
site              id, customer_id→customer, name, address, city, property_type
contact           id, customer_id→customer, full_name, role, email, phone, is_primary
plan              id, code UNIQUE, name, frequency CHECK(weekly|biweekly|monthly), certificate_validity_days, base_fee_cop
contract          id, customer_id→customer, plan_id→plan, monthly_fee_cop, starts_on, ends_on, pdf_object_key, status
                  ↳ un solo contrato 'active' por cliente (índice parcial único)
station           id, site_id→site, type CHECK(EC|UV|TP), code, zone, location_detail, qr_code UNIQUE,
                  status CHECK(active|damaged|missing|retired), map_x, map_y
                  ↳ UNIQUE(site_id, code)
site_map          id, site_id→site, image_object_key, version
```

## operations
```
technician        id, code UNIQUE (TEC-402), user_id, full_name, document, phone, zone, daily_capacity
license           id, technician_id→technician, number, issuer, issued_on, expires_on   (CAP)
customer_ref      id, nit, legal_name, status                         ← copia de customers
site_ref          id, customer_id, name, address                      ← copia
station_ref       id, site_id, type, code, qr_code, status            ← copia
service_order     id, code UNIQUE (OS-2026-125), customer_id, site_id, service_type, scheduled_date,
                  slot_start, slot_end, technician_id→technician, status CHECK(scheduled|en_route|
                  in_progress|finalized|cancelled), cancel_reason, recurrence_group_id, alert_id
order_station     order_id, station_id, inspected BOOL, not_inspected_reason      (alcance)
inspection        id (UUID del teléfono), order_id, station_id, station_type, data JSONB*,
                  observation, device_recorded_at, server_received_at
application       id, order_id, product_lot_id→product_lot, quantity, unit, area, no_application BOOL
photo             id, order_id, station_id NULL, object_key, taken_at
signature         id, order_id, signer CHECK(technician|customer), signer_name, image_object_key, signed_at
alert             id, customer_id, site_id, station_id NULL, severity CHECK(high|medium|low),
                  status CHECK(new|in_review|resolved), origin CHECK(inspection|manual|customer_request),
                  description, created_by, resolved_at
product           id, commercial_name, active_ingredient, registry_number, category, unit, min_stock
product_lot       id, product_id→product, lot_number, expires_on, stock
outbox            id, type, payload JSONB, occurred_at, published_at          (patrón Outbox)
```
\* `inspection.data` cambia según `station_type` y se valida en el dominio (RN-OPS-05):
- EC: `{ baitConsumptionPct: 0|25|50|75|100, rodentCaptured, baitReplaced, stationStatus }`
- UV: `{ flies, mosquitoes, moths, wasps, others, lampStatus }`
- TP: `{ cockroaches, ants, spiders, others }`

## documents
```
certificate       id, number UNIQUE (CERT-2026-0001), order_id UNIQUE, customer_id, site_id,
                  issued_at, valid_until, signer_name, signer_registry, pdf_object_key,
                  verification_token UNIQUE, status CHECK(valid|expired|voided)
company_settings  legal_name, nit, address, health_resolution, technical_signer_*, logo_object_key
```

## billing
```
invoice           id, number UNIQUE (FAC-2026-337), customer_id, contract_id, period (2026-10),
                  amount_cop, issued_on, due_on, status CHECK(pending|paid|overdue), paid_on, payment_method
```

## iam
```
app_user          id, email UNIQUE, password_hash, full_name, role CHECK(admin|technician|customer),
                  customer_id NULL, technician_id NULL, status CHECK(invited|active|inactive)
user_site_access  user_id, site_id            (sedes que ve un usuario cliente, RN-IAM-02)
invitation        id, user_id, token_hash, expires_at, accepted_at
refresh_token     id, user_id, token_hash, expires_at, revoked_at
```

---

## Datos semilla
**Esta es la única fuente** de datos de demostración. Corrige las contradicciones de Stitch (ver [12-ux-ui](../12-ux-ui/revision-diseno.md)).

**Empresa:** Fumiga Plagas S.A.S. · NIT 901.884.210-9 · Bogotá · responsable técnico: definido por el dueño, se configura en el portal (Configuración).

**Usuarios:** Juan Ramírez (admin) · Carlos Mendoza, Jefe de Mantenimiento de Empresa Ejemplo (cliente, ve Bodega 42 y Sede Norte) · Laura Gómez, Jefe de Calidad de Industrias Alimenticias (cliente).

| Cliente | NIT | Ciudad | Sedes | Plan | Estado |
|---|---|---|---|---|---|
| Empresa Ejemplo S.A. | 900.123.456-7 | Bogotá | Bodega 42 (Parque Industrial Norte), Sede Norte | Premium Industrial | Activo |
| Industrias Alimenticias S.A. | 900.234.567-1 | Bogotá | Planta Principal, Distribución Norte, Bodega Sur | Premium Industrial | Activo |
| Colegio San Martín | 800.456.789-2 | Medellín | Campus Principal, Sede Primaria | Institucional | Activo |
| Supermercados El Amanecer | 900.876.543-3 | Cali | Sede Centro + 4 | Comercial Plus | Activo |
| Piscícola Botero | 890.112.334-4 | Neiva | Granja Km 14 | Agroindustrial | Activo |
| Restaurante El Saborazo | 901.345.678-5 | Bogotá | Zona Rosa, Usaquén | Gastronómico | **Inactivo** (sin órdenes ni alertas futuras) |

**Estaciones de Bodega 42:** 28 en total (EC-01 a EC-14, UV-01 a UV-06 y TP-01 a TP-08).

**Técnicos (CAP):** Roberto Mendoza TEC-402 · Carlos Pérez TEC-405 (**siempre "por vencer"**, para probar el aviso) · María Gómez TEC-408 · Luis Martínez TEC-410.

> **Implementación (R1):** en `fumiga-plagas-db/*/900-seed-dev.sql`, los vencimientos de CAP y de lotes son **relativos a `CURRENT_DATE`**, para que la demo no envejezca. Carlos Pérez vence en 18 días y la Deltametrina en 17 días con stock bajo. Las demás fechas son fijas. Los UUID son fijos (clientes `…c001`–`c006`, sedes `…5101`…, técnicos `…0402`…) para que los módulos se crucen. El Saborazo tiene un contrato **terminado** (por eso no tiene plan activo).

**Productos:** Bromadiolona bloque 20 g (Reg. ICA 4821-CO, lote BR-2025-09) · Deltametrina 2.5 % EC (lote DL-2024-11, stock bajo) · Gel Fipronil (FP-2025-04) · Cipermetrina 200 EC · Amonio cuaternario · Difethialone.

**Órdenes OS-2026-120 a 130.** Escenario de demostración con "hoy" = **martes 20 oct 2026**:
| Orden | Cliente / sede | Técnico | Fecha | Estado |
|---|---|---|---|---|
| OS-2026-120 | Industrias Alimenticias / Planta Principal | Roberto | 06 oct | Finalizada + CERT-2026-0001 |
| OS-2026-121 | Colegio San Martín / Campus Principal | María | 08 oct | Finalizada + CERT-2026-0002 |
| OS-2026-122 | Supermercados El Amanecer / Sede Centro | Luis | 13 oct | Finalizada + CERT-2026-0003 |
| OS-2026-123 | Empresa Ejemplo / Sede Norte | Carlos | 15 oct | Finalizada + CERT-2026-0004 |
| OS-2026-124 | Piscícola Botero / Granja Km 14 | Luis | 19 oct | Cancelada (lluvia) |
| **OS-2026-125** | **Empresa Ejemplo / Bodega 42** | **Roberto** | **20 oct 09:00–11:00** | **En ejecución, 3/28** |
| OS-2026-126 | Industrias Alimenticias / Distribución Norte | María | 20 oct 14:00 | Programada |
| OS-2026-127 | Supermercados El Amanecer / Sede Centro | Luis | 20 oct 15:30 | En ruta |
| OS-2026-128 | Colegio San Martín / Sede Primaria | — | 22 oct | Programada **sin asignar** |
| OS-2026-129 | Empresa Ejemplo / Sede Norte | Roberto | 29 oct | Programada (recurrente) |
| OS-2026-130 | Piscícola Botero / Granja Km 14 | María | 23 oct | Programada (reprogramada de la 124) |

**Alertas:** INC-1092, Bodega 42, EC-04 con la tapa forzada en el portón 4 (Alta, Nueva, creada desde la inspección de OS-2026-123) · INC-1088, Piscícola, consumo de cebo del 75 % (Media, En revisión).
