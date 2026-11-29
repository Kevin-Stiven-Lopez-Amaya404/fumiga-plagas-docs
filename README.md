# Fumiga Plagas: documentación

Documentación central del proyecto. Sigue el método de [code-sena](https://github.com/code-sena): **primero la especificación y después el código (SDD)**, con DDD + arquitectura hexagonal + TDD, construido como **microservicios, un repositorio por servicio** (ver [ADR-004](05-architecture/decisions/ADR-004-microservicios-un-repo-por-servicio.md), que tiene el mapa de todos los repos).

| Carpeta | Contenido |
|---|---|
| [00-governance](00-governance/README.md) | Reglas de trabajo: Git, definición de listo (DoR), definición de terminado (DoD), documentación |
| [01-context](01-context/overview.md) | Qué es el negocio, alcance y glosario |
| [02-domain](02-domain/domain-map.md) | Mapa de dominios, entidades, reglas y eventos |
| [03-product](03-product/vision.md) | Visión y backlog por épicas |
| [04-requirements](04-requirements/user-stories.md) | Historias de usuario (HU) y requisitos no funcionales |
| [05-architecture](05-architecture/decisions/README.md) | Decisiones de arquitectura (ADR) |
| [06-data](06-data/data-model.md) | Modelo de datos por dominio y datos semilla |
| [07-api](07-api/api-surface-map.md) | Mapa de endpoints por dominio (el contrato OpenAPI vive en `fumiga-plagas-contracts`) |
| [12-ux-ui](12-ux-ui/revision-diseno.md) | Revisión del diseño de Stitch e inventario de pantallas |

**Diseño visual:** proyecto Stitch "UI Screen Development", exportado localmente en `diseno/` (no se sube a GitHub).
