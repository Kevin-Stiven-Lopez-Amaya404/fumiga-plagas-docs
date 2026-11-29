# 02 · Entidades y reglas de negocio

Las reglas tienen un ID para que las HU y las pruebas las puedan citar (`RN-OPS-03`).

## customers
- **Cliente:** razón social, NIT (único), ciudad, sector y estado (activo o inactivo).
- **Sede:** pertenece a un cliente; tiene nombre, dirección y tipo de predio.
- **Plan:** catálogo de planes con frecuencia, vigencia del certificado y cuota base.
- **Contrato:** cliente + plan + cuota mensual acordada + fecha de inicio y de fin + PDF.
- **Estación:** pertenece a una sede; tiene tipo (EC, UV, TP), código, zona o ubicación, QR, estado y posición en el plano.

| ID | Regla |
|---|---|
| RN-CUS-01 | El NIT es único. Formato `NNN.NNN.NNN-D`. |
| RN-CUS-02 | El código de estación es `TIPO-NN` y es único **dentro de la sede**. El QR es único en todo el sistema. |
| RN-CUS-03 | Un cliente **inactivo** no puede recibir órdenes nuevas. Las órdenes ya programadas se cancelan o se reasignan al desactivarlo. |
| RN-CUS-04 | Un cliente tiene como máximo **un contrato vigente**. |
| RN-CUS-05 | Estados de una estación: Activa, Dañada, Faltante, Retirada. Una estación Retirada no entra en las órdenes nuevas. |
| RN-CUS-06 | *(Nueva)* Cada sede puede tener un **plano** (imagen PNG, JPEG o WebP de hasta 5 MB). La posición de cada estación se guarda en **por mil** del ancho y del alto del plano (0 a 1000), así no depende del tamaño de la pantalla. |

### Planes (decisión del 2026-11-28)
| Plan | Frecuencia | Vigencia del certificado |
|---|---|---|
| Premium Industrial | Quincenal | 180 días |
| Comercial Plus | Semanal | 90 días |
| Gastronómico | Quincenal | 90 días |
| Institucional | Mensual | 180 días |
| Agroindustrial | Mensual | 180 días |

## operations
- **Técnico:** código `TEC-NNN`, datos personales, **CAP** (número, entidad, fecha de vencimiento), zona y capacidad diaria.
- **Orden de servicio:** código `OS-AAAA-NNN`, cliente, sede, tipo de servicio, fecha y franja horaria, técnico, estado, estaciones del alcance y productos previstos.
- **Inspección:** orden + estación + datos según el tipo + observación + fotos + fecha y hora.
- **Aplicación:** orden + producto + **lote** + cantidad aplicada + área.
- **Firma:** orden + quién firma (técnico o cliente) + nombre + imagen + fecha y hora.
- **Alerta:** cliente, sede, estación (opcional), severidad (Alta, Media, Baja), estado (Nueva, En revisión, Resuelta) y origen (inspección, manual o solicitud del cliente).
- **Producto y lote:** nombre comercial, ingrediente activo, registro ICA o INVIMA, lote, vencimiento, stock y stock mínimo.

### Ciclo de vida de la orden
```
Programada → En ruta → En ejecución → Finalizada
     └──────────┴──────────→ Cancelada (con motivo)
```

| ID | Regla |
|---|---|
| RN-OPS-01 | Una orden tiene **un solo** estado y una sola fecha. Todas las vistas (técnico, cliente, admin) leen el mismo registro. |
| RN-OPS-02 | Solo se asigna un técnico cuyo **CAP esté vigente en la fecha de la orden**. Se avisa 30 días antes del vencimiento. |
| RN-OPS-03 | Un técnico no puede tener dos órdenes que se crucen en la misma franja. Tampoco puede pasar su capacidad diaria. |
| RN-OPS-04 | Al crear una orden con **recurrencia**, se generan las órdenes siguientes según la frecuencia del plan, hasta el fin del contrato. |
| RN-OPS-05 | El formulario de inspección depende del tipo de estación. **EC:** consumo de cebo (0, 25, 50, 75 o 100 %), roedor capturado, cebo repuesto y estado. **UV:** capturas de moscas, zancudos, polillas, avispas y otros, más el estado de la lámpara. **TP:** capturas de cucarachas, hormigas, arañas y otros. |
| RN-OPS-06 | Para pasar una orden a **Finalizada** se exige: todas las estaciones del alcance inspeccionadas (o marcadas "no inspeccionada" con motivo), al menos una aplicación registrada **o** la indicación "sin aplicación", y la firma del técnico **y** la del cliente. |
| RN-OPS-07 | No se puede aplicar un **lote vencido**. Cada aplicación descuenta el stock del lote. |
| RN-OPS-08 | Una inspección crea una **alerta automática** si: la estación está Dañada o Faltante (severidad Media), el consumo de cebo es de 75 % o más (Media), hay un roedor capturado dentro de la planta (Alta) o el técnico la marca como brecha estructural (Alta). **Implementado 2026-11-29** al finalizar la orden; el roedor cuenta como Alta en cualquier zona. **Agregadas y confirmadas (2026-11-29):** lámpara UV con tubo roto o falla de balasto (Media) o sucia (Baja), capturas altas por estación (UV ≥ 20, TP ≥ 10, Media) y estación sin inspeccionar (Baja). La brecha estructural se marca con un sí/no en el formulario de inspección. |
| RN-OPS-09 | "Programar visita correctiva" en una alerta crea una orden nueva vinculada a esa alerta. |
| RN-OPS-10 | Si el stock de un producto queda por debajo del mínimo, se genera un aviso al administrador. |
| RN-OPS-11 | El técnico trabaja **sin conexión**. El servidor es la fuente de verdad. Como cada orden pertenece a un solo técnico, sus registros de esa orden no entran en conflicto con los de nadie más. |
| RN-OPS-12 | *(Nueva, confirmada 2026-11-29)* EPP de la orden según la categoría de los productos previstos: siempre overol, botas y guantes de nitrilo; insecticida suma respirador para vapores orgánicos y gafas; desinfectante suma gafas y tapabocas. |
| RN-OPS-13 | *(Nueva, confirmada 2026-11-29)* Plazo de atención de una alerta según su severidad: Alta 24 h, Media 72 h, Baja 7 días. Al finalizar la visita correctiva, la alerta queda resuelta sola. |

## documents
| ID | Regla |
|---|---|
| RN-DOC-01 | Un certificado se emite **solo desde una orden Finalizada**. Cada orden tiene un único certificado. |
| RN-DOC-02 | Numeración `CERT-AAAA-NNNN`, consecutiva y única. Pertenece a **un** cliente y **una** sede. |
| RN-DOC-03 | La vigencia sale del plan del cliente: desde la fecha de finalización más los días de vigencia del plan. |
| RN-DOC-04 | El certificado se entrega **sin importar el estado de pago**. |
| RN-DOC-05 | El PDF lleva un **QR** con una URL pública de verificación que muestra cliente, sede, fechas, vigencia y estado, sin pedir inicio de sesión. |
| RN-DOC-06 | El certificado lo firma el **responsable técnico** configurado en Configuración (definido por el dueño el 2026-11-29; sus datos personales no se guardan en el repositorio). |
| RN-DOC-07 | Se avisa al cliente 30 y 15 días antes de que venza su certificado. |
| RN-DOC-08 | *(Nueva)* El certificado guarda una copia de todo lo impreso al emitirse: si luego cambia el cliente, la empresa o el responsable técnico, el certificado emitido no cambia. Un certificado se puede **anular** con motivo; la verificación pública muestra ANULADO. |

## billing
| ID | Regla |
|---|---|
| RN-BIL-01 | Una factura al mes por cliente con contrato vigente, por la cuota acordada. Numeración `FAC-AAAA-NNN`. |
| RN-BIL-02 | Estados: Pendiente, Pagada, Vencida (desde el día siguiente al vencimiento). |
| RN-BIL-03 | La factura electrónica DIAN queda para una fase posterior (ver backlog). |
| RN-BIL-04 | *(Confirmada 2026-11-29)* La cuota del contrato es antes de IVA; la cuenta de cobro suma IVA 19 %. |
| RN-BIL-05 | *(Confirmada 2026-11-29)* Se paga a 30 días de emitida. Se aceptan abonos parciales; solo se anula una cuenta sin pagos. |

## iam
| ID | Regla |
|---|---|
| RN-IAM-01 | Roles: Administrador, Técnico y Cliente. Un usuario tiene un solo rol. |
| RN-IAM-02 | Un usuario Cliente pertenece a **un** cliente y ve **solo las sedes asignadas**. Nunca ve datos de otros clientes. |
| RN-IAM-03 | Un usuario Técnico está vinculado a un registro de técnico (`TEC-NNN`). |
| RN-IAM-04 | El alta de usuarios es **por invitación**: el usuario recibe un enlace y define su propia contraseña. **Mientras no haya proveedor de correo (ADR-006):** el administrador crea el usuario con una clave temporal (se ve una sola vez) y el usuario la cambia al entrar. |
| RN-IAM-05 | *(Nueva)* La clave tiene al menos 10 caracteres, con letras y números. |
