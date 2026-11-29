# ADR-002: Stack tecnológico

**Estado:** ACEPTADO · **Fecha:** 2026-11-28

> **Ajustes al implementar R0:** **Java 17** (el JDK instalado; igual que code-sena `iam-service`) en vez de 21. Plantillas actuales: **React 19**, Vite 8, Expo SDK 58. JWT con `jjwt` 0.12. Base de datos con JDBC (`JdbcTemplate`) en lugar de JPA: más simple y sin magia para el esquema por dominio.

## Contexto
ADR-001 fija 2 lenguajes. El equipo ya trabajó con Java + Spring Boot hexagonal (code-sena `iam-service`, `clinic-backend`), PostgreSQL + Liquibase (`iam-db`, `clinic-database`), React + Vite (code-sena ADR-009) y React Native + Expo (`smarthome-app-movil`).

## Decisión
| Capa | Tecnología | Por qué |
|---|---|---|
| Backend | **Java 21 + Spring Boot 3**, Maven multimódulo (`*-core` sin Spring web ni JPA, `*-adapters`, `*-api`) | Es el clúster "transaccional + dominio rico" de code-sena (ADR-006). Los módulos de Maven **obligan** a respetar el hexágono |
| Base de datos | **PostgreSQL 16 + Liquibase** | Igual que code-sena. Un esquema por dominio |
| Archivos (fotos, PDF) | **MinIO** (compatible con S3) | Las fotos y los PDF no van en la base de datos (RNF-05) |
| PDF del certificado | OpenPDF o Thymeleaf + Flying Saucer, dentro de `documents` | Sin un tercer lenguaje |
| Contratos | **OpenAPI 3.1** en `fumiga-plagas-contracts`; `openapi-generator` para los stubs de Spring y `openapi-typescript` para el frontend | SDD |
| Web (admin) | **React 18 + TypeScript + Vite**, con las capas `domain` / `application` / `adapter` por dominio, Vitest + Testing Library | Igual que code-sena ADR-009, sin Module Federation |
| Móvil (técnico y cliente) | **React Native + Expo (TypeScript)**, SQLite local, `expo-camera` para QR y fotos, firma en pantalla | Necesario para el modo sin conexión (ADR-003). Un solo app con navegación según el rol |
| Diseño | Tokens de `diseno/.../DESIGN.md` (verde `#006e25`, Hanken Grotesk + Inter) en un paquete `design-tokens` | Un solo origen de colores y tipografía para web y móvil |
| Autenticación | JWT emitido por el módulo `iam` (Spring Security) | — |
| Infraestructura | Docker Compose para desarrollo; GitHub Actions para CI | — |

## Alternativa considerada
**NestJS + Prisma** (como SmartHome). Un solo lenguaje (TypeScript) en todo el proyecto, y más rápido de arrancar. Se descarta frente a Java porque el dueño pidió seguir code-sena, cuyo backend transaccional es Java hexagonal. **Si el dueño prefiere velocidad sobre fidelidad a code-sena, este ADR se cambia a NestJS** y el resto de la documentación no cambia.
