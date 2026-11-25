# Modelo lógico de datos de OviApp — DOC-003

Sección 1.7 del SRS 1.0. Especificación de diseño; no acredita tablas ni restricciones implementadas.

**Organización documental:** 17 de noviembre de 2026. La separación por tema no cambia reglas, alcance ni estados de aprobación.

Los cinco documentos temáticos forman un único SRS. Se conservan los números de sección y los identificadores para mantener la trazabilidad; las referencias numéricas se localizan en el [mapa del SRS](../requerimientos/REQUERIMIENTOS.md#mapa-del-srs). Cada definición se mantiene en el documento que le corresponde.

<a id="modelo-datos-doc003"></a>

## 1.7 DOC-003 — Modelo lógico de datos

**Versión:** 1.0 · **Fecha:** 17 de noviembre de 2026.

Este modelo describe entidades, campos, relaciones, cardinalidades, restricciones, estados, versiones, auditoría y conservación. Es una especificación de diseño; no representa tablas o código implementados. Se aplican las reglas de negocio del SRS y los contratos de DOC-002.

**Propósito y trazabilidad.** Traducir las definiciones del producto a conceptos de almacenamiento comprensibles y reutilizar los tipos de [DOC-002](CONTRATOS_API.md#diccionario-api). DOC-003 contribuye a Fundamentos y contratos compartidos y toma como antecedente el alcance de DOC-001, sin afirmar su aprobación formal o una referencia GitHub que no se ha recibido. El núcleo cubre RF-05, RF-06, RF-18, RF-20 y RNF-08, con soporte de cuentas/permisos, sincronización y evidencias; su aceptación documental se corresponde con A-04, A-06, A-20 y A-28 en 1.7.20. No se renumeran requisitos ni se introduce alcance clínico/financiero nuevo.

### 1.7.1 Cómo leer este modelo

Una **entidad** es un concepto del que necesitamos conservar identidad y datos, por ejemplo un animal o un pago. Una **referencia** identifica otra entidad sin copiar todo su contenido. Estos son conceptos lógicos: la implementación puede repartirlos en tablas principales y de detalle, pero no se decide una tabla universal de eventos o una tabla por pantalla en esta etapa.

Las tablas de campos usan `campo: Tipo`. **Requerido** significa que se conserva para el estado/operación indicado; **anulable** significa que desconocido/no aplicable puede representarse como null. `Lista[T]` expresa varios elementos del negocio, no una decisión de guardar un array o JSON libre en PostgreSQL; sus relaciones se concretan en 1.7.9–1.7.10. `Ref[Entidad]` es un UUID de la entidad nombrada, no un entero, nombre ni concesión de permisos.

**BaseRegistro**, común a las entidades de negocio, contiene `id: UUID`, `created_at: Instante` y autoría de creación. Para acciones humanas `created_by: Ref[Usuario]` es obligatorio; para acciones internas automáticas es null y se conservan `created_by_type: SYSTEM` y `created_by_rule: Codigo`. Una entidad mutable agrega `version: EnteroPositivo`, `updated_at: Instante` y `updated_by`, con la misma distinción de actor humano/sistema; los cambios de un hecho inmutable se representan por versión/corrección, no por reescribir una historia desaparecida. La autoría de registros históricos puede conservar una referencia disociada según 7.1. No se exige borrar esa referencia al cancelar la cuenta.

Cuando un contrato ya asigna una identidad al cliente, se conserva como identidad del registro: Archivo.id es file_id, Operacion.id es operation_id y PaqueteDescarga.id es download_id; no se generan dos UUID independientes para representar el mismo archivo, operación o paquete. Pago.responsable_id se obtiene del actor autenticado que registra el pago, ya que su endpoint no solicita un responsable distinto; los eventos que sí permiten transcribir por otra persona mantienen ambos campos explícitos.

Los campos internos de almacenamiento no son todos editables o visibles por API. `created_by` corresponde al actor que la API puede exponer como `actor_id`; hash de contraseña, clave S3 o revisión de permisos nunca se copian indiscriminadamente a respuestas. La nulabilidad aquí expresa el significado del dato: los permisos pueden exigir omitir un campo de salida aunque exista centralmente.

**Tipos reutilizados.** UUID, Fecha, Instante, Codigo, VersionCatalogo, PesoKg, Dosis, ImporteMXN, PrecioUnitario, Fraccion, Motivo y textos/booleanos son los de 1.6.2. EnteroPositivo significa entero 1–2,147,483,647; EnteroNoNegativo incluye 0. HoraConZona corresponde a hora_efectiva. Los nombres de campos nuevos internos son referencias de diseño; las formas públicas ya definidas por DOC-002 se conservan mediante sus esquemas de lectura/escritura.

### 1.7.2 Catálogo de entidades identificadas

| Entidad o grupo lógico | Qué conserva y por qué existe | Fuente principal |
|---|---|---|
| Usuario | Identidad de la persona, independiente de teléfono, cuenta de un rancho o dispositivo | RF-01; 2.1/2.5 |
| Rancho y Asociacion | Ámbitos operativos e institucionales distintos | RF-02/03; 2.4 |
| Vinculo y Invitacion | Participación/permisos aceptados frente a propuesta aún no aceptada | RF-04; 2.1–2.3 |
| Afiliacion | Periodo y compartición institucional de un rancho, sin darle propiedad a la asociación | 2.4/7.1 |
| Animal | Identidad permanente y datos propios que continúan al transferir | RF-05/20; 5.1/7.4 |
| EstanciaAnimal y FolioEstancia | Pertenencia temporal a un rancho y folios de manejo, con correcciones sin cambiar la identidad animal | RF-05/16; 5.1/7.4 |
| IdentificadorAnimal | Arete, SINIIGA, chip o registro genealógico, separados del folio y versionados | 5.1–5.2 |
| ReferenciaProgenitorExterno y Parentesco | Ancestro conocido externo frente a vínculo parental declarado/presunto o desconocido | RF-20; 5.2 |
| EventoReproductivo y Gestacion | Empadres/diagnósticos/pérdidas y el episodio gestacional al que pertenece el parto | RF-06/15; 3.2/5.3 |
| Parto y CriaParto | Evento de nacimiento y participación de cada animal nacido, sin una segunda identidad de cría independiente de Animal | RF-06; 3.1–3.5 |
| Medicion | Observación con fecha, unidad y responsable; no solo el último peso sobrescrito | RF-05/08/15; 5.1/5.3 |
| EventoOperativo y LoteEvento | Sanidad, destete, aislamiento, reintegración, muerte y extravío como hechos tipados, con miembros exactos cuando son de lote | RF-08/11/17; 5.3/6.1/6.4/7.2–7.3 |
| Corral | Ubicación actual nombrada dentro del rancho, sin inventar un historial general de corrales | 5.3 |
| Archivo y VinculoEvidencia | Bytes/metadatos frente a su uso como evidencia de una ficha o hecho | ADR-006; 6.2 |
| Faltante | Qué impide completar un registro y quién debe resolverlo, sin sustituirlo por cero | 3.1/3.5; DOC-002 |
| Solicitud y Resolucion | Propuesta, revisión y decisión, separadas de la aplicación inmediata de un cambio | RF-07/19; 3.4 |
| Movimiento y DetalleMovimiento | Salida/traslado y datos/versiones de cada animal incluido, sin duplicar identidad global | RF-05/16; 7.3–7.4 |
| PeriodoFinanciero, Asiento y Pago | Agrupación/cierre, compromiso o hecho económico y cobro/pago real | RF-18; 8.2–8.3 |
| Auditoria | Rastro de cambios y decisiones, con actor, motivo, versiones y ámbito | RNF-08; 7.1 |
| EntradaCatalogo | Código/etiqueta/versiones usados por los datos, sin depender del texto visible actual | 5.1/6.1; DOC-002 |
| SesionDispositivo, Operacion, AutorizacionOffline, PaqueteDescarga e IntercambioXLSX | Datos de control que respaldan acceso, acuses, copias e intercambio; no son nuevos perfiles ni hechos productivos | ADR-004 a ADR-007; 4/9 |
| Ingrediente, Formula, PerfilNutricional, AsignacionDieta y Oferta | Datos de módulos ya incluidos, con versiones y campos reutilizados de DOC-002; se incorporan para no confundirlos con eventos o asientos | RF-09/21; 6.3/12 |

**Datos que no requieren otra identidad de negocio.** Una Cria es un Animal relacionado con su Parto; no se crea una segunda ficha global por ser recién nacida. Inventario, etapa administrativa, edad, último peso, genealogía de tres niveles, indicadores, saldo y totales de un parto son vistas/resultados derivados de hechos y referencias. Podrán optimizarse con proyecciones o cachés cuando exista implementación, pero no son una fuente alternativa que el usuario edite directamente. Una respuesta JSON o formulario tampoco equivale por sí mismo a una entidad persistente.

### 1.7.3 Campos de identidad, ámbitos y acceso

Todas estas entidades utilizan BaseRegistro y los campos de modificación cuando sean mutables. Fechas de servidor y autoría son calculadas, no datos que el usuario elige.

| Entidad | Campos requeridos | Campos anulables/opcionales y significado |
|---|---|---|
| Usuario | `nombre: Texto(2–120)`, `telefono: Telefono`, `email: Email`, `password_hash: Texto interno gestionado por Django`, `status: Codigo`, `phone_verified: Booleano`, `email_verified: Booleano` | `phone_verified_at`, `email_verified_at`, `suspended_at`, `closed_at: Instante nullable`; hash no se publica ni guarda en bitácoras. Cambiar teléfono no crea otro Usuario |
| Rancho | `nombre`, `pais`, `estado`, `municipio`, `localidad`, `ubicacion_descriptiva`, `timezone`: tipos de DOC-002; `official_owner_id: Ref[Usuario]` | `upp`, `direccion`, `latitude`, `longitude` anulables; coordenadas como par y datos privados. Dueño actual no se obtiene de cualquier creador de un evento |
| Asociacion | `nombre: Texto(2–120)`, `status: Codigo` | `descripcion: Texto(1–1,000) nullable`, `contacto_institucional: objeto de contacto nullable`; no replica contactos privados de productores |
| Vinculo | `user_id: Ref[Usuario]`, `scope_type: RANCH/ASSOCIATION`, referencia de ámbito correspondiente, `profile: Codigo`, `permissions: Lista[Codigo]`, `profile_version: VersionCatalogo`, `status: ACTIVE/REVOKED`, `valid_from: Instante`, `access_revision: EnteroPositivo` | `valid_until: Instante nullable`, `revocation_reason: Motivo nullable`, `principal: Booleano` para vínculo de trabajo principal. Referencias exclusivas ranch_id/association_id según 1.7.10 |
| Invitacion | `telefono: Telefono`, ámbito destino, `profile`, `permissions`, `status: Codigo`, `expires_at: Instante`, `invited_by: Ref[Usuario]` | `recipient_user_id: Ref[Usuario] nullable` hasta identificar destinatario; `accepted_at`, `cancelled_at: Instante nullable`; propuesta no es vínculo activo |
| Afiliacion | `ranch_id: Ref[Rancho]`, `association_id: Ref[Asociacion]`, `status: Codigo`, `shared_sections: Lista[Codigo]`, `terms_version: VersionCatalogo`, `requested_by: Ref[Usuario]`, `requested_at: Instante` | `active_from`, `ended_at`, `withdrawal_requested_at: Instante nullable`, referencias a solicitud/resolución nullable; `frozen_archive_ref` nullable para expediente compartido al salir |
| SesionDispositivo | `user_id`, `device_id`: UUID; `client_type: WEB/MOBILE`, `started_at`, `absolute_expires_at: Instante`, `status: Codigo`, referencia de renovación vigente protegida | `revoked_at`, `last_user_activity_at`, `reauthenticated_at: Instante nullable`; no conserva contraseña ni JWT en auditoría. MFA/OTP sigue pendiente fuera del prototipo |

Telefono y Email son los formatos de 1.6.2.C. Las verificaciones reales pueden estar pendientes: sus booleanos no se fuerzan a true para poder demostrar el prototipo. Cuenta suspendida, vínculo revocado y sesión vencida son datos distintos, no un único estado global que borre sus ámbitos.

### 1.7.4 Campos de animal, estancia e identificación

| Entidad | Campos requeridos | Campos anulables/opcionales y significado |
|---|---|---|
| Animal | `sexo: Codigo`, `raza_codigo`, `color_codigo`, versiones de catálogo usadas; `estado_registro: Codigo` calculado, `registered_at: Instante` | `fecha_nacimiento: Fecha nullable`; alternativa estimada `edad_anios`, `edad_meses`, `fecha_estimacion` anulables como grupo; `breeder_ref` nullable, `observaciones` nullable. No se guarda un nacimiento ficticio a partir de edad o peso |
| EstanciaAnimal | `animal_id: Ref[Animal]`, `ranch_id: Ref[Rancho]`, `fecha_ingreso: Fecha`, `motivo_ingreso: Codigo`, `custodian_id: Ref[Usuario]`, `status: Codigo` | `fecha_salida: Fecha nullable`, `entry_movement_id`, `exit_movement_id: Ref[Movimiento] nullable`, `corral_id: Ref[Corral] nullable`; no exige inventar el historial previo de un comprado |
| FolioEstancia | `stay_id: Ref[EstanciaAnimal]`, `folio: Texto(1–20)`, `folio_normalizado: Texto(1–20)` calculado, `valid_from: Instante` | `valid_until: Instante nullable`, `correction_id: Ref[Resolucion] nullable`, `motivo: Motivo nullable`. La corrección retira un folio anterior, no lo borra; la no reutilización por rancho sigue 5.1 |
| IdentificadorAnimal | `animal_id`, `tipo: Codigo`, `valor: Texto`, `valid_from: Instante`, `status: Codigo` | `emisor`, `evidence_id`, `retired_at`, `replaced_identifier_id` y `resolution_id` anulables; manejo 32 caracteres, demás identificadores hasta 64 según DOC-002. No equivale al folio de estancia |
| ReferenciaProgenitorExterno | `nombre_o_identificador: Texto(1–120)`, `sexo: Codigo`, `registered_by: Ref[Usuario]` | `emisor`, `folio`, `evidence_ids: Lista[Ref[Archivo]]`, fecha conocida o estimación anulables; no crea animal activo ni acceso a un rancho externo |
| Parentesco | `animal_id: Ref[Animal]`, `rol: MOTHER/FATHER`, `tipo: INTERNAL/EXTERNAL/PRESUMED/UNKNOWN`, `certeza: Codigo`, `recorded_at: Instante` | `parent_animal_id: Ref[Animal] nullable`, `external_parent_id: Ref[ReferenciaProgenitorExterno] nullable`, `motivo`, `source_pregnancy_id`, `evidence_ids`, `resolution_id` opcionales según tipo. UNKNOWN no es una referencia inventada |
| Corral | `ranch_id: Ref[Rancho]`, `nombre: Texto(2–120)`, `activo: Booleano` | `observaciones: Texto nullable`; el corral actual pertenece a la estancia, no a una propiedad global inmutable del animal |
| EntradaCatalogo | `kind`, `codigo: Codigo`, `nombre: Texto`, `catalog_version: VersionCatalogo`, `activo: Booleano`, `valid_from: Fecha` | `valid_until: Fecha nullable`, `unidad`, `base` y metadatos tipados solo donde el catálogo los defina. No se cambian significados históricos al editar etiquetas |

**Dónde vive cada dato.** `Animal.id` es global; el rancho y el folio mostrados en la API se obtienen de la estancia y folio correspondientes al ámbito/corte consultado. El nombre público `folio` de DOC-002 se conserva; no se convierte `Animal.folio` en una segunda fuente de verdad. El propietario/custodio declarado y sus periodos no equivalen a un título legal. La diferencia entre relación parental global y permisos para consultar al progenitor se concreta en 1.7.9–1.7.12, sin conceder acceso por conocer su ID.

### 1.7.5 Campos de reproducción y eventos

Los hechos incorporan `fecha_efectiva: Fecha`, `hora_efectiva: HoraConZona nullable`, `responsable_id: Ref[Usuario]` y autoría de BaseRegistro. El responsable del hecho puede ser distinto del usuario que lo transcribe. Su ámbito de captura y la estancia afectada se conservan aunque después el animal se transfiera.

| Entidad | Campos requeridos además de la base aplicable | Campos anulables/opcionales y significado |
|---|---|---|
| EventoReproductivo | `ranch_id`, `tipo: BREEDING/DIAGNOSIS/PREGNANCY_LOSS`, `animal_refs: Lista[Ref[Animal]]`, datos de fecha/responsable | Empadre: `semental_ids`, `fecha_inicio`, `fecha_fin` nullable y certeza; diagnóstico: `resultado`, `fecha_diagnostico`, protocolo/evidencia cuando aplicable; pérdida: motivo conocido o pendiente. Cada tipo usa campos tipados de 1.6.6, no un JSON de ejecución arbitrario |
| Gestacion | `mother_id: Ref[Animal]`, `ranch_id`, `status: Codigo`, referencia al diagnóstico confirmado cuando se declara confirmada | `breeding_event_id`, `diagnosis_event_id`, `father_reference`, `ended_at`, `ending_event_id` anulables para episodios históricos/incompletos. El semental sugerido se obtiene de este episodio, no del último asignado hoy |
| Parto | `mother_id: Ref[Animal]`, `ranch_id`, fecha/responsable, `registration_kind: CURRENT/HISTORICAL`, `status: Codigo` | `pregnancy_id: Ref[Gestacion] nullable`, motivos de regularización/ausencia de gestación, evidencia y reserva de captura si existió. Nacidos vivos/mortinatos son conteos derivados de CriaParto, no una lista alternativa |
| CriaParto | `birth_id: Ref[Parto]`, `animal_id: Ref[Animal]`, `client_ref: UUID`, `birth_condition: LIVE/STILLBORN` | `birth_measurement_id: Ref[Medicion] nullable`; sexo/raza/color se leen de la ficha y su versión pertinente. No copia un peso como segunda fuente editable ni crea otra identidad animal |
| Medicion | `animal_id`, `stay_id: Ref[EstanciaAnimal]`, `tipo: WEIGHT/TESTICULAR_CIRCUMFERENCE`, `valor: número`, `unidad: kg/cm`, fecha/responsable | `hito: Codigo nullable`, motivo/confirmación de valor extraordinario, `corrects_measurement_id` nullable. PesoKg o cm con precisión de 5.1; no interpola un hito ausente |
| EventoOperativo | `animal_id` o miembros de lote, `stay_id`/ámbito histórico, `tipo: Codigo`, fecha/responsable | Campos tipados por hecho: tratamiento usa Sanidad; destete peso o motivo de ausencia y destino; muerte causa conocida o pendiente; aislamiento/reintegración motivo; extravío resolución posterior. Fechas de anulación y referencias de corrección solo cuando ocurran |
| LoteEvento | `event_type: Codigo`, `ranch_id`, fecha/responsable, `included_animal_ids: Lista[Ref[Animal]]` | `excluded_animals`: lista animal/motivo, parámetros comunes de Sanidad si corresponde; cada miembro conserva resultado propio. No se reconstruye la lista aplicada a partir del corral actual |

EventoOperativo y EventoReproductivo son agrupaciones del catálogo lógico para no repetir campos comunes. Sus detalles de dominio siguen los tipos de DOC-002 (por ejemplo Sanidad con producto/versión/dosis/unidad/vía); esto no autoriza a guardar todos los tipos en una tabla sin validación o a compartir el mismo estado entre muerte, sanidad y reproducción. Las referencias y participantes de cada variante se concretan en 1.7.9–1.7.10; no se fija una tabla universal de eventos.

### 1.7.6 Campos de evidencias, solicitudes y movimientos

| Entidad | Campos requeridos | Campos anulables/opcionales y significado |
|---|---|---|
| Archivo | `file_id: UUID`, `uploader_id: Ref[Usuario]`, `purpose: Codigo`, `content_type: Texto`, `size_bytes: EnteroNoNegativo`, `input_sha256`, `status: Codigo`, clave interna S3 de objeto cuando se guarda | `stored_sha256`, versión de objeto S3, `confirmed_at`, `rejection_reason` anulables durante carga. Clave S3 no pública; input/stored hash pueden diferir al retirar metadatos |
| VinculoEvidencia | `file_id: Ref[Archivo]`, tipo y referencia del hecho/ficha respaldado, `purpose: Codigo`, `linked_at: Instante` | `unlinked_at`, `replaces_link_id`, `resolution_id` anulables. Un archivo puede respaldar un parto sin exigir otra foto por cada cría; destinos tipados exclusivos según 1.7.10 |
| Faltante | `resource_ref`, `field: ruta pública`, `motivo: Motivo`, `responsable_id`, `status: PENDING/RESOLVED`, `recorded_at: Instante` | `resolved_at`, `resolution_reason` anulables hasta completar. El estado no prueba que exista el dato: el servidor comprueba el contenido y evidencia |
| Solicitud | `kind: Codigo`, `scope_ref`, `resource_ref`, `resource_version: EnteroPositivo`, `proposed_changes: lista tipada campo/valor`, `motivo`, `status: Codigo`, `requested_by`, `requested_at` | Evidencias o explicación de ausencia, `previous_request_id`, referencia de resolución nullable. Una solicitud nueva no modifica todavía el recurso |
| Resolucion | `request_id: Ref[Solicitud]` o revisión de duplicado correspondiente, `decision: Codigo`, `motivo`, `resolved_by: Ref[Usuario]`, `resolved_at: Instante`, versión revisada | `applied_resource_version`, `compensates_resolution_id` y referencias de aplicación anulables según decisión. La resolución no se reabre ni se confunde con autoría de solicitud |
| Movimiento | `tipo: Codigo`, `origen_ranch_id`, `fecha_efectiva`, `responsable_id`, `status: Codigo` | `destino_ranch_id` nullable si externo; contraparte mínima, importe, evidencias, `confirmed_by`, `accepted_by`, `expires_at`, referencias de rectificación según tipo. No convierte propuesta pendiente en salida efectiva |
| DetalleMovimiento | `movement_id: Ref[Movimiento]`, `animal_id`, `origin_stay_id`, `origin_resource_version` | `destination_stay_id`, `folio_destino`, `destination_resource_version`, alertas reconocidas y su actor/instante, según estado. El animal conserva su UUID al crear la estancia destino |
| Auditoria | `scope_ref`, tipo/referencia de recurso, `action: Codigo`, `actor_type: USER/SYSTEM`, autor/regla según tipo, `recorded_at: Instante`, datos del hecho cuando corresponda | `before_version`, `after_version`, campos anteriores/nuevos permitidos, `motivo`, `operation_id`, `resolution_id`, `request_id` HTTP según causa. No almacena contraseña, token, secreto ni foto completa |

`resource_ref` y `scope_ref` nombran referencias lógicas, no campos API nuevos ni una autorización para aceptar un modelo arbitrario del cliente. El usuario envía únicamente las rutas/tipos permitidos por DOC-002; el servidor determina el destino autorizado. Los destinos tipados y sus restricciones se concretan en 1.7.10–1.7.13; su traducción física sigue pendiente de implementación.

### 1.7.7 Campos financieros y módulos complementarios

| Entidad | Campos requeridos | Campos anulables/opcionales y significado |
|---|---|---|
| PeriodoFinanciero | `ranch_id`, `periodo: YYYY-MM`, `status: DRAFT/PREPARED/CLOSED` | `prepared_by/at`, `closed_by/at`, `reopened_by/at`, motivo y versión del documento emitido, según acciones. Totales se calculan de asientos/pagos |
| Asiento | `ranch_id`, `period_id: Ref[PeriodoFinanciero]`, `fecha_hecho: Fecha`, `tipo: INCOME/EXPENSE`, `categoria_codigo`, `descripcion`, `importe_mxn: ImporteMXN`, `currency: MXN` | Contraparte, referencia de animal/lote/movimiento, comprobante, criterio/miembros de reparto, `adjusts_entry_id: Ref[Asiento]`. Estado pagado/saldo se calcula de Pago; no se inventa cobro por venta prevista |
| Pago | `entry_id: Ref[Asiento]`, `period_id: Ref[PeriodoFinanciero]` de fecha_pago, `fecha_pago: Fecha`, `importe_mxn: ImporteMXN`, `responsable_id` | `comprobante_id`, referencia de ajuste/compensación, motivo según acción. Permite pagos parciales sin duplicar el compromiso; PAID solo al liquidarse |
| Ingrediente | Campos de Ingrediente de 1.6.2: nombre, unidad_compra, kg_por_unidad, fuente/fecha y versión | PrecioUnitario nullable, fraccion_ms y analisis nullable como allí se define. Desconocido no es gratuito ni nutriente cero |
| Formula | nombre, base TCO, versión y lista ingrediente/version/fraccion de Formula | Perfil/versión, cantidad diaria, vigencias y datos de validación según DOC-002. El estado de evaluación no se obtiene solo del precio |
| PerfilNutricional | Campos tipados de PerfilNutricional en 1.6.2, incluyendo fuente, categoría, situación y límites | Rangos de peso, restricciones y datos de validación cuando existan. No inventa parámetros profesionales |
| AsignacionDieta | `animal_id`/miembros autorizados, `formula_id`, `formula_version`, `cantidad_diaria_kg`, `fecha_inicio`, autor/responsable | `fecha_fin`, `motivo`, referencia de reevaluación; no se modifica una fórmula validada para cambiar una asignación |
| Oferta | Campos de Oferta de 1.6.2, `ranch_id`, `status: Codigo` y autoría | Precio nullable para consultar, referencia de movimiento al cerrar por venta, instantes/actores de publicación. No incluye expediente privado o cobro automático |

Los tipos compartidos ya detallados en DOC-002 se incorporan por referencia para que su definición no diverja. Relacionar un Asiento con un animal o un Movimiento no concede permiso para leer finanzas. La lista de miembros de un reparto, dieta o evento no implica almacenar copias de fichas completas dentro del asiento o fórmula.

### 1.7.8 Datos de control que respaldan la integridad

| Entidad | Campos requeridos | Campos anulables/opcionales y significado |
|---|---|---|
| Operacion | `operation_id`, `author_id: Ref[Usuario]`, `device_id`, `ranch_id`, `kind`, huella normalizada, contenido tipado necesario, `status`, `received_at` cuando se recibe | `base_version`, `supersedes_operation_id`, autorización/contexto de captura, recurso/versión resultado y error seguro nullable. Acuse es la vista pública del resultado durable, no otro hecho productivo independiente |
| AutorizacionOffline | `id`, `user_id`, `device_id`, ámbitos/permisos de la validación, revisión de acceso, `server_reference_at`, `expires_at` | Datos de invalidación/revocación si ocurren. No es un JWT de siete días ni una identidad nueva del usuario |
| PaqueteDescarga | `download_id`, `user_id`, `device_id`, `ranch_id`, `schema_version`, selección, corte, referencia de autorización, revisión de acceso, manifiesto y partes congeladas | Instante de confirmación, invalidación y faltantes de archivos, según fase. Partes/archivos usan el manifiesto de ADR-007; no mezclan cola y copia de consulta |
| IntercambioXLSX | `id`, `kind: IMPORT/EXPORT`, `ranch_id`, `actor_id`, versión de plantilla, alcance, estado y referencia al archivo/informe preparado | Unidades, resultados/acuses, corte, confirmación y vencimiento de retención según importación/exportación de 9. No trata F-11 fuente como importación operativa |

La cola SQLite conserva la identidad de la operación y una copia protegida del contenido antes de enviarla; no requiere una segunda identidad de negocio al recibirla en PostgreSQL. Los datos de sesión, deduplicación, retención y descarga aplican las reglas existentes; no se declaran instalados sistemas de colas, tareas o tablas reales.

<a id="relaciones-doc003"></a>

### 1.7.9 Relaciones y cardinalidades

**Cómo leerlas.** `1` significa exactamente uno, `0..1` opcional y como máximo uno, `0..N` ninguno o varios y `1..N` al menos uno. Un animal tiene muchas estancias históricas, pero cada estancia identifica un solo animal. Una referencia no concede permiso de consulta. Las relaciones históricas incluyen registros retirados; se señalan aparte los límites vigentes.

| Desde → hacia | Cardinalidad y referencia | Regla del significado |
|---|---|---|
| Usuario → Vinculo | Usuario 1 → 0..N vínculos; vínculo tiene 1 usuario y 1 ámbito | Una cuenta participa en varios ranchos/asociaciones con perfiles separados |
| Rancho/Asociacion → Vinculo | Cada ámbito 1 → 0..N vínculos | Un vínculo pertenece exclusivamente a un rancho o una asociación |
| Rancho → dueño oficial | Rancho tiene 1 official_owner_id; usuario puede custodiar 0..N ranchos | Corresponde a vínculo OWNER activo; no se atribuye título legal |
| Invitacion → Vinculo | Invitación aceptada produce 0..1 vínculo; vínculo admite 0..N invitaciones históricas | Reiterar aceptación no duplica vínculos; el dueño inicial puede no tener invitación |
| Rancho/Asociacion → Afiliacion | Cada lado 1 → 0..N afiliaciones históricas; afiliación tiene 1 de cada lado | Máximo una afiliación institucional activa por rancho |
| Animal/Rancho → EstanciaAnimal | Cada lado 1 → 0..N estancias; estancia tiene 1 animal y 1 rancho | Sin dos pertenencias efectivas simultáneas; transferir cambia estancia, no UUID |
| EstanciaAnimal → FolioEstancia | Estancia confirmada 1 → 1..N folios históricos; folio tiene 1 estancia | Solo un folio vigente; los retirados no vuelven a quedar libres |
| Animal → IdentificadorAnimal | Animal 1 → 0..N identificadores | Tipo/emisor distinguen identidades oficiales y de manejo |
| Animal → Parentesco | Animal 1 → 0..N registros históricos; máximo 1 vigente por rol MOTHER/FATHER | Desconocido no es un animal ficticio común a todos |
| Parentesco → progenitor | 0..1 Animal o 0..1 ReferenciaProgenitorExterno según tipo; UNKNOWN sin ambos | Un progenitor puede tener 0..N descendientes; no abre datos privados de su rancho |
| Madre → Gestacion | Animal 1 → 0..N episodios; episodio tiene 1 madre | Conserva origen/diagnóstico y cierre, sin consultar el semental actual |
| EventoReproductivo → participantes | Evento 1 → 1..N participaciones Animal/rol | Empadre admite varias madres/sementales; diagnóstico/pérdida corresponde a madre/episodio concreto |
| Gestacion → Parto | Gestación 1 → 0..1 parto efectivo; parto tiene 0..1 gestación | Histórico sin episodio conserva motivo y revisión, no inventa un diagnóstico |
| Madre → Parto | Animal 1 → 0..N partos; parto tiene 1 madre | La transferencia no elimina historial reproductivo |
| Parto → CriaParto → Animal | Parto confirmado 1 → 1..N CriaParto; cada participación tiene 1 parto y 1 animal; animal 0..1 nacimiento efectivo | CriaParto no es otra identidad animal; comprado puede no tener parto documentado |
| Animal/Estancia → Medicion | Cada uno 1 → 0..N mediciones; medición tiene 1 animal y 1 estancia | Estancia y fecha/contexto coherentes; último peso es consulta |
| Animal/Estancia → EventoOperativo | Evento individual tiene 1 animal y 1 estancia; ambos admiten 0..N eventos | El hecho conserva contexto histórico aunque el animal se transfiera |
| LoteEvento → ParticipacionLote | Lote confirmado 1 → 1..N participaciones; participante tiene 1 lote, 1 animal y 1 estancia | Se conserva incluido/excluido y resultado; no se reconstruye con el corral actual |
| Corral → EstanciaAnimal | Corral 1 → 0..N asignadas; estancia 0..1 corral actual | Mismo rancho; sin corral no significa ficha inexistente |
| Archivo → VinculoEvidencia → destino | Archivo 1 → 0..N vínculos; vínculo tiene 1 archivo y 1 destino tipado | Una foto puede respaldar el parto o varias fichas permitidas sin duplicar bytes |
| Recurso → Faltante | Recurso 1 → 0..N faltantes; faltante tiene 1 destino y 1 responsable | Varias carencias coexisten; completar una no elimina las demás |
| Recurso → Solicitud | Recurso 1 → 0..N solicitudes; solicitud tiene 1 objetivo principal y su versión | La versión revisada no concede autoridad para editarlo |
| Solicitud → Resolucion | Solicitud 1 → 0..1 resolución definitiva; resolución tiene 1 solicitud | Compensación por otra solicitud/resolución, no reabrir la anterior |
| Movimiento → DetalleMovimiento → Animal | Movimiento 1 → 1..N detalles; detalle tiene 1 movimiento, 1 animal y 1 estancia origen | La propuesta pendiente no produce aún una estancia destino efectiva |
| DetalleMovimiento → estancias | 1 origen y 0..1 destino | Aceptación crea estancia del mismo animal; salida externa no fabrica destino |
| Rancho → PeriodoFinanciero → Asiento | Rancho 1 → 0..N periodos; periodo 1 → 0..N asientos; asiento tiene 1 periodo y rancho | Periodo vacío es posible; totales calculados de hechos y pagos |
| Asiento → Pago | Asiento 1 → 0..N pagos; pago tiene 1 asiento | Compromiso sin pago o pagos parciales, sin duplicar importe; cada Pago pertenece además a 1 periodo de caja del mismo rancho |
| Asiento → animal/movimiento/lote | 0..1 referencia por contexto permitido | Referencias compatibles no convierten un gasto en varios asientos |
| Formula → DetalleFormula → versión de Ingrediente | Fórmula/versión 1 → 1..N detalles; detalle fija 1 ingrediente/versión | No cambia un cálculo histórico con el precio vigente de hoy |
| PerfilNutricional → Formula | Perfil/versión 1 → 0..N fórmulas; borrador 0..1 perfil/versión | Sin perfil completo no se acredita validación profesional |
| AsignacionDieta → Animal y Formula | Animal 1 → 0..N asignaciones; cada una fija 1 animal y 1 fórmula/versión | Selección por lote se expande a participantes explícitos |
| Animal/Rancho → Oferta | Animal 1 → 0..N ofertas históricas; oferta tiene 1 animal y 1 rancho publicador | Estancia, audiencia y permiso comercial deben ser válidos |
| Actor/ámbito → Auditoria | Cada lado 1 → 0..N registros, cada uno con causa y destino permitido | Revocación no borra autoría; minimización/disociación según 7.1 |
| Usuario/dispositivo → SesionDispositivo | Cuenta 1 → 0..N sesiones; sesión tiene 1 usuario y device_id | UUID de instalación no autentica solo |
| Usuario → Operacion | Cuenta 1 → 0..N operaciones; operación tiene 1 autor/ámbito y 0..1 resultado principal | Un parto produce varias crías con una sola identidad de operación |
| AutorizacionOffline → Operacion/PaqueteDescarga | Autorización 1 → 0..N capturas/paquetes de su cuenta/dispositivo | Referenciarla no renueva su vigencia ni amplía permisos |
| IntercambioXLSX → unidades/partes | 1 → 1..N unidades de importación o partes de exportación, salvo selección sin filas advertida | Cada unidad conserva operación/acuse; parto/crías indivisible |

**Mapa del núcleo.** Es un diagrama lógico de referencias, no una base de datos creada. La tabla anterior precisa las condiciones de vigencia.


[Mapa general del núcleo](../diagramas/02_entidad_relacion.md#nucleo-original) y [vistas ER por dominio](../diagramas/02_entidad_relacion.md), con claves y notas sobre vigencia, exclusividad y relaciones opcionales.

### 1.7.10 Referencias tipadas y detalles de participación

Se concretan estos detalles de soporte; no agregan funciones ni una API que acepte nombres arbitrarios de modelos.

| Referencia/detalle | Forma lógica y campos | Garantía requerida |
|---|---|---|
| Ámbito de Vinculo/Invitacion | scope_type, ranch_id/association_id; solo una referencia no nula | Tipo coincide con referencia; invitación institucional no da acceso veterinario automático al rancho |
| ParticipanteReproductivo | event_id, animal_id, stay_id, rol madre/semental, certeza cuando proceda | FK concretas; animal/estancia coherentes y participación única por evento/animal/rol |
| ParticipacionLote | batch_id, animal_id, stay_id, inclusion_status INCLUDED/EXCLUDED, motivo nullable, event_id nullable, resultado/acuse | EXCLUDED exige motivo y no evento aplicado; INCLUDED identifica el hecho individual aceptado |
| DetalleFormula | formula_id/version, ingrediente_id/version, fraccion | Referencias a versiones conservadas, no solo cabecera mutable |
| Participación de dieta | selección, animal/estancia, fórmula/versión, cantidad y fechas | Participantes explícitos, no una consulta futura del corral |
| Reparto de Asiento | entry_id, animal_id, criterio, importe o animal_dias según tipo | Un origen y miembros explícitos; suma validada como unidad |
| Objetivo de Solicitud/Resolucion | FK concreta a Parto, Animal, evento de muerte, trámite de identificación, Afiliacion o Movimiento según kind | Exactamente un objetivo principal compatible; consolidación declara segundo Animal y versiones |
| Destino de Evidencia/Faltante | FK permitida a Animal, Parto, evento compatible, referencia externa, Solicitud, Movimiento, Asiento o versión nutricional según propósito | Exactamente un destino; no solo texto modelo+UUID sin integridad |
| Auditoría/operación | Actor, operación/resolución y destino de negocio tipados, versiones capturadas | Conservar identidad/disociación según retención; no apuntar un UUID histórico a otra entidad |

Los detalles usan BaseRegistro y tipos de DOC-002. Se concreta ranch_id en FolioEstancia y en detalles que necesiten verificar ámbito; es de servidor y corresponde a la estancia referida, no una segunda fuente de pertenencia. Las referencias inversas son navegación de la misma relación: por ejemplo el campo de resolución consultable en Solicitud no obliga a almacenar dos FK obligatorias circulares.

**Referencias variables.** Cada entidad tiene un conjunto pequeño de destinos explícitos por propósito. Se traducen a FK concretas y exclusividad, mediante columnas de destino o tablas de vínculo específicas por tipo. No se usa modelo/id genérico como única protección. La elección física se verifica al implementar y no cambia los destinos válidos del contrato lógico.

**Referencias versionadas.** Ingrediente, fórmula y perfil usados apuntan al registro inmutable de identidad/versión conservado; si existe cabecera mutable, no se usa suponiendo que conserve valores anteriores. Catálogos usan código+versión. Su conservación sigue las reglas de historial y retención de 7.1 y los contratos de DOC-002.

<a id="restricciones-doc003"></a>

### 1.7.11 Niveles de protección

1. **Contrato/validación:** tipos, campos, límites y errores comprensibles de DOC-002. Una comprobación del formulario no evita dos altas simultáneas.
2. **Base de datos:** identidad, referencias, valores locales y unicidad declaradas, también ante peticiones concurrentes.
3. **Servicio y transacción:** permisos, versiones, intervalos, sumas, genealogía y cambios conjuntos de varias filas; todo se confirma o revierte como unidad.

BD significa restricción persistente prevista, SV validación del servicio y TX operación atómica/coordinada. No son comprobaciones ya implementadas. Un CHECK local no valida por sí solo otra tabla, la suma de pagos o el árbol genealógico completo. Se elige la herramienta más sencilla que cubra realmente la regla, sin agregar un motor externo de políticas.

### 1.7.12 Restricciones de identidad, pertenencia y genealogía

| Tema | Regla y protección prevista | Ejemplo que debe impedirse |
|---|---|---|
| Identidad | BD: UUID primario estable; SV: no sustituir Animal.id al transferir/corregir/importar | Crear otra ficha global al cambiar de dueño |
| Contactos | BD: teléfono/correo normalizados únicos en cuentas vigentes según recuperación; SV: número reciclado no hereda cuenta/vínculos | Recuperar identidad solo por poseer ahora un teléfono |
| Ámbito exclusivo | BD: solo un destino de rancho/asociación y tipo coincidente por vínculo/invitación | Permisos de dos ámbitos mezclados en una concesión |
| Vínculo vigente | BD: como máximo uno activo por usuario y ámbito; SV/TX conserva historial | Aceptar dos veces y duplicar privilegios |
| Dueño oficial | FK a Usuario; SV/TX exige vínculo OWNER activo y continuidad, salvo suspensión protegida de 2.2 | Un codueño retira al oficial |
| Afiliación | BD: como máximo una afiliación en ACTIVE o WITHDRAWAL_PENDING por rancho; SV/TX trata las pendientes sin abrir otra afiliación efectiva | Dos afiliaciones activas simultáneas |
| Estancias | BD: como máximo una abierta vigente por Animal; SV/TX comprueba no solapamiento efectivo, también retroactivo | Pertenencia confirmada simultánea a dos ranchos |
| Folios | BD: ranch_id+folio_normalizado único en vigentes/retirados, sin liberar al salir; un folio vigente por estancia | Reusar OV-001 del animal vendido en otra cría |
| Folio/estancia | FK y SV/TX: ranch_id coincide con stay_id, derivado en servidor | Usar un folio de otro rancho |
| Identificadores | BD/SV: SINIIGA completo no se asigna a dos animales; manejo según rancho/tipo/emisor; historia y ceros preservados | Repetir identificación oficial en dos fichas |
| Tipo de progenitor | BD: referencias interna/externa exclusivas; UNKNOWN sin ambas; SV: motivo/certeza compatibles | UNKNOWN con un padre genéticamente verificado enlazado |
| Rol parental | BD: como máximo uno vigente por animal/rol; conserva historial retirado | Dos madres efectivas sin corrección o incertidumbre |
| Autorreferencia | BD: parent_animal_id distinto de animal_id; SV en referencia externa enlazada a identidad canónica | Un animal progenitor de sí mismo |
| Ciclos | SV/TX: recorrer ancestros y serializar cambios de filiación al comprobar/guardar | A hijo de B y B hijo de A enviados simultáneamente |
| Fechas/sexo parentales | SV: fechas exactas y sexo compatibles; dudas/estimaciones siguen revisión sin inventar certeza | Progenitor nacido después del descendiente |
| Gestación/parto | FK/SV: misma madre/ámbito; como máximo un parto efectivo por episodio confirmado | Usar una gestación ajena porque existe el UUID |
| Nacimiento | BD: una participación efectiva CriaParto por Animal y client_ref único por parto | Una cría duplicada o con dos nacimientos efectivos |
| Parto no vacío | SV/TX: al menos una cría y todas sus fichas/vínculos juntos; BD referencias/unicidad | Guardar media unidad si falla la segunda cría |
| Medición/evento | FK/SV/TX: animal, estancia y fecha/contexto histórico coherentes | Peso de B bajo la estancia del animal A |
| Lote | BD: animal no repetido por lote; SV/TX: incluido/excluido y resultado coherentes | Aplicar tratamiento al animal excluido |
| Corral | FK/SV: mismo rancho; desactivar con asignados exige reubicación | Asignar corral ajeno desde un campo oculto |
| Referencia y permiso | SV: filtrar ámbito/corte y campos antes de serializar | Leer el expediente privado de un ancestro por su UUID |

Al repetir contexto de rancho, la traducción a BD deberá garantizar la combinación mediante referencia compuesta o vínculo específico cuando sea necesario. Si el ORM no la expresa directamente se documentará su migración/verificación; no se declara cubierta con un CHECK sobre una columna. La validación de servicio sigue siendo obligatoria.

**Fechas de estancia.** Se conserva precisión conocida sin inventar medianoche. Una transferencia del mismo día cierra origen y abre destino como actos consecutivos de la misma transacción. Cuando el orden afecta hechos históricos y no puede justificarse, se remite a revisión antes de confirmar; no se elige al último recibido como dueño verdadero. Referencias de entrada/salida y secuencia documentada interpretan el corte sin solapar periodos ni destruir historia.

### 1.7.13 Restricciones de aplicación, dinero y controles

| Tema | Regla y protección prevista | Ejemplo que debe impedirse |
|---|---|---|
| Datos locales | BD+contrato: precisión, unidades, positivos, fracciones, nulos condicionados y fechas coherentes | Peso 0 para encubrir medición desconocida |
| Provisionalidad | SV: faltantes permitidos y responsables; completitud calculada | Forzar COMPLETE con datos/evidencia desconocidos |
| Evidencia | FK a archivo/destino; SV: propósito/ámbito, contenido real, tamaño y huellas | Adjuntar foto ajena o validar solo extensión JPG |
| Archivo versionado | BD: clave de objeto inmutable por file_id; SV: repetición no crea otra evidencia | Sobrescribir foto o repetir alta de ficha |
| Solicitud tipada | FK/exclusividad del objetivo; SV: cambios permitidos y versión revisada | Cambiar propietario con una solicitud de peso |
| Resolución | BD: una definitiva por solicitud; SV/TX: pendiente, revisor competente e independiente en institucional | Dos revisores aplican dos veces el cambio |
| Versión optimista | SV/TX: comparación/incremento juntos | Guardar sobre versión 4 después de perder una edición concurrente |
| Traslado | BD: animal único por movimiento y referencias; SV/TX: todo el lote o nada | Mover uno de dos si otro tiene folio destino ocupado |
| Terminales | SV/TX: muerte/sacrificio/salida solo revierten por ruta autorizada de error documentado | Resucitar una muerte real por PATCH |
| Periodo | BD: único rancho+mes; FK/SV: Asiento por fecha_hecho y Pago por fecha_pago, ambos del mismo rancho | Mezclar ranchos o imputar un pago posterior a la caja del mes de compromiso |
| Pagos | BD: importe positivo/referencias; SV/TX: total aplicado no excede compromiso | Dos pagos concurrentes de 600 para compromiso de 1,000 |
| Alta PAID | SV/TX: asiento y Pago real juntos con fecha_pago de entrada | Declarar pagado sin cobro/pago que lo respalde |
| Reparto | BD: miembros no repetidos; SV/TX suma al origen con redondeo/residuo de 8.2 | Contar el gasto completo por cada animal |
| Cierre | SV/TX: ajuste/reapertura autorizados, conservando hechos/documentos | Reescribir pagos de mes cerrado vía Excel |
| Nutrición | FK a versiones conservadas; BD identidad+versión única; SV proporciones suman 1 con tolerancia | Cambiar un costo histórico con receta actual |
| Validación profesional | SV: perfil competente y resultados completos, no bandera editable | validated=true enviado por trabajador |
| Oferta | SV: animal/estancia/publicador/audiencia válidos; retiro al dejar de estar disponible | Vender publicado un animal ya transferido sin permiso |
| Idempotencia | BD: cuenta+operation_id únicos; SV/TX: huella común entre ruta y sync | Duplicar por enviar a births y sync |
| Acuse | SV/TX: cambio/resultado juntos; fallo inesperado revierte ambos | CONFIRMED sin cambio guardado |
| Offline | FK a autorización histórica propia; SV: vigencia, incertidumbre, corte y retiro | Aprobar solo por reloj editable una captura posterior al retiro |
| Copia | SV: cuenta/permisos/partes/manifiesto antes de activar; cola separada | Sobrescribir pendiente con copia central |
| Historia | Referencias protegidas; SV: corrección/anulación sin cascada destructiva | Borrar Usuario y con él partos/pagos/evidencias |

**Identidad de operación.** Si operation_id es clave primaria global, una colisión de otro autor no devuelve su acuse ni permite reutilizar la identidad. La consulta sigue siendo de la propia cuenta y las referencias de negocio no se reemplazan. La garantía pública por cuenta/operación de ADR-005 no se debilita por usar una clave interna global.

**Coordinación de concurrencia.** Se usarán transacciones acotadas y coordinación del recurso compartido: Animal al aceptar/corregir pertenencias, Solicitud al resolver, Asiento al pagar, Periodo al cerrar y Operacion al aplicar. Cambios de filiación usan un único punto de coordinación transaccional del dominio para comprobar/escribir el grafo; no dos comprobaciones aisladas fuera de transacción. Varios animales se coordinan en orden estable de identidad. Se traduce a modelos sin agregar servicios externos ni afirmar que un formulario cubre la regla.

**Límite transaccional.** PostgreSQL confirma negocio, operación y auditoría mínima juntos; S3 no participa en esa misma transacción. Archivos siguen estados recuperables de ADR-006: foto fallida deja evidencia pendiente y no otro parto. Caducidades/purgas comprueban vínculos y estados antes de actuar; una cascada de borrado no conoce esas reglas.

**Errores.** Datos inválidos usan 400; folios/versiones/estados los 409 documentados; permisos y recursos ajenos 403/404 de DOC-002. Un fallo esperado de unicidad se traduce al error de dominio, sin SQL al cliente. No se convierte cualquier excepción de BD en folio duplicado. Fallo inesperado: 500 seguro, request_id y sin acuse falso.

### 1.7.14 Casos de comprobación de relaciones y restricciones

Son casos de diseño para ejecutar al implementar, no pruebas realizadas ni nuevos escenarios A numerados.

| Caso ficticio | Resultado esperado |
|---|---|
| Ana dueña en Norte y trabajadora en Sur | Una cuenta, dos vínculos/permisos distintos |
| Animal X sale de Norte y entra a Sur | Misma identidad, origen cerrado y destino creado al aceptar |
| Dos altas simultáneas de OV-001 | Una asignación; otra conflicto sin alta parcial |
| Parto de dos crías con referencia inválida en la segunda | Sin parto efectivo o cría parcial; captura/rechazo conservado según contrato |
| Comprado sin nacimiento documentado | Ficha/estancia sin Parto local inventado |
| A→B y B→A parentales concurrentes | No se confirma un ciclo |
| Solicitud con versión objetivo ya cambiada | Conflicto, sin aplicar ni duplicar resolución |
| Dos pagos de 600 sobre compromiso 1,000 | No se confirma 1,200 ni saldo negativo |
| Una foto respalda parto/dos crías | Un archivo, vínculos permitidos y bytes no duplicados obligatoriamente |
| Operación llega por ruta directa y sync | Un efecto/acuse; contenido cambiado provoca conflicto |
| Retiro de usuario con partos históricos | Acceso bloqueado según caso, autoría e historia conservadas |
| Excel referencia un corral ajeno | Unidad rechazada sin ampliar ámbito o pertenencia |

**Referencias técnicas consultadas el 17 de noviembre de 2026.** [Restricciones de PostgreSQL](https://www.postgresql.org/docs/current/ddl-constraints.html), [restricciones de Django](https://docs.djangoproject.com/en/stable/ref/models/constraints/) y [transacciones de Django](https://docs.djangoproject.com/en/stable/topics/db/transactions/) sustentan referencias/unicidad/comprobaciones locales y cambios conjuntos. Las reglas de pertenencia, genealogía, privacidad y dinero son del SRS/diseño OviApp; no garantías automáticas de esas tecnologías.

<a id="normalizacion-3fn"></a>

#### Normalización del registro de un parto

El [ER de gestaciones, partos y genealogía](../diagramas/02_entidad_relacion.md#er-reproduccion) identifica las entidades y referencias del ejemplo.

Para la revisión de Bases de Datos, el ejemplo parte de una ficha plana con un parto, sus crías y el nombre del rancho. Repetir la fecha del parto y el nombre del rancho por cada cría permite que las copias difieran cuando se corrige una fila.

| Paso | Aplicación al modelo lógico |
|---|---|
| 1FN | Cada cría se representa en una fila de `CriaParto`, con una condición de nacimiento individual. La lista de crías del formulario se descompone al persistirla |
| 2FN | La clave alternativa `(birth_id, client_ref)` identifica la participación de una cría. La fecha, la madre y el rancho dependen solo de `birth_id`, por lo que se guardan en `Parto`. La condición de nacimiento pertenece a la participación |
| 3FN | `Parto.ranch_id` referencia a `Rancho`, cuyo nombre depende de `Rancho.id`. La raza y el sexo dependen de `Animal.id`, referenciado desde `CriaParto.animal_id`. El reporte consulta esos datos por relación; los conteos se derivan de las filas de crías |

La demostración del ejemplo consiste en registrar dos crías en un mismo parto y mostrar que un cambio al nombre del rancho se realiza en una sola entidad. Para defender 3FN en el esquema completo se requiere revisar todas las claves candidatas, dependencias funcionales y tablas de relación de la versión que se presente. Los campos de listas en el contrato de API, las proyecciones y los registros de auditoría deben distinguirse del esquema relacional normalizado.

<a id="estados-doc003"></a>

### 1.7.15 Dimensiones de estado y significado

**Principio:** los estados describen preguntas distintas. Un registro puede estar guardado y confirmado, tener un dato provisional y seguir sin fotografía. Ninguno de esos estados acredita validación clínica, autorización institucional o propiedad legal. La aplicación cambia estados como resultado de acciones permitidas y datos comprobados, nunca porque el cliente envíe un texto de estado por PATCH.

| Dimensión | Qué significa y fuente de verdad | Qué no debe confundirse |
|---|---|---|
| Borrador | Captura no confirmada, local o recurso servidor expresamente DRAFT como propuesta de traslado | No es un animal incorporado ni un pago aplicado; descartar un borrador local no anula un hecho guardado |
| Recepción de operación | Acuse durable de ADR-005: CONFIRMED, EVIDENCE_PENDING, UNDER_REVIEW, CONFLICT o REJECTED | CONFIRMED acredita el efecto de esa operación: crear una solicitud no equivale a aprobarla |
| Calidad de ficha | COMPLETE, PROVISIONAL, EVIDENCE_PENDING, UNDER_REVIEW, ANNULLED, calculados de datos y decisiones | No determina por sí sola si el animal está vivo, en gestación o vendido |
| Vigencia del hecho | EFFECTIVE, ANNULLED o SUPERSEDED como dato interno de historial | Anular un registro equivocado no borra evidencia ni convierte una muerte real en un animal vivo |
| Inventario | ACTIVE, TRANSFER_PENDING, EXITED, MISSING, DEAD, SLAUGHTERED, ANNULLED | La reserva/propuesta de transferencia no cambia pertenencia hasta aceptar; extraviado no es muerto |
| Etapa | SUCKLING, REARING, YOUNG, ADULT, OLDER según 5.3 | Edad no acredita aptitud reproductiva; el destete real determina fin de lactante |
| Gestación | NO_DIAGNOSIS, EXPOSED, CONFIRMED, ENDED_BY_BIRTH, ENDED_BY_LOSS | Empadre no es diagnóstico confirmado; cierre por pérdida no crea nacimientos |
| Lactancia de la madre | Ciclo con crías lactantes, finalizado por destete, sin crías activas/requiere revisión; Por confirmar si no hay información suficiente | No se declara que la leche se detuvo biológicamente por cerrar un ciclo administrativo |
| Sanidad y ubicación | Hechos/alertas vigentes y corral actual de la estancia | Tratamiento, aislamiento y gestación pueden coexistir; Sin alerta registrada no es certificado de salud |
| Trámite | Estado propio de invitación, solicitud, afiliación o resolución | No usa una columna global que sustituya la validez del vínculo o la ficha |
| Finanzas | Estado de periodo y cobros/pagos efectivos del compromiso | Cerrar periodo no paga compromisos; saldo cero no significa ausencia de movimientos |

**Calidad y faltantes simultáneos.** Faltante conserva cada carencia por separado. Para el único resumen `estado_registro` de la API se usa esta prioridad: ANNULLED por anulación autorizada; UNDER_REVIEW solo cuando el alta misma está pendiente de admisión; PROVISIONAL si faltan datos distintos de evidencia; EVIDENCE_PENDING si únicamente falta evidencia requerida; COMPLETE si están completos los datos/evidencias exigidos. El resumen no elimina alertas, faltantes o la decisión pendiente que lo justifican. Una nueva corrección pendiente de una ficha ya admitida no cambia esa ficha a UNDER_REVIEW ni aplica su propuesta.

Un posible duplicado o un ingreso aún no admitido conserva captura y acuse en revisión, sin crear otra identidad efectiva con estancia activa para inflar el inventario. Una ficha provisional aceptada sí representa un animal real y cuenta conforme al SRS; un borrador, rechazo o captura duplicada en revisión no se cuenta como otra ficha viva.

### 1.7.16 Transiciones de negocio y autorización

Las transiciones siguientes son del modelo lógico y reutilizan las acciones/permisos de DOC-002. Una transición no enumerada se rechaza como STATE_CONFLICT; cuando la entrada es inválida se aplica VALIDATION_ERROR y cuando falta permiso 403/404 según ámbito. Toda acción sensible conserva motivo, versión y auditoría; los cambios conjuntos siguen las transacciones de 1.7.13.

| Recurso/estado inicial | Acción y condición | Estado/efecto resultante |
|---|---|---|
| Cuenta ACTIVE | Suspensión por seguridad competente | SUSPENDED y sesiones revocadas; no transfiere ranchos ni borra autoría |
| Cuenta SUSPENDED | Recuperación/revisión autorizada | ACTIVE solo tras comprobación prevista; no basta reiniciar el cliente |
| Cuenta ACTIVE/SUSPENDED | Cancelación verificada y procedimiento de 7.1 | CLOSED con bloqueo/disociación cuando corresponda; conserva historia de otros actores |
| Sesión vigente | Vencimiento, cierre, recuperación o revocación | Expirada/revocada; no se renueva contra regla central ni borra cola |
| Captura en borrador | Confirmar localmente con datos permitidos y espacio suficiente | Operación persistida En dispositivo; aún no acuse central ni alta efectiva de servidor |
| Operación no recibida | Enviar con permisos, integridad y versiones válidos | CONFIRMED o EVIDENCE_PENDING; efecto de negocio/acuse juntos |
| Operación recibida | Excepción de tiempo, posible duplicado o revisión institucional | UNDER_REVIEW; recepción durable, sin afirmar aplicado al inventario |
| Operación UNDER_REVIEW | Revisor competente admite/rechaza y confirma una sola vez | CONFIRMED/EVIDENCE_PENDING, REJECTED o CONFLICT según resultado; conserva la captura y decisión |
| Operación EVIDENCE_PENDING | Evidencia requerida recibida/validada por su operación propia | Puede actualizarse a CONFIRMED sin reejecutar el alta; se conserva la evolución del resultado y sus referencias |
| Operación CONFLICT/REJECTED | Usuario corrige y confirma otra intención autorizada | Nueva operación con supersedes_operation_id; la anterior no cambia su contenido ni se reenvía como si fuera nueva |
| Identificador vigente | Reposición/rectificación aprobadas por autoridad competente | Anterior retirado y nueva versión/referencia vigente del mismo animal, sin liberar identidad oficial para otra ficha |
| Catálogo activo | Desactivación central autorizada | No elegible para nuevas capturas; datos/versiones anteriores siguen interpretables |
| Folio vigente | Corrección autorizada con unicidad verificada | Nuevo folio vigente de esa estancia; anterior retirado y reservado, sin cambiar Animal.id |
| Ficha PROVISIONAL/EVIDENCE_PENDING | Completar datos permitidos/evidencia, por trámite si el dato está protegido | Resumen recalculado; COMPLETE solo si se resolvieron todos los requisitos de esa ficha |
| Hecho EFFECTIVE | Corrección o anulación autorizadas, con versión vigente | Versión previa SUPERSEDED o hecho ANNULLED; no se elimina el original |
| Inventario ACTIVE | Dueño confirma propuesta válida de traslado | TRANSFER_PENDING en origen; pertenencia aún en origen |
| Transferencia pendiente | Dueño destino acepta lote completo, folios/fechas/versiones válidos | Movimiento ACCEPTED; estancia origen cerrada y destino nueva; origen muestra salida histórica |
| Transferencia DRAFT/PENDING_ACCEPTANCE | Cancelación permitida, rechazo de destino o vencimiento de pendiente | CANCELLED/REJECTED/EXPIRED; se libera reserva, sin salida ficticia; DRAFT no caduca por el plazo de propuesta hasta confirmarse |
| Inventario ACTIVE | Registro factual de muerte/sacrificio permitido | DEAD/SLAUGHTERED desde fecha efectiva, con historia; no transición libre de vuelta |
| Inventario ACTIVE | Reportar extravío con datos exigidos | MISSING; no se declara muerte |
| Inventario MISSING | Recuperación registrada y autorizada | ACTIVE si no existen eventos terminales incompatibles; conserva reporte |
| Registro de muerte/salida erróneo | Anulación/rectificación competente, sin hechos posteriores incompatibles | Recalcula situación válida anterior; no cuenta dos veces por reintento |
| Inventario EXITED | Reingreso legítimo mediante nuevo movimiento/estancia autorizados | Nueva pertenencia con misma identidad animal; no se reabre arbitrariamente la estancia anterior |
| Cría SUCKLING | Destete real de esa cría, con peso o motivo de ausencia | Etapa calculada según 5.3; solo crías seleccionadas. Madre finaliza ciclo al destetar todas las activas |
| Madre con crías lactantes | Mueren todas las activas | Sin crías activas/requiere revisión; no destete o dieta clínica automáticos |
| Gestación NO_DIAGNOSIS/EXPOSED | Veterinario confirma diagnóstico válido | CONFIRMED; diagnóstico negativo/inconcluso conserva su hecho sin declarar preñez |
| Gestación CONFIRMED | Parto o pérdida documentada | ENDED_BY_BIRTH o ENDED_BY_LOSS; guarda evento causante y certeza |
| Invitación PENDING | Destinatario acepta, emisor/ámbito vigentes y contacto verificado en versión real | ACCEPTED y vínculo efectivo una vez; prototipo solo cuentas ficticias según 1.1 |
| Invitación PENDING | Rechazo, cancelación autorizada o fin de vigencia | REJECTED/CANCELLED/EXPIRED; sin vínculo nuevo |
| Invitación vigente no aceptada o caducada | Reenvío interno autorizado por emisor | Nueva vigencia PENDING con rastro de reenvío; no revive ACCEPTED/REJECTED/CANCELLED ni envía mensajes externos |
| Vínculo ACTIVE | Retiro autorizado | REVOKED con fecha/revisión de acceso; no se reabre el registro revocado. Nueva concesión requiere nuevo vínculo aceptado conforme al flujo |
| Afiliación PENDING | Revisor asignado aprueba/rechaza | ACTIVE o REJECTED; no autoaprobación ni facultad veterinaria automática |
| Afiliación ACTIVE | Dueño pide salida | WITHDRAWAL_PENDING; detiene compartición opcional, sin nueva afiliación activa simultánea |
| Afiliación WITHDRAWAL_PENDING | Confirmación competente o plazo de cinco días hábiles cumplido | ENDED; congela expediente permitido y termina consulta viva |
| Solicitud PENDING | Revisor autorizado distinto del solicitante institucional, versión objetivo vigente | APPROVED y cambio aplicado juntos, o REJECTED con motivo |
| Solicitud PENDING | Solicitante cancela | CANCELLED; no cambio de recurso. Resuelta no se reabre; compensación por otro trámite |
| Fórmula/perfil DRAFT | Evaluación completa, fuentes/versión y validación profesional competente | VALIDATED; versión inmutable. Incumplimiento/faltante no valida por guardar |
| Versión VALIDATED | Se necesita modificar receta, perfil, precio o análisis usado | Nueva versión/borrador; la anterior sigue identificada en sus usos históricos |
| Asiento con saldo pendiente | Registrar Pago válido, sin exceder saldo y con periodo de fecha_pago abierto | Sigue PENDING si parcial; PAID solo al liquidar. Crear Asiento PAID también crea Pago real |
| Periodo DRAFT | Encargado prepara versión revisable | PREPARED con totales/faltantes. Un cambio posterior en asientos/pagos invalida preparación y vuelve a DRAFT |
| Periodo PREPARED | Dueño autorizado cierra en línea, versión aún vigente | CLOSED; no se cambia saldo ni liquidan compromisos por el cierre |
| Periodo CLOSED | Ajuste compensatorio permitido o reapertura autorizada/versionada | Ajuste enlazado en periodo abierto o rectificación versionada autorizada, o DRAFT por reapertura; documentos emitidos conservan su versión |
| Oferta DRAFT/PAUSED | Dueño publica con fotos, audiencia y animal vigente | PUBLISHED; no expediente público completo |
| Oferta PUBLISHED | Pausar o reservar por actor autorizado | PAUSED/RESERVED; reserva no cambia dueño ni cobra |
| Oferta RESERVED | Actor autorizado libera reserva con motivo | PAUSED; republicar vuelve a comprobar condiciones |
| Oferta disponible | Cierre comercial o animal deja de estar disponible/permiso retirado | CLOSED; venta exige referencia al movimiento confirmado, no un cobro ficticio |
| Archivo UPLOADING | Bytes válidos, S3 confirmado y asociación durable | AVAILABLE; pendiente no se declara evidencia disponible |
| Archivo UPLOADING | Rechazo conocido de tipo/contenido/huella | REJECTED; cambiar bytes requiere otra identidad. Fallo técnico recuperable conserva intento, sin perder ficha |
| Paquete de consulta preparado | Partes/archivos comprobados, permiso vigente y confirmación | Copia local activada como unidad; archivo faltante no se declara completo |
| Autorización offline/copia | Vence autorización, cambia cuenta o se conoce revocación | Bloqueo/ocultación y protección de pendientes conforme a 4.3; no se renueva con abrir la app |

**Ejemplo de trámite cerrado.** El mapa expresa la solicitud de corrección; no confunde APPROVED con un estado editable libre de la ficha.


[Estados de la solicitud de corrección](../diagramas/07_estados.md#estado-correccion) y [catálogo UML de estados](../diagramas/07_estados.md). Para leer una captura de parto, consultar por separado el [acuse de la operación](../diagramas/07_estados.md#estado-operacion), la [calidad de la ficha](../diagramas/07_estados.md#estado-calidad-ficha) y el [inventario](../diagramas/07_estados.md#estado-inventario).

Los permisos y versiones se vuelven a comprobar dentro de la operación que confirma el cambio. Caducidades y retiros automáticos registran la regla y el actor de sistema responsable; no se atribuyen a un usuario que no hizo la acción. El estado de sanidad se deriva de hechos/alertas concurrentes, de modo que una reintegración no elimina un retiro sanitario o tratamiento vigente.

<a id="versiones-doc003"></a>

### 1.7.17 Identidad, versiones y correcciones

**Identidad estable, versiones sucesivas.** El UUID identifica el recurso a través de sus cambios. `version` es un entero que comienza en 1 y aumenta al confirmar un cambio efectivo; `base_version` expresa qué versión revisó el cliente. El servidor compara y guarda el incremento dentro de la misma transacción. No usa fecha del teléfono, orden de llegada o updated_at como sustituto del control de versión.

| Situación | Registro y versión que se conservan |
|---|---|
| Alta de un hecho | Identidad nueva, versión 1, datos originales, autor, fecha efectiva y recepción; before_version null en auditoría |
| Cambio autorizado | Identidad estable, versión anterior conservada y nueva versión con cambios permitidos, motivo/actor y referencia causante |
| Petición repetida con la misma operación | Recupera resultado/acuse; no incrementa de nuevo versión ni genera otro CREATE/APPLY de negocio |
| Acción válida que no modifica datos | No incrementa por una escritura vacía; conserva el resultado de la operación si necesita acuse |
| Lectura, cálculo de edad o vista de indicadores | No crea edición por consultar ni incrementa la ficha porque pasó el tiempo; versiones de cálculos emitidos se distinguen de la ficha |
| Cambio concurrente sobre una base antigua | 409 VERSION_CONFLICT, sin aplicar la propuesta ni actualizar el recurso. Se conserva el conflicto de operación y se pide revisar |
| Anulación por error | Original e historial preservados, acción ANNUL y nueva situación válida calculada; no DELETE de la ficha o de su evidencia |
| Corrección de resolución/periodo emitido | Otro acto compensatorio o reapertura permitida, enlazado al anterior; no reescritura de una decisión cerrada |
| Ingrediente, fórmula, perfil o identificador usados | Registro de versión conservado y referencias a esa versión; nueva definición no altera retroactivamente los usos |
| Cambio de permiso o vínculo | Versión de su recurso y access_revision incrementadas; sesiones/copia no reutilizan concesiones de la revisión anterior |

**Datos de cada versión.** Se conserva referencia de recurso, número de versión, datos tipados necesarios para reconstruir su estado, fecha efectiva/precisión, fecha del servidor, actor, motivo cuando corresponda, operación y resolución causantes. Las diferencias de campos se enlazan al registro de auditoría. No se guardan copias arbitrarias de todas las columnas ni secretos en un JSON genérico. La implementación puede conservar registros de versión y una cabecera actual, sin exigir un sistema de reconstrucción de eventos para cada consulta.

**Versiones de conjuntos.** Parto es una unidad para madre, fecha y datos de nacimiento/filiación de sus crías. Cambiar uno de esos datos protegidos actualiza la versión del conjunto y la de las fichas realmente modificadas, para que una resolución no apruebe una propuesta sobre una cría cambiada mientras la versión del parto parece intacta. Un pesaje posterior independiente no reescribe el nacimiento. PeriodoFinanciero aumenta su revisión cuando un cambio afecta su preparación/cierre; se coordina primero el periodo de fecha_pago y después el Asiento al registrar un pago. Pagar un compromiso de un mes cerrado en otro mes abierto no modifica el corte anterior: cambia la liquidación actual y la caja del nuevo periodo. Así, cerrar una versión revisada no ignora un pago concurrente.

Cada servicio declara los recursos afectados y comprueba las versiones necesarias. En operaciones con varios recursos se usa orden estable de coordinación y se confirma todo junto. Una vista derivada no obliga a incrementar todas las fichas de ancestros/descendientes: recalcula lo que corresponde y versiona un informe emitido si debe rectificarse.

**Evolución del acuse.** La huella y contenido de una Operacion ya recibida son inmutables. Una revisión o conclusión de evidencia puede actualizar su estado de resultado, manteniendo historial de decisiones y la referencia de versión correspondiente a esa conclusión. La consulta devuelve el resultado durable vigente permitido; no usa la versión actual de un recurso ajeno a la operación ni vuelve a ejecutar la captura original. El evento de cargar evidencia tiene su propia identidad y acuse. Un rechazo/conflicto no se corrige cambiando el contenido bajo el mismo operation_id.

<a id="auditoria-doc003"></a>

### 1.7.18 Auditoría, autoría y consulta histórica

Se separa **historial de negocio** (qué datos/decisiones cambiaron) de **registro de seguridad** (accesos, fallos y acciones operativas). RNF-08 exige rastro de cambios sensibles y resoluciones; registrar una entrada técnica de HTTP no sustituye ese historial. La auditoría mínima de una escritura se confirma en la misma transacción que el hecho y su acuse; si no puede guardarse, no se declara confirmado el cambio sensible.

| Dato de auditoría | Regla de conservación y significado |
|---|---|
| `id` | UUID del registro de auditoría, independiente de operation_id/request_id |
| `resource_type` y referencia tipada | Recurso exacto y ámbito histórico; no un nombre de tabla ejecutable recibido del cliente |
| `action` | CREATE, UPDATE, ANNUL, RESOLVE, TRANSFER, PAYMENT, CLOSE, REOPEN, GRANT, REVOKE, LINK_EVIDENCE, VALIDATE o acción específica publicada por el servicio |
| `actor_type`, `actor_id`, `system_rule` | USER exige actor_id de Usuario y system_rule null; SYSTEM exige actor_id null y código de regla interna identificable. No se inventa un usuario humano para una caducidad ni se copian contactos innecesarios |
| `responsable_id` | Responsable del hecho si difiere del transcriptor, con la referencia y permisos ya definidos |
| `scope_ref` | Rancho/asociación de la acción y contexto histórico necesario; no concede acceso general al actor |
| `before_version`, `after_version` | Enteros de versión cuando hay cambio; creación tiene before_version null; fallo sin aplicación no fabrica after_version |
| `changes` | Lista de field/before/after de campos tipados permitidos, con nulabilidad original; nunca contraseña, hash, secreto o token |
| `motivo`, `resolution_id` | Motivo exigido por la regla y resolución causante cuando exista; no se sustituye por texto automático sin justificación humana |
| `effective_date`, hora/precisión | Momento del hecho conocido; no se completa con una hora falsa |
| `recorded_at` | Instante UTC de registro central, distinto de la fecha del hecho |
| `operation_id` | Intención estable que causó el efecto; los reintentos no generan aplicaciones duplicadas |
| `request_id` | Solicitud HTTP que confirmó el acto o su diagnóstico; cada reintento puede tener otra identidad |
| Referencias de compensación | Acto previo afectado y nuevo acto, conservando ambos sin borrar el primero |

**Escritura protegida.** Clientes y perfiles de captura no tienen endpoints para editar/borrar auditoría o versiones históricas. El servicio escribe el rastro; las credenciales ordinarias de aplicación no se usan como una herramienta para reescribir el historial desde la interfaz. Mantenimiento excepcional y privacidad requieren procedimiento, autorización y rastro de la intervención; no se promete inmutabilidad criptográfica o frente a administradores de infraestructura. No se añade una cadena de bloques o sistema externo de auditoría.

**Lectura protegida.** `history/` y `audit-events/` aplican el mismo ámbito y permiso por campo que el dato original. Un trabajador sin permiso financiero no recibe cambios de importes mediante historial, mensajes, exportación o diff. Una genealogía no abre datos privados de los ranchos de sus ancestros. Origen tras una transferencia consulta hasta su periodo permitido, sin hechos privados posteriores; asociación salida consulta solo expediente congelado de lo compartido y tramitado. Revocar acceso no elimina la autoría central ni convierte los registros históricos en un directorio de contactos.

**Errores y reintentos.** Peticiones rechazadas pueden dejar registro de seguridad o acuse de rechazo/conflicto propio, con motivo seguro; no son un cambio de negocio confirmado. Los reintentos HTTP se pueden registrar como accesos sin producir otro evento CREATE/PAYMENT/TRANSFER de negocio. La denegación no incluye datos ajenos, SQL, rutas internas, bytes de foto ni cuerpos de autenticación.

**Causa de altas ordinarias.** Una captura factual como un peso conserva tipo de evento, actor, responsable, fecha y operación como causa identificable, sin inventar un motivo escrito por el usuario. Correcciones, anulaciones, resoluciones, retiros y las demás acciones que exigen Motivo deben conservar el texto recibido y validado; su causa no se sustituye por un código automático.

**Autor de sistema.** Las reglas automáticas son invocaciones internas registradas, no una opción actor_type aceptada desde el cuerpo del cliente. Los metadatos de BaseRegistro y Auditoria deben identificar al usuario real o a la regla de sistema de forma coherente. La condición de exclusividad del actor se protege al almacenar, sin dejar registros sensibles sin causa identificable.

**Identidad y disociación.** Si procede retirar datos personales, el historial conserva una referencia técnica de autor disociada y la información estrictamente necesaria para su finalidad, según 7.1. No se reemplaza actor_id por el usuario que ejecuta la limpieza ni se dejan contactos visibles en versiones viejas como forma de evitar el retiro. Soporte no adquiere lectura cotidiana de expedientes por poder tramitar la identidad de una cuenta.

<a id="conservacion-doc003"></a>

### 1.7.19 Conservación, archivo y copias

Se aplica la política de producto de 7.1 y los contratos de DOC-002. Los plazos siguientes reproducen esas decisiones técnicas/documentales y requieren la revisión de privacidad prevista antes de operar con datos reales; no se presentan como plazos legales universales ni como autorización de borrado automático de todo el expediente.

| Conjunto | Tratamiento definido |
|---|---|
| Historia animal, versiones y auditoría de negocio | Durante la operación del rancho y al menos cinco años tras su cierre definitivo; después revisión de archivo/disociación. Referencias genealógicas necesarias se preservan con minimización |
| Evidencia confirmada | Plazo/permiso del hecho respaldado, incluidas versiones sustituidas; desvincular una pantalla no vuelve público ni borra inmediatamente el archivo |
| Contactos de cuentas | Mientras exista finalidad; al cancelar, bloqueo y tratamiento de supresión/disociación previsto en 7.1. No borrado en cascada de hechos de terceros |
| Acceso y seguridad | 180 días disponibles para investigación, solo con acceso operativo restringido; sin cuerpos completos de autenticación ni secretos |
| Verificación, recuperación y renovación | Secretos con vigencia propia de 2.5/ADR-004; no se guardan en historial de negocio. La evidencia mínima de revocación/reutilización se separa del secreto |
| Claves de deduplicación/acuses | Se conserva lo mínimo necesario ligado al hecho/auditoría de ADR-005; no expira al vencer JWT o los siete días offline ni se libera para ejecutar de nuevo una intención antigua |
| Archivo XLSX de importación | 30 días; después resumen auditable, salvo evidencia necesaria para trámite conforme a 9.2. F-11 fuente documental no es una carga operativa sujeta a esta limpieza |
| Paquetes preparados para descarga | Máximo 24 horas o antes si vence autorización/cambia acceso, según ADR-007. Su eliminación en servidor no borra una captura pendiente del móvil |
| Temporales y cargas huérfanas | Limpieza de huérfanos tras 24 horas según ADR-006, con comprobación de vínculos/actividad; temporales huérfanos como máximo siete días según 7.1. Un archivo confirmado nunca se trata como huérfano por edad |
| Borradores descartados | Se eliminan al descartar expresamente. Descartar propuesta no elimina hechos ya confirmados; no se aplica limpieza de borradores a la cola sin acuse |
| Copias locales | Consulta protegida por cuenta/permiso/autorización, con retiro voluntario de descargados; pendientes se conservan hasta acuse o la resolución prevista, no se purgan por vencer la semana |
| Respaldos | Rotación de 35 días, cifrado y restauración de 10.3. Una supresión/disociación ya decidida se reaplica tras restaurar; la copia antigua no autoriza volver a exponerla |

La limpieza comprueba destino, retención, vínculos, estado y finalidades antes de eliminar; registra actor/regla, conjunto afectado y resultado. Una demora en limpiar no se oculta como éxito. Datos pendientes de conservación/revisión no se publican ni se hacen consultables por más actores para facilitar mantenimiento. Las versiones de archivo S3 y las referencias PostgreSQL se reconcilian sin afirmar una transacción conjunta entre ambos sistemas.

**Ejemplos para comprobar el modelo.** Registrar muerte real conserva nacimiento y parentesco; anular por error conserva muerte anulada y versión que recupera el estado válido. Corregir peso guarda valor anterior/nuevo sin modificar el nacimiento. Un pago parcial conserva compromiso, pago y saldo derivado. Una fórmula nueva no cambia el costo de un uso anterior. Retirar al capturista bloquea su consulta sin cambiar la firma de sus registros. Estos son criterios esperados del diseño, no pruebas de software ejecutadas.

<a id="aceptacion-doc003"></a>

### 1.7.20 Correspondencia con aceptación del SRS

Los escenarios se contrastan como casos de diseño del modelo. **Cobertura documental** significa que existen entidades, campos, relaciones y reglas que expresan el comportamiento requerido; no que una API o base de datos ya lo cumpla. Los escenarios A originales conservan su identificación y texto en 11.1.

| Escenario/requisito | Datos y reglas que lo cubren | Comprobación reproducible prevista al implementar |
|---|---|---|
| A-04 — folio por rancho | Animal, EstanciaAnimal y FolioEstancia; normalización y unicidad por rancho que incluyen folios retirados, en 1.7.4/1.7.12 | En A registrar ABC-1, intentar abc-1 para otro animal y esperar conflicto; en B admitir ABC-1 para otra identidad. Repetir con dos solicitudes concurrentes; no duplicar en A ni perder representación/origen de folios |
| A-06 — parto e idempotencia | Parto, CriaParto, Animal, Operacion y acuse; unidad atómica, identidad estable y coordinación, en 1.7.5/1.7.9/1.7.13 | Preparar un parto con dos client_ref, confirmar y repetir exactamente la misma operación 20 veces, incluyendo pérdida de respuesta y alternancia de ruta/sync. Debe haber un parto efectivo, dos animales y las mismas identidades de resultado. Fallar la segunda cría no deja una aplicada |
| A-20 — inventario, fórmulas y caja | Hechos de estancia/nacimiento/salida, Medicion, versiones nutricionales, Asiento y Pago; resultados derivados, cortes y nulabilidad, en 1.7.4–1.7.7/1.7.17 | Usar los conjuntos independientes de 8.1/6.3: comprobar inventario 110, saldo 5,300 MXN y presupuesto 760 MXN, con fórmulas y denominadores visibles. Denominador cero produce No calculable, no 0; presupuesto no se presenta como consumo ni saldo como utilidad |
| A-28 — genealogía | Parentesco con tipo y rol, referencias internas/externas exclusivas, UNKNOWN explícito, sin autorreferencia/ciclos y consulta limitada, en 1.7.4/1.7.9/1.7.12 | Rechazar animal padre de sí mismo y ciclos directos/indirectos, incluso dos cambios concurrentes. Comprado con progenitor desconocido no crea un ancestro externo compartido. Consultar tres generaciones no abre expedientes privados de otros ranchos |
| RNF-08 — rastro de cambios | Versiones y Auditoria con actor humano/sistema, ámbito, causa, antes/después y tiempos, en 1.7.17–1.7.19 | Crear, corregir, resolver, revocar y pagar con actores autorizados; reconstruir versiones y causa. Probar que captura no edita historial y que un lector sin permiso financiero tampoco ve importes en cambios/exportación |

**Ejemplos numéricos de referencia.** Los conjuntos se mantienen independientes, tal como los define el SRS; no se mezclan para fabricar una cohorte única.

| Cálculo del SRS | Resultado esperado y alcance |
|---|---|
| Inventario: 100 + 10 nacidos vivos + 5 compras − 2 muertes − 3 salidas | 110 identidades vivas al corte, con lista de detalle reconciliable |
| Preñez: 8/10 × 100 | 80.00%, diagnóstico y cobertura visibles |
| Partos por gestación confirmada: 7/8 × 100 | 87.50%, sin sustituir denominador por hembras expuestas |
| Prolificidad: 11/7 | 1.57 crías por parto, sin convertir razones en cabezas reales fraccionarias |
| Mortinatalidad: 1/11 × 100 | 9.09%, mortinatos separados de nacidos vivos |
| Mortalidad predestete: 1/10 × 100 | 10.00%, seguimiento abierto marcado provisional cuando corresponda |
| Mortalidad del periodo: 2/115 × 100 | 1.74%, población definida de 8.1, no un saldo final diferente |
| Ganancia diaria: (30 − 10)/100 | 0.20 kg/día con dos mediciones del mismo animal; días cero no calculable |
| Destete de cohorte: 9/10 × 100 | 90.00%, no la productividad destetadas/ovejas expuestas del Excel |
| Caja: 10,000 − (3,000 + 500 + 200 + 1,000) | 5,300 MXN de saldo, no utilidad neta |
| Alimento previsto: 2 × 7.60 × 10 × 5 | 760 MXN de presupuesto, no consumo observado |
| Mezcla sintética 60% A + 40% B de 6.3 | MS 0.90, proteína 140 g/kg MS, energía 10.8 MJ/kg MS y costo 7.60 MXN/kg TCO; solo prueba aritmética, sin acreditación clínica |

**Caso de corte financiero.** Un compromiso de enero pendiente al cierre y un pago real de febrero conservan un Asiento de enero y un Pago de febrero. El saldo pendiente de enero se consulta a su corte; la caja de febrero incluye el pago y no reescribe la caja de enero. Dos pagos simultáneos siguen coordinando saldo del compromiso y periodo de fecha_pago. Un pago retroactivo de enero exige la ruta de ajuste/reapertura; no usa fecha de servidor para saltarse el cierre.

**Cohortes en la consulta de indicadores.** cohorte_id es una referencia de consulta, no otra identidad del animal. Identifica el evento de empadre o parto pertinente al indicador y dentro del ámbito autorizado; el servicio declara qué origen admite cada código. Las cohortes más amplias se delimitan por el periodo/selección de 8.1, sin convertir una lista de IDs ajenos en una población válida. Una combinación de códigos/origen incompatible devuelve validación y no calcula con otro denominador silenciosamente. El resultado informa población, corte y versión de definición usados.

**Correspondencia entre datos internos y API.** Animal.id permanece global y el folio/rancho de la respuesta se resuelven por estancia/corte; Parto y CriaParto se presentan como un conjunto con client_ref de entrada e identidades centrales de salida; created_by/actor_type se exponen como actor permitido sin secretos; Asiento mantiene periodo de origen y Pago periodo de caja; versiones de catálogo/receta no se confunden con version del recurso ni con v1 de API. La selección de campos sigue DOC-002 y no serializa indiscriminadamente todo el modelo.

La revisión documental comprobó que estos comportamientos tienen representación y reglas coherentes; la aceptación real exige ejecutar los casos en el software y registrar sus resultados. No se sustituye esa evidencia por un diagrama, JSON ficticio o interfaz con mocks.

### 1.7.21 Condiciones de uso del modelo

DOC-003 v1.0 constituye la especificación documental unificada de entidades/campos, relaciones, restricciones, estados, versiones, auditoría y conservación. Sus decisiones no agregan facultades, parámetros veterinarios, proyecciones de Excel ni requisitos funcionales distintos del SRS. OTP/SMS y TOTP conservan su exclusión del prototipo y condición para la versión real según 1.1.

La traducción a modelos/migraciones debe demostrar las restricciones indicadas en BD, los permisos y las transacciones del servicio, y hacer coincidir sus respuestas con DOC-002. Cada diferencia detectada durante implementación se revisa en el documento dueño de la regla y sus referencias antes de cambiar el contrato; no se declara cumplida por existir código o una migración que no haya sido comprobada. La validación institucional, profesional y operativa sigue las condiciones G-01 a G-04, sin firmas o resultados anticipados.
