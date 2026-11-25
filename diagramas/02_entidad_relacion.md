# Diagramas entidad relación de OviApp

Empieza por **ER-01** para ubicar rancho, animal y estancia. Las vistas siguientes abren cada módulo con sus claves y relaciones. Los campos son una selección del [modelo lógico DOC-003](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003). Tipos, atributos restantes y vigencia se detallan allí.

| Notación | Cómo leerla |
|---|---|
| `PK` y `FK` | Clave primaria y referencia a otra entidad |
| `‖`, `○│`, `○<`, `│<` | Exactamente uno, cero o uno, cero a muchos y uno a muchos |
| Línea discontinua | La referencia une registros con identidad propia |
| Campos opcionales | La cardinalidad o la nota indican si la referencia puede faltar |

<a id="nucleo-original"></a>

## ER-01 · Mapa general del núcleo

```mermaid
erDiagram
    direction TB
    Asociacion ||..o{ Afiliacion : recibe
    Rancho ||..o{ Afiliacion : registra
    Rancho ||..o{ EstanciaAnimal : aloja
    Animal ||..o{ EstanciaAnimal : conserva
    EstanciaAnimal ||..|{ FolioEstancia : identifica
```

Lee el mapa desde `Animal`. Su identidad es global. `EstanciaAnimal` registra cuándo y en qué rancho estuvo. `FolioEstancia` conserva el identificador de manejo de esa estancia. La afiliación relaciona al rancho con la asociación y delimita el expediente institucional compartido.

<a id="er-acceso"></a>

## ER-02 · Cuentas, vínculos y afiliación

```mermaid
erDiagram
    direction TB
    Usuario ||..o{ SesionDispositivo : inicia
    Usuario ||..o{ Vinculo : participa
    Rancho o|..o{ Vinculo : da_ambito
    Asociacion o|..o{ Vinculo : da_ambito
    Usuario ||..o{ Invitacion : emite
    Usuario o|..o{ Invitacion : recibe
    Invitacion }o..o| Vinculo : da_lugar_a
    Rancho ||..o{ Afiliacion : solicita
    Asociacion ||..o{ Afiliacion : tramita
    Usuario {
        uuid id PK
        string nombre
        string telefono
        string email
        string status
    }
    Rancho {
        uuid id PK
        uuid official_owner_id FK
        string nombre
    }
    Asociacion {
        uuid id PK
        string nombre
        string status
    }
    Vinculo {
        uuid id PK
        uuid user_id FK
        uuid ranch_id FK
        uuid association_id FK
        string scope_type
        string profile
        string status
    }
    Invitacion {
        uuid id PK
        uuid invited_by FK
        uuid recipient_user_id FK
        string telefono
        string status
        datetime expires_at
    }
    Afiliacion {
        uuid id PK
        uuid ranch_id FK
        uuid association_id FK
        string status
        datetime active_from
    }
    SesionDispositivo {
        uuid id PK
        uuid user_id FK
        uuid device_id
        string status
    }
```

Un vínculo exige **exactamente un ámbito**: rancho o asociación. Se admite a lo sumo un vínculo activo por usuario y ámbito. Una invitación puede estar pendiente sin destinatario identificado; se enlaza al vínculo cuando se acepta. Las referencias de ámbito de la invitación y del dueño oficial están en [DOC-003 §1.7.9 y §1.7.10](../arquitectura/MODELO_DE_DATOS.md#relaciones-doc003).

<a id="er-produccion"></a>

## ER-03 · Identidad ovina, estancias y folios

```mermaid
erDiagram
    direction TB
    Animal ||..o{ EstanciaAnimal : conserva
    Rancho ||..o{ EstanciaAnimal : aloja
    Rancho ||..o{ Corral : organiza
    Corral o|..o{ EstanciaAnimal : ubica
    EstanciaAnimal ||..|{ FolioEstancia : identifica
    Animal ||..o{ IdentificadorAnimal : porta
    Animal {
        uuid id PK
        string sexo
        string raza_codigo
        date fecha_nacimiento
    }
    Rancho {
        uuid id PK
        string nombre
    }
    Corral {
        uuid id PK
        uuid ranch_id FK
        string nombre
    }
    EstanciaAnimal {
        uuid id PK
        uuid animal_id FK
        uuid ranch_id FK
        uuid corral_id FK
        date fecha_ingreso
        date fecha_salida
    }
    FolioEstancia {
        uuid id PK
        uuid stay_id FK
        uuid ranch_id FK
        string folio
        string folio_normalizado
        datetime valid_from
        datetime valid_until
    }
    IdentificadorAnimal {
        uuid id PK
        uuid animal_id FK
        string tipo
        string valor
        string status
    }
```

Un animal puede acumular varias estancias históricas y tiene como máximo una estancia abierta vigente. El folio es único por `ranch_id` y `folio_normalizado`, incluso si fue retirado, y solo uno está vigente por estancia. El rancho del folio se deriva de su estancia y debe coincidir con ella. Un corral actual es opcional y pertenece al mismo rancho. El identificador oficial y el folio de manejo tienen sus propias reglas.

<a id="er-movimientos"></a>

## ER-04 · Traslados, salidas y ofertas

```mermaid
erDiagram
    direction TB
    Rancho ||..o{ Movimiento : origina
    Rancho o|..o{ Movimiento : recibe
    Movimiento ||..|{ DetalleMovimiento : contiene
    Animal ||..o{ DetalleMovimiento : participa
    EstanciaAnimal ||..o{ DetalleMovimiento : ubica_origen
    EstanciaAnimal o|..o{ DetalleMovimiento : ubica_destino
    Animal ||..o{ Oferta : figura
    Rancho ||..o{ Oferta : publica
    Rancho {
        uuid id PK
        string nombre
    }
    Animal {
        uuid id PK
    }
    EstanciaAnimal {
        uuid id PK
        uuid animal_id FK
        uuid ranch_id FK
        date fecha_salida
    }
    Movimiento {
        uuid id PK
        uuid origen_ranch_id FK
        uuid destino_ranch_id FK
        date fecha_efectiva
        string status
    }
    DetalleMovimiento {
        uuid id PK
        uuid movement_id FK
        uuid animal_id FK
        uuid origin_stay_id FK
        uuid destination_stay_id FK
        int origin_resource_version
    }
    Oferta {
        uuid id PK
        uuid animal_id FK
        uuid ranch_id FK
        string status
    }
```

El detalle conserva la estancia origen. En una transferencia interna, la estancia destino aparece al aceptar el movimiento. Una salida externa puede carecer de destino en OviApp. El traslado conserva `Animal.id`. Si la oferta se cierra por venta, se enlaza al movimiento confirmado conforme a RF-21.

<a id="er-finanzas"></a>

## ER-05 · Compromisos, pagos y periodos

```mermaid
erDiagram
    direction TB
    Rancho ||..o{ PeriodoFinanciero : agrupa
    PeriodoFinanciero ||..o{ Asiento : reconoce_hecho
    PeriodoFinanciero ||..o{ Pago : imputa_caja
    Asiento ||..o{ Pago : liquida
    Rancho {
        uuid id PK
        string nombre
    }
    PeriodoFinanciero {
        uuid id PK
        uuid ranch_id FK
        string periodo
        string status
    }
    Asiento {
        uuid id PK
        uuid ranch_id FK
        uuid period_id FK
        date fecha_hecho
        string tipo
        decimal importe_mxn
    }
    Pago {
        uuid id PK
        uuid entry_id FK
        uuid period_id FK
        date fecha_pago
        decimal importe_mxn
    }
```

`Asiento.period_id` identifica el periodo del hecho. `Pago.period_id` identifica el periodo de caja según `fecha_pago`. Un gasto de noviembre puede pagarse en diciembre y ambos siguen vinculados al mismo asiento. Los pagos parciales reducen el saldo pendiente; el cierre conserva la versión del periodo y los totales se calculan de los hechos y pagos.

<a id="er-sincronizacion"></a>

## ER-06 · Capturas offline, descargas e intercambio

```mermaid
erDiagram
    direction TB
    Usuario ||..o{ AutorizacionOffline : recibe
    Usuario ||..o{ Operacion : origina
    Rancho ||..o{ Operacion : delimita
    AutorizacionOffline o|..o{ Operacion : respalda
    AutorizacionOffline ||..o{ PaqueteDescarga : respalda
    Rancho ||..o{ PaqueteDescarga : delimita
    Usuario ||..o{ IntercambioXLSX : solicita
    Rancho ||..o{ IntercambioXLSX : delimita
    Operacion o|..o{ Auditoria : causa
    Usuario {
        uuid id PK
    }
    Rancho {
        uuid id PK
    }
    AutorizacionOffline {
        uuid id PK
        uuid user_id FK
        uuid device_id
        datetime server_reference_at
        datetime expires_at
    }
    Operacion {
        uuid operation_id PK
        uuid author_id FK
        uuid ranch_id FK
        uuid device_id
        int base_version
        string status
    }
    PaqueteDescarga {
        uuid download_id PK
        uuid user_id FK
        uuid device_id
        uuid ranch_id FK
    }
    IntercambioXLSX {
        uuid id PK
        uuid actor_id FK
        uuid ranch_id FK
        string kind
        string status
    }
    Auditoria {
        uuid id PK
        uuid operation_id FK
        string action
        datetime recorded_at
    }
```

`Operacion.operation_id` conserva la identidad desde SQLite hasta el resultado en PostgreSQL. Reintentar la misma operación recupera el mismo resultado durable. El acuse es una vista de ese resultado. Una autorización offline tiene vigencia y ámbito propios; referenciarla no renueva el permiso.

<a id="er-reproduccion"></a>

## ER-07 · Gestaciones, partos y genealogía

```mermaid
erDiagram
    direction TB
    Animal ||..o{ Gestacion : es_madre
    Animal ||..o{ Parto : es_madre
    Gestacion o|..o| Parto : culmina_en
    Parto ||..|{ CriaParto : registra
    Animal ||..o| CriaParto : nace_en
    Animal ||..o{ Parentesco : es_descendiente
    Animal o|..o{ Parentesco : es_progenitor_interno
    ReferenciaProgenitorExterno o|..o{ Parentesco : referencia_progenitor
    Animal {
        uuid id PK
    }
    Gestacion {
        uuid id PK
        uuid mother_id FK
        uuid ranch_id FK
        string status
    }
    Parto {
        uuid id PK
        uuid mother_id FK
        uuid ranch_id FK
        uuid pregnancy_id FK
        date fecha_efectiva
        string status
    }
    CriaParto {
        uuid id PK
        uuid birth_id FK
        uuid animal_id FK
        uuid client_ref
        string birth_condition
    }
    Parentesco {
        uuid id PK
        uuid animal_id FK
        uuid parent_animal_id FK
        uuid external_parent_id FK
        string rol
        string tipo
    }
    ReferenciaProgenitorExterno {
        uuid id PK
        string nombre_o_identificador
    }
```

Un parto confirmado exige una o más crías. `birth_id` y `client_ref` forman una clave alternativa en conjunto. Cada cría remite a **una ficha `Animal`**, con un máximo de un nacimiento efectivo. Un parto histórico puede carecer de gestación enlazada; el progenitor puede ser interno, externo o desconocido según el tipo de `Parentesco`.

<a id="er-eventos"></a>

## ER-08 · Pesajes, eventos y captura por lote

```mermaid
erDiagram
    direction TB
    Animal ||..o{ Medicion : acumula
    EstanciaAnimal ||..o{ Medicion : sitúa
    Animal ||..o{ EventoOperativo : registra
    EstanciaAnimal ||..o{ EventoOperativo : sitúa
    LoteEvento ||..|{ ParticipacionLote : agrupa
    Animal ||..o{ ParticipacionLote : participa
    EstanciaAnimal ||..o{ ParticipacionLote : sitúa
    EventoOperativo o|..o{ ParticipacionLote : vincula
    Animal {
        uuid id PK
    }
    EstanciaAnimal {
        uuid id PK
        uuid animal_id FK
        uuid ranch_id FK
    }
    Medicion {
        uuid id PK
        uuid animal_id FK
        uuid stay_id FK
        date fecha_efectiva
    }
    EventoOperativo {
        uuid id PK
        uuid animal_id FK
        uuid stay_id FK
        date fecha_efectiva
    }
    LoteEvento {
        uuid id PK
    }
    ParticipacionLote {
        uuid id PK
        uuid batch_id FK
        uuid animal_id FK
        uuid stay_id FK
        uuid event_id FK
        string inclusion_status
    }
```

El peso más reciente se obtiene consultando el historial de mediciones. Cada hecho conserva la estancia en la que ocurrió. La participación excluida requiere motivo y queda sin evento aplicado. El lote conserva sus participantes aunque después cambie el corral.

<a id="er-evidencias"></a>

## ER-09 · Correcciones, resoluciones y evidencia

```mermaid
erDiagram
    direction TB
    Usuario ||..o{ Solicitud : propone
    Usuario ||..o{ Resolucion : decide
    Solicitud ||..o| Resolucion : concluye
    Usuario ||..o{ Archivo : carga
    Archivo ||..o{ VinculoEvidencia : respalda
    Solicitud o|..o{ VinculoEvidencia : documenta
    Parto o|..o{ VinculoEvidencia : documenta
    Usuario {
        uuid id PK
    }
    Solicitud {
        uuid id PK
        uuid requested_by FK
        int resource_version
        string status
    }
    Resolucion {
        uuid id PK
        uuid request_id FK
        uuid resolved_by FK
        string decision
    }
    Archivo {
        uuid file_id PK
        uuid uploader_id FK
        string purpose
        string status
    }
    VinculoEvidencia {
        uuid id PK
        uuid file_id FK
        string purpose
        datetime linked_at
    }
    Parto {
        uuid id PK
    }
```

Una solicitud pendiente conserva la versión objetivo. Solo puede tener una resolución definitiva. La aprobación y el cambio se confirman juntos. Solicitud y Parto son ejemplos de destinos tipados: cada vínculo de evidencia apunta a uno y un archivo puede respaldar varios hechos autorizados.

<a id="er-nutricion"></a>

## ER-10 · Ingredientes, fórmulas y dietas

```mermaid
erDiagram
    direction TB
    PerfilNutricional o|..o{ Formula : orienta
    Formula ||..|{ DetalleFormula : desglosa
    Ingrediente ||..o{ DetalleFormula : integra
    Formula ||..o{ AsignacionDieta : prescribe
    Animal ||..o{ AsignacionDieta : recibe
    PerfilNutricional {
        uuid id PK
        string categoria
    }
    Formula {
        uuid id PK
        string nombre
    }
    Ingrediente {
        uuid id PK
        string nombre
        string unidad_compra
        decimal kg_por_unidad
    }
    DetalleFormula {
        uuid id PK
        uuid formula_id FK
        int formula_version
        uuid ingrediente_id FK
        int ingrediente_version
        decimal fraccion
    }
    AsignacionDieta {
        uuid id PK
        uuid animal_id FK
        uuid formula_id FK
        int formula_version
        date fecha_inicio
        date fecha_fin
    }
    Animal {
        uuid id PK
    }
```

El detalle referencia versiones conservadas de la fórmula y del ingrediente. Una dieta apunta a la versión concreta de la fórmula que se utilizó. La asociación a un perfil nutricional se completa según la etapa de evaluación. Cambiar el precio o análisis actual de un ingrediente conserva los cálculos históricos.

## Ejemplo para explicar la tercera forma normal

En un parto con dos crías, las dos filas de `CriaParto` apuntan al mismo `birth_id` y a dos `animal_id` distintos. La fecha se guarda en `Parto`, el nombre del rancho en `Rancho` y el sexo de cada cría en `Animal`. Si cambia el nombre del rancho, se actualiza en un solo lugar. [Descomposición hasta 3FN](../arquitectura/MODELO_DE_DATOS.md#normalizacion-3fn).

