# Diagramas UML de clases de OviApp

Las vistas de dominio describen el [diseño lógico](../arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003). Sus operaciones ilustran responsabilidades previstas. Las vistas de código usan nombres y firmas de OviMobile, con una selección de miembros por clase.

| Notación | Lectura |
|---|---|
| `+` y `-` | Miembro público y privado |
| Triángulo vacío | Herencia entre clases |
| Rombo negro | Composición. El objeto del extremo del rombo construye o contiene sus partes |
| `1`, `0..1`, `0..*` y `1..*` | Uno, opcional, cero a muchos y uno a muchos |

<a id="dominio-ovino"></a>

## CL-01 · Animales, estancias e identificación

**Diseño de dominio · RF-05 y RF-16.**

```mermaid
classDiagram
    direction TB
    class Animal {
        +UUID id
        +Codigo sexo
        +Codigo raza_codigo
        +Fecha fecha_nacimiento
    }
    class Rancho {
        +UUID id
        +Texto nombre
    }
    class EstanciaAnimal {
        +Fecha fecha_ingreso
        +Fecha fecha_salida
        +Codigo motivo_ingreso
        +Codigo status
    }
    class FolioEstancia {
        +Texto folio
        +Instante valid_from
        +Instante valid_until
    }
    class IdentificadorAnimal {
        +Codigo tipo
        +Texto valor
        +Codigo status
    }
    Rancho "1" -- "0..*" EstanciaAnimal : recibe
    Animal "1" -- "0..*" EstanciaAnimal : historial
    EstanciaAnimal "1" -- "1..*" FolioEstancia : folios históricos
    Animal "1" -- "0..*" IdentificadorAnimal : identificadores
```

La fecha de nacimiento y la fecha de salida pueden faltar. Un animal conserva su identidad al trasladarse y tiene como máximo una estancia vigente. La multiplicidad del folio describe una estancia confirmada.

<a id="poo-movil"></a>

## CL-02 · Sesión y cambio de rancho

**Código de OviMobile · Observer.**

```mermaid
classDiagram
    direction TB
    class ChangeNotifier
    class SessionController {
        -SessionState _state
        +SessionState state
        +establish(Account account, Iterable~RanchMembership~ memberships, String activeRanchId) void
        +selectRanch(String ranchId) bool
        +clear() void
    }
    class SessionScope {
        +of(BuildContext context) SessionController
    }
    class SessionState {
        <<Abstract>>
    }
    class NoSession
    class ActiveSession {
        +Ranch activeRanch
        +Set~String~ effectivePermissions
    }
    class RanchMembership {
        +String profile
        +Set~String~ permissions
        +MembershipStatus status
        +bool isActive
    }
    class Account {
        +String id
        +String name
    }
    class Ranch {
        +String id
        +String name
    }
    ChangeNotifier <|-- SessionController
    SessionScope ..> SessionController : escucha
    SessionController --> "1" SessionState : estado actual
    SessionState <|-- NoSession
    SessionState <|-- ActiveSession
    ActiveSession --> "1" Account : cuenta
    ActiveSession --> "0..*" RanchMembership : vínculos activos
    RanchMembership "0..*" --> "1" Ranch : rancho
```

`activeRanchId` es opcional y `activeRanch` puede ser nulo. El vínculo seleccionado, cuando existe, pertenece a la lista de vínculos activos. `SessionController` encapsula `_state` y avisa a los widgets que observan el ámbito cuando cambia el contexto. Fuente: OviMobile, `lib/session/session_controller.dart` y `lib/session/session_models.dart`.

<a id="poo-almacenamiento"></a>

## CL-03 · Almacenamiento móvil por cuenta

**Código de OviMobile · Repository y composición.**

```mermaid
classDiagram
    direction TB
    class LocalStore {
        +String accountId
        -Database _db
        +bool isClosed
        +close() Future~void~
    }
    class DraftRepository {
        +save(Draft draft) Future~void~
        +find(ranchId, draftId) Future~Draft?~
        +delete(ranchId, draftId) Future~bool~
    }
    class OperationQueue {
        +enqueue(QueuedOperation operation) Future~void~
        +recordReceipt(ranchId, receipt) Future~void~
    }
    class DownloadRepository {
        +activate(ranchId, downloadId) Future~void~
    }
    class Database {
        <<Interface>>
    }
    LocalStore *-- "1" DraftRepository : drafts
    LocalStore *-- "1" OperationQueue : queue
    LocalStore *-- "1" DownloadRepository : downloads
    LocalStore --> "1" Database : mantiene abierta
```

El almacén crea y reúne tres objetos para trabajar con la misma base abierta. El repositorio de borradores encapsula SQL y filtra por rancho. Un borrador, una operación confirmada en el teléfono y una copia de consulta tienen responsabilidades distintas. Fuente: OviMobile, `lib/storage/`.

<a id="partos-y-mediciones"></a>

## CL-04 · Partos, crías y mediciones

**Diseño de dominio · RF-06, RF-08 y RF-15.**

```mermaid
classDiagram
    direction TB
    class Animal {
        +UUID id
        +Codigo sexo
    }
    class Gestacion {
        +Codigo status
    }
    class Parto {
        +Fecha fecha_efectiva
        +Codigo registration_kind
        +Codigo status
        +contarNacidosVivos() Entero
    }
    class CriaParto {
        +UUID client_ref
        +Codigo birth_condition
    }
    class Medicion {
        +Codigo tipo
        +Decimal valor
        +Codigo unidad
        +Fecha fecha_efectiva
    }
    Animal "1" -- "0..*" Gestacion : madre
    Animal "1" -- "0..*" Parto : madre
    Gestacion "0..1" -- "0..1" Parto : culmina
    Parto "1" *-- "1..*" CriaParto : detalles del parto
    Animal "1" -- "0..1" CriaParto : nacimiento efectivo
    Animal "1" -- "0..*" Medicion : observaciones
    CriaParto --> "0..1" Medicion : pesaje de nacimiento
```

`CriaParto` es el detalle que vincula la ficha de una cría con su parto. La composición describe ese detalle; la ficha `Animal` conserva identidad y vida propias. `contarNacidosVivos()` representa el conteo derivado de las condiciones registradas.

<a id="correcciones-y-evidencia"></a>

## CL-05 · Solicitudes, resoluciones y evidencia

**Diseño de dominio · RF-07 y RF-19.**

```mermaid
classDiagram
    direction TB
    class Usuario {
        +UUID id
        +Texto nombre
    }
    class Solicitud {
        +Codigo kind
        +Entero resource_version
        +Texto motivo
        +Codigo status
    }
    class Resolucion {
        +Codigo decision
        +Texto motivo
        +Instante resolved_at
    }
    class Archivo {
        +UUID file_id
        +Codigo purpose
        +Codigo status
    }
    class VinculoEvidencia {
        +Codigo purpose
        +Instante linked_at
    }
    Usuario "1" -- "0..*" Solicitud : solicita
    Usuario "1" -- "0..*" Resolucion : decide
    Solicitud "1" -- "0..1" Resolucion : decisión definitiva
    Solicitud "0..1" -- "0..*" VinculoEvidencia : destino ejemplo
    Archivo "1" -- "0..*" VinculoEvidencia : evidencia
```

Una solicitud en revisión conserva la versión del recurso consultada. La resolución identifica al revisor. Confirmar una aprobación requiere una transacción que aplica el cambio y registra la decisión. La solicitud es uno de los destinos tipados de evidencia.

<a id="movimientos-y-estancias"></a>

## CL-06 · Transferencias y pertenencia

**Diseño de dominio · RF-05 y RF-16.**

```mermaid
classDiagram
    direction TB
    class Rancho {
        +UUID id
        +Texto nombre
    }
    class Movimiento {
        +Codigo tipo
        +Fecha fecha_efectiva
        +Codigo status
    }
    class DetalleMovimiento {
        +Entero origin_resource_version
        +Texto folio_destino
    }
    class EstanciaAnimal {
        +Fecha fecha_ingreso
        +Fecha fecha_salida
    }
    class Animal {
        +UUID id
    }
    Rancho "1" -- "0..*" Movimiento : origen
    Rancho "0..1" -- "0..*" Movimiento : destino
    Movimiento "1" *-- "1..*" DetalleMovimiento : animales incluidos
    Animal "1" -- "0..*" DetalleMovimiento : identidad
    EstanciaAnimal "1" -- "0..*" DetalleMovimiento : estancia origen
    EstanciaAnimal "0..1" -- "0..*" DetalleMovimiento : estancia destino
```

El destino es opcional para una salida externa. La propuesta no crea la estancia destino. Al aceptar un traslado interno válido se cierra el origen y se crea el destino para el mismo animal.

<a id="asientos-y-pagos"></a>

## CL-07 · Compromisos, pagos y periodos

**Diseño de dominio · RF-18.**

```mermaid
classDiagram
    direction TB
    class Rancho {
        +UUID id
    }
    class PeriodoFinanciero {
        +Mes periodo
        +Codigo status
    }
    class Asiento {
        +Codigo tipo
        +Fecha fecha_hecho
        +ImporteMXN importe_mxn
        +calcularSaldo() ImporteMXN
    }
    class Pago {
        +Fecha fecha_pago
        +ImporteMXN importe_mxn
    }
    Rancho "1" -- "0..*" PeriodoFinanciero : periodos
    PeriodoFinanciero "1" -- "0..*" Asiento : periodo de origen
    PeriodoFinanciero "1" -- "0..*" Pago : periodo de caja
    Asiento "1" -- "0..*" Pago : liquidación
```

El saldo se calcula del importe del asiento y sus pagos. El hecho y la salida de caja pueden caer en meses distintos. Cerrar un periodo conserva su informe y los compromisos pendientes.

<a id="cuentas-y-ambitos"></a>

## CL-08 · Cuentas, vínculos e invitaciones

**Diseño de dominio · RF-01 y RF-04.**

```mermaid
classDiagram
    direction TB
    class Usuario {
        +UUID id
        +Texto nombre
        +Codigo status
    }
    class Vinculo {
        +Codigo scope_type
        +Codigo profile
        +Codigo status
    }
    class Rancho {
        +UUID id
        +Texto nombre
    }
    class Asociacion {
        +UUID id
        +Texto nombre
    }
    class Invitacion {
        +Telefono telefono
        +Codigo profile
        +Codigo status
        +Instante expires_at
    }
    Usuario "1" -- "0..*" Vinculo : titular
    Rancho "0..1" -- "0..*" Vinculo : ámbito de rancho
    Asociacion "0..1" -- "0..*" Vinculo : ámbito institucional
    Usuario "1" -- "0..*" Invitacion : emite
    Invitacion "0..*" -- "0..1" Vinculo : resultado de aceptación
```

Un vínculo pertenece exactamente a un ámbito. Una invitación pendiente no habilita acceso. Las facultades se calculan según el perfil, las concesiones, el vínculo y la operación solicitada. Los perfiles se representan como datos del vínculo porque una misma cuenta puede tener perfiles diferentes en distintos ranchos.

## Para la exposición de POO

En CL-02, sigue `selectRanch()` en el código o usa los casos de `test/session/session_controller_test.dart`. Explica cómo el controlador restringe la selección a vínculos activos y cómo el cambio actualiza los permisos que consulta la pantalla. En CL-03, sigue un borrador desde `DraftRepository.save()` hasta la consulta por rancho. Este segundo ejemplo permite explicar composición, encapsulamiento y delegación con clases implementadas. [Patrones y evidencias](../proyecto/GUIA_OVIAPP.md#patrones-evaluacion).

