# Especificación de requisitos de software de OviApp

**Documento:** SRS de OviApp.

**Versión:** 1.0 · **Fecha:** 15 de noviembre de 2026.

**Actualización de contratos API:** 17 de noviembre de 2026; DOC-002 / ADR-001 v1.0 aprobado, actualizado a v1.1 por ADR-002; ADR-002 a ADR-008 v1.0 definidos por delegación de decisiones de diseño. Este cierre técnico no equivale a la aprobación integral del SRS ni a evidencia de implementación.

**Estado documental:** completo para revisión y aprobación.

**Estado de validación:** sin acta de aprobación ni resultados de pruebas de software adjuntos.

**Responsable de producto:** Ivan Ramos de la Torre.

Este SRS define el comportamiento verificable de OviApp para productores, trabajadores, veterinarios y asociaciones. Es la referencia normativa de requisitos funcionales, reglas, datos, interfaces, objetivos de calidad y aceptación. La [guía del proyecto](../proyecto/GUIA_OVIAPP.md) resume el contexto y la arquitectura; las fuentes del levantamiento y de definición se conservan en [fuentes](../fuentes/).

La definición completa de producto F-10 queda integrada en este SRS, distribuido entre los documentos del mapa de lectura. Se mantienen RF-01 a RF-20 y RNF-01 a RNF-04 originales; RF-21 y RNF-05 a RNF-10 conservan su condición de adicionales respecto del levantamiento. RF-12 se conserva como función excluida de esta versión. Completar el SRS no equivale a aprobar clínicamente parámetros, demostrar capacidad o liberar software.

Los requisitos expresan obligaciones; sus escenarios y ejemplos son criterios de comprobación, no evidencia de ejecución. Las únicas evidencias externas necesarias para autorizar uso real se identifican como G-01 a G-04 en la sección 13. No se requiere volver a responder un cuestionario funcional para redactar esta versión.

Los cinco documentos temáticos forman un único SRS. Se conservan los números de sección y los identificadores para mantener la trazabilidad; las referencias numéricas se localizan en el [mapa del SRS](#mapa-del-srs). Cada definición se mantiene en el documento que le corresponde.

## Lectura y términos

| Término | Significado en este SRS |
|---|---|
| Ámbito | Rancho, asociación o expediente concreto en el que una persona puede actuar |
| Dueño | Perfil administrativo de propietario/custodio declarado; no acredita por sí mismo título legal |
| Perfil y permiso | Máximo de facultades permitidas y concesión individual vigente para una operación |
| Parto y cría | Evento de nacimiento y ficha individual vinculada; una confirmación no debe guardar medio conjunto |
| Borrador | Captura aún no confirmada; no es un animal admitido al inventario |
| Provisional | Hecho guardado con faltantes o evidencia pendiente, visible como tal |
| Tiempo contrastable | Marca de captura relacionada con una referencia de servidor y su incertidumbre; no solo reloj editable |
| Idempotencia | Repetir una misma operación devuelve su resultado sin crear duplicados |
| Acuse | Confirmación durable de recepción o resultado identificable de una operación |
| RPO | Máxima pérdida temporal central que debe tolerar la recuperación desde respaldo |
| RTO | Tiempo máximo objetivo para recuperar el servicio tras un incidente |
| Validación y aprobación | Comprobación especializada y aceptación formal; ninguna se presume por existir un documento |

Rutas de lectura: [alcance](#alcance), [requisitos funcionales](#requisitos-funcionales), [roles y permisos](REGLAS_DE_NEGOCIO.md#permisos), [3. Nacimientos, solicitudes y cierre mensual](REGLAS_DE_NEGOCIO.md#nacimientos), [4. Operación sin conexión y sincronización](REGLAS_DE_NEGOCIO.md#offline), [5. Ficha, genealogía y estados del animal](REGLAS_DE_NEGOCIO.md#datos), [sanidad y nutrición](REGLAS_DE_NEGOCIO.md#sanidad), [movimientos y conservación](REGLAS_DE_NEGOCIO.md#movimientos), [privacidad DOC-007](REGLAS_DE_NEGOCIO.md#privacidad-doc007), [indicadores y finanzas](REGLAS_DE_NEGOCIO.md#economia), [Excel](REGLAS_DE_NEGOCIO.md#excel), [RNF y operación](#calidad), [aceptación](ACEPTACION.md#aceptacion) y [trazabilidad/cierre](ACEPTACION.md#cierre).


<a id="mapa-del-srs"></a>

## Mapa del SRS

| Secciones conservadas | Documento y contenido |
|---|---|
| 1.1–1.4; 10; 14 | [Alcance, RF, RNF, operación y referencias](#alcance) |
| 1.5–1.6 | [ADR, endpoints, diccionario y ejemplos](../arquitectura/CONTRATOS_API.md#contratos-api) |
| 1.7 | [Entidades, relaciones, restricciones, estados y auditoría](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003) |
| 2–9; 12; anexo A | [Reglas del dominio, Excel y límites comerciales](REGLAS_DE_NEGOCIO.md#permisos) |
| 11; 13 | [Escenarios A-01 a A-30, trazabilidad y condiciones G-01 a G-04](ACEPTACION.md#aceptacion) |

### Acceso por tema

Los siguientes enlaces conservan los destinos de consulta del SRS y conducen al documento responsable.

<a id="contratos-api"></a>

[1.5 DOC-002 — Contratos API comunes](../arquitectura/CONTRATOS_API.md#contratos-api).

<a id="endpoints-api"></a>

[1.6 DOC-002 — Especificación de endpoints v1](../arquitectura/CONTRATOS_API.md#endpoints-api).

<a id="diccionario-api"></a>

[1.6.2.A Reglas del diccionario](../arquitectura/CONTRATOS_API.md#diccionario-api).

<a id="ejemplos-api"></a>

[1.6.14.A Cómo usar los ejemplos de flujos](../arquitectura/CONTRATOS_API.md#ejemplos-api).

<a id="cierre-doc-002"></a>

[1.6.16 Cierre documental de DOC-002](../arquitectura/CONTRATOS_API.md#cierre-doc-002).

<a id="modelo-datos-doc003"></a>

[1.7 DOC-003 — Modelo lógico de datos](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003).

<a id="relaciones-doc003"></a>

[1.7.9 Relaciones y cardinalidades](../arquitectura/MODELO_DE_DATOS.md#relaciones-doc003).

<a id="restricciones-doc003"></a>

[1.7.11 Niveles de protección](../arquitectura/MODELO_DE_DATOS.md#restricciones-doc003).

<a id="estados-doc003"></a>

[1.7.15 Dimensiones de estado y significado](../arquitectura/MODELO_DE_DATOS.md#estados-doc003).

<a id="versiones-doc003"></a>

[1.7.17 Identidad, versiones y correcciones](../arquitectura/MODELO_DE_DATOS.md#versiones-doc003).

<a id="auditoria-doc003"></a>

[1.7.18 Auditoría, autoría y consulta histórica](../arquitectura/MODELO_DE_DATOS.md#auditoria-doc003).

<a id="conservacion-doc003"></a>

[1.7.19 Conservación, archivo y copias](../arquitectura/MODELO_DE_DATOS.md#conservacion-doc003).

<a id="aceptacion-doc003"></a>

[1.7.20 Correspondencia con aceptación del SRS](../arquitectura/MODELO_DE_DATOS.md#aceptacion-doc003).

<a id="permisos"></a>

[2. Cuentas, roles, afiliación y permisos](REGLAS_DE_NEGOCIO.md#permisos).

<a id="nacimientos"></a>

[3. Nacimientos, solicitudes y cierre mensual](REGLAS_DE_NEGOCIO.md#nacimientos).

<a id="offline"></a>

[4. Operación sin conexión y sincronización](REGLAS_DE_NEGOCIO.md#offline).

<a id="datos"></a>

[5. Ficha, genealogía y estados del animal](REGLAS_DE_NEGOCIO.md#datos).

<a id="sanidad"></a>

[6. Sanidad, alimentación y destete](REGLAS_DE_NEGOCIO.md#sanidad).

<a id="movimientos"></a>

[7. Conservación, bajas, ventas y transferencias](REGLAS_DE_NEGOCIO.md#movimientos).

<a id="economia"></a>

[8. Indicadores y finanzas](REGLAS_DE_NEGOCIO.md#economia).

<a id="excel"></a>

[9. Excel y portabilidad](REGLAS_DE_NEGOCIO.md#excel).

<a id="revision-excel-f11"></a>

[9.3 Revisión de F-11 — Proyección de producción ovina](REGLAS_DE_NEGOCIO.md#revision-excel-f11).

<a id="aceptacion"></a>

[11. Aceptación y aprobación](ACEPTACION.md#aceptacion).

<a id="comercial"></a>

[12. Publicación comercial y límites](REGLAS_DE_NEGOCIO.md#comercial).

<a id="cierre"></a>

[13. Cierre de definiciones y evidencias externas](ACEPTACION.md#cierre).

<a id="alcance"></a>

## 1. Alcance y entrega

### 1.1 Finalidad y fechas

OviApp permite administrar inventario, reproducción, genealogía, sanidad, alimentación, ingresos, gastos, movimientos e información de asociaciones. Cada persona utiliza una cuenta y cambia entre los ámbitos autorizados sin memorizar identificadores largos.

La [evaluación académica](ACEPTACION.md#evaluacion-academica) fija tres hitos: revisión de avances con profesores de Bases de Datos el **27 de noviembre de 2026**, presentación del prototipo ante representantes de las asociaciones el **3 de diciembre de 2026 a la 1:00 p. m.** y entrega del video técnico a más tardar el **7 de diciembre de 2026**. La revisión de noviembre exige evidencia de contribución individual en Git. En diciembre, el equipo dispone de cinco minutos para presentar y demostrar el prototipo, y debe proporcionar un QR o una URL accesible desde los dispositivos del jurado.

El plan de [DOC-008](ACEPTACION.md#operacion-doc008) usa **OviWeb en Render y OviAPI con PostgreSQL en AWS**, con datos ficticios. Ivan prepara y prueba el entorno. Quedan por definir la URL pública, los recursos AWS y su costo, y por comprobar el acceso desde otro dispositivo. Consultar el [despliegue](../diagramas/01_arquitectura.md#despliegue-demo) y los [casos de uso](../diagramas/03_casos_de_uso.md).

**Límite del prototipo académico — actualización del 17 de noviembre de 2026.** La verificación de teléfono mediante OTP/SMS y el segundo factor TOTP quedan pendientes para una etapa posterior al prototipo. La demostración utiliza cuentas y teléfonos ficticios preparados por el equipo, sin envíos reales, enrolamiento MFA ni afirmación de identidad verificada. No se incorpora un código maestro, OTP fijo o mecanismo de omisión utilizable en producción. Las invitaciones internas pueden demostrarse con esas cuentas de prueba, sin habilitar aceptación real por un teléfono no verificado. Se conservan como requisitos de la versión real la verificación de identidad, MFA, recuperación y demás controles de 2.5; esta excepción académica no autoriza uso con datos reales ni operación institucional.

### 1.2 Funciones comprometidas del producto

P0 significa imprescindible para integridad, acceso o continuidad. P1 significa función incluida de administración. Ambas prioridades deben aceptarse para liberar la versión completa; no significan que P1 esté fuera. Se conservan RF-01 a RF-20 originales y RF-21 adicional.

| ID | Función y límite verificable | Decisión | Cliente | Prioridad |
|---|---|---|---|---|
| RF-01 | Registro, acceso, recuperación, sesiones y desbloqueo offline | Incluida | Ambos | P0 |
| RF-02 | Crear ranchos independientes, consultar y solicitar afiliación | Incluida | Ambos | P0 |
| RF-03 | Consulta institucional de afiliados y expedientes compartidos por ámbito | Incluida | Web | P0 |
| RF-04 | Invitación por teléfono, aceptación, permisos y revocación | Incluida | Ambos, en línea | P0 |
| RF-05 | Ficha, identificadores, altas, etapas, correcciones y movimientos | Incluida | Móvil captura; Web consulta y revisión autorizada | P0 |
| RF-06 | Parto, fichas de crías, evidencia y provisionalidad | Incluida | Móvil | P0 |
| RF-07 | Solicitud de corrección de nacimiento o alta extemporánea | Incluida | Móvil, en línea | P0 |
| RF-08 | Pesos, destete, sanidad, lotes, aislamiento y corral actual | Incluida | Móvil; Web validación autorizada | P0 |
| RF-09 | Ingredientes, fórmulas versionadas, asignación y comparación de sustituciones | Incluida | Ambos según permisos | P1 |
| RF-10 | Indicadores definidos en 8.1, con datos y fórmulas visibles | Incluida | Ambos | P1 |
| RF-11 | Duración de referencia de destete, avisos y confirmación parcial/total | Incluida | Ambos configuración; Móvil captura | P1 |
| RF-12 | Acceso mediante QR | Fuera de esta versión | No aplica | Evolución |
| RF-13 | Importación validada y exportación XLSX propias de OviApp | Incluida | Ambos; importación Web | P1 |
| RF-14 | Captura móvil offline, PWA de consulta y sincronización | Incluida | Ambos | P0 |
| RF-15 | Edad, pesos por hito, progenitores y evaluación reproductiva | Incluida | Móvil; Web consulta autorizada | P1 |
| RF-16 | Inventario, filtros y conteos reconciliables por rancho | Incluida | Ambos | P0 |
| RF-17 | Muerte, corrección, anulación y conservación histórica | Incluida | Móvil captura; Web resolución | P0 |
| RF-18 | Ingresos, gastos, presupuestos y saldo administrativo | Incluida | Ambos | P1 |
| RF-19 | Resolución institucional de solicitudes con auditoría | Incluida | Web, en línea | P0 |
| RF-20 | Padres, abuelos y bisabuelos, incluidos externos y desconocidos | Incluida | Ambos | P1 |
| RF-21 | Publicación de oferta de animales y cierre de oferta al vender | Incluida, adicional | Ambos, en línea | P1 |

También se incluyen bajas por sacrificio y extravío, transferencias entre ranchos y ventas a compradores externos, bajo la sección 7. No se incluyen pagos electrónicos, subastas, facturación fiscal, receta electrónica con validez oficial, expedición de certificados gubernamentales, integración directa con SINIIGA ni transferencia completa de propiedad de un rancho. La publicación no crea un sistema de cobro ni una compraventa jurídicamente certificada.

La compatibilidad exacta con hojas históricas no recibidas no se promete: la primera versión utiliza una plantilla propia explícita. La información veterinaria externa se integra mediante perfiles y referencias verificables, no mediante valores inventados.

<a id="propuestas-f12"></a>

#### 1.2.1 Propuestas de F-12 pendientes de validación

F-12 recoge áreas de interés del levantamiento. Su incorporación al alcance requiere acordar la necesidad y la prioridad con los productores y obtener la validación profesional o institucional donde corresponda.

| Propuesta | Decisión pendiente | Referencia vigente y seguimiento |
|---|---|---|
| Consumo real y conversión alimenticia | Precisar la unidad y la base de medición, si se registra por animal, lote o corral y si un lote de engorda necesita identidad e historial al cambiar de corral. Validar cómo se relacionan consumo y ganancia de peso en el mismo periodo y conjunto. | RF-08, RF-09 y RF-10. [Issue #43](https://github.com/OviApp-UAG/OviDocs/issues/43) |
| Reportes regionales | Acordar indicadores agregados de varios ranchos, con qué finalidad los consultaría cada asociación y, en su caso, SADER Jalisco, y cómo se registra y retira la autorización de cada productor. Revisar el alcance de compartición en G-03. | RF-03, RF-10 y RF-16. [Issue #44](https://github.com/OviApp-UAG/OviDocs/issues/44) |
| Datos de venta y sacrificio | Validar tipo de venta (abasto o pie de cría), peso de venta, precio por kg y peso al sacrificio. Acordar si se capturan por animal o lote y en qué casos. | RF-05 y RF-18. [Salidas](REGLAS_DE_NEGOCIO.md#movimientos) y [API-046](https://github.com/OviApp-UAG/OviAPI/issues/60) |
| Duración de un tratamiento | Validar inicio y fin efectivo del tratamiento, cómo se vinculan las aplicaciones y cómo se distingue su finalización del periodo de retiro. | RF-08. [Reglas sanitarias](REGLAS_DE_NEGOCIO.md#sanidad) |
| Raza Pelifolk | Revisar con el responsable del catálogo y el asesor veterinario su incorporación como opción explícita del catálogo de razas. | RF-05 y RF-20. [Ficha e identificación](REGLAS_DE_NEGOCIO.md#datos) |

### 1.3 Arquitectura que se conserva

Dos clientes consumen una única API REST sobre HTTPS:

| Componente | Definición |
|---|---|
| Aplicación móvil | Flutter + Dart; persistencia local SQLite |
| Portal de asociación | React + TypeScript + Vite; PWA offline de consulta |
| API | Python + Django REST Framework y Gunicorn |
| Base central | PostgreSQL |
| Alojamiento | OviAPI y PostgreSQL en AWS EC2 Linux con Docker Compose. OviWeb como sitio estático en Render para la demo |
| Separación dentro de EC2 | API y PostgreSQL en contenedores diferentes; DB en red privada y volumen persistente, sin exposición pública |
| Imágenes y evidencias | Amazon S3 separado de EC2 |
| Identidad y autorización | Autenticación centralizada; RBAC y permisos por ámbito |
| Versionado del proyecto | GitHub, cuatro repositorios: OviDocs, OviAPI, OviWeb y OviMobile |

No se sustituye EC2 por RDS ni se agrega una segunda API, motor de datos o plataforma de clientes. Respaldo, monitoreo y protección de los servicios elegidos son exigencias de operación, no una modificación de esta arquitectura. Las versiones, tamaño de instancia, región y entrada HTTPS se documentarán al implementar y desplegar; deben satisfacer los RNF de 10.

<a id="threads-api-ec2"></a>

#### 1.3.1 Concurrencia de la API en EC2 — procesos y threads de Gunicorn

**Definición documental:** 19 de noviembre de 2026. La API WSGI desplegada en EC2 deberá atender peticiones mediante Gunicorn con clase de worker **`gthread`** y varios threads por proceso. Es configuración de ejecución del contenedor API; no una opción de EC2 que active threads automáticamente. Se conservan Django/DRF, PostgreSQL en otro contenedor de la misma EC2 y S3 separado. Esta definición no acredita configuración implementada o servidor desplegado.

**Perfil inicial propuesto para ensayo, sujeto a medición:** dos procesos (`workers=2`) y dos threads de atención por proceso (`threads=2`), usando `config.wsgi:application`. Son **cuatro threads de atención en total**, no cuatro vCPU, cuatro usuarios máximos ni garantía de 20 operaciones/s o de los demás RNF. La memoria y CPU de EC2 también deben alcanzar para PostgreSQL, sistema operativo y servicios del entorno. Si no alcanzan, ajustar el perfil y registrar el resultado antes de comprometer capacidad; no aplicar automáticamente una fórmula basada solo en el número de CPU.

Equivalente documental del arranque en Linux, pendiente de incorporar al artefacto de despliegue y ejecutar en ensayo:

```bash
gunicorn config.wsgi:application --bind 0.0.0.0:8000 --worker-class gthread --workers 2 --threads 2
```

`0.0.0.0:8000` corresponde al contenedor en su red de despliegue; no autoriza publicar su puerto o el de PostgreSQL en internet. Mantener entrada HTTPS y proxy/orígenes autorizados. `runserver` y la recarga de desarrollo no sustituyen este arranque en EC2. Gunicorn ofrece los ajustes de [clase, procesos y threads](https://gunicorn.org/reference/settings/#worker-processes) y describe su [modelo de ejecución](https://gunicorn.org/design/); los valores 2×2 son una propuesta propia de OviApp.

| Responsabilidad | Entrega prevista y tarea de referencia |
|---|---|
| Configuración de ejecución | **[OPS-002 · Cloud](https://github.com/OviApp-UAG/OviAPI/issues/9)** incorpora el arranque/configuración de Gunicorn al artefacto versionado de OviAPI y al Compose de despliegue; registra clase, procesos, threads, límites, versiones y comando efectivo. Comprueba que el Compose no lo sustituya por `runserver` o valores incompatibles. No depende de cambios manuales sin registrar en EC2 |
| Código y verificaciones de backend | **[API-004](https://github.com/OviApp-UAG/OviAPI/issues/5)** y las tareas de cada operación comprueban seguridad e integridad concurrentes: permisos por petición, transacciones, unicidad, versiones y reintentos. Usuario/rancho de una petición no se guardan en variables globales mutables compartidas; conexiones/cursores de DB no se comparten manualmente entre threads. Un candado de Python en un proceso no sustituye la integridad central entre procesos |
| Ajuste y seguimiento | **[OPS-006](https://github.com/OviApp-UAG/OviAPI/issues/40)** observa recursos/errores y **[OPS-010](https://github.com/OviApp-UAG/OviAPI/issues/59)** mide carga reproducible y RNF-05/06/07. El perfil efectivo se acepta con evidencia de consumo, latencia, conexiones e integridad; aumentar threads no acredita por sí mismo mejora |

**Conexiones y capacidad.** Django mantiene conexiones de DB por thread; dimensionar el presupuesto de conexiones para los threads que consultan cada base, más administración, migraciones, respaldos y solapamiento de procesos al reiniciar. Con una instancia API, 2×2 representa una previsión de hasta cuatro conexiones de atención por base sin pool, no el total máximo de PostgreSQL. Registrar `CONN_MAX_AGE`, comprobación de conexiones y cualquier límite/pool realmente configurado, sin introducir un pool o servicio nuevo por inferencia. [Conexiones de Django 5.2](https://docs.djangoproject.com/en/5.2/ref/databases/#persistent-connections).

**Uso y comprobación.** Estos threads atienden peticiones; no son trabajos durables en segundo plano. En CPython 3.12 pueden ayudar durante esperas de E/S, pero no multiplican por sí solos la ejecución paralela de código Python intensivo en CPU. No crear un `threading.Thread` por petición para confirmar después una transacción ni responder éxito antes de su acuse durable. [Referencia de Python 3.12](https://docs.python.org/3.12/library/threading.html).

Antes de aceptar OPS-002/OPS-010, comprobar la configuración efectiva de Gunicorn en el contenedor y el reparto procesos/threads; ejecutar peticiones solapadas con usuarios/ranchos A/B y variantes de idempotencia/versiones/parto completo de A-03/A-06/A-24; medir RSS/memoria, CPU, errores, latencias y conexiones junto con PostgreSQL. Ensayar reinicio controlado y reintento sin confirmar a medias ni duplicar hechos. Relacionar resultados con los RNF existentes y registrar configuración, carga, versión, esperado/observado y defectos. Un chequeo de salud o lectura del comando no sustituye estos ensayos. **Pendientes de implementación y ejecución.**

La demo utilizará AWS conforme a [DOC-008](ACEPTACION.md#operacion-doc008). El perfil de concurrencia se comprobará según la capacidad del entorno disponible. Cualquier costo requiere autorización.


<a id="requisitos-funcionales"></a>

### 1.4 Requisitos funcionales detallados

Cada ficha identifica actor, precondición, obligación, alternativas, aceptación y referencia al detalle normativo del mismo SRS. P0 y P1 son prioridades del alcance incluido; no son evidencia de implementación. Los requisitos adicionales conservan esa condición de origen, aun cuando estén incluidos en esta versión.

<a id="rf-01"></a>

#### RF-01. Cuentas, autenticación y recuperación

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Usuario y soporte autorizado.

**Precondición:** Registro o cuenta existente; conexión para primer acceso y recuperación.

**Comportamiento requerido:** El sistema deberá verificar los medios de contacto, autenticar, recuperar la misma identidad y aplicar sesiones/MFA, límites y bloqueo local definidos en 2.1 y 2.5. Deberá conservar sus vínculos al cambiar de teléfono y revocar sesiones anteriores tras una recuperación confirmada.

**Restricciones y alternativas:** No deberá revelar existencia de cuentas, transferir accesos por reciclar un número ni dar acceso sin evidencia suficiente. El uso offline requiere autorización vigente de 7 días.

**Aceptación:** Credenciales válidas abren solo ámbitos permitidos; código vencido/usado se rechaza; otra cuenta no consulta la cola anterior; al vencer offline se bloquea el negocio sin borrar pendientes.

**Verificación:** A-01, A-03, A-22. **Detalle normativo:** secciones 2.1, 2.5, 4.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-02"></a>

#### RF-02. Registro de ranchos y afiliación

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño, administrador y técnico autorizado.

**Precondición:** Cuenta activa; creador identificado y datos mínimos del rancho.

**Comportamiento requerido:** El sistema deberá crear un rancho independiente, identificar al custodio/dueño oficial y separar creación de solicitud de afiliación. Deberá registrar los estados y fechas efectivas de pertenencia, incluyendo la baja y sus efectos de 2.4.

**Restricciones y alternativas:** No deberá exigir pertenecer a una asociación para usar el rancho, fusionar por similitud ni otorgar acceso veterinario automático. La afiliación institucional activa será como máximo una.

**Aceptación:** Un rancho opera con solicitud pendiente/rechazada; al aceptar solo se habilita el expediente compartido. La baja detiene nuevos accesos y conserva el archivo permitido, sin eliminar al rancho.

**Verificación:** A-02, A-15. **Detalle normativo:** secciones 2.1, 2.4, 7.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-03"></a>

#### RF-03. Consulta institucional de afiliados

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Administrador o técnico con ámbito asignado.

**Precondición:** Afiliación y concesión institucional vigentes; finalidad y secciones compartidas.

**Comportamiento requerido:** El sistema deberá listar y consultar afiliados dentro del ámbito, mantener contexto de rancho visible y separar expedientes vivos de históricos. Deberá condicionar lectura financiera/clínica a concesión expresa y limitar el archivo posterior a la baja.

**Restricciones y alternativas:** No deberá mezclar ranchos, mostrar nuevos eventos de exafiliados ni habilitar modificación libre por el solo perfil institucional.

**Aceptación:** Consultar A no abre B; finalizar afiliación retira acceso vivo, conserva únicamente el expediente histórico permitido y no incluye cambios posteriores.

**Verificación:** A-02, A-03, A-15. **Detalle normativo:** secciones 2.3, 2.4, 7.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-04"></a>

#### RF-04. Invitaciones, permisos y revocación

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño y administradores dentro de su ámbito.

**Precondición:** Cuenta emisora con facultad para la concesión; teléfono destinatario verificado al aceptar.

**Comportamiento requerido:** El sistema deberá tramitar invitaciones exclusivamente internas, localizadas por teléfono y consultadas/aceptadas dentro de OviApp, junto con su caducidad y cancelación; calcular permisos por vínculo, perfil vigente y concesión individual; registrar revocaciones con fecha efectiva y revisar su impacto offline. Crear o reenviar una invitación no deberá enviar SMS, WhatsApp ni correo al destinatario.

**Restricciones y alternativas:** No deberá permitir autoelevar privilegios, aceptar permisos ya retirados o trasladar facultades entre ranchos. Solo dueño invita a otro dueño y solo el oficial retira un codueño.

**Aceptación:** Pendiente no concede acceso; aceptación revalida al emisor; una reducción del perfil limita permisos efectivos y una ampliación no los activa por sí sola. Retiro con pendientes aplica 4.3.

**Verificación:** A-01, A-03, A-23. **Detalle normativo:** secciones 2.1–2.4, 4.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-05"></a>

#### RF-05. Ficha, identificación y ciclo de vida

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño/trabajador con captura; lectores autorizados; revisores pertinentes.

**Precondición:** Rancho activo; permisos y datos de alta según motivo.

**Comportamiento requerido:** El sistema deberá gestionar identidad interna permanente, folios por rancho/estancia, identificadores físicos, datos mínimos, provisionales, historial y movimientos de la sección 5. Deberá preservar la misma identidad al transferir y mantener el criador separado del propietario actual.

**Restricciones y alternativas:** No deberá reutilizar folios del mismo rancho, presentar edad estimada como fecha exacta, sobrescribir aretes sin trámite, borrar fichas ya registradas o duplicar un identificador oficial entre animales distintos.

**Aceptación:** Duplicidad de folio normalizado en A se rechaza y en B no; comprado admite edad aproximada y padres desconocidos; evidencia fallida mantiene la misma ficha provisional; rectificación deja historial.

**Verificación:** A-04, A-12, A-14, A-27. **Detalle normativo:** secciones 5, 7, 9. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-06"></a>

#### RF-06. Registro de partos y crías

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño o trabajador con captura.

**Precondición:** Madre identificada, rancho y permiso vigentes; reserva local/en línea según conectividad.

**Comportamiento requerido:** El sistema deberá generar fichas desde una cantidad, permitir cancelarlas antes del alta, conservar borradores y guardar parto/crías como unidad. Deberá distinguir vivos/mortinatos, certeza de filiación, evidencia y validación temporal.

**Restricciones y alternativas:** No deberá crear animales al pasar de pantalla, reducir nacidos reales por mortalidad, certificar padre por simple asignación de semental ni prometer exclusión global entre teléfonos desconectados.

**Aceptación:** Tres fichas menos una cancelada producen dos; reintentar produce un parto/dos animales; se usa el semental de la gestación correspondiente; coincidencias distintas quedan para revisión sin duplicar inventario.

**Verificación:** A-05, A-06, A-07, A-08, A-09, A-10, A-11, A-12. **Detalle normativo:** secciones 3.1–3.3, 3.5, 4. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-07"></a>

#### RF-07. Solicitud de corrección o alta extemporánea

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño o trabajador solicitante habilitado.

**Precondición:** Nacimiento protegido de rancho afiliado, o alta histórica/extemporánea que requiere revisión.

**Comportamiento requerido:** El sistema deberá recibir en línea la propuesta con campos, motivo y evidencia/justificación, conservar su versión objetivo y permitir cancelar solo mientras esté pendiente. Deberá impedir edición directa que eluda el procedimiento.

**Restricciones y alternativas:** No deberá encolar solicitudes offline, aplicar una corrección al presentar la solicitud, modificar una resuelta ni exigir una fotografía imposible de obtener como única evidencia admisible.

**Aceptación:** Se distingue solicitud pendiente de cambio aplicado; cancelar no altera el evento; otra propuesta posterior refiere la resolución anterior sin borrarla; completar foto faltante conserva el mismo registro.

**Verificación:** A-12, A-13, A-15. **Detalle normativo:** secciones 3.2, 3.4, 4.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-08"></a>

#### RF-08. Eventos productivos, sanidad, aislamiento y corral

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Capturistas habilitados, dueño y veterinarios según acción.

**Precondición:** Animal/miembros exactos de lote; permiso de captura, corrección o valoración aplicable.

**Comportamiento requerido:** El sistema deberá registrar pesos, destete, sanidad, corral actual, aislamiento y reintegración con fechas y responsables. Deberá separar captura administrativa de validación profesional y preservar el conjunto realmente aplicado de un lote.

**Restricciones y alternativas:** No deberá aplicar a excluidos, validar clínicamente por un trabajador, cambiar el estado por una notificación o exigir foto en muerte/aislamiento/reintegración. Próxima aplicación puede faltar cuando no corresponde.

**Aceptación:** Cartilla refleja solo miembros incluidos; dosis numérica y unidad son obligatorias; trabajadores autorizados aíslan/reintegran con fecha/motivo/responsable sin obtener otras facultades clínicas.

**Verificación:** A-16, A-17, A-18. **Detalle normativo:** secciones 2.3, 5.3, 6.1–6.2, 6.4. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-09"></a>

#### RF-09. Ingredientes, fórmulas y dietas

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Dueño/encargado y veterinario competente habilitado.

**Precondición:** Ingredientes, bases de análisis y perfil versionado; permiso según edición o validación.

**Comportamiento requerido:** El sistema deberá conservar análisis/precios/versiones, calcular composición en la misma base, comparar sustituciones, mostrar restricciones y asignar fórmulas por condiciones e individualmente. La aprobación profesional requiere datos completos y validador.

**Restricciones y alternativas:** No deberá sustituir desconocidos por cero, mezclar materia seca con alimento fresco, aprobar solo nutrientes disponibles ni presentar costos previstos como consumo o gasto observado.

**Aceptación:** El ejemplo A/B produce 140 g/kg MS, 10.8 MJ/kg MS y 7.60 MXN/kg fresco; A/C incumple el perfil sintético; 110% se rechaza y análisis faltante produce No evaluable.

**Verificación:** A-19. **Detalle normativo:** secciones 6.3, 8.2. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-10"></a>

#### RF-10. Indicadores productivos y económicos

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Usuario con lectura de los datos de entrada.

**Precondición:** Rancho, cohorte/periodo y fecha de corte seleccionados; datos visibles dentro del ámbito.

**Comportamiento requerido:** El sistema deberá calcular y explicar los indicadores de 8.1, mostrar población, cobertura, versión y calidad, y recalcular vistas ante correcciones efectivas sin sobrescribir informes ya emitidos.

**Restricciones y alternativas:** No deberá convertir faltantes en cero, calcular con denominador cero, atribuir infertilidad a falta de diagnóstico o presentar una proyección como resultado observado.

**Aceptación:** Los ejemplos numéricos de 8.1 coinciden; las cohortes abiertas aparecen provisionales, se muestran entradas del cálculo y el saldo de caja no se llama utilidad neta.

**Verificación:** A-20. **Detalle normativo:** secciones 8.1, 5.3, 7.2. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-11"></a>

#### RF-11. Configuración y confirmación de destete

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Dueño/encargado de configuración y capturista habilitado.

**Precondición:** Cría conocida; duración de referencia del rancho y permisos pertinentes.

**Comportamiento requerido:** El sistema deberá iniciar con referencia de 75 días, versionar cambios, permitir vista previa para crías existentes y emitir avisos sin cambiar estados. Deberá registrar destetes reales parciales/totales y su efecto por cría/madre.

**Restricciones y alternativas:** No deberá cambiar hechos pasados al cambiar configuración, destetar automáticamente en la fecha prevista ni inventar dieta o peso no tomados.

**Aceptación:** Primer destete cambia solo esa cría; completar las activas finaliza el ciclo de crianza de la madre. Un cambio de referencia aplica a nuevas crías por defecto y a existentes solo por confirmación.

**Verificación:** A-16. **Detalle normativo:** secciones 5.3, 6.4. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-12"></a>

#### RF-12. Consulta mediante QR

**Estado y prioridad:** Fuera de esta versión; original; Evolución.

**Actor:** No aplica en esta versión.

**Precondición:** No forma parte de las funciones comprometidas.

**Comportamiento requerido:** Se conserva el identificador original para trazabilidad, pero esta versión no requiere generar o leer QR de animales.

**Restricciones y alternativas:** Un eventual QR no será un permiso de acceso ni una vía pública alternativa para consultar datos privados.

**Aceptación:** Revisión documental de exclusión: no se exige un caso de software para una función no comprometida. No modifica la aceptación de las otras funciones.

**Verificación:** Exclusión documental. **Detalle normativo:** secciones 1.2, 13.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-13"></a>

#### RF-13. Importación, exportación y portabilidad XLSX

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Dueño/encargado con permiso específico por conjunto.

**Precondición:** Plantilla propia v1, rancho y versión; conexión para importar y exportar información vigente.

**Comportamiento requerido:** El sistema deberá previsualizar cargas, validar filas/unidades indivisibles, detectar duplicados, conservar identidades y aplicar confirmación explícita. Deberá exportar solo campos permitidos con metadatos, diccionario y referencias de evidencia autenticadas.

**Restricciones y alternativas:** No deberá ejecutar macros/fórmulas, confirmar automáticamente transferencias o correcciones protegidas, aplicar medio parto ni afirmar compatibilidad con libros históricos no recibidos.

**Aceptación:** Libro válido se aplica una vez; repetido no duplica; errores se localizan por campo; unidad inválida no se confirma y cambiar ámbito en una celda no concede acceso.

**Verificación:** A-21, A-30. **Detalle normativo:** secciones 9, 2.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-14"></a>

#### RF-14. Captura offline y sincronización

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Usuario con autorización local vigente; revisores al recuperar red.

**Precondición:** Inicio previo en línea y copia/autorización seleccionada por cuenta/dispositivo.

**Comportamiento requerido:** El sistema deberá aplicar la cobertura de 4.1, preservar colas, contrastar tiempo y permisos históricos, sincronizar automáticamente cuando pueda ejecutarse y ofrecer reintentos con acuse estable y estado visible.

**Restricciones y alternativas:** La PWA no deberá escribir offline. No se renovará vigencia por reiniciar, duplicarán confirmados, perderán pendientes al cerrar sesión ni se resolverán conflictos mediante último envío ciego.

**Aceptación:** A los 7 días bloquea negocio conservando cola; dos cuentas no comparten datos; revocación procesa anteriores válidos y purga copia tras recepción durable; de diez eventos con ocho acuses reintenta dos.

**Verificación:** A-06, A-08, A-09, A-11, A-22, A-23, A-24, A-25. **Detalle normativo:** secciones 4, 10.1–10.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-15"></a>

#### RF-15. Edad, hitos y evaluación reproductiva

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Lectores habilitados; capturistas de mediciones; veterinario evaluador.

**Precondición:** Animal identificado; fechas/unidades y fuente conocidas o explícitamente estimadas.

**Comportamiento requerido:** El sistema deberá mostrar edad y grado de precisión, seleccionar hitos por ventanas administrativas de 5.3 y conservar mediciones/evaluaciones. La aptitud será una evaluación veterinaria registrada con autor, fecha, resultado y protocolo/evidencia pertinente.

**Restricciones y alternativas:** No deberá deducir fertilidad por edad/medida, presentar una edad aproximada como exacta ni interpolar pesos sin metodología validada.

**Aceptación:** Ventanas y desempates de hitos devuelven la medición real elegible; el profesional puede registrar una evaluación versionada y el trabajador no puede validarla. Padre no cambia al reasignar semental.

**Verificación:** A-07, A-18; comprobación de ventanas de 5.3. **Detalle normativo:** secciones 5.1–5.3, 6.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-16"></a>

#### RF-16. Inventario y agregados del rancho

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Miembros y asociación con lectura autorizada.

**Precondición:** Ámbito y corte definidos; eventos admitidos y versiones válidas.

**Comportamiento requerido:** El sistema deberá contar identidades reales por fecha efectiva y permitir filtros por sexo, raza, etapa, condición, corral y calidad del registro; separar stock vivo, salidas, extravíos, muertos y altas anuladas.

**Restricciones y alternativas:** No deberá sumar borradores o posibles duplicados como altas, sacar un animal por una transferencia aún pendiente ni mezclar la misma identidad dos veces.

**Aceptación:** Ejemplo de 8.1 produce 110 vivos; cada total se reconcilia con su lista; una muerte cambia el corte efectivo y una anulación válida lo recompone sin duplicar.

**Verificación:** A-11, A-14, A-20, A-26, A-27. **Detalle normativo:** secciones 5.3, 7, 8.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-17"></a>

#### RF-17. Mortalidad, rectificación y anulación

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Capturista autorizado; asociación en afiliados; dueño/trabajador corrector en independientes.

**Precondición:** Animal dentro del ámbito; autoridad y estado compatibles.

**Comportamiento requerido:** El sistema deberá admitir fecha y responsable con causa pendiente y sin foto, conservar ficha/descendencia y retirar del inventario vivo desde la fecha efectiva. Corrección/anulación deberá seguir 7.2 y dejar rastro.

**Restricciones y alternativas:** No deberá borrar una muerte real para alterar indicadores, exigir foto de registro ni reanimar por repetir una anulación. Incompatibilidades posteriores requieren resolver antes de aplicar.

**Aceptación:** Registrar muerte sin causa funciona y conserva historia; anulación por error necesita autoridad según afiliación y restituye una vez la situación válida anterior. Corrección retroactiva versiona resultados.

**Verificación:** A-20, A-26. **Detalle normativo:** secciones 7.1–7.3, 8.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-18"></a>

#### RF-18. Ingresos, egresos y resultados

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Dueño o encargado financiero habilitado.

**Precondición:** Permiso financiero explícito y rancho, periodo y moneda MXN.

**Comportamiento requerido:** El sistema deberá separar compromisos de cobros/pagos, clasificar y distribuir importes sin duplicarlos, diferenciar presupuesto alimentario de gasto observado, y permitir cierres/ajustes con autorización y versión.

**Restricciones y alternativas:** No deberá abrir finanzas por un permiso clínico, computar transferencias sin dinero como ingresos, sumar monedas distintas, borrar pagos reales por anular una venta o denominar utilidad neta un saldo de alcance parcial.

**Aceptación:** 10,000 cobrados menos 4,700 pagados dan 5,300; repartos suman su origen; repetición no duplica asiento; periodo cerrado solo cambia por ajuste o reapertura autorizada.

**Verificación:** A-20; comprobación de cierre/ajuste de 8.3. **Detalle normativo:** secciones 8.2–8.3, 2.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-19"></a>

#### RF-19. Resoluciones institucionales

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Administrador o técnico evaluador con ámbito y revisor independiente.

**Precondición:** Solicitud Pendiente, conexión y versión actual comprobada.

**Comportamiento requerido:** El sistema deberá mostrar propuesta, original, evidencia, tiempos y ámbito; aprobar y aplicar en una operación atómica o rechazar con motivo. Deberá conservar responsables, versión, avisos y plazos de atención.

**Restricciones y alternativas:** No deberá resolver por ausencia de respuesta, autoaprobar por el solicitante, aplicar sobre una versión ya cambiada o borrar una resolución; una reversión será compensatoria y autorizada.

**Aceptación:** Aprobación cambia solo el evento revisado; una versión nueva exige revisar; cancelada/rechazada no aplican y la reducción de fichas se resuelve conservando identidad/historial necesarios.

**Verificación:** A-13, A-14, A-15. **Detalle normativo:** secciones 3.4–3.5, 7.2, 11.2. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-20"></a>

#### RF-20. Parentesco y genealogía

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Usuario con consulta de ficha y ámbito autorizado.

**Precondición:** Vínculos admitidos o faltantes explícitos.

**Comportamiento requerido:** El sistema deberá mostrar padres, abuelos y bisabuelos; distinguir externo conocido, presunto y desconocido, conservar referencias al transferir y evitar ciclos o filiación propia.

**Restricciones y alternativas:** No deberá fusionar desconocidos como un mismo ancestro, inventar certeza genética ni abrir datos privados de otro rancho por navegar la genealogía.

**Aceptación:** Hasta tres generaciones se muestran con su calidad de evidencia; comprado sin padres es admisible; ciclo/autorreferencia se rechaza; historia permitida permanece después de muerte o salida.

**Verificación:** A-07, A-26, A-28. **Detalle normativo:** secciones 3.2, 5.2, 7.4. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-21"></a>

#### RF-21. Oferta comercial de animales

**Estado y prioridad:** Incluida; adicional al catálogo original; P1.

**Actor:** Dueño o delegado comercial con confirmación del dueño.

**Precondición:** Animal activo con permisos, fotos y campos elegidos para publicación.

**Comportamiento requerido:** El sistema deberá gestionar oferta, precio/consulta, visibilidad, reserva y cierre vinculados al inventario y al movimiento confirmado, con los datos públicos mínimos de 12.

**Restricciones y alternativas:** No deberá publicar información privada sin consentimiento, procesar pagos, adjudicar propiedad por reserva, mantener disponible un animal muerto/salido ni reutilizar datos del nuevo dueño.

**Aceptación:** Oferta publicada respeta su ámbito; venta o muerte cierra disponibilidad y no expone dirección exacta, teléfonos ajenos o expediente completo. No se crea un cobro dentro de la app.

**Verificación:** A-29. **Detalle normativo:** secciones 12, 7.3–7.4, 6.2. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.


<a id="calidad"></a>

## 10. Requisitos no funcionales y operación

### 10.1 Condiciones de evaluación

Objetivos iniciales de diseño para dimensionar y probar la arquitectura elegida; si una prueba falla, se corrige y reevalúa antes de declarar aceptación. No se consideran capacidades ya demostradas.

| Dato | Objetivo de evaluación |
|---|---|
| Capacidad inicial | 50 ranchos, 1,000 animales activos por rancho, 1,000,000 de eventos históricos y 1,000 cuentas; crecimiento por ampliación del despliegue existente tras prueba de carga |
| Simultaneidad | 100 sesiones activas, 20 operaciones de negocio por segundo durante 15 minutos, sin pérdida ni mezcla de datos |
| Volumen diario de ensayo | 10,000 eventos y 1,000 imágenes; imágenes de 0.5 MB típicas y 5 MB para límite |
| Android | Android 10 o posterior; referencia de 4 GB de RAM y 2 GB libres para el caso offline completo; controles adaptados a pantalla de 360 px lógicos o superior |
| Portal | Chrome, Edge y Firefox en versión estable y anterior soportada; Safari estable soportado con comprobación de funciones; 360, 768 y 1,366 px de ancho |
| Conexión normal de ensayo | 5 Mbps bajada, 2 Mbps subida y latencia de 150 ms; también cortes de red y latencia de 1 segundo |
| Offline | 7 días sin red, límites y protección de 4.2; reloj alterado, reinicio, revocación y espacio insuficiente forman parte de QA |
| Idioma | Español de México, etiquetas familiares y ayuda contextual; fechas legibles y zona visible en trámites |
| Evidencia | Datos de prueba y usuarios de demostración separados de producción; nunca credenciales reales dentro de la documentación |

La compatibilidad técnica con una versión antigua de Android no implica que siga recibiendo parches del fabricante. Para datos reales se exige bloqueo del dispositivo, almacenamiento protegido y un equipo que mantenga actualizaciones de seguridad. No se obliga a un productor a comprar un dispositivo concreto sin haber comprobado su compatibilidad. Se publica una lista de dispositivos y navegadores ensayados al liberar; no se promete soporte offline si la función de almacenamiento está deshabilitada. Las versiones se revisan al menos cada 6 meses y se informa el fin de soporte con anticipación.

### 10.2 RNF medibles

Se conservan RNF-01 a RNF-04 originales. RNF-05 a RNF-10 continúan siendo adicionales respecto del levantamiento original; esta revisión les asigna objetivos de producto, sin afirmar aprobación formal o cumplimiento.

| ID | Exigencia | Criterio de aceptación |
|---|---|---|
| RNF-01 | Compatibilidad | Los flujos comprometidos completan el ensayo en la matriz publicada de Android/navegadores, sin bloqueo de consulta/captura por diseño de pantalla |
| RNF-02 | Separación y protección | Cero lecturas/cambios/evidencias/exportaciones de ámbito ajeno en pruebas de permisos, incluidos cambios de identificador, cuenta y caché; revocación según 4.3 |
| RNF-03 | Mantenimiento | Documentación de despliegue, restauración, diccionario, permisos, migraciones y entrega de acceso institucional; otra persona designada logra restaurar el ensayo sin ayuda privada del autor |
| RNF-04 | Usabilidad | Al menos 8 participantes, incluyendo 5 productores/trabajadores y 2 perfiles de asociación o veterinarios; 90% de tareas completas sin intervención, ningún error irreversible. Registrar peso en menos de 60 s y parto de dos crías en menos de 5 min, sin contar tiempo de pesar/fotografiar |
| RNF-05 | Rendimiento | Bajo carga de 10.1, p95 de consulta paginada ≤2 s, guardado sin archivo ≤3 s y consulta local ≤1 s; envío de foto de 5 MB ≤40 s con la conexión especificada; errores de servidor <1% excluyendo validaciones deliberadas |
| RNF-06 | Continuidad | Servicio previsto 24/7; objetivo inicial 99% mensual medido, mantenimiento informado incluido en la cuenta. RPO central ≤15 min; RTO ≤4 h en simulacro con respaldos. No se promete alta disponibilidad con una única EC2 |
| RNF-07 | Integridad/sincronización | Cero eventos duplicados al repetir una operación 20 veces o perder su acuse; cero partos parcialmente confirmados; 1,000 eventos pendientes sin foto se procesan ≤5 min con carga normal. Los conflictos no se resuelven destruyendo datos sin aviso |
| RNF-08 | Auditoría | El 100% de cambios sensibles y resoluciones tiene actor, ámbito, versión, motivo y tiempos; no se puede modificar el historial mediante permisos de captura |
| RNF-09 | Accesibilidad | Web con objetivo WCAG 2.2 AA; contraste mínimo de texto normal 4.5:1 y grande 3:1, etiquetas accesibles, teclado y foco; controles principales de 44 px CSS en Web y 48 px lógicos en móvil como objetivos de producto, sin confundirlos con el mínimo normativo |
| RNF-10 | Portabilidad | Una exportación autorizada y su diccionario permiten reconstruir el conjunto de prueba con sus relaciones y comprobar totales/identidades, sin revelar datos de otros ranchos |

Los objetivos de contraste y accesibilidad se apoyan en W3C; el tamaño elegido para controles principales es una decisión de usabilidad del producto, superior al mínimo de 24 px CSS con excepciones del criterio AA. Zoom al 200% no oculta acciones esenciales. Errores, estados y alertas usan texto e iconos, no solo color. [S-10]

Los mensajes indican qué ocurrió, si se guardó y qué hacer. El estado “Guardado en este teléfono” se distingue de “Sincronizado”. Antes de autorizar, transferir, cambiar dueños o anular, se muestra resumen y confirmación comprensible. La app evita mostrar UUID, códigos de excepción o términos de infraestructura como instrucciones al productor.

### 10.3 Respaldo y recuperación sin cambiar la arquitectura

PostgreSQL conserva respaldo base diario y archivo continuo de WAL fuera de la EC2, en almacenamiento protegido de AWS, con retraso máximo de archivo de 15 minutos. La política busca restaurar un punto del tiempo; un volumen persistente no equivale a un respaldo. S3 conserva versiones y protección contra eliminación accidental; las credenciales de operación no permiten borrar respaldos como tarea cotidiana. La posibilidad de restauración puntual de PostgreSQL se apoya en sus mecanismos de respaldo y WAL. [S-12]

Se conservan respaldos por 35 días, cifrados y con permisos mínimos. Deben incluir DB, manifiesto de evidencias, versiones de configuración necesarias y procedimiento para recuperar secretos por un canal seguro, sin incrustarlos en el respaldo documental. Archivos confirmados en S3 se reconcilian con la DB restaurada; objetos huérfanos o faltantes se informan, no se ocultan.

Restauración mensual en un entorno de ensayo aislado: validar identidades, partos/crías, permisos, inventario, asientos y muestra de fotos, con tiempos y corte recuperado registrados. Ante incidente se informa última captura central recuperable y posibles operaciones afectadas. Reenviar una cola no debe duplicar lo que ya existe. Se respetan solicitudes de supresión/disociación registradas después del respaldo restaurado.

RPO no protege datos que solo estaban en un teléfono no sincronizado. Pérdida o reinstalación sin copia puede perderlos; esa limitación se comunica al usuario. No se afirma pérdida cero cuando no existe tal garantía.

### 10.4 Responsabilidades y gasto

El responsable de producto es Ivan Ramos de la Torre para la definición actual; designa a los responsables funcionales y operativos antes de producción. La UAG acepta la demostración académica, pero no sustituye al operador de servicio ni al responsable de datos para uso institucional.

Debe existir un responsable de operación y suplente con acceso institucional a AWS, DNS, repositorios, respaldo y monitoreo; no se utiliza una cuenta personal de un alumno como único medio de continuidad. El contacto y horario de soporte se publican al activar cada asociación. Fallos críticos de pérdida de datos o exposición se atienden con prioridad inmediata; se informa estado de servicio y acciones, sin ocultar un incidente.

No se autoriza ningún gasto mediante este documento. Antes de desplegar con usuarios reales, el titular de la cuenta AWS aprueba presupuesto, región, capacidad y alertas de consumo al 50%, 80% y 100% del presupuesto registrado. No se supone costo cero ni suficiencia de una capa gratuita. Una alerta de gasto no borra datos ni apaga silenciosamente el servicio.

Se programan actualizaciones y revisión de vulnerabilidades, dependencias y permisos. Un hallazgo crítico de exposición o pérdida impide liberar la versión hasta corregirlo o contenerlo de forma comprobada. El entorno de demostración utiliza datos ficticios, una asociación inventada y el mismo modelo de roles, sin contaminar producción.

<a id="referencias"></a>

## 14. Referencias

Las referencias de proyecto disponibles son las fuentes documentales originales y los documentos locales indicados. Las referencias externas respaldan principios de ingeniería o dominio; no aprueban OviApp, no fijan todos sus objetivos de producto y no sustituyen documentos oficiales particulares de un rancho.

### 14.1 Documentos del proyecto

| Fuente | Documento y uso |
|---|---|
| F-02 | [AgroTech Resumen.pdf](../fuentes/AgroTech%20Resumen.pdf): levantamiento documental original; no se atribuyen a este PDF reglas posteriores que no contiene |
| F-06 | [Resumen Reunion.pdf](../fuentes/Resumen%20Reunion.pdf): reunión de levantamiento del 10 de noviembre de 2026 |
| F-10 | [Definición de producto, corte 2026-11-15](../fuentes/DEFINICION_PRODUCTO_2026-11-15.md): reglas, alcance ampliado, objetivos y ejemplos de cálculo integrados en este SRS |
| F-11 | [Proyeccion_Produccion_Ovinos.xlsx](../fuentes/Proyeccion_Produccion_Ovinos.xlsx): fuente de proyección agregada por ciclos y registro demostrativo; recibida y revisada el 17 de noviembre de 2026. Cotejo y diferencias en 9.3; no reemplaza F-10 ni acredita Sábana individual o validación profesional |
| F-12 | [Generalidades de la aplicación de gestión ovina](../fuentes/Generalidades_app_gestion_ovina_completado.docx). Describe las organizaciones del levantamiento, el contexto de campo y las [propuestas pendientes de validación](#propuestas-f12). |
| F-13 | [AgroTech Challenge 2027 — Criterios de evaluación final](../fuentes/AgroTech_Challenge_2027_Criterios_de_Evaluacion_Final.docx). Fechas, evidencias de profesores y rúbrica de las asociaciones. |
| F-14 | [Apuntes de evaluación de Zaira](../fuentes/Guia%20Evaluacion%20Zaira.jpeg). Complemento de clase, con notas de POO y preparación individual. |
| Referencia de contexto | [Guía de OviApp](../proyecto/GUIA_OVIAPP.md): lectura del proyecto y arquitectura conservada; no sustituye los requisitos verificables |

F-02, F-06 y F-12 son fuentes de levantamiento. F-10 documenta la definición vigente de producto. Sus referencias no equivalen a firmas de aprobación o validación profesional. Los antiguos identificadores de notas sin un documento disponible no se utilizan como evidencia.

### 14.2 Fuentes externas

Consulta inicial: 15 de noviembre de 2026. S-09 contrastada y S-13 incorporada el 19 de noviembre de 2026 para la preparación de DOC-007; no acreditan aprobación jurídica. S-14 a S-16 consultadas el 19/11/2026 para la definición de concurrencia; no acreditan implementación ni rendimiento.

| Ref. | Fuente primaria y aplicación |
|---|---|
| S-01 | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html): autenticación, recuperación y limitaciones de usar la red telefónica como factor; sin afirmar certificación de OviApp |
| S-02 | [OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) y [Forgot Password](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html): recuperación, controles de acceso y protección frente a enumeración/abuso |
| S-03 | [OWASP MASVS Storage](https://mas.owasp.org/MASVS/05-MASVS-STORAGE/): protección de información privada y claves en dispositivos |
| S-04 | [MDN Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) y [Storage quotas and eviction](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria): alcance y límites reales del almacenamiento offline del navegador |
| S-05 | [SENASICA Identificación animal](https://www.gob.mx/senasica/acciones-y-programas/identificacion-animal-353020) y [Movilización](https://www.gob.mx/senasica/acciones-y-programas/movilizacion-de-mercancias): trazabilidad y procedimientos externos; no se aplica automáticamente una norma de otra especie al ovino |
| S-06 | [FDA: registros y residuos de medicamentos](https://www.fda.gov/animal-veterinary/animal-health-literacy/los-registros-adecuados-ayudan-prevenir-los-residuos-ilegales-de-medicamentos-y-garantizar-la): definición de retiro y documentación, como referencia técnica, no normativa mexicana |
| S-07 | [NSW Government: Supplementary feeding sheep](https://www.nsw.gov.au/regional-and-primary-industries/livestock/sheep/supplementary-feeding-sheep): formulación sobre base nutricional y materia seca; no valida los ejemplos sintéticos ni una ración para México |
| S-08 | [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html): protección, minimización y disposición de registros |
| S-09 | [LFPDPPP, texto vigente de la Cámara de Diputados](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf): referencia para revisar el régimen de particulares, avisos, derechos y destinatarios en DOC-007; última reforma indicada por el texto consultado: 14/11/2025. La aplicación depende de la entidad y tratamiento reales |
| S-10 | [W3C WCAG 2.2 contraste](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) y [tamaño de objetivo](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html): criterios de accesibilidad |
| S-11 | [Investigación original: pedigrí de diez poblaciones mexicanas de ovinos](https://www.scielo.org.mx/scielo.php?pid=S2007-11242020000401071&script=sci_arttext): referencias de nombres de poblaciones, no prueba de raza de un animal |
| S-12 | [PostgreSQL: Continuous Archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html): respaldo y restauración puntual del motor elegido, sin cambiarlo por RDS |
| S-13 | [LGPDPPSO, texto vigente de la Cámara de Diputados](https://www.diputados.gob.mx/LeyesBiblio/pdf/LGPDPPSO.pdf): referencia alternativa para revisar la intervención de sujetos obligados; última reforma indicada por el texto consultado: 14/11/2025. No se clasifica a la entidad operadora por preparar DOC-007 |
| S-14 | [Gunicorn: ajustes](https://gunicorn.org/reference/settings/) y [diseño](https://gunicorn.org/design/): procesos, gthread y threads de atención; el perfil 2×2 de OviApp debe medirse |
| S-15 | [Django 5.2: conexiones persistentes](https://docs.djangoproject.com/en/5.2/ref/databases/#persistent-connections): conexiones por thread y revisión de su ciclo de vida/capacidad |
| S-16 | [Python 3.12: threading](https://docs.python.org/3.12/library/threading.html): concurrencia de E/S y límite del GIL de CPython para ejecución Python intensiva en CPU |
