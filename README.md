# OviDocs

Documentación de ingeniería de software de **OviApp**, también denominado AgroTech en las fuentes de levantamiento. Define una aplicación para la administración ovina de productores y asociaciones, con captura móvil y portal institucional.

## Documentos vigentes

| Documento | Propósito |
|---|---|
| [SRS completo](requerimientos/REQUERIMIENTOS.md) | Especificación normativa: alcance, 21 identificadores RF, reglas, datos, 10 RNF, interfaces, aceptación y trazabilidad |
| [Guía del proyecto](proyecto/GUIA_OVIAPP.md) | Contexto, perfiles, lectura del negocio, arquitectura y rutas de consulta del SRS |
| [Definición de producto F-10](fuentes/DEFINICION_PRODUCTO_2026-11-15.md) | Fuente de definición con corte 2026-11-15, conservada para trazabilidad; no es otra especificación de mantenimiento |
| [AgroTech Resumen.pdf](fuentes/AgroTech%20Resumen.pdf) | Fuente documental del levantamiento original |
| [Resumen Reunion.pdf](fuentes/Resumen%20Reunion.pdf) | Reunión de levantamiento del 10 de noviembre de 2026 |

Para conocer el proyecto, comienza por la guía. Para implementar o comprobar una función, utiliza su ficha RF y las reglas vinculadas del SRS. Los documentos fuente se conservan; la guía y el SRS son los dos documentos de trabajo vigentes.

## Estado documental y alcance

**Versión documental:** 1.0, 15 de noviembre de 2026. El SRS está completo para revisión y aprobación; no acredita software implementado, validación profesional, pruebas aprobadas o servicio en producción.

La versión de producto incluye cuentas y permisos, ranchos y afiliación, animales e inventario, partos y correcciones, sanidad, destete, nutrición, indicadores, finanzas, Excel, operación offline, mortalidad y otras bajas, ventas, transferencias y oferta comercial básica. RF-12 conserva su identificador, pero QR está fuera de esta versión. RF-21 y RNF-05 a RNF-10 mantienen su origen adicional respecto del levantamiento.

Los [30 escenarios de aceptación](requerimientos/REQUERIMIENTOS.md#aceptacion) permiten comprobar los requisitos. Las [condiciones G-01 a G-04](requerimientos/REQUERIMIENTOS.md#cierre) separan aprobación de producto/operación, validación profesional, privacidad y pruebas reales.

El 27 de noviembre de 2026 se conserva como hito académico ante profesores UAG, con una asociación de prueba y datos ficticios. No equivale a una fecha de lanzamiento comercial de toda la versión.

## Organización

```text
OviDocs/
├── README.md
├── .gitignore
├── proyecto/
│   └── GUIA_OVIAPP.md
├── requerimientos/
│   └── REQUERIMIENTOS.md
└── fuentes/
    ├── AgroTech Resumen.pdf
    ├── Resumen Reunion.pdf
    └── DEFINICION_PRODUCTO_2026-11-15.md
```

El SRS conserva requisitos y aceptación; la guía conserva contexto y arquitectura; las fuentes conservan el origen documental. No se mantienen cuestionarios paralelos como especificaciones vigentes. La estructura conceptual de módulos de API se consulta en la [guía](proyecto/GUIA_OVIAPP.md#estructura-conceptual-de-la-api).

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

El móvil captura offline y sincroniza; la PWA consulta solo información descargada. Las reglas de permiso, tiempo, reserva y conflicto están definidas en el [SRS](requerimientos/REQUERIMIENTOS.md#offline). Respaldo y recuperación están en los [RNF y operación](requerimientos/REQUERIMIENTOS.md#calidad).

Se conservan las elecciones de arquitectura. Versiones, región, instancia, alojamiento del portal y configuración concreta se registrarán al desplegar y se comprobarán contra los requisitos; no se afirman configuradas o financiadas.

## Mantenimiento y trazabilidad

- Actualizar reglas y criterios normativos en el SRS y revisar su resumen en la guía.
- Conservar RF-01 a RF-20 y RNF-01 a RNF-04, identificando los requisitos adicionales y las exclusiones.
- Referenciar documentos reales; F-02/F-06 son levantamiento y F-10 es la definición de producto integrada.
- Mantener separados definición, aprobación formal, implementación y evidencia de pruebas.
- Revisar enlaces, permisos, ejemplos numéricos y trazabilidad antes de aceptar una nueva versión documental.

Las fuentes originales permanecen en fuentes/. Los ejemplos son ficticios o anonimizados. AGENTS.md continúa siendo local y está excluido de Git junto con secretos y temporales.
