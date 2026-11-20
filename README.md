# OviDocs

Documentación de ingeniería de software de **OviApp**, también denominado AgroTech en las fuentes de levantamiento. Define una aplicación para la administración ovina de productores y asociaciones, con captura móvil y portal institucional.

## Documentos vigentes

| Documento | Propósito |
|---|---|
| [Requisitos y mapa del SRS](requerimientos/REQUERIMIENTOS.md) | Alcance, 21 identificadores RF, 10 RNF, operación y referencias; índice de la especificación completa |
| [Reglas de negocio](requerimientos/REGLAS_DE_NEGOCIO.md) | Permisos, partos, sincronización, animales, sanidad, movimientos, finanzas, Excel y límites comerciales |
| [Aceptación y trazabilidad](requerimientos/ACEPTACION.md) | Escenarios A-01 a A-30, datos sintéticos DOC-004, cobertura RF/RNF, aprobación y condiciones G-01 a G-04 |
| [Contratos API — DOC-002](arquitectura/CONTRATOS_API.md) | ADR-001 a ADR-008, endpoints, diccionario de datos y ejemplos |
| [Modelo de datos — DOC-003](arquitectura/MODELO_DE_DATOS.md) | Entidades, relaciones, restricciones, estados, versiones, auditoría y conservación |
| [Plantilla XLSX y libros de prueba — DOC-005](requerimientos/REGLAS_DE_NEGOCIO.md#plantilla-doc005) | Plantilla propia v1, ejemplos válido/repetido y negativos de folio, fecha, ámbito, fórmula y parto indivisible |
| [Privacidad — DOC-007](requerimientos/REGLAS_DE_NEGOCIO.md#privacidad-doc007) | Inventario, borradores de avisos, atención de derechos, disposición y restauración; revisión/aprobación G-03 pendiente |
| [Propuesta de operación — DOC-008](requerimientos/ACEPTACION.md#propuesta-operacion-doc008) | Ensayo en Oregon, costo de referencia, propuesta de presupuesto/alertas, calendario por entregables y ficha de decisión; aceptación pendiente |
| [Guía del proyecto](proyecto/GUIA_OVIAPP.md) | Contexto, perfiles, lectura del negocio, arquitectura y rutas de consulta del SRS |
| [Definición de producto F-10](fuentes/DEFINICION_PRODUCTO_2026-11-15.md) | Fuente de definición con corte 2026-11-15, conservada para trazabilidad; no es otra especificación de mantenimiento |
| [AgroTech Resumen.pdf](fuentes/AgroTech%20Resumen.pdf) | Fuente documental del levantamiento original |
| [Resumen Reunion.pdf](fuentes/Resumen%20Reunion.pdf) | Reunión de levantamiento del 10 de noviembre de 2026 |
| [Proyección de producción ovina F-11](fuentes/Proyeccion_Produccion_Ovinos.xlsx) | Libro fuente de escenarios y registro agregado; cotejo en SRS §9.3, sin modificar el original |
| [Generalidades de la aplicación de gestión ovina F-12](fuentes/Generalidades_app_gestion_ovina_completado.docx) | Organizaciones, condiciones de campo y [propuestas pendientes de validación](requerimientos/REQUERIMIENTOS.md#propuestas-f12) |

Para conocer el proyecto, comienza por la guía. Para implementar o comprobar una función, utiliza su ficha RF y las reglas vinculadas del SRS. El SRS se organiza en cinco documentos temáticos con una sola definición por tema. Se conservan los números de sección y todos los identificadores; el [mapa del SRS](requerimientos/REQUERIMIENTOS.md#mapa-del-srs) permite localizar las referencias numéricas. La guía resume el proyecto y las fuentes conservan su origen documental.

Los [contratos API comunes — DOC-002](arquitectura/CONTRATOS_API.md#contratos-api) se mantienen en `arquitectura/CONTRATOS_API.md`, sección 1.5 del SRS. Al 17 de noviembre de 2026, ADR-001 v1.0 está aprobado con ajuste v1.1; ADR-002 a ADR-008 v1.0 quedan definidos por delegación de diseño: errores, paginación, autenticación/permisos, acuses/idempotencia, archivos, descargas offline y convenciones. Incluyen reglas, ejemplos y aplicación gradual para el equipo. Esta primera base común no acredita implementación, pruebas ni aprobación integral del SRS; los [endpoints por módulo](arquitectura/CONTRATOS_API.md#endpoints-api) se especifican en SRS §1.6, con entradas, permisos, respuestas y ejemplos; quedan su implementación y comprobación.

El [diccionario de datos](arquitectura/CONTRATOS_API.md#diccionario-api) concreta tipos, límites, nulabilidad y estructuras de solicitudes/respuestas compartidas por backend y clientes.

Los [ejemplos de los flujos principales](arquitectura/CONTRATOS_API.md#ejemplos-api) y el [cierre documental de DOC-002](arquitectura/CONTRATOS_API.md#cierre-doc-002) completan esta base de diseño; su implementación, traducción a OpenAPI y pruebas reales continúan pendientes.

El [modelo de datos — DOC-003](arquitectura/MODELO_DE_DATOS.md#modelo-datos-doc003) contiene entidades/campos, [relaciones y cardinalidades](arquitectura/MODELO_DE_DATOS.md#relaciones-doc003), [restricciones de integridad](arquitectura/MODELO_DE_DATOS.md#restricciones-doc003), [estados y transiciones](arquitectura/MODELO_DE_DATOS.md#estados-doc003) y [versiones/auditoría](arquitectura/MODELO_DE_DATOS.md#versiones-doc003), enlazados a DOC-002. Se presenta como una especificación unificada de diseño, no como tablas implementadas.

DOC-003 v1.0 incluye la [correspondencia con los escenarios de aceptación](arquitectura/MODELO_DE_DATOS.md#aceptacion-doc003) y queda integrado como especificación documental del modelo lógico. Su implementación y validación en software permanecen sujetas a las comprobaciones del SRS.

Los [datos sintéticos y escenarios compartidos — DOC-004 v1.0](requerimientos/ACEPTACION.md#datos-prueba-doc004), definidos el 18 de noviembre de 2026, reúnen dos ranchos A/B, una asociación ficticia y ocho cuentas para los seis perfiles. Fijan identidades, fechas, ámbitos y resultados de parto, nutrición, inventario, cohortes, pesos y caja para A-01/A-06/A-19/A-20 y sus negativos. Los conjuntos son independientes, salvo combinación expresa. Es una preparación documental: cargadores y ensayos de aplicación siguen pendientes; no acredita verificación real de cuentas ni validación profesional.

[DOC-005 v1.0](requerimientos/REGLAS_DE_NEGOCIO.md#plantilla-doc005) materializa la [plantilla XLSX](intercambio/outputs/doc005-v1/Plantilla_OviApp_v1.xlsx) y siete libros de ensayo en `intercambio/outputs/doc005-v1/`. Metadatos queda oculta y protegida y el libro abre en Animales, con capturas editables. La base técnica debe personalizarse automáticamente antes de entregarla al productor; la descarga y la validación de procedencia/permiso en servidor quedan por implementar. Ocultar/proteger no proporciona confidencialidad del contenido. El catálogo de §9.4 define preparación, tipos, referencias y resultados esperados. Su revisión estructural no sustituye las pruebas del importador/exportador ni la aceptación A-21/A-30.

La [coordinación documental DOC-008 v1.0](requerimientos/ACEPTACION.md#operacion-doc008) queda **cerrada para preparar la demo**: presentación **confirmada el 03/12/2026**, **laptop personal de Ivan**, API/PostgreSQL locales, presupuesto **0**; Ivan prepara y prueba, y se muestra **todo lo resuelto y funcional**. Se conservan Juan Marco como suplente aceptado y cuenta UAG con accesos propios/MFA y recuperación reportados. Las pruebas, continuidad y aceptación integral G-01 no se declaran ejecutadas/aprobadas. La [configuración EC2](requerimientos/ACEPTACION.md#propuesta-operacion-doc008), financiación y calendario comercial quedan para la etapa posterior.

La [preparación DOC-007 v1.0 documental](requerimientos/REGLAS_DE_NEGOCIO.md#privacidad-doc007) queda **cerrada con pendientes institucionales explícitos**. Conserva inventario, [borradores de avisos](requerimientos/REGLAS_DE_NEGOCIO.md#avisos-doc007), plazos y procedimiento de derechos/restauración. Se prevé participación de Jalisco y asociaciones ovinas; dependencia/asociaciones concretas, roles legales, domicilios, contactos y revisión jurídica quedan **por definir** en [G-03](requerimientos/ACEPTACION.md#coordinacion-doc007). El cierre documental no aprueba avisos, ensayos ni uso con datos reales.

Para el prototipo académico, la verificación OTP/SMS y el segundo factor TOTP quedan pendientes para una etapa posterior. La demostración utiliza cuentas y datos ficticios; no equivale a verificación real ni sustituye los requisitos de seguridad de la versión operativa. El límite está en SRS §1.1 y ADR-004.

El [cotejo del Excel F-11](requerimientos/REGLAS_DE_NEGOCIO.md#revision-excel-f11) registra diferencias de indicadores, supuestos y límites del modelo. El libro de proyección ya está disponible; la Sábana individual sigue pendiente.

## Estado documental y alcance

**Versión documental:** 1.0, 15 de noviembre de 2026. El SRS está completo para revisión y aprobación; no acredita software implementado, validación profesional, pruebas aprobadas o servicio en producción.

La versión de producto incluye cuentas y permisos, ranchos y afiliación, animales e inventario, partos y correcciones, sanidad, destete, nutrición, indicadores, finanzas, Excel, operación offline, mortalidad y otras bajas, ventas, transferencias y oferta comercial básica. RF-12 conserva su identificador, pero QR está fuera de esta versión. RF-21 y RNF-05 a RNF-10 mantienen su origen adicional respecto del levantamiento.

Los [30 escenarios de aceptación](requerimientos/ACEPTACION.md#aceptacion) permiten comprobar los requisitos. Las [condiciones G-01 a G-04](requerimientos/ACEPTACION.md#cierre) separan aprobación de producto/operación, validación profesional, privacidad y pruebas reales.

La presentación de la demo ante profesores UAG está **confirmada para el 3 de diciembre de 2026**, con asociación de prueba y datos ficticios; sustituye la referencia anterior del 27/11. Se ejecutará en la laptop de Ivan y mostrará lo resuelto y funcional; no equivale a una fecha de lanzamiento comercial de toda la versión.

## Organización

```text
OviDocs/
├── README.md
├── .gitignore
├── proyecto/
│   └── GUIA_OVIAPP.md
├── requerimientos/
│   ├── REQUERIMIENTOS.md
│   ├── REGLAS_DE_NEGOCIO.md
│   └── ACEPTACION.md
├── arquitectura/
│   ├── CONTRATOS_API.md
│   └── MODELO_DE_DATOS.md
├── intercambio/
│   └── outputs/doc005-v1/  Plantilla XLSX y siete libros de prueba
└── fuentes/
    ├── AgroTech Resumen.pdf
    ├── Resumen Reunion.pdf
    ├── DEFINICION_PRODUCTO_2026-11-15.md
    ├── Proyeccion_Produccion_Ovinos.xlsx
    └── Generalidades_app_gestion_ovina_completado.docx
```

Cada documento temático conserva su parte normativa del SRS; la guía conserva contexto y arquitectura; las fuentes conservan el origen documental. No se mantienen cuestionarios paralelos como especificaciones vigentes. La estructura conceptual de módulos de API se consulta en la [guía](proyecto/GUIA_OVIAPP.md#estructura-conceptual-de-la-api).

## Repositorios del proyecto

| Repositorio | Responsabilidad | Tecnología |
|---|---|---|
| [OviDocs](https://github.com/OviApp-UAG/OviDocs) | Contexto, requisitos, aceptación y fuentes | Markdown y documentos fuente |
| [OviAPI](https://github.com/OviApp-UAG/OviAPI) | API y reglas, permisos, acceso a datos y sincronización | Python + Django REST Framework + Gunicorn |
| [OviWeb](https://github.com/OviApp-UAG/OviWeb) | Portal de asociación y consulta PWA | React + TypeScript + Vite |
| [OviMobile](https://github.com/OviApp-UAG/OviMobile) | Captura de campo y consulta móvil | Flutter + Dart; SQLite |

## Arquitectura conservada

```mermaid
flowchart LR
    MOBILE["OviMobile · Flutter + Dart"] <--> LOCAL["SQLite · datos locales y capturas pendientes"]
    WEB["OviWeb · React + TypeScript + Vite"]
    subgraph AWS["AWS Cloud"]
        subgraph EC2["Amazon EC2 · Linux"]
            subgraph COMPOSE["Docker Compose"]
                API["Contenedor API<br/>Django REST Framework + Gunicorn<br/>Autenticación · RBAC · permisos por rancho"]
                DB["Contenedor DB<br/>PostgreSQL · conexión interna privada"]
                VOL[("Volumen persistente")]
                API <--> DB
                DB <--> VOL
            end
        end
        FILES["Amazon S3 · fotos y evidencias"]
        API <--> FILES
    end
    MOBILE <-->|REST / HTTPS · sincronización| API
    WEB <-->|REST / HTTPS| API
```

Una única API REST sobre HTTPS y PostgreSQL comparten una EC2 Linux en contenedores distintos gestionados con Docker Compose. PostgreSQL utiliza red interna privada y volumen persistente, sin acceso público. Amazon S3 permanece separado para fotos y evidencias. La API utiliza Gunicorn.

El [SRS §1.3.1](requerimientos/REQUERIMIENTOS.md#threads-api-ec2) define threads de atención HTTP con Gunicorn `gthread`; propone un perfil inicial de dos procesos por dos threads, sujeto a medición. La configuración de despliegue corresponde a OPS-002, la seguridad/integridad concurrente al backend y su ajuste a OPS-006/OPS-010. Está documentado, pendiente de implementar y comprobar en EC2; no autoriza gasto para la demo de presupuesto 0.

El móvil captura offline y sincroniza; la PWA consulta solo información descargada. Las reglas de permiso, tiempo, reserva y conflicto están definidas en el [SRS](requerimientos/REGLAS_DE_NEGOCIO.md#offline). Respaldo y recuperación están en los [RNF y operación](requerimientos/REQUERIMIENTOS.md#calidad).

Se conservan las elecciones de arquitectura. Versiones, región, instancia, alojamiento del portal y configuración concreta se registrarán al desplegar y se comprobarán contra los requisitos; no se afirman configuradas o financiadas.

## Mantenimiento y trazabilidad

- Actualizar cada definición en su documento temático y revisar sus referencias, trazabilidad y resumen en la guía.
- Conservar RF-01 a RF-20 y RNF-01 a RNF-04, identificando los requisitos adicionales y las exclusiones.
- Referenciar documentos reales; F-02/F-06 son levantamiento y F-10 es la definición de producto integrada.
- Mantener separados definición, aprobación formal, implementación y evidencia de pruebas.
- Revisar enlaces, permisos, ejemplos numéricos y trazabilidad antes de aceptar una nueva versión documental.

Las fuentes originales permanecen en fuentes/. Los ejemplos son ficticios o anonimizados. AGENTS.md continúa siendo local y está excluido de Git junto con secretos y temporales.
