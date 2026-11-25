# Reglas de negocio de OviApp

Secciones 2 a 9, 12 y anexo A del SRS 1.0.

**Organización documental:** 17 de noviembre de 2026. La separación por tema no cambia reglas, alcance ni estados de aprobación.

Los cinco documentos temáticos forman un único SRS. Se conservan los números de sección y los identificadores para mantener la trazabilidad; las referencias numéricas se localizan en el [mapa del SRS](REQUERIMIENTOS.md#mapa-del-srs). Cada definición se mantiene en el documento que le corresponde.

<a id="permisos"></a>

## 2. Cuentas, roles, afiliación y permisos

[Casos de uso de cuenta](../diagramas/03_casos_de_uso.md#cuentas-y-acceso), [equipo y permisos](../diagramas/03_casos_de_uso.md#equipo-y-vinculos) y [afiliación](../diagramas/03_casos_de_uso.md#ranchos-y-afiliacion). [Ciclo de la invitación](../diagramas/07_estados.md#estado-invitacion).

### 2.1 Identidad, registro e invitaciones

Una persona conserva un identificador interno permanente, no visible como dato para memorizar. El teléfono normalizado con código de país permite localizar e invitar, pero no es la identidad permanente ni prueba de propiedad. Se verifican teléfono y correo de recuperación. Cambiar de número no cambia la cuenta; un número reciclado no transfiere accesos.

Se permite registro con nombre visible, teléfono, correo, contraseña y aceptación del aviso de privacidad. La aplicación explica cada dato solicitado. El teléfono y correo no se publican en directorios generales. Buscar un teléfono exacto para invitar no debe revelar información personal ajena más allá de lo necesario para confirmar al destinatario.

Invitaciones: Pendiente, Aceptada, Rechazada, Cancelada y Caducada. Caducan a los 7 días y pueden reenviarse con nueva vigencia. La aceptación exige sesión y verificación del número destinatario; el servidor vuelve a comprobar autoridad del emisor, rancho y permisos. Si no existe cuenta, la invitación se presenta al verificar el teléfono, sin aceptación automática. El emisor la puede cancelar mientras esté pendiente. No concede acceso antes de aceptar.

El canal de invitación es exclusivamente interno. El emisor captura el teléfono y los permisos dentro de OviApp; el destinatario consulta sus invitaciones pendientes y las acepta o rechaza en el móvil o portal autorizado, con conexión. Si todavía no tiene cuenta, la invitación permanece pendiente durante su vigencia y aparece al registrarse y verificar ese número. Crear, reenviar o cancelar una invitación solo actualiza su registro interno: no envía SMS, WhatsApp, correo ni enlaces externos de invitación, ni depende de la entrega de un mensaje externo. La verificación del teléfono y la recuperación de cuenta pertenecen a RF-01 y conservan sus mecanismos separados; no se disparan al invitar a una persona.

Una persona puede ser dueña de varios ranchos, trabajar en varios vínculos autorizados o atender varios como veterinario. El trabajador tiene un rancho de trabajo principal; permitir otro vínculo explícito evita crear cuentas duplicadas cuando cambie de empleo. Cada ámbito aparece separado y el sistema siempre muestra el rancho activo. Nunca se arrastran permisos al cambiar de rancho.

### 2.2 Perfiles y administración

Los permisos efectivos resultan de perfil vigente, concesión individual, vínculo activo y regla de operación. No hay permisos por asociación sin ámbito. Un cambio restrictivo de los límites de un perfil se aplica inmediatamente a sus integrantes en línea y en la siguiente validación offline; no puede conservarse un permiso que haya dejado de estar permitido. Las ampliaciones requieren concesión explícita y no se activan masivamente por defecto.

| Perfil | Funciones máximas | Predeterminados y límites |
|---|---|---|
| Dueño | Administrar rancho, invitar, autorizar usuarios, consultar, capturar y corregir datos permitidos, finanzas, ventas y movimientos | Consulta y administración de su rancho. Solo un dueño invita a otro dueño. No sustituye la aprobación institucional o veterinaria exigida |
| Trabajador | Consulta y captura de inventario, pesos, parto, sanidad, destete; edición, aislamiento, reintegración, bajas y consulta/captura financiera si se conceden expresamente | Consulta y captura operativa activas. Sin administración de personas, finanzas, autorización institucional ni validación clínica por defecto; no confirma transferencias ni cierra finanzas como dueño |
| Veterinario particular | Consulta clínica de ficha, pesos y genealogía, sanidad, aislamiento/reintegración, aptitud reproductiva, productos y nutrición dentro de competencia y permisos | Invitación individual del dueño. Sin finanzas, compraventa, afiliaciones ni correcciones institucionales |
| Administrador de asociación | Gestionar miembros institucionales, afiliaciones, ámbitos de técnicos y resoluciones | No administra la propiedad de los ranchos ni concede por sí mismo acceso a sus veterinarios. No ve datos no compartidos |
| Técnico evaluador | Revisar ranchos asignados, afiliación y solicitudes institucionales | Solo ámbito delegado. No sustituye al veterinario ni puede suspender cuentas globales |
| Veterinario de asociación | Las mismas funciones veterinarias autorizadas, bajo perfil institucional | El administrador lo incorpora; cada dueño lo invita a su rancho. No existe acceso automático por afiliación |

El dueño oficial actúa como custodio administrativo del rancho; los codueños aceptan invitación. Solo el oficial puede retirar un codueño. Un codueño no puede retirar al oficial ni a otros codueños. Ningún retiro elimina sus registros o autoría. Si el último dueño debe suspenderse por seguridad, soporte protege el rancho y resuelve continuidad con evidencia, sin adjudicar propiedad automáticamente. El rol de dueño no constituye un título de propiedad.

El responsable de producto autoriza versiones de perfiles; el operador de plataforma las aplica con registro del cambio y evaluación de impacto. El administrador de asociación configura a sus técnicos y veterinarios dentro de esos límites. El dueño ajusta permisos individuales dentro de su rancho. Nadie puede elevar por sí mismo su perfil o conceder facultades que no posee. Para activar facultades profesionales se comprueban nombre, cédula o acreditación pertinente y ámbito por revisión del responsable institucional; no se autogenera una acreditación ni se afirma consultar un registro profesional inexistente.

Soporte y operación son funciones de plataforma separadas de los seis perfiles de negocio. Soporte no tiene lectura cotidiana de datos del rancho. El acceso excepcional a un expediente requiere caso registrado, autorización correspondiente, tiempo limitado y auditoría; no se activa por conocer el teléfono de alguien.

### 2.3 Permisos por operación

| Operación | Consulta | Captura o modificación | Autorización especial |
|---|---|---|---|
| Ficha, inventario y genealogía | Miembros autorizados; asociación solo expediente compartido | Dueño o trabajador con permiso | Correcciones de nacimiento y filiación según sección 3 |
| Personas y permisos | Dueño; cada persona sus propios vínculos | Dueño dentro de su rancho | Otro dueño solo por invitación de un dueño; retiro de codueño solo oficial |
| Pesos, corral y destete | Miembros con consulta de esas secciones | Dueño/trabajador habilitado | No concede aptitud reproductiva |
| Sanidad | Dueño, trabajador y veterinarios con consulta | Todos con captura; corrección/validación clínica por dueño o veterinario según alcance | La valoración profesional y prescripción corresponden al veterinario |
| Aislamiento y reintegración | Miembros con consulta | Dueño, veterinario o trabajador con permiso específico | No concede validación o edición general de cartilla |
| Aptitud y perfil nutricional profesional | Miembros con consulta | Veterinario autorizado y competente | No aprobación automática por edad, trabajador o algoritmo |
| Fórmulas y precios | Dueño, veterinario habilitado; trabajador si se concede | Dueño gestiona ingredientes/precios y borradores; veterinario valida perfil y fórmula | Solo versiones validadas se presentan como profesionalmente aprobadas |
| Finanzas | Dueño y personas con permiso financiero explícito | Dueño o encargado financiero habilitado | Veterinario no obtiene acceso por atender al rancho; técnico no lo obtiene por afiliación |
| Muerte y otras bajas | Miembros con consulta | Dueño/trabajador habilitado; veterinario si se le concede captura de muerte | Corrección y anulación de muerte según afiliación |
| Transferencia, venta y ofertas | Miembros con permiso de movimiento o comercial | Trabajador prepara borrador; dueño confirma | Transferencia entre cuentas requiere aceptación del dueño destino |
| Resoluciones de asociación | Solicitante y revisores autorizados | Administrador/técnico asignado | No aprobación por el propio solicitante; si no hay revisor independiente se mantiene pendiente hasta asignarlo |
| Exportación/importación | Solo se exportan campos permitidos | Permiso explícito por conjunto; importación en línea | No evita bloqueos, revisiones o aislamiento de ranchos |

El historial se consulta con el mismo permiso de consulta de la ficha y de los campos correspondientes; no revela campos financieros o datos personales que el perfil no puede consultar. No existe permiso genérico para ver historiales de todos los ranchos.

### 2.4 Creación, afiliación y salida

Crear un rancho no requiere asociación. Datos obligatorios: nombre de 2 a 120 caracteres, país, estado, municipio/localidad, ubicación descriptiva, zona horaria y dueño responsable. Dirección precisa y coordenadas son opcionales y privadas. UPP se registra si existe; el sistema no la genera ni declara auténtica sin respaldo.

Una cuenta puede registrar varios ranchos. El alta asigna al creador como dueño oficial. Se advierte una coincidencia de UPP o nombre/ubicación sin revelar datos de terceros; no se fusionan ranchos automáticamente.

Un rancho tendrá como máximo una afiliación institucional activa en esta versión. Puede mantener invitaciones particulares a veterinarios de otras organizaciones. El dueño solicita afiliación, identifica asociación y datos que comparte, y acepta sus condiciones. Administrador o técnico autorizado acepta/rechaza con motivo; pendiente o rechazada no impide operar al rancho independiente.

La afiliación concede al administrador/técnico un expediente institucional de identificación, inventario, nacimientos, filiación y trámites del rancho. La consulta clínica individual o de finanzas se habilita solo cuando sea necesaria, informada y concedida expresamente; no se publica información entre productores. El veterinario institucional continúa necesitando invitación del dueño.

La baja puede solicitarla cualquier dueño. Se registra la petición inmediatamente, detiene nuevas comparticiones opcionales y notifica al responsable institucional. La salida se hace efectiva al confirmarla el técnico/administrador o, si no responde, a los 5 días hábiles; no queda indefinidamente retenida. No resuelve por sí misma una controversia legal. Los trámites pendientes se cierran o remiten expresamente; no quedan solicitudes que puedan editar después de perder el ámbito. El archivo histórico permitido se limita según 7.1.

Los nacimientos anteriores a la afiliación mantienen su edición directa, con historial. Los registrados durante una afiliación activa requieren corrección institucional mientras el vínculo continúe. Al salir, los dueños recuperan edición directa, sin borrar la versión institucional previa ni convertir un dato modificado en certificado. En afiliaciones posteriores se registra una nueva fecha efectiva; no se reescribe la historia de vínculos.

### 2.5 Sesiones, recuperación y seguridad comprensible

**Alcance:** las reglas de identidad y MFA de esta sección corresponden a la versión real. OTP/SMS y TOTP quedan pendientes después del prototipo académico, cuya excepción y límites están en 1.1 y ADR-004.

Inicio con teléfono o correo y contraseña. Se admiten frases de contraseña de 15 a 128 caracteres, sin imponer símbolos arbitrarios; se bloquean contraseñas comunes o comprometidas, se permiten gestores y pegado. Contraseñas almacenadas mediante hash adecuado; nunca reversibles ni en bitácoras. SMS verifica posesión del teléfono y no es el único factor para acciones sensibles. Recuperación con correo previamente verificado y códigos de recuperación seguros; MFA obligatorio para operación, administradores, técnicos y autorización financiera sensible. Se ofrecen autenticadores accesibles sin depender exclusivamente de cobertura SMS. [S-01][S-02]

Códigos de verificación/recuperación: un uso, 10 minutos de vigencia, máximo 5 intentos por desafío y un nuevo envío cada 60 segundos, máximo 5 envíos por hora por cuenta y origen, con protección adicional contra abuso. Nuevo código invalida el anterior. No se revela si existe una cuenta; la limitación no se convierte en bloqueo permanente de una víctima. Un segundo factor independiente se exige para cambiar teléfono, correo, dueños, credenciales o autorizar transferencias.

Sin acceso al correo ni recuperación alternativa, soporte abre expediente. No toma como prueba suficiente un teléfono recién adquirido ni la declaración de un dueño de otro rancho. Reúne historial verificable, comprobaciones por canales previamente registrados y revisión independiente para cuentas privilegiadas. El caso permanece suspendido si no hay evidencia suficiente; no se inventa identidad. Una recuperación confirmada revoca sesiones y secretos anteriores, conserva identidad y vínculos, y notifica a los canales previos.

La sesión de API tiene acceso corto, renovación revocable ligada al dispositivo y control central de permisos; duración de acceso de 15 minutos y renovación máxima de 30 días con rotación y detección de reutilización. El SRS exige estos comportamientos sin obligar a una librería concreta. En Web, una sesión desatendida se bloquea a los 30 minutos. Operaciones sensibles exigen autenticación reciente de máximo 5 minutos.

El primer inicio requiere internet. La autorización offline dura hasta 7 días desde una validación del servidor, nunca se renueva solo abriendo la app. Se bloquea la aplicación tras 5 minutos sin interacción mediante PIN local o biometría compatible, sin perder formularios. Al vencer los 7 días se bloquean consulta y captura, se conserva la cola y solo quedan disponibles reconectar, recuperar cuenta y soporte.

Cerrar sesión conserva pendientes cifrados y ligados a su cuenta; otra cuenta no puede verlos ni enviarlos como propios. Antes de cerrar se indica cuántos hay y que una desinstalación o pérdida del dispositivo puede destruir datos aún no enviados. Suspensión global por seguridad bloquea nuevas sesiones; no elimina automáticamente ranchos ni transfiere su propiedad.

<a id="nacimientos"></a>

## 3. Nacimientos, solicitudes y cierre mensual

[Flujo de parto](../diagramas/04_actividades.md#captura-parto) y [flujo de corrección](../diagramas/04_actividades.md#flujo-correccion).

[Casos de uso de partos](../diagramas/03_casos_de_uso.md#reproduccion-y-partos) y [correcciones](../diagramas/03_casos_de_uso.md#revision-y-economia).

### 3.1 Datos y guardado del parto

Se selecciona la madre, fecha y hora conocida del parto y cantidad de crías. Se genera una ficha por cría, que se completa una a una. Cantidad inicial de 1 a 10; una cantidad mayor se admite mediante confirmación explícita y motivo, sin presentarla como normal o imposible biológicamente. Cancelar ficha antes del alta elimina ese borrador y reduce el total; si se cancelan todas, no se guarda un parto con cero crías.

Un parto confirmado se guarda junto con todas sus fichas en una transacción. Cada cría tiene identidad independiente y folio único por rancho. No se crean animales a medida que se cambia entre pantallas. Cualquier reintento del mismo guardado conserva las mismas identidades y no crea más animales.

Datos para una ficha completa: folio, sexo, raza, color, fecha de nacimiento, madre y padre declarado o motivo de desconocimiento, peso al nacimiento y evidencia del parto. La foto del parto puede servir para su conjunto de crías; no se obliga a una foto diferente de cada recién nacido. El arete y SINIIGA pueden completarse después.

Se permite guardar un registro provisional si no se pudo pesar, identificar sexo, acreditar filiación o completar evidencia. Cada faltante tiene estado explícito y responsable de completarlo. Se conserva la fecha de captura original; completar después no permite modificarla para eludir el corte. El inventario de nacidos reales incluye los provisionales aceptados y los distingue de borradores o duplicados no admitidos. Se exige completar los campos antes de presentar una ficha como completa, evaluada o certificada.

Se distinguen crías nacidas vivas y mortinatos. Un nacido vivo que fallece después tiene nacimiento y muerte; no se reduce el número real del parto ni se borra su ficha. Un mortinato se registra con esa condición y permanece en historia, sin sumarse al inventario vivo. Si no hay un identificador de campo disponible para un mortinato, se asigna un folio auxiliar visible que el usuario confirma; no se exige inventar peso o filiación.

### 3.2 Filiación, gestación previa e históricos

El padre sugerido proviene de la monta/gestación que originó ese parto y nunca del último semental actualmente asignado. Se conserva el vínculo a esa gestación y la calidad de evidencia: declarado, documentado o verificado genéticamente. Solo se utiliza el último estado si existe evidencia; la aplicación no fabrica certeza genética.

Si no existe gestación previa, se permite alta histórica o regularización con motivo, fecha y madre identificada. El padre puede quedar desconocido o presunto cuando la información no existe, hubo varios sementales o no está acreditada. En un rancho afiliado, esa excepción queda para revisión del técnico; no se pierde el registro oportuno por carecer de un evento previo. En uno independiente, el dueño lo registra con las advertencias de calidad. El veterinario puede documentar gestación y evaluación profesional, sin que eso le conceda autorizar correcciones institucionales.

La carga histórica se marca como tal, separa fecha del hecho y fecha de registro y no evade la aprobación para extemporáneos afiliados. No se publica automáticamente como dato certificado. Una modificación posterior del padre conserva versión anterior y evidencia.

### 3.3 Corte, tiempos y reserva

Para ranchos afiliados se utiliza mes calendario y zona America/Mexico_City en esta versión; los instantes se conservan con equivalencia UTC y la zona utilizada. El mes termina antes de las 00:00 del primer día del mes siguiente, incluyendo los segundos finales del último día. La configuración de otros territorios debe mostrar la zona y aplicar una sola regla por periodo, sin recalcular cortes ya cerrados.

Se almacenan por separado fecha efectiva del parto, hora declarada de captura, hora de captura contrastable, recepción del servidor y aceptación definitiva. Una captura contrastable dentro del periodo se admite al sincronizar después, si cumple permisos y validaciones. Capturar en febrero un parto de enero no se vuelve oportuno alterando el teléfono. Si no se puede comprobar el momento, se conserva para revisión como tiempo no verificable y no se rechaza ni se autoriza por simple suposición.

En línea la madre tiene una reserva de 30 segundos renovada cada 10 segundos mientras el formulario está activo. Salir envía liberación inmediata; si falla, caduca por falta de renovación. Tras cierre forzoso el servidor la libera a más tardar 30 segundos desde el último latido recibido, no desde un cierre que no puede observar.

Offline la reserva es local: evita dos capturas simultáneas en ese dispositivo, pero no promete excluir a otros teléfonos sin red. Se muestra esa condición. Al sincronizar se comprueba el mismo parto y se aplica 3.5. La reserva no bloquea de forma perpetua al animal.

El borrador se guarda localmente durante la captura. Al reiniciar no se abre automáticamente el formulario anterior: se ofrece Continuar borrador o Descartar. Continuar obtiene de nuevo la reserva o pasa a revisión de coincidencia; nunca conserva una reserva vencida. Un parto ya guardado provisionalmente, pendiente de foto o en cola no se considera borrador abandonado.

### 3.4 Correcciones y autorizaciones

Mientras esté activa la afiliación, los nacimientos registrados durante ella se modifican por solicitud a la asociación; los anteriores a afiliarse o posteriores a salir tienen edición directa por dueño/trabajador con permiso e historial. Cambiar solo un campo no evita la ruta. Agregar evidencia faltante al mismo registro no equivale a editar los demás datos ni requiere otra autorización.

Solicitantes: dueño o trabajador habilitado. Revisores: administrador o técnico evaluador con ámbito vigente. El perfil veterinario no concede esas facultades. Solicitud con evento, campos y valores propuestos, motivo obligatorio de 10 a 1,000 caracteres y evidencia que respalde el cambio; foto disponible del parto, documentación o justificación de su ausencia cuando no sea posible obtenerla. No se exige producir una foto nueva de un hecho antiguo imposible de fotografiar.

Estados: Pendiente, Aprobada, Rechazada y Cancelada. El solicitante puede cancelar solo Pendiente. El revisor aprueba o rechaza en línea con motivo; aprobar y aplicar el cambio es una sola operación atómica sobre la versión revisada. Si el registro cambió, debe revisarse la versión nueva antes de aprobar. Meta de servicio institucional: primera atención en 3 días hábiles; recordatorio al segundo día y escalamiento al administrador al quinto. La falta de respuesta no aprueba automáticamente una corrección.

Una solicitud resuelta no se reabre ni se borra. Una nueva petición puede referirla si hay nueva evidencia. Revertir una resolución requiere una corrección compensatoria con la misma autorización, historial y justificación. Se registra quién solicitó, resolvió, qué cambió, valores anteriores/nuevos, evidencia, fechas y versión.

Reducir crías guardadas por error anula la ficha inexistente y ajusta el total sin borrar su huella. El solicitante identifica la ficha exacta y el revisor confirma. Si existe descendencia o eventos que indican un animal real, no se permite una anulación ciega: se corrige el vínculo o se resuelve duplicidad conservando eventos y referencias. Dos fichas del mismo animal pueden consolidarse por resolución autorizada, con una identidad canónica y referencias históricas, sin mezclar animales diferentes.

### 3.5 Duplicados y evidencia

Un identificador de operación repetido devuelve el mismo resultado. Para operaciones distintas se buscan coincidencias por rancho, madre y gestación; sin gestación, madre y fecha efectiva del parto. Folios, evidencia y horas apoyan revisión, pero una coincidencia temporal por sí sola no demuestra identidad.

Se conserva el primer parto recibido y el segundo se almacena como Posible duplicado, sin altas nuevas en el inventario. Revisan administradores/técnicos en ranchos afiliados y dueños en independientes. Pueden confirmar duplicidad y enlazar ambos envíos, o acreditar que son hechos distintos y admitir el segundo. Se conserva la evidencia de ambas decisiones. No se borra el primero por orden de llegada de una corrección.

Una foto fallida deja Pendiente de evidencia, mantiene los datos y alerta en la lista de pendientes y la ficha hasta completarla. Dueño o trabajador con permiso puede adjuntarla; se retoma el mismo registro. Se recuerda al día siguiente y se escala al dueño después de 7 días, sin inventar evidencia ni borrar automáticamente el nacimiento. Un dato incompleto no puede declararse oficialmente verificado.

<a id="offline"></a>

## 4. Operación sin conexión y sincronización

[Casos de uso de operación sin conexión](../diagramas/03_casos_de_uso.md#sincronizacion-y-offline).

### 4.1 Cobertura exacta

| Operación | Móvil sin red | PWA sin red | Resultado al recuperar red |
|---|---|---|---|
| Consultar ficha, inventario, pesos, genealogía y cartilla | Datos descargados elegidos por el usuario | Solo datos descargados elegidos por el usuario | Actualiza permisos, versión y fecha de copia |
| Alta de animal, parto, peso, destete, corral y evento sanitario | Captura local provisional o pendiente | Sin escritura | Validación de permisos, integridad y versiones antes de confirmar |
| Muerte o reporte de extravío | Captura factual pendiente, con fecha efectiva | Sin escritura | Valida evento y actualiza inventario sin duplicar |
| Finanzas ordinarias | Borrador y captura pendiente con permiso ya vigente | Sin escritura | Revalida periodo, permisos y duplicidad |
| Ingredientes, fórmula y asignación de dieta | Consulta de versiones y borradores; cálculo local identificado como tal | Solo consulta descargada | Publicación/validación profesional en línea |
| Evaluación profesional, autorización de corrección o cierre financiero | Se pueden tomar notas de borrador, sin aprobar | No | Requiere autenticación y comprobación vigente en línea |
| Invitación, aceptación, permisos, afiliación y solicitud de corrección | No; sin cola de solicitudes de corrección | No | Se realiza expresamente en línea |
| Venta, transferencia, aceptación y publicación | Borrador sin alterar propiedad o existencia | No | Confirmación y reserva central en línea |
| XLSX | Exportación local solo de datos descargados, marcada como copia; no importación offline | No exportación privada offline | Importación y exportación oficial validan permisos actuales |

La PWA no habilita edición offline ni revisión de solicitudes desde una copia. La revisión exige conexión que permita confirmar la versión y el acuse de la operación; una interrupción no se interpreta como rechazo ni aprobación. Los borradores de solicitudes de corrección no se encolan offline.

### 4.2 Descargas y protección

Cada usuario elige rancho, secciones, animales/lotes y fotografías a descargar. Se muestra tamaño, fecha de actualización y caducidad. Solo se descarga lo permitido, sin contraseñas o secretos. Se pueden retirar copias sincronizadas sin borrar información central; no se pueden eliminar pendientes inadvertidamente.

Móvil: almacenamiento privado cifrado, claves protegidas por el sistema operativo, separación por cuenta y exclusión de copias públicas. Web: descarga voluntaria en dispositivo de confianza, almacenamiento privado por cuenta y origen, cierre o cambio de usuario bloquea las claves. No se almacenan respuestas privadas en una caché pública compartida. En equipos públicos se usa modo sin descarga. La pérdida de almacenamiento del navegador obliga a descargar otra vez; no se promete persistencia que el navegador no garantiza. [S-03][S-04]

Objetivo local comprobable: 5,000 fichas descargadas, 2,000 operaciones pendientes y hasta 200 fotos de 5 MB en móvil con 2 GB libres para OviApp. No son cupos de suscripción ni motivos para eliminar pendientes. Al llegar al espacio disponible se impide iniciar un nuevo guardado que no quepa, se avisa y se ofrecen limpiar descargas ya sincronizadas o conectar. La PWA solicita hasta 150 MB o 10,000 fichas resumidas, lo que se alcance primero y permita el navegador; puede descargar menos con aviso, sin anunciar copia completa.

### 4.3 Tiempo, vigencia y retiro de permisos

La vigencia offline es de 7 días por cuenta/dispositivo, con permiso y fecha de servidor verificables. La app relaciona esa referencia con un contador monotónico y el contexto de arranque. Un reloj alterado, una discontinuidad que impida justificar el tiempo o una vigencia vencida no habilitan una captura retroactiva automática.

Se registra hora declarada, estimación contrastada y nivel de confianza. Una diferencia de más de 5 minutos entre reloj declarado y estimación dispara advertencia y revisión de operaciones sensibles; la tolerancia es de control del sistema, no una extensión del cierre mensual. Si la incertidumbre de la estimación cruza el corte o el instante de revocación, la operación pasa a revisión. Tras reinicio sin referencia suficiente, la captura puede conservarse como no verificable para revisión, pero no como una autorización confiable anterior al corte.

En línea la revocación es inmediata en la siguiente petición. Un dispositivo realmente desconectado puede desconocerla hasta reconectar o vencer su autorización; no se promete borrado remoto instantáneo. Al detectarla se oculta la información del rancho. Se admiten las capturas anteriores al retiro con tiempo contrastable y permisos válidos entonces, sujetas a las demás reglas. Las posteriores se rechazan. Las inciertas se remiten a revisión del dueño/autoridad correspondiente, sin admitirlas solo por el reloj declarado.

La cola anterior se recibe por un canal autenticado de entrega restringida, que solo permite entregar esos pendientes y consultar sus acuses, sin devolver datos del rancho ni conceder acceso general. Tras recepción durable, incluida la cuarentena si corresponde, se eliminan del dispositivo las copias del rancho para esa cuenta. Antes del acuse se conservan únicamente pendientes cifrados e inaccesibles para consulta/edición. Una suspensión de seguridad global se tramita por soporte antes de aceptar esa entrega.

Al cerrar sesión se conservan las colas por cuenta. Una cuenta nueva en el teléfono no las hereda. Al vencer la semana se bloquean todas las operaciones de negocio y se conservan los pendientes, permitiendo reconectar para validarlos. Reiniciar o reinstalar no renueva la vigencia; una reinstalación sin copia de los pendientes puede perderlos y debe advertirse.

### 4.4 Conflictos, lotes y reintentos

Cada operación mantiene identidad estable, autor, ámbito, versión base, fecha efectiva, marca de captura y acuse. No se usa el reloj del teléfono como criterio universal de “último gana”. Los eventos independientes se agregan sin reemplazarse. Cambios concurrentes de campos distintos pueden combinarse si no rompen una regla; dos cambios al mismo campo o a un evento protegido generan Conflicto.

La interfaz muestra valor actual, propuesta, fechas y estado, sin revelar ámbitos ajenos. Resuelve el dueño con permiso, salvo eventos que requieren asociación o valoración veterinaria. Una muerte, venta, transferencia, filiación, cierre de periodo o revocación siempre aplica sus reglas aunque una operación sea la última recibida.

La sincronización empieza automáticamente al recuperar conexión y mientras la app pueda ejecutarse; se permite Sincronizar ahora y Reintentar. No se promete ejecución permanente en segundo plano si el sistema operativo la suspende. Reintentos de red a 5, 15, 60 segundos y después cada 5 minutos con variación, hasta recuperar servicio; errores de validación requieren corregir o resolver, no un bucle automático.

Estados visibles por registro: En dispositivo, Enviando, Confirmado, Pendiente de evidencia, En revisión, Conflicto y Rechazado. Se conserva el motivo y el siguiente paso. Un acuse perdido se consulta por identidad antes de crear otra operación. Si 8 de 10 registros están confirmados, solo se reintentan los otros 2. Un parto y sus crías se confirman como unidad; un envío de lotes sanitarios registra explícitamente sus miembros y resultados, sin declarar aplicado lo que no se aceptó.

Datos recibidos con foto pendiente no se vuelven a dar de alta al reenviar el archivo. La evidencia lleva identidad, tamaño y comprobación de integridad. No se puede anunciar sincronización completa si faltan registros, archivos o revisiones. La lista de pendientes permite conocer el total por cuenta y rancho, sin perder la protección de accesos revocados.

<a id="datos"></a>

## 5. Ficha, genealogía y estados del animal

[Casos de uso de ficha, inventario e identificación](../diagramas/03_casos_de_uso.md#produccion-y-sanidad).

### 5.1 Identificadores y datos mínimos

| Dato | Regla funcional y formato |
|---|---|
| Identidad interna | Permanente, generada por el sistema, conservada al transferir; no se exige memorizarla |
| Folio del rancho | Lo captura el usuario; 1 a 20 caracteres alfanuméricos, guion o guion bajo. Se recortan espacios y se comparan sin distinguir mayúsculas. No se reutiliza un folio del mismo rancho, aunque el animal ya no esté activo |
| Folio al transferir | Se conserva el folio de origen en historia y se asigna uno disponible en destino; no cambia la identidad del animal ni se afirma unicidad global del folio local |
| Arete de manejo | Opcional al nacimiento; número/texto de hasta 32 caracteres. Se registra emisor, tipo y fecha cuando proceda. La unicidad se comprueba en su rancho y tipo |
| SINIIGA u otro identificador oficial | Opcional hasta obtenerlo; texto preservado con ceros iniciales, emisor y evidencia. Un mismo identificador oficial completo no se asigna a dos animales diferentes. No se inventa un número ni se declara validado por el gobierno solo por capturarlo |
| Chip | Texto de hasta 64 caracteres, opcional; se comprueba duplicidad si se utiliza como identificador individual |
| Folio genealógico | Opcional, con asociación emisora y documento; no es equivalente a SINIIGA ni al folio de manejo |
| Sexo | Macho o Hembra; No determinado solo en ficha provisional, con alerta para completar |
| Raza | Lista versionada central: Blackbelly, Charollais, Dorper, Dorper blanco, Dorset, Hampshire, Katahdin, Pelibuey, Rambouillet, Suffolk, Cruza, Otra y No identificada |
| Color | Lista descriptiva central: Blanco, Negro, Café, Gris, Combinado, Otro y No identificado; no se presenta como clasificación genética |
| Fecha de nacimiento | Fecha conocida o edad aproximada en años/meses con fecha de estimación. No se convierte una edad aproximada en un nacimiento exacto ficticio |
| Motivo de ingreso | Nacimiento, Compra, Transferencia, Donación o Regularización; cada motivo activa el flujo y evidencia correspondiente |
| Madre/padre | Identidad conocida, registro externo documentado, presunto o desconocido, con grado de certeza |
| Criador/propietario | Criador histórico separado de custodio/propietario declarado actual y periodos de permanencia |
| Peso | Kilogramos con hasta 2 decimales, fecha efectiva, tipo de hito y responsable |
| Medición reproductiva | Circunferencia testicular en cm con hasta 2 decimales, fecha y responsable, cuando corresponda; sin aptitud automática por su valor |
| Fotografía | Obligatoria para una ficha completa de nacimiento o compra, con provisionalidad si falla; no se exige para muerte, aislamiento o reintegración |

Las listas de raza y color son fijas para usuarios de campo; su actualización requiere una versión central revisada por el responsable de catálogo y asesor veterinario, sin cambiar registros pasados. Otra y No identificada permiten describir la limitación sin inventar raza. El catálogo inicial de razas se apoya en poblaciones documentadas, no prueba pureza racial. [S-11]

Los valores numéricos deben ser finitos y positivos; los pesos admiten de 0.01 a 9,999.99 kg como límite técnico de captura, no como rango normal ovino. Los rangos biológicos y alertas por raza/edad son parámetros profesionales; un valor extraordinario pide confirmación y motivo. No se declara normal un peso solo por caber en el formato. No se obliga a capturar cero cuando falta una medición.

Un animal comprado requiere folio, sexo, raza, color, peso actual, fecha de ingreso, propietario y fotografía. Admite edad aproximada en años/meses y madre/padre desconocidos. Si no se pudieron obtener todos los datos, se conserva como alta provisional con faltantes visibles. Una foto fallida mantiene Pendiente de evidencia y alerta hasta adjuntarla sobre la misma ficha. Los datos de nacimiento de un comprado no se inventan a partir de su peso actual.

La rectificación de un folio por error exige permiso de edición, motivo, comprobación de unicidad e historial del anterior. No se cambia la identidad interna. No existe un botón general de eliminar animales: se registra el estado real o se anula un alta errónea mediante el procedimiento correspondiente.

### 5.2 Identificación física y genealogía

El arete no es de edición libre. Ante pérdida, daño o captura incorrecta, el dueño registra solicitud de rectificación/reposición con motivo y evidencia disponible. Un técnico competente revisa un identificador institucional u oficial; si se trata de manejo interno independiente, confirma el dueño autorizado. Se conserva el número anterior como retirado, fecha, causa y vínculo al mismo animal. OviApp registra el trámite; no fabrica ni expide identificación oficial o permiso de movilización. [S-05]

La genealogía muestra padres, abuelos y bisabuelos. Un progenitor externo conocido tiene un registro de referencia con identidad, emisor/folio y evidencia; uno desconocido se muestra como Desconocido. Borrego externo identifica al externo, no a todas las ausencias. No se fusionan por nombre o raza. Consultar un ancestro no abre datos privados de su rancho de origen.

Se rechaza ser progenitor de sí mismo o crear ciclos. Con fechas exactas, un progenitor no puede nacer después que su descendiente; estimaciones o datos dudosos generan revisión. Las incompatibilidades de sexo/filiación requieren corrección documentada, no modificación silenciosa. No se certifica parentesco, pureza o ausencia de consanguinidad a partir de información incompleta.

### 5.3 Estados independientes y mediciones

El estado del inventario, etapa administrativa, condición reproductiva, lactancia, estado sanitario y ubicación se manejan por separado. Un adulto puede estar en tratamiento; una madre puede estar gestante y tener otra condición registrada. Las validaciones impedirán combinaciones imposibles sin confundir dimensiones.

| Dimensión | Estados y disparadores |
|---|---|
| Inventario | Activo, Transferencia pendiente, Salido por venta/transferencia/donación, Extravío reportado, Muerto, Sacrificado y Alta anulada; las reservas pendientes no sacan al animal |
| Etapa | Lactante para cría conocida aún no destetada; Recría tras destete y menos de 6 meses; Joven desde 6 a menos de 12; Adulto desde 12 a menos de 72; Mayor desde 72 meses |
| Aptitud reproductiva | No evaluada, Apta, No apta o Requiere reevaluación; siempre por evaluación veterinaria |
| Gestación | Sin diagnóstico, Expuesta/empadre registrado, Gestación confirmada, Gestación finalizada por parto o por pérdida documentada |
| Lactancia de la madre | Ciclo con crías lactantes, Ciclo finalizado por destete y Sin crías activas/requiere revisión |
| Sanidad | Sin alerta registrada, En tratamiento, Aislado y Reintegrado; no equivalen a certificado de buena salud |
| Ubicación | Corral actual o Sin corral asignado; los eventos sanitarios/de movimiento conservan su contexto, sin exigir un historial general de cambios de corral |

Los umbrales de edad son agrupaciones administrativas iniciales de producto, no edades universales de pubertad, fertilidad o descarte. Se versionan y pueden adaptarse por programa validado; una edad aproximada muestra categoría estimada. En animales comprados no se deduce lactancia por faltar un destete histórico: se declara su situación de ingreso y, si falta información, Por confirmar. La aptitud no se deriva automáticamente de esas categorías.

La cría deja de considerarse lactante al registrar su destete real, aunque no coincida con la fecha prevista. Cuando todas las crías activas quedan destetadas, el ciclo de crianza de la madre se finaliza administrativamente. Si todas mueren, se marca Sin crías activas/requiere revisión veterinaria; no se afirma que la producción de leche se detuvo instantáneamente ni se asigna una dieta clínica a ciegas.

Un aborto/pérdida gestacional se registra como evento con fecha, responsable y motivo conocido o pendiente; no crea crías nacidas ni se confunde con mortalidad de nacidos vivos. La captura puede reportarla personal habilitado; la valoración clínica la confirma el veterinario.

Hitos de peso: nacimiento y peso actual en compra para ficha completa; destete cuando se registra; 60, 120 y 150 días son seguimientos recomendados, no inventados si no se tomaron. Cada medición conserva su fecha real y edad real/estimada. Para seleccionar una medición representativa se usa la más cercana al hito dentro de ±7 días para 60 y ±15 días para 120/150; empate: menor distancia, luego la más temprana. Son ventanas administrativas de selección, no una conversión del peso a la edad exacta. Se muestran fecha y distancia al hito. No se interpola peso sin metodología expresamente validada.

La evaluación reproductiva requiere animal, fecha, veterinario, resultado, observaciones y evidencia/mediciones pertinentes al protocolo utilizado. Revisión sugerida por el profesional; no se impone una periodicidad clínica universal. Se conservan evaluaciones anteriores. Cambiar una muerte, destete o gestación recalcula las vistas derivadas sin borrar los eventos originales.

<a id="sanidad"></a>

## 6. Sanidad, alimentación y destete

[Casos de uso de manejo y sanidad](../diagramas/03_casos_de_uso.md#manejo-y-sanidad) y [nutrición](../diagramas/03_casos_de_uso.md#nutricion-y-dietas).

### 6.1 Registro sanitario

Datos obligatorios por aplicación: animal o lista exacta del lote, fecha efectiva, producto y versión, dosis numérica mayor que cero, unidad, vía, responsable de aplicación y motivo/tipo de evento. La próxima aplicación es opcional si no corresponde otra dosis. La aplicación por lote permite excluir animales y conserva la lista realmente aplicada; una exclusión no se modifica después por cambiar el lote.

Un trabajador habilitado captura, pero no valida ni corrige la cartilla clínica. Dueño o veterinario autorizado pueden corregir datos administrativos con historial; diagnóstico, prescripción, cambio de indicación, validación de aptitud o criterio nutricional profesional requieren veterinario. El responsable de aplicación puede ser diferente del usuario que transcribe y ambos quedan identificados.

El veterinario puede agregar medicamentos/vacunas utilizables en todos los ranchos que atiende con acceso vigente. Datos mínimos: nombre, tipo y unidad de dosis. Además se registran principio activo, concentración, vía, fabricante y referencia cuando se conozcan; sin información suficiente no se generan conversiones o recomendaciones de dosis. El catálogo reutiliza la definición del producto, no comparte tratamientos o pacientes privados entre ranchos.

Unidades iniciales: mL, L, mg, g, kg, UI y dosis/unidad comercial identificada. La cantidad admite hasta 3 decimales; no se compara ni convierte mg a mL sin concentración explícita y verificada. Productos se versionan y desactivan sin cambiar aplicaciones históricas. La dosis no se calcula automáticamente a partir de una etiqueta incompleta.

Periodo de retiro registrado por el veterinario conforme a producto, especie, indicación y tratamiento utilizado: días de espera y fecha de última aplicación, con destino carne/leche por separado cuando corresponda. Cada nueva aplicación actualiza su fecha de finalización. Si concurren tratamientos se muestra el fin más restrictivo de cada destino. Un dato desconocido muestra Retiro no verificado, nunca cero. El periodo se relaciona con la última aplicación y con residuos en alimentos; OviApp no prescribe sus valores. [S-06]

El retiro genera alerta, no impide registrar un hecho real como venta o sacrificio. El movimiento exige reconocer el aviso y dejar responsable, motivo y documentación aportada; no se declara autorizado sanitariamente por aceptar el aviso. No se muestra “apto para consumo” por cálculo automático. La movilización, destino alimentario y documentos aplicables los verifica el responsable competente.

Aislamiento y reintegración: dueño, veterinario o trabajador con el permiso específico. En ambos se exigen fecha, motivo y responsable; sin fotografía. No conceden al trabajador validación clínica general. Reintegrar no borra alertas de tratamiento o retiro ni invalida una indicación veterinaria aún vigente. Si existe una restricción profesional documentada, se registra la discrepancia y se solicita revisión, sin ocultar el estado factual capturado.

### 6.2 Evidencia e imágenes

JPEG, PNG y WebP hasta 5 MB por imagen ya procesada para envío. La app puede convertir fotografías de cámara a un formato admitido y comprimirlas con vista previa; si se pierde legibilidad se pide otra toma. Se valida contenido real y decodificación, no solo extensión. Se elimina metadato de ubicación no necesario. No se aceptan imágenes con contenido ejecutable.

Los objetos S3 son privados. La API autoriza cada acceso y la descarga temporal vence en máximo 5 minutos. Exportar una foto exige permiso equivalente al registro. Cambiar el nombre de una URL no permite consultar otro rancho. Evidencia confirmada se versiona; una sustitución mantiene la anterior según retención. La foto no se elimina por un error de subida de otra.

Nacimiento, compra y publicación completa requieren evidencia; muerte, aislamiento y reintegración no incluyen foto en su formulario. Correcciones aceptan foto o documento pertinente al cambio con justificación si no existe evidencia visual. Campeonatos quedan como observaciones/evidencia genérica de ficha, sin módulo de competencia, puntuación ni certificación en esta versión.

### 6.3 Ingredientes, fórmulas y perfiles de requerimiento

El módulo permite gestionar datos y comparar fórmulas. No incluye diagnóstico ni receta generada sin profesional. Mantiene versiones de ingrediente, análisis y precio aunque no exista bitácora diaria de dieta realmente consumida.

Un ingrediente contiene nombre, unidad de compra, conversión documentada a kg, precio MXN/kg de alimento tal como se suministra, fracción de materia seca, análisis de nutrientes con unidades/base, fecha, fuente y responsable. Un dato ausente queda desconocido. El veterinario competente o asesor de nutrición designado valida análisis y perfiles; el dueño gestiona existencia, precios y borradores sin certificarlos clínicamente.

La fórmula tiene nombre, versión, lista de ingredientes, proporciones, base de cálculo, perfil destino, cantidad diaria propuesta por animal, vigencia, autor y validador. Las fracciones tal como se suministra suman 1 con tolerancia numérica 0.000001. Se rechazan cantidades negativas o un total distinto fuera de esa tolerancia. La versión aprobada queda inmutable; se crea otra para modificarla.

Un perfil de requerimientos identifica especie, categoría, peso/condición y situación fisiológica aplicables; nutrientes y límites mínimos/máximos, restricciones de ingredientes, fuente, unidades, versión y vigencia. No se predeterminan porcentajes de proteína, energía o cantidad de alimento como adecuados para todo ovino. Sin perfil y análisis suficientes el resultado es No evaluable; no “cumple” por validar solo lo que tiene datos. La distinción entre materia seca y alimento tal como se suministra sigue la base de formulación declarada. [S-07]

Cálculo técnico de composición:
- Para fracción fresca x de cada ingrediente, materia seca d, proteína p en g/kg de materia seca y energía e en MJ/kg de materia seca: D = suma(x × d).
- Proteína de la mezcla en g/kg de materia seca = suma(x × d × p) / D.
- Energía en MJ/kg de materia seca = suma(x × d × e) / D.
- Costo por kg fresco = suma(x × precio por kg fresco).
- Si D es cero, falta un nutriente obligatorio o la base no es comparable, no se calcula un cumplimiento.
- Una sustitución conserva y muestra la versión anterior, resultados, restricciones incumplidas y costo. Aprobación profesional solo si todas las restricciones del perfil aplicable están evaluadas y el profesional la valida.

Ejemplo exclusivamente sintético para pruebas de software, no dieta para animales: A tiene d=0.90, p=100, e=10, precio=6; B tiene d=0.90, p=200, e=12, precio=10. Con 60% A y 40% B, D=0.90, proteína=140 g/kg MS, energía=10.8 MJ/kg MS y costo=7.60 MXN/kg fresco. Un perfil ficticio que exige proteína entre 130–160 y energía entre 10.5–11.5 produce cumplimiento aritmético de esas dos condiciones, sin acreditación nutricional real.

Si B se cambia por C con d=0.90, p=150, e=11 y precio=8, proteína=120, energía=10.4 y costo=6.80: incumple ambas condiciones del perfil ficticio. Una fórmula 60% A + 50% B se rechaza por sumar 110%. Una fórmula sin análisis de un nutriente exigido es No evaluable. Los ejemplos no sustituyen los perfiles y casos aprobados para el rancho real.

La asignación de dieta respeta etapa y condición, con posibilidad de ajuste individual por personas autorizadas. Si varias condiciones compiten y no hay perfil combinado validado, se solicita revisión; no se suman recomendaciones independientes. Un cambio clínico conserva la dieta anterior identificada como pendiente de reevaluación hasta asignar otra; no se inventa una nueva dosis de alimento.

### 6.4 Destete y avisos

Duración inicial de referencia: 75 días desde nacimiento. Dueño o encargado con permiso de configuración puede modificarla para su rancho, con motivo y versión. Se aplica por defecto a nacimientos futuros. Para crías existentes se muestra una vista previa de nuevas fechas y solo se actualizan mediante confirmación expresa; nunca se cambia un destete ya realizado.

Aviso dentro de la app 7 días antes, en la fecha prevista y después como pendiente; notificación del dispositivo opcional si el usuario la habilita. La ausencia de notificación no cambia el estado. Reciben dueño y trabajadores encargados con permisos; se puede silenciar un aviso sin registrar un destete ficticio.

Al confirmar se registra animal, fecha real, peso conocido o falta de medición justificada, destino/corral y responsable. Se puede destetar una parte del parto; se actualizan solo esas crías. La madre conserva el ciclo con crías lactantes hasta terminar las activas. Si falta una dieta validada para la nueva etapa se permite el evento y se muestra revisión nutricional pendiente.

<a id="movimientos"></a>

## 7. Conservación, bajas, ventas y transferencias

[Flujo de transferencia](../diagramas/04_actividades.md#flujo-transferencia) y [estados del movimiento](../diagramas/07_estados.md#estado-transferencia).

[Casos de uso de traslados y bajas](../diagramas/03_casos_de_uso.md#movimientos-y-bajas).

### 7.1 Conservación y privacidad

No hay eliminación general de fichas. Los hechos erróneos ya guardados se anulan o corrigen con rastro; los borradores sin confirmar sí pueden descartarse. Las fichas de animales muertos, vendidos o transferidos conservan identidad, eventos y genealogía con acceso acotado.

Política inicial de producto, sujeta a la evaluación jurídica de puesta en servicio, sin presentarla como un plazo legal universal:

| Información | Conservación y tratamiento |
|---|---|
| Historia animal y auditoría de negocio | Durante la operación del rancho y al menos 5 años tras su cierre definitivo; después se revisa archivo/disociación. Las referencias genealógicas necesarias para descendientes se preservan sin datos personales innecesarios |
| Datos de contacto de cuentas | Mientras exista finalidad activa; al cancelar se bloquean y tramitan supresión/disociación según caso y obligaciones documentadas |
| Auditoría de acceso y seguridad | 180 días disponibles para investigación; acceso de operación restringido |
| Documentos de evidencia | Mismo plazo y permiso del hecho respaldado; no pueden permanecer públicos por desvincularlos de una pantalla |
| Recuperación/verificación | Secretos con vigencia propia; no se conservan códigos en texto ni se incluyen en historial de negocio |
| Borradores descartados y archivos temporales | Eliminación al descartar; temporales huérfanos como máximo 7 días |
| Copias de respaldo | Rotación de 35 días; una solicitud de eliminación se registra para reaplicarla si se restaura una copia anterior |

El registro de cambios no puede editarse por quienes lo consultan. Se conserva dato anterior/nuevo, acción, causa, actor, fecha efectiva, fecha de servidor, ámbito y referencia de resolución. Los historiales de campos restringidos mantienen su protección. Los registros técnicos no contienen contraseñas, secretos, tokens o fotografías completas. La protección y retención de bitácoras sigue el principio de registrar lo necesario, controlar lectura y definir su disposición. [S-08]

La retirada de un usuario elimina sus copias locales tras entregar pendientes anteriores válidos, según 4.3; no borra la historia central del rancho. La cancelación de una cuenta no elimina animales de otros usuarios. El autor puede conservar una referencia disociada cuando sea necesario preservar la trazabilidad.

Una asociación que pierde afiliación deja de recibir hechos nuevos. Solo conserva un expediente congelado de lo efectivamente compartido y tramitado durante el vínculo, para la finalidad informada, hasta el plazo de archivo aplicable; no acceso vivo perpetuo al rancho. Vencido el plazo o extinguida la finalidad se revisa eliminación/disociación. No se muestran datos añadidos o modificados después de salir. Si un productor conserva copia de un trámite, no adquiere acceso a datos institucionales de terceros.

Antes de recabar datos reales se identifica la entidad operadora, el responsable de cada tratamiento, finalidades, medios de contacto, transferencias necesarias y atención de derechos de acceso, rectificación, cancelación y oposición. La retención no anula esos derechos. Se ofrece solicitud verificable desde la cuenta o soporte, con acuse y seguimiento; revisión jurídica determina excepciones justificadas y plazos aplicables. No se publican credenciales o documentos personales en las ofertas. [S-09]

<a id="privacidad-doc007"></a>

#### 7.1.1 DOC-007 — Preparación de la revisión de privacidad

**Base de revisión:** 19 de noviembre de 2026. **Estado:** preparación documental cerrada con pendientes institucionales, sin aprobación jurídica ni autorización para recabar datos reales. La [ficha de cierre documental/G-03](ACEPTACION.md#coordinacion-doc007) conserva dependencia, asociaciones concretas, responsables, contactos y revisión **por definir**. Esos pendientes se completarán para el uso real; no mantienen abierta la redacción de esta preparación. Los perfiles de la aplicación no designan por sí mismos al responsable legal del tratamiento.

**Participación institucional prevista:** Gobierno del Estado de Jalisco y asociaciones de ranchos ovinos. Falta precisar dependencia, asociaciones y sus nombres legales/domicilios, quién decide cada tratamiento, instrumentos de coordinación y contactos de atención/revisión. Esa participación no acredita un convenio firmado ni permite completar el aviso con una responsabilidad legal conjunta que todavía no se haya delimitado.

El inventario siguiente se deriva de las secciones 2, 4, 7, 9 y 12 y del [modelo DOC-003](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003). Describe el diseño previsto; no afirma que los datos se hayan recabado o los controles estén implementados.

| Conjunto y procedencia prevista | Finalidad de producto | Acceso y límite que debe comprobarse |
|---|---|---|
| Cuenta: nombre, teléfono, correo, identidad interna; registro por su titular | Identificar cuenta, verificar canales, recuperar acceso y mantener vínculos | Titular y funciones de soporte autorizadas; sin directorio general. Hash y secretos fuera de respuestas, exportaciones y bitácoras |
| Teléfono de invitación capturado por un dueño o administrador | Localizar al destinatario y tramitar una invitación interna | Solo intervinientes y servicio autorizado; búsqueda exacta con mínima revelación, sin mensajes externos ni acceso antes de aceptar. Revisar información al destinatario y conservación después de caducar |
| Rancho: ubicación descriptiva, dueño y vínculos; dirección/coordenadas opcionales, UPP si existe | Administrar ámbito, pertenencia y afiliación | Usuarios con vínculo y permiso; dirección precisa/coordenadas privadas. Revisar la vinculación de estos datos con personas identificables |
| Ficha animal, genealogía, sanidad y autoría de eventos; captura de usuarios autorizados | Manejo y trazabilidad ovina | Permiso por rancho y campo; genealogía compartida no abre expedientes ajenos. Evaluar datos personales presentes en autoría, notas o adjuntos; sanidad animal no equivale por sí sola a salud humana |
| Asientos, pagos, contrapartes y evidencias económicas | Registro y consulta económica del rancho | Dueño y permisos financieros expresos; no acceso general de la asociación o veterinario. Revisar datos patrimoniales de personas físicas y la base del tratamiento |
| Fotografías, documentos y XLSX aportados por usuarios | Evidencia del hecho e intercambio autorizado | Permiso del hecho, incluidas versiones anteriores y descargas; evitar rostros, identificaciones o contactos ajenos innecesarios. Metadatos oculta en Excel no aporta confidencialidad |
| Afiliación, resoluciones y expediente institucional | Trámites de la asociación durante el vínculo | Administrador/técnico en ámbito asignado; clínica y finanzas adicionales solo con finalidad y concesión expresas. Salida conserva únicamente archivo permitido de lo ya compartido |
| Oferta, municipio aproximado y contacto autorizado por el dueño | Publicación comercial básica | Miembros autorizados inicialmente; salir de ese ámbito exige elección expresa. Sin dirección precisa, teléfonos de trabajadores ni expediente privado |
| Sesión/dispositivo, operaciones, auditoría y registros de seguridad | Autorización, reintentos, trazabilidad y respuesta a incidentes | Cuenta y funciones operativas necesarias; sin secretos ni cuerpos completos privados en logs. El acceso de infraestructura no concede consulta cotidiana de expedientes |
| Copias SQLite/PWA, exportaciones y respaldos PostgreSQL/S3 | Trabajo sin conexión, portabilidad y recuperación | Separación por cuenta/permiso; retiro y caducidad según §4. Las copias exportadas fuera de OviApp requieren instrucciones al receptor, sin prometer borrado remoto |

**Tratamientos y destinatarios por confirmar con la entidad operadora.** Identificar quién decide cada finalidad y quién actúa bajo sus instrucciones en cuentas, ranchos y asociación; no asumir una única figura legal para todas las organizaciones. Registrar destinatario, conjunto de campos, finalidad, fundamento revisado, permiso, plazo y mecanismo de atención de derechos para cada flujo. La transferencia de un animal entre ranchos y la transferencia jurídica de datos personales son conceptos diferentes.

AWS está previsto como proveedor de infraestructura; Oregon/us-west-2 es la región elegida en [DOC-008](ACEPTACION.md#operacion-doc008), sin recursos acreditados. Revisar el instrumento contractual aplicable, accesos de soporte, subcontratación y tratamiento fuera de México antes del uso real. La región no acredita por sí sola la ubicación de todo soporte o procesamiento, ni clasifica automáticamente el flujo como encargo o transferencia. Verificación/recuperación necesita identificar proveedores y datos enviados al concretarse; no se presupone un servicio contratado. La demo académica utiliza datos ficticios, sin enviar expedientes reales a profesores o desarrolladores como sustituto de esta revisión.

#### 7.1.2 Insumos para los avisos y registro de decisiones

No es un aviso listo para publicar. Los campos siguientes deben resolverse en la revisión y convertirse en textos comprensibles para los puntos de captura, sin copiar nombres o canales del operador técnico como si fueran del responsable legal.

Una **solicitud de privacidad** es una petición de la persona sobre sus datos: conocer qué se conserva (acceso), corregirlo (rectificación), pedir su cancelación u oponerse a ciertos tratamientos. En OviApp, ejemplos serían consultar los datos de su cuenta, corregir su correo o solicitar retirar un contacto de una oferta. Se recibe y acredita al solicitante, se determina qué procede y se informa la resolución; no equivale a borrar automáticamente toda la historia del rancho. La función y canal reales de atención siguen por designar. [S-09][S-13]

| Insumo de OviApp | Situación para revisión |
|---|---|
| Nombre/razón social, domicilio y carácter de cada responsable | Participación prevista de Gobierno del Estado de Jalisco y asociaciones ovinas; **dependencia, asociaciones concretas y funciones legales por precisar**. OviApp es el nombre del producto, no sustituye sus identidades |
| Datos utilizados y procedencia | Inventario de §7.1.1; contrastar con formularios, adjuntos, logs y proveedores realmente utilizados |
| Finalidad por dato y necesidad de su captura | Separar cuenta/operación/trámite de publicación opcional de contacto u otros usos; un permiso de rancho no autoriza por sí solo cualquier tratamiento personal |
| Decisión sobre base y manifestación de voluntad | Documentar por finalidad quién decide, supuesto revisado y evidencia necesaria; no tratar la aceptación general del aviso como autorización indiscriminada |
| Destinatarios, infraestructura y ámbito de publicación | Completar los flujos pendientes de §7.1.1, incluidos asociación, profesionales invitados y proveedores |
| Contacto para derechos y seguimiento | **Por definir**; probar recepción y asignar persona responsable. No usar automáticamente el correo registrado para operación AWS |
| Versiones y puntos de presentación | Preparar avisos para registro, invitación/afiliación, carga de evidencia y oferta según corresponda; registrar versión, fecha de presentación y decisiones específicas. Las manifestaciones de voluntad se registran cuando correspondan, separadas de la mera presentación |
| Opciones, cambios y conservación | Indicar cómo gestionar usos opcionales, conocer cambios y solicitar atención; enlazar la política §7.1 y completar el plazo del archivo institucional |

**Referencias para revisión jurídica, consultadas el 19/11/2026.** Si corresponde el régimen de particulares, contrastar avisos con arts. 14–16; consentimiento con 7–9; derechos con 27–33; y destinatarios con 35–36 de la [LFPDPPP](https://www.diputados.gob.mx/LeyesBiblio/pdf/LFPDPPP.pdf). Su art. 31 prevé respuesta en 20 días hábiles y efectividad en los 15 siguientes cuando proceda, con posible ampliación justificada; la revisión debe concretar cómputo y supuestos. Si interviene un sujeto obligado, revisar el régimen de la [LGPDPPSO](https://www.diputados.gob.mx/LeyesBiblio/pdf/LGPDPPSO.pdf) y disposiciones aplicables. La entidad, régimen y canales siguen por definir; no se emite dictamen. [S-09][S-13]

#### 7.1.3 Atención de derechos, disposición y restauración — procedimiento propuesto

Este procedimiento prepara la operación del producto; su responsable, canal, plazos de atención aplicables y ejecución requieren revisión y evidencia. No crea endpoints ni afirma que exista una mesa de atención implementada.

1. **Recibir y acreditar.** Entregar acuse con folio, fecha, derecho/solicitud, datos o ámbitos afectados, medio de respuesta y responsable de seguimiento. Acreditar titular o representación por canal seguro; no solicitar contraseñas, OTP ni documentos públicos. Prever atención aun si la cuenta está cerrada o no puede iniciar sesión.
2. **Localizar y resolver.** Revisar cuenta, contactos, hechos/autoría, adjuntos y versiones, exportaciones vigentes, copias locales, archivo institucional y respaldos aplicables. Registrar decisión, alcance, justificación de lo que se conserva, vencimiento y comunicación al titular. Retirar un vínculo, cancelar cuenta, corregir un hecho y suprimir datos personales son operaciones distintas.
3. **Aplicar con mínimo acceso.** Ejecutar el acceso, rectificación, bloqueo, supresión o disociación que resulte procedente y registrar resultado/fallos. Proteger datos de terceros en las respuestas. La trazabilidad puede conservar referencia técnica disociada; no usar el historial para mantener contactos retirados visibles. Coordinar con receptores identificados cuando corresponda.
4. **Cubrir copias y pendientes.** Invalidar paquetes y accesos según los contratos vigentes; comprobar objetos y versiones S3. Para dispositivos desconectados se aplica §4.3, con ocultamiento al detectar el retiro y entrega restringida de pendientes anteriores válidos antes de purgar. Una cola sin acuse no se trata como temporal huérfano. No prometer eliminación inmediata en un dispositivo sin red o en un XLSX que otro receptor guardó.
5. **Evitar reaparición al restaurar.** Conservar un registro mínimo protegido de decisiones y datos/identidades técnicas afectados, recuperable con las decisiones posteriores al punto restaurado. Ensayar cómo reconciliarlo con el respaldo antes de reabrir acceso: reaplicar disposiciones procedentes, permisos/revocaciones y restricciones de archivo; verificar BD, objetos/versiones y descargas. Si no puede comprobarse esa reconciliación, mantener el conjunto afectado sin exposición y resolver la recuperación. Conservar evidencia del antes/después sin volver a copiar el dato retirado en el acta.

Los plazos de producto siguen en §7.1 y su [traducción lógica DOC-003](../arquitectura/MODELO_DE_DATOS.md#conservacion-doc003): no se sustituyen por un plazo general de privacidad. **Falta concretar** el plazo y la justificación del archivo institucional tras desafiliación, disposición de invitaciones caducadas y conservación de expedientes de atención/registro de disposiciones, sin inventar duraciones. Un ID sustituido por otro, manteniendo una correspondencia accesible, no basta para demostrar disociación.

La revisión y ensayos se vinculan a [DOC-007/G-03](ACEPTACION.md#coordinacion-doc007). Los escenarios A-03 y A-23 mantienen sus identificadores; restauración también aporta evidencia a A-30/G-04.

<a id="avisos-doc007"></a>

#### 7.1.4 Borradores de avisos para revisión — DOC-007 v0.1

**Uso del borrador:** los textos siguientes describen el producto previsto. No deben publicarse ni mostrarse como avisos vigentes hasta resolver los campos `POR DEFINIR`, contrastarlos con el tratamiento real y registrar aprobación en [G-03](ACEPTACION.md#coordinacion-doc007). No se designa al operador técnico como responsable legal, ni se elige un régimen jurídico sin identificar a las entidades. La revisión de S-09/S-13 determina la modalidad y contenido definitivos. Si los tratamientos tienen responsables distintos, adaptar los avisos de cada uno.

**Datos que deben sustituirse antes de publicación:** `RESPONSABLE LEGAL`, `DOMICILIO`, `CANAL DE PRIVACIDAD`, `PERSONA/FUNCIÓN DE ATENCIÓN`, `DESTINATARIOS Y BASE REVISADA`, `PLAZOS ESPECÍFICOS`, `URL DEL AVISO INTEGRAL`, `MEDIO DE COMUNICAR CAMBIOS`, `VERSIÓN/FECHA DE VIGENCIA`. Todos permanecen **POR DEFINIR**. No representan contactos, aprobaciones o servicios existentes.

**A. Texto breve para registro — borrador de contenido.**

> `RESPONSABLE LEGAL — POR DEFINIR`, con domicilio en `DOMICILIO — POR DEFINIR`, prevé tratar tu nombre, teléfono, correo, datos de cuenta y actividad necesaria para gestionar tu acceso a OviApp y los ranchos a los que te vincules. Los datos de rancho, registros y adjuntos se utilizan en las funciones que actives, con permisos por ámbito. La publicación de tu contacto y otros usos opcionales requieren una decisión específica. Consulta datos, finalidades, opciones y atención de privacidad en `URL DEL AVISO INTEGRAL — POR DEFINIR`; el canal de atención será `CANAL DE PRIVACIDAD — POR DEFINIR`.

El texto A no sustituye la modalidad legal que resulte aplicable. Debe permitir consultar el integral antes de enviar datos. No usar una casilla general para dar por autorizadas finanzas personales, divulgación de contactos o compartición institucional adicional.

**B. Texto integral de producto — borrador para revisión y adaptación.**

> **Responsable y contacto.** `RESPONSABLE LEGAL — POR DEFINIR`, con domicilio en `DOMICILIO — POR DEFINIR`, deberá identificar los tratamientos de OviApp bajo su responsabilidad. Las solicitudes de privacidad serán atendidas por `PERSONA/FUNCIÓN DE ATENCIÓN — POR DEFINIR`, mediante `CANAL DE PRIVACIDAD — POR DEFINIR`. OviApp es el nombre del producto; la titularidad de una cuenta técnica o el perfil de dueño de rancho no sustituyen esta identificación.
>
> **Información y procedencia.** El diseño contempla nombre, teléfono, correo y datos de cuenta; vínculos y permisos; datos del rancho y ubicación; registros ovinos y su autoría; fotografías/documentos; y, si se utiliza el módulo correspondiente con permisos, información económica. También contempla registros de sesión, sincronización y seguridad. Los datos se aportan al registrarse, capturar o importar; un usuario autorizado puede ingresar un teléfono para invitar a otra persona. La revisión de formularios y proveedores debe concretar el inventario real de §7.1.1 y la clasificación que corresponda.
>
> **Finalidades del servicio.** Gestionar cuentas y acceso, recuperar cuentas, administrar ranchos y vínculos, registrar hechos ovinos, tramitar afiliaciones y correcciones, consultar información autorizada, preparar intercambios y sostener trazabilidad, seguridad y recuperación. El módulo financiero y los trámites institucionales conservan sus permisos específicos. Deben revisarse la necesidad y base de cada tratamiento antes de activarlo con datos reales.
>
> **Usos opcionales y compartición.** Publicar una oferta o mostrar un medio de contacto requiere la elección prevista para esa función; no hace público el expediente. Una afiliación comparte el expediente informado y no concede automáticamente acceso clínico o financiero. Profesionales invitados solo reciben el ámbito autorizado. Los destinatarios reales, finalidades y bases revisadas se completarán en `DESTINATARIOS Y BASE REVISADA — POR DEFINIR`. No se presupone venta de bases, publicidad adicional, uso para entrenar modelos ni nuevos destinatarios por aceptar este borrador.
>
> **Infraestructura y copias.** El diseño utiliza AWS, con Oregon/us-west-2 como región elegida, y descargas protegidas para trabajo sin conexión. Deben identificarse y revisar los acuerdos del proveedor y cualquier otro servicio que llegue a utilizarse. Una exportación guardada por su receptor queda fuera del mecanismo de retiro remoto de la app; debe manejarse conforme a su finalidad y restricciones de acceso. Un dispositivo sin red detectará el retiro de acceso al reconectar o vencer la autorización prevista.
>
> **Conservación y solicitudes.** Los plazos iniciales de producto se describen en §7.1; requieren revisión y completar `PLAZOS ESPECÍFICOS — POR DEFINIR`. Cancelar una cuenta o desafiliar un rancho no implica borrar los hechos de otros usuarios. Una solicitud de acceso, rectificación, cancelación, oposición o gestión de usos opcionales deberá recibirse por el canal de privacidad, con acuse, acreditación segura y seguimiento, incluso sin cuenta activa. La resolución precisará alcance, respuesta y conservación justificada; una disposición procedente deberá considerarse al restaurar respaldos.
>
> **Versiones y cambios.** El aviso aprobado se consultará en `URL DEL AVISO INTEGRAL — POR DEFINIR`, con `VERSIÓN/FECHA DE VIGENCIA — POR DEFINIR`. Los cambios se comunicarán por `MEDIO DE COMUNICAR CAMBIOS — POR DEFINIR`. Los cambios de finalidad o destinatarios deben revisarse antes de aplicarse, registrando las decisiones que correspondan.

**C. Presentación contextual prevista.** Son mensajes funcionales complementarios; no reemplazan el aviso revisado ni autorizaciones requeridas:

| Punto | Mensaje y decisión que debe acompañar al flujo |
|---|---|
| Invitación | Explicar que el teléfono se usa para una invitación interna; mostrar al destinatario la información de tratamiento correspondiente antes de aceptar. No enviar invitaciones externas ni revelar un directorio de personas |
| Afiliación | Mostrar asociación, secciones compartidas, finalidad y condiciones versionadas antes de solicitarla; clínica/finanzas adicionales requieren su concesión expresa. Informar la existencia y disposición del archivo tras la salida |
| Evidencia/XLSX | Explicar quién puede consultar el hecho; pedir únicamente contenido necesario y evitar documentos/contactos ajenos. Advertir que ocultar Metadatos no cifra un Excel |
| Oferta/contacto | Mostrar el contenido y ámbito de publicación; permitir elegir el medio autorizado. No incluir dirección precisa, teléfono de trabajadores o notas privadas |
| Descarga offline/exportación | Explicar qué se copia, fecha/caducidad, protección del dispositivo y diferencia entre retirar una descarga y eliminar información central. No prometer control remoto de una copia exportada |

<a id="revision-plazos-doc007"></a>

#### 7.1.5 Resolución de plazos y expediente de atención

La política ya definida de §7.1 y DOC-003 se conserva. Para los conjuntos sin duración fijada se requiere una decisión específica; hasta aprobarla no se habilita la captura real que dependa de ese tratamiento. No se asigna una duración legal ficticia para cerrar el documento.

| Decisión pendiente | Regla que debe quedar documentada antes de uso real |
|---|---|
| Archivo de asociación tras la desafiliación | Finalidad y conjunto efectivamente compartido, fecha de congelamiento, regla de inicio y duración de conservación, motivo revisado, actores que pueden leer y disposición al vencer. Ninguna regla concede acceso vivo posterior |
| Invitaciones vencidas/canceladas/rechazadas | Separar vigencia de invitación (7 días, §2.1) de conservación de teléfono y rastro mínimo. Fijar necesidad, duración y limpieza; no asumir que caducar equivale a conservar indefinidamente o a borrar todo el rastro |
| Expedientes de derechos y acreditaciones | Fijar la evidencia mínima necesaria, acceso restringido, periodo de conservación y disposición. Separar documentos de acreditación del expediente de negocio y evitar duplicarlos en logs |
| Registro de disposiciones/revocaciones para recuperación | Definir cómo recuperar las decisiones posteriores al punto restaurado y cuánto tiempo se necesitan para cubrir las copias que todavía pueden restaurarse. No guardar el dato retirado como contenido del registro; ensayar reconciliación antes de reabrir acceso |

El expediente de una solicitud contendrá: folio, versión del aviso/régimen revisado, fecha/canal, identidad acreditada o estado de revisión, derecho o petición, conjuntos afectados, responsable de seguimiento, vencimientos calculados, resolución y su justificación, comunicación, acciones ejecutadas/fallidas, receptores a coordinar y fecha de cierre. Los datos de acreditación se manejan por el canal protegido aprobado, no en el repositorio.

La ficha de resolución indicará, para cada dato conservado, finalidad y razón específica, acceso, vencimiento o revisión y responsable. La decisión sobre copias/restauración se vincula al ensayo de §7.1.3. El cierre de la preparación documental conserva contacto y revisión jurídica por definir; sin su resolución/evidencia no se acredita G-03 ni se convierte este borrador en aviso vigente.

### 7.2 Mortalidad y anulación

Registro de muerte: animal, fecha efectiva y responsable obligatorios; causa conocida o Pendiente, sin fotografía. Se conserva hora conocida si existe; si solo se sabe la fecha, se identifica esa precisión. El estado deja de ser vivo desde el hecho y se mantiene en historia y genealogía. No se sustituye su fecha por el día que llegó la sincronización.

Capturan dueño, trabajador o veterinario con permiso y ámbito. Completar causa después conserva el cambio y no hace reaparecer al animal. En ranchos afiliados, corrección de fecha/causa y anulación se solicitan a asociación y las resuelve administrador/técnico dentro de su ámbito; en independientes las realiza dueño o trabajador con permiso de corrección. La opinión veterinaria puede respaldar el motivo sin conceder resolución institucional.

La anulación por registro equivocado exige motivo, referencia de muerte y versión; devuelve el animal a su situación válida anterior si no existen movimientos incompatibles. Con una salida posterior o muerte ya anulada, se muestra conflicto para resolución; no se suman animales por repetir el botón. Queda la muerte original marcada anulada y su autor/resolutor. Una muerte real no se borra para mejorar indicadores.

Una corrección retroactiva recalcula inventario e indicadores de los periodos afectados y genera aviso a responsables de cierres; no modifica automáticamente documentos financieros o informes ya emitidos sin una versión de rectificación.

### 7.3 Otras salidas

Se registran venta externa, transferencia, donación, sacrificio y extravío. Datos comunes: animal/lote exacto, fecha efectiva, motivo, responsable y documentación disponible. Sacrificio registra destino y evidencia documental cuando proceda; no exige foto del animal muerto. Extravío tiene Reportado, Recuperado o Cierre, con fechas y responsable. Se muestra separado del stock disponible para movimiento, sin contabilizarlo automáticamente como muerto.

Una salida errónea se rectifica con autoridad de movimiento y auditoría. Una venta ya aceptada por otro dueño no se deshace unilateralmente: requiere devolución o rectificación de ambas partes, sin borrar los periodos anteriores. Muerte o sacrificio reales son estados terminales del inventario vivo; solo una anulación por error documentado puede revertirlos.

La venta a un comprador sin cuenta registra destinatario externo mínimo y la salida. No crea una cuenta, una UPP ni una firma de aceptación ficticias. Si el animal se incorpora más adelante a OviApp, se vincula a su identidad anterior cuando el nuevo dueño acredita la relación y los permisos, en vez de duplicar SINIIGA o inventar genealogía.

### 7.4 Transferencia entre ranchos

Un trabajador con permiso puede preparar un borrador; un dueño del origen confirma. El dueño del destino acepta. Se verifica identidad del animal, pertenencia actual, destino, folios propuestos, fecha de entrega, motivo, estado sanitario/alertas y evidencias necesarias. Estar afiliados a la misma asociación no permite mover animales entre ranchos sin aceptación.

Estados: Borrador, Pendiente de aceptación, Aceptada, Rechazada, Cancelada y Caducada. La pendiente vence a los 7 días; no saca el animal del inventario y reserva su movimiento para evitar dos transferencias simultáneas. Se puede cancelar antes de aceptar. La falta de aceptación no se interpreta como recepción.

La aceptación se realiza en línea. Cambia el periodo de pertenencia de origen a destino de forma atómica y una sola vez. La fecha efectiva de entrega se acuerda y registra; no puede quedar en el futuro si se declara concluida. Un hecho pasado se admite con justificación y comprobación de que no cruza eventos incompatibles; si requiere reconstruir propietarios o registros posteriores pasa a revisión.

Se conserva identidad global del animal y folios históricos. En destino se solicita folio único; una colisión impide confirmar hasta elegir otro, sin cambiar folio de un animal ya existente allí. Un lote se muestra con todas sus excepciones antes de aceptar; la confirmación de ese lote es atómica. Para aceptar solo algunos se crea una lista reducida explícita, sin declarar transferidos los demás.

El comprador accede al historial propio del animal necesario para su manejo y genealogía, respetando datos personales y financieros ajenos. El vendedor conserva copia histórica hasta la fecha efectiva de salida, sin eventos privados posteriores. Las correcciones autorizadas de un hecho anterior se notifican a las partes con ámbito histórico pertinente y quedan versionadas.

El sistema muestra los avisos sanitarios y la documentación aportada. Registrar la transferencia no expide un certificado de movilización, no confirma cumplimiento normativo y no sustituye trámites ante la autoridad. Los procedimientos de identificación y movilización son externos al software. [S-05]

<a id="economia"></a>

## 8. Indicadores y finanzas

[Flujo de cierre financiero](../diagramas/04_actividades.md#flujo-cierre) y [ER de finanzas](../diagramas/02_entidad_relacion.md#er-finanzas).

[Casos de uso de finanzas](../diagramas/03_casos_de_uso.md#finanzas-y-cierre) e [indicadores](../diagramas/03_casos_de_uso.md#indicadores-y-reportes).

### 8.1 Indicadores comprometidos

Todos muestran rancho, periodo/cohorte, fecha de corte, fórmula, numerador, denominador, versión y calidad de datos. No se comparan ranchos usando poblaciones o periodos distintos sin advertencia. “Sin datos” no se convierte en cero. Las correcciones tardías producen una nueva versión del resultado.

| Indicador | Fórmula y población | Ejemplo sintético esperado |
|---|---|---|
| Inventario vivo al corte | Identidades activas cuya entrada efectiva es anterior o igual al corte y sin muerte/salida efectiva anterior o igual | Inicio 100 + 10 nacidos vivos + 5 compras − 2 muertes − 3 salidas = 110; operaciones anuladas no cuentan |
| Preñez por campaña | 100 × hembras con gestación confirmada / hembras únicas expuestas de la campaña, con fecha de diagnóstico de corte y cobertura visible | 8 de 10 = 80%; 2 sin diagnóstico se muestran, no se declaran negativas |
| Parto por gestación confirmada | 100 × episodios de gestación que concluyeron en parto / episodios confirmados de una cohorte con seguimiento concluido | 7 partos de 8 episodios concluidos = 87.50% |
| Prolificidad | Total de crías nacidas, vivas y mortinatas identificadas, / partos válidos del periodo | 11 nacidas en 7 partos = 1.57 crías/parto |
| Mortinatalidad | 100 × mortinatos / total de crías nacidas en los partos de la cohorte | 1 de 11 = 9.09% |
| Mortalidad de nacidos vivos antes del destete | 100 × crías nacidas vivas fallecidas antes de su destete / nacidos vivos de la cohorte; se indica si queda seguimiento abierto | 1 de 10 = 10%; si alguna sigue lactante, resultado provisional |
| Mortalidad general del periodo | 100 × animales que murieron vivos durante el periodo / identidades distintas que estuvieron vivas en el rancho en algún momento del periodo | 2 de 115 en riesgo = 1.74%; salidas no son muertes |
| Ganancia diaria de peso | (Peso posterior − peso anterior) / días reales entre mediciones del mismo animal | (30 − 10)/100 = 0.20 kg/día; fechas iguales: No calculable |
| Tasa de destete por cohorte | 100 × crías destetadas / nacidos vivos del conjunto, con cierre/seguimiento visible | 9 de 10 = 90% |
| Saldo de caja del periodo | Ingresos cobrados − egresos pagados en MXN | 10,000 − 4,700 = 5,300 MXN; no se llama utilidad neta |
| Costo alimentario previsto | Cantidad diaria planificada × precio vigente de fórmula × animales × días | 2 kg × 7.60 × 10 × 5 = 760 MXN previstos, no consumo comprobado |

Los ejemplos son conjuntos independientes salvo cuando se expresa una misma cohorte. En preñez se muestra cobertura diagnóstica; no se infiere infertilidad de un dato faltante. En tasas de seguimiento inconcluso se muestra Provisional. No se atribuye a una fecha de corte una gestación o destete ocurrido después.

El [cotejo con F-11](#revision-excel-f11) distingue estas métricas de las razones por oveja expuesta y de los supuestos de proyección del libro; no se cambian denominadores para igualar un rótulo del Excel.

Porcentajes a 2 decimales; valores base se calculan sin redondeos intermedios. Un denominador cero produce No calculable y explica la causa. Valores negativos de ganancia pueden ser un dato real o error y se marcan para revisión; no se fuerzan a cero. No se calcula duración o costo por kg de ganancia sin los datos de entrada completos. La definición de estos indicadores es administrativa y debe cotejarse con el programa de la asociación antes de utilizarlos como evaluación oficial.

### 8.2 Registro económico

Moneda inicial MXN. Montos con hasta 2 decimales; cantidades y costos unitarios conservan precisión suficiente y el total de línea se redondea a centavos mediante mitad hacia arriba. No se suman monedas distintas ni se presenta conversión de cambio inventada.

Modelo inicial de caja administrativa: se registran cobros y pagos efectivamente realizados, fecha, categoría, descripción, importe, responsable, contraparte mínima y comprobante opcional. Una obligación pendiente se muestra como compromiso, sin contarse cobrada/pagada. Fecha del hecho y fecha de pago son distintas cuando corresponda.

El periodo de origen del Asiento corresponde a fecha_hecho; cada Pago se imputa al periodo de su fecha_pago en el mismo rancho. Por ejemplo, un compromiso de enero liquidado en febrero aparece pendiente al corte de enero y afecta caja en febrero. El cierre de enero no impide registrar el pago real de febrero ni autoriza reescribir el informe de enero. Un pago retroactivo dentro de un periodo ya cerrado sigue la ruta de ajuste/reapertura de 8.3. La liquidación actual del compromiso y el saldo a un corte histórico se calculan con los pagos que corresponden a cada fecha.


Categorías iniciales de ingreso: venta de animales, venta de productos, servicios, apoyos y otros identificados. Egresos: alimentación, compra de animales, medicamentos/sanidad, mano de obra, transporte, mantenimiento, servicios e inversión/equipo. Se distingue inversión de gasto operativo en reportes; sin depreciación validada no se denomina utilidad contable.

Cada asiento pertenece a un rancho y puede referir animal, lote, movimiento y periodo. Reparto compartido: directo por animal/lote cuando se conoce o proporcional a animal-día elegible del periodo; se guarda criterio y versión. Los centavos residuales se asignan de forma determinista y el reparto debe sumar el total original. Un reparto no crea egresos duplicados.

Dueño y encargado con permiso financiero capturan; un trabajador ordinario o veterinario no recibe acceso automático. Administrador/técnico de asociación solo accede si existe una finalidad y concesión financiera expresa. La vista de un animal transferido no muestra cuentas privadas de otros propietarios.

Ejemplo de caja: ingreso cobrado 10,000; alimentación 3,000, medicamentos 500, transporte 200 y mano de obra 1,000: egreso 4,700 y saldo 5,300. Compra de equipo se muestra aparte y también afecta caja al pagarse, sin mezclarse silenciosamente con margen operativo.

Los precios y fórmulas nutricionales conservan sus versiones. Sin bitácora de consumo real, alimento planificado es presupuesto; gasto observado proviene de pagos registrados. No se presenta un costo previsto como alimento consumido ni como utilidad neta.

### 8.3 Cierre y corrección financiera

Periodos mensuales con borrador, preparación y revisión por el encargado habilitado, y cierre por un dueño autorizado en línea. Un periodo cerrado no se sobrescribe: se realiza ajuste compensatorio con motivo y referencia, o reapertura autorizada y versionada por el dueño. Asociación no puede reabrir finanzas privadas por aprobar un nacimiento.

Un reintento no duplica un asiento. La venta puede proponer un ingreso enlazado, pero solo se contabiliza como cobrado cuando se confirma importe y pago; una transferencia interna sin dinero no crea ingreso o gasto. Anular una venta o una muerte no borra automáticamente pagos ya ocurridos: se revisan o compensan por separado.

Los reportes muestran alcance de costos, partidas sin clasificar y pagos pendientes. No se emiten CFDI, dictámenes tributarios ni estados financieros certificados. La integración contable o fiscal externa queda fuera de esta versión.

<a id="excel"></a>

## 9. Excel y portabilidad

[Casos de uso de intercambio XLSX](../diagramas/03_casos_de_uso.md#intercambio-xlsx) y [flujo de importación](../diagramas/04_actividades.md#flujo-xlsx).

### 9.1 Plantilla propia y límites

Importación y exportación incluidas, mediante XLSX sin macros y plantilla OviApp v1. Al 17 de noviembre de 2026 está disponible F-11, Proyeccion_Produccion_Ovinos.xlsx, revisado en 9.3 como referencia de proyección agregada y comparación por ciclo. La Sábana individual continúa sin recibirse; tampoco se acredita que F-11 reproduzca una versión histórica específica de la asociación. La recepción de F-11 sustituye la afirmación anterior de ausencia de un libro de proyección, pero no acredita compatibilidad exacta de importación, columnas, fórmulas o resultados. Se conserva la plantilla propia y no se atribuye a una asociación o a los PDF.

Cada libro incluye Metadatos: versión de plantilla, rancho, fecha de corte, zona horaria, usuario exportador y condición de copia. Las fechas se intercambian en formato ISO AAAA-MM-DD; fechas/horas con zona explícita. Identificadores y teléfonos son texto para conservar ceros. Importes y pesos son números, no fórmulas ejecutables. Celdas que comiencen como fórmulas se exportan como texto cuando son datos de usuario.

| Hoja | Columnas de la versión 1 | Campos obligatorios al importar |
|---|---|---|
| Animales | id_oviapp, id_externo, folio, sexo, raza_codigo, color_codigo, motivo_ingreso, fecha_ingreso, fecha_nacimiento, edad_anios, edad_meses, fecha_estimacion, madre_id_o_ref, padre_id_o_ref, certeza_filiacion, arete, siniiga, chip, criador_ref, propietario_ref, estado_registro | id_externo estable, folio, motivo y fecha de ingreso; datos de ficha completa o provisionalidad explícita. Registro de nacimiento entra por el flujo de partos, no creando madres/crías sueltas sin evento |
| Partos | id_externo, madre_ref, gestacion_ref, fecha_parto, crias_refs, nacidos_vivos, mortinatos, motivo_historico, evidencia_ref | Identidad externa, madre, fecha, fichas referidas y conteo coherente; extemporáneos afiliados quedan para revisión |
| Pesos | id_externo, animal_ref, fecha_medicion, peso_kg, hito, responsable_ref | Todos salvo hito si es pesaje ordinario; valor positivo y fecha válida |
| Sanidad | id_externo, animal_ref, fecha_aplicacion, producto_ref, version_producto, cantidad, unidad, via, responsable_ref, motivo, proxima_fecha | Todos salvo próxima fecha; una fila por animal realmente aplicado |
| Finanzas | id_externo, fecha_hecho, fecha_pago, tipo, categoria, descripcion, importe_mxn, contraparte_ref, animal_o_lote_ref, comprobante_ref, estado_pago | Identidad, fecha de hecho, tipo, categoría, descripción, importe y estado; fecha de pago para cobrado/pagado |
| Movimientos | id_oviapp, animal_ref, tipo, fecha_efectiva, origen_ref, destino_ref, estado, responsable_ref | Exportación; una importación no confirma transferencias, ventas o muertes protegidas sin su flujo |
| Catalogos | codigo, nombre, version, vigencia_desde, vigencia_hasta, unidad | Solo lectura para el capturista; actualización por administración autorizada |
| Errores | hoja, fila, campo, codigo, explicacion, severidad, accion_requerida | Resultado de revisión; no se importa como datos |

Las fotos no se incrustan ni se exponen con URL permanente pública. Una referencia de evidencia exige entrega autenticada y comprobación del permiso; si falta, el registro conserva el faltante. El libro ordinario no exporta secretos ni documentos personales del soporte.

### 9.2 Validación, confirmación y repetición

Importación en línea por dueño o encargado autorizado, máximo 10 MB, 5,000 filas de datos y 20 MB descomprimidos; se rechazan macros, enlaces externos, archivos dañados y expansión abusiva. Exportaciones mayores se fragmentan por rango y conservan el corte; no se truncan sin avisar.

La carga primero simula: muestra nuevas filas, actualizaciones, posibles duplicados, datos faltantes y errores por campo. No ejecuta fórmulas, no da por verdadera una filiación y no abre ámbitos por cambiar el rancho en una celda. Referencias deben existir en ese ámbito o proceder de una hoja validada del mismo libro.

Cada importación incluye origen e identidad estable por fila. La repetición de una fila idéntica devuelve el mismo resultado. Una versión distinta pide comparar y confirmar; sin versión o identidad suficiente no actualiza por coincidencia de nombre. SINIIGA duplicado o folio ocupado genera revisión, no fusión automática.

La unidad de confirmación es una fila de evento o un grupo indivisible como parto y sus crías. Se permite aceptar solo unidades válidas después de una confirmación explícita, y se entrega un resumen completo. No se aplica media genealogía o medio parto. Los errores no admitidos conservan explicación sin cambiar datos centrales. Las actualizaciones se sujetan al control de versiones.

Permisos, cierres financieros, correcciones de nacimiento, estados terminales y aceptación de destino siguen siendo obligatorios. Importar no equivale a aprobar. El informe final muestra aciertos, errores, revisiones y acuses; el archivo original queda en expediente de importación durante 30 días y después solo el resumen auditable, salvo evidencia necesaria para un trámite.

Pruebas de intercambio: libro válido de dos animales y tres pesos; libro con folio repetido, fecha inválida, ámbito ajeno y fórmula maliciosa; repetición del libro válido sin duplicados; parto con una ficha inválida sin alta parcial. Los datos son sintéticos y la generación de esos archivos de ensayo corresponde a la implementación/QA, sin afirmar que se recibieron los originales.

La portabilidad de salida incluye identidades, relaciones, historial permitido, catálogos usados y manifiesto de evidencias por vía autenticada. Un cambio de proveedor puede reconstruir los datos sin depender del teléfono del desarrollador. No incluye secretos operativos ni datos de terceros que el solicitante no tenga derecho a obtener.

<a id="revision-excel-f11"></a>

### 9.3 Revisión de F-11 — Proyección de producción ovina

**Fecha de revisión:** 17 de noviembre de 2026. **Fuente:** [Proyeccion_Produccion_Ovinos.xlsx](../fuentes/Proyeccion_Produccion_Ovinos.xlsx). Se conserva el libro sin modificaciones. La revisión compara sus cinco hojas y fórmulas con el SRS; sus supuestos no sustituyen automáticamente decisiones de producto ni acreditan validación veterinaria, contable o de una asociación.

**Contenido observado.** Instrucciones explica el modelo y sus límites; Parámetros contiene rebaño, calendario, reproducción, mortalidad, desecho, pesos, precios y consumos por categoría; Ciclo desarrolla un ciclo completo; Registro contiene ocho filas de captura agregada, con el primer ciclo expresamente marcado como ejemplo; Proyección calcula ocho ciclos con reemplazos y resultados. Es una proyección determinista con parámetros constantes, no una sábana de fichas individuales ni un historial de animales. Las instrucciones declaran orientativos sus valores precargados y permiten cabezas decimales como valores esperados; estos no son conteos del inventario real.

**Diferencias con el SRS y disposición.** Las siguientes ubicaciones son referencias a celdas del libro recibido, no a una plantilla de importación implementada.

| Tema | Evidencia de F-11 | Diferencia y tratamiento en OviApp |
|---|---|---|
| Edad prevista de destete | Parámetros!B13 = 60 días | RF-11 y 6.4 mantienen 75 días iniciales configurables. Es una diferencia de escenario, no evidencia de que una edad sea universalmente correcta. Un escenario basado en el libro conserva explícitamente sus 60 días; no cambia el valor inicial del rancho sin una decisión específica |
| Indicador de partos | Parámetros!B19 representa paridas/preñadas; Ciclo!B48 y Registro!S5 reportan paridas/expuestas | El indicador de 8.1 es parto por gestación confirmada. No son intercambiables: en la fila ejemplo 82/100 = 82.00% por expuestas y 82/86 = 95.35% por preñadas. Mantener nombre, cohorte y denominador visibles si se incorporan ambos |
| Indicador de destete | Ciclo!B50 y Registro!V5 dividen destetadas/expuestas; Ciclo!B51 repite la razón como crías por oveja | La tasa de 8.1 usa destetadas/nacidos vivos. En el ejemplo, 106/100 = 106.00% es productividad por oveja, no supervivencia. 106/120 = 88.33% solo sería comparable con la tasa del SRS si las 120 nacidas fueran vivas y la cohorte fuera la misma. No limitar a 100% la productividad ni reemplazar la tasa de cohorte por ella |
| Mortalidad predestete | Registro!U5 = 1-H5/G5 y no hay columnas separadas de mortinatos, venta/salida o seguimiento abierto | Un faltante de destetadas no demuestra por sí solo una muerte. El SRS conserva muertes registradas de nacidos vivos, mortinatos separados y seguimiento visible. El agregado del libro solo equivale a mortalidad bajo supuestos adicionales de cohorte cerrada y sin otras salidas |
| Ganancia diaria | Registro!X5 usa diferencia de pesos promedio del ciclo dividida por días agregados | El SRS usa dos mediciones fechadas del mismo animal. No identificar la diferencia entre promedios de grupos con el promedio de ganancias individuales sin verificar igual población y fechas |
| Cabezas proyectadas | Ciclo!B26:B38 y Proyección!C10:J23 contienen valores fraccionarios | Son expectativas del modelo, coherentes con Instrucciones!B25. No crear animales fraccionarios ni altas automáticas desde una proyección; el inventario real usa identidades y eventos |
| Resultado económico | Ciclo!B73:B76 y Proyección!C47:K48 consideran ventas previstas menos alimento | Es margen sobre costo de alimento, no saldo de caja ni utilidad neta. El SRS conserva cobros/pagos, otras categorías de costo y alcance visible; los ingresos proyectados no se registran automáticamente como cobrados |
| Alimentación | Parámetros!B44:D50 y Ciclo!E58:G67 separan kg MS, fracción MS y precio por kg TCO | Es compatible con la separación de bases de 6.3. Sirve para presupuestar cantidad TCO = cantidad MS / fracción MS y costo = cantidad TCO por precio. No convierte consumos precargados en raciones profesionalmente validadas ni en consumo observado |
| Horizonte y reemplazos | Proyección!C4:J48; Ciclo!B11; Parámetros!B15 y B22 | Aporta un escenario de ocho ciclos, retención de corderas, espera hasta empadre y prorrateo anual de mortalidad/desecho. Ese horizonte exacto y sus fórmulas no estaban especificados en el SRS. Se conservan como referencia para diseñar proyecciones, sin declarar una función de réplica del libro ya aprobada o implementada |
| Importación individual | Registro!B4:Q12 contiene agregados por ciclo y no identidades por animal | No puede reconstruir madres, crías, filiación, pesos individuales ni autores de eventos. Una futura carga de estos agregados deberá conservar origen y naturaleza histórica agregada, sin fabricar fichas o historias |

**Incoherencias y límites internos del libro que no se deben copiar automáticamente.**

- **Comparación de escalas en el ejemplo:** Parámetros!B6 contiene 10 hembras, mientras Registro!C5 contiene 100 en la fila demostrativa. Registro!AB5 toma 406.4229675 kg de la proyección y AC5 compara los 3757 kg del ejemplo, mostrando 924.41%. No prueba una mejora real del rancho: mezcla escalas y datos demostrativos. Antes de interpretar cumplimiento deben coincidir rancho, ciclo, población inicial y versión del escenario; el primer ejemplo no es una observación de campo.
- **Extensión de ciclos incompleta:** Instrucciones!B27 indica copiar la última columna hacia la derecha. La siguiente columna K ya es Total; Proyección!C10:J10 y Registro!AB5:AB12 usan rangos fijos C:J de ocho ciclos. Copiar sin reorganizar sobrescribe totales y no amplía el rango de comparación. Con el retraso actual de dos ciclos, el ciclo 11 intentaría consultar la posición 9 de un rango de ocho elementos para reemplazos. Se necesita revisar rangos, filas de Registro, totales y gráficos antes de prometer más ciclos.
- **Errores y entradas inválidas:** no hay validaciones de datos declaradas en ninguna hoja. Ciclo divide por hembras, partos, días, ganancia de peso y fracción MS sin proteger todos los denominadores. Algunas fórmulas de Proyección usan `IFERROR(...,0)`, ocultando la causa como cero; Registro mezcla divisiones directas con resultados vacíos ante error. El SRS conserva No calculable y causa visible; cero y ausencia de datos siguen siendo distintos.
- **Cobertura del costo de alimentación:** Ciclo!B26-B28 deja 0.44 hembras esperadas preñadas que no llegan a parto. Las filas 60 y 61 presupuestan durante lactancia solo las inicialmente vacías y las paridas; no explican cómo se alimenta o cuándo sale ese grupo intermedio. Es un límite del modelo a aclarar, no prueba suficiente para asignarle una dieta o corregir el costo sin conocer el supuesto.
- **Espera de reemplazos:** Ciclo!B10 costea recría durante 210 días, hasta la edad de primer empadre, pero B11 y Proyección!E10 incorporan el primer reemplazo en el tercer ciclo. El costo del tiempo adicional entre alcanzar la edad y entrar en ese ciclo no está separado. Se debe explicitar si el presupuesto incluye esa espera y cómo trata cohortes retenidas al final del horizonte.

**Aportes para complementar el diseño, sin cambiar los requisitos existentes por inferencia.** F-11 permite definir un escenario versionado por rancho con población inicial, fecha, duraciones, tasas, pesos, precios y base de alimentación. Permite comparar lo proyectado y lo observado para una misma cohorte y separar productividad por oveja expuesta, tasa de destete por nacidos vivos, costo alimentario por kg y margen alimentario. Antes de convertirlo en un requisito adicional se debe delimitar si OviApp reproducirá el escenario de ocho ciclos o una proyección más acotada; el libro no decide ese alcance por sí solo. Se mantienen las reglas ya definidas de inventario, nutrición, finanzas y privacidad.

**Alcance de la comprobación.** Se inspeccionaron las cinco hojas, 543 fórmulas, nombres definidos, validaciones declaradas y valores guardados. No se encontraron errores de celda guardados ni vínculos a otros libros. Se recalcularon de forma independiente los flujos principales y kg finales de los ocho ciclos y coincidieron con los valores guardados. No se ejecutó Excel ni se recalculó íntegramente el libro en su motor nativo; valores guardados sin errores no prueban funcionamiento con cualquier entrada. Se mantiene pendiente validar escenarios límite y las dos gráficas en Excel si se decide adaptar el archivo. Esta revisión no modifica el original ni certifica el modelo productivo.

<a id="plantilla-doc005"></a>

### 9.4 DOC-005 — Plantilla XLSX v1 y libros de prueba

**Versión materializada:** 1.0, 18 de noviembre de 2026. **Tarea:** [OviDocs #27](https://github.com/OviApp-UAG/OviDocs/issues/27). Los archivos propios están en [intercambio/outputs/doc005-v1](../intercambio/outputs/doc005-v1/Plantilla_OviApp_v1.xlsx). Derivan de §9.1–9.2, [DOC-003](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003) y [DOC-004](ACEPTACION.md#datos-prueba-doc004). No reproducen una Sábana histórica no recibida ni modifican F-11. Su existencia y revisión estructural no acreditan que API-052/WEB-028 o A-21/A-30 estén implementados o aprobados.

#### 9.4.1 Hojas, tipos y uso

Los ocho tipos de hoja de §9.1 y **Metadatos** aparecen en todos los libros, con encabezados en fila 1 y registros desde fila 2, sin títulos intercalados ni celdas combinadas. Se materializan nombres técnicos en snake_case sin tildes, conforme a ADR-008: `crias_refs`, `codigo`, `version`, `explicacion` y `accion_requerida`; la vigencia del catálogo se expresa mediante sus límites `vigencia_desde`/`vigencia_hasta`. No cambian los conceptos funcionales de §9.1. Hojas vacías no aportan unidades ni filas de datos por tener formato. No se reordenan o renombran columnas al importar.

| Tipo | Representación en el libro | Regla de lectura |
|---|---|---|
| UUID, id_externo, folio, arete, SINIIGA, chip y referencias | Texto, con ceros conservados | UUID no concede acceso; identidad externa estable dentro de `origen`/ámbito. `id_oviapp` vacío para altas; no inventar un UUID central desde el cliente |
| Fechas de hechos, ingreso, nacimiento y vigencia | Celda fecha de Excel, visualización `yyyy-mm-dd` | Leer por su tipo/estilo y fecha del libro; no por texto regional ni redondeo de un serial arbitrario. Al serializar a la API conservar fecha ISO sin inventar hora |
| Fecha inválida del caso negativo | Texto literal `2026-02-30` | Rechazar por fecha inexistente; no corregirla a marzo |
| Pesos, dosis, dinero y conteos | Valores numéricos; pesos/dinero con dos decimales, conteos enteros | No calcular una fórmula de celda para obtener el valor importado; aplicar precisión/rangos del dominio |
| Desconocido u opcional no aportado | Celda vacía | No convertir a cero ni dato confirmado. En altas de animales se deriva provisionalidad y faltantes; no se inventa una foto |
| Lista de crías | Texto JSON con array de referencias externas del mismo libro | Resolver todas las referencias y conservar el grupo parto/crías/pesos de nacimiento como unidad indivisible |
| Evidencia | `evidencia_ref`/`comprobante_ref` autorizado o vacío | No incrustar fotos ni enlaces públicos permanentes. Resolver por sesión/permiso, sin tokens en celdas. Vacío conserva el faltante y la provisionalidad aplicable |

Las celdas de `Metadatos.valor` son texto para preservar versiones, UUID e instantes RFC 3339. Sus claves v1 son `version_plantilla` (1.0), `ranch_id`, `fecha_corte`, `zona_horaria`, `usuario_exportador`, `condicion_copia`, `origen`, `version_conjunto`, `fuente_srs` y `fuente_datos`. Las dos últimas identifican referencias documentales públicas; no se descargan al importar ni actúan como evidencias privadas. El corte de ensayo es `2026-11-15T18:00:00Z` y la zona `America/Mexico_City`. `condicion_copia: SINTETICA_QA_NO_OPERATIVA` identifica estos ejemplos; no afirma una exportación realizada desde un servidor. El archivo base técnico conserva vacíos rancho, usuario y origen porque todavía no hay una sesión/rancho real de descarga; **no se entrega así al productor ni se le pide llenarlos**. Los libros de ensayo fijan A, US-A y `DOC005-QA-A-v1`. El actor autenticado prevalece sobre un supuesto usuario exportador y debe estar autorizado en el ámbito solicitado.

**Descarga personalizada, por implementar.** La persona selecciona un rancho y solicita su plantilla con sesión y permiso de importación vigentes. Antes de entregar el XLSX, el servidor completa versión de plantilla, rancho seleccionado, zona del rancho, usuario que descarga, condición de copia y origen estable emitido por el sistema. `fecha_corte` corresponde al corte del conjunto si se descargan datos; en una plantilla vacía registra el instante de emisión como referencia, sin inventar fechas de los eventos que se capturarán después. El origen se conserva al guardar o reimportar el mismo archivo; no se regenera al subirlo. La interfaz no solicita UUID, origen o ajustes de Metadatos al productor. El contexto debe mostrarse de forma comprensible en la pantalla de descarga/importación, con nombre del rancho y fecha, sin obligar a abrir una pestaña técnica.

**Ocultación y protección de uso.** Metadatos se entrega en estado `veryHidden`, con celdas bloqueadas y protección de hoja; también se protege la estructura del libro para impedir mostrar, renombrar o eliminar esa pestaña mediante los controles habituales de Excel. El libro abre en Animales y las hojas de captura conservan sus celdas editables. La personalización se realiza antes de aplicar esas protecciones; la clave de mantenimiento no se distribuye dentro del XLSX ni en el repositorio. Esta protección y ocultación ya se aplican a la plantilla base y a los siete libros de ensayo, sin cambiar sus datos ni fórmulas de prueba. El caso 05 fue preparado con su contexto incorrecto por QA antes de protegerse; sigue comprobando validación del servidor, aunque la interfaz normal de Excel no permita editar esa celda.

**Límite de confidencialidad e integridad.** La ocultación/protección evita exposición casual y modificaciones accidentales en la interfaz normal; **no garantiza que el contenido no pueda extraerse o alterarse** por quien posee el archivo. No se incluyen contraseñas, tokens, claves de firma, credenciales, contactos privados ni datos que el destinatario no esté autorizado a conocer. [Microsoft documenta que proteger hojas o la estructura no constituye seguridad del archivo](https://support.microsoft.com/en-us/excel/protection-and-security-in-excel). La autorización nunca depende de que el XLSX conserve sus bloqueos.

**Validación de la procedencia, por implementar.** Al importar, el servidor resuelve `origen` contra el contexto de emisión registrado y contrasta rancho, versión, corte/zona y usuario exportador original. El origen no funciona como secreto o permiso. Un origen inexistente, metadatos incompletos o discrepancias del contexto emitido se rechazan con explicación accionable, sin aplicar datos. La cuenta que importa debe tener permisos actuales en el rancho; no se confunde con el usuario que descargó originalmente. Compartir un archivo no concede acceso ni obliga a que ambos usuarios sean la misma persona si sus permisos permiten colaborar. El servidor revalida referencias, reglas y permisos en simulación y confirmación, incluso si el archivo fue desprotegido o manipulado. La preparación de QA registra el contexto ficticio `DOC005-QA-A-v1`; no abre una excepción de producción. Ninguna de estas reglas acredita que la descarga o el importador ya estén implementados.

`COMPRA` y `NACIMIENTO` representan los motivos de ingreso de prueba; `PELIBUEY`/`BLANCO` y unidad `kg` se incluyen como catálogo de referencia v1.0, sin permitir que el capturista actualice catálogos centrales mediante ese libro. `PROVISIONAL` expresa la condición de ensayo por foto faltante; el servidor calcula/verifica el estado y los faltantes, sin aceptar una certificación enviada por celda. `NACIMIENTO` en el hito de peso enlaza una medición de cría al parto. Las claves de catálogo de la implementación deberán corresponder a estos conceptos y publicarse coherentemente antes de integrar el importador; la plantilla no afirma que ya existan en un servidor.

#### 9.4.2 Archivos y resultados esperados

| Archivo | Preparación y entrada | Resultado que QA debe comprobar |
|---|---|---|
| [Plantilla_OviApp_v1.xlsx](../intercambio/outputs/doc005-v1/Plantilla_OviApp_v1.xlsx) | Base técnica de nueve hojas, Metadatos oculta/protegida y catálogos; sin animales/eventos | El sistema debe personalizarla antes de entregarla al productor; no se pide completar la pestaña ni se acepta como importación con contexto vacío |
| [01_valido.xlsx](../intercambio/outputs/doc005-v1/01_valido.xlsx) | A/US-A; dos compras de prueba correspondientes a 1111/1112 de DOC-004, folios QA-A-111/112, edad estimada 1 año/0 meses a 2026-11-03; tres pesajes | Previsualizar dos altas provisionales y tres eventos de peso; confirmar explícitamente unidades válidas; fotos siguen pendientes |
| [02_repetido_identico.xlsx](../intercambio/outputs/doc005-v1/02_repetido_identico.xlsx) | Copia byte por byte de 01, mismo origen, IDs, corte y contenido; ejecutar después de 01 sin reiniciar | Mismas identidades/resultados; cero animales y cero pesos adicionales. No deduplicar por nombre o peso coincidente |
| [03_folio_repetido.xlsx](../intercambio/outputs/doc005-v1/03_folio_repetido.xlsx) | La segunda fila propone `qa-a-111` frente a `QA-A-111` de la primera | Detectar colisión normalizada en A; informar filas/folios; no fusionar ni renombrar automáticamente |
| [04_fecha_invalida.xlsx](../intercambio/outputs/doc005-v1/04_fecha_invalida.xlsx) | `Pesos!C3` contiene 2026-02-30 | Error por hoja/fila/campo; esa unidad no se aplica. Otras unidades independientes solo se aceptan mediante selección expresa |
| [05_ambito_ajeno.xlsx](../intercambio/outputs/doc005-v1/05_ambito_ajeno.xlsx) | Sesión de ensayo autorizada **solo en A**; cambia `Metadatos!B3` a B | Rechazar el ámbito antes de aplicar datos, sin revelar fichas de B. La celda no concede permisos ni mueve un animal de rancho |
| [06_formula_no_admitida.xlsx](../intercambio/outputs/doc005-v1/06_formula_no_admitida.xlsx) | `Pesos!D2` es una celda de fórmula `=1+1`, sin enlaces/red/ejecutables; los demás libros no tienen fórmulas | Detectar y rechazar la fórmula como peso importable; no aceptar su resultado almacenado 2 ni ejecutarla en el importador. Es una sonda inocua para el control de fórmulas no admitidas |
| [07_parto_unidad_invalida.xlsx](../intercambio/outputs/doc005-v1/07_parto_unidad_invalida.xlsx) | Madre 6001 en A y gestación ficticia 6009 de esa madre preexistentes en una variante de DOC-004; dos crías referidas por el parto, dos pesos de nacimiento, segundo peso 0 en `Pesos!D3` | Rechazar **todo** el grupo parto/dos crías/pesos: no queda la primera cría, peso o estancia aplicada a medias; permanece la madre preexistente |

En 01, `DOC005-AN-1111` recibe 30 kg el 2026-11-04 y 31 kg el 2026-11-05; `DOC005-AN-1112`, 33 kg el 2026-11-04. Los IDs externos de peso son `DOC005-PESO-001` a `003`; responsable US-W (`U(104)` de DOC-004). La referencia de propietario es US-A (`U(101)`); fotos y progenitores no conocidos permanecen vacíos. Es un subconjunto independiente, no se carga encima del inventario D4-INV completo; los UUID de altas son los que retorne el servidor y se conserva su mapeo.

Los siete casos también están reunidos en [Casos_DOC005_v1.zip](../intercambio/outputs/doc005-v1/Casos_DOC005_v1.zip); el ZIP es solo un paquete de distribución y no se importa directamente. Cada XLSX se ensaya por separado en el orden indicado.

En 07, las referencias externas `DOC005-AN-6003`/`6004` se agrupan mediante `Partos.crias_refs`; las altas son por nacimiento, no por compra. La gestación 6009 es una **variante adicional** aislada, no cambia el caso D4-PARTO original sin gestación conocida. La preparación futura debe establecer esa relación y ámbito antes de ensayar el peso inválido, para que no se oculte el defecto bajo otra referencia inexistente.

#### 9.4.3 Orden de comprobación y evidencia

Usar el entorno aislado con A/US-A y US-W de DOC-004, autorización vigente para importar y referencias/catálogos compatibles. Cada negativo reinicia la base; únicamente 02 conserva el resultado de 01. Validar procedencia emitida, metadatos y ámbito, estructura/tipos, referencias y permisos, agrupación por unidad y reglas de negocio; después presentar simulación y confirmar expresamente. Comprobar además que una descarga precargue el contexto sin intervención del productor, que Metadatos permanezca oculta/protegida y que las capturas puedan editarse. Un ensayo técnico con contexto manipulado o protecciones retiradas debe seguir siendo rechazado por el servidor cuando incumpla sus reglas. `Movimientos` es exportación y `Errores` es resultado: sus filas no se aplican como movimientos o datos nuevos. Sanidad/Finanzas vacías no representan tratamientos o pagos realizados.

Registrar caso, versión de plantilla/conjunto, huella del archivo, actor/ámbito, unidades elegidas, resultado esperado/observado, errores con hoja/fila/campo y acuses/IDs centrales. La revisión estructural de estos libros no ejecuta el importador ni una reconstrucción autorizada. A-21/A-30 quedan pendientes de esas pruebas reales. Aplican límites de 10 MB/5000 filas/20 MB descomprimidos, cifrado/permisos y tratamiento de evidencia de §9.1–9.2; ninguno se evita por usar Excel.

<a id="comercial"></a>

## 12. Publicación comercial y límites

[Casos de uso de oferta comercial](../diagramas/03_casos_de_uso.md#oferta-comercial).

RF-21 permite a un dueño publicar animales activos de su rancho, o delegar preparación a alguien con permiso comercial y confirmación del dueño. La oferta contiene fotos autorizadas, descripción, raza/sexo/edad conocida o aproximada, identificación pública elegida, precio MXN o Precio a consultar y municipio aproximado. Nunca dirección exacta, teléfonos de trabajadores, documentos personales, notas clínicas privadas o datos de otro propietario.

Visibilidad inicial: miembros autorizados de la asociación. Publicación fuera de ese ámbito requiere elección expresa del dueño y revisión de campos; no hace público el expediente. El contacto muestra solo el medio que el dueño autorice, sin enviar mensajes automáticamente.

Estados: Borrador, Publicada, Pausada, Reservada y Cerrada. Reserva comercial no cambia propietario; cierre por venta se vincula al movimiento confirmado. Muerte, sacrificio, salida confirmada o retiro de permiso bloquean nueva publicación y cierran la disponibilidad que ya no sea válida. Se conserva historial de oferta dentro del alcance autorizado.

Negociación, entrega, documentos y pagos ocurren por medios externos. OviApp registra el hecho administrativo y su evidencia, sin procesar dinero, certificar propiedad ni garantizar la condición sanitaria. No hay subasta o negociación automática. Una oferta no puede reutilizar sin consentimiento la foto o datos de un animal transferido.

## Anexo A. Justificación de decisiones de coherencia

La arquitectura se conserva íntegra. Los siguientes ajustes evitan pérdida de información, falsas certificaciones o promesas que un dispositivo desconectado no puede cumplir.

| Tema | Regla de esta revisión | Motivo |
|---|---|---|
| Alcance | Se incluyen también dietas, indicadores, destete configurable, Excel, finanzas, ventas y transferencias | El producto cubre la administración completa; la demostración académica no define por sí sola una fecha de lanzamiento comercial |
| Cría sobrante durante captura | Cancelar ficha elimina el borrador y disminuye la cantidad | Todavía no existe un alta definitiva |
| Ficha ya registrada por error | Se anula con motivo e historial; no se destruyen eventos o descendientes | Corregir inventario no debe borrar la evidencia de una corrección ni romper genealogías |
| Arete perdido o mal capturado | No se sobrescribe libremente; se permite rectificación o reposición controlada y con historial | Un error de captura o una identificación física extraviada no puede inutilizar la ficha |
| Padre del nacimiento | Se propone el semental de la gestación correspondiente y se conserva el grado de certeza | La asignación de un semental no equivale a una prueba genética; se admite filiación desconocida justificada |
| Bloqueo de la madre | Reserva comprobable en línea; protección local y detección al sincronizar offline | Dos teléfonos desconectados no pueden conocer sus reservas mutuamente |
| Salida o cierre de la app | Liberación en línea al salir o al vencer 30 segundos desde el último latido; borrador recuperable por elección | El servidor no puede conocer el instante exacto de cierre de un proceso |
| Hora y revocación offline | Validación de una marca de captura confiable, vigencia y permisos históricos; revisión si hay incertidumbre | El reloj editable del teléfono no acredita por sí solo que se capturó antes del corte o de la revocación |
| Ediciones simultáneas | Control de versiones; combinación de campos independientes o conflicto visible | El último envío no debe borrar silenciosamente un cambio de otra persona |
| Datos incompletos | Guardado provisional con faltantes explícitos; nunca inventar un peso, padre o evidencia | La exigencia de calidad no debe impedir registrar oportunamente un hecho real |
| Roles y asociación | Permisos por vínculo, sin acceso veterinario automático; perfiles centrales versionados | Una afiliación no concede facultades ilimitadas ni permite conservar permisos ya retirados |
| Baja de afiliación | Confirmación institucional o efecto a los 5 días hábiles sin respuesta, con expediente | El productor no queda retenido indefinidamente por una solicitud sin atención |
| Trabajador en más de un rancho | Una cuenta puede tener otro vínculo explícito, con contexto y permisos separados | Evita duplicar cuentas por cambios de empleo o colaboración entre ranchos, sin conceder acceso por defecto |
| Conservación | Historial operativo conservado con plazos definidos, acceso mínimo y procedimiento de privacidad | El uso oficial necesita trazabilidad y no justifica guardar todos los datos personales para siempre |
| Retiro sanitario | Aviso visible y reconocimiento al registrar un movimiento, sin impedir documentar un hecho | Una captura administrativa no sustituye una autorización sanitaria ni certifica inocuidad |

Estas son decisiones funcionales de la presente versión del SRS. La valoración clínica, los avisos de privacidad y el lanzamiento requieren las evidencias de la sección 13; no se atribuyen a los PDF originales decisiones que no contienen.
