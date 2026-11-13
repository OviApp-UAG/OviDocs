# Especificación de requisitos de OviApp

Versión 0.6 · 2026-11-13 · Reglas de negocio de F-07, stack de F-08 y alojamiento de F-09. RF-01–20 y RNF-01–04 originales conservados; RF-21 es candidato de evolución. La aprobación formal del SRS continúa pendiente. Los criterios de aceptación son propuestas de verificación, no pruebas ejecutadas.

La [GUIA_OVIAPP.md](../proyecto/GUIA_OVIAPP.md) conserva contexto, reglas, fuentes F-01–09 y preguntas P-01–25. Sus secciones 2–4 contienen las respuestas integradas; aquí se especifica el comportamiento y cómo revisarlo. F-07 corresponde a las ediciones del usuario y su solicitud de actualización del 2026-11-12; no implica validación profesional ni acta de aprobación de productores.

## Propósito y contexto

OviApp administra información productiva, reproductiva, sanitaria y económica de ranchos ovinos. El usuario define una entrega académica: prototipo con datos de prueba para la asociación ganadera y profesores de la UAG, presentado por los miembros del equipo en Teco Week Invierno. Indica «3 semanas» y evaluación por cumplimiento de requisitos, sin rúbrica adicional. Falta fecha de calendario, listado comprometido de funciones y aceptante (P-10).

La demostración comprende nacimientos, fórmulas de dietas, estados de las borregas y KPIs; esto identifica flujos, no todos los subalcances de sus RF. Faltan escenarios y resultados esperados concretos (P-10/11/21). Se mantienen los demás RF para completar el análisis y decidir su inclusión.

El móvil Flutter/Dart y el portal React/TypeScript/Vite consumen una API REST en Python y Django REST Framework sobre HTTPS. La API centraliza autenticación y autorización RBAC con permisos por rancho, y accede a PostgreSQL y Amazon S3. El móvil conserva en SQLite datos locales pendientes de sincronización. No hay integración oficial con SINIIGA confirmada. QR no concede autorización automática. El trabajo autorizado sigue siendo ingeniería sin programación.

## Requisitos funcionales

«Autorizado» significa dentro del ámbito de usuario, rancho o afiliación definido en la sección 2 de la guía. El trabajador participa en un único rancho; el veterinario no adquiere acceso transversal por su rol. Las prioridades de RF y subfunciones de la entrega aún deben concretarse. Las reglas aportadas por el usuario se atribuyen a F-07; los criterios siguientes expresan cómo comprobarlas cuando exista software.

| ID | Comportamiento y actor | Criterio de aceptación propuesto | Fuente, estado y pendiente específico |
|---|---|---|---|
| RF-01 | El usuario inicia sesión con credenciales y accede a su ámbito autorizado | Con credenciales válidas accede a la información permitida; con credenciales inválidas o sin sesión no obtiene información privada del rancho | Reportado; F-01/06; altas y acceso inicial offline en P-08 |
| RF-02 | El responsable autorizado registra y consulta nombre, domicilio y responsable del rancho | Con datos mínimos acordados crea un rancho consultable por sus miembros; una cuenta ajena no lo consulta | Reportado; F-01; autoridad de alta y campos en P-08 |
| RF-03 | La asociación consulta toda la información de sus ranchos afiliados, incluidos costos y fórmulas; cambia contexto y tramita cambios mediante solicitudes | Afiliada a A consulta sus datos sin mezclarlos con B. Sin vínculo con B se rechaza la consulta. No aplica cambios libres sin solicitud; los tipos autorizados siguen el protocolo definido | Definido por el usuario; F-06/07; P-01/08: protocolo, exportaciones y afiliaciones |
| RF-04 | El dueño concede permisos por sección a trabajadores de un solo rancho y revoca su acceso | Una acción no concedida se rechaza aunque se intente fuera de su pantalla. Al revocar, las solicitudes pendientes se rechazan y se bloquea el acceso; el caso desconectado requiere la política pendiente | Definido por el usuario; F-07; P-01/08/22: matriz y ejecución offline |
| RF-05 | El capturista autorizado registra y consulta ficha, identificadores, propietario y ciclo de vida del ovino | Dos animales del mismo rancho no comparten folio interno; ranchos distintos pueden repetirlo. El folio se conserva de por vida. Puede dar de alta una cría sin SINIIGA y agregarlo después, sin duplicar un SINIIGA existente. Se distinguen criador y propietario; en transferencia comprador y vendedor consultan la historia correspondiente | Definido por el usuario; F-06/07; P-04/05/17/18: campos, formatos, transferencia y bajas |
| RF-06 | El productor/capturista autorizado registra madre, fecha, crías y foto dentro del mismo mes del nacimiento; los extemporáneos pasan por asociación | Una madre gestante con dos crías válidas produce un parto y dos fichas completas sin duplicación por reintento. En alta online, un nacimiento del último día del mes se admite ese día y se deriva a asociación desde el siguiente mes. La captura en curso tiene reserva temporal, con liberación según política pendiente | Definido por el usuario; F-06/07; mes y bloqueo definidos; P-07/17/23: reserva, excepciones y fecha offline |
| RF-07 | El productor solicita a la asociación corrección de un nacimiento ya registrado, con foto, sin editarlo directamente | Tras registrar, se rechaza la modificación directa del productor. La solicitud identifica el evento y conserva evidencia; la asociación la autoriza o rechaza según protocolo. Alta o corrección extemporánea no se aplica por vía directa | Definido por el usuario; F-07; P-02/03/23: técnico, campos, resolución y temporalidad |
| RF-08 | El personal autorizado registra pesajes, destetes, sanidad y eventos incluidos; consulta cartilla individual/lote y corral actual | Cada peso conserva animal, fecha, unidad y responsable. Una aplicación sanitaria exige fecha, producto, dosis, responsable y próxima aplicación. Solo dueño/veterinario validan o corrigen la cartilla. Un lote permite exclusiones y refleja el evento en cada animal realmente incluido. El corral conserva asignación actual sin historial de movimientos | Definido por el usuario; F-06/07; ver escenarios de detalle; P-16/17/22: mediciones, estados y unidades/excepciones sanitarias |
| RF-09 | El productor gestiona ingredientes y fórmulas, precios por kg y dietas asignadas por etapa/estado, modificables individualmente; sustituye ingredientes y obtiene comprobación con datos del MVZ | Para etapa y fórmula registradas se asigna la dieta y se admite cambio individual. Con referencias y ejemplo validados por el MVZ, una sustitución muestra si cumple los rangos configurados. Sin datos suficientes no la declara válida. No mantiene historial de dieta suministrada | Definido por el usuario; F-07; P-09/21: catálogo, rangos, unidades, ejemplos y versiones de costos |
| RF-10 | El usuario autorizado consulta los indicadores productivos y económicos seleccionados, usando la fecha efectiva de los eventos | Con conjunto de ejemplo validado, los resultados coinciden con el cálculo esperado y muestran población, periodo y fórmula; faltantes no se convierten silenciosamente en cero. Una muerte afecta los periodos correspondientes a su fecha reportada | Definido por el usuario; F-06/07; P-09/11: selección, fórmulas, cohortes y redondeos |
| RF-11 | El productor configura duración de lactancia por rancho, inicialmente 75 días, recibe aviso y confirma destetes parciales o totales | La fecha prevista es nacimiento más duración del rancho; el aviso no cambia fase. Al destetar parte de las crías la madre sigue en lactancia; al confirmar todas pasa a mantenimiento. Se registran peso/destino de crías. Sin dieta configurada se permite el cambio y se muestra advertencia | Definido por el usuario; F-07; P-12/17: cambios de configuración, otras facultades y excepciones |
| RF-12 | El usuario consulta una ficha mediante QR con contenido y permisos definidos | Un QR válido abre solo información permitida; un QR inexistente o sin autorización no revela datos privados | Reportado; F-01/06; P-14: inclusión, contenido público y offline |
| RF-13 | El usuario autorizado importa y exporta XLSX según plantilla acordada | La exportación Sábana contiene solo rancho y columnas permitidas. Antes de confirmar una importación se muestran errores, duplicados y actualizaciones y se aplica la política de aceptación definida | Reportado; F-06; P-05/13/24: plantilla y política de importación |
| RF-14 | El productor/encargado captura offline, conserva pendientes hasta reconexión y sincroniza automáticamente; aplica la regla de último registro y las restricciones vigentes | Una operación incluida queda pendiente en el dispositivo. Al reconectar se envía sin duplicarse por reintentos. Foto fallida solicita una nueva. Acceso revocado rechaza pendientes. El dato del último registro se conserva usando el orden temporal aún por especificar; no se elude el bloqueo de nacimientos | Definido por el usuario; F-07; P-06/07/08/22/23: lista, orden temporal, almacenamiento, revocación y cierre |
| RF-15 | La ficha muestra hitos de peso, edad, progenitores y medición reproductiva aplicable | Distingue nacimiento, 60 días si aplica, destete, 120, 150 y evaluación. La edad corresponde a la fecha consultada y un dato inexistente se muestra como desconocido. Admite SINIIGA posterior al alta | Definido por el usuario; F-06/07; P-05/16: obligatoriedad, formatos, unidades y tolerancias |
| RF-16 | El productor o asociación autorizada consulta inventario y agregados de un rancho | Para un conjunto definido, conteos y filtros de sexo, raza, edad/categoría/estado se reconcilian sin mezclar ranchos. Desde la fecha reportada de muerte el animal no forma parte del inventario vivo | Definido por el usuario; F-06/07; P-11/17: agregados y reglas de estados |
| RF-17 | Todos los roles registran muerte dentro de su ámbito; la causa puede quedar pendiente. La asociación valida correcciones con pruebas. Se conserva historia y descendencia | Al registrar muerte sin causa se admite el evento, se actualiza inventario/indicadores desde su fecha y se conserva ficha y parentesco. La corrección se tramita con asociación. La evaluación manual de una madre distingue crías nacidas, sobrevivientes y fallecidas, con causa cuando exista | Definido por el usuario; F-07; P-04/18: retención, datos/pruebas y protocolo de corrección |
| RF-18 | El productor registra gastos, ingresos y resultados con categorías y periodos definidos | En un periodo de ejemplo se reconcilian ingresos y categorías de gasto. Se distingue costo previsto de gasto observado y no se presenta como utilidad neta un cálculo de cobertura incompleta | Reportado; F-01/06; P-09/11/21: alcance económico, categorías, fórmulas y datos sin registro de dieta suministrada |
| RF-19 | La asociación resuelve correcciones de nacimiento con foto y trazabilidad; el papel independiente del técnico está por definir | Conserva original, cambios, motivo, foto, solicitante, resolutor y fechas conforme a campos por validar. Productor/trabajador no aplican la corrección directamente. La asociación autoriza también las extemporáneas | Definido por el usuario; F-06/07; P-02/03/23: técnico, protocolo, auditoría y temporalidad |
| RF-20 | El usuario autorizado consulta parentesco y genealogía con la etiqueta «Borrego externo» para padres externos/desconocidos | Madre/padre coinciden con registros y no se crean ciclos. El padre externo o desconocido muestra la etiqueta definida sin inventar identidad. La navegación alcanza la profundidad que se acuerde | Definido por el usuario; F-06/07; P-15: identidad de externos y profundidad |
| RF-21 | El productor publica animales en venta y usuarios consultan la oferta según un alcance comercial futuro | La publicación autorizada muestra solo campos y precio permitidos; puede retirarse sin borrar historia. Negociación, subastas y pagos requieren reglas propias | Candidato de F-06; sin inclusión comprometida en la entrega, P-25 |

RF-05 es la ficha y ciclo general; RF-15 detalla sus datos. RF-10 define cálculos y RF-16 agregación por rancho. RF-07 expresa restricción y solicitud; RF-19, resolución con trazabilidad. Las transferencias de RF-05/20 no implican aprobar marketplace o pagos de RF-21.

### Escenarios de detalle derivados de las respuestas

Estos escenarios son propuestas de aceptación documental. No se han ejecutado sobre software.

| RF | Condiciones, acción y resultado verificable |
|---|---|
| RF-05 | Dado un folio existente en el rancho A, un segundo animal con ese folio en A se rechaza; el mismo folio en B no se rechaza por esa coincidencia. Una cría sin SINIIGA se registra y puede recibirlo después sin duplicar otro registrado |
| RF-06/07/19 | Dado un nacimiento online del último día de un mes, ese día permite alta directa; desde el primer día del mes siguiente se requiere asociación. Una vez registrado, el productor solicita corrección con foto y no edita el evento directamente. Hora/zona y evaluación offline quedan pendientes |
| RF-08 | Dado un lote de A, B y C, al aplicar sanidad excluyendo B, la lista del evento contiene A/C y aparece en sus cartillas individuales; B no recibe el evento. Un trabajador con permiso captura, pero la validación/corrección de cartilla corresponde al dueño o veterinario |
| RF-08 | Dado un animal con corral X, al asignarle Y, la consulta muestra Y; el alcance definido no exige historial de fechas/movimientos. El aislamiento por cuarentena o tratamiento es validado por veterinario o trabajador autorizado |
| RF-09 | Dadas referencias y una fórmula de ejemplo del MVZ, una sustitución se compara con rangos registrados. Sin aportes o rangos completos no se presenta resultado como validado; la asignación por estado admite modificación individual y no mantiene historial de dieta suministrada |
| RF-11 | Dado un rancho recién configurado, la duración inicial es 75 días. Si la madre tiene dos crías y solo una se desteta, permanece en lactancia. Al destetar ambas pasa a mantenimiento; si no hay dieta asignada, el cambio se conserva y se advierte |
| RF-14 | Dada una operación incluida sin conexión, queda pendiente hasta reconectar. Una foto de más de 5 MB no satisface el límite; si falla el envío se solicita reemplazo. Los reintentos no duplican el evento; la resolución temporal de conflictos y el tratamiento de envíos parciales requieren P-07/P-23 |
| RF-17 | Dada una muerte reportada sin causa, se conserva como causa pendiente y se excluye del inventario vivo desde su fecha. Los eventos y vínculos de la madre/cría siguen consultables. La asociación valida una corrección con pruebas |
| RF-05/20 | Dada una venta a fecha T, el comprador consulta el historial completo del animal transferido y el vendedor conserva la información hasta T, sin eventos posteriores. Falta concretar autorización y ejecución de la transferencia (P-18) |

## Requisitos no funcionales

| ID | Requisito y origen | Medición y aceptación propuesta | Pendiente |
|---|---|---|---|
| RNF-01 | Compatibilidad con Android utilizado por productores; reportado | Ejecutar los escenarios incluidos en dispositivos representativos sin impedir captura/consulta. Flutter es la elección móvil del usuario, no evidencia de compatibilidad probada | P-19: versiones, cámara, pantalla y conexión |
| RNF-02 | Protección de datos por rancho y usuario | Ninguna consulta, cambio, exportación, foto o QR de ámbito ajeno resulta accesible. La revocación bloquea acceso y rechaza solicitudes pendientes conforme a la política temporal definida | P-01/02/08/22: matriz, retención y ejecución local offline |
| RNF-03 | Evolución y mantenimiento a largo plazo | Revisar diseño, diccionario y decisiones; ensayar posteriormente exportación, recuperación y entrega de mantenimiento | P-20: metas y responsable operativo |
| RNF-04 | Captura móvil y consulta en computadora comprensibles | Observar tareas con productores en dispositivos representativos y medir éxito sin ayuda, tiempo y errores; el prototipo académico usa datos de prueba | P-19: umbrales y participantes |

### RNF adicionales propuestos, sin aprobación formal

| ID | Tema | Definición que falta para medir |
|---|---|---|
| RNF-05 | Rendimiento | Tiempo máximo de consulta/guardado y percentil, con volumen, concurrencia y conexión definidos |
| RNF-06 | Disponibilidad y continuidad | Horario de servicio, indisponibilidad tolerable, pérdida máxima de datos (RPO) y tiempo máximo de recuperación (RTO) |
| RNF-07 | Integridad y sincronización | Captura completa sin duplicación por reintento; orden verificable del último registro, límites de bloqueo y recuperación ante fallos parciales |
| RNF-08 | Auditoría | Eventos, campos, consulta y retención de trazabilidad, incluidos permisos y correcciones |
| RNF-09 | Accesibilidad | Etiquetas además de color, mensajes legibles y navegación comprensible en pantallas acordadas |
| RNF-10 | Portabilidad de datos | Conjunto exportable y diccionario que permitan reconstruir historia y vínculos al cambiar de proveedor |

No hay valores cuantitativos autorizados para RNF-05/06. Las definiciones del usuario no equivalen a cumplimiento medido de los RNF.

## Interfaces, restricciones y dependencias

**Stack vigente (F-08):** Flutter + Dart para el móvil, SQLite para persistencia móvil, React + TypeScript + Vite para el portal de la asociación y Python + Django REST Framework para la API REST compartida sobre HTTPS. PostgreSQL es la base relacional central y Amazon S3 almacena fotos y evidencias; la infraestructura cloud es AWS y el control de versiones se mantiene en GitHub. Esta definición sustituye la asignación anterior de Django al frontend y las notas que dejaban sin elegir la tecnología de API, la persistencia móvil, el motor central o el almacenamiento de imágenes.

La autenticación se centraliza en la API. La autorización combina RBAC con permisos y ámbito por rancho y afiliación; tener un rol no concede acceso transversal. Falta concretar el mecanismo de sesión o tokens y su ciclo de vida (P-08), así como la matriz por operación (P-01/02/08/22).

**Alojamiento definido (F-09):** API y PostgreSQL se alojarán en una misma instancia Amazon EC2 con Linux, en contenedores separados gestionados mediante Docker Compose. El contenedor de API utilizará Django REST Framework y Gunicorn; el de PostgreSQL tendrá un volumen persistente y solo conexión interna privada con la API, sin acceso público. Amazon S3 permanecerá separado de EC2 para fotos y evidencias. Los clientes consumirán únicamente la API sobre HTTPS.

Siguen pendientes las versiones, el dimensionamiento de la EC2 y sus volúmenes, la configuración de red y entrada HTTPS/TLS, el alojamiento del portal, la región, la configuración de S3, el respaldo, la recuperación y los costos de AWS (P-19/20/22). La persistencia del volumen no sustituye la política de respaldo. La intención de utilizar recursos gratuitos no garantiza costo cero. El comportamiento PWA/offline del portal requiere concretar mecanismos y operaciones (P-06/19).

XLSX: importación y exportación son subalcances distintos, con plantilla y política pendientes. Fotografías: una por registro de solicitud de cambio, nacimiento y campeonato, máximo 5 MB, con solicitud de nueva foto si falla la sincronización. Quedan formatos, retención y tratamiento de envío parcial por definir. QR: sin contenido ni servicio externo definido. Notificación: canal no elegido.

El corral solo conserva asignación actual, sin historial de movimientos. La cartilla guarda miembros realmente incluidos en una aplicación por lote. No se mantiene registro de dieta suministrada; los datos nutricionales y ejemplos de comprobación dependen del MVZ. La política de conflictos indicada es último registro, con criterio temporal pendiente. El cierre es por mes calendario y el productor no modifica directamente un nacimiento registrado.

Estas definiciones y los pendientes específicos sustituyen las notas anteriores que daban todos esos temas por desconocidos. Se conservan fuentes, IDs y trazabilidad en la guía. El alcance académico no acredita preparación para uso real ni autoriza programar en este chat.

## Validación y línea base

Revisar necesidad, claridad, consistencia, viabilidad y verificabilidad de cada RF. Las reglas de F-07, el stack de F-08 y el alojamiento de F-09 están definidos por el usuario para trabajar la documentación; los criterios son propuestas y los pendientes específicos siguen abiertos. La propia respuesta del usuario mantiene «sin aprobación formal» para la entrega.

Para aprobar el SRS, registrar persona/función autorizada, fecha, versión, evidencia, alcance aceptado y pendientes admitidos. No declarar aprobado un subconjunto solo por estar relacionado con un flujo de demo. No hay pruebas de software ejecutadas.

## Cómo completar cada requisito

Cuando una fila requiera más detalle, convertirla en ficha dentro de este mismo archivo: ID y nombre, actor, comportamiento, condiciones previas, resultado, alternativas/errores, aceptación, fuente, prioridad, pendientes y estado. El contexto y las respuestas se mantienen en la guía, evitando nuevos documentos paralelos.

## Historial

| Fecha | Versión | Cambio |
|---|---|---|
| 2026-11-11 | 0.1 | SRS preliminar con RF originales |
| 2026-11-12 | 0.2 | Incorporación de aclaraciones de F-06 y candidato RF-21 |
| 2026-11-12 | 0.3 | Archivo separado en docs, referencias a guía única y conservación de todos los requisitos/criterios; sin nuevas decisiones de negocio |
| 2026-11-12 | 0.4 | Integración de respuestas del usuario F-07: roles, identificación, cierre/bloqueo de nacimientos, destete, cartilla, dietas, muerte, transferencias, offline, entrega y elecciones técnicas; aceptación refinada y pendientes acotados, sin renumerar IDs ni declarar aprobación formal |
