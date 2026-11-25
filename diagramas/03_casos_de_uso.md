# Casos de uso de OviApp

Las elipses nombran objetivos de las personas y las líneas indican quién participa. El límite de cada diagrama señala el módulo de OviApp. Lee los actores junto con los [perfiles y permisos del SRS](../requerimientos/REGLAS_DE_NEGOCIO.md#permisos): las facultades dependen del vínculo, el rancho o la asociación y la operación.

Cada vista se vincula al [requisito funcional correspondiente](../requerimientos/REQUERIMIENTOS.md#alcance). Para la exposición, el [caso de parto con dos crías](../requerimientos/ACEPTACION.md#evaluacion-academica) incluye pasos, condiciones y resultado.

<a id="cuentas-y-acceso"></a>

## CU-01 · Cuenta, sesión y recuperación

```mermaid
flowchart LR
    A1["«actor» Persona usuaria"]
    A2["«actor» Soporte autorizado"]
    subgraph OVI["OviApp · RF-01"]
        direction TB
        U1(["Registrar cuenta"])
        U2(["Verificar medio de contacto"])
        U3(["Iniciar sesión"])
        U4(["Cambiar medio de contacto"])
        U5(["Recuperar acceso a la misma cuenta"])
        U6(["Cerrar sesión en este dispositivo"])
        U7(["Tramitar recuperación excepcional"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A1 --- U4
    A1 --- U5
    A1 --- U6
    A2 --- U7
```

El acceso por contraseña con cuentas ficticias pertenece al prototipo. La verificación OTP/SMS y el segundo factor TOTP corresponden a la versión operativa. La recuperación conserva la identidad y los vínculos; soporte interviene solo en el expediente autorizado.

<a id="produccion-y-sanidad"></a>

## CU-02 · Inventario, ficha e identificación

```mermaid
flowchart LR
    A1["«actor» Dueño o trabajador con captura"]
    A2["«actor» Lector con ámbito autorizado"]
    subgraph OVI["OviApp · RF-05 · RF-15 · RF-16 · RF-20"]
        direction TB
        U1(["Consultar inventario por fecha y filtros"])
        U2(["Consultar ficha e historial de un animal"])
        U3(["Dar de alta un animal con su estancia"])
        U4(["Asignar folio de manejo"])
        U5(["Registrar identificador físico"])
        U6(["Consultar edad y grado de precisión"])
        U7(["Consultar genealogía"])
    end
    A2 --- U1
    A2 --- U2
    A1 --- U3
    A1 --- U4
    A1 --- U5
    A2 --- U6
    A2 --- U7
```

El folio corresponde a la estancia. La identidad global se conserva al trasladar al animal. El historial y la genealogía muestran los campos permitidos por el vínculo activo.

<a id="revision-y-economia"></a>

## CU-03 · Correcciones y revisión institucional

```mermaid
flowchart LR
    A1["«actor» Dueño o trabajador solicitante habilitado"]
    A2["«actor» Administrador o técnico evaluador asignado"]
    subgraph OVI["OviApp · RF-07 · RF-19"]
        direction TB
        U1(["Solicitar corrección de dato protegido"])
        U2(["Solicitar alta extemporánea"])
        U3(["Consultar estado de la solicitud"])
        U4(["Cancelar solicitud pendiente"])
        U5(["Revisar propuesta y evidencia"])
        U6(["Aprobar y aplicar una corrección"])
        U7(["Rechazar una solicitud con motivo"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A1 --- U4
    A2 --- U5
    A2 --- U6
    A2 --- U7
```

La propuesta se presenta en línea y conserva la versión revisada. Un revisor institucional independiente comprueba el ámbito y la versión antes de decidir. La aprobación y la aplicación se confirman juntas.

<a id="equipo-y-vinculos"></a>

## CU-04 · Invitaciones, equipo y permisos

```mermaid
flowchart LR
    A1["«actor» Dueño autorizado"]
    A2["«actor» Persona invitada"]
    A3["«actor» Administrador de asociación"]
    subgraph OVI["OviApp · RF-04"]
        direction TB
        U1(["Crear invitación interna al rancho"])
        U2(["Reenviar o cancelar una invitación"])
        U3(["Consultar invitación pendiente"])
        U4(["Aceptar o rechazar invitación"])
        U5(["Ajustar permisos de un vínculo del rancho"])
        U6(["Retirar acceso de un integrante del rancho"])
        U7(["Gestionar integrantes y ámbitos institucionales"])
    end
    A1 --- U1
    A1 --- U2
    A2 --- U3
    A2 --- U4
    A1 --- U5
    A1 --- U6
    A3 --- U7
```

La invitación se consulta dentro de OviApp. La aceptación habilita el vínculo tras verificar las condiciones aplicables. El retiro de un codueño se reserva al dueño oficial. La adscripción de un veterinario a la asociación y su invitación a un rancho son trámites distintos.

<a id="ranchos-y-afiliacion"></a>

## CU-05 · Ranchos, afiliación y expediente

```mermaid
flowchart LR
    A1["«actor» Dueño"]
    A2["«actor» Administrador o técnico asignado"]
    subgraph OVI["OviApp · RF-02 · RF-03"]
        direction TB
        U1(["Registrar un rancho independiente"])
        U2(["Solicitar afiliación"])
        U3(["Aceptar o rechazar afiliación"])
        U4(["Consultar expediente institucional activo"])
        U5(["Solicitar baja de afiliación"])
        U6(["Confirmar salida de la asociación"])
        U7(["Consultar archivo histórico permitido"])
    end
    A1 --- U1
    A1 --- U2
    A2 --- U3
    A2 --- U4
    A1 --- U5
    A2 --- U6
    A2 --- U7
```

El alta del rancho y la afiliación son operaciones separadas. El expediente institucional depende del ámbito y de los datos compartidos. La salida también se vuelve efectiva tras el plazo definido si no hay respuesta.

<a id="reproduccion-y-partos"></a>

## CU-06 · Reproducción, partos y crías

```mermaid
flowchart LR
    A1["«actor» Dueño o trabajador con captura"]
    A2["«actor» Veterinario evaluador autorizado"]
    subgraph OVI["OviApp · RF-06 · RF-15 · RF-20"]
        direction TB
        U1(["Registrar parto y sus crías"])
        U2(["Conservar borrador de parto"])
        U3(["Completar faltantes permitidos de las crías"])
        U4(["Registrar filiación con su grado de certeza"])
        U5(["Registrar evaluación de aptitud reproductiva"])
        U6(["Registrar diagnóstico reproductivo"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A1 --- U4
    A2 --- U5
    A2 --- U6
```

El parto y las fichas de sus crías se guardan como una unidad. Una captura provisional conserva sus faltantes y responsable. La aptitud reproductiva exige una evaluación veterinaria registrada.

<a id="manejo-y-sanidad"></a>

## CU-07 · Pesajes, destete y sanidad

```mermaid
flowchart LR
    A1["«actor» Dueño o capturista habilitado"]
    A2["«actor» Dueño o encargado de configuración"]
    A3["«actor» Veterinario autorizado"]
    subgraph OVI["OviApp · RF-08 · RF-11 · RF-15"]
        direction TB
        U1(["Registrar un pesaje"])
        U2(["Actualizar corral actual"])
        U3(["Registrar evento sanitario individual o de lote"])
        U4(["Aislar o reintegrar un animal con permiso"])
        U5(["Configurar la referencia de destete"])
        U6(["Confirmar destete parcial o total"])
        U7(["Registrar valoración clínica"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A3 --- U3
    A1 --- U4
    A3 --- U4
    A2 --- U5
    A1 --- U6
    A3 --- U7
```

Un aviso de destete guía la atención del usuario. El estado cambia al registrar el destete efectivo de las crías seleccionadas. Los controles sanitarios conservan fecha, responsable y alcance del lote.

<a id="nutricion-y-dietas"></a>

## CU-08 · Nutrición, fórmulas y dietas

```mermaid
flowchart LR
    A1["«actor» Dueño o encargado habilitado"]
    A2["«actor» Veterinario competente habilitado"]
    subgraph OVI["OviApp · RF-09"]
        direction TB
        U1(["Registrar ingrediente, análisis o precio"])
        U2(["Preparar borrador de fórmula"])
        U3(["Comparar sustituciones de ingredientes"])
        U4(["Validar análisis o perfil nutricional"])
        U5(["Validar una versión de fórmula"])
        U6(["Asignar dieta según condiciones autorizadas"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A2 --- U3
    A2 --- U4
    A2 --- U5
    A1 --- U6
    A2 --- U6
```

Los análisis, precios y fórmulas se interpretan con su versión. El cálculo ayuda a comparar opciones. La aprobación profesional exige datos completos y un validador competente.

<a id="sincronizacion-y-offline"></a>

## CU-09 · Consulta offline, captura y sincronización

```mermaid
flowchart LR
    A1["«actor» Usuario móvil autorizado"]
    A2["«actor» Usuario web con ámbito autorizado"]
    A3["«actor» Revisor competente al reconectar"]
    subgraph OVI["OviApp · RF-14"]
        direction TB
        U1(["Descargar copia de consulta autorizada"])
        U2(["Consultar información descargada"])
        U3(["Guardar captura móvil sin conexión"])
        U4(["Consultar estados y acuses de la cola"])
        U5(["Reintentar envío de una captura pendiente"])
        U6(["Revisar operación observada o en conflicto"])
    end
    A1 --- U1
    A2 --- U1
    A1 --- U2
    A2 --- U2
    A1 --- U3
    A1 --- U4
    A1 --- U5
    A3 --- U6
```

La escritura offline corresponde al móvil con autorización vigente. El portal utiliza copias para consulta. El reintento conserva la identidad de la operación y el acuse indica si el servidor aceptó, rechazó o dejó en revisión la captura.

<a id="movimientos-y-bajas"></a>

## CU-10 · Traslados, bajas y mortalidad

```mermaid
flowchart LR
    A1["«actor» Trabajador habilitado o dueño de origen"]
    A2["«actor» Dueño de origen"]
    A3["«actor» Dueño de destino"]
    A4["«actor» Capturista de baja autorizado"]
    subgraph OVI["OviApp · RF-05 · RF-16 · RF-17"]
        direction TB
        U1(["Preparar borrador de traslado"])
        U2(["Confirmar propuesta de transferencia"])
        U3(["Aceptar o rechazar transferencia"])
        U4(["Registrar salida externa autorizada"])
        U5(["Registrar muerte o sacrificio"])
        U6(["Reportar extravío y registrar recuperación"])
    end
    A1 --- U1
    A2 --- U2
    A3 --- U3
    A2 --- U4
    A4 --- U5
    A4 --- U6
```

La confirmación de la propuesta mantiene la estancia origen hasta la aceptación válida del destino. Una baja conserva la identidad y el historial. Las correcciones protegidas siguen el trámite de la vista de correcciones.

<a id="finanzas-y-cierre"></a>

## CU-11 · Finanzas y cierre de periodos

```mermaid
flowchart LR
    A1["«actor» Dueño o encargado financiero habilitado"]
    A2["«actor» Dueño facultado para cerrar"]
    subgraph OVI["OviApp · RF-18"]
        direction TB
        U1(["Registrar compromiso de ingreso o egreso"])
        U2(["Registrar un cobro o pago efectivo"])
        U3(["Distribuir el importe según criterio permitido"])
        U4(["Consultar saldos y resultado de caja"])
        U5(["Preparar el periodo para revisión"])
        U6(["Confirmar cierre del periodo en línea"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A1 --- U4
    A1 --- U5
    A2 --- U6
```

El asiento conserva el periodo del hecho y el pago entra a la caja de su fecha. Preparar el periodo y aprobar su cierre requieren facultades distintas. Los ajustes respetan la versión ya emitida.

<a id="indicadores-y-reportes"></a>

## CU-12 · Indicadores y reportes por ámbito

```mermaid
flowchart LR
    A1["«actor» Usuario con lectura de las fuentes requeridas"]
    subgraph OVI["OviApp · RF-10 · RF-16"]
        direction TB
        U1(["Consultar indicadores productivos"])
        U2(["Consultar indicadores económicos autorizados"])
        U3(["Revisar población, cobertura y calidad del cálculo"])
        U4(["Consultar un informe ya emitido"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A1 --- U4
```

La lectura de indicadores económicos exige permiso sobre los datos de entrada. Las correcciones efectivas actualizan la vista calculada y conservan la versión emitida del informe.

<a id="intercambio-xlsx"></a>

## CU-13 · Importación, exportación y portabilidad

```mermaid
flowchart LR
    A1["«actor» Dueño o encargado con permiso para el conjunto"]
    subgraph OVI["OviApp · RF-13"]
        direction TB
        U1(["Descargar plantilla autorizada"])
        U2(["Cargar archivo XLSX para validar"])
        U3(["Revisar vista previa y errores por unidad"])
        U4(["Confirmar importación de unidades válidas"])
        U5(["Consultar resultados y acuses de importación"])
        U6(["Exportar campos autorizados"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A1 --- U4
    A1 --- U5
    A1 --- U6
```

La importación se confirma en línea por unidad indivisible. OviApp conserva identidades y controla duplicados. La exportación respeta los permisos del conjunto e incluye los metadatos definidos.

<a id="oferta-comercial"></a>

## CU-14 · Oferta comercial de animales

```mermaid
flowchart LR
    A1["«actor» Dueño o delegado comercial autorizado"]
    A2["«actor» Dueño facultado"]
    A3["«actor» Visitante con acceso a la oferta"]
    subgraph OVI["OviApp · RF-21"]
        direction TB
        U1(["Preparar borrador de oferta"])
        U2(["Pausar oferta autorizada"])
        U3(["Reservar animal ofrecido con permiso"])
        U4(["Consultar una oferta visible"])
        U5(["Cerrar oferta por venta confirmada"])
        U6(["Confirmar publicación de oferta"])
    end
    A1 --- U1
    A1 --- U2
    A1 --- U3
    A3 --- U4
    A2 --- U5
    A2 --- U6
```

Una persona con permiso comercial puede preparar la oferta; publicar requiere confirmación del dueño. La publicación muestra los campos permitidos según su audiencia. La reserva conserva la pertenencia del animal y la venta final se vincula al movimiento confirmado.

La consulta de animales mediante QR está fuera del alcance de esta versión según [RF-12](../requerimientos/REQUERIMIENTOS.md#rf-12). El QR de la exposición abre el portal de la demo y se describe en [DOC-008](../requerimientos/ACEPTACION.md#evaluacion-academica).

