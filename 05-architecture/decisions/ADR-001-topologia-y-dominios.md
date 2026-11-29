# ADR-001: Topología, método code-sena a escala menor

**Estado:** REEMPLAZADO por [ADR-004](ADR-004-microservicios-un-repo-por-servicio.md) (2026-11-29) · **Fecha:** 2026-11-28

> **Nota de implementación (R0):** por ahora las carpetas `fumiga-plagas-*` viven en **un solo repositorio** (`fumiga-plagas`) con una CI por carpeta. Se separan en repos propios cuando haya más de una persona trabajando por capa; los nombres ya coinciden.

## Contexto
El dueño pidió construir Fumiga Plagas "como se construyó code-sena". code-sena es un proyecto formativo con unos 25 repositorios: 10 microservicios en 4 lenguajes, micro-frontends con Module Federation, gateway, web-bff y mobile-bff, Pact y OpenTelemetry.

Fumiga Plagas tiene 1 empresa, 3 tipos de usuario y 5 dominios. Copiar esa topología completa multiplicaría el trabajo sin un beneficio proporcional. El dueño eligió **"mismo método, escala menor"**.

## Decisión
**Se conserva de code-sena (el método):**
1. Documentación primero (SDD), con la misma estructura de `docs/` (00-governance … 12-ux-ui), ADRs e HU con DoR y DoD.
2. Un **slug** por dominio que se usa en todas las capas (`iam`, `customers`, `operations`, `documents`, `billing`).
3. **DDD + hexagonal** en todos los componentes, con capas `domain` / `application` (un caso de uso por HU, puertos de entrada y salida) / `adapter` (in, out) / punto de entrada. Regla de dependencia: `entrypoint → adapter → application → domain`.
4. **Contract-first:** un repo `shared-contracts` con OpenAPI por dominio, el sobre de eventos y los códigos de error. Del contrato se generan los tipos del frontend (`openapi-typescript`).
5. **TDD:** pruebas del dominio y de los casos de uso, más pruebas de integración de los adaptadores, en CI.
6. **Base de datos por dominio**, versionada con **Liquibase**. Cada dominio es dueño de su esquema.
7. Eventos con el patrón **Outbox**.

**Se reduce (la escala):**
| code-sena | Fumiga Plagas |
|---|---|
| 10 microservicios | **5 dominios** (ver opción A o B más abajo) |
| 4 lenguajes | **2:** Java para el backend y TypeScript para el frontend (ADR-002) |
| 1 BD por servicio en servidores propios | 1 PostgreSQL con **un esquema por dominio** (`customers`, `operations`…) |
| Gateway + web-bff + mobile-bff | Sin BFF al inicio; se agrega si una pantalla necesita reunir datos de varios dominios. El enrutamiento y la validación del JWT van en un gateway liviano o en el propio servicio |
| 9 micro-frontends + 2 shells | **1 app web** (admin) y **1 app móvil** (técnico y cliente), organizadas internamente **por dominio** con las mismas capas |
| Pact broker, OpenTelemetry | Se dejan para después de R3 |

**Despliegue: dos opciones, a elegir por el dueño.**
- **Opción A, monolito modular (recomendada):** un solo despliegue de backend con 5 módulos que no comparten código de dominio y se comunican por eventos internos y puertos. Cada módulo tiene su esquema y sus migraciones. Se puede separar en microservicios después **sin rediseñar**, porque las fronteras ya existen.
- **Opción B, microservicios:** un repo y un despliegue por dominio (`fumiga-customers-service`, …), como code-sena, con un broker de mensajes (RabbitMQ). Es más formativo, pero cuesta más infraestructura y más tiempo.

## Repositorios
```
fumiga-plagas-docs          ← este docs/
fumiga-plagas-contracts     ← OpenAPI + eventos + errores (shared-contracts)
fumiga-plagas-db            ← Liquibase: un changelog por esquema/dominio
fumiga-plagas-backend       ← Opción A (módulos iam, customers, operations, documents, billing)
   └─ o bien fumiga-<dominio>-service × 5   ← Opción B
fumiga-plagas-web           ← portal del administrador (React)
fumiga-plagas-mobile        ← app del técnico y del cliente (Expo)
fumiga-plagas-infra         ← docker-compose: Postgres, MinIO y servicios
```

## Consecuencias
- **A favor:** el mismo método y las mismas fronteras que code-sena, con un tercio del trabajo. Además, la opción A deja abierta la opción B.
- **En contra:** no se ejercitan los micro-frontends ni el polyglot real. Si eso es un objetivo formativo, hay que elegir la opción B o un ADR nuevo.
