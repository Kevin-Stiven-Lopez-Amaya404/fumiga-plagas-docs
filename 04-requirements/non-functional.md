# 04 · Requisitos no funcionales

| ID | Requisito |
|---|---|
| RNF-01 | **Sin conexión:** la app del técnico funciona completa sin internet durante una jornada (órdenes descargadas, inspecciones, fotos y firmas guardadas en el teléfono) y sincroniza sola al recuperar señal, sin perder datos. |
| RNF-02 | **Localización:** español de Colombia, moneda COP (`$48.500.000`), zona horaria `America/Bogota`, fechas `24 oct 2026` y **hora en formato de 24 h** (no se mezcla con AM/PM). |
| RNF-03 | **Seguridad:** JWT con rol; cada consulta de un Cliente se filtra en el servidor por su `customerId` y sus sedes (RN-IAM-02). Contraseñas con hash (argon2 o bcrypt), HTTPS y secretos fuera del repositorio. |
| RNF-04 | **Trazabilidad:** las inspecciones, aplicaciones, firmas y certificados guardan quién, cuándo y desde qué dispositivo. No se borran; se anulan dejando un motivo. |
| RNF-05 | **Fotos:** se comprimen en el teléfono (máximo unos 500 KB cada una) y se guardan en almacenamiento de objetos, no en la base de datos. |
| RNF-06 | **Conservación:** los certificados y sus evidencias se conservan por lo menos 5 años (dato por confirmar con la normativa). |
| RNF-07 | **Pantallas:** móvil de 390 px de ancho; web de 1280 px como mínimo. Accesible: contraste AA y áreas táctiles de 44 px o más. |
| RNF-08 | **Rendimiento:** las pantallas de listas responden en menos de 1 s con 1.000 órdenes al mes. |
| RNF-09 | **Calidad:** pruebas unitarias del dominio y de los casos de uso, más pruebas de integración de los adaptadores, en CI y en cada PR (DoD). |
