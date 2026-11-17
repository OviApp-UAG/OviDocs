# Aceptación y trazabilidad de OviApp

Secciones 11 y 13 del SRS 1.0.

**Organización documental:** 17 de noviembre de 2026. La separación por tema no cambia reglas, alcance ni estados de aprobación.

Los cinco documentos temáticos forman un único SRS. Se conservan los números de sección y los identificadores para mantener la trazabilidad; las referencias numéricas se localizan en el [mapa del SRS](REQUERIMIENTOS.md#mapa-del-srs). Cada definición se mantiene en el documento que le corresponde.

<a id="aceptacion"></a>

## 11. Aceptación y aprobación

### 11.1 Escenarios de comprobación

Todos son ensayos por ejecutar; esta revisión documental no los marca como aprobados. Se utiliza una asociación de prueba, dos ranchos A/B, un dueño por rancho, un codueño, un trabajador y perfiles veterinario, técnico y administrador. Los datos, tiempos y cantidades del ensayo son ficticios.

| Caso | RF/RNF | Condición y acción | Resultado que se debe comprobar |
|---|---|---|---|
| A-01 | RF-01/04; RNF-02 | Se invita a un teléfono sin cuenta; luego se registra, verifica y acepta dentro de la vigencia | Crear o reenviar la invitación no envía mensajes externos; aparece en OviApp al verificar el teléfono. No hay acceso antes de aceptar; solo se concede el rancho y permisos vigentes, sin otra cuenta por rancho |
| A-02 | RF-02/03 | Se crea A independiente, luego solicita afiliación | A funciona antes de aceptar; pendiente/rechazo no impiden administrar. La afiliación no invita automáticamente a un veterinario |
| A-03 | RF-04 | Un trabajador intenta concederse administración o consultar B | Se rechaza incluso por petición directa a la API y no se filtran datos |
| A-04 | RF-05 | Dos animales en A usan folio ABC-1 y abc-1; otro en B usa ABC-1 | Segunda alta en A se rechaza; B la permite. Identidades globales distintas, sin perder ceros o folios originales |
| A-05 | RF-06 | Se indican tres crías y se cancela una ficha antes de guardar | Quedan dos fichas y total dos, sin animal huérfano ni solicitud de corrección |
| A-06 | RF-06/14; RNF-07 | Se guarda un parto con dos crías y se reintenta 20 veces por pérdida de acuse | Un parto, dos identidades y un resultado estable; no se confirma media transacción |
| A-07 | RF-06/15 | La gestación tiene semental A y luego se asigna B a la madre | El parto propone A con el grado de certeza registrado, no B ni una certificación genética automática |
| A-08 | RF-06/14 | Se captura antes del corte con referencia contrastable; se recibe después | Se conserva la marca original y no se exige extemporaneidad solo por llegada tardía |
| A-09 | RF-06/14 | Se altera el reloj para aparentar captura anterior o se pierde continuidad temporal | Pasa a revisión de tiempo, sin aprobación automática ni borrado del hecho |
| A-10 | RF-06 | Se sale del formulario, se fuerza cierre y se reabre | Salir libera cuando hay comunicación; sin latido vence a 30 s. El borrador no se abre automáticamente y no conserva una reserva vencida |
| A-11 | RF-06/14/19 | Dos teléfonos desconectados guardan el mismo parto | Primero se conserva; segundo queda en revisión sin más crías en inventario; se puede resolver con motivo |
| A-12 | RF-05/06/14 | Falla foto de nacimiento o compra | Permanece la misma ficha provisional con Pendiente de evidencia y alerta; agregarla no duplica inventario |
| A-13 | RF-07/19 | Dueño propone corrección afiliada, cancela otra pendiente y revisor decide | Solo Pendiente puede cancelarse. Aprobar aplica sobre la versión revisada y conserva original; rechazar requiere motivo |
| A-14 | RF-05/19/20 | Se detecta cría guardada por error o ficha duplicada con eventos | Se anula o consolida por autorización, sin borrar historia ni romper descendientes |
| A-15 | RF-02/07 | Se afilia y después sale A | Nacimientos previos mantienen edición directa; los del vínculo requieren revisión mientras siga activo. Al salir recupera edición, sin acceso institucional a hechos nuevos |
| A-16 | RF-08/11 | Se desteta una de dos crías y luego la segunda | Solo las seleccionadas dejan de ser lactantes; el ciclo de la madre se termina al completar las activas, no por una notificación |
| A-17 | RF-08 | Evento sanitario por lote excluye B; próxima aplicación no corresponde | B no recibe evento; las otras cartillas muestran dosis/unidad/responsable. Ausencia de próxima fecha no impide guardar |
| A-18 | RF-08 | Trabajador con permiso aísla/reintegra y luego intenta validar una prescripción | Puede registrar aislamiento/reintegración con fecha/motivo/responsable sin foto; la validación profesional se rechaza |
| A-19 | RF-09 | Se ejecutan fórmula A/B, sustitución C, suma 110% y análisis incompleto de 6.3 | Resultados aritméticos indicados; suma inválida rechazada; falta de datos es No evaluable. Nunca aparece dieta profesional validada sin revisión |
| A-20 | RF-10/16/18 | Se carga el conjunto numérico de 8 | Totales y fórmulas coinciden, se explican cohortes y faltantes, saldo no se llama utilidad neta |
| A-21 | RF-13 | Libro válido, duplicado, fila inválida y un intento de cambiar rancho por celda | Previsualiza; repetir no duplica; unidad inválida no se confirma; no cambia acceso ni evita autorizaciones |
| A-22 | RF-14; RNF-02 | A vence a 7 días y se cierra/cambia de cuenta con pendientes | Se bloquea negocio, se conserva cola cifrada y otra cuenta no la ve |
| A-23 | RF-04/14 | Se retira acceso; hay capturas confiables anteriores y posteriores | Se oculta copia, se reciben anteriores válidas, posteriores se rechazan y se purga copia local tras acuse, sin borrar historia central |
| A-24 | RF-14 | Dos usuarios editan el mismo campo y otro campo independiente | Se conserva cambio independiente o se combina sin romper reglas; mismo campo exige conflicto visible, sin “último gana” ciego |
| A-25 | RF-14 | Se envían diez eventos y solo ocho tienen acuse | Se muestran ocho confirmados y dos pendientes; solo los dos se reintentan |
| A-26 | RF-17 | Se registra muerte sin causa ni foto y luego se anula por error | Sale del vivo desde fecha efectiva; permanece ficha/genealogía. Anulación requiere autoridad según afiliación y no duplica el animal |
| A-27 | RF-05/17/18 | Se intenta vender o transferir un animal dos veces; destino tiene folio ocupado | La reserva/versión central impide doble movimiento. Colisión se corrige antes de aceptar; identidad e historial se conservan |
| A-28 | RF-20 | Se intenta filiación propia, ciclo y progenitor desconocido de comprado | Se rechazan ciclos; desconocido es explícito y no inventa un externo común. Se muestran tres generaciones permitidas |
| A-29 | RF-21 | Se publica oferta y se vende/muere el animal | La oferta deja de estar disponible; no revela dirección/teléfono sin consentimiento ni permite cobrar con la app |
| A-30 | RNF-05/06/10 | Carga, pérdida de EC2, restauración y reconstrucción de exportación | Se miden tiempos, RPO/RTO y completitud; no basta que los archivos existan para dar el ensayo por aprobado |

Los escenarios de nutrición verifican software con datos ficticios. La aceptación profesional de un perfil real se realiza aparte. Los ensayos de privacidad y permisos incluyen archivos, caché, descargas, reportes y campos históricos; no solo pantallas.

### 11.2 Aprobación por función

| Aprobación | Responsable requerido | Evidencia exigida |
|---|---|---|
| Alcance del producto y cambios | Responsable de producto | Versión revisada, alcance incluido/excluido, aceptación y fecha |
| Operación de ranchos/asociación | Representante designado de la asociación y productores de prueba | Revisión de trámites, roles, casos de campo y acta de resultados |
| Reglas veterinarias/nutrición | MVZ o asesor competente formalmente designado | Protocolos, fuentes, perfiles y ejemplos aprobados; sin certificación ficticia |
| Privacidad y tratamiento institucional | Entidad operadora y responsable de datos, con revisión jurídica | Avisos, contratos/encargos, finalidades, plazos y atención de derechos |
| Seguridad, continuidad y despliegue | Operador del servicio y QA | Pruebas de aislamiento, respaldo, restauración, monitoreo y resolución de hallazgos |
| Hito académico | Profesores UAG designados para evaluación | Evidencia académica de la demostración, separada de autorización de producción |

La aprobación registra nombre/función real, fecha, versión y evidencia en el momento de obtenerla. No se rellenan esas firmas de forma anticipada. Los cambios de alcance posteriores pasan por responsable de producto, con impacto y versión; no sobrescriben acuerdos o documentos emitidos.

### 11.3 Trazabilidad de requisitos y aceptación

La fuente exacta de definición vigente de cada RF es F-10 y la sección normativa indicada en su ficha. F-02/F-06 conservan el levantamiento original sin atribuirles posteriores decisiones de producto.

| Requisito | Condición de origen y alcance | Verificación principal |
|---|---|---|
| [RF-01](REQUERIMIENTOS.md#rf-01) | Incluida; original | A-01, A-03, A-22 |
| [RF-02](REQUERIMIENTOS.md#rf-02) | Incluida; original | A-02, A-15 |
| [RF-03](REQUERIMIENTOS.md#rf-03) | Incluida; original | A-02, A-03, A-15 |
| [RF-04](REQUERIMIENTOS.md#rf-04) | Incluida; original | A-01, A-03, A-23 |
| [RF-05](REQUERIMIENTOS.md#rf-05) | Incluida; original | A-04, A-12, A-14, A-27 |
| [RF-06](REQUERIMIENTOS.md#rf-06) | Incluida; original | A-05, A-06, A-07, A-08, A-09, A-10, A-11, A-12 |
| [RF-07](REQUERIMIENTOS.md#rf-07) | Incluida; original | A-12, A-13, A-15 |
| [RF-08](REQUERIMIENTOS.md#rf-08) | Incluida; original | A-16, A-17, A-18 |
| [RF-09](REQUERIMIENTOS.md#rf-09) | Incluida; original | A-19 |
| [RF-10](REQUERIMIENTOS.md#rf-10) | Incluida; original | A-20 |
| [RF-11](REQUERIMIENTOS.md#rf-11) | Incluida; original | A-16 |
| [RF-12](REQUERIMIENTOS.md#rf-12) | Fuera de esta versión; original | Exclusión documental |
| [RF-13](REQUERIMIENTOS.md#rf-13) | Incluida; original | A-21, A-30 |
| [RF-14](REQUERIMIENTOS.md#rf-14) | Incluida; original | A-06, A-08, A-09, A-11, A-22, A-23, A-24, A-25 |
| [RF-15](REQUERIMIENTOS.md#rf-15) | Incluida; original | A-07, A-18; comprobación de ventanas de 5.3 |
| [RF-16](REQUERIMIENTOS.md#rf-16) | Incluida; original | A-11, A-14, A-20, A-26, A-27 |
| [RF-17](REQUERIMIENTOS.md#rf-17) | Incluida; original | A-20, A-26 |
| [RF-18](REQUERIMIENTOS.md#rf-18) | Incluida; original | A-20; comprobación de cierre/ajuste de 8.3 |
| [RF-19](REQUERIMIENTOS.md#rf-19) | Incluida; original | A-13, A-14, A-15 |
| [RF-20](REQUERIMIENTOS.md#rf-20) | Incluida; original | A-07, A-26, A-28 |
| [RF-21](REQUERIMIENTOS.md#rf-21) | Incluida; adicional al catálogo original | A-29 |

| RNF | Condición de origen | Evidencia requerida |
|---|---|---|
| RNF-01 | Original | Matriz de compatibilidad y flujos de 10.1–10.2 |
| RNF-02 | Original | A-03, A-22, A-23 y pruebas de ámbitos sobre archivos/caché |
| RNF-03 | Original | A-30 y recuperación por otra persona con documentación |
| RNF-04 | Original | Ensayo con participantes y umbrales de 10.2 |
| RNF-05 | Adicional | A-30, carga y métricas p95 de 10.2 |
| RNF-06 | Adicional | A-30, monitoreo mensual y ensayo RPO/RTO |
| RNF-07 | Adicional | A-06, A-11, A-23, A-24 y A-25 |
| RNF-08 | Adicional | A-13, A-14, A-26 y revisión de auditoría |
| RNF-09 | Adicional | Comprobación de teclado, lector, contraste, zoom y controles de 10.2 |
| RNF-10 | Adicional | A-21 y A-30 con reconstrucción de exportación |


<a id="cierre"></a>

## 13. Cierre de definiciones y evidencias externas

Este SRS especifica las funciones incluidas, reglas, límites, datos, interfaces y objetivos verificables. No mantiene casillas de respuesta funcional sin resolver. Las siguientes evidencias no forman parte de una supuesta aprobación documental y condicionan el uso oficial de las funciones afectadas o la puesta en producción:

| Puerta | Evidencia real necesaria | Responsable y momento |
|---|---|---|
| G-01 Aprobación del producto | Aceptación de versión, representantes de asociación y responsables operativos, calendario viable y presupuesto real | Responsable de producto y entidad operadora, antes de comprometer lanzamiento o gasto |
| G-02 Validación profesional | Perfil nutricional de uso real con análisis, protocolos de evaluación/aptitud y criterios sanitarios revisados | MVZ/asesor designado, antes de etiquetar una fórmula o valoración como validada o utilizar parámetros clínicos reales |
| G-03 Privacidad institucional | Identificación de responsables, avisos, bases de tratamiento/compartición y política de plazos revisada | Entidad operadora y responsable de datos, antes de recabar datos reales |
| G-04 Comprobación técnica y de campo | Implementación, pruebas A-01 a A-30, ensayo con usuarios, carga y restauración, con defectos críticos resueltos | Equipo de desarrollo, QA y operador, antes de producción |

Sin G-02 se puede registrar información, hacer borradores y ejecutar ejemplos sintéticos; no se declara aprobado un resultado nutricional o clínico. Sin G-03/G-04 no se usa una demostración con información real para suplir la autorización de servicio. Una eventual integración normativa o formato de tercero exige sus credenciales y documentación, que esta versión no supone existentes.

### 13.1 Correspondencia con pendientes de origen

“Definido” significa contenido especificado en este documento, no prueba ejecutada o firma institucional obtenida. Los identificadores P-01 a P-25 se conservan como temas de trazabilidad histórica. Sus definiciones vigentes están integradas en este SRS; la guía resume el contexto y remite al comportamiento normativo de estas secciones.

| Pendiente | Disposición en este documento |
|---|---|
| P-01 Solicitudes y permisos | Definido en 2, 3.4 y 7; autorizaciones por ámbito y operación |
| P-02 Técnico y veterinario | Definido en 2.2–2.4, con perfiles separados e invitación veterinaria individual |
| P-03 Correcciones | Definido en 3.4–3.5, estados, evidencia, cancelación, compensación y auditoría |
| P-04 Retención | Definido en 7.1; validación jurídica de operación en G-03 |
| P-05 Identificadores y campos | Definido en 5.1–5.2 y 9; reposición controlada y folios por estancia |
| P-06 Offline y límites | Definido en 4 y RNF-07; ensayo en G-04 |
| P-07 Conflictos/reserva | Definido en 3.3–3.5 y 4.3–4.4; sin promesa de exclusión global offline |
| P-08 Cuentas, afiliación, sesión | Definido en 2 y 4.3; responsables reales en G-01/G-03 |
| P-09 Economía | Definido en 6.3 y 8.2–8.3; previstos separados de pagos observados |
| P-10 Entrega | Definido en 1.1 y 11; hito académico separado de lanzamiento, autorización en G-01 |
| P-11 KPIs | Definido en 8.1 con fórmulas, cohortes, faltantes y ejemplos |
| P-12 Destete | Definido en 5.3 y 6.4, valor inicial, cambios y aplicación a existentes |
| P-13 XLSX | Definido en 9 para plantilla propia y confirmación por unidad válida |
| P-14 QR | Fuera de esta versión; no impide cerrar el SRS |
| P-15 Genealogía | Definido en 5.2; tres generaciones y desconocido separado de externo conocido |
| P-16 Mediciones | Definido en 5.1/5.3; ventanas administrativas, unidades y faltantes |
| P-17 Estados y excepciones | Definido en 3.2, 5.3 y 7; parámetros clínicos bajo G-02 |
| P-18 Muerte y transferencias | Definido en 7.2–7.4; inventario y aceptación con trazabilidad |
| P-19 Entorno y aceptación | Objetivos definidos en 10 y 11; mediciones reales bajo G-04 |
| P-20 Infraestructura/operación | Arquitectura conservada en 1.3; exigencias en 10; presupuesto y configuración reales en G-01/G-04 |
| P-21 Nutrición | Modelo y ejemplos sintéticos en 6.3; datos profesionales y aprobación en G-02 |
| P-22 Sanidad y protección | Definido en 4, 6 y 10; validación profesional y privacidad en G-02/G-03 |
| P-23 Fechas y corte | Definido en 3.3 y 4.3, con revisión de tiempo no verificable |
| P-24 XLSX originales | Recibido F-11, libro de proyección revisado en 9.3; Sábana individual todavía no recibida. Se conserva plantilla propia y no se presume compatibilidad ni autoría histórica |
| P-25 Comercial | Incluida publicación básica en 12; pagos, subastas e integraciones oficiales fuera |

### 13.2 Resultado documental

Este SRS queda documentalmente completo, con alcance ampliado y requisitos verificables. La completitud documental no sustituye las evidencias G-01 a G-04. No se declara una versión de software terminada, un gasto aprobado, un dictamen profesional ni una liberación en producción.

La arquitectura de 1.3 es la misma previamente elegida. La justificación de decisiones de coherencia está en el anexo A y sus reglas se desarrollan en las secciones correspondientes. Los valores de capacidad, plazos internos y agrupaciones administrativas son decisiones de diseño para probar y revisar, no hechos medidos ni parámetros biológicos certificados.
