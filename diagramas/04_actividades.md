# Diagramas de flujo y actividades

Los nodos redondeados indican inicio o fin. Los rombos indican decisiones. Los flujos representan [reglas del SRS](../requerimientos/REGLAS_DE_NEGOCIO.md) y se comprueban mediante los [escenarios de aceptación](../requerimientos/ACEPTACION.md#aceptacion).

<a id="captura-parto"></a>

## Captura de parto

```mermaid
flowchart TB
    I([Iniciar registro]) --> M["Elegir madre y fecha"]
    M --> R{"¿Hay conexión?"}
    R -->|Sí| V{"¿Reserva vigente?"}
    V -->|No| E([Mostrar conflicto de captura])
    R -->|No| O{"¿Autorización offline vigente?"}
    O -->|No| X([Bloquear captura y pedir reconexión])
    V -->|Sí| C["Completar fichas de crías"]
    O -->|Sí| C
    C --> K{"¿Faltan datos que admiten provisionalidad?"}
    K -->|Sí| F["Registrar motivo y responsable del faltante"]
    K -->|No| G["Validar y confirmar el conjunto"]
    F --> G
    G --> H{"¿Sigue en línea?"}
    H -->|No| Q["Guardar operación en cola si está autorizada"]
    H -->|Sí| S["Enviar el conjunto a OviAPI"]
    Q --> Z([Mostrar en dispositivo])
    S --> A([Mostrar el acuse cuando llegue])
```

RF-06, RF-14 y A-05 a A-08. El guardado local no incorpora crías al inventario central hasta que se admite la operación.

<a id="flujo-correccion"></a>

## Solicitud de corrección

```mermaid
flowchart TB
    I([Detectar un dato protegido incorrecto]) --> P["Presentar propuesta, motivo y evidencia o justificación"]
    P --> Q["Registro pendiente de revisión"]
    Q --> R{"¿Revisor competente e independiente en ámbito vigente?"}
    R -->|No| X([Denegar la resolución])
    R -->|Sí| V{"¿Coincide la versión revisada?"}
    V -->|No| K([Informar conflicto sin aplicar la propuesta])
    V -->|Sí| A{"¿Se aprueba la corrección?"}
    A -->|Sí| G["Registrar resolución y aplicar cambio juntos"]
    A -->|No| J["Registrar rechazo y motivo"]
    G --> H([Conservar versiones y auditoría])
    J --> H
```

RF-07 y RF-19. La solicitud por sí sola no modifica la ficha.

<a id="flujo-transferencia"></a>

## Transferencia entre ranchos

```mermaid
flowchart TB
    I([Preparar propuesta]) --> V["Dueño de origen confirma en línea"]
    V --> P["Reservar lote y mantener pertenencia de origen"]
    P --> D{"¿Dueño destino acepta dentro de la vigencia?"}
    D -->|No · rechazo o vencimiento| L([Liberar reserva y conservar estancia])
    D -->|Sí| C{"¿Folios, versiones y permisos válidos?"}
    C -->|No| B([Informar error sin transferir el lote])
    C -->|Sí| S["Cerrar estancias origen y crear estancias destino"]
    S --> F([Confirmar movimiento y conservar identidad])
```

RF-05 y RF-16. La cancelación autorizada antes de aceptar también libera la reserva.

<a id="flujo-destete"></a>

## Destete parcial o total

```mermaid
flowchart TB
    I([Consultar crías lactantes]) --> S["Seleccionar solo las crías destetadas"]
    S --> P["Registrar fecha, peso o motivo de ausencia"]
    P --> C["Confirmar las crías seleccionadas"]
    C --> D{"¿Quedan crías lactantes activas?"}
    D -->|Sí| M([Mantener ciclo de la madre])
    D -->|No · finalización por destete| F([Finalizar ciclo administrativo por destete])
```

RF-11. Si la madre pierde todas las crías activas, se registra situación por revisar según el SRS, sin deducir un destete.

<a id="flujo-xlsx"></a>

## Importación XLSX

```mermaid
flowchart TB
    I([Cargar plantilla]) --> A["Validar versión, procedencia, ámbito y tipos"]
    A --> V{"¿El archivo admite previsualización?"}
    V -->|No| X([Devolver errores])
    V -->|Sí| P["Previsualizar por unidad e identificar errores"]
    P --> C{"¿Confirma las unidades válidas?"}
    C -->|No| D([Conservar vista previa sin aplicar])
    C -->|Sí| W["Revalidar cambios y permisos al aplicar"]
    W --> R["Guardar unidad indivisible con identidad de operación"]
    R --> F([Entregar acuse y resultados por unidad])
```

RF-13 y A-21/A-30. Un parto y sus crías forman una unidad indivisible. Repetir la misma unidad confirmada conserva su resultado.

<a id="flujo-cierre"></a>

## Preparación y cierre financiero

```mermaid
flowchart TB
    I([Preparar periodo]) --> R["Calcular totales de hechos y caja, y revisar faltantes"]
    R --> P["Generar versión preparada"]
    P --> V{"¿Versión preparada vigente y dueño autorizado?"}
    V -->|No| C([Revisar preparación o permisos])
    V -->|Sí| A["Confirmar cierre en línea"]
    A --> F([Conservar versión de informe y saldo de compromisos])
```

RF-18. Registrar un pago posterior en un periodo de caja abierto conserva el corte anterior.
