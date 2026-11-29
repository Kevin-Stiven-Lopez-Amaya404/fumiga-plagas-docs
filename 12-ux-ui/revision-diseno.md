# Revisión del diseño (Stitch): Fumiga Plagas

Fecha: 2026-11-28. Fuente: proyecto de Stitch "UI Screen Development". Se exportó en `diseno/export-1` a `export-7`: cada pantalla trae `code.html` y `screen.png`, y el sistema de diseño está en `industrial_service_intelligence/DESIGN.md`.

> Stitch es la **referencia visual**. Los datos y las reglas del negocio salen de **este documento**. Donde el diseño y este documento no coincidan, manda este documento.

---

## 1. Pantallas vigentes y obsoletas

### App del técnico (móvil, 390 px)
| Vigente | Carpeta |
|---|---|
| Login | export-1/login |
| Inicio | export-1/inicio_t_cnico |
| Mis órdenes | export-1/mis_rdenes |
| Detalle de la orden (nuevo) | export-3/detalle_de_la_orden |
| Estaciones de servicio | export-1/estaciones_de_servicio |
| Inspección: cebo roedores | export-3/inspecci_n_estaci_n_de_cebo |
| Inspección: luz UV | export-3/inspecci_n_trampa_de_luz_uv |
| Inspección: pegamento | export-3/inspecci_n_trampa_de_pegamento |
| Fotografías | export-1/toma_de_fotograf_as |
| Firmas y cierre | export-1/firmas_y_cierre_de_orden |
| Sincronización en línea | export-3/sincronizaci_n_en_l_nea |
| Sincronización sin conexión | export-3/sincronizaci_n_sin_conexi_n |

**Obsoletas (borrar en Stitch):** export-1/detalle_de_la_orden (#00125), export-1/registro_de_inspecci_n y export-1/estado_de_sincronizaci_n.

### Portal del cliente (móvil, 390 px)
| Vigente | Carpeta |
|---|---|
| Login | export-2/login |
| Dashboard ("Hola, Carlos") | export-2/dashboard_cliente |
| Mis servicios | export-3/mis_servicios |
| Reportes y certificados | export-3/reportes_y_certificados |
| Alertas | export-3/alertas |
| Indicadores | export-3/indicadores |
| Configuración / Perfil | export-3/configuraci_n |
| Mi perfil | export-2/mi_perfil_cliente (**todavía usa la barra del técnico**) |

**Obsoletas:** export-2/centro_de_alertas_y_notificaciones, export-2/configuraci_n ("Alex Rivera", en inglés), export-2/dashboard_cliente_simplificado, export-2/indicadores_de_control_de_plagas, export-2/mis_servicios_cliente, export-2/reportes_y_descargas_pdf y **export-5/dashboard_cliente** (reportes de 2023 y menú de administrador incrustado).

### Portal del administrador (web, 1280 px)
Vigentes: export-5 (dashboard_administrador, clientes, detalle_de_cliente, rdenes_de_servicio, nueva_orden_de_servicio, **agenda_semanal_2**, t_cnicos), export-4 (productos, estaciones_y_plano, alertas, reportes_y_certificados, facturaci_n), export-6 (detalle_de_orden_os_2026_125, nuevo_cliente, **usuarios_y_accesos_2**) y export-7 (configuraci_n, login_administrador, nuevo_t_cnico, invitar_usuario_modal).

**Obsoletas:** export-5/agenda_semanal_1, export-6/usuarios_y_accesos_1 y toda la primera fila vieja del administrador en el lienzo.

---

## 2. Contradicciones que bloquean la construcción

Son errores de **datos y de reglas**, no de estilo. Si se programan tal cual, el sistema queda incoherente.

### 2.1 La orden OS-2026-125 tiene 3 historias distintas
| Pantalla | Fecha | Estado |
|---|---|---|
| App del técnico (Inicio, Estaciones) | 24 oct | En ejecución, 3/28 estaciones |
| Admin, Órdenes de servicio | 14 oct | En ejecución |
| Admin, Agenda | martes 20 oct ("hoy") | En ejecución |
| Admin, Detalle de orden, Estaciones y Productos | 14 oct | **Finalizada**, 28/28, firmada |
| Cliente, Mis servicios | no aparece (muestra OS-2026-042 del 24 oct con Carlos Pérez) | n/a |
| Cliente, Dashboard | próxima visita 24 oct con **Carlos Pérez** | n/a |

**Regla para construir:** una orden tiene un solo ciclo de vida (Programada → En ruta → En ejecución → Finalizada → Certificada), y todas las vistas la leen del mismo registro.

### 2.2 El certificado se emite antes de terminar el servicio
- El admin dice que CERT-2026-1042 sale de OS-2026-125 el 14 oct. El cliente lo muestra con vigencia desde el 28 sep, y el modal "Enviar" del admin lo asigna a **Industrias Alimenticias**.
- CERT-2026-0812 es "vigente, Sede Norte, Empresa Ejemplo" para el cliente, pero "vencido, Supermercados El Amanecer" para el admin.

**Regla:** solo se emite un certificado desde una orden **Finalizada** con firmas. El número es único y pertenece a un solo cliente y una sola sede.

### 2.3 Precios y planes no coinciden entre pantallas
| Plan | Clientes / Facturación | Nuevo cliente | Configuración |
|---|---|---|---|
| Premium Industrial | quincenal; Empresa Ejemplo paga $6.800.000/mes e Industrias $12.400.000/mes | quincenal, **$1.450.000/mes** | quincenal |
| Comercial Plus | **semanal** | semanal, $2.380.000 | **mensual** |
| Institucional | **mensual** | mensual, $890.000 | **trimestral** |
| Gastronómico | **quincenal** | **bisemanal** | **bimensual** |

Además, Configuración cobra **por estación o tratamiento** ($180.000/estación…), mientras Nuevo cliente cobra **por plan mensual**. **Hay que decidir el modelo de cobro** (ver sección 5).

### 2.4 Datos maestros que siguen mal
- **Sede Bodega 42:** aparece como "Parque Industrial Norte" (cliente, técnico, Perfil) y como "Zona Franca" (Estaciones, Productos, Detalle de orden, Nueva orden). Usar **Parque Industrial Norte**.
- **Industrias Alimenticias:** en Detalle de cliente sus sedes son Planta Principal, Distribución Norte y Bodega Sur, pero el Dashboard y la Agenda usan "Planta Norte", que no existe.
- **Contacto Carlos Mendoza:** figura como "Jefe de Mantenimiento" y también como "Director de Operaciones", con 3 correos distintos. Nuevo técnico además usa su nombre para un técnico.
- **Responsable técnico de los certificados:** aparecen Ing. Mauricio Restrepo, "Ing. R. Valenzuela" y "Dra. Camila Morales". Hay que definir uno (o la lista oficial).
- **Clientes y técnicos que no existen** y siguen en: Nueva orden (Logística del Sur, Hospital Central, Restaurantes El Roble), Reportes (Hospital San Rafael y NIT falsos en el modal "Generar certificado"), Alertas (Luisa Mendoza, David Soler como "Móvil"), Técnicos (OS-2026-121 "Bodega Central", OS-2026-129 "Logística del Norte"), Sincronización sin conexión (Logística del Norte), Mis órdenes del técnico ("Restaurante El Sabor") y Nuevo cliente (líder "Carlos Rodríguez V.").
- **Invitar usuario (modal):** el fondo muestra 148 usuarios y empresas reales (**Grupo Nutresa, Colombina, Baxter**). Hay que cambiarlas por datos ficticios, porque no se deben usar marcas reales como clientes de ejemplo.
- **Órdenes cruzadas:** en Productos, OS-2026-122 es Colegio San Martín y OS-2026-123 es Supermercados; en Órdenes es al revés.
- **Agenda:** OS-2026-126, 127 y 128 aparecen a la vez "sin asignar" y asignadas.
- **Números del mes:** el Dashboard dice "142 realizados"; Órdenes dice "125 en total, 71 completadas" y "6 técnicos activos" cuando solo hay 4; Facturación tiene 46 facturas en el mes para 6 clientes.
- **Indicadores del cliente:** dice 26/28 estaciones, pero Bodega 42 18/18 + Sede Norte 6/8 suman 24/26. El técnico, en cambio, dice que solo Bodega 42 tiene 28.
- **Códigos de estación:** el cliente y las alertas usan "E-04"; el resto usa "EC-04".
- **Piscícola Botero:** está "Inactivo" en Clientes, pero tiene un servicio programado el 29 oct y alertas críticas.

### 2.5 Cumplimiento sanitario
- **Carlos Pérez (TEC-405):** su carné de aplicador "vence Sep 2026" y aparece como **Vigente** en octubre. El sistema debe **bloquear** la asignación de órdenes a técnicos con carné vencido y avisar 30 días antes.
- **Horas mal escritas:** "14:00 PM", "16:45 PM", "14:30 PM". Usar 24 h **o** AM/PM, nunca las dos.

---

## 3. Pantallas que faltan

| App | Pantalla | Por qué hace falta |
|---|---|---|
| Técnico | **Registrar productos aplicados** (producto, lote, cantidad real, área) | El admin y el certificado muestran lote y dosis aplicada, pero el técnico no tiene dónde registrarlos; hoy solo ve "productos a aplicar" |
| Técnico | **Mi perfil** | Está en la barra, pero no hay pantalla (carné, datos, cerrar sesión) |
| Técnico | **Escanear QR** de estación | Hay un botón QR en Estaciones, pero no hay pantalla de cámara ni de "estación no encontrada" |
| Cliente | **Detalle de servicio** | El botón "Ver detalle" de Mis servicios no lleva a ninguna parte |
| Cliente | **Solicitar servicio** (formulario) | Lo usan Mis servicios y Alertas |
| Cliente | **Seguimiento en vivo** | Botón en Mis servicios |
| Todos | **Recuperar contraseña** | Enlace en los 3 logins |
| Público | **Verificación de certificado por QR** | Los certificados prometen que "cualquier auditor puede verificar sin contraseña" |
| Admin | **Detalle de técnico** | Para ver el historial y el carné de cada técnico |

---

## 4. Otras observaciones
- **Mi perfil del cliente** todavía usa la barra del técnico (Inicio / Mis órdenes / Sincronización / Mi perfil).
- La barra del técnico dice "Mi perfil" en unas pantallas y "Perfil" en otras.
- **Diseño:** DESIGN.md pide la barra lateral del admin en gris oscuro, pero las pantallas la muestran clara. Al construir, seguir las pantallas o actualizar DESIGN.md.
- El **campo de contraseña** de los logins es un bloque gris (es un mock y hay que construirlo como campo real).
- En el Detalle de orden del admin aparecen detalles técnicos de relleno ("blockchain interna", "SIVIGILA 2026-992", "RFC-3161"). Construir solo lo que el negocio necesita.
- La regla de **liberar certificados cuando se paga la factura** (aparece en Facturación): **resuelto**, el certificado se entrega sin importar el pago (RN-DOC-04, decisión del 2026-11-28).

---

## 5. Decisiones de negocio (tomadas el 2026-11-28)
1. **Cobro:** plan mensual fijo por cliente. La cuota depende del plan y de las sedes. Se ignoran las "Tarifas base por estación" de Configuración, o se dejan solo como referencia para cotizar.
2. **Alcance:** una sola empresa, Fumiga Plagas (no SaaS). No hace falta separar datos por empresa.
3. **Certificado:** se genera y se entrega apenas la orden queda Finalizada y firmada, **sin depender del pago**. Hay que quitar de Facturación la regla de "liberación de certificados".
4. **Frecuencias y vigencias:**

| Plan | Visitas | Vigencia del certificado |
|---|---|---|
| Premium Industrial | Quincenal (24 al año) | 180 días |
| Comercial Plus | Semanal (52 al año) | 90 días |
| Gastronómico | Quincenal (24 al año) | 90 días |
| Institucional | Mensual (12 al año) | 180 días |
| Agroindustrial | Mensual (12 al año) | 180 días |

5. **Responsable técnico que firma:** definido por el dueño el 2026-11-29 y configurado en Configuración (el seed conserva un nombre de prueba).

---

## 6. Datos maestros
Se trasladaron a [06-data/data-model.md § Datos semilla](../06-data/data-model.md#datos-semilla), que es la única fuente. Allí está el escenario completo de demostración ("hoy" = martes 20 oct 2026), con una sola historia para cada orden.
