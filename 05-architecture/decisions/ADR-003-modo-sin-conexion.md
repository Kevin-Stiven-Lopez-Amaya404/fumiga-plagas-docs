# ADR-003: App del técnico sin conexión

**Estado:** ACEPTADO (2026-11-29, al construir R2) · **Fecha:** 2026-11-28

## Contexto
Los técnicos trabajan en bodegas, sótanos y zonas rurales (por ejemplo, la piscícola en Neiva), donde casi nunca hay señal. Una orden no puede quedar a medias por falta de internet (RNF-01).

## Decisión
1. **Descarga al iniciar el día:** al abrir la app con señal se descargan las órdenes del técnico para hoy y mañana, con su alcance (estaciones y QR), contactos, productos y lotes disponibles.
2. **Todo se guarda primero en el teléfono:** inspecciones, aplicaciones, fotos y firmas van a SQLite y a los archivos locales, con un `id` UUID creado en el teléfono.
3. **Cola de salida:** cada cambio entra en una cola local en orden. Con señal, se envía a `POST /operations/sync` en lotes. El servidor responde por cada elemento: `aceptado`, `duplicado` (el mismo UUID ya llegó, se ignora) o `rechazado` (con motivo, por ejemplo "lote vencido").
4. **Sin conflictos de edición:** una orden pertenece a un solo técnico (RN-OPS-11), así que sus registros no compiten con los de nadie. Si el administrador **reasigna o cancela** una orden mientras el técnico está sin señal, al sincronizar la orden se marca "requiere revisión" y no se pierde nada.
5. **Las fotos se suben después de los datos**, en segundo plano y con reintentos.
6. **La finalización se valida dos veces:** primero en el teléfono, con las mismas reglas de RN-OPS-06, y otra vez en el servidor. El certificado solo se emite cuando el servidor acepta la orden como Finalizada.

## Consecuencias
- La pantalla "Sincronización" muestra la cola real (órdenes, fotos y MB pendientes).
- El reloj del teléfono puede estar mal: se guardan tanto la hora del teléfono como la hora en que el servidor recibe el dato.
