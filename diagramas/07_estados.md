# Diagramas UML de estados

Cada vista muestra un recurso o una dimensión del sistema. Las flechas indican acciones o hechos que cambian el estado. Los códigos en mayúsculas siguen [DOC-003](../arquitectura/MODELO_DE_DATOS.md#estados-doc003). Las etiquetas en español sin código identifican estados descriptivos.

Por ejemplo, un parto puede quedar **confirmado**, una ficha de cría puede ser **provisional** y esa misma cría puede estar **activa en inventario**. El acuse, la calidad de la ficha y la pertenencia al inventario se consultan por separado.

<a id="estado-correccion"></a>

## Solicitud de corrección

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> APPROVED: revisor autorizado aprueba con versión vigente
    PENDING --> REJECTED: revisor autorizado rechaza con motivo
    PENDING --> CANCELLED: solicitante cancela mientras sigue pendiente
    APPROVED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
```

La aprobación registra la resolución y aplica el cambio en una transacción. Si la versión cambió, el intento devuelve conflicto y la propuesta queda sin aplicar. El revisor institucional debe ser independiente del solicitante. Una compensación se tramita en otra solicitud.

<a id="estado-invitacion"></a>

## Invitación interna

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> ACCEPTED: destinatario acepta y se comprueba ámbito
    PENDING --> REJECTED: destinatario rechaza
    PENDING --> CANCELLED: emisor autorizado cancela
    PENDING --> EXPIRED: vence la vigencia
    PENDING --> PENDING: reenvío interno renueva vigencia
    EXPIRED --> PENDING: reenvío interno autorizado
    ACCEPTED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
```

El plazo para aceptar es de siete días. El vínculo efectivo nace al aceptar con los requisitos aplicables. El reenvío es interno, renueva la vigencia y conserva su rastro.

<a id="estado-transferencia"></a>

## Transferencia entre ranchos

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_ACCEPTANCE: confirma dueño origen
    DRAFT --> CANCELLED: cancelación autorizada
    PENDING_ACCEPTANCE --> ACCEPTED: acepta dueño destino
    PENDING_ACCEPTANCE --> REJECTED: rechaza dueño destino
    PENDING_ACCEPTANCE --> CANCELLED: cancelación autorizada
    PENDING_ACCEPTANCE --> EXPIRED: vence la propuesta
    ACCEPTED --> [*]
    REJECTED --> [*]
    CANCELLED --> [*]
    EXPIRED --> [*]
```

La reserva pendiente mantiene la pertenencia en origen. La aceptación válida cierra las estancias de origen y crea las de destino en la misma operación. Rechazar, cancelar o vencer libera la reserva y conserva la pertenencia previa.

<a id="estado-operacion"></a>

## Operación offline y acuse

```mermaid
stateDiagram-v2
    state "En dispositivo" as LOCAL
    state "Enviando o consultando acuse" as SENDING
    [*] --> LOCAL: captura confirmada en SQLite
    LOCAL --> SENDING: sincronizar con la misma identidad
    SENDING --> LOCAL: sin resultado disponible, conserva pendiente
    SENDING --> CONFIRMED: acuse confirma la operación
    SENDING --> EVIDENCE_PENDING: admitida con evidencia pendiente
    SENDING --> UNDER_REVIEW: requiere revisión
    SENDING --> CONFLICT: versión o regla en conflicto
    SENDING --> REJECTED: acuse de rechazo
    UNDER_REVIEW --> CONFIRMED: admitida
    UNDER_REVIEW --> EVIDENCE_PENDING: admitida con evidencia pendiente
    UNDER_REVIEW --> CONFLICT: conflicto al revisar
    UNDER_REVIEW --> REJECTED: no admitida
    EVIDENCE_PENDING --> CONFIRMED: se acredita la evidencia
```

«Enviando» es un estado local. Ante una respuesta perdida, se consulta el acuse antes de reenviar. Una operación en conflicto o rechazada conserva su acuse y contenido. Corregir la intención produce otra operación autorizada.

<a id="estado-periodo"></a>

## Periodo financiero

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PREPARED: generar versión revisable
    PREPARED --> DRAFT: cambio invalida la preparación
    PREPARED --> CLOSED: cierre en línea autorizado
    CLOSED --> DRAFT: reapertura autorizada y versionada
```

El cierre conserva la versión emitida. El pago de un compromiso en otro periodo afecta la caja de su propia fecha.

<a id="estado-cuenta"></a>

## Cuenta de usuario

```mermaid
stateDiagram-v2
    ACTIVE --> SUSPENDED: suspensión de seguridad autorizada
    SUSPENDED --> ACTIVE: recuperación comprobada
    ACTIVE --> CLOSED: cierre verificado
    SUSPENDED --> CLOSED: cierre verificado
    CLOSED --> [*]
```

La suspensión revoca sesiones y conserva la autoría y los vínculos históricos. El cierre sigue el procedimiento de privacidad.

<a id="estado-vinculo"></a>

## Vínculo de acceso

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: creación por el flujo autorizado
    ACTIVE --> REVOKED: retiro autorizado del acceso
    REVOKED --> [*]
```

La revocación conserva la fecha efectiva y actualiza la revisión de acceso. Volver a conceder acceso requiere otro vínculo. El tratamiento de capturas y copias locales sigue las reglas de revocación offline.

<a id="estado-afiliacion"></a>

## Afiliación a la asociación

```mermaid
stateDiagram-v2
    [*] --> PENDING: dueño solicita afiliación
    PENDING --> ACTIVE: revisor asignado aprueba
    PENDING --> REJECTED: revisor asignado rechaza
    ACTIVE --> WITHDRAWAL_PENDING: dueño solicita salida
    WITHDRAWAL_PENDING --> ENDED: confirma revisor o pasan cinco días hábiles
    REJECTED --> [*]
    ENDED --> [*]
```

Al solicitar la salida se detienen nuevas comparticiones opcionales. Al concluirla termina la consulta viva y queda el archivo histórico que corresponda.

<a id="estado-inventario"></a>

## Inventario del animal

```mermaid
stateDiagram-v2
	direction LR
    [*] --> ACTIVE: alta efectiva
    ACTIVE --> TRANSFER_PENDING: propuesta válida confirmada
    TRANSFER_PENDING --> ACTIVE: reserva se libera sin traslado
    TRANSFER_PENDING --> EXITED: transferencia aceptada en origen
    ACTIVE --> EXITED: salida externa confirmada
    EXITED --> ACTIVE: reingreso con nueva estancia
    ACTIVE --> MISSING: se registra extravío
    MISSING --> ACTIVE: se confirma recuperación compatible
    ACTIVE --> DEAD: muerte efectiva registrada
    ACTIVE --> SLAUGHTERED: sacrificio efectivo registrado
```

La vista se lee por rancho y fecha efectiva. En un traslado interno, el origen muestra la salida y el destino registra una estancia activa para el mismo animal. Si una muerte o salida se registró por error, la rectificación autorizada recalcula la situación válida. La anulación del alta se representa en la vista de calidad de ficha.

<a id="estado-calidad-ficha"></a>

## Calidad y admisión de la ficha

```mermaid
stateDiagram-v2
    state Admision <<choice>>
    state Faltantes <<choice>>
    [*] --> Admision: evaluar alta
    Admision --> UNDER_REVIEW: falta resolución de admisión
    Admision --> Faltantes: alta admitida
    UNDER_REVIEW --> Faltantes: revisión admite el alta
    Faltantes --> PROVISIONAL: falta algún dato distinto de evidencia
    Faltantes --> EVIDENCE_PENDING: solo falta evidencia requerida
    Faltantes --> COMPLETE: requisitos completos
    PROVISIONAL --> Faltantes: completar datos permitidos
    EVIDENCE_PENDING --> Faltantes: validar evidencia
    COMPLETE --> ANNULLED: anulación autorizada
    PROVISIONAL --> ANNULLED: anulación autorizada
    EVIDENCE_PENDING --> ANNULLED: anulación autorizada
```

El resumen de calidad se calcula a partir de los faltantes y decisiones vigentes. Una corrección nueva sobre una ficha ya admitida abre su propio trámite. Si el alta se rechaza en la revisión de admisión, el resultado se conserva en el acuse de la operación y queda fuera del inventario efectivo.

<a id="estado-gestacion"></a>

## Gestación

```mermaid
stateDiagram-v2
    NO_DIAGNOSIS --> EXPOSED: empadre documentado
    NO_DIAGNOSIS --> CONFIRMED: diagnóstico veterinario válido
    EXPOSED --> CONFIRMED: diagnóstico veterinario válido
    CONFIRMED --> ENDED_BY_BIRTH: parto documentado
    CONFIRMED --> ENDED_BY_LOSS: pérdida documentada
    ENDED_BY_BIRTH --> [*]
    ENDED_BY_LOSS --> [*]
```

El empadre registra una exposición. La confirmación exige el diagnóstico correspondiente. Un resultado negativo o inconcluso se conserva con su evidencia.

<a id="estado-lactancia"></a>

## Lactancia y destete de la camada

```mermaid
stateDiagram-v2
    state "Ciclo con crías lactantes" as Lactantes
    state "Ciclo finalizado por destete" as Destetadas
    state "Sin crías activas, requiere revisión" as Revision
    Lactantes --> Lactantes: destete parcial con crías aún lactantes
    Lactantes --> Destetadas: se destetan todas las crías activas
    Lactantes --> Revision: mueren todas las crías activas
```

La lactancia se resume por madre. El destete cambia el estado de las crías seleccionadas. Si mueren todas las activas, se requiere revisión; un aviso por edad tampoco modifica el estado.

<a id="estado-oferta"></a>

## Oferta de un animal

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PUBLISHED: dueño confirma publicación válida
    PUBLISHED --> PAUSED: pausa autorizada
    PAUSED --> PUBLISHED: republicación con condiciones vigentes
    PUBLISHED --> RESERVED: reserva autorizada
    RESERVED --> PAUSED: liberar reserva con motivo
    PUBLISHED --> CLOSED: cierre comercial o pérdida de disponibilidad
    RESERVED --> CLOSED: cierre comercial o pérdida de disponibilidad
    PAUSED --> CLOSED: cierre comercial o pérdida de disponibilidad
    CLOSED --> [*]
```

La reserva conserva al dueño y la estancia. Un cierre por venta se vincula al movimiento confirmado. OviApp conserva el historial dentro del ámbito autorizado.

<a id="estado-evidencia"></a>

## Carga de evidencia

```mermaid
stateDiagram-v2
    [*] --> UPLOADING: se inicia una carga autorizada
    UPLOADING --> UPLOADING: fallo recuperable, conserva intento
    UPLOADING --> AVAILABLE: bytes comprobados y vínculo durable
    UPLOADING --> REJECTED: falla tipo, contenido o huella
    REJECTED --> [*]
```

Si se reemplazan los bytes tras un rechazo, se usa una nueva identidad de archivo. Un fallo de carga conserva la ficha y la evidencia queda pendiente hasta su confirmación.

<a id="estado-formula"></a>

## Versión de fórmula o perfil nutricional

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> DRAFT: evaluación incompleta o ajuste del borrador
    DRAFT --> VALIDATED: profesional valida una evaluación completa
```

Una versión validada se conserva para interpretar sus usos históricos. Si hace falta modificar la fórmula, el perfil o los insumos que utilizó, se prepara otra versión en borrador.
