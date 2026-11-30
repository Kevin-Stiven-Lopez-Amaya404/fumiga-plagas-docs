# Análisis de la app móvil: diseño de Stitch vs. app construida

Fecha: 2026-11-30. Fuentes: las 20 pantallas móviles vigentes de Stitch (exportadas el 2026-11-28 en `diseno/`, ver `revision-diseno.md` §1), el código de `fumiga-plagas-mobile` y la API de `operations-service`.

**Decisión del dueño (2026-11-30):** el diseño de Stitch es el que se quiere. Orden de trabajo: (1) este análisis, (2) llevar la app al diseño con la marca y los datos de Fumiplagas Institucionales, (3) seguimiento en vivo del técnico y lo demás.

**Decisiones de seguimiento:** la ubicación del técnico se comparte **solo durante la visita** (desde "Voy en camino" hasta finalizar) y el mapa es **OpenStreetMap** (gratis, sin clave).

> La web se alimenta de la móvil: todo lo que registra el técnico (inspecciones, productos, fotos, firmas, cierre) llega a la web al sincronizar, y de ahí salen el certificado, las alertas y los indicadores.

---

## 1. App del técnico

| Pantalla (Stitch) | Lo que ya hace la app | Lo que falta | Prioridad |
|---|---|---|---|
| Inicio | Saludo, órdenes de hoy y próximas, aviso de registros sin enviar | Tarjeta de estado de sincronización (en línea / sin conexión, última vez) | Media |
| Mis órdenes | — (todo está en Inicio) | Pestaña propia con filtros **Todas / Pendientes / En ejecución / Completadas** e **historial** de órdenes terminadas ("Ver reporte") | Alta |
| Detalle de la orden | Cliente, sede, dirección, Llamar, Cómo llegar, estaciones por tipo, EPP, productos previstos, "Iniciar servicio" | Mapa en miniatura de la sede; alcance por **zona**; **EPP "toca para verificar"** (marcar cada elemento antes de iniciar, RN-OPS-12); botón **"Voy en camino"** (activa el seguimiento) | Alta |
| Estaciones | Barra de progreso, QR, código manual, estado por estación, motivo si no se inspeccionó | Encabezado con técnico y %; **hora** de cada estación inspeccionada; estación "en progreso" resaltada; filtro | Media |
| Inspección: cebo | Consumo 0–100 %, roedor capturado, cebo repuesto, estado, brecha, observación, foto | Botones grandes tipo Stitch (hoy son listas); acceso a la galería de la estación | Media (diseño) |
| Inspección: luz UV | Conteo por especie, estado de la lámpara, brecha, observación, foto | Igual que arriba | Media (diseño) |
| Inspección: pegamento | Conteo por especie, brecha, observación, foto | **Etiquetas rápidas** ("+ Pegamento limpio", "+ Trampa reemplazada", "+ Humedad en zona") | Baja |
| Fotografías | Tomar foto por estación o general; contador | **Galería** para ver lo tomado y **borrar** una foto mala antes de enviarla | Alta |
| Productos aplicados (no está en Stitch) | Lote vigente con stock, cantidad, área, "sin aplicación" | Nada para el negocio; solo estilo | — |
| Firmas y cierre | Lista de lo que falta, firmas con nombre, finalizar | **Resumen** (estaciones x/y, inspecciones completas, N evidencias); cargo de quien firma | Media |
| Sincronización | Pendientes, rechazados, sincronizar ahora | Vista **por orden** ("14 estaciones, 4 fotos pendientes"), aviso claro de "sin conexión" | Media |
| Perfil | Nombre, código, CAP con vencimiento, cerrar sesión | Estilo del diseño | Baja |

Barra inferior del técnico en Stitch: **Inicio · Mis órdenes · Sincronización · Perfil** (la app tiene 3; falta Mis órdenes).

## 2. App del cliente

| Pantalla (Stitch) | Lo que ya hace la app | Lo que falta | Prioridad |
|---|---|---|---|
| Inicio | Próxima visita, servicios del mes, alertas abiertas, certificado vigente, indicadores por sede en texto, pedir revisión | Encabezado con empresa, **NIT y plan**; **aviso rojo de alertas activas** con "Ver"; **gráfico de actividad de 6 meses**; últimos certificados con **descargar** | Alta |
| Mis servicios | Lista de servicios y detalle con resultado por estación, productos y firmas | **Filtros por sede y estado**; "Solicitar nuevo servicio" arriba; **"Seguimiento en vivo"** cuando el técnico va en camino o está en la sede; **"Ver certificado"** desde el servicio; "Modificar fecha" (como solicitud al administrador) | Alta |
| Reportes y certificados | Certificados con PDF y enlace de verificación | Filtros por sede y periodo; **fotos del servicio** (hoy el cliente no puede verlas: la API solo deja ver fotos al admin y al técnico) | Alta |
| Alertas | Lista con severidad y estado, pedir revisión | **Foto y descripción** del hallazgo, técnico que la detectó, **"Solicitar revisión" sobre esa alerta**, **historial de resueltas** | Alta |
| Indicadores | — (solo un resumen en Inicio) | **Pantalla propia** por sede o consolidado: estaciones activas, consumo de cebo, **capturas por especie con tendencia** vs. el mes anterior, certificado vigente y firmante | Alta |
| Perfil / Configuración | Nombre, cuentas de cobro, cerrar sesión | **Datos de la empresa** (NIT, dirección, contacto), plan y renovación, **Llamar / WhatsApp a Fumiplagas** (317 703 2257), contrato, preferencias de avisos (HU-CLI-007) | Alta |

Barra inferior del cliente en Stitch: **Inicio · Servicios · Reportes · Alertas · Perfil** (la app tiene Inicio · Servicios · Certificados · Alertas · Cuenta: se renombra).

## 3. Lo que NO se copia del diseño

| Del diseño | Por qué no | En su lugar |
|---|---|---|
| Nombre "Fumiga Plagas", verde, ícono de insecto | Marca vieja | Logo y colores de **Fumiplagas Institucionales** (azul #003060, verde azulado #289888) |
| Alertas por **SMS** | Cuesta por mensaje y no hay proveedor | Correo (ya funciona) y notificación al celular |
| **Modo oscuro** e **idioma** | No aportan al negocio | — |
| "Ejecutivo asignado Ing. Roberto Silva" | Persona inventada | Contacto real de la empresa (teléfono/WhatsApp de su web) |
| "Renovación Dic 2025", "Versión 2.4.1 Enterprise", datos que no cuadran entre pantallas | Datos de ejemplo | Datos reales de la API |
| Seguimiento en vivo **todo el tiempo** | Privacidad y batería | Solo durante la visita (decisión del dueño) |

## 4. Lo que falta para el núcleo del negocio

El flujo principal ya funciona de punta a punta: el administrador crea la orden (con recurrencia) → el técnico la ejecuta sin conexión → al sincronizar llega a la web → al finalizar se emite el certificado (evento) → el cliente lo descarga y lo verifica por QR → facturación mensual y pagos. Lo que falta:

1. **Las fotos se pueden perder.** Quedan en la caché del teléfono hasta sincronizar; si el sistema la limpia antes, se pierde la evidencia. Copiarlas a almacenamiento permanente al tomarlas. *(Riesgo más alto, cambio pequeño.)*
2. **Nadie pasa la orden a "En camino".** El estado existe en el servidor pero la app no lo usa. Es el disparador del seguimiento en vivo y del aviso al cliente.
3. **Seguimiento en vivo** (pedido del dueño): el técnico envía su ubicación mientras va en camino y durante el servicio; el cliente la ve en un mapa solo para su sede; el administrador ve a los técnicos activos en la web.
4. **El cliente no ve las fotos** de su servicio ni de sus alertas: hace falta permitirle ver las fotos de sus propias órdenes.
5. **Notificaciones al celular**: al técnico cuando le asignan una orden; al cliente cuando el técnico va en camino y cuando su certificado está listo.
6. **Historial del técnico**: hoy no ve sus órdenes terminadas.
7. **EPP verificable** antes de iniciar (RN-OPS-12): hoy solo se lista.
8. **Calificación del servicio** por el cliente (1 a 5 y comentario), para medir a los técnicos. *(Propuesta, no está en el diseño.)*
9. **Probar en un teléfono real** (cámara, QR, GPS): requiere el APK.

## 5. Plan

| Fase | Contenido |
|---|---|
| 2. Diseño con la marca | Componentes visuales al estilo Stitch con el logo y la paleta; técnico: Mis órdenes con filtros e historial, detalle con EPP verificable, galería de fotos, resumen de cierre, sincronización por orden; cliente: Inicio con gráfico y aviso de alertas, filtros, Reportes con fotos, Alertas con foto, Indicadores, Perfil con datos de la empresa y WhatsApp. Fotos permanentes (punto 1). |
| 3. Seguimiento y avisos | "Voy en camino", ubicación durante la visita, mapa OpenStreetMap para el cliente y para la web, notificaciones al celular. |

## 6. Estado (2026-11-30, noche)

| Qué | PR | Estado |
|---|---|---|
| App del técnico al diseño de Stitch: Mis órdenes con filtros e historial, EPP verificable, galería de fotos, fotos permanentes, cierre con resumen, sincronización por orden | mobile #9 | Hecho, revisado en navegador |
| App del cliente al diseño de Stitch: Inicio con gráfico y alertas, filtros, reportes, alertas con detalle e historial, Indicadores, Perfil con Llamar / WhatsApp | mobile #10 (sobre #9) | Hecho, revisado en navegador |
| API para el cliente: su empresa (`/customers/mine`), contacto público (`/public/company`), fotos e indicadores por especie | customers #6, documents #6, operations #10 | Hecho; SQL validado en Postgres |
| Seguimiento en vivo: "Voy en camino", ubicación solo durante la visita, mapa OSM para el cliente | mobile #11 (sobre #10), operations #11 (sobre #10), operations-db #2 | Hecho; falta probar GPS en teléfono real |
| Técnicos en ruta en el dashboard web | web #6 | Hecho, revisado en navegador |
| Correo al cliente "el técnico va en camino" | notifications #3 | Hecho, con prueba |

**Pendiente:** notificaciones al celular (push; requiere cuenta de Expo), calificación del servicio, ubicación en segundo plano (hoy solo con la app abierta), APK y prueba en teléfono real.
