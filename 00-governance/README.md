# 00 · Gobierno del proyecto

## Git y GitHub
- **Flujo:** GitHub Flow. `main` siempre debe poder desplegarse. Las ramas salen de `main` y se nombran `feature/HU-XXX-descripcion`, `fix/...` o `docs/...`.
- **Commits (Conventional Commits):** `tipo(ámbito): descripción`, en imperativo y con 72 caracteres como máximo. Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`. El ámbito es el dominio: `customers`, `operations`, `documents`, `billing`, `iam`, `web`, `mobile`.
- **Pull requests pequeños:** que se puedan revisar en menos de 60 minutos. Enlazan la HU (`Closes #12`). CI en verde antes de pedir revisión.
- **Seguridad:** nunca se suben secretos al repositorio. Los datos sensibles van en `.env` (incluido en `.gitignore`). `main` está protegida.

## Definición de listo (DoR): cuándo una HU puede empezar
- [ ] Tiene un ID (`HU-XXX-NNN`), un rol y un "para qué".
- [ ] Tiene criterios de aceptación verificables (Dado / Cuando / Entonces).
- [ ] La pantalla está identificada en el inventario de [12-ux-ui](../12-ux-ui/revision-diseno.md).
- [ ] Las reglas de negocio que toca están en [02-domain](../02-domain/entities-and-rules.md).
- [ ] Si toca la API, el endpoint está en [07-api](../07-api/api-surface-map.md).

## Definición de terminado (DoD): cuándo una HU está lista
- [ ] El código respeta las capas hexagonales (`domain` → `application` → `adapter`).
- [ ] Hay pruebas unitarias del caso de uso y del dominio, y una prueba de integración del adaptador. Todo en verde.
- [ ] El contrato (OpenAPI) está actualizado si cambió la API.
- [ ] La documentación afectada se actualizó en el mismo PR.
- [ ] El PR fue revisado y aprobado, con CI en verde.

## Reglas de documentación
- Esta carpeta `docs/` es la **fuente de verdad**. Stitch es solo referencia visual: si no coinciden, manda `docs/`.
- Toda decisión técnica importante se registra como un ADR en `05-architecture/decisions/`.
- Los datos de ejemplo salen únicamente de [06-data/data-model.md § Datos semilla](../06-data/data-model.md#datos-semilla).
