# 04 · Historias de usuario

Formato: **HU-ROL-NNN**. Cada HU se detalla con la plantilla del final al momento de construirla (DoR). La columna "Pantalla" remite al inventario de [12-ux-ui](../12-ux-ui/revision-diseno.md).

## Administrador (ADM)
| ID | Como administrador quiero… | Reglas | Entrega | Pantalla |
|---|---|---|---|---|
| HU-ADM-001 | Iniciar sesión en el portal | RN-IAM-01 | R0 | Login administrador |
| HU-ADM-002 | Invitar usuarios y asignarles rol (y sedes, si son clientes) | RN-IAM-02, 04 | R0 | Usuarios y accesos, Invitar usuario |
| HU-ADM-003 | Crear un cliente con sus sedes, contacto, plan y contrato | RN-CUS-01, 04 | R1 | Nuevo cliente |
| HU-ADM-004 | Ver y editar clientes, y desactivarlos | RN-CUS-03 | R1 | Clientes, Detalle de cliente |
| HU-ADM-005 | Registrar las estaciones de una sede, ubicarlas en el plano e imprimir sus QR | RN-CUS-02, 05 | R1 | Estaciones y plano |
| HU-ADM-006 | Registrar técnicos con su CAP | RN-OPS-02 | R1 | Nuevo técnico, Técnicos |
| HU-ADM-007 | Registrar productos y lotes, y ver el stock | RN-OPS-07, 10 | R1 | Productos e inventario |
| HU-ADM-008 | Crear una orden, con recurrencia | RN-OPS-02, 03, 04 | R2 | Nueva orden |
| HU-ADM-009 | Ver y filtrar órdenes, y ver el detalle de una orden cerrada | RN-OPS-01 | R2 | Órdenes, Detalle de orden |
| HU-ADM-010 | Asignar y reprogramar órdenes arrastrándolas en la agenda | RN-OPS-02, 03 | R2 | Agenda semanal |
| HU-ADM-011 | Generar, ver y reenviar certificados | RN-DOC-01…06 | R3 | Reportes y certificados |
| HU-ADM-012 | Gestionar alertas y programar visitas correctivas | RN-OPS-08, 09 | R4 | Alertas |
| HU-ADM-013 | Generar facturas mensuales y registrar pagos | RN-BIL-01, 02 | R4 | Facturación |
| HU-ADM-014 | Configurar datos de la empresa, responsable técnico, plantilla del certificado y planes | RN-DOC-06 | R3 | Configuración |
| HU-ADM-015 | Ver el dashboard del día y del mes | — | R5 | Dashboard administrador |

## Técnico (TEC)
| ID | Como técnico quiero… | Reglas | Entrega | Pantalla |
|---|---|---|---|---|
| HU-TEC-001 | Iniciar sesión en la app | RN-IAM-03 | R0 | Login |
| HU-TEC-002 | Ver mis órdenes del día y su resumen | RN-OPS-01 | R2 | Inicio, Mis órdenes |
| HU-TEC-003 | Ver el detalle de la orden (dirección, contacto, alcance, productos y EPP) e iniciarla | RN-OPS-01 | R2 | Detalle de la orden |
| HU-TEC-004 | Escanear el QR de una estación para abrir su inspección | RN-CUS-02 | R2 | Estaciones, **Escanear QR (falta diseñar)** |
| HU-TEC-005 | Registrar la inspección según el tipo de estación | RN-OPS-05, 08 | R2 | Inspección EC, UV o TP |
| HU-TEC-006 | Tomar fotos como evidencia | — | R2 | Fotografías |
| HU-TEC-007 | Registrar los productos aplicados, con lote y cantidad | RN-OPS-06, 07 | R2 | **Productos aplicados (falta diseñar)** |
| HU-TEC-008 | Recoger las firmas y finalizar la orden | RN-OPS-06 | R2 | Firmas y cierre |
| HU-TEC-009 | Trabajar sin internet y sincronizar después | RN-OPS-11 | R2 | Sincronización (en línea / sin conexión) |
| HU-TEC-010 | Ver mi perfil y el vencimiento de mi CAP | RN-OPS-02 | R2 | **Mi perfil técnico (falta diseñar)** |

## Cliente (CLI)
| ID | Como cliente quiero… | Reglas | Entrega | Pantalla |
|---|---|---|---|---|
| HU-CLI-001 | Iniciar sesión y ver el resumen de mis sedes | RN-IAM-02 | R3 | Login, Dashboard |
| HU-CLI-002 | Ver mis servicios y el detalle de cada uno | RN-OPS-01 | R3 | Mis servicios, **Detalle de servicio (falta diseñar)** |
| HU-CLI-003 | Descargar y compartir mis certificados y reportes | RN-DOC-01…05 | R3 | Reportes y certificados |
| HU-CLI-004 | Ver mis alertas y pedir una revisión | RN-OPS-08, 09 | R4 | Alertas |
| HU-CLI-005 | Ver los indicadores de mis sedes | — | R3 | Indicadores |
| HU-CLI-006 | Solicitar un servicio | — | R4 | **Solicitar servicio (falta diseñar)** |
| HU-CLI-007 | Configurar mis notificaciones y ver mi perfil | Preferencias por **empresa** (no por usuario): correo "técnico en camino" y "certificado por vencer", encendidos por defecto (notifications-service, 2026-12-10). Pendiente: resumen mensual por correo y push | R3 | Mi perfil → Avisos por correo |

## Público y transversales
| ID | Historia | Reglas | Entrega | Pantalla |
|---|---|---|---|---|
| HU-PUB-001 | Como auditor, quiero verificar un certificado escaneando su QR | RN-DOC-05 | R3 | **Verificación QR (falta diseñar)** |
| HU-IAM-001 | Como usuario, quiero recuperar mi contraseña | — | R0 | **Recuperar contraseña (falta diseñar)** |

---

## Plantilla para detallar una HU
```markdown
### HU-XXX-NNN · Título
**Como** <rol> **quiero** <acción> **para** <beneficio>.
**Reglas:** RN-…
**Criterios de aceptación**
- Dado … cuando … entonces …
**Pantalla:** …   **Endpoint:** …   **Eventos:** …
```
