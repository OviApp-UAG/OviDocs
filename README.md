# OviDocs

Documentación de ingeniería de software de **OviApp**, proyecto académico de la UAG para gestionar información de ranchos ovinos. El material de origen también utiliza el nombre **AgroTech**.

OviApp busca reunir la información que hoy se registra en libretas, pizarrones y Excel: inventario de animales, nacimientos, genealogía, crecimiento, sanidad, alimentación y resultados del rancho.

## Por dónde empezar

La documentación se organiza por propósito; este README funciona como índice.

| Documento | Contenido |
| --- | --- |
| [Guía de OviApp](proyecto/GUIA_OVIAPP.md) | Referencia común del equipo: contexto, roles, reglas del rancho, alcance, arquitectura, fuentes, acuerdos y preguntas pendientes |
| [Requerimientos](requerimientos/REQUERIMIENTOS.md) | Especificación de requisitos funcionales y no funcionales, con criterios de aceptación y trazabilidad |
| [AgroTech Resumen.pdf](fuentes/AgroTech%20Resumen.pdf) | Fuente documental del levantamiento |
| [Resumen Reunion.pdf](fuentes/Resumen%20Reunion.pdf) | Resumen de la reunión de levantamiento del 10 de noviembre de 2026 |

Para incorporarte al proyecto, lee primero la guía y después los requisitos relacionados con tu trabajo. Los PDF se conservan como evidencia de origen; la guía y los requerimientos son los dos documentos de trabajo vigentes.

## Organización

```text
OviDocs/
├── README.md
├── .gitignore
├── .github/
│   └── CODEOWNERS
├── proyecto/
│   └── GUIA_OVIAPP.md
├── requerimientos/
│   └── REQUERIMIENTOS.md
└── fuentes/
    ├── AgroTech Resumen.pdf
    └── Resumen Reunion.pdf
```

`proyecto/` reúne el contexto y las decisiones; `requerimientos/`, la especificación verificable; `fuentes/`, los documentos originales. Integra las actualizaciones en los documentos vigentes antes de crear archivos nuevos.

## Estado y primera entrega

El proyecto se encuentra en análisis y preparación de un **prototipo académico con datos de prueba**, destinado a la asociación ganadera y profesores de la UAG.

Los flujos definidos para la demostración son:

- Registro completo de nacimientos.
- Fórmulas de dietas.
- Estados de las borregas.
- Indicadores productivos y económicos (KPIs) con fórmulas por concretar.

La lista final de funciones, los escenarios de aceptación y la aprobación formal del alcance continúan pendientes. Las funciones descritas en estos documentos son requisitos y diseños; no acreditan software implementado o probado.

## Repositorios del proyecto

| Repositorio | Responsabilidad | Tecnología indicada |
| --- | --- | --- |
| [OviDocs](https://github.com/OviApp-UAG/OviDocs) | Contexto, requisitos, modelos y decisiones del proyecto | Markdown y fuentes documentales |
| [OviAPI](https://github.com/OviApp-UAG/OviAPI) | Reglas de negocio, permisos y acceso compartido a los datos | Python + Django REST Framework |
| [OviWeb](https://github.com/OviApp-UAG/OviWeb) | Interfaz web de la asociación ganadera | React + TypeScript + Vite |
| [OviMobile](https://github.com/OviApp-UAG/OviMobile) | Captura y consulta desde el dispositivo del productor o encargado | Flutter + Dart; SQLite local |

## Arquitectura prevista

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

El diseño está definido en la [guía del proyecto](proyecto/GUIA_OVIAPP.md): una única API y PostgreSQL comparten una EC2 Linux en contenedores separados, gestionados con Docker Compose. PostgreSQL no se expone públicamente y utiliza un volumen persistente; Amazon S3 conserva fotos y evidencias. Siguen pendientes el alojamiento del portal, las versiones, la configuración HTTPS/TLS, el dimensionamiento, los respaldos y los costos. El diagrama describe el diseño previsto.

## Cómo mantener la documentación

1. Actualiza el contexto, las reglas, los acuerdos y las dudas en la guía.
2. Actualiza el comportamiento verificable y los criterios de aceptación en requerimientos.
3. Conserva los identificadores de requisitos y sus referencias a las fuentes.
4. Distingue una propuesta de una definición del usuario, una validación y una aprobación formal.
5. Revisa coherencia, enlaces y trazabilidad antes de proponer el cambio mediante un pull request.

Mantén las fuentes originales y utiliza datos ficticios o anonimizados en ejemplos. Integra las notas en los documentos existentes para evitar versiones paralelas de la misma información.

Los archivos `AGENTS.md` se mantienen solo en cada equipo y se excluyen de Git mediante `.gitignore`, junto con variables de entorno y archivos temporales.
