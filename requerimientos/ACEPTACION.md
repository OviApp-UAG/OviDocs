# Aceptación y trazabilidad de OviApp

Secciones 11 y 13 del SRS 1.0.

**Organización documental:** 17 de noviembre de 2026. La separación por tema no cambia reglas, alcance ni estados de aprobación.

Los cinco documentos temáticos forman un único SRS. Se conservan los números de sección y los identificadores para mantener la trazabilidad; las referencias numéricas se localizan en el [mapa del SRS](REQUERIMIENTOS.md#mapa-del-srs). Cada definición se mantiene en el documento que le corresponde.

<a id="aceptacion"></a>

## 11. Aceptación y aprobación

### 11.1 Escenarios de comprobación

Todos son ensayos por ejecutar; esta revisión documental no los marca como aprobados. Se utiliza una asociación de prueba, dos ranchos A/B, un dueño por rancho, un codueño, un trabajador y perfiles veterinario, técnico y administrador. Los datos, tiempos y cantidades del ensayo son ficticios. La [base compartida DOC-004](#datos-prueba-doc004) fija identidades, ámbitos, fechas y conjuntos numéricos reproducibles para preparar los casos.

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


<a id="datos-prueba-doc004"></a>

### 11.4  Datos sintéticos y escenarios compartidos

**Versión:** DOC-004 v1.0, 18 de noviembre de 2026. **Tarea:** [OviDocs #25](https://github.com/OviApp-UAG/OviDocs/issues/25). Especificación documental compartida para Backend, Mobile, Web y QA, basada en [DOC-002](../arquitectura/CONTRATOS_API.md#contratos-api), [DOC-003](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003) y los ejemplos del SRS §6.3/§8. Las cantidades esperadas se conservan; nombres, identidades y fechas son elecciones ficticias de ensayo. No es un cargador, una base poblada, un archivo XLSX ni evidencia de pruebas de aplicación ejecutadas.

#### 11.4.1 Convenciones y reinicio

- **Identidad fija:** `U(n)` abrevia `00000000-0000-4000-8000-` seguido de n con 12 dígitos decimales. Por ejemplo, `U(104)` es `00000000-0000-4000-8000-000000000104`. Son UUID de ensayo con formato v4; no un algoritmo de generación para producción. Un rango es inclusivo, con una identidad por entero.
- **Ámbito de carga:** preparar la base común y solo el conjunto D4 elegido. Inventario, cohortes, pesos y caja son conjuntos independientes: no sumar sus poblaciones. Los ejemplos anteriores de DOC-002 también son independientes; no mezclar registros por coincidencia de sufijos. D4-PRES declara expresamente su combinación.
- **Tiempo:** zona `America/Mexico_City`; corte común `2026-11-15T18:00:00Z` (12:00 locales); periodo administrativo 2026-11. Las fechas efectivas sin hora conservan su día. Base común creada el `2025-12-01T18:00:00Z`; recursos mutables en versión 1, salvo transición indicada. Autor y recepción serán establecidos por el servidor, no por campos editables del cliente. Los escenarios declaran aparte las fechas de sus nuevas creaciones o hechos históricos.
- **Relaciones:** animal `U(n)` tiene estancia `U(10000+n)`; folio y rancho pertenecen a la estancia. Un evento `U(n)` usa operación `U(100000+n)`, salvo operación explícita del caso. Reintentar conserva operación/contenido; cada solicitud HTTP tiene su propio `request_id`. Las expresiones se expanden antes de materializarlas, nunca se envían literalmente.
- **Catálogos:** entradas de prueba `PELIBUEY`/Pelibuey y `BLANCO`/Blanco, versión `1.0`, vigentes desde `2026-01-01`; perfiles, sexo y estados de DOC-002. No se atribuyen a un catálogo real de asociación. Las categorías financieras se nombran por el concepto existente del SRS y deberán mapearse al catálogo público implementado, sin crear enums paralelos.
- **Alcance de las tablas:** describen registros y relaciones, no peticiones completas. La futura materialización debe completar los campos obligatorios de DOC-002/003 y sus códigos admitidos. Motivos con al menos 10 caracteres. No inventar foto, gestación, padre, fecha de nacimiento o análisis cuando se indica desconocido.
- **Privacidad:** correos `qa-<n>@example.invalid`; contactos telefónicos simbólicos `TEL_QA_<n>`, que no son entradas válidas del endpoint. La preparación futura los vinculará a números E.164 admitidos por el verificador aislado de pruebas, con correspondencia estable local y sin contactar a terceros. No se declaran números reservados o verificados. No se fijan contraseñas, hashes, tokens, cédulas, UPP, coordenadas o fotografías reales.
- **Verificación:** cuentas y vínculos son precondiciones funcionales del ensayo, no cuentas ya creadas o acreditaciones reales. OTP/SMS/TOTP siguen fuera del prototipo. No forzar verificaciones a verdadero para demostrar identidad real; A-01 requiere el mecanismo de pruebas disponible y su evidencia, separado de una demostración con cuentas ficticias.
- **Reinicio:** entorno aislado vacío → base común → conjunto elegido → comprobación de entradas → acción. Cada variante negativa reinicia su estado; los reintentos de una misma intención NO reinician. El reinicio del entorno de QA no es una operación de borrado del producto.

#### 11.4.2 Base común: ranchos A/B, asociación y seis perfiles

| Alias | Identidad | Datos de preparación                                                                                                                                                    |
| ----- | --------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R-A   | `U(1)`    | Rancho QA A; dueño oficial US-A; México/Jalisco, municipio ficticio `Municipio QA`, localidad `Localidad A`, ubicación descriptiva `Instalación ficticia A`; zona común |
| R-B   | `U(2)`    | Rancho QA B; dueño oficial US-B; mismos país/entidad/municipio de ensayo, `Localidad B`, descripción `Instalación ficticia B`; zona común                               |
| AS-QA | `U(3)`    | Asociación QA OviApp; descripción `Asociación ficticia para ensayos`; sin contacto público real                                                                         |
| AF-A  | `U(301)`  | Afiliación activa de A a AS-QA desde `2026-10-01T18:00:00Z`, términos de prueba `1.0`; comparte identificación, inventario, nacimientos, filiación y trámites           |

B es independiente, sin afiliación ni vínculo con AS-QA. Finanzas y clínica privada de A no se comparten por afiliación. Dirección, coordenadas y UPP quedan desconocidas. A-02 utiliza una variante reiniciada sin AF-A, antes de solicitar afiliación; no reescribe la base de los otros casos.

**Ocho cuentas cubren los seis perfiles:** dos dueños oficiales y un codueño comparten `OWNER`. Cada vínculo inicial tiene estado `ACTIVE`, vigencia desde `2025-12-01T18:00:00Z`, revisión de acceso 1 y versión de perfil `1.0`, salvo variante de invitación. AF-A se inicia después, en la fecha indicada; no se atribuye afiliación a los hechos anteriores.

| Cuenta / nombre | Usuario | Perfil | Vínculo inicial | Concesión y límite del ensayo |
|---|---|---|---|---|
| US-A / Dueña QA A | `U(101)` | `OWNER` | `U(201)`, A | Custodia y facultades de dueño en A; sin consulta de B |
| US-B / Dueño QA B | `U(102)` | `OWNER` | `U(202)`, B | Facultades de dueño en B; sin consulta de A |
| US-CO / Codueña QA A | `U(103)` | `OWNER` | `U(203)`, A | Invitación aceptada; no retira al dueño oficial ni a otros codueños |
| US-W / Trabajadora QA A | `U(104)` | `WORKER` | `U(204)`, A principal | `animals.view/create`, `reproduction.capture`, `weights.capture`, `health.capture`, `weaning.capture`; sin finanzas, administración, revisión institucional o validación profesional |
| US-VP / Veterinario particular QA | `U(105)` | `PRIVATE_VETERINARIAN` | `U(205)`, A por invitación individual | Consulta clínica y `nutrition.view/manage`; sin finanzas, B o resolución institucional |
| US-AD / Administradora QA | `U(106)` | `ASSOCIATION_ADMIN` | `U(206)`, AS-QA | Miembros y expediente institucional compartido de A; sin finanzas, clínica privada, B o propiedad sobre A |
| US-TE / Técnica QA | `U(107)` | `EVALUATOR` | `U(207)`, AS-QA, asignada a A | Revisión institucional solo de A dentro del ámbito delegado; sin B, finanzas o aprobación clínica |
| US-VA / Veterinaria institucional QA | `U(108)` | `ASSOCIATION_VETERINARIAN` | `U(208)`, solo AS-QA | Sin vínculo de campo en A o B; la afiliación no permite abrir sus fichas |

Permisos efectivos = intersección de perfil, vínculo y concesión vigente, conforme a §2; esta tabla no concede capacidades nuevas. El perfil ficticio no acredita competencia profesional real. Para la variante veterinaria, US-A invita y US-VA acepta vínculo `U(209)` en A para consulta clínica/nutrición: antes no abre A y después tampoco obtiene finanzas ni B. G-02 sigue pendiente.

**Aislamiento esperado:** US-W consulta A pero no B, aun cambiando URL o referencia de animal; no se concede `members.manage`/`finance.view`. US-B no abre A. US-AD/US-TE solo ven el expediente compartido; tampoco importes o clínica privada por historia, totales o archivos. Recurso ajeno e inexistente reciben el mismo 404 `NOT_FOUND`; acción prohibida sobre ficha visible, 403 `PERMISSION_DENIED`. No basta ocultar botones.

#### 11.4.3 D4-INV — Inventario exacto de A-20

Periodo `2026-11-01` a `2026-11-15`, corte común. Solo A carga las siguientes filas. B contiene un animal independiente `U(1201)`, folio `QA-B-001`, para comprobar aislamiento. Custodio US-A en A y US-B en B.

| Registros/hechos | Identidades y relaciones | Fecha efectiva | Cantidad |
|---|---|---|---:|
| Existencias iniciales | Animales `U(1001)`–`U(1100)`; folios `QA-A-001`–`QA-A-100`; estancias según 11.4.1 | Ingreso `2026-10-01`, nacimiento conocido `2024-01-01` | 100 |
| Cinco partos de dos crías vivas | Partos `U(1301)`–`U(1305)`; madres `U(1001)`–`U(1005)`; parto j, desde 1, refiere crías `U(1099+2j)` y `U(1100+2j)` | `2026-11-02` | 10 crías |
| Fichas de esas crías | Animales `U(1101)`–`U(1110)`; folios `QA-A-101`–`QA-A-110`; `LIVE`; `client_ref U(20000+n)` para animal U(n) | Nacimiento/ingreso `2026-11-02` | 10 |
| Compras | Animales `U(1111)`–`U(1115)`; folios `QA-A-111`–`QA-A-115`; nacimiento desconocido, estimación 1 año/0 meses al ingreso | `2026-11-03` | 5 |
| Muertes | Eventos `U(1401)`, `U(1402)` sobre `U(1010)`, `U(1101)`; conservan ficha e historia | `2026-11-10` | 2 |
| Donaciones externas | Movimientos `U(1501)`–`U(1503)` sobre `U(1020)`–`U(1022)`; destinatario textual `Destino QA externo`, sin cuenta ni ingreso monetario | `2026-11-12` | 3 |

Los partos se preparan como históricos con motivo `Regularización ficticia para ensayo de inventario`, gestación desconocida y motivo de ausencia; no diez altas sueltas. Responsable US-W. Todos los animales usan `FEMALE`, catálogos de ensayo y filiación desconocida explícita, salvo madre heredada en las crías; certeza declarada, sin certificación genética. Sin peso/foto: fichas provisionales con esos faltantes. No inventar padres, peso o fecha exacta de nacimiento de comprados. El animal de B comparte nacimiento/ingreso de los iniciales y faltantes equivalentes.

Registro histórico de los hechos: `2026-11-15T17:00:00Z`; el cálculo utiliza fecha efectiva. Las operaciones se preparan confirmadas/aplicadas, no solo pendientes; US-A confirma salidas. Una muerte no exige causa conocida ni foto. Si falla una unidad de preparación se corrige el ensayo, no su resultado esperado.

**Resultados:** 115 identidades estuvieron vivas en A durante el periodo; 2 muertes, 3 salidas, **110 vivos al corte**: `100 + 10 + 5 − 2 − 3`. Mortalidad general `100 × 2 / 115 = 1.74%`, con denominador 115, no 110. B tiene 1 vivo; AS-QA, solo con A afiliado, consulta los 110 de A. Una copia parcial no representa el total completo.

Variantes reiniciadas: captura duplicada en revisión/rechazada no agrega vivos; operación anulada no cuenta. Un evento futuro `U(1403)` sobre `U(1011)`, efectivo `2026-11-16`, no cambia el corte del día 15. A-04 usa otra variante con fichas nuevas: `ABC-1` y `abc-1` colisionan en A; `ABC-1` en B se permite con otra identidad. No se fusionan fichas ni se altera el conjunto de 115.

#### 11.4.4 D4-COH y D4-PESO — Indicadores y cohortes exactos

D4-COH es independiente de D4-INV. En A: hembras `U(2001)`–`U(2010)`, folios `QA-C-001`–`QA-C-010`, nacidas `2024-01-01`, ingreso `2025-12-01`; catálogos de ensayo y provisionalidad por foto/peso faltante. Campaña `U(2100)` expone esas diez hembras únicas del `2026-01-01` al `2026-01-10`; semental ficticio `U(2011)`, `MALE`, con nacimiento/ingreso y catálogos equivalentes, folio `QA-C-011`. No suma al denominador de hembras ni acredita filiación genética.

Ocho diagnósticos positivos del `2026-02-01` originan gestaciones `U(2101)`–`U(2108)` de madres 2001–2008. Madres 2009/2010 quedan **sin diagnóstico**, sin resultados negativos inventados. Responsable ficticio US-VP; no es evidencia clínica real. Gestación 2108 termina por pérdida el `2026-04-01`, con madre viva; las otras siete concluyen en:

| Parto | Madre / gestación | Fecha | Crías LIVE | Crías STILLBORN |
|---|---|---|---|---|
| `U(2201)` | `U(2001)` / `U(2101)` | `2026-06-01` | `U(2301)`, `U(2302)` | Ninguna |
| `U(2202)` | `U(2002)` / `U(2102)` | `2026-06-02` | `U(2303)`, `U(2304)` | Ninguna |
| `U(2203)` | `U(2003)` / `U(2103)` | `2026-06-03` | `U(2305)`, `U(2306)` | Ninguna |
| `U(2204)` | `U(2004)` / `U(2104)` | `2026-06-04` | `U(2307)` | `U(2311)` |
| `U(2205)` | `U(2005)` / `U(2105)` | `2026-06-05` | `U(2308)` | Ninguna |
| `U(2206)` | `U(2006)` / `U(2106)` | `2026-06-06` | `U(2309)` | Ninguna |
| `U(2207)` | `U(2007)` / `U(2107)` | `2026-06-07` | `U(2310)` | Ninguna |

Crías 2301–2311: folios `QA-C-301`–`QA-C-311`, `FEMALE`, catálogos de ensayo, madre/fecha heredadas, padre `UNKNOWN`, certeza `DECLARED`, motivo `Filiación paterna desconocida en el ensayo`; provisionalidad por peso/foto y client_ref como D4-INV. La mortinata conserva identidad; no entra a nacidos vivos, riesgo vivo o destete.

Cría 2310 muere antes del destete el `2026-07-01`, evento `U(2401)`. Las nueve 2301–2309 se destetan el `2026-09-01`, lote `U(2402)`, destino corral `U(2403)` de A, `Corral QA destete`, responsable US-W y motivo `Sin medición de peso en este ensayo`. Son hechos confirmados, no avisos por edad. Al corte común los ocho episodios y las diez nacidas vivas tienen seguimiento concluido.

| Indicador | Numerador / denominador | Resultado esperado |
|---|---|---|
| Preñez | 8 confirmadas / 10 expuestas | 80.00%; cobertura diagnóstica 8/10, 2 sin diagnóstico |
| Parto por gestación confirmada concluida | 7 partos / 8 episodios concluidos | 87.50%; la pérdida permanece en el denominador |
| Prolificidad | 11 nacidas, incluida mortinata / 7 partos | 1.57 crías/parto |
| Mortinatalidad | 1 mortinata / 11 nacidas | 9.09% |
| Mortalidad antes de destete | 1 fallecida nacida viva / 10 nacidas vivas | 10.00% |
| Destete por cohorte | 9 destetadas / 10 nacidas vivas | 90.00% |

Sin redondeos intermedios; presentación a dos decimales. Corte alternativo `2026-08-15T18:00:00Z`: nueve sobrevivientes aún sin destete registrado, seguimiento abierto y Provisional; no anticipar septiembre. Cohorte vacía: `valor: null`, `quality: NOT_CALCULABLE` y explicación del denominador cero, no 0%.

**D4-PESO:** animal `U(3001)`, folio `QA-P-001`, A, nacimiento `2025-01-01`, ingreso `2026-01-01`, sexo/catálogos de ensayo, foto faltante. Pesajes ordinarios `U(3101)`: 10 kg el `2026-06-01`, y `U(3102)`: 30 kg el `2026-09-09`, US-W. Exactamente 100 días: **0.20 kg/día**. No se atribuyen a hitos. Fechas iguales: No calculable. Menor peso posterior: conservar ganancia negativa y su revisión, sin forzar cero.

#### 11.4.5 D4-NUT — Ingredientes A/B/C y mezclas de A-19

En §6.3, **A/B/C son ingredientes**. Se distinguen de las fórmulas siguientes. Ámbito A; unidad kg, conversión 1 kg/unidad, precio por kg TCO; fuente `Ejemplo sintético del SRS §6.3`, fecha `2026-11-01`, autor US-A. Sin análisis de laboratorio ni aprobación profesional.

| Ingrediente / versión | Identidad | Fracción MS | Proteína g/kg MS | Energía MJ/kg MS | Precio MXN/kg TCO |
|---|---|---:|---:|---:|---:|
| A / 1 | `U(4001)` | 0.90 | 100 | 10 | 6.00 |
| B / 1 | `U(4002)` | 0.90 | 200 | 12 | 10.00 |
| C / 1 | `U(4003)` | 0.90 | 150 | 11 | 8.00 |
| B / 2, variante incompleta | `U(4002)` | 0.90 | 200 | `null`, desconocida | 10.00 |

Perfil `U(4201)` v1, `Perfil QA aritmético`: especie ovina, categoría/situación `Ensayo aritmético sin uso clínico`, fuente SRS §6.3, vigencia desde `2026-11-01`; únicamente límites ficticios de proteína 130–160 g/kg MS y energía 10.5–11.5 MJ/kg MS. No afirma peso, etapa o condición clínicamente aptos. Borrador de ensayo.

| Fórmula v1 | Entrada TCO | MS mezcla | Proteína | Energía | Costo/kg TCO | Resultado esperado |
|---|---|---:|---:|---:|---:|---|
| F-AB `U(4101)` | 0.60 A v1 + 0.40 B v1 | 0.90 | 140 | 10.8 | 7.60 | Cumplimiento aritmético de ambos límites ficticios, sin aprobación profesional |
| F-AC `U(4102)` | 0.60 A v1 + 0.40 C v1 | 0.90 | 120 | 10.4 | 6.80 | Incumple ambos mínimos; diferencia −0.80 MXN/kg; conserva F-AB |
| F-110 `U(4103)`, propuesta rechazada | 0.60 A v1 + 0.50 B v1 | No aplicar | No aplicar | No aplicar | No aplicar | 400 VALIDATION_ERROR; suma 1.10 fuera de tolerancia; no guardar como fórmula válida |
| F-NA `U(4104)` | 0.60 A v1 + 0.40 B v2 | 0.90 | 140 | `null` | 7.60 | No evaluable por energía ausente; no convertirla en cero |

Referenciar versiones y perfil 4201 v1; mantener B v1 al crear B v2. Usar las expresiones de §6.3; conocer proteína/costo de F-NA no permite afirmar cumplimiento global. Ninguna mezcla o perfil se presenta como dieta validada ni se aplica a animales reales. Los negativos parten de su propia copia y no reemplazan versiones conocidas.

#### 11.4.6 D4-CAJA y D4-PRES — Finanzas exactas de A-20

**D4-CAJA:** A, periodo 2026-11, corte común, autor/responsable US-A. Cada fila tiene Asiento con fecha_hecho indicada y un Pago real de ensayo por el total en la misma fecha, estado `PAID`; contraparte `Contraparte QA`, comprobante desconocido. No sumar de nuevo el importe del Asiento al Pago.

| Asiento / Pago | Fecha hecho/pago | Tipo / categoría de §8.2 | MXN | Descripción |
|---|---|---|---:|---|
| `U(5001)` / `U(5101)` | `2026-11-04` | INCOME / servicios | 10000.00 | Cobro ficticio de servicio; no supone venta ni salida de animales |
| `U(5002)` / `U(5102)` | `2026-11-05` | EXPENSE / alimentación | 3000.00 | Pago ficticio de alimento |
| `U(5003)` / `U(5103)` | `2026-11-06` | EXPENSE / medicamentos/sanidad | 500.00 | Pago ficticio de sanidad, sin prescripción |
| `U(5004)` / `U(5104)` | `2026-11-07` | EXPENSE / transporte | 200.00 | Pago ficticio de transporte |
| `U(5005)` / `U(5105)` | `2026-11-08` | EXPENSE / mano de obra | 1000.00 | Pago ficticio de mano de obra |

Cobros **10000.00**, pagos **4700.00**, saldo **5300.00 MXN**. Se llama saldo de caja, no utilidad neta. Informe inicial versión 1; una corrección posterior produce otra versión sin reescribir un resultado cerrado. US-W, US-VP, US-AD, US-TE, US-VA y US-B no consultan estos importes con sus vínculos base.

Variante: compromiso `U(5006)` por 1200.00 MXN, hecho `2026-11-09`, `PENDING`, sin Pago/fecha_pago, no altera 5300.00. Inversión/equipo se ensaya aparte: afecta caja al pagarse, separada de gasto operativo; no se agrega a las cinco filas exactas. Repetir una operación conserva asiento/pago sin duplicar importe. Una transferencia sin dinero no genera cobro.

**D4-PRES:** combinar D4-NUT y solo los diez animales iniciales `U(1001)`–`U(1010)` de D4-INV con sus estancias, sin sus demás eventos. Diez miembros vivos del `2026-11-04` al `2026-11-08`, inclusive: cinco días. F-AB v1 a **7.60 MXN/kg TCO**, cantidad planificada **2 kg/animal/día**: `2 × 7.60 × 10 × 5 = 760.00 MXN`. Son 100 kg planificados, no consumo observado o dosis profesional. Calcular presupuesto no crea Asiento/Pago ni suma 760 a los 4700 de D4-CAJA. El consumo real permanece desconocido.

#### 11.4.7 D4-INVIT y D4-PARTO — A-01 y A-06

**D4-INVIT / A-01:** base común sin Usuario 104 ni vínculo 204. US-A crea invitación `U(7001)` para `TEL_QA_104`, perfil WORKER y permisos de la matriz, `PENDING`, destinatario desconocido; creación `2026-11-08T18:00:00Z`, vencimiento `2026-11-15T18:00:00Z`. Crear/reenviar/cancelar no dispara comunicaciones externas. Al disponer del verificador de pruebas, el destinatario se registra, demuestra el contacto y acepta el `2026-11-09T18:00:00Z`: conserva Usuario 104, se vincula la invitación y se activa vínculo 204 únicamente en A. Antes de aceptar no accede; registrarse/verificar no acepta automáticamente.

Variantes reiniciadas: US-B con otro contacto no acepta; pérdida de autoridad del emisor o concesión fuera de límites no activa acceso; aceptación al vencimiento/después o tras cancelación no activa vínculo. Reenviar conserva historial y nueva vigencia explícita, sin dos accesos. Congelar reloj en los instantes fijados, sin depender de la fecha del equipo. Este caso y la verificación posterior al prototipo siguen pendientes de ejecución/implementación, respectivamente.

**D4-PARTO / A-06:** madre `U(6001)`, folio `QA-MADRE-001`, FEMALE, nacimiento `2024-01-01`, ingreso `2026-10-01` en A, catálogos de ensayo, estancia `U(16001)`, versión 1 y provisionalidad por foto/peso faltante. US-W registra el `2026-11-10T18:00:00Z` parto efectivo `2026-11-10`, responsable US-W, gestación desconocida, motivo `Gestación previa no documentada en el ensayo`. En línea obtener reserva vigente por su ruta; no enviar una reserva ficticia. Offline requiere autorización de ensayo conforme a ADR-005, sin reserva central imposible.

| Dato | Valor fijo |
|---|---|
| Operación | `U(6005)`, idéntica en los reintentos |
| Parto esperado | `U(6002)`, versión 1 tras aplicar |
| Primera cría | client_ref `U(6006)` → animal esperado `U(6003)`; folio QA-CRIA-001, FEMALE, LIVE, peso 3.50 kg |
| Segunda cría | client_ref `U(6007)` → animal esperado `U(6004)`; folio QA-CRIA-002, MALE, LIVE, peso 3.80 kg |
| Datos comunes | Madre/fecha heredadas, catálogos de ensayo, padre UNKNOWN, certeza DECLARED, motivo `Filiación paterna desconocida en el ensayo`; foto pendiente |
| Estado esperado | Parto aplicado, dos fichas provisionales por evidencia faltante; sin repetir el alta por faltar foto |

Los IDs de negocio esperados pertenecen a la preparación determinista, no son campos de solo lectura enviados por el cliente. Si la implementación genera otros UUID v4, conservar el mapeo retornado en el primer resultado y exigir el mismo en cada reintento; operation_id/client_ref permanecen fijos. Esta regla también aplica a recursos nuevos de los otros escenarios; no exige manipular el generador de producción.

Perder la respuesta después de aplicar y reenviar exactamente la operación **20 veces**, incluyendo concurrencia y alternancia de ruta/sync cuando existan. Debe quedar un parto, dos crías, sus estancias/mediciones únicas y el mismo mapeo/acuse de negocio; request_id puede cambiar por petición. La madre preexistía: el total de animales pasa de 1 a **3**, no a 2 ni a 41.

Negativo reiniciado: operación `U(6008)`, peso 0 de segunda cría → 400 VALIDATION_ERROR, sin parto, primera cría, estancia o peso aplicado parcialmente; permanece solo la madre. Después del éxito, cambiar un peso manteniendo U(6005) → 409 IDEMPOTENCY_CONFLICT, conservando el primer resultado. No son llamadas ejecutadas por esta documentación.

#### 11.4.8 Catálogo compartido y condición de entrega

| Caso existente | Preparación | Comprobación mínima |
|---|---|---|
| A-01 | D4-INVIT | Estados, contacto, vigencia y aceptación; sin mensajes externos o acceso anticipado |
| A-03 | Base y un animal por rancho | Petición directa a B/elevación propia rechazadas; revisar campos, conteos, historia y archivos |
| A-04 | Variante independiente de folios | Colisión normalizada dentro de A; misma cadena permitida en B con otra identidad |
| A-06 | D4-PARTO | Un parto/dos crías después de 20 reintentos, acuse estable y rollback de la segunda cría inválida |
| A-12 | D4-PARTO con foto pendiente | Adjuntar después a la misma ficha sin duplicar inventario |
| A-19 | D4-NUT | F-AB/F-AC, suma 110%, datos ausentes y versiones, sin validación profesional ficticia |
| A-20 | D4-INV/COH/PESO/CAJA/PRES, aislados salvo combinación expresa | 110 vivos, tasas/denominadores exactos, 0.20 kg/día, caja 5300.00 y previsto 760.00; faltantes/cortes visibles |

Estos subcasos no renumeran A-01–A-30. A-24/A-25 requerirán variantes adicionales con versiones, diez operaciones y acuses explícitos: este catálogo no acredita ejecutarlos. DOC-005 materializará la plantilla y libros XLSX desde estas referencias y §9. OPS-010 prepara por separado 50 ranchos/50000 activos/1000000 eventos/1000 cuentas; este conjunto no demuestra esa capacidad.

La evidencia futura registrará versión DOC-004, caso/variante, actor/ámbito, corte/reloj, mapeo central, solicitudes sin secretos, resultado esperado/observado, acuses y defectos. Todos los ensayos de aplicación siguen **Pendientes de ejecución**. Revisar sumas, fechas y coherencia de esta especificación no significa aprobar A-01–A-30 ni obtener G-02/G-03/G-04.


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
