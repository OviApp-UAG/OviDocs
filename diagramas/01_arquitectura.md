# Arquitectura y despliegue de OviApp

Las vistas representan el [diseño del sistema](../proyecto/GUIA_OVIAPP.md) y la [configuración prevista de la demo](../requerimientos/ACEPTACION.md#operacion-doc008).

<a id="componentes"></a>

## Componentes

```mermaid
flowchart TB
    subgraph CLIENTES["Clientes HTTP"]
        WEB["OviWeb · portal institucional"]
        APP["OviMobile · captura y consulta"]
        LOCAL[("SQLite · cola y copias locales")]
        APP <--> LOCAL
    end
    subgraph SERVIDOR["OviAPI"]
        REST["API REST"]
        AUT["Autenticación y autorización"]
        DOM["Módulos de negocio"]
        REST --> AUT
        REST --> DOM
        DOM --> AUT
    end
    WEB <-->|HTTPS| REST
    APP <-->|HTTPS y sincronización| REST
    AUT --> DB[("PostgreSQL")]
    DOM --> DB
    DOM --> S3[("S3 · objetos privados")]
```

<a id="despliegue-demo"></a>

## Despliegue de la demo

```mermaid
flowchart TB
    J["Navegador del jurado"]
    M["Dispositivo móvil · Flutter y SQLite"]
    subgraph RENDER["Render · Static Site"]
        WEB["OviWeb · React y Vite"]
        PROXY["Ruta del portal /api/* · por comprobar"]
    end
    subgraph AWS["AWS · Oregon us-west-2"]
        HTTPS["Entrada HTTPS de OviAPI"]
        subgraph EC2["EC2 Linux · Docker Compose"]
            API["Contenedor OviAPI · DRF y Gunicorn"]
            PG[("Contenedor PostgreSQL · red privada")]
            VOL[("Volumen persistente")]
            API <--> PG
            PG --- VOL
        end
        S3[("S3 privado · si el recorrido usa evidencias")]
        HTTPS --> API
        API -.-> S3
    end
    J -->|QR o URL HTTPS| WEB
    J -->|Solicitudes del portal| PROXY
    PROXY -->|HTTPS| HTTPS
    M -->|HTTPS| HTTPS
```

OviWeb se alojará como [sitio estático de Render](https://render.com/docs/static-sites), con el build de Vite en `dist/`. Se utilizará la URL HTTPS publicada para el QR del jurado. Para flujos autenticados, [ADR-004](../arquitectura/CONTRATOS_API.md#contratos-api) mantiene `/api/` bajo el mismo origen del portal. Se evaluará un [rewrite de Render](https://render.com/docs/redirects-rewrites) hacia OviAPI antes de publicar y se probarán métodos HTTP, cabeceras, cookies, CSRF y respuestas de error. La URL definitiva, el certificado y destino de OviAPI, los recursos de AWS y las pruebas externas siguen pendientes.
