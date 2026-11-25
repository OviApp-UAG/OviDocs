# OviApp — Guía del proyecto

**Versión:** 1.0 · **Actualizada:** 19 de noviembre de 2026.

**Actualización de contratos API:** 17 de noviembre de 2026; véase [DOC-002](../arquitectura/CONTRATOS_API.md#contratos-api).

Esta guía explica el contexto, alcance y organización de OviApp, también denominado AgroTech en el levantamiento. La especificación normativa está distribuida por tema en los cinco documentos del [mapa del SRS](../requerimientos/REQUERIMIENTOS.md#mapa-del-srs); sus fichas RF, datos, reglas, objetivos RNF y criterios de aceptación determinan el comportamiento requerido.

**Estado:** definición documental completa para revisión y aprobación; no acredita software implementado, pruebas ejecutadas, validación clínica o autorización de producción. La documentación diferencia el hito académico de la operación institucional.

## 1. Qué problema resuelve OviApp

Productores y asociaciones necesitan reunir la información que hoy distribuyen entre libretas, pizarrones y Excel: animales, partos, filiación, crecimiento, sanidad, alimentación, movimientos y resultados del rancho. La captura debe ser comprensible para trabajo de campo y tolerar conectividad limitada; la consulta institucional debe separar ranchos y responsabilidades.

La versión definida incluye cuentas, ranchos independientes y afiliación, invitaciones/permisos, ficha e inventario, nacimientos/correcciones, sanidad y destete, nutrición, indicadores, finanzas, Excel, bajas, ventas, transferencias y publicación básica de ofertas. Se conservan RF-01 a RF-20 y el adicional RF-21. QR queda fuera de esta versión; pagos electrónicos, subastas, emisión fiscal, certificación gubernamental e integración directa con SINIIGA no se incluyen.

La demo académica ante las asociaciones está programada para el **3 de diciembre de 2026 a la 1:00 p. m.**, con datos ficticios. El jurado abre OviWeb en **Render** mediante QR o URL, con API y PostgreSQL en **AWS**. Ivan prepara y prueba el entorno. La revisión de Bases de Datos es el **27 de noviembre** y el video técnico vence el **7 de diciembre**. Véanse [DOC-008](../requerimientos/ACEPTACION.md#operacion-doc008) y los [criterios académicos](../requerimientos/ACEPTACION.md#evaluacion-academica).

### Organizaciones y condiciones de campo

El [levantamiento F-12](../fuentes/Generalidades_app_gestion_ovina_completado.docx) identifica a la Asociación Ganadera Local de Ovinocultores de Tlaquepaque (AGLOT) como posible enlace con productores y ranchos para un piloto. La Asociación Mexicana de Criadores de Ovinos Pelifolk de Registro, A.C. aporta experiencia en registros productivos, reproductivos y genealógicos. La Secretaría de Agricultura y Desarrollo Rural de Jalisco (SADER Jalisco) se describe como vínculo entre las asociaciones y la UAG. La fuente reporta alrededor de 150 productores asociados entre las dos asociaciones y 3 750 ranchos ovinos en el padrón estatal. Quedan por confirmar los participantes y ranchos de un piloto.

El levantamiento describe captura en papel, con uso ocasional de Excel o WhatsApp, y señal intermitente o nula en potreros y corrales alejados. Para las pruebas en campo se consideran teléfonos Android de gama media o baja, pantallas de captura con botones grandes, pocos pasos y vocabulario de los productores, además de pérdida y recuperación de conexión en los flujos de captura. La encuesta para confirmar qué equipos usan los productores queda pendiente. Los criterios de aceptación aplicables se consultan en [SRS §10](../requerimientos/REQUERIMIENTOS.md#calidad).

## 2. Personas, cuentas y ámbitos

Una persona conserva su cuenta al colaborar en distintos ranchos; su teléfono verificado sirve para invitarla y su identidad interna permanece estable. Se distingue dueño oficial/custodio, codueños, trabajadores y miembros institucionales. Cada vínculo mantiene sus permisos; cambiar de rancho no traslada facultades.

Las invitaciones son exclusivamente internas: se captura el teléfono y la persona las consulta y acepta dentro de OviApp. No se envían SMS, WhatsApp, correo ni enlaces externos de invitación. Si aún no tiene cuenta, la invitación aparece al registrarse y verificar ese teléfono, siempre que siga vigente. Verificar la cuenta es un flujo separado de invitar; la invitación por sí sola no concede acceso.

| Perfil | Función y límite esencial |
|---|---|
| Dueño | Administra su rancho, invita, autoriza usuarios y operaciones dentro de sus facultades. Solo un dueño invita a otro dueño; solo el oficial retira codueños |
| Trabajador | Consulta y captura operativa predeterminadas. Edición, aislamiento, reintegración, bajas o captura financiera requieren permisos específicos; no obtiene aprobación clínica o institucional |
| Veterinario particular | Consulta clínica, sanidad, aptitud, productos y nutrición dentro de competencia y permisos. Necesita invitación individual del dueño |
| Administrador de asociación | Administra miembros, afiliaciones, ámbitos y resoluciones institucionales; no obtiene propiedad ni acceso irrestricto a finanzas privadas |
| Técnico evaluador | Revisa ranchos y trámites asignados. No reemplaza al veterinario ni suspende cuentas globales |
| Veterinario de asociación | Funciones veterinarias con perfil institucional; el administrador lo incorpora y cada dueño debe invitarlo. Afiliación no concede acceso automático |

Los permisos efectivos combinan perfil vigente, concesión individual, vínculo activo y regla del evento. Nadie se eleva privilegios. Un límite restrictivo de perfil no deja facultades antiguas activas; una ampliación no las concede por defecto. Un trabajador puede tener vínculos explícitos separados sin duplicar su cuenta.

Crear un rancho no requiere asociación. Se permite una afiliación institucional activa por rancho en esta versión. La afiliación comparte un expediente definido, sin abrir datos de todos los productores entre sí. Clínica y finanzas adicionales requieren finalidad y concesión expresas. La baja no elimina el rancho ni permite consulta viva de hechos posteriores; el archivo institucional queda acotado.

Primer acceso y recuperación requieren internet. Después existe autorización offline de hasta 7 días; al vencer se bloquea el negocio, conservando pendientes. Cerrar sesión no los borra ni permite a otra cuenta verlos. Una persona que adquiere un número reciclado no hereda accesos.

Consulta y edición son permisos distintos. El historial se ve con permiso de consulta de la ficha y sus campos, sin revelar otros ámbitos. Las matrices y detalles están en [SRS §2](../requerimientos/REGLAS_DE_NEGOCIO.md#permisos) y [SRS §4](../requerimientos/REGLAS_DE_NEGOCIO.md#offline).

## 3. Trabajo del rancho

### Ficha e identificación

Cada animal conserva identidad interna permanente y folios de manejo por rancho/estancia. El folio lo captura la persona, admite hasta 20 caracteres y se compara normalizado para evitar duplicados dentro del rancho. Se conserva la historia al transferir.

Arete, SINIIGA, chip y registro genealógico son identificadores distintos. Arete y SINIIGA pueden agregarse después del nacimiento. La reposición o rectificación se realiza por trámite con historial, sin sobrescribir libremente una identidad oficial. OviApp no expide identificadores o certificados gubernamentales.

Una ficha completa de cría exige los datos definidos en el SRS. La falta de peso, evidencia o certeza de filiación permite un registro provisional marcado, sin inventar datos. Comprados admiten edad aproximada en años/meses y padres desconocidos; sexo, raza, color, peso actual y foto son necesarios para completar el alta.

Raza y color se eligen de catálogos centrales versionados. Pesos en kg con hasta dos decimales. La genealogía muestra padres, abuelos y bisabuelos, diferencia desconocido de externo conocido y no certifica por sí misma genética o pureza.

### Partos y correcciones

Se selecciona la madre, fecha del parto y número de crías; después se completan las fichas generadas. Cancelar una ficha antes del alta reduce el total. El parto y sus fichas se confirman como unidad y los reintentos no crean animales nuevos.

El padre sugerido corresponde a la gestación que originó el parto, con grado de certeza; no al último semental hoy asignado. Se permiten regularizaciones justificadas y filiación desconocida/presunta cuando no existe evidencia suficiente.

En afiliados, el corte es por mes calendario en America/Mexico_City. La captura contrastable oportuna puede llegar después sin volverse extemporánea por recepción; un reloj editable no acredita el plazo. Los nacimientos anteriores a la afiliación conservan edición directa; los registrados durante ella requieren la ruta institucional mientras siga activa. Al salir se recupera edición directa con historial, sin borrar la versión institucional ni atribuirle certificación.

Estados de solicitudes: Pendiente, Aprobada, Rechazada y Cancelada. Solo Pendiente se cancela. Administrador/técnico con ámbito revisa y aplica sobre la versión comprobada; el veterinario no obtiene ese poder por su perfil. Una resolución no se borra ni se reabre: una reversión se compensa con otra corrección autorizada.

Una cría real que fallece conserva nacimiento y muerte. Una ficha ya guardada por error se anula o consolida por resolución, conservando rastro y vínculos. No existe eliminación general de fichas de animales.

### Conectividad y duplicados

La reserva de una madre en línea vence a los 30 segundos desde el último latido y se renueva cada 10 segundos mientras se captura. Salir intenta liberarla de inmediato. Tras reiniciar se ofrece continuar o descartar el borrador sin abrirlo automáticamente ni mantener una reserva vencida.

Offline solo hay protección local: dos teléfonos sin red no pueden comprobar sus reservas entre sí. Se conserva el primer parto recibido y un segundo posible duplicado queda en revisión sin más crías en inventario. Revisan asociación en afiliados y dueños en independientes.

El móvil conserva capturas y ofrece sincronización/reintento con estados y acuses. La PWA solo consulta información descargada elegida por el usuario. Permisos, invitaciones, solicitudes, resoluciones, publicación y movimientos definitivos requieren red. La regla general de “último envío gana” se sustituye por versiones y conflicto visible cuando corresponde.

Al conocer un retiro de acceso se oculta la copia. Las capturas anteriores válidas se reciben por un mecanismo restringido sin devolver información del rancho; después del acuse durable se eliminan las copias locales. Las posteriores se rechazan y las inciertas van a revisión. No se promete borrado remoto inmediato en un teléfono desconectado.

Si falla una foto, la ficha queda Pendiente de evidencia con alerta; se completa la misma, sin repetir el alta. Si de diez registros hay ocho acuses, solo se reintentan dos. Cola y descargas están separadas por cuenta y protegidas.

### Sanidad, alimentación y destete

Sanidad exige fecha, producto, cantidad/unidad de dosis, vía, motivo y responsables según el SRS. Próxima aplicación es opcional cuando no corresponde. Los lotes conservan miembros realmente incluidos y exclusiones.

El veterinario agrega productos que puede usar en los ranchos a los que tenga acceso, sin compartir sus tratamientos privados. La valoración profesional no se concede al trabajador. Dueño, veterinario y trabajador con permiso específico pueden aislar/reintegrar con fecha, motivo y responsable obligatorios, sin foto; ello no concede edición general de cartilla.

El retiro sanitario se registra por veterinario con alertas por destino y tratamiento. El sistema no inventa un periodo ni certifica inocuidad. Registrar un hecho de venta/sacrificio no es una autorización sanitaria.

Nutrición conserva ingredientes, análisis, bases, precios y fórmulas versionadas. Sin datos o perfil profesional suficiente se muestra No evaluable. Los ejemplos aritméticos del SRS son sintéticos y no son raciones validadas para animales. Presupuesto de alimento no equivale a consumo observado.

El destete previsto inicia en 75 días y se configura por rancho. Una notificación no cambia etapas. El destete real puede ser parcial y actualiza solo las crías seleccionadas; la pérdida de todas requiere revisión del ciclo de la madre, sin fingir un cambio fisiológico automático.

### Inventario, finanzas y movimientos

Inventario y resultados usan fechas efectivas, separan provisionales/duplicados y reconcilian cada total con su lista. Etapa, reproducción, lactancia, sanidad y corral son dimensiones diferentes. Edad o medida no validan automáticamente aptitud reproductiva.

Muerte exige fecha y responsable, con causa pendiente admitida y sin foto. Mantiene historia y parentesco. Corrección/anulación: asociación en afiliados; dueño o trabajador corrector habilitado en independientes. Una anulación por error restaura una vez el estado válido y recalcula vistas, con trazabilidad.

Las transferencias requieren confirmación de origen y aceptación de destino; una pendiente no saca al animal ni cambia propiedad. Se conserva identidad global e historia y se asigna folio disponible en destino. El vendedor no ve hechos privados posteriores y el comprador no recibe las finanzas ajenas. Movimiento registrado no sustituye documentación oficial.

Finanzas iniciales usan caja administrativa en MXN, distinguen compromisos de pagos y corrigen periodos con ajustes/versiones. Un saldo no se presenta como utilidad neta. La oferta comercial no procesa dinero, adjudica propiedad por reserva o revela el expediente completo.

El detalle verificable se consulta desde el [mapa del SRS](../requerimientos/REQUERIMIENTOS.md#mapa-del-srs): reglas y fórmulas, contratos y tipos de datos, plantillas XLSX y escenarios de aceptación.

El libro F-11 aporta una proyección de ocho ciclos y registro agregado; no contiene fichas individuales ni sustituye la Sábana todavía ausente. El [cotejo del SRS §9.3](../requerimientos/REGLAS_DE_NEGOCIO.md#revision-excel-f11) distingue sus supuestos de las reglas vigentes: destete a 60 días en el escenario frente al valor inicial configurable de 75 días del producto, partos y destete con denominadores diferentes, y margen alimentario frente a caja. Se conservan esas diferencias de significado y los límites del modelo, sin adoptar automáticamente parámetros o resultados como datos reales.


<a id="arquitectura"></a>

## 4. Arquitectura y organización de la API

### Arquitectura general y stack tecnológico

Dos clientes consumen una API REST centralizada sobre HTTPS. El móvil utiliza Flutter/Dart y SQLite; el portal de asociación utiliza React/TypeScript/Vite y funciona como PWA offline de consulta. La API centraliza autenticación, permisos y reglas de negocio.

API y PostgreSQL comparten una instancia Amazon EC2 Linux en contenedores separados con Docker Compose. La API utiliza Django REST Framework y Gunicorn; PostgreSQL tiene red interna privada, volumen persistente y no se expone públicamente. Amazon S3 permanece separado para imágenes y evidencias. Los clientes no acceden directamente a PostgreSQL.

| Componente | Definición conservada |
|---|---|
| OviMobile | Flutter + Dart; persistencia móvil SQLite |
| OviWeb | React + TypeScript + Vite; portal/PWA |
| OviAPI | Python + Django REST Framework + Gunicorn; API REST única |
| Datos centrales | PostgreSQL en contenedor distinto de API sobre la misma EC2 |
| Alojamiento | OviWeb en Render Static Site para la demo. OviAPI y PostgreSQL en AWS EC2 Linux y Docker Compose |
| Evidencias | Amazon S3 separado, privado y autorizado por la API |
| Acceso | Autenticación centralizada; RBAC y ámbito por rancho/asociación |
| Comunicación | REST sobre HTTPS |
| Control de versiones | GitHub, cuatro repositorios |

### Diagrama de arquitectura y alojamiento

La API compartida concentra las reglas y los permisos, y permite que cada cliente se adapte a su contexto. SQLite conserva las capturas de campo mientras falta señal, a cambio de gestionar acuses, reintentos y conflictos al sincronizar. Una EC2 con Docker Compose simplifica la operación inicial, pero comparte CPU, memoria y disponibilidad entre la API y PostgreSQL. S3 separa las evidencias del almacenamiento transaccional, por lo que la API debe coordinar sus estados y reintentos.


[Componentes de OviApp](../diagramas/01_arquitectura.md#componentes) · [Despliegue de la demo en Render y AWS](../diagramas/01_arquitectura.md#despliegue-demo).

El diagrama describe diseño previsto, no infraestructura desplegada. API y DB comparten recursos y disponibilidad de EC2; no se promete alta disponibilidad automática. El volumen persistente no sustituye respaldo.

### Operación de los componentes

PostgreSQL conserva hechos, relaciones, versiones y referencias de evidencia; S3 conserva objetos; SQLite mantiene descargas y colas móviles. La PWA no incorpora escritura offline. Las políticas de reserva, duplicados, permisos históricos, tiempos y reintentos son requisitos del SRS, no consecuencias automáticas de usar estas tecnologías.

La [ejecución concurrente de la API en EC2](../requerimientos/REQUERIMIENTOS.md#threads-api-ec2) utiliza Gunicorn WSGI con `gthread`. OPS-002 prepara la configuración versionada de procesos/threads en OviAPI y la activa en el despliegue; backend comprueba permisos e integridad concurrentes mediante API-004 y sus tareas de dominio. OPS-006/OPS-010 miden recursos y capacidad. El perfil inicial y criterios se mantienen en el SRS; no representan una configuración desplegada. Los threads son de atención HTTP, no un sistema de trabajos durables en segundo plano.

Para la demo se eligió Render Static Site para OviWeb y Oregon para AWS. Quedan por registrar tamaño de instancia, versiones, URLs HTTPS y enrutamiento del portal hacia OviAPI. Capacidad, continuidad, privacidad y respaldo se evalúan conforme al SRS. El gasto AWS requiere autorización.

### Estructura conceptual de la API

La organización por módulos expresa responsabilidades del dominio. Es una estructura de referencia, no un inventario de código ya implementado.

```text
OviAPI/
├── config/
├── apps/
│   ├── accounts/
│   ├── associations/
│   ├── ranches/
│   ├── animals/
│   ├── reproduction/
│   ├── health/
│   ├── nutrition/
│   ├── finances/
│   ├── reports/
│   ├── synchronization/
│   ├── auditing/
│   └── storage/
└── manage.py
```

Usuarios, asociaciones, ranchos, animales, reproducción, sanidad, nutrición, finanzas, reportes, sincronización, auditoría y acceso al almacenamiento pertenecen a la misma API. La separación modular no implica nuevos servicios o bases de datos.

### Contratos API comunes — DOC-002

El [SRS §1.5](../arquitectura/CONTRATOS_API.md#contratos-api) concentra el contrato normativo compartido por backend, móvil y portal. ADR-001 v1.0 está aprobado y su ajuste v1.1 incorpora la obligatoriedad de `error.details` al cerrar ADR-002. El envoltorio conserva `success`, `data` en éxito o `error` en fallo, y `meta.request_id` coincidente con `X-Request-ID`. Se conservan HTTP y las excepciones documentadas; la normalización se centralizará en DRF.

ADR-002 v1.0 queda definido para implementación: detalles como lista siempre presente, `[]` sin incidencias, `field: null` para errores generales y rutas con puntos e índices desde cero para campos anidados. Los códigos son estables y están en inglés; los mensajes están en español. El catálogo inicial distingue validación, autenticación, permisos, recurso no visible, conflictos y fallos técnicos. Los clientes toleran códigos desconocidos, conservan capturas ante conflictos y no reintentan escrituras a ciegas. La consulta fuera de ámbito utiliza el mismo 404 genérico que un recurso inexistente.

El diseño prioriza reglas compartidas y ejemplos que el equipo pueda implementar gradualmente: transformación central en backend, lectura común en cada cliente y comprobación de casos representativos. No acredita software implementado ni pruebas ejecutadas. ADR-003 define la paginación; la autenticación y los permisos se definen en ADR-004; los acuses e idempotencia se definen en ADR-005.

ADR-003 v1.0 define listados por páginas numeradas: 25 registros por defecto y máximo 100, filtros explícitos combinados y orden estable con desempate por identidad. `data` contiene la página y `meta.pagination` informa página, tamaño, total y navegación. Se aplican permisos antes de contar; las páginas no sustituyen sincronización ni una descarga completa. El SRS incluye un ejemplo con tres animales, reglas para clientes y verificaciones graduales para el equipo.

ADR-004 v1.0 define autenticación con usuarios de Django, JWT mediante Simple JWT y segundo factor TOTP mediante django-otp. Mantiene acceso de 15 minutos, renovación rotatoria revocable con máximo absoluto de 30 días y sesión por dispositivo comprobada en servidor. El móvil protege la renovación en almacenamiento seguro; web usa cookie protegida, CSRF y API bajo el mismo origen. Los permisos se calculan por vínculo y acción en cada solicitud, sin roles globales que abran todos los ranchos. El SRS detalla flujos, bloqueos, protección de pendientes y etapas de aprendizaje; el contrato específico de autorización y entrega offline se define en ADR-005. No se afirman bibliotecas instaladas, servicios de correo/SMS contratados ni pruebas realizadas.

Para el prototipo académico, OTP/SMS y TOTP/MFA quedan pendientes de una etapa posterior. Se utilizan cuentas y teléfonos ficticios preparados para la demostración, sin afirmar verificación de personas reales ni habilitar un bypass de producción. La versión real conserva los controles de identidad y segundo factor del SRS.

ADR-005 v1.0 define cola local persistente, una operación por envío, identificador estable de operación y acuse durable. El servidor guarda cambio y resultado juntos; reintentar no duplica registros. Las actualizaciones comprueban versiones y los conflictos requieren revisión. La autorización offline conserva los 7 días, tiempo contrastable y entrega restringida tras revocación; archivos y descargas se desarrollan en ADR-006 y ADR-007. Incluye una secuencia de aprendizaje con respuesta perdida, doble envío y conflicto, sin afirmar pruebas ejecutadas.

ADR-006 v1.0 define cargas individuales mediante la API, archivos privados en S3, reintentos por identidad y descargas temporales de máximo 5 minutos. Mantiene imágenes de 5 MB y admite PDF de evidencia de hasta 10 MB con validación específica; la sustitución conserva versiones.

ADR-007 v1.0 define paquetes de consulta offline con selección y corte consistente, manifiesto, partes verificables y reemplazo local solo al completar la descarga. Las capturas pendientes permanecen separadas. La autorización de 7 días y los permisos actuales limitan el acceso; la PWA conserva consulta sin escritura offline.

ADR-008 v1.0 fija rutas `/api/v1/`, nombres `snake_case`, UUID v4, fechas con semántica explícita, unidades, actualización parcial y un contrato OpenAPI común. ADR-001 a ADR-008 completan la primera base de contratos; los endpoints por módulo se especifican en SRS §1.6 y faltan sus esquemas de implementación, código y pruebas. Se conservan los valores y reglas del SRS frente a las diferencias del Excel F-11.

### Endpoints por módulo — DOC-002

El [SRS §1.6](../arquitectura/CONTRATOS_API.md#endpoints-api) especifica métodos, rutas, permisos, entradas, respuestas, errores y cobertura de requisitos por módulo. Se definen tipos comunes y escrituras con identidad de operación y control de versiones; las acciones protegidas tienen rutas explícitas. Las invitaciones siguen siendo exclusivamente internas, QR permanece excluido y OTP/SMS/TOTP siguen como Posterior al prototipo. La primera integración sugerida reúne login, ranchos, animal y peso, antes de partos y sincronización. Es diseño documental, no una API disponible ni un plazo de entrega de todos los módulos.

El [diccionario de datos de SRS §1.6.2](../arquitectura/CONTRATOS_API.md#diccionario-api) concreta tipos, nulabilidad, límites técnicos, catálogos y estructuras anidadas de entrada y salida. Distingue datos desconocidos de cero, permisos de datos y campos calculados de solo lectura. La obligatoriedad se consulta con el tipo y el endpoint correspondiente; no se crea una definición paralela para cada cliente.

Los [ejemplos de flujos de SRS §1.6.14](../arquitectura/CONTRATOS_API.md#ejemplos-api) cubren parto con evidencia pendiente, corrección institucional, transferencia, importación por unidades y recuperación de acuses offline. El [cierre documental de DOC-002](../arquitectura/CONTRATOS_API.md#cierre-doc-002) distingue la base de diseño ya integrada de los esquemas de implementación y pruebas todavía pendientes; no acredita una API disponible.

### Modelo de datos — DOC-003

El [SRS §1.7](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003) identifica las entidades lógicas y sus campos, reutilizando los tipos de DOC-002. Animal conserva identidad global; EstanciaAnimal y FolioEstancia conservan pertenencia y folios. Partos, mediciones, movimientos y pagos son hechos separados de sus totales/vistas. Se distinguen almacenamiento interno y datos públicos de API. Las relaciones, cardinalidades y restricciones se concretan en el mismo modelo lógico, que constituye una especificación de diseño y no tablas o código implementados.

Las [relaciones de DOC-003](../arquitectura/MODELO_DE_DATOS.md#relaciones-doc003) incluyen un mapa sencillo y distinguen historia de vigencia: un animal conserva sus estancias, un parto sus crías y un asiento sus pagos. Las [restricciones](../arquitectura/MODELO_DE_DATOS.md#restricciones-doc003) separan validación de entrada, referencias/unicidad en base de datos y reglas que exigen transacción, con casos de concurrencia y aislamiento. Son diseño previsto; no restricciones ya implementadas.

Los [estados y transiciones](../arquitectura/MODELO_DE_DATOS.md#estados-doc003) separan recepción, calidad, inventario, reproducción y trámites. Una captura confirmada puede seguir con datos provisionales o evidencia pendiente. Las [versiones](../arquitectura/MODELO_DE_DATOS.md#versiones-doc003) conservan identidad y cambios anteriores; la [auditoría](../arquitectura/MODELO_DE_DATOS.md#auditoria-doc003) registra actor humano o regla de sistema, ámbito, versiones, motivo y tiempos. La [conservación](../arquitectura/MODELO_DE_DATOS.md#conservacion-doc003) mantiene las políticas del SRS para historia, documentos, copias y datos personales, con acceso por campo y sin borrado en cascada del expediente.

DOC-003 v1.0 integra la [correspondencia con aceptación del SRS](../arquitectura/MODELO_DE_DATOS.md#aceptacion-doc003): folios por rancho, parto atómico/idempotente, cálculos y cortes, genealogía y auditoría. Distingue periodo de origen de un compromiso y periodo de su pago para conservar correctamente caja e informes cerrados. La cobertura es documental; la implementación y los ensayos reales se comprobarán conforme a los escenarios y RNF del SRS.

<a id="patrones-evaluacion"></a>

### Patrones de diseño para la revisión técnica

| Patrón | Ejemplo en OviMobile | Justificación y límite |
|---|---|---|
| Repository | `lib/storage/draft_repository.dart`, clase `DraftRepository` | Encapsula la persistencia y consulta de borradores por rancho. Las pantallas pueden pedir un borrador sin construir SQL |
| Observer | `lib/session/session_controller.dart`, clases `SessionController` y `SessionScope` | Los widgets suscritos se actualizan cuando cambia la sesión o el rancho activo. La notificación de UI es independiente de la autorización central que aplica OviAPI |

Estos ejemplos sirven para mostrar en código encapsulamiento, composición y delegación. Véanse las vistas UML de [sesión y cambio de rancho](../diagramas/05_clases.md#poo-movil) y [almacenamiento móvil por cuenta](../diagramas/05_clases.md#poo-almacenamiento).

## 5. Estado de definición y condiciones de producción

El SRS integra las definiciones correspondientes a P-01 a P-25. La [matriz de cierre](../requerimientos/ACEPTACION.md#cierre) distingue funciones definidas, exclusiones y evidencias externas; no mantiene esas preguntas como decisiones de producto vacías.

| Condición | Evidencia que falta obtener en la ejecución real |
|---|---|
| G-01 Producto y operación | Aprobación de versión, responsables reales, calendario viable y presupuesto autorizado |
| G-02 Profesional | Perfiles nutricionales, protocolos y criterios clínicos aprobados por MVZ/asesor competente |
| G-03 Privacidad | Entidad operadora, responsables, avisos, finalidades, compartición y conservación revisadas |
| G-04 Pruebas | Implementación y resultados de usuarios, seguridad, carga, restauración y aceptación |

La [preparación de privacidad DOC-007](../requerimientos/REGLAS_DE_NEGOCIO.md#privacidad-doc007) está cerrada documentalmente con inventario, [borradores de avisos](../requerimientos/REGLAS_DE_NEGOCIO.md#avisos-doc007), plazos y procedimiento de derechos/restauración. F-12 identifica a SADER Jalisco, AGLOT y la asociación Pelifolk como participantes del levantamiento. La entidad operadora, las funciones legales de las organizaciones, los domicilios, canales y la revisión jurídica quedan por definir en [G-03](../requerimientos/ACEPTACION.md#coordinacion-doc007). Los convenios y la aprobación de los avisos siguen pendientes.

La [coordinación DOC-008](../requerimientos/ACEPTACION.md#operacion-doc008) incorpora AWS para la demo. Ivan prepara el entorno y Juan Marco conserva la suplencia. Quedan pendientes los recursos y el costo de la demo, la publicación HTTPS, la prueba desde un dispositivo del jurado y la evidencia de continuidad. La [propuesta económica de ensayo continuo](../requerimientos/ACEPTACION.md#propuesta-operacion-doc008) corresponde a una etapa posterior.

El SRS contiene 21 identificadores RF, con RF-12 excluido de esta versión, 10 RNF y 30 escenarios A-01 a A-30. Especificar un objetivo no acredita haberlo alcanzado. Los responsables, firmas o resultados se incorporan cuando exista evidencia; no se simulan.

## 6. Lectura y mantenimiento de los documentos

La guía conserva contexto y arquitectura. El SRS distribuye sus definiciones entre [requisitos](../requerimientos/REQUERIMIENTOS.md), [reglas de negocio](../requerimientos/REGLAS_DE_NEGOCIO.md), [aceptación](../requerimientos/ACEPTACION.md), [contratos API](../arquitectura/CONTRATOS_API.md) y [modelo de datos](../arquitectura/MODELO_DE_DATOS.md). Se actualiza primero el documento responsable del tema y después sus referencias, trazabilidad y resumen en la guía. Las fuentes de la sección 7 conservan el origen documental.

Se mantienen los números de sección originales del SRS para conservar las referencias existentes. Su ubicación se consulta en el [mapa del SRS](../requerimientos/REQUERIMIENTOS.md#mapa-del-srs); la división en archivos no crea versiones paralelas ni cambia el alcance.

No se renumeran RF-01 a RF-20 o RNF-01 a RNF-04. Los adicionales mantienen su origen, y un requisito excluido conserva identificador sin convertirse en una obligación de implementar. Se distingue definición, aprobación formal, implementación y comprobación.

Cambios posteriores registran versión, impacto y aprobación responsable en los documentos correspondientes. Las evidencias se vinculan a su requisito y versión. Los ejemplos son ficticios o anonimizados; no contienen credenciales o datos reales de productores.

## 7. Fuentes documentales del proyecto

| Fuente | Documento disponible y contenido |
|---|---|
| F-02 | [AgroTech Resumen.pdf](../fuentes/AgroTech%20Resumen.pdf): levantamiento documental original |
| F-06 | [Resumen Reunion.pdf](../fuentes/Resumen%20Reunion.pdf): reunión de levantamiento del 10 de noviembre de 2026 |
| F-10 | [Definición de producto de OviApp, corte 2026-11-15](../fuentes/DEFINICION_PRODUCTO_2026-11-15.md): definición de alcance, reglas, objetivos y ejemplos integrada en el SRS |
| F-11 | [Proyeccion_Produccion_Ovinos.xlsx](../fuentes/Proyeccion_Produccion_Ovinos.xlsx): escenario determinista de ocho ciclos, alimentación, reemplazos y comparación agregada; valores orientativos y fila de ejemplo. Cotejo de diferencias en SRS §9.3 |
| F-12 | [Generalidades de la aplicación de gestión ovina](../fuentes/Generalidades_app_gestion_ovina_completado.docx). Organizaciones participantes, condiciones de campo y [propuestas pendientes de validación](../requerimientos/REQUERIMIENTOS.md#propuestas-f12). |
| F-13 | [AgroTech Challenge 2027 — Criterios de evaluación final](../fuentes/AgroTech_Challenge_2027_Criterios_de_Evaluacion_Final.docx). Calendario, evidencia técnica y rúbrica ante las asociaciones. |
| F-14 | [Apuntes de evaluación de Zaira](../fuentes/Guia%20Evaluacion%20Zaira.jpeg). Preparación por asignatura y preguntas individuales. |

F-02, F-06 y F-12 documentan el levantamiento. F-10 documenta la definición posterior de producto. Ninguna fuente constituye por sí sola una aprobación formal, validación clínica, certificación o evidencia de software funcionando.

Las fuentes externas de ingeniería, privacidad y dominio se documentan en las referencias del SRS y de F-10; no se confunden con documentos de levantamiento de la asociación.

## 8. Rutas de consulta por tema

| Necesidad | Especificación |
|---|---|
| Alcance y exclusiones | [SRS §1](../requerimientos/REQUERIMIENTOS.md#alcance) |
| Contratos API comunes y estado de ADR-001 a ADR-008 | [SRS §1.5 — DOC-002](../arquitectura/CONTRATOS_API.md#contratos-api) |
| Endpoints, datos y permisos por módulo | [SRS §1.6](../arquitectura/CONTRATOS_API.md#endpoints-api) |
| Tipos, campos obligatorios, null y estructuras de datos | [SRS §1.6.2](../arquitectura/CONTRATOS_API.md#diccionario-api) |
| Entidades lógicas y campos del modelo de datos | [SRS §1.7 — DOC-003](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003) |
| Relaciones y cardinalidades | [DOC-003 §1.7.9](../arquitectura/MODELO_DE_DATOS.md#relaciones-doc003) |
| Restricciones de integridad por capa | [DOC-003 §1.7.11](../arquitectura/MODELO_DE_DATOS.md#restricciones-doc003) |
| Estados y acciones permitidas | [DOC-003 §1.7.15](../arquitectura/MODELO_DE_DATOS.md#estados-doc003) |
| Versiones, historial y conservación | [DOC-003 §1.7.17](../arquitectura/MODELO_DE_DATOS.md#versiones-doc003) |
| Cuentas, roles, afiliación y permisos | [SRS §2](../requerimientos/REGLAS_DE_NEGOCIO.md#permisos) |
| Partos, correcciones y corte | [SRS §3](../requerimientos/REGLAS_DE_NEGOCIO.md#nacimientos) |
| Descargas, tiempos y sincronización | [SRS §4](../requerimientos/REGLAS_DE_NEGOCIO.md#offline) |
| Identificación, genealogía y etapas | [SRS §5](../requerimientos/REGLAS_DE_NEGOCIO.md#datos) |
| Sanidad, nutrición y destete | [SRS §6](../requerimientos/REGLAS_DE_NEGOCIO.md#sanidad) |
| Conservación, mortalidad y movimientos | [SRS §7](../requerimientos/REGLAS_DE_NEGOCIO.md#movimientos) |
| Indicadores y finanzas | [SRS §8](../requerimientos/REGLAS_DE_NEGOCIO.md#economia) |
| XLSX y portabilidad | [SRS §9](../requerimientos/REGLAS_DE_NEGOCIO.md#excel) |
| RNF, soporte y recuperación | [SRS §10](../requerimientos/REQUERIMIENTOS.md#calidad) |
| Aceptación y trazabilidad RF/RNF | [SRS §11](../requerimientos/ACEPTACION.md#aceptacion) |
| Datos sintéticos, ámbitos y escenarios compartidos | [DOC-004 §11.4](../requerimientos/ACEPTACION.md#datos-prueba-doc004); preparación documental, sin pruebas de aplicación acreditadas |
| Plantilla XLSX v1 y libros de prueba | [DOC-005 §9.4](../requerimientos/REGLAS_DE_NEGOCIO.md#plantilla-doc005); archivos propios y resultados esperados, con integración pendiente |
| Operador, suplencia, presupuesto y calendario | [DOC-008 §13.3](../requerimientos/ACEPTACION.md#operacion-doc008). AWS para la demo, Ivan prepara y prueba, ejecución y autorizaciones de gasto pendientes |
| Evaluación académica, evidencias y criterios | [DOC-008 §13.3.5](../requerimientos/ACEPTACION.md#evaluacion-academica) |
| Oferta comercial | [SRS §12](../requerimientos/REGLAS_DE_NEGOCIO.md#comercial) |
| Cierre y condiciones de liberación | [SRS §13](../requerimientos/ACEPTACION.md#cierre) |
