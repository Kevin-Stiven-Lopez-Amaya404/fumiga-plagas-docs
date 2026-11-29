# 01 · Contexto

## El negocio
**Fumiga Plagas S.A.S.** presta servicios de **control integral de plagas (MIP)** a empresas: plantas de alimentos, bodegas, supermercados, colegios, restaurantes y piscícolas. Sus clientes necesitan **certificados y registros de control de plagas** para pasar las auditorías sanitarias (BPM, INVIMA, Secretaría de Salud).

El servicio consiste en visitas periódicas según el plan contratado. En cada visita, un técnico revisa las **estaciones de monitoreo** instaladas en cada sede del cliente (cebaderos de roedores, trampas de luz UV y trampas de pegamento), aplica productos químicos y deja evidencia con fotos y firmas. A partir de esa visita se emite el **certificado**.

## Problema que resuelve el sistema
Hoy este trabajo depende de papel. Eso trae cuatro problemas:
- Registros incompletos o ilegibles.
- Certificados que tardan en emitirse.
- El cliente no ve qué pasó en su planta.
- La empresa no controla la agenda, el inventario de químicos ni el vencimiento de los carnés de sus técnicos.

## Usuarios (roles)
| Rol | Aplicación | Qué hace |
|---|---|---|
| **Técnico** | App móvil (funciona sin internet) | Recibe sus órdenes, inspecciona cada estación, registra productos, fotos y firmas, y cierra la orden |
| **Cliente** | App móvil o portal | Ve sus servicios, certificados, alertas e indicadores; solicita servicios |
| **Administrador** | Portal web | Gestiona clientes, sedes, estaciones, órdenes, agenda, técnicos, inventario, certificados, facturación y usuarios |
| **Auditor externo** | Página pública | Verifica un certificado escaneando su QR, sin iniciar sesión |

## Alcance (decidido el 2026-11-28)
- **Una sola empresa** (Fumiga Plagas). No es un SaaS para varias fumigadoras.
- **Cobro por plan mensual fijo** según el plan y las sedes del cliente.
- **El certificado se entrega siempre** que la orden queda finalizada y firmada; no depende del pago.
- **Fuera de alcance de la versión 1:** pagos en línea, cotizaciones automáticas, app para iPad o tablet, integración contable distinta a la factura electrónica.

## Glosario
| Término | Significado |
|---|---|
| **Sede** | Instalación física de un cliente (planta, bodega, local). Un cliente tiene una o varias |
| **Estación** | Dispositivo de monitoreo instalado en una sede. Tipos: **EC** (cebo para roedores), **UV** (luz UV para voladores) y **TP** (pegamento para rastreros). Código: `EC-04` |
| **Orden de servicio (OS)** | Visita programada a una sede. Código: `OS-2026-125` |
| **Inspección** | Registro de una estación dentro de una orden |
| **Aplicación** | Uso de un producto químico (producto, lote, dosis, área) dentro de una orden |
| **Certificado** | Documento que se emite desde una orden finalizada, con vigencia según el plan. Código: `CERT-2026-0001` |
| **Alerta / Incidencia** | Hallazgo que requiere acción (estación dañada, consumo alto, brecha estructural) |
| **Plan** | Contrato del cliente: frecuencia de visitas, vigencia del certificado y cuota mensual |
| **CAP** | Carné de aplicador de plaguicidas del técnico. Sin carné vigente no puede recibir órdenes |
