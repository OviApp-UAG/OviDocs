# Diagramas UML de secuencia

Interacciones previstas por el SRS. Los resultados se verifican con los escenarios de aceptación y los contratos de API.

<a id="secuencia-parto"></a>

## Registrar parto con dos crías

```mermaid
sequenceDiagram
    actor Persona as Trabajador autorizado
    participant Movil as OviMobile
    participant Api as OviAPI
    participant Db as PostgreSQL
    Persona->>Movil: Confirma parto y dos crías
    Movil->>Movil: Guarda la operación en SQLite
    Movil-->>Persona: Muestra captura pendiente
    Note over Movil,Api: Al recuperar la conexión
    Movil->>Api: Envía la operación por HTTPS
    Api->>Api: Valida ámbito y contenido
    alt Datos válidos
        Api->>Db: Confirma conjunto y acuse en una transacción
        Db-->>Api: Devuelve el resultado confirmado
        Api-->>Movil: Devuelve el acuse
        Movil-->>Persona: Muestra confirmación
    else Datos inválidos
        Api-->>Movil: Rechaza la operación
        Movil-->>Persona: Muestra el motivo del rechazo
    end
```

Referencia de evaluación [A-06](../requerimientos/ACEPTACION.md#evaluacion-academica). El diagrama parte de una captura con autorización offline vigente.

<a id="secuencia-reintento"></a>

## Recuperar el acuse de una captura

```mermaid
sequenceDiagram
    participant Cola as Cola SQLite
    participant App as OviMobile
    participant Api as OviAPI
    participant Db as PostgreSQL
    App->>Cola: Recupera operación pendiente
    App->>Api: Envía la misma identidad de operación
    Api->>Db: Coordina efecto y acuse durable
    Note over App,Api: Respuesta perdida o tiempo agotado
    App->>Api: Consulta el acuse
    Api->>Db: Busca resultado por identidad y ámbito
    alt Acuse encontrado
        Api-->>App: Devuelve resultado durable
        App->>Cola: Aplica estado recibido
    else Operación sin acuse
        Api-->>App: Informa ausencia de resultado
        App->>Api: Reenvía la misma operación
    else Consulta temporalmente fallida
        App->>Cola: Conserva pendiente para nuevo intento
    end
```

[ADR-005 y RF-14](../arquitectura/CONTRATOS_API.md#contratos-api). El reenvío conserva identidad y contenido; un conflicto o rechazo requiere el tratamiento de dominio correspondiente.

<a id="secuencia-sesion"></a>

## Inicio de sesión y consulta autorizada

```mermaid
sequenceDiagram
    actor Persona
    participant Cliente as OviWeb u OviMobile
    participant Api as OviAPI
    participant Db as PostgreSQL
    Persona->>Cliente: Ingresa identificador y contraseña
    Cliente->>Api: Solicita inicio de sesión
    Api->>Db: Comprueba cuenta y credencial
    alt Credencial válida y requisitos completos
        Api->>Db: Registra sesión de dispositivo
        Api-->>Cliente: Entrega acceso y renovación por su canal
        Cliente->>Api: Consulta recurso del rancho
        Api->>Db: Comprueba sesión y permisos vigentes
        Api-->>Cliente: Devuelve datos autorizados o deniega acceso
    else Credencial inválida
        Api-->>Cliente: Devuelve error genérico
    else Segundo factor exigido en la versión operativa
        Api-->>Cliente: Devuelve desafío
    end
```

Web recibe renovación en cookie; móvil la conserva mediante almacenamiento seguro. El segundo factor queda fuera del prototipo conforme a [ADR-004](../arquitectura/CONTRATOS_API.md#contratos-api).
