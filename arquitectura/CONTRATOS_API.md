# Contratos API de OviApp — DOC-002

Secciones 1.5 y 1.6 del SRS 1.0. Los estados y versiones de los ADR se conservan en sus definiciones.

**Organización documental:** 17 de noviembre de 2026. La separación por tema no cambia reglas, alcance ni estados de aprobación.

Los cinco documentos temáticos forman un único SRS. Se conservan los números de sección y los identificadores para mantener la trazabilidad; las referencias numéricas se localizan en el [mapa del SRS](../requerimientos/REQUERIMIENTOS.md#mapa-del-srs). Cada definición se mantiene en el documento que le corresponde.

<a id="contratos-api"></a>

## 1.5 DOC-002 — Contratos API comunes

Esta sección concentra las decisiones de contrato compartidas por OviAPI, OviMobile y OviWeb. Complementa los requisitos existentes sin renumerarlos ni modificar sus reglas de negocio. El diseño aprobado deberá reflejarse en la documentación OpenAPI y comprobarse en backend y clientes al implementarlo.

### ADR-001 — Formato estándar de respuestas

**Estado:** v1.0 aprobado; ajuste v1.1 adoptado por delegación de diseño al cerrar ADR-002. **Fecha:** 17 de noviembre de 2026. **Implementación y pruebas:** no acreditadas por este registro. El único ajuste de v1.1 es hacer obligatorio `error.details` como lista; el resto de ADR-001 se conserva.

**Decisión y justificación.** Se adopta un envoltorio JSON condicional para que Flutter y React interpreten de forma consistente resultados y trazabilidad. Se evaluaron respuestas directas, envoltorio uniforme y un modelo híbrido con errores separados. Se elige el envoltorio con normalización centralizada en Django REST Framework; requiere adaptar las respuestas y el esquema OpenAPI, pero evita repetir el contrato en cada endpoint. Se conservan la semántica y los códigos HTTP.

| Elemento | Éxito con cuerpo JSON normalizado | Error JSON normalizado |
|---|---|---|
| `success` | Obligatorio, `true` | Obligatorio, `false` |
| `data` | Obligatorio; admite cualquier valor JSON, incluido `null` | Ausente |
| `error` | Ausente | Objeto obligatorio |
| `error.code` | No aplica | Cadena obligatoria; identificación estable para los clientes |
| `error.message` | No aplica | Cadena obligatoria; explicación comprensible |
| `error.details` | No aplica | Lista obligatoria; `[]` si no hay incidencias adicionales, según ADR-002 |
| `meta.request_id` | Obligatorio | Obligatorio |

**Reglas aprobadas.**

- El envoltorio se aplica a las respuestas JSON generadas por la API dentro del alcance normalizado, con excepciones documentadas. No se devolverá `200 OK` con `success: false` para ocultar un error HTTP.
- `success` indica un resultado HTTP exitoso; no acredita por sí mismo la finalización del proceso de negocio. Un `202 Accepted` puede indicar procesamiento pendiente, cuyo estado pertenece a `data`.
- Una lista vacía puede responder `200 OK` con `data: []`. Un `200 OK` con `data: null` tiene cuerpo y se distingue de `204 No Content`, que no contiene JSON.
- `meta.request_id` y el encabezado `X-Request-ID` deberán coincidir exactamente en toda respuesta JSON normalizada. En respuestas sin cuerpo emitidas por la API, la trazabilidad se expondrá mediante el encabezado.
- El servidor generará un identificador confiable por solicitud. Un identificador proporcionado por el cliente requiere validación y se tratará como correlación separada. No se fija aún una versión de UUID.
- `request_id` identifica una solicitud HTTP, no una operación de negocio ni una clave de idempotencia. Los reintentos y acuses conservan las obligaciones de la sección 4; su contrato de entrega se define en ADR-005.
- La normalización se centralizará en DRF, contemplando respuestas exitosas, errores y paginación. No deberá envolver dos veces respuestas ya normalizadas. OpenAPI describirá la respuesta pública final.
- Los clientes deberán distinguir errores normalizados, errores de transporte y respuestas ajenas al contrato; no decidirán por comparación del texto de `error.message`.

**Excepciones y límites.** Respuestas sin cuerpo, descargas/archivos binarios y streaming no reciben el envoltorio JSON. Los errores de proxies o infraestructura y los fallos de red pueden quedar fuera del contrato. Los clientes deberán tolerar cuerpos ausentes, HTML o JSON no reconocido sin asumir una respuesta normalizada válida.

**Ejemplo ficticio de éxito (`200 OK`).** El encabezado será `X-Request-ID: req-ejemplo-001`; el identificador es ilustrativo y no fija su formato definitivo.

```json
{
  "success": true,
  "data": null,
  "meta": {
    "request_id": "req-ejemplo-001"
  }
}
```

**Criterios de comprobación pendientes de ejecución.** Backend y clientes deberán verificar: exclusión mutua de `data` y `error`; presencia de los campos obligatorios; coincidencia de identificadores entre JSON y encabezado; lista vacía y `data: null`; creación `201`, aceptación `202` y ausencia de cuerpo en `204`; errores HTTP de validación, autenticación, permisos, recurso inexistente, conflicto y error interno; ausencia de doble envoltorio; y manejo de red, respuestas no JSON, archivos y streaming. La distinción entre `401` y `403` sigue las reglas de ADR-002; el mecanismo de autenticación se define en ADR-004. Estos criterios no agregan escenarios numerados a A-01–A-30 ni acreditan pruebas realizadas.

### ADR-002 — Estructura estándar de errores

**Estado:** definido para implementación por delegación de decisiones de diseño. **Fecha:** 17 de noviembre de 2026. **Versión:** 1.0. Se consolidan las elecciones provisionales anteriores y se resuelven las reglas restantes de esta decisión. No acredita implementación, pruebas ni aprobación integral del SRS. Actualiza únicamente la opcionalidad de `error.details` de ADR-001 v1.0 mediante su ajuste v1.1.

**Criterio de diseño.** Una estructura común, un catálogo inicial pequeño y manejo centralizado. El equipo debe aprender a distinguir datos inválidos, falta de permisos y conflictos, sin construir un sistema distinto de errores para cada pantalla. Se elige B — lista estructurada frente al diccionario por campo y los detalles libres: permite varias incidencias por campo y errores generales con el mismo modelo.

**Contrato definitivo de esta decisión.**

- Todo error JSON normalizado contiene `success: false`, `error` y `meta.request_id`; no contiene `data`. Conserva su estado HTTP y el encabezado `X-Request-ID` coincidente.
- `error` contiene `code`, `message` y `details`. Los dos primeros son cadenas no vacías; `details` siempre es una lista, con `[]` cuando no hay incidencias adicionales. No se repite el mensaje principal solo para llenar la lista.
- Cada incidencia contiene exactamente la base `field`, `code` y `message`. `field` es una ruta de campo o `null` si el problema es general; los otros dos son cadenas no vacías. Para esta versión no se agregan objetos libres, `params` ni variantes de estructura por tipo de error.
- Las rutas usan puntos para propiedades y corchetes para índices desde cero: `address.municipality`, `offspring[0].birth_weight`. Identifican la solicitud enviada, no la identidad permanente de un animal. Los nombres públicos de campos no contienen puntos ni corchetes literales, evitando necesitar reglas de escape. Los ejemplos no fijan nombres definitivos de endpoints.
- Un error de todo un objeto o lista utiliza su ruta, por ejemplo `offspring` o `offspring[0]`. Un error de toda la solicitud utiliza `null`. Las claves internas de DRF para errores generales se convierten a estas rutas; no se publican como campos ficticios. Se permiten varias incidencias con la misma ruta; el cliente no depende del orden de la lista.
- Los códigos están en inglés, en mayúsculas y con guiones bajos. `error.code` identifica el problema principal; `details[].code` identifica una incidencia reutilizable. No se cambia el significado de un código existente. Los mensajes públicos están en español en esta versión; otros idiomas requieren una decisión posterior.
- El cliente decide mediante estado HTTP y códigos, nunca comparando mensajes. Ante códigos desconocidos muestra un mensaje general, conserva `request_id` cuando esté disponible y no falla ni reintenta automáticamente por ese solo motivo. Las respuestas fuera del contrato se manejan por separado, según ADR-001.

**Catálogo inicial de códigos principales.** Se agrega un código solo cuando el cliente deba reaccionar de forma distinta o exista una regla de negocio identificable; el endpoint debe documentarlo. No se crea un código nuevo por cada frase.

| HTTP | Código principal | Cuándo usarlo y qué hacer |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Faltan datos o incumplen reglas del formulario; mostrar incidencias y corregir |
| 400 | `INVALID_REQUEST` | El cuerpo no puede interpretarse, por ejemplo JSON mal formado; revisar la solicitud |
| 401 | `AUTHENTICATION_REQUIRED` | Faltan credenciales válidas; solicitar acceso sin borrar capturas pendientes |
| 403 | `PERMISSION_DENIED` | Usuario autenticado sin permiso para esa acción sobre un recurso visible; informar la restricción |
| 404 | `NOT_FOUND` | Recurso inexistente o fuera del ámbito consultable; mostrar el mismo mensaje genérico |
| 405 | `METHOD_NOT_ALLOWED` | El endpoint no admite el método HTTP utilizado; corregir el cliente |
| 409 | `ANIMAL_FOLIO_CONFLICT` | El folio normalizado ya está ocupado en el rancho; elegir otro, sin revelar la ficha ajena |
| 409 | `VERSION_CONFLICT` | La versión enviada ya no es vigente; conservar la captura y revisar antes de reenviar |
| 409 | `STATE_CONFLICT` | El estado actual impide la operación; revisar el estado, sin repetirla automáticamente |
| 409 | `IDEMPOTENCY_CONFLICT` | Se reutilizó una identidad de operación con contenido diferente; conservar el primer resultado y revisar, según ADR-005 |
| 413 | `PAYLOAD_TOO_LARGE` | La carga excede el límite documentado; reducirla |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | El formato de contenido no está admitido; usar el documentado |
| 429 | `RATE_LIMITED` | Se excede el límite de solicitudes; respetar `Retry-After` cuando se incluya |
| 500 | `INTERNAL_ERROR` | Fallo inesperado; mensaje seguro y `request_id` para diagnóstico |
| 503 | `SERVICE_UNAVAILABLE` | Indisponibilidad temporal controlada por la API; conservar pendientes y avisar |

Los fallos de validación usan 400, sin introducir 422 en esta versión. Un conflicto con el estado guardado usa 409; un formato o valor inválido usa 400. La validación de folio y su protección frente a dos altas simultáneas deben producir el mismo conflicto conocido; no se convierte cualquier error de base de datos en duplicado.

El contrato objetivo distingue 401 de 403. Al implementar autenticación, se elegirá una configuración compatible con 401 y su encabezado `WWW-Authenticate`; no se cambiarán estados sin comprender el autenticador. El mecanismo de sesión y tokens se define en ADR-004. Se conservan encabezados HTTP aplicables como `Allow` en 405 y `Retry-After` cuando corresponda. Los errores externos de infraestructura pueden no usar este catálogo ni el envoltorio.

**Catálogo inicial por incidencia.**

| Código | Significado |
|---|---|
| `REQUIRED` | Dato obligatorio ausente o vacío cuando no se admite |
| `INVALID_FORMAT` | Tipo o formato incorrecto |
| `OUT_OF_RANGE` | Valor o longitud fuera de los límites documentados |
| `INVALID_VALUE` | Valor no permitido o combinación de datos inválida |
| `ALREADY_EXISTS` | Valor que debe ser único ya ocupado en el ámbito permitido |

Si una validación de DRF no tiene una equivalencia más precisa se usa `INVALID_VALUE`, con mensaje público seguro en español. No se expone una excepción interna como texto de formulario.

**Permisos y privacidad.** Las búsquedas se limitan al ámbito autorizado antes de revelar la ficha. Un identificador de otro rancho y uno inexistente producen 404 con `NOT_FOUND`, el mismo mensaje y `details: []`. Un usuario que puede ver la ficha pero no editarla recibe 403. Mensajes y detalles no incluyen datos de otros ranchos, consultas SQL, rutas internas, credenciales ni trazas de errores. Un 500 devuelve un mensaje general; el diagnóstico técnico se conserva en registros del servidor asociado al `request_id`.

**Conflictos y sincronización.** Ante 409 se conserva el borrador o captura pendiente. Si el acceso sigue vigente se consulta la versión actual y se pide revisar antes de reenviar; no se sobrescribe automáticamente. Si el acceso fue retirado, rigen la recepción restringida y protección de datos de la sección 4, sin descargar la ficha. Esta decisión no crea un algoritmo nuevo de sincronización: mantiene los acuses durables, la idempotencia y la revisión de duplicados del SRS. Un `request_id` no acredita que una operación se haya guardado. Un timeout, 500 o 503 no autoriza a repetir una escritura a ciegas; se aplica la política de acuses y reintentos de la sección 4. No se agregan versiones ni copias del registro a `details` en esta versión.

**Ejemplo ficticio: folio ocupado, HTTP 409.** El encabezado es `X-Request-ID: req-ejemplo-002`; el formato del identificador sigue siendo ilustrativo.

```json
{
  "success": false,
  "error": {
    "code": "ANIMAL_FOLIO_CONFLICT",
    "message": "El folio ya está registrado en este rancho.",
    "details": [
      {
        "field": "folio",
        "code": "ALREADY_EXISTS",
        "message": "Elige otro folio."
      }
    ]
  },
  "meta": {
    "request_id": "req-ejemplo-002"
  }
}
```

**Aplicación gradual para el equipo.**

1. Backend y clientes leen juntos el ejemplo: HTTP indica la categoría, `code` permite decidir, `message` explica, `details` señala datos y `request_id` ayuda a investigar.
2. Backend implementa una transformación central de errores de DRF. Las vistas declaran errores conocidos; no copian el envoltorio ni capturan todas las excepciones como si fueran validaciones.
3. Cada cliente usa un lector común del contrato y una presentación común de errores; los formularios solo asocian las rutas conocidas a sus controles. Una ruta que no se reconoce se muestra en el resumen de errores, sin perder el mensaje.
4. QA comprueba primero formulario inválido, acceso denegado, recurso fuera de ámbito y conflicto de folio; después validaciones anidadas y conflictos de versión. Cada cambio se revisa contra el contrato y el ejemplo antes de integrarlo.

**Criterios de aceptación del contrato, pendientes de ejecución.** Se comprueban las propiedades obligatorias; `details: []`; error general con `field: null`; dos incidencias en el mismo campo; rutas de objeto, lista y elemento; códigos desconocidos y rutas no reconocidas; mensajes en español; estados del catálogo y encabezados aplicables; igualdad de identificadores; aislamiento de ranchos; error interno sin información sensible; y conservación de capturas ante conflictos o fallos de red. Son verificaciones de diseño complementarias a A-01–A-30; no se afirma que hayan sido ejecutadas.

**Límites del cierre.** ADR-002 queda definido. La paginación se define en ADR-003. La autenticación y los permisos se definen en ADR-004; los acuses, idempotencia y entrega de capturas se definen en ADR-005. Se conserva el stack y la arquitectura del SRS.

**Referencias técnicas consultadas el 17 de noviembre de 2026.** [Excepciones de DRF](https://www.django-rest-framework.org/api-guide/exceptions/) y [autenticación de DRF](https://www.django-rest-framework.org/api-guide/authentication/) explican la integración y sus particularidades. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) respalda la semántica HTTP, incluido 409 y el uso de 404 para ocultar existencia. El catálogo y las reglas de presentación anteriores son decisiones de OviApp, no un catálogo impuesto por esas fuentes.

### ADR-003 — Paginación, filtros y ordenamiento

**Estado:** definido para implementación por delegación de decisiones de diseño. **Fecha:** 17 de noviembre de 2026. **Versión:** 1.0. No acredita implementación ni pruebas ejecutadas. Aplica a listados de consulta; complementa RF-03, RF-05, RF-16 y RNF-05 sin reducir sus filtros ni reglas de acceso.

**Problema y decisión.** Una lista de cientos de animales no debe descargarse completa al abrir una pantalla. Se eligen páginas numeradas porque permiten entender y comprobar con facilidad qué registros se solicitan. Se descartan para esta primera versión los cursores en las listas de pantalla y los lenguajes de filtros libres. Esta elección no define el mecanismo de sincronización ni de exportación completa.

**Parámetros comunes de consulta.**

| Parámetro | Regla | Ejemplo |
|---|---|---|
| `page` | Entero positivo, desde 1; predeterminado 1 | `page=2` |
| `page_size` | Entero de 1 a 100; predeterminado 25 | `page_size=25` |
| `ordering` | Un campo permitido; prefijo `-` para descendente | `ordering=folio` o `ordering=-folio` |
| Filtros del recurso | Parámetros explícitos documentados por endpoint; condiciones combinadas con AND | `folio=OV-001` |

No se aceptan tamaños superiores a 100 ni el valor especial `all` para página. Números vacíos, decimales, negativos, cero o texto son inválidos. Un parámetro desconocido, repetido o con valor inválido produce 400 con `VALIDATION_ERROR`; una incidencia identifica el nombre del parámetro en `field` y utiliza `INVALID_FORMAT`, `OUT_OF_RANGE` o `INVALID_VALUE`, según corresponda. No se ignoran errores de escritura de parámetros ni se sustituyen valores inválidos por predeterminados. El cliente omite un filtro para desactivarlo; no envía una cadena vacía. Los parámetros que cada endpoint admita deben estar enumerados en OpenAPI.

**Respuesta común.** `data` es la lista de registros de la página; no se anidan `results`, `count` u otro envoltorio dentro de `data`. `meta` conserva `request_id` y agrega `pagination`:

| Campo de `meta.pagination` | Tipo y significado |
|---|---|
| `page` | Entero: página solicitada |
| `page_size` | Entero: tamaño solicitado o predeterminado; puede haber menos registros en la última página |
| `total_items` | Entero: registros que cumplen los permisos y filtros, antes de paginar |
| `total_pages` | Entero: máximo entre 1 y el redondeo hacia arriba de `total_items / page_size` |
| `has_next` | Booleano: `page < total_pages` |
| `has_previous` | Booleano: `page > 1` |

Una consulta sin resultados responde 200 con `data: []`, página 1, `total_items: 0`, `total_pages: 1` y ambos indicadores en `false`. Una página positiva superior a `total_pages` responde 404 con `NOT_FOUND` y `details: []`; no devuelve silenciosamente otra página. El cliente distingue este caso porque sabe que solicitó un listado y puede ofrecer volver a la primera página. Si el rancho solicitado está fuera de ámbito, se aplica antes la regla de privacidad de ADR-002.

**Filtros del inventario de animales.** Se conservan las dimensiones de RF-16: `sexo`, `raza_codigo`, `etapa`, `condicion`, `corral_id` y `estado_registro`; se agrega `folio` para localizar un folio exacto normalizado según las reglas existentes de identificación. No se usa un parámetro ambiguo `estado` que mezcle etapa, reproducción, sanidad y calidad del registro. Los valores permitidos se corresponden con los catálogos y estados del SRS; cada endpoint enumera su representación pública antes de implementarse. Los filtros por identificador se restringen al ámbito autorizado. Un valor bien formado sin coincidencias devuelve una lista vacía, sin revelar si existe en otro rancho.

Los filtros de sexo, raza, etapa, condición, corral y calidad son de igualdad; cada parámetro admite un valor en esta versión. No hay operadores libres, consultas SQL enviadas por el cliente, expresiones regulares ni filtros arbitrarios por cualquier propiedad del modelo. Si se requiere una fecha de corte, se aplica la semántica de fecha efectiva de RF-16 y se documenta como parámetro explícito de ese endpoint, no como consecuencia automática de paginar. Los reportes conservan sus propias reglas de periodo y cálculo.

**Orden estable.** Todo endpoint paginado declara un orden predeterminado y una lista corta de campos permitidos. Para la lista de animales se permite `folio` y `fecha_ingreso`, con sus variantes descendentes; el predeterminado es `folio` ascendente. El servidor agrega el identificador interno permanente en orden ascendente como desempate. El cliente no necesita enviarlo. El folio se ordena por su valor normalizado; no se promete un orden numérico natural de texto, por lo que se recomienda una presentación consistente como `OV-001`, `OV-002`. Los campos opcionales admitidos para ordenar colocan valores nulos al final en ambos sentidos.

Primero se limita la consulta por usuario y rancho autorizado; después se aplican filtros, conteo, orden y página. Un filtro nunca concede acceso a otro rancho. Se evita duplicar animales por uniones con eventos: cada identidad cuenta una sola vez en el listado y su total. No se permite ordenar por campos privados o relaciones no documentadas. El orden estable resuelve empates, pero no congela los datos entre solicitudes: si se insertan o modifican registros pueden cambiar las páginas. Para actualizar se vuelve a consultar; no se utiliza este listado para demostrar una descarga completa o sincronización sin pérdidas.

**Ejemplo ficticio de consulta.** La ruta ilustra el contrato de listado, no acredita un endpoint implementado:

```text
GET /api/v1/ranches/rancho-ejemplo/animals/?page=1&page_size=2&ordering=folio
```

HTTP 200 y encabezado `X-Request-ID: req-ejemplo-003`:

```json
{
  "success": true,
  "data": [
    {"id": "animal-ejemplo-1", "folio": "OV-001"},
    {"id": "animal-ejemplo-2", "folio": "OV-002"}
  ],
  "meta": {
    "request_id": "req-ejemplo-003",
    "pagination": {
      "page": 1,
      "page_size": 2,
      "total_items": 3,
      "total_pages": 2,
      "has_next": true,
      "has_previous": false
    }
  }
}
```

Al solicitar página 2 con los mismos parámetros, el conjunto ficticio sin cambios devuelve un registro, mantiene `page_size: 2`, y sus indicadores son `has_next: false`, `has_previous: true`. Los ejemplos muestran solo dos propiedades de cada animal; no sustituyen su ficha ni su esquema de datos.

**Comportamiento de los clientes.** La primera pantalla solicita página 1. Siguiente y Anterior modifican solo `page`, conservando tamaño, filtros y orden. Cambiar de rancho, filtro, tamaño u orden reinicia en página 1. La interfaz distingue Cargando, Sin resultados y Error, y muestra el total filtrado, no la longitud de la página como si fuera todo el inventario. Si una respuesta anterior llega después de cambiar la consulta se descarta, para no mostrar animales de un filtro o rancho previo. No se concatenan automáticamente páginas como una descarga completa. La consulta offline de datos descargados informa su cobertura y fecha; no presenta totales parciales como totales actuales del servidor.

**Aplicación gradual para el equipo.**

1. Con tres animales ficticios y tamaño 2, dibujar las dos páginas y calcular los metadatos del ejemplo. Esto enseña la diferencia entre registros de pantalla y total.
2. Backend usa `PageNumberPagination` de DRF como base y adapta una sola vez el resultado a `data` y `meta.pagination`. La validación estricta, el límite 100 y el rechazo de parámetros desconocidos se implementan explícitamente: no se asume que todos los valores predeterminados de DRF coinciden con este contrato.
3. Se incorporan primero permisos por rancho y paginación, después un filtro de folio y el orden permitido. Los demás filtros de RF-16 se agregan con la misma regla; la secuencia de aprendizaje no los excluye de la versión comprometida.
4. Web y móvil leen el mismo contrato y conectan controles Siguiente/Anterior. El equipo comprueba junto el comportamiento de una lista vacía, un filtro y una página inválida antes de extenderlo a otros recursos.

**Criterios de aceptación, pendientes de ejecución.** Comprobar predeterminados 1/25; tamaños 1 y 100; rechazo de 101, cero, decimales, texto, vacío, duplicados y parámetros desconocidos; lista vacía; última página incompleta; página fuera de rango; conservación de filtros al navegar; reinicio al cambiar consulta; filtros combinados; orden ascendente/descendente y desempate; conteo sin duplicados; total y datos limitados al ámbito permitido; respuestas tardías; y rendimiento de RNF-05 bajo su carga definida. Estas comprobaciones complementan A-01–A-30 sin renumerarlos ni afirmar resultados reales.

**Excepciones y límites.** Los listados operativos potencialmente grandes usan este contrato. Un catálogo pequeño y acotado puede devolverse completo solo si el endpoint lo documenta expresamente; no se desactiva paginación mediante una petición arbitraria del cliente. Exportación XLSX, descarga offline y sincronización conservan sus requisitos y contratos propios. No se promete una instantánea consistente entre páginas ni rendimiento medido por haber elegido tamaño 25.

**Justificación y referencias técnicas consultadas el 17 de noviembre de 2026.** Se eligieron páginas numeradas y límites explícitos para facilitar aprendizaje y revisión. DRF ofrece [paginación por número de página](https://www.django-rest-framework.org/api-guide/pagination/) y [ordenamiento con campos permitidos](https://www.django-rest-framework.org/api-guide/filtering/). El envoltorio, los nombres de metadatos, los límites y la validación estricta anteriores son decisiones de OviApp, no el resultado predeterminado completo de esas herramientas.

### ADR-004 — Autenticación y permisos por ámbito

Vistas relacionadas: [secuencia de inicio de sesión](../diagramas/06_secuencias.md#secuencia-sesion) y [despliegue de la demo](../diagramas/01_arquitectura.md#despliegue-demo).

**Estado:** definido para implementación por delegación de decisiones de diseño. **Fecha:** 17 de noviembre de 2026. **Versión:** 1.0. Desarrolla RF-01, RF-04 y RNF-02; conserva íntegramente las reglas de las secciones 2 y 4. No acredita software, pruebas, proveedores contratados ni autorización de producción.

**Alcance del prototipo.** OTP/SMS de verificación y TOTP/MFA quedan documentados pero pendientes de implementación después del prototipo, según el límite de 1.1. Las rutas y reglas de MFA descritas abajo son diseño de la versión real, no trabajo exigido para la demostración. Se mantienen login por contraseña y permisos por ámbito con cuentas ficticias; no se simula verificación de personas reales. No se contrata un proveedor de SMS ni se instala django-otp como requisito del prototipo por este documento.

**Tres conceptos para el equipo.** Autenticación responde quién eres; vínculo indica en qué rancho o asociación participas; autorización decide qué puedes hacer allí. Iniciar sesión no concede acceso a todos los ranchos. El mismo usuario puede ser dueño en uno y trabajador en otro sin tener dos cuentas.

**Elección técnica.** Se utiliza el sistema de usuarios y contraseñas de Django, DRF y `djangorestframework-simplejwt` para acceso JWT y renovación. JWT es una credencial firmada, no una base de datos de permisos ni un contenedor cifrado de información privada. Para el segundo factor se utiliza TOTP con `django-otp`, compatible con aplicaciones autenticadoras. No se programan algoritmos propios de contraseñas, firmas o códigos temporales. Las versiones compatibles se fijan y comprueban al implementar, no se presuponen instaladas.

Se elige esta base porque móvil y web consumen la misma API y el SRS ya exige acceso corto y renovación. Un token permanente compartido entre dispositivos no cumple esos requisitos. Se evita agregar un proveedor externo de identidad o un servidor de autorización separado a esta primera versión.

**Identidad y credenciales.** Se mantiene el acceso con teléfono normalizado o correo y contraseña, sin usar el teléfono como clave primaria. Se define un usuario de Django con identidad interna estable desde el inicio del proyecto; los perfiles de negocio pertenecen a sus vínculos, no a un único campo global de rol. El registro no permite enviar privilegios de administrador, perfil profesional aprobado ni permisos arbitrarios. Las contraseñas pasan por las funciones y validadores de Django, con las longitudes y protecciones de 2.5; no se almacenan ni comparan en texto plano. El bloqueo de contraseñas comprometidas requiere una comprobación específica: no se atribuye esa capacidad automáticamente al validador de contraseñas comunes.

**Sesión por dispositivo.**

| Elemento | Decisión |
|---|---|
| Acceso | JWT de máximo 15 minutos, enviado en `Authorization: Bearer <access_token>` |
| Renovación | Credencial rotatoria, ligada a una sesión de dispositivo; límite absoluto de 30 días desde el inicio de esa sesión |
| Registro central | Usuario, identificador de sesión, tipo de cliente, inicio, vencimiento absoluto, estado de revocación, actividad web y última autenticación reforzada |
| Datos del JWT | Identidad de usuario y sesión, identificador del token y tiempos necesarios; sin datos privados, contraseñas o permisos duraderos |
| Cierre | Revoca la sesión del dispositivo; cerrar todas revoca todas las sesiones de la cuenta |

Cada solicitud protegida comprueba firma, vencimiento, cuenta activa, sesión central no revocada y permisos vigentes. La API no se limita a confiar en un rol dentro del JWT. Esto permite aplicar retiros de acceso y suspensión en línea sin esperar 15 minutos. No se usa el modo de usuario puramente sin estado de la biblioteca para evitar esas comprobaciones.

La renovación rota el token y vuelve a comprobar cuenta y sesión. Se habilitan rotación y lista de revocación de Simple JWT, más un control transaccional de sesión que acepta una sola vez el identificador de renovación vigente. Se conserva la asociación de renovaciones consumidas a su sesión hasta su vencimiento: si se presenta de nuevo una de ellas se revoca esa sesión completa y se solicita iniciar sesión. No basta con habilitar una lista negra para afirmar detección de reutilización de toda la sesión. La nueva renovación nunca extiende la fecha absoluta de 30 días; los valores predeterminados de la biblioteca deben adaptarse a este contrato.

Cada cliente coordina una sola renovación a la vez; las solicitudes concurrentes esperan su resultado. En web la coordinación también abarca pestañas. Si se pierde la respuesta de renovación no se repite a ciegas la credencial ya consumida: se solicita acceso nuevamente conservando capturas. La identidad de dispositivo sirve para administrar sesiones, no prueba por sí sola la posesión de un equipo confiable.

**Almacenamiento en clientes y protección de solicitudes.**

- Móvil: acceso en memoria y renovación en almacenamiento seguro del sistema operativo, mediante una biblioteca mantenida de Flutter. No se guardan contraseñas ni credenciales en SQLite, archivos públicos o registros. Los datos y claves de la cola offline conservan sus reglas independientes de protección.
- Web: acceso en memoria; renovación exclusivamente en cookie `HttpOnly`, `Secure`, `SameSite=Lax`, sin atributo `Domain` y limitada a la ruta de autenticación. No se guarda en `localStorage`, `sessionStorage` ni caché de la PWA. La cookie no entrega datos privados ni reemplaza la autorización de la API.
- Para simplificar cookies y despliegue, el portal expone la API bajo el mismo origen HTTPS mediante `/api/`. Esto fija una condición de integración, no un proveedor de alojamiento ni infraestructura ya desplegada. En desarrollo se utiliza el proxy de Vite; cualquier acceso entre orígenes adicional requiere una lista explícita, sin comodines con credenciales.
- Login web, renovación, cierre y demás acciones autenticadas mediante cookies verifican origen y protección CSRF de Django. Login web también se protege antes de autenticar; no se asume que DRF cubre automáticamente ese caso. No se acepta la cookie de renovación como credencial de acceso a datos. Si una solicitud trae cookies de autenticación, un parámetro que diga ser móvil no elimina la obligación CSRF.
- Las respuestas que contienen credenciales o datos de autenticación llevan `Cache-Control: no-store`; el service worker no las guarda. Tokens, contraseñas, códigos y secretos MFA no se incluyen en URL, mensajes de error, analítica o bitácoras.

**Flujo común de acceso.** Las rutas siguientes son contratos previstos, no endpoints ya implementados. Todas las respuestas JSON usan ADR-001/ADR-002.

| Operación | Solicitud y resultado |
|---|---|
| `POST /api/v1/auth/login/` | `identifier`, `password` y datos descriptivos del dispositivo. Tras validación completa devuelve 200 con acceso, `expires_in: 900`, `session_id` y usuario mínimo. En móvil devuelve además renovación; en web la entrega por cookie y la omite del JSON |
| Segundo factor pendiente | Login devuelve 202 con `data.status: MFA_REQUIRED`, `challenge_id` y vencimiento; todavía no crea una sesión de negocio ni entrega tokens de acceso o renovación |
| `POST /api/v1/auth/mfa/verify/` | Desafío y código TOTP válido; completa el acceso y devuelve el resultado 200 descrito arriba |
| `POST /api/v1/auth/refresh/` | Renovación móvil en cuerpo o web por cookie protegida con CSRF; devuelve acceso nuevo y rota la renovación por el mismo canal |
| `POST /api/v1/auth/logout/` | Revoca la sesión identificada por acceso válido o renovación validada; responde 204 y limpia cookie web |
| `POST /api/v1/auth/logout-all/` | Con sesión y autenticación reciente, revoca todas las sesiones de la cuenta; responde 204 |
| `GET /api/v1/auth/me/` | Identidad mínima y ámbitos actualmente disponibles; no descarga expedientes privados ni devuelve secretos |
| `POST /api/v1/auth/reauthenticate/` | Revalida contraseña y segundo factor cuando corresponda; registra autenticación reciente para operaciones sensibles, sin ampliar la vigencia absoluta de la sesión |

El canal web/móvil determina la presentación de credenciales, nunca sus privilegios; se aplican las mismas verificaciones. Los datos públicos del usuario y los ámbitos se limitan a lo necesario. Si una cuenta que requiere MFA aún no lo configuró, se permite únicamente el flujo restringido de enrolamiento, con desafío temporal; no acceso a negocio. El primer enrolamiento exige comprobar un canal de identidad previamente verificado y se confirma con un código TOTP correcto antes de activarse. Reemplazar o desactivar un factor ya existente exige el factor anterior o el procedimiento de recuperación; conocer solo la contraseña no basta. El desafío es de un uso y máximo 10 minutos, con límites de intentos de 2.5. La vigencia propia de un código TOTP la gestiona la biblioteca; no se interpreta que un TOTP sea válido durante los 10 minutos del desafío.

**MFA, recuperación y bloqueos.** Se mantienen los casos obligatorios de 2.5, incluyendo cambios de teléfono/correo, dueños, credenciales y transferencias. El servidor exige el segundo factor y una autenticación de no más de 5 minutos para la acción sensible; renovar un token no cuenta como reautenticación. Se ofrecen códigos de recuperación de un uso, almacenados mediante hash y mostrados solo al generarlos. El secreto TOTP necesita cifrado en reposo con una clave de operación separada de la base de datos; no se guarda como hash porque debe verificarse mediante el algoritmo de la biblioteca.

Verificación de teléfono por SMS y recuperación por correo usan proveedores separados de la lógica de permisos. Se conservan un uso, 10 minutos, máximo 5 intentos y límites de envío de 2.5. Las solicitudes de recuperación responden con el mismo 202 y mensaje público exista o no la cuenta, sin exponer si se envió un código. Los proveedores, claves, presupuesto y comprobaciones de entrega se eligen al preparar operación; no se simula verificación real para conceder privilegios. Una recuperación completada revoca sesiones anteriores y sigue el procedimiento de identidad de 2.5.

En web se bloquea la sesión tras 30 minutos sin actividad del usuario; renovación automática y tareas de fondo no reinician ese contador. El servidor lo hace cumplir y requiere reautenticación para desbloquear; mientras tanto conserva formularios protegidos. El bloqueo permite únicamente reautenticación, cierre y recuperación, no consultas de negocio; un temporizador de la interfaz por sí solo no es suficiente. En móvil se conserva el bloqueo local de 5 minutos y autorización offline de hasta 7 días. La vigencia del JWT no es autorización offline: no se crea un token de negocio de 7 días ni se amplía la semana al abrir o renovar la aplicación. El contrato de autorización y entrega offline se desarrolla en ADR-005, manteniendo los controles de 4.3.

**Permisos simples y centralizados.** Se utiliza RBAC por vínculo y concesiones individuales de las secciones 2.2–2.3, con denegación por defecto. Una acción necesita simultáneamente: cuenta y sesión válidas, vínculo/ámbito vigente, facultad permitida por el perfil, concesión efectiva y cumplimiento de la regla de negocio. Para asociación se exige asignación o expediente compartido, sin inventar una invitación de dueño para facultades institucionales que ya otorga el SRS. El acceso veterinario conserva su invitación individual obligatoria.

Se implementan comprobaciones comunes de permisos en DRF, no un motor externo de políticas. Cada acción declara el permiso requerido. Ocultar un botón solo ayuda a la interfaz; el servidor verifica siempre. Los listados y conteos se filtran antes de devolver datos; crear objetos también verifica el rancho y todas sus referencias. El rancho del objeto lo establece el servidor según la ruta autorizada; enviar otro identificador en el cuerpo no permite moverlo ni ampliar acceso. Las comprobaciones de una transición sensible se repiten al guardar dentro de la operación transaccional.

| Caso de enseñanza | Resultado esperado |
|---|---|
| Trabajador consulta inventario de su rancho con permiso | 200, solo datos y campos permitidos |
| Mismo trabajador intenta editar sin concesión | 403, `PERMISSION_DENIED` |
| Cambia el identificador para consultar otro rancho | 404 genérico, `NOT_FOUND` |
| Veterinario atiende al rancho e intenta consultar finanzas sin permiso | Sin datos financieros; 403 si el recurso es visible, 404 si está fuera de su ámbito consultable |
| Dueño cambia de rancho en la interfaz | Se recalculan permisos; no se trasladan sus facultades anteriores |
| Administrador intenta resolver su propia solicitud | Se rechaza por regla de negocio aunque su perfil pueda revisar otras |

Las respuestas excluyen campos privados antes de serializar; archivos, exportaciones, historiales y cachés respetan los mismos permisos. No se usa `is_staff` o superusuario de Django como perfil de dueño o administrador de asociación. Soporte conserva su acceso excepcional auditado y no recibe lectura cotidiana de ranchos.

**Errores y recuperación del cliente.** Credenciales inválidas, acceso vencido, sesión revocada o renovación rechazada usan 401 con `AUTHENTICATION_REQUIRED`, mensaje general y `WWW-Authenticate: Bearer`; no se informa si falló el teléfono, correo o contraseña. Una validación de formato usa 400; falta de facultad usa 403 y recurso ajeno 404 según ADR-002. Un desafío MFA pendiente es 202, no una sesión exitosa completa. Fallos de MFA usan mensaje general, límites de intentos y 400 o 429 según validación o bloqueo temporal. El cliente no intenta renovar ante cualquier 403 ni entra en bucles de login. Una petición rechazada con 401 antes de ejecutar negocio puede renovarse una vez y reenviarse una vez; una escritura con respuesta perdida se resuelve por acuse/idempotencia, no suponiendo que no se guardó.

Cerrar sesión sin red bloquea el acceso local y conserva la cola cifrada por cuenta; informa que la revocación remota no se pudo confirmar y se completará al reconectar. Las credenciales ordinarias se eliminan del cliente; cualquier material retenido para completar la revocación queda protegido, inaccesible a negocio y nunca habilita otra cuenta. Revocar la sesión web/móvil no borra pendientes ni habilita su entrega como otra persona. El retiro de permisos sigue la recepción restringida de 4.3 y no se resuelve otorgando un acceso general nuevo.

**Secuencia de aprendizaje y aceptación.** Primero se practican con datos ficticios usuario, login, `me`, un rancho autorizado y otro ajeno. Después se añaden permisos de consulta/edición, almacenamiento protegido, renovación única, cierre y revocación. Finalmente MFA, recuperación y la conexión con offline. Estas etapas sirven para aprender; no convierten en opcionales las protecciones requeridas para uso real.

QA debe comprobar: cuenta única entre ranchos; contraseñas con hash; ausencia de autoasignación de privilegios; límites de tokens de 15 minutos/30 días absolutos; renovación concurrente y reutilizada; revocación inmediata de acceso en línea; MFA y autenticación reciente; CSRF en login/refresh/logout web; ausencia de secretos en cachés y registros; bloqueo web/local; aislamiento en listados, creación, referencias y archivos; recuperación sin enumeración; y conservación de pendientes al vencer o cerrar sesión. Complementa A-01, A-03, A-22 y A-23 sin afirmar pruebas ejecutadas.

**Referencias técnicas consultadas el 17 de noviembre de 2026.** [Autenticación](https://www.django-rest-framework.org/api-guide/authentication/) y [permisos de DRF](https://www.django-rest-framework.org/api-guide/permissions/) sustentan la integración; el filtrado por ámbito se implementa expresamente porque los permisos de objeto no filtran automáticamente cada elemento de un listado. [Simple JWT](https://django-rest-framework-simplejwt.readthedocs.io/en/stable/settings.html) ofrece rotación y revocación; el límite absoluto y control de reutilización por sesión anteriores son obligaciones adicionales de OviApp. [django-otp](https://django-otp-official.readthedocs.io/en/stable/overview.html) ofrece dispositivos TOTP. Ninguna biblioteca por sí sola acredita cumplimiento de todo este contrato.

### ADR-005 — Acuses, idempotencia y entrega de capturas

Vistas relacionadas: [recuperación de acuse](../diagramas/06_secuencias.md#secuencia-reintento) y [estados de una operación](../diagramas/07_estados.md#estado-operacion).

**Estado:** definido para implementación por delegación de decisiones de diseño. **Fecha:** 17 de noviembre de 2026. **Versión:** 1.0. Desarrolla RF-06, RF-14 y RNF-07; conserva las reglas de 3.1, 3.5 y 4. No acredita implementación, pruebas ni sincronización completa de todos los módulos.

**Problema y elección sencilla.** Si el servidor guarda un parto pero se pierde la respuesta, volver a enviar no debe crear otro parto. Cada captura tiene un identificador permanente de operación y el servidor conserva su resultado. Se elige una cola local persistente y entrega de una operación a la vez por cuenta/dispositivo; Django y PostgreSQL resuelven el guardado central. No se añaden microservicios, colas externas, sincronización entre teléfonos ni un motor de combinación automática de cambios.

**Conceptos que debe aprender el equipo.**

| Concepto | Para qué sirve |
|---|---|
| `operation_id` | UUID v4 generado por el cliente una sola vez al confirmar la captura local; identifica esa intención incluso si se reenvía |
| `request_id` | Identifica cada petición HTTP; cambia al reintentar y no evita duplicados |
| `base_version` | Entero positivo con la versión del recurso que se editó; `null` en un alta nueva |
| Acuse durable | Resultado conservado en el servidor después de confirmar su transacción; puede volver a consultarse |
| Idempotencia | Misma operación y mismo contenido producen el mismo efecto de negocio, sin repetir el alta o cambio |

**Cola local.** Confirmar una captura guarda conjuntamente en una transacción SQLite su `operation_id`, cuenta, dispositivo, rancho, tipo de operación, recurso si existe, `base_version`, fecha efectiva, contexto temporal y contenido. Solo después se muestra En dispositivo. Cerrar la pantalla o reiniciar no genera otra operación. Al empezar el envío se congela el contenido: un reintento conserva identificador y datos. Corregir un rechazo o resolver un conflicto crea una operación nueva enlazada a la anterior mediante `supersedes_operation_id`; no cambia el significado del identificador ya recibido. Las referencias entre operaciones se envían en orden; una dependiente espera el resultado necesario y no se aplica si su antecedente fue rechazado. El parto y todas sus crías siguen siendo una sola unidad, no una operación independiente por cría.

**Contrato de entrega.** `POST /api/v1/sync/operations/` recibe una operación JSON con los campos de la cola. El autor se obtiene de la sesión autenticada, nunca de un `user_id` confiado del cuerpo. El servidor admite únicamente una lista explícita de tipos de captura correspondientes a la cobertura offline de 4.1. No se admiten nombres arbitrarios de modelos, métodos o acciones administrativas. Los endpoints de escritura en línea que necesiten reintentos también usan `operation_id` y el mismo registro central; no existe una segunda ruta que pueda duplicar el mismo hecho ignorando ese registro.

**Reglas de idempotencia.**

- Unicidad central por cuenta y `operation_id`, independiente del dispositivo, ruta o rancho declarado. El registro incluye tipo, rancho, recurso, versión y una huella del contenido normalizado. Se excluyen el JWT y el `request_id` de esa huella. No se requiere un encabezado `Idempotency-Key` adicional: el identificador del cuerpo basta para este contrato.
- Misma identidad con contenido igual devuelve el resultado durable registrado sin ejecutar de nuevo. Misma identidad con contenido distinto devuelve 409 `IDEMPOTENCY_CONFLICT`, sin modificar el primer resultado. Este código amplía el catálogo de ADR-002.
- Dos envíos concurrentes se coordinan mediante restricción única y transacción en PostgreSQL. La comprobación de versiones, el cambio de negocio y su acuse se confirman juntos. No basta consultar si existe y luego insertar sin protección. Si hay un fallo inesperado se revierte todo; nunca se publica un acuse Confirmado antes de confirmar el cambio.
- Los resultados de negocio conocidos, incluyendo rechazo y conflicto, se conservan como acuses sin aplicar cambios indebidos. Un cuerpo que ni siquiera puede interpretarse, autenticación fallida o falta de autorización para usar el canal puede no generar acuse; la ausencia de acuse no se presenta como resultado de negocio.
- Antes de repetir una respuesta se revisan cuenta, sesión y permisos actuales. El resultado histórico no es un permiso para descargar datos ya retirados. El canal restringido descrito abajo solo devuelve acuses mínimos del propio autor.
- La identidad consumida no se elimina por vencer los 7 días offline ni la sesión de 30 días. Se conserva un registro mínimo de deduplicación ligado a la retención del hecho y su auditoría de 7.1; no se introduce una caducidad breve que permita aplicar otra vez una operación antigua. El contenido sensible del acuse sigue las políticas de conservación y acceso, sin duplicar indefinidamente expedientes completos.

**Acuse y estados.** Cada respuesta de entrega que tenga resultado durable incluye `meta.receipt` además de `meta.request_id`. Su base común contiene `operation_id`, `status`, `received_at` en UTC y `resource_id`/`resource_version` anulables. No incluye el expediente completo. En un rechazo o conflicto conserva el error de ADR-002 y en la consulta posterior permite recuperar ese mismo código y mensaje seguro.

| Estado del acuse | Significado | Respuesta inicial de entrega |
|---|---|---|
| `CONFIRMED` | Cambio aplicado y confirmado en base de datos | 201 para alta, 200 para actualización |
| `EVIDENCE_PENDING` | Ficha guardada, evidencia pendiente; no repetir el alta | 201 o 200 según la operación |
| `UNDER_REVIEW` | Captura conservada para revisión, todavía no aplicada al inventario | 202 |
| `CONFLICT` | Versión/estado incompatible; captura preservada para resolver | 409 con código de conflicto |
| `REJECTED` | Captura no admitida por una regla conocida | 400 de validación o 403 de autorización histórica, según corresponda |

Las respuestas sin cuerpo 204 no se utilizan para esta entrega, porque se necesita acuse. Para un resultado terminal sin cambios, repetir la operación mantiene estado HTTP y resultado de negocio registrado, con un `request_id` nuevo. Si una revisión o conclusión de evidencia cambia su resultado, se devuelve o consulta el acuse actualizado con el estado HTTP correspondiente y se conserva el historial. La resolución autorizada confirma cambio y actualización del acuse en una transacción; repetir esa resolución tampoco aplica dos veces el cambio. El reenvío de la captura nunca vuelve a ejecutar el alta. `success: true` con 202 solo confirma recepción para revisión, no aplicación al inventario.

`GET /api/v1/sync/operations/{operation_id}/` consulta el acuse del propio autor. Devuelve 200 con el acuse en `data`, incluso cuando el resultado registrado sea Conflicto o Rechazado: consultar el resultado fue exitoso, aunque la captura no se haya aplicado. Un identificador inexistente o de otra cuenta devuelve el mismo 404 genérico. Un 404 no demuestra que una petición previa no siga en curso: el siguiente envío utiliza exactamente el mismo identificador, protegido por la unicidad central.

**Ejemplo ficticio: el servidor guardó y se perdió la respuesta.** La consulta del acuse devuelve HTTP 200; los identificadores de recurso ilustran el flujo y no fijan su formato definitivo:

```json
{
  "success": true,
  "data": {
    "operation_id": "019b0c00-0000-4000-8000-000000000005",
    "status": "CONFIRMED",
    "received_at": "2026-11-17T18:00:00Z",
    "resource_id": "parto-ejemplo-1",
    "resource_version": 1
  },
  "meta": {
    "request_id": "req-ejemplo-005"
  }
}
```

El móvil marca la operación Confirmada. No crea otro parto, no cambia `operation_id` y no interpreta el `request_id` anterior como prueba de guardado. Si de diez capturas ocho tienen acuse, solo se retoman las dos pendientes. Acuses y estados locales se guardan en SQLite antes de retirar el elemento de la cola activa; los rechazos o conflictos siguen visibles hasta resolverse, no se borran como si hubieran tenido éxito.

**Reintentos.** Al recuperar conexión se procesa la cola mientras el sistema operativo permita ejecutar la app. Tras respuesta perdida, timeout o 5xx, se consulta primero el acuse. Si existe se aplica su estado; si no existe se reenvía la misma operación, nunca una nueva. Si la consulta falla, se conserva la cola y se espera. Se mantienen esperas de 5, 15 y 60 segundos y luego cada 5 minutos con variación, según 4.4; 429 y 503 respetan además `Retry-After` si indica una espera mayor. No se reintentan automáticamente validaciones, conflictos o denegaciones de permiso. Un 401 permite la renovación única de ADR-004 y, si falla, exige acceso nuevamente; no elimina la cola. Cada operación que queda en revisión o conflicto permite continuar otras independientes sin repetirla indefinidamente.

**Versiones y conflictos.** Recursos editables comienzan en versión 1; cada cambio confirmado incrementa un entero. Una actualización requiere `base_version`; se comprueba y actualiza dentro de la misma transacción. Una versión distinta devuelve 409 `VERSION_CONFLICT`, conserva la propuesta y no sobrescribe. Para facilitar la primera implementación no se combina automáticamente ni siquiera un cambio de campos diferentes: 4.4 permite esa combinación, pero no la obliga. El usuario autorizado consulta la versión vigente, revisa y confirma una operación nueva con versión actual; eventos protegidos conservan su ruta institucional o profesional. Un posible parto duplicado con otro identificador es una regla de negocio distinta de idempotencia: se mantiene el primero recibido y el segundo se conserva En revisión sin duplicar crías, según 3.5.

**Fotos y lotes.** El registro y cada evidencia tienen identidades separadas. Primero se confirma la ficha o su recepción; las fotos se entregan por un flujo de archivo identificado, con tamaño y huella de integridad comprobada por el servidor. Reenviar evidencia no reejecuta el alta. PostgreSQL y S3 no forman una única transacción: una carga incompleta deja Pendiente de evidencia, con reintento de ese archivo y sin afirmar que todo quedó sincronizado. La carga y descarga de archivos se definen en ADR-006. Para esta versión la cola envía operaciones individuales; una captura sanitaria por lote puede constituir una unidad de negocio con miembros explícitos y resultado registrado, sin prometer éxito de animales excluidos. No se necesita un endpoint de envío masivo de toda la cola.

**Autorización y tiempo offline.** `POST /api/v1/sync/authorization/`, con sesión válida y permisos actuales, entrega un identificador de autorización, cuenta/dispositivo, ámbitos y permisos permitidos, referencia de tiempo del servidor y vencimiento de máximo 7 días. El servidor conserva ese registro para contrastar capturas; el móvil conserva su copia cifrada ligada a su cuenta y la relaciona con contador monotónico y contexto de arranque de 4.3. El identificador no es una credencial de API ni prueba suficiente de que la hora declarada sea cierta. Cada operación incluye su referencia de autorización y el contexto temporal disponible. Al reconectar, el servidor evalúa permisos históricos, vencimiento, corte e incertidumbre; si la evidencia temporal no permite justificar la captura se remite a revisión, sin inventar una marca confiable. Abrir la app, cambiar reloj o renovar JWT no renueva por sí solo la autorización offline.

**Entrega tras retiro de acceso.** La sesión debe seguir identificando a la misma cuenta activa. El canal de sincronización comprueba una autorización histórica propia y solo admite sus capturas anteriores o inciertas, según 4.3. Esta facultad restringida no consulta fichas ni recibe capturas nuevas tras el retiro: devuelve únicamente acuses mínimos, sin datos del rancho, versiones o identificadores de recursos que ya no pueda consultar. Las capturas inequívocamente posteriores se rechazan; las inciertas quedan en revisión. La suspensión global exige soporte antes de aceptar entrega. Tras acuse durable se aplica la purga local exigida por 4.3; antes se mantienen únicamente pendientes cifrados inaccesibles. No se restaura un permiso de consulta para facilitar el envío.

**Qué significa sincronización en este ADR.** Queda definido el envío de capturas y recuperación de resultados. La descarga consistente de datos para consulta offline se define en ADR-007; recorrer páginas de ADR-003 no la sustituye. La PWA sigue sin escritura offline. La interfaz muestra por separado capturas pendientes, revisiones y archivos faltantes, con la fecha y cobertura de las descargas; no anuncia sincronización completa por haber recibido un único 200.

**Secuencia de aprendizaje.** Primero practicar una captura sencilla sin foto, apagar la conexión y conservarla localmente. Después enviar dos veces la misma operación y comprobar un único registro. Luego simular respuesta perdida y recuperar acuse. Añadir conflicto de versión, parto con crías como unidad y foto pendiente. Finalmente comprobar permisos retirados y tiempo no verificable. Esta progresión enseña persistencia, transacciones, idempotencia y concurrencia sin añadir infraestructura externa.

**Aceptación pendiente de ejecución.** Comprobar persistencia tras reiniciar/cerrar sesión; aislamiento por cuenta; operación repetida igual/diferente; dos envíos simultáneos; rollback entre cambio y acuse; consulta tras respuesta perdida; caso ocho de diez; versiones concurrentes; parto y crías atómicos; duplicado real con identificador distinto; revisión sin duplicar inventario; foto fallida; límites de autorización offline; reloj incierto; revocación con entrega restringida; suspensión global; y purga solo tras acuse durable. Complementa A-06, A-08, A-09, A-11 y A-23–A-25 sin modificar sus exigencias ni afirmar pruebas realizadas.

**Referencias técnicas consultadas el 17 de noviembre de 2026.** [Transacciones de Django](https://docs.djangoproject.com/en/stable/topics/db/transactions/) y [restricciones de unicidad](https://docs.djangoproject.com/en/stable/ref/models/constraints/) sustentan el guardado conjunto y deduplicación concurrente. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) explica por qué no debe reintentarse una operación no idempotente sin garantías adicionales. Las identidades, acuses y estados anteriores son decisiones de OviApp, no un protocolo impuesto por esas fuentes.

### ADR-006 — Fotos, evidencias y archivos

**Estado:** definido para implementación por delegación de diseño. **Fecha:** 17 de noviembre de 2026. **Versión:** 1.0. Desarrolla 6.2, RF-05/06/14 y RNF-02/07. No acredita configuración de S3, software ni pruebas.

**Decisión sencilla.** El cliente envía un archivo por vez a OviAPI mediante `multipart/form-data`; la API valida y guarda en S3 privado. No se agrega carga directa a S3 desde el cliente, base64 dentro del JSON ni carga fragmentada para los tamaños iniciales. El registro del animal o evento conserva identidad independiente del archivo: una foto fallida no repite su alta.

**Tipos y límites.** Se conservan JPEG, PNG y WebP hasta 5 MB por imagen procesada. Para documentos de evidencia se admite PDF hasta 10 MB, sin habilitar Office, macros, HTML, SVG, ejecutables o ZIP. La importación XLSX es un flujo distinto con los límites de 9.2. Para hacer comprobables los límites, MB significa 1,000,000 bytes en estos contratos. Se comprueban tamaño recibido, contenido real, tipo admitido y posibilidad de lectura; el nombre y `Content-Type` declarados no son prueba suficiente. Los límites de memoria y dimensiones de imagen se aplican mediante la biblioteca mantenida de procesamiento, sin deshabilitar sus protecciones contra imágenes descomprimidas excesivas. PDF con JavaScript, acciones automáticas o archivos incrustados se rechaza; no se afirma que esa revisión estructural equivalga a un análisis antimalware completo. En la preparación operativa se valida el manejo seguro de documentos antes de aceptar información real.

**Flujo de carga.** `POST /api/v1/files/` recibe `operation_id`, `file_id` UUID v4 generado antes del primer envío, referencia del registro o acuse propio, propósito, `sha256` del archivo enviado y el archivo. El servidor obtiene cuenta y rancho del recurso autorizado, no confía en una ruta S3 enviada por el usuario. Los propósitos admitidos son foto de ficha, evidencia de evento/corrección y foto comercial; se verifican con las reglas de 6.2. El cliente calcula la huella después de convertir/comprimir, y la API vuelve a calcularla sobre los bytes recibidos. La misma identidad y contenido no crean otro archivo; otra huella con el mismo identificador produce `IDEMPOTENCY_CONFLICT`. Se aplican el registro central y las comprobaciones de ADR-005, con una huella que incluye los metadatos y los bytes.

El servidor elimina metadatos de ubicación de imágenes y reescribe su formato con la biblioteca de procesamiento; conserva por separado huella de entrada y huella del objeto almacenado, porque pueden diferir. Genera su propia clave de objeto sin usar nombres/rutas aportados por el cliente. El nombre original se trata como texto descriptivo seguro. PDFs se sirven como descarga adjunta, no como contenido activo dentro de la aplicación.

La carga devuelve 201 con `data` que contiene `id`, `status: AVAILABLE`, tipo, tamaño y huella del objeto confirmado. Solo se declara Disponible después de confirmar existencia en S3 y asociación durable en PostgreSQL. Como no existe una transacción única entre ambos, la API usa una clave de objeto única e inmutable por `file_id`, con registro de carga en curso y coordinación central: si ya existen bytes debe comprobar su huella y no sobrescribirlos. Un fallo entre guardar bytes y confirmar la asociación deja una carga recuperable; reintentar completa esa misma, sin adjuntar dos fotos. Un proceso de mantenimiento elimina objetos huérfanos solo tras comprobar que no tienen vínculo o carga activa y superar 24 horas; nunca borra evidencia confirmada por ese plazo. No se instala una cola externa para este flujo.

Un archivo rechazado devuelve el error de ADR-002: 413 `PAYLOAD_TOO_LARGE` por tamaño, 415 `UNSUPPORTED_MEDIA_TYPE` por tipo y 400 `VALIDATION_ERROR` por contenido ilegible o huella incorrecta. Las fotos pendientes permanecen en su cola hasta el acuse; una operación de ficha puede quedar `EVIDENCE_PENDING` sin perder sus datos. Cambiar los bytes para corregir una carga rechazada requiere un nuevo `file_id` y nueva operación, conservando el vínculo con la misma ficha.

**Consulta y acceso.** Las fichas guardan `file_id`, tipo y estado, nunca una URL pública permanente. `POST /api/v1/files/{file_id}/download/` comprueba sesión y permiso actual del registro y devuelve una URL S3 de solo lectura con vigencia máxima de 300 segundos y `expires_at`. Se fija la versión concreta del objeto, sin exponer otras versiones. Las credenciales AWS solo existen en el servidor. El bucket conserva bloqueo de acceso público. Un archivo ajeno produce el mismo 404 que uno inexistente.

La URL firmada funciona como un permiso temporal para quien la posea: no se publica, registra en analítica ni conserva como enlace permanente. Un permiso retirado impide emitir nuevas URLs; una URL ya emitida puede funcionar hasta vencer, por lo que no se promete revocación instantánea de enlaces S3 ya entregados. La respuesta que la emite usa `Cache-Control: no-store`. La descarga privada usa política de caché privada sin almacenamiento compartido; guardar una copia offline es una acción explícita de ADR-007, no una caché automática de enlaces. Si vence se solicita otra URL con permisos actuales.

**Versiones y permisos retirados.** Sustituir evidencia crea otro archivo y un vínculo versionado; no sobreescribe ni elimina el anterior. Se conserva según 7.1. El propósito comercial no convierte el expediente completo en público. El canal restringido de ADR-005 puede recibir bytes de una evidencia ya declarada en una captura histórica admitida, verificando autorización histórica, autor, identidad y huella; no permite adjuntar evidencia arbitraria nueva ni descargar archivos del rancho. La respuesta restringida no entrega vínculos privados y la copia local se purga solo tras recepción durable.

**Aprendizaje y aceptación.** Primero subir una foto válida, consultar su estado y obtener acceso temporal; después simular corte de red, repetir el mismo archivo y sustituirlo por una nueva versión. QA verifica límites exactos de bytes, tipo falso, contenido ilegible, huella incorrecta, ubicación eliminada, fallo S3/DB, concurrencia, reintento sin duplicación, enlace vencido, otro rancho y retiro de permiso. Se mantienen A-12, RNF-05 y las condiciones de privacidad; no se afirman pruebas ejecutadas.

**Referencias técnicas consultadas el 17 de noviembre de 2026.** [Parsers de DRF](https://www.django-rest-framework.org/api-guide/parsers/) soporta multipart; [bloqueo público de S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html) y [URLs prefirmadas](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) sustentan almacenamiento y acceso temporal. El flujo y sus límites son decisiones de OviApp, no garantías automáticas de esas herramientas.

### ADR-007 — Descargas para consulta offline

**Estado:** definido para implementación por delegación de diseño. **Fecha:** 17 de noviembre de 2026. **Versión:** 1.0. Desarrolla 4.2–4.3 y RNF-02/07/10. No acredita implementación ni disponibilidad permanente del almacenamiento del navegador.

**Decisión sencilla.** Se descarga una copia seleccionada e identificada por una versión, denominada paquete. Para actualizarla se genera un paquete nuevo y se reemplaza la copia anterior solo cuando está completa. No se implementan inicialmente descarga incremental por eventos, fusión entre dispositivos ni borrado de la cola al reemplazar una copia. El envío de capturas de ADR-005 y la copia de consulta son conjuntos separados.

**Selección y cobertura.** El usuario elige un rancho, secciones, animales/lotes y fotos, como exige 4.2. Solo se incluyen recursos, campos e historias que puede consultar. Se conservan capacidades objetivo: móvil 5,000 fichas y hasta 200 fotos de 5 MB con el espacio de ensayo definido; PWA hasta 10,000 fichas resumidas o 150 MB, sujeto al navegador. No se descarga el expediente completo por defecto ni se trunca silenciosamente una selección. Si excede capacidad o espacio se pide reducirla; una selección menor se etiqueta como parcial respecto del rancho. La cola pendiente se protege antes de liberar espacio.

**Preparación de la copia.** `POST /api/v1/offline/downloads/` recibe `operation_id`, selección y referencia de autorización offline vigente. El servidor crea un `download_id` para esa cuenta/dispositivo y materializa los datos seleccionados en PostgreSQL con un corte consistente de lectura `REPEATABLE READ`, dentro de una transacción acotada a las capacidades anteriores. No basta envolver varias consultas con el aislamiento predeterminado para afirmar una instantánea consistente. Se conservan versiones de recursos y referencias a versiones inmutables de archivos; no se mantienen transacciones abiertas durante la transferencia por red.

La preparación es síncrona en esta primera implementación y devuelve 201 cuando el paquete está listo. El tamaño y tiempo se ensayan; si no puede prepararse en los límites operativos se responde con un error temporal seguro o se solicita una selección menor, sin publicar medio paquete ni suponer un trabajador en segundo plano que no existe. Reintentar con la misma operación recupera el paquete ya preparado mientras siga disponible. Si ya expiró o se invalidó, devuelve 409 `STATE_CONFLICT` y solicita una operación nueva, sin regenerar otro corte bajo el mismo identificador.

**Manifiesto.** La respuesta incluye `download_id`, `schema_version`, `ranch_id`, `as_of` (referencia temporal de creación de la instantánea), autorización y su `offline_expires_at`, selección, cobertura por sección, conteos, tamaño y lista ordenada de partes con número, tipo y huella SHA-256. `as_of` describe la copia central consultada, no garantiza que todas las capturas de campo anteriores ya hayan llegado. Las fotos se enumeran por `file_id`, versión, tamaño y huella; sus URLs temporales se solicitan mediante ADR-006 y no se incrustan como enlaces permanentes. La estimación de tamaño antes de descargar se contrasta con los bytes reales al guardar.

**Transferencia y validación.** `GET /api/v1/offline/downloads/{download_id}/` consulta el manifiesto. `GET /api/v1/offline/downloads/{download_id}/parts/{part_number}/` descarga un archivo JSON UTF-8 con máximo 100 registros y referencias suficientes para reconstruir las relaciones autorizadas. Las partes provienen de los datos congelados, no de volver a paginar los registros vivos. Al ser descargas de archivo, se documentan como excepción al envoltorio de ADR-001; conservan `X-Request-ID` en el encabezado y los errores de la API sí usan el contrato común. El manifiesto publica la huella SHA-256 de los bytes exactos del archivo original, antes de cualquier compresión HTTP. El cliente comprueba los bytes descargados después de descomprimir HTTP y antes de interpretar JSON; no vuelve a serializarlo para calcular la huella. No se incluyen secretos. Partes y manifiesto requieren sesión, autor y dispositivo correctos, autorización offline vigente y permiso actual del conjunto.

La revisión central de permisos mantiene una revisión de acceso por cuenta/ámbito. Un cambio relevante de permiso, afiliación o campos compartidos invalida el paquete materializado; las siguientes peticiones se rechazan y se oculta la copia según 4.3. Nunca se descarga el resto bajo un permiso que ya desapareció. La revisión se comprueba al preparar, antes de servir cada parte y antes de activar la copia. Los datos temporales del servidor vencen como máximo 24 horas después de prepararse, o antes si vence la autorización o cambia el acceso. Esta ventana permite retomar una transferencia; no amplía la autorización offline de 7 días.

El cliente guarda partes verificadas en un área temporal cifrada y puede reanudar solo las faltantes del mismo `download_id`, mientras siga vigente. Una huella distinta obliga a repetir esa parte; no se mezcla con otro paquete. Para activar la copia confirma conteos, relaciones permitidas y archivos seleccionados; un elemento no descargado se muestra como faltante y no permite anunciar descarga completa. Una foto eliminada/inaccesible o un paquete vencido no se resuelve sustituyendo silenciosamente otra versión. Se conserva la copia anterior válida si una descarga nueva falla, salvo que una revocación obligue a ocultarla.

`POST /api/v1/offline/downloads/{download_id}/confirm/`, con `operation_id`, valida una última vez revisión de acceso y autorización. Devuelve 200 con el manifiesto confirmado o rechaza el acceso. Luego el cliente activa datos y metadatos en una transacción local; las fotos pasan a ser visibles mediante el manifiesto activo. Un cierre inesperado no deja una mezcla visible de dos paquetes. La confirmación del servidor no acredita por sí sola que el almacenamiento local no haya fallado: el cliente comprueba el guardado antes de marcar Disponible offline.

**Actualización y relación con pendientes.** Al reconectar se sincronizan primero las capturas independientes que puedan enviarse; una captura en conflicto no bloquea actualizar la copia de consulta. Después se solicita una copia nueva de la selección. Una operación pendiente nunca se sobrescribe con datos centrales: se conserva como propuesta separada, con su `base_version` original; descargar una versión nueva no resuelve automáticamente el conflicto. Recursos ausentes en el paquete nuevo se retiran solo de esa copia de consulta, no de la cola, historia central u otras selecciones. Una transferencia actualiza la cobertura permitida y nunca duplica identidades por copiar archivos.

**Uso sin conexión.** Se muestra siempre rancho, fecha de copia, secciones incluidas y faltantes. La vigencia es la de la autorización de ADR-005/4.3, no una semana nueva a partir de terminar la descarga. PWA solo consulta; móvil captura únicamente lo permitido por 4.1. Al vencer se bloquea negocio, conservando pendientes. Al cerrar/cambiar cuenta se bloquean las claves de la copia de esa cuenta; otro usuario no la ve. Retirar descargas sincronizadas no elimina registros centrales. Pérdida de almacenamiento del navegador requiere descargar otra vez; no se presenta como borrado central.

**Aprendizaje y aceptación.** Comenzar con tres animales y una sección sin fotos; descargar, desconectar y consultar. Luego interrumpir una parte, reanudar, actualizar y conservar una captura pendiente. QA verifica copia consistente durante cambios centrales, huellas y conteos, relaciones, capacidad/espacio, selección parcial visible, transferencia interrumpida, paquete vencido, permiso retirado entre partes, confirmación rechazada, falla al activar y separación entre cuentas. Se comprueba que recorrer páginas de ADR-003 no sustituye este contrato y que PWA no incorpora escritura offline. No se afirman pruebas realizadas.

**Referencia técnica consultada el 17 de noviembre de 2026.** [Aislamiento de transacciones de PostgreSQL](https://www.postgresql.org/docs/current/transaction-iso.html) explica el corte de lectura. La preparación, cobertura, protección y sustitución del paquete son decisiones de OviApp; la elección de base de datos no las implementa automáticamente.

### ADR-008 — Convenciones de rutas, datos y documentación

**Estado:** definido para implementación por delegación de diseño. **Fecha:** 17 de noviembre de 2026. **Versión:** 1.0. Completa las convenciones comunes de DOC-002; no sustituye los esquemas concretos de cada recurso ni modifica las reglas funcionales del SRS.

**Rutas y métodos.** La raíz es `/api/v1/`, con barra final y recursos en plural. Se conserva el vocabulario de rutas ya utilizado, por ejemplo `/ranches/{ranch_id}/animals/`. GET consulta y no cambia negocio; POST crea o ejecuta una acción explícita; PATCH modifica los campos admitidos; DELETE solo se utiliza donde exista una operación de eliminación permitida por el SRS. No se expone borrado general de fichas de animales. No se habilita PUT como reemplazo completo por defecto. Confirmar una transferencia o resolver un trámite usa una acción específica con sus permisos, no un PATCH libre de estado.

**Nombres y tipos.** Las propiedades JSON y parámetros usan `snake_case`, sin tildes ni espacios. Cada concepto tiene un único nombre público; se conservan nombres de dominio ya definidos como `folio`, `sexo` y `fecha_ingreso`, sin introducir aliases en inglés para el mismo campo. Los códigos de error y valores de estado técnico usan mayúsculas con guiones bajos como en ADR-002/005. Los códigos de catálogos de negocio se enumeran en el esquema del recurso; las etiquetas visibles pueden cambiar sin cambiar su código. Objetos no contienen puntos ni corchetes literales en sus nombres de campo, según ADR-002.

Identificadores nuevos de recursos, solicitudes, operaciones y archivos usan UUID v4 generados con bibliotecas estándar; se serializan como cadenas y no se interpretan para deducir fecha, rancho o permisos. El cliente solo genera las identidades que el contrato le asigna, como `operation_id` y `file_id`; el servidor genera las de negocio cuando corresponda. Los identificadores del mismo animal se mantienen al transferirlo; folio, arete y SINIIGA son otros datos y se preservan como texto con ceros iniciales. Los ejemplos anteriores `animal-ejemplo` y `req-ejemplo` siguen siendo ilustraciones, no formatos admitidos en producción.

**Fechas, números y unidades.**

| Dato | Convención y ejemplo |
|---|---|
| Fecha de un hecho sin hora | Cadena `YYYY-MM-DD`, como `2026-11-17`; no se convierte a medianoche UTC para luego cambiar de día al mostrarla |
| Instante con hora | RFC 3339 con zona obligatoria; entrada con desplazamiento y salida UTC con `Z`, como `2026-11-17T18:00:00Z` |
| Zona para reglas de calendario | Nombre IANA del ámbito; cierre institucional en `America/Mexico_City`, conservando las reglas de 3.3 y 4.3 |
| Enteros y booleanos | Números enteros y `true`/`false` JSON; no cadenas `"1"` o `"sí"` |
| Pesos | Número JSON finito en kg, hasta 2 decimales conforme a 5.1; unidad explícita en nombre o esquema |
| Dosis | Número JSON finito, hasta 3 decimales, junto con unidad admitida de 6.1 |
| Dinero | Número JSON finito en MXN, hasta 2 decimales para importes; el servidor calcula con decimal exacto y redondeo de 8.2, sin confiar en la aritmética binaria del cliente |
| Tasas de entrada o datos | Fracción de 0 a 1 cuando representen una proporción, por ejemplo `0.88`; la interfaz muestra 88%. Razones de productividad que pueden superar 1 se documentan como razones, no como probabilidades |
| Ausencia de valor | `null` solo si el campo admite desconocido/no aplicable; no se sustituye por cero, fecha inventada o cadena vacía |

Fechas con hora sin zona, números no finitos, precisión mayor a la admitida o valores fuera del esquema producen 400; no se corrigen silenciosamente. Los números de JSON usan punto decimal y no contienen separadores de miles ni símbolos de moneda. Los clientes muestran el formato local, pero envían el contrato común. Los cálculos normativos y totales se resuelven en el servidor; los cálculos locales orientativos se identifican como tales. XLSX conserva su intercambio numérico y de fechas de 9.1; esta convención no obliga a copiar fórmulas del libro F-11 ni cambia el destete o los indicadores vigentes.

**Validación y cambios.** POST exige campos obligatorios y aplica los valores predeterminados documentados; PATCH omite lo que no modifica y usa `null` solo cuando se permite borrar ese valor. No se deduce borrar un dato de su ausencia. Propiedades de entrada desconocidas, duplicadas o de solo lectura se rechazan con 400; las modificaciones de permisos, identidad y rancho nunca se aplican por asignación masiva de todo el JSON. Los clientes sí toleran campos nuevos en respuestas, códigos desconocidos y valores de catálogo aún no reconocidos, mostrando un estado general sin asignarles permisos o estados de éxito por defecto.

Se distingue versión de API (`v1`), esquema de documento/paquete (`schema_version`) y versión de un recurso (`base_version` al editar). Agregar un dato opcional o código documentado puede conservar v1 si los clientes toleran la ampliación; renombrar/eliminar campos, cambiar tipos, significado o volver obligatoria una entrada requiere una versión mayor o un acuerdo de migración explícito antes de integrar. No se cambia el contrato público solo para acomodar un nombre interno del modelo.

**Documentación antes de repartir trabajo.** Se mantiene una sola especificación OpenAPI de OviAPI con autenticación, permisos por ámbito, entradas/salidas, paginación, errores y ejemplos de los ADR. Se adopta `drf-spectacular` como apoyo de generación, con versión compatible comprobada al implementar. Los envoltorios, acuses y excepciones se anotan explícitamente; la generación automática por sí sola no demuestra que coincidan. Para cada endpoint el equipo acuerda actor/permiso, campos editables, respuesta, errores y un ejemplo de prueba. El cambio se revisa junto con los clientes afectados; no se crean tres contratos independientes para web, móvil y backend.

**Aprendizaje y aceptación.** El primer ejercicio documenta consultar un animal y editar un campo permitido usando la misma identidad, fecha y error de validación en ambos clientes. QA comprueba UUID, fecha sin desplazamiento de día, instante con zona, números/unidades, diferencias entre omitido/null/cero, PATCH parcial, entrada desconocida o de solo lectura, y OpenAPI contra respuestas reales. Esta revisión verifica contratos y conserva RF-01–RF-21 y RNF-01–RNF-10; no acredita implementación ni pruebas.

**Referencias técnicas consultadas el 17 de noviembre de 2026.** [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339.html) respalda la representación de instantes; [drf-spectacular](https://drf-spectacular.readthedocs.io/en/latest/readme.html) documenta su integración para generar y ampliar OpenAPI en DRF. Las unidades, nombres y reglas de compatibilidad son decisiones del proyecto; no se atribuyen al Excel ni a los PDF de levantamiento.

**Cierre de la primera base de DOC-002.** ADR-001 a ADR-008 dejan definidos los contratos comunes. Los contratos de endpoints por módulo se desarrollan en 1.6; quedan su traducción a esquemas de implementación y la comprobación del diseño. OTP/SMS y TOTP continúan pendientes después del prototipo; se conservan las reglas actuales de producto frente a F-11. Este cierre no autoriza producción, despliegues, contratos de servicios ni cambios de alcance de negocio.

<a id="endpoints-api"></a>

## 1.6 DOC-002 — Especificación de endpoints v1

**Estado:** diseño definido por delegación; 17 de noviembre de 2026. Especificación documental para Backend, Mobile, Web y QA. No es código, un esquema ejecutable ni evidencia de endpoints disponibles. Los ADR de 1.5 fijan el comportamiento común; las secciones 2–12 fijan las reglas de negocio y prevalecen sobre una abreviatura de las tablas.

### 1.6.1 Cómo leer e implementar el contrato

Todas las rutas se anteponen con `/api/v1/`. En tablas, `R` significa `ranches/{ranch_id}`, `A` significa `R/animals/{animal_id}` y `S` significa `associations/{association_id}`; son abreviaturas documentales, no segmentos literales. `{id}` y los demás identificadores de ruta son UUID v4. Una ruta de rancho y un animal se validan juntos; el animal no se busca globalmente para luego confiar en el rancho enviado.

- **Respuestas:** las tablas nombran el contenido de `data`; siempre se agrega el envoltorio de ADR-001. Lista significa `data: []` con ADR-003, salvo catálogos acotados y paquetes expresamente indicados. Detalle es un objeto del tipo nombrado. Campos sin permiso se omiten del objeto; no se convierten en `null` para simular desconocimiento.
- **Entradas:** `!` indica obligatorio y `?` opcional; `nullable` autoriza `null`. Lo no enumerado o de solo lectura se rechaza. Un cuerpo vacío se indica `Sin datos`. Un PATCH exige al menos un campo editable y nunca actualiza estados derivados, propietario, identidad o permisos por asignación genérica.
- **Escrituras:** salvo autenticación/verificación/recuperación, toda creación o acción de negocio incluye `operation_id!`; toda modificación o transición de un recurso existente incluye además `base_version!`. Las tablas omiten repetirlos por legibilidad. `supersedes_operation_id?` enlaza una corrección de captura con su operación anterior y no cambia la identidad del primer envío. La versión de un recurso anidado es la del recurso modificado, no la del rancho. En acciones con varias entidades se declaran explícitamente las versiones necesarias. Descargas, vistas previas y simulaciones que se creen como recursos también conservan `operation_id`; un GET no lo necesita.
- **Reintentos:** una creación/repetición conserva la misma identidad y resultado de ADR-005; una corrección confirmada genera otra operación. Acciones en línea no son tipos offline aceptables solo porque tengan `operation_id`.
- **Errores comunes:** 400 `VALIDATION_ERROR`/`INVALID_REQUEST`; 401 `AUTHENTICATION_REQUIRED`; 403 `PERMISSION_DENIED`; 404 `NOT_FOUND`; 409 `VERSION_CONFLICT`, `STATE_CONFLICT` o `IDEMPOTENCY_CONFLICT`; 413, 415, 429 y 5xx cuando correspondan. Las tablas destacan reglas adicionales, no eliminan estos errores. No se exponen recursos ajenos ni se inventan códigos de error por cada endpoint.
- **Validación de relaciones:** cualquier animal, corral, archivo, lote, producto, fórmula, versión o revisor referenciado debe ser visible y compatible con el ámbito; un UUID válido no acredita permiso. Las mismas comprobaciones aplican a listas completas y a cada miembro de una captura por lote.
- **Filtros:** cada GET de lista admite `page`, `page_size`, `ordering` y solo los filtros enumerados. Orden predeterminado: fecha de registro descendente y UUID ascendente de desempate, excepto animales según ADR-003 y catálogos por código. Otros órdenes requieren enumeración expresa. Historial/finanzas filtran `fecha_desde`, `fecha_hasta` inclusivas y `animal_id` cuando aplique; no se aceptan filtros de relaciones arbitrarias.
- **Fases:** Base significa parte del diseño de producto sin compromiso de terminar en el hito académico. Posterior significa OTP/SMS, TOTP y recuperación asociada que quedaron fuera del prototipo. Para la demostración se usan las cuentas ficticias de 1.1; no se habilitan verificaciones reales ficticias ni un bypass de producción.

**Permisos utilizados.** Dueño, trabajador habilitado, veterinario competente, administrador y técnico se interpretan exactamente como 2.2–2.3. Consulta nunca concede captura; captura no concede corrección ni aprobación. Los permisos de campo son: `animals.view/create/edit`, `reproduction.capture`, `weights.capture`, `health.capture/edit`, `isolation.manage`, `weaning.capture/configure`, `nutrition.view/manage/validate`, `finance.view/capture/close`, `movements.prepare/confirm`, `commercial.prepare/publish`, `members.manage`, `corrections.request/review`, `data.import/export`. Son nombres técnicos para las facultades existentes, no concesiones nuevas. El servidor calcula su intersección con perfil y vínculo. `corrections.review` solo se concede a revisores institucionales o dueños independientes para las acciones que las reglas les permiten; no convierte al dueño en autoridad institucional.

### 1.6.2 Tipos de datos compartidos

Los límites de folio, pesos, fechas, motivos, dosis y dinero son los de 3–9 y ADR-008. Las listas de identificadores no admiten repetidos. Toda respuesta de negocio conserva `id`, `version`, `created_at` y `updated_at` cuando el recurso es mutable; hechos inmutables conservan su fecha de registro y las referencias de corrección. `actor_id`, rancho y fechas del servidor son de solo lectura.

| Tipo | Campos de entrada y reglas |
|---|---|
| Motivo | `motivo!`: texto recortado, 10–1,000 caracteres para correcciones, anulaciones, resoluciones y revocaciones; en observaciones ordinarias se admite texto opcional hasta 1,000 |
| FechaEvento | `fecha_efectiva!`: fecha; `hora_efectiva?`: hora con zona si se conoce. No se inventa una hora exacta ni se cambia la fecha por recepción; `responsable_id!` puede ser distinto del actor autenticado, pero debe estar identificado en el ámbito |
| Progenitor | `tipo!`: `INTERNAL`, `EXTERNAL`, `PRESUMED` o `UNKNOWN`; `animal_id?`, `referencia_externa_id?`, `motivo?`, `certeza!`: `DECLARED`, `DOCUMENTED`, `GENETICALLY_VERIFIED`. Las referencias se exigen según tipo; desconocido exige motivo y no admite una certeza genética verificada |
| AnimalCompra | `folio!`, `sexo!`, `raza_codigo!`, `color_codigo!`, `fecha_ingreso!`, `propietario_id!`; nacimiento exacto o `edad_anios?/edad_meses?/fecha_estimacion?` como alternativa; `peso_actual_kg?`, `fecha_peso?`, `madre?`, `padre?`, `evidence_ids?`, `faltantes?`. Para alta completa exige peso, fecha y evidencia; sin ellos solo provisional con faltantes explícitos. El propietario debe ser dueño/custodio válido del rancho |
| Cria | `client_ref!`: UUID local estable, `folio!` o folio auxiliar confirmado para mortinato, `condicion_nacimiento!`: `LIVE`/`STILLBORN`, `sexo!`: `MALE`/`FEMALE`/`UNDETERMINED`, `raza_codigo!`, `color_codigo!`, `padre!`; `peso_nacimiento_kg?`, `faltantes?`. La madre y fecha se heredan del parto; los campos desconocidos conservan provisionalidad. En todo animal `UNDETERMINED` solo es válido provisionalmente |
| Parto | `madre_id!`, `fecha_efectiva!`, `responsable_id!`, `gestacion_id?` nullable, `hora_efectiva?`, `crias!`: lista no vacía de Cria, `evidence_ids?`, `motivo_historico?`, `motivo_sin_gestacion?`, `cantidad_extra_confirmada?`, `motivo?`. Más de diez crías exige confirmación y motivo; el total se deriva de la lista, no de un contador contradictorio |
| Peso | `fecha_efectiva!`, `responsable_id!`, `peso_kg!`; `hito?`, `valor_extraordinario_confirmado?`, `motivo?`. El hito no cambia la fecha o edad real |
| Sanidad | FechaEvento, `producto_id!`, `producto_version!`, `cantidad!`, `unidad!`, `via!`, `motivo!`; `proxima_fecha?` nullable, `retiro_carne_dias?`, `retiro_leche_dias?` y validación profesional solo para perfiles competentes. Ausente/desconocido no equivale a retiro cero |
| Ingrediente | `nombre!`, `unidad_compra!`, `kg_por_unidad!`, `precio_mxn_kg_tco?` nullable, `fecha_fuente!`, `fuente!`; `fraccion_ms?` y `analisis?` nullable cuando desconocidos; análisis es lista de `nutriente_codigo`, `valor`, `unidad`, `base`, sin convertir ausencia en cero |
| Formula | `nombre!`, `base!`: `TCO`, `ingredientes!`: lista de `ingrediente_id`, `version`, `fraccion`; `perfil_id?`, `perfil_version?`, `cantidad_diaria_kg?`, `vigencia_desde?`, `vigencia_hasta?`. Las fracciones suman 1 con tolerancia de 6.3; una versión validada no se sobrescribe |
| PerfilNutricional | `nombre!`, `especie!`, `categoria!`, `situacion_fisiologica!`, `fuente!`, `vigencia_desde!`, `limites!`: nutrientes/unidad/base/mínimo/máximo; `peso_desde_kg?`, `peso_hasta_kg?`, `restricciones_ingredientes?`. Solo profesionales habilitados lo validan |
| Asiento | `fecha_hecho!`, `tipo!`: `INCOME`/`EXPENSE`, `categoria_codigo!`, `descripcion!`, `importe_mxn!`, `estado_pago!`: `PENDING`/`PAID`; `fecha_pago?` obligatoria si PAID, `contraparte?`, `animal_id?`, `lote_id?`, `comprobante_id?`, `reparto?` con criterio y miembros. Un importe de ingreso/egreso es positivo; un ajuste compensatorio usa su tipo y referencia |
| Traslado | `animal_ids!`, `destino_ranch_id!`, `fecha_entrega!`, `motivo!`, `versiones_origen!`: lista de animal/versión; `evidence_ids?`, `precio_mxn?` si venta, `alertas_reconocidas?`. En destino se confirman folios y versiones de la propuesta, no se asigna propietario desde un PATCH genérico |
| Oferta | `animal_id!`, `descripcion!`, `photo_ids!`, `precio_mxn?` nullable para consultar precio, `municipio!`, `contacto_autorizado!`, `visibilidad!`: inicialmente `ASSOCIATION`; la publicación fuera de ese ámbito requiere confirmación expresa y revisión de campos. No lleva dirección exacta ni expediente privado |

Los campos booleanos de confirmación no conceden permisos ni sustituyen una evidencia profesional. `evidence_ids` solo puede referir archivos propios autorizados; si el archivo aún no pudo cargarse se confirma la ficha como pendiente y después se adjunta por ADR-006. `client_ref` permite mapear cada cría local a su identidad central en el acuse sin identificarla por nombre.

**Tipos de respuesta.** Usuario: `id`, `nombre`, contactos propios y estados de verificación permitidos. Sesion: acceso/vencimiento/identidad según ADR-004, sin permisos duraderos. Rancho: identidad, nombre, localización permitida, zona y afiliación visible. Vinculo: usuario mínimo, perfil, concesiones efectivas, estado y vigencia. Animal: identidad, folio, sexo/catálogos, nacimiento o estimación, dimensiones de 5.3, versión, faltantes y referencias permitidas; no incluye finanzas o clínica restringida por defecto. Evento: identidad, tipo, fecha efectiva, responsable, versión y campos de su tipo de entrada. Parto: evento, madre, gestación, conteos de vivos/mortinatos, crías y mapa `client_ref` a `animal_id`. Solicitud: tipo, objeto/versión, propuesta, motivo, evidencia, estado y resolución permitida. Formula/Ingrediente/Perfil: sus datos versionados, faltantes y estado de validación, sin acreditar cumplimiento incompleto. Indicador: código, valor nullable, unidad, numerador, denominador, periodo/cohorte, corte, calidad y explicación de No calculable. Movimiento: animales, origen/destino permitidos, estado, fecha y folios; no finanzas ajenas. Cada módulo agrega solo los campos enumerados por sus contratos de entrada y reglas del SRS; no serializa automáticamente todas las columnas de su modelo.

**Códigos iniciales.** Perfiles: `OWNER`, `WORKER`, `PRIVATE_VETERINARIAN`, `ASSOCIATION_ADMIN`, `EVALUATOR`, `ASSOCIATION_VETERINARIAN`. Sexo: `MALE`, `FEMALE`, `UNDETERMINED`. Estados de solicitud: `PENDING`, `APPROVED`, `REJECTED`, `CANCELLED`; invitación agrega `EXPIRED`. Ofertas: `DRAFT`, `PUBLISHED`, `PAUSED`, `RESERVED`, `CLOSED`. Aptitud: `NOT_EVALUATED`, `FIT`, `UNFIT`, `REEVALUATION_REQUIRED`. Cada etiqueta del SRS se mapea a un código y el catálogo entrega la etiqueta española; el cliente no envía etiquetas traducidas como estados. `decision` en resoluciones ordinarias acepta `APPROVE` o `REJECT`; decisiones especiales de duplicados/extravíos se enumeran en su ruta. `changes` siempre incluye una lista explícita de pares campo/valor permitidos, no expresiones ejecutables.

<a id="diccionario-api"></a>

#### 1.6.2.A Reglas del diccionario

**Estado:** definición documental de tipos y validación, 17 de noviembre de 2026. Amplía los tipos resumidos anteriores y las tablas de rutas sin agregar funciones o cambiar las reglas del rancho. Los límites nuevos de texto, colecciones y precisión son límites técnicos de entrada del producto; no parámetros veterinarios ni metas económicas.

La obligatoriedad se obtiene de `!`/`?` en el tipo o endpoint. La columna N indica si el valor puede ser `null`, independientemente de que sea opcional. Un campo opcional omitido en POST toma solo el predeterminado aquí indicado; si no hay predeterminado queda ausente/desconocido según el recurso, nunca cero. En PATCH, omitido conserva el valor; `null` borra únicamente un dato anulable y permitido para esa acción. Una cadena vacía no sustituye a `null`; se rechaza salvo que un campo de observación admita explícitamente borrarse con `""`.

Los tipos y catálogos se comprueban antes de evaluar reglas de negocio. No se convierte automáticamente `"24.5"` a número en un cuerpo JSON, `1` a booleano o un ID de formato incorrecto a dato faltante. En multipart, las propiedades de texto que representan UUID, número o JSON se interpretan según el tipo declarado y luego se validan; los bytes del archivo nunca se interpretan como JSON de negocio. Parámetros de URL son texto y se analizan conforme a su tipo; no se obliga a enviar un objeto JSON dentro del query string.

La prohibición de campos desconocidos aplica recursivamente a objetos anidados. Las estructuras de cambios no admiten rutas arbitrarias a atributos internos. Nunca se aplica el JSON completo directamente al modelo. Los campos generados, calculados o de auditoría son de solo lectura y su envío produce 400, incluso si el usuario tiene permiso de captura. La validación de existencia/ámbito sigue 1.6.1 y no revela relaciones de otra cuenta.

#### 1.6.2.B Tipos escalares y campos comunes

| Tipo o campo | Tipo JSON y límites | N | Regla de entrada/lectura |
|---|---|---|---|
| UUID | Cadena de 36 caracteres con guiones, versión 4 y variante estándar | No | Se acepta una representación UUID válida y se devuelve en minúsculas; no nombre, entero o UUID nulo. La identidad sola no acredita permiso |
| `id`, `actor_id`, `created_at`, `updated_at` | UUID o Instante según nombre | No | Solo lectura en respuestas de recurso; el actor viene de la sesión |
| `operation_id`, `device_id`, `client_ref`, referencias `*_id` | UUID | Solo donde el tipo lo declare | La ruta prevalece como contexto; `device_id` es identidad de instalación, no un secreto |
| `version`, `base_version`, `resource_version`, `*_version` de recursos | Entero entre 1 y 2,147,483,647 | Solo versión de alta/acuse sin recurso | No booleanos ni decimales. `version` es solo lectura; versiones de catálogo/esquema son las publicadas, no necesariamente enteros |
| `supersedes_operation_id` | UUID | Sí | Opcional, misma cuenta; no convierte la operación anterior en mutable |
| Fecha | Cadena `YYYY-MM-DD`, fecha calendario existente | Según campo | Sin zona; no fecha como entero o texto local. Hechos reales no admiten futuro; programación y vigencia sí cuando se declara |
| Instante | Cadena RFC 3339 con zona, máximo 35 caracteres | Según campo | Entrada con offset; salida UTC `Z`. Fechas de servidor son de lectura |
| `hora_efectiva` | Cadena `HH:MM:SS` seguida de `Z` o desplazamiento `±HH:MM` | Sí | Opcional, se combina con `fecha_efectiva`; si es desconocida se omite/null sin fabricar medianoche |
| Periodo | Cadena de 7 caracteres `YYYY-MM`, mes 01–12 | No | Año válido; no equivale a una fecha exacta ni cambia los cortes institucionales |
| Codigo | Cadena de 1–64 caracteres, letras mayúsculas ASCII, dígitos y guion bajo; comienza por letra | No | Valor presente en el enum/catálogo vigente. Las unidades de dosis tienen su escritura específica y no usan esta restricción de mayúsculas |
| VersionCatalogo | Cadena de 1–32 caracteres publicada por el servidor | No | Opaca; no se ordena como número ni se mezcla con versión de un animal |
| `motivo`, `sin_evidencia_motivo`, motivos históricos/de excepción | Texto Unicode de 10–1,000 caracteres, sin espacios de borde | Solo cuando opcional | Obligatorio al activar la excepción o corrección correspondiente; no se inventa uno predeterminado |
| `observaciones`, notas y causa conocida | Texto Unicode de 1–1,000 caracteres | Sí si opcional | Ausencia/null significa desconocido/no aportado; un PATCH de observaciones puede usar `""` para retirar la nota con historial |
| `nombre`, `device_name`, nombre de fórmula/producto/ingrediente/corral | Texto Unicode de 2–120 caracteres recortado | No | Descriptivo, no identidad única; no se fusionan registros por nombre |
| `descripcion`, `ubicacion_descriptiva`, `fuente`, `protocolo_ref` | Texto de 1–1,000 caracteres recortado | No salvo opcional | No se interpreta como HTML, URL ejecutable ni permiso profesional |
| Booleano | `true` o `false` | No | Confirmaciones requeridas deben valer true; opcionales toman false, sin omitir las comprobaciones de permiso |
| PesoKg | Número finito, 0.01–9,999.99, máximo 2 decimales | Sí solo si la ficha permite faltante | Límites técnicos existentes de 5.1; no diagnostican normalidad. Peso cero inválido |
| CantidadDecimal | Número finito positivo con hasta 6 decimales | Solo si opcional | Conversión kg/unidad y cantidades de alimento; un valor ausente no se vuelve 0 |
| Dosis | Número finito positivo, hasta 3 decimales | No | Siempre acompañada de unidad; nunca conversión clínica sin concentración |
| ImporteMXN | Número finito positivo, máximo 9,999,999,999.99 y 2 decimales | Sí donde se admite precio a consultar | Importes de asiento/pago. Precio de ingrediente puede ser 0 si es conocido y gratuito; no si es desconocido |
| PrecioUnitario | Número finito mayor o igual a 0, máximo 9,999,999.999999 y 6 decimales | Solo si el tipo admite desconocido | Preserva precisión de costo por kg; importes finales se redondean como 8.2 |
| Fraccion | Número finito de 0 a 1, hasta 6 decimales | Solo si desconocida | Fracción MS debe ser mayor que 0 cuando se usa en una conversión; fracción de ingrediente mayor que 0 y suma según 6.3 |
| EnteroNoNegativo | Entero 0–2,147,483,647 | Según campo | Conteos, días, tamaños, milisegundos; el cero solo vale si tiene significado real |
| `sha256`, huellas de partes/archivos | Cadena hexadecimal minúscula de 64 caracteres | No | Calculada sobre los bytes definidos por ADR-006/007; no prueba identidad del autor |
| ListaUUID | Array de UUID distintos | No | Sin repetidos; mínimo 1 si selección obligatoria. `evidence_ids` puede ser [] cuando falta evidencia, con la provisionalidad correspondiente |
| `permissions`, `sections`, listas de códigos | Array de Codigo distintos | No | [] significa sin concesiones/secciones, nunca todos. Una descarga exige al menos una sección permitida |

Los límites monetarios se aplican a valores de entrada individuales; los totales calculados de lectura no se truncan para caber en ese límite y conservan su precisión de cálculo. Para la demostración no se usan datos de personas reales. Los valores decimales se calculan en servidor con decimal exacto conforme a ADR-008; los clientes no corrigen un error de precisión redondeando silenciosamente antes de informar al usuario.

#### 1.6.2.C Identidad, rancho y permisos

| Campo/objeto | Tipo y límite | N | Condición/predeterminado |
|---|---|---|---|
| `telefono` | Cadena `+` y número internacional E.164, máximo 15 dígitos sin contar `+` | No | Conservado como texto; se normaliza con biblioteca de numeración, no concatena automáticamente un país supuesto |
| `email` | Cadena hasta 254 caracteres con validación de dirección | No | Dominio normalizado; la unicidad y búsqueda son consistentes. No se afirma existencia/posesión por validar sintaxis |
| `identifier` | Cadena hasta 254 caracteres | No | Teléfono normalizado o correo; error de acceso genérico. No se usa el nombre visible |
| `password`, `current_password`, `new_password` | Cadena de 15–128 caracteres en altas/cambios | No | No se recorta ni normaliza como texto ordinario. Validadores y hash de 2.5; solo escritura, no respuestas, bitácoras o acuses |
| `privacy_notice_version`, `terms_version` | VersionCatalogo | No | Debe corresponder al aviso/condiciones presentados; no se acepta la versión implícita de otra pantalla |
| `privacy_accepted`, `terms_accepted` | Booleano | No | true obligatorio cuando se crea ese consentimiento; actor/fecha de aceptación solo servidor |
| `client_type` | `WEB` o `MOBILE` | No | Solo canal de credenciales; no perfil ni permiso |
| `refresh_token`, `code`, `totp_code`, `recovery_code` | Cadena opaca no vacía, máximo 4,096 para token y 128 para código | No | Tipo/purpose verificado por biblioteca/desafío; no se convierte a entero, preserva ceros. Sigue Posterior si OTP/TOTP. Respuesta solo en los flujos que lo permiten |
| `pais` | Cadena de dos letras mayúsculas del catálogo de países | No | Se elige explícitamente; no determina la zona horaria por sí sola |
| `estado`, `municipio`, `localidad` | Texto de 1–120 caracteres | No donde obligatorio | Son localización; no el estado técnico del animal o solicitud |
| `timezone` | Cadena de 1–64 caracteres, identificador IANA válido | No | No una abreviatura ambigua; cierres institucionales siguen America/Mexico_City |
| `direccion` | Texto de 1–500 caracteres | Sí | Privada, omitida por defecto en expedientes comerciales |
| `latitude` / `longitude` | Número finito entre -90 y 90 / -180 y 180, hasta 6 decimales | Sí | Se aportan o retiran como par; desconocido no es coordenada 0,0 |
| `upp` | Texto de 1–64 caracteres | Sí | No se declara formato gubernamental validado ni se expide una UPP; ceros preservados |
| `profile` | Enum de los seis perfiles de 1.6.2 | No | Solo mediante invitación/transición autorizada, nunca por registro público o PATCH de cuenta |
| Vinculo | `user_id`, `profile`, `permissions`, `status`, `valid_from`, `valid_until` | Última fecha sí | UUID/Codigo/ListaCodigo/Instante; `status`: ACTIVE/REVOKED; salida y concesiones solo por acciones autorizadas |
| Invitacion | `id`, `version`, `telefono`, `profile`, `permissions`, `status`, `expires_at` | No | Teléfono solo a destinatario/emisor con finalidad; expires_at servidor; estados de 1.6.2, sin envío externo |
| `ranch_ids`, `shared_sections` | ListaUUID / ListaCodigo | No | [] retira asignaciones/compartición opcional si la operación lo permite; no elimina expediente institucional obligatorio |

El login verifica el contenido de la contraseña presentada sin recortarlo; el límite mínimo de alta no justifica rechazar antes de autenticar una credencial de una cuenta migrada que tenga un formato histórico admitido por el servidor. En el prototipo solo existen las cuentas de ensayo preparadas; estas reglas no activan SMS o MFA automáticamente.

#### 1.6.2.D Animales, reproducción y mediciones

| Campo/objeto | Tipo y límite | N | Condición/predeterminado |
|---|---|---|---|
| `folio` / `folios_destino[].folio` | Texto de 1–20 caracteres: letras, dígitos, guion o guion bajo | No | Recorta borde, compara sin mayúsculas; valor y folios retirados conservan historia. No reutiliza folio ocupado |
| `sexo`, `condicion_nacimiento`, `certeza`, `resultado` de aptitud | Enum exacto de 1.6.2 | No | UNDETERMINED exige provisionalidad; LIVE/STILLBORN no se deduce de una fotografía |
| `raza_codigo`, `color_codigo`, `hito`, `categoria_codigo` | Codigo de catálogo indicado | No si obligatorio | Razas/colores iniciales de 5.1; códigos desconocidos se rechazan, no se convierten en Otra sin decisión del usuario |
| `fecha_nacimiento`, `fecha_ingreso`, `fecha_peso`, `fecha_estimacion` | Fecha | Sí si dato desconocido permitido | Nacimiento no posterior al hecho; sin peso no se inventa fecha de medición |
| `edad_anios` / `edad_meses` | EnteroNoNegativo / entero 0–11 | Sí | Se aportan juntos con fecha_estimacion; si solo se conoce en meses se usa años 0. Es una estimación, no fecha exacta |
| `peso_actual_kg`, `peso_nacimiento_kg`, `peso_kg` | PesoKg | Solo en altas provisionales, no en POST de peso | Si se aporta peso actual exige fecha_peso; en nacimiento la fecha es la del parto |
| `arete`, identificador de manejo | Texto de 1–32 caracteres | Sí | Según trámite/versiones, no edición libre |
| `siniiga`, `chip`, `folio_genealogico`, identificador externo | Texto de 1–64 caracteres | Sí | Tipo, emisor y certeza se conservan; no se aplica un formato SINIIGA inventado ni conversión a número |
| `emisor`, `nombre_o_identificador` | Texto de 1–120 caracteres | Sí solo emisor opcional | No identifica por sí mismo un animal canónico ni permite fusionar por nombre |
| `madre`, `padre` | Progenitor | Sí solo si el tipo permite ausencia provisional | UNKNOWN es objeto explícito, no UUID vacío. INTERNAL exige animal_id y prohíbe referencia externa; EXTERNAL exige referencia externa y prohíbe animal_id; PRESUMED exige una de ambas; UNKNOWN prohíbe ambas y exige motivo |
| `crias` de Parto | Array no vacío de Cria | No | client_ref distintos; folios distintos en ámbito. Sin máximo biológico inferido: más de 10 requiere cantidad_extra_confirmada=true y motivo, y cabe en límite técnico de solicitud |
| `faltantes` | Array de objetos Faltante | No | [] si no hay; no equivale a declarar completa la ficha, el servidor comprueba datos/evidencia |
| Faltante | `field!`: ruta de campo; `motivo!`: Motivo; `responsable_id!`: UUID | No | Solo campos declarados como desconocidos/provisionales; responsable identificado. El servidor agrega `status` PENDING/RESOLVED, `recorded_at`: Instante, `resolved_at`: Instante nullable y `resolution_reason`: texto nullable, todos de solo lectura |
| `gestacion_id`, `breeding_event_id` | UUID | Sí | Debe corresponder a la madre/evento; falta exige motivo donde 3.2 lo indica |
| `fecha_inicio`, `fecha_fin`, `fecha_diagnostico`, `proxima_fecha` | Fecha | Fin/próxima fecha sí | fin no anterior al inicio; fecha de diagnóstico real no futura; programación próxima sí puede ser futura |
| `resultado` de diagnóstico de gestación | `CONFIRMED`, `NOT_CONFIRMED`, `INCONCLUSIVE` | No | Solo CONFIRMED acredita gestación; los otros conservan diagnóstico, no crean preñez confirmada |
| `semental_ids`, `madre_ids`, `animal_ids` | ListaUUID no vacía | No | Máximo 5,000 por operación/selección; no prueba certeza genética. Límites técnicos no garantizan capacidad sin ensayos |
| `crias` de Destete | Array de objetos: `animal_id!`, `version!`, `peso_kg?`, `sin_peso_motivo?`, `corral_id?` nullable | Peso/corral sí | Sin peso exige motivo; el peso, si existe, tiene fecha del destete. No se confunde con los objetos Cria de un nacimiento |
| `mediciones` de evaluación | Array de `tipo`, `valor`, `unidad`, `fecha_efectiva`, `responsable_id` | No | Tipo de catálogo; circunferencia testicular en cm hasta 2 decimales, sin aptitud automática; no se equipara a PesoKg |
| `dias_referencia`, retiros en días | EnteroNoNegativo | Retiro desconocido sí | Destete exige al menos 1 día; inicial 75. Retiro 0 solo cuando se registró explícitamente por profesional, nunca por ausencia |
| `condicion` de filtro | `NO_DIAGNOSIS`, `EXPOSED`, `CONFIRMED`, `ENDED_BY_BIRTH`, `ENDED_BY_LOSS` | No | Mapea exclusivamente la dimensión gestación de 5.3, no aptitud, sanidad o etapa |
| `etapa` de filtro | `SUCKLING`, `REARING`, `YOUNG`, `ADULT`, `OLDER` | No | Etiquetas y umbrales de 5.3; solo lectura, estado estimado visible cuando corresponda |
| `estado_registro` | `COMPLETE`, `PROVISIONAL`, `EVIDENCE_PENDING`, `UNDER_REVIEW`, `ANNULLED` | No | Calidad administrativa calculada, no un campo editable; las incidencias simultáneas se detallan en faltantes |

Las fechas exactas y edades estimadas son alternativas: no se aceptan dos valores que inventen una precisión inexistente. Para una compra con nacimiento desconocido se puede conservar provisionalidad y faltante; para una ficha completa se requiere la alternativa de fecha o estimación con su referencia. Las constantes de catálogo son traducciones técnicas de las dimensiones existentes, no reglas nuevas de edad, fertilidad o salud. Un estado de registro no elimina una alerta concurrente; por ejemplo una ficha provisional puede tener también evidencia pendiente.

#### 1.6.2.E Estructuras anidadas de salud, nutrición y economía

| Objeto/campo | Forma exacta y validación |
|---|---|
| Sanidad.unidad | Cadena del catálogo: `mL`, `L`, `mg`, `g`, `kg`, `UI`, o código de dosis/unidad comercial identificado. No se cambia mayúscula/minúscula silenciosamente |
| Sanidad.via | Codigo del catálogo de vías de producto, vigente para su versión; no texto arbitrario ni conversión automática de producto |
| Sanidad.cantidad | Dosis obligatoria; producto_version entero positivo; producto y unidad compatibles con el ámbito y facultad del capturista |
| `excluded_animal_ids` | Para evitar ambigüedad de nombre histórico, array de objetos `animal_id!` y `motivo!`, sin repetidos. Nunca se considera aplicado un excluido ni se incluye el mismo animal como aplicado y excluido |
| Analisis de Ingrediente | Array de objetos `nutriente_codigo!`: Codigo, `valor!`: número finito mayor o igual a 0 hasta 6 decimales, `unidad!`: catálogo, `base!`: `DM`/`TCO`; no se repite nutriente/unidad/base. [] no significa composición cero; null significa análisis desconocido |
| Formula.ingredientes | Array de `ingrediente_id!`: UUID, `version!`: entero, `fraccion!`: Fraccion mayor que 0. Sin ingrediente/versión repetidos; total 1 con tolerancia 0.000001 |
| Perfil.limites | Array no vacío de `nutriente_codigo!`, `unidad!`, `base!`: DM/TCO, `minimo?` y `maximo?`: números no negativos, anulables. Al menos un límite conocido y mínimo no mayor a máximo; no se omite un nutriente obligatorio al evaluar |
| `restricciones_ingredientes` | Array de `ingrediente_id!`, `minimo_fraccion?`, `maximo_fraccion?`; Fraccion, al menos un límite, orden coherente y sin repetidos |
| `sustituciones` | Array de `ingrediente_origen_id!`, `version_origen!`, `ingrediente_destino_id!`, `version_destino!`, `fraccion!`; refiere ingredientes/versiones visibles. Se calcula una propuesta, no se modifica una fórmula validada |
| `perfil_id` y `perfil_version` | UUID y entero; se aportan o retiran juntos. Un borrador sin perfil es posible; no se presenta como validado |
| `cantidad_diaria_kg`, `kg_por_unidad` | CantidadDecimal; se declara la base TCO de la fórmula y no se mezcla con kg MS |
| `precio_mxn_kg_tco` | PrecioUnitario nullable en borrador; costo conocido 0 admisible, desconocido conserva faltante y no permite afirmar costo calculado; una restricción económica sin datos es UNKNOWN y la validación profesional mantiene las demás exigencias de 6.3 |
| `reparto` de Asiento | Objeto `criterio!`: `DIRECT`/`ANIMAL_DAY`, `miembros!`: array con `animal_id!`, `importe_mxn?`, `animal_dias?`. DIRECT exige importes y suma del origen; ANIMAL_DAY exige días no negativos y total mayor que 0, servidor calcula importes y residuos de 8.2 |
| `contraparte` / `destinatario_externo` | Objeto `nombre!` texto 2–120; `referencia?` texto hasta 120; `contacto?` texto hasta 254 cuando exista finalidad/consentimiento. No exige crear usuario ni datos oficiales inventados |
| Asiento.estado_pago | PENDING o PAID; PAID exige fecha_pago e importe cobrado/pagado coherente. Pagos posteriores calculan `paid_amount_mxn` y `outstanding_amount_mxn` de solo lectura; no se pueden forzar con PATCH |
| `versiones_origen` | Array de `animal_id!`: UUID y `version!`: entero positivo; exactamente los animales del traslado, una vez cada uno |
| `folios_destino` | Array de `animal_id!` y `folio!`; exactamente los aceptados en el lote atómico, sin asignar folios a animales ajenos |
| `alertas_reconocidas` | Array de `alerta_id!`: UUID y `version!`: entero; el servidor registra actor/instante. [] solo si no hay alertas requeridas. Reconocer no certifica inocuidad |
| Oferta.contacto_autorizado | Objeto `canal!`: PHONE/EMAIL, `valor!`: Teléfono/Email, `consentimiento!`: true. Solo contacto que el dueño puede autorizar; no teléfonos de trabajadores por defecto |
| `photo_ids`, `evidence_ids` | Array de UUID de archivos autorizados, sin repetidos; photo_ids no vacío para publicar. Tipo y vínculo se validan por propósito, no solo por extensión |
| `changes`, `proposed_changes`, `values` de completar faltantes | Array no vacío de `field!` ruta pública, `value!` valor del tipo original, nullable solo donde se permite; no se repite field. Lista blanca según operación; no expresiones, rutas internas o cambios de permisos/propiedad |

Todo objeto anidado aplica el rechazo de campos desconocidos. Las listas de nutrientes, ingredientes y cambios admiten hasta 1,000 elementos como límite técnico de solicitud; relaciones entre animales siguen el máximo 5,000 y la selección de copias respeta también ADR-007. Un documento con más filas se intercambia por el flujo XLSX de 9.2, no saltándose sus validaciones. Ningún límite técnico convierte el número de elementos en capacidad medida ni en restricción biológica.

#### 1.6.2.F Respuestas de lectura y campos calculados

Estos nombres concretan las descripciones de respuesta anteriores. BaseRecurso contiene `id`: UUID, `version`: entero, `created_at`/`updated_at`: Instante de solo lectura. Cada objeto agrega los campos de su tipo; no replica columnas internas, secretos o relaciones sin permiso. Una respuesta puede omitir un bloque protegido completo; si se incluye, sus campos obligatorios se mantienen. Listas de registros usan el envoltorio/paginación común, no repiten `success` dentro de cada elemento.

| Tipo de respuesta | Campos públicos y tipos |
|---|---|
| Usuario propio | BaseRecurso, `nombre`: texto, `telefono`/`email`: sus contactos, `phone_verified`/`email_verified`: booleanos, `memberships`: lista Vinculo en me. Usuario mínimo de otro actor: solo id/nombre, sin contactos ni memberships |
| Sesion | `access_token`: cadena opaca, `expires_in`: entero 900, `session_id`: UUID, `user`: Usuario mínimo; `refresh_token` solo en canal móvil autorizado. No devuelve password, hash, secreto TOTP o concesiones históricas como autoridad |
| Desafio | `challenge_id`: UUID, `status`: PENDING/MFA_REQUIRED, `expires_at`: Instante; no destinatario revelador en recuperación pública. El estado no habilita una sesión de negocio |
| Rancho | BaseRecurso, `nombre`, `pais`, `estado`, `municipio`, `localidad`, `ubicacion_descriptiva`, `timezone`; `upp` nullable. Dirección/coordenadas solo con permiso; `affiliation`: objeto mínimo id/association_id/status o null |
| Animal | BaseRecurso, `folio`, `sexo`, `raza_codigo`, `color_codigo`, `fecha_ingreso`, `fecha_nacimiento` nullable, `edad_estimada` nullable con edad_anios/edad_meses/fecha_estimacion, `estado_inventario`, `etapa`, `condicion`, `estado_registro`, `faltantes`: array, `corral_id` nullable, `evidence_ids`: array. Padres y contexto de lactancia se incluyen cuando el campo es consultable; finanzas/cartilla completa son recursos separados |
| Evento/Peso/Sanidad | BaseRecurso, `tipo`: Codigo, `animal_id` o miembros según lote, `fecha_efectiva`, `hora_efectiva` nullable, `responsable_id`, `actor_id`; demás campos de su entrada tipada. No se heredan propiedades clínicas a quien solo puede ver peso |
| Parto | BaseRecurso y FechaEvento, `madre_id`, `gestacion_id` nullable, `nacidos_vivos`/`mortinatos`: enteros no negativos, `crias`: lista Animal permitida, `client_refs`: array de client_ref/animal_id. Conteos calculados de crías, no aceptados como fuente alternativa |
| Solicitud | BaseRecurso, `kind`, `resource_id`, `resource_version`, `proposed_changes`, `motivo`, `evidence_ids`, `status`, `requested_by`: usuario mínimo, `resolved_by`: usuario mínimo nullable, `resolved_at`: Instante nullable, `resolution_reason`: texto nullable. No expone propuesta sensible fuera de permiso |
| Ingrediente/Formula/Perfil | BaseRecurso, campos públicos tipados de entrada, `status`: DRAFT/VALIDATED/INACTIVE, `validated_by`/`validated_at`: UUID/Instante nullable. Estado validado solo por acción profesional, no por contador de campos completos |
| EvaluacionFormula | BaseRecurso, referencias/versiones, `status`: EVALUABLE/NOT_EVALUABLE, `results`: array de nutriente/valor/unidad/base/límites/compliance, `missing_fields`: rutas, `cost_mxn_kg_tco`: PrecioUnitario nullable. compliance es PASS/FAIL/UNKNOWN por condición; UNKNOWN impide afirmar aprobación total |
| Asiento | BaseRecurso y campos de entrada permitidos, `paid_amount_mxn`, `outstanding_amount_mxn`, `period_id`: UUID, `adjusts_entry_id`: UUID nullable; importes solo calculados, no saldo de todo el rancho |
| Pago | BaseRecurso, `entry_id`: UUID, `period_id`: UUID del periodo de fecha_pago determinado por servidor, `fecha_pago`: Fecha, `importe_mxn`: ImporteMXN, `responsable_id`: UUID, `comprobante_id` nullable. No recibe un periodo ajeno elegido libremente por cliente |
| Movimiento | BaseRecurso, `tipo`, `animal_ids`, `origen_ranch_id`, `destino_ranch_id` nullable si externo, `fecha_entrega`, `status`, `folios_destino`, `expires_at` nullable. Precio/contraparte solo con permiso correspondiente; no devuelve finanzas de otro propietario |
| Indicador | `codigo`: Codigo, `valor`: número finito nullable, `unidad`: código publicado, `numerador`/`denominador`: números nullable, `periodo`: fechas/cohorte/corte, `quality`: FINAL/PROVISIONAL/NOT_CALCULABLE, `explanation`: texto nullable, `definition_version`: VersionCatalogo. Falta de denominador no se interpreta como cero |
| Archivo | `id`: UUID, `status`: UPLOADING/AVAILABLE/REJECTED, `content_type`: MIME admitido, `size_bytes`: entero, `sha256`: huella almacenada, `version`: entero; URL solo en acción download con expires_at y no en cada ficha |
| Acuse | `operation_id`: UUID, `status`: CONFIRMED/EVIDENCE_PENDING/UNDER_REVIEW/CONFLICT/REJECTED, `received_at`: Instante, `resource_id`/`resource_version`: UUID/entero nullable. Resultado rechazado añade `error`: objeto Code/Message/Details de ADR-002 en consulta del acuse; la entrega fallida mantiene error en su envoltorio |
| Importacion | BaseRecurso, `status`: SIMULATED/CONFIRMED, `template_version`: VersionCatalogo, `total_units`, `valid_units`, `rejected_units`, `review_units`: enteros; unidades consultables por su ruta. Unidad incluye id, sheet, row_numbers, status, errors y receipt nullable. Confirmar agrega `results`: array de unit_id/status/errors/receipt; no mezcla media unidad |
| ResultadoResolucion | `request`: Solicitud resuelta y `resource`: objeto tipado del recurso afectado o null cuando no se aplica cambio. Resolver correcciones usa este contenedor; el acuse referencia la Solicitud, no sustituye la versión del recurso corregido |
| ManifiestoDescarga | `download_id`, `schema_version`, `ranch_id`, `as_of`, `authorization_id`, `offline_expires_at`, `selection`, `coverage`, `counts`, `size_bytes`, `parts`, `files` de ADR-007. Campos de identidad/fecha/tamaño usan los tipos comunes; selección no es permiso |

**Contadores de importación.** En una simulación, valid/rejected/review describen la clasificación de todas las unidades y suman total_units. En una confirmación describen el resultado durable del conjunto seleccionado y suman total_units de esa selección; units/ permite consultar también las no seleccionadas sin confundirlas con aplicadas. results tiene exactamente una entrada por unit_id seleccionado, sin repetidos, con status CONFIRMED/UNDER_REVIEW/REJECTED y su acuse cuando existe. errors usa la lista estructurada de ADR-002, [] si no hay incidencias. Un resumen CONFIRMED de la petición no afirma que cada unidad haya sido admitida.

**Estados de inventario.** `ACTIVE`, `TRANSFER_PENDING`, `EXITED`, `MISSING`, `DEAD`, `SLAUGHTERED`, `ANNULLED` corresponden a 5.3; EXITED incluye motivo venta/transferencia/donación conservado en el movimiento. El historial conserva estados anteriores. Estado de traslado: DRAFT/PENDING_ACCEPTANCE/ACCEPTED/REJECTED/CANCELLED/EXPIRED. Estado de finanzas por periodo: DRAFT/PREPARED/CLOSED. La interfaz traduce etiquetas sin transformar un estado desconocido en uno activo.

#### 1.6.2.G Transporte, catálogos y condiciones cruzadas

- **Paginación:** page/page_size enteros de ADR-003, orden como cadena de un campo permitido. total_items/total_pages/page/page_size son enteros y has_next/has_previous booleanos. Un filtro omitido no se convierte en cadena vacía ni null literal en URL.
- **Catálogos:** cada elemento contiene `codigo`, `nombre`, `version`, `activo`, `valid_from` y `valid_until` nullable. Se entrega su tipo (`kind`) y versión de catálogo. Se preservan los valores históricos aunque deje de estar activo para nuevas capturas. Un perfil de permisos conserva su código y versión publicados.
- **Unidad de salud:** el catálogo especifica vía, dosis y compatibilidades de producto; no se agrega un valor libre que permita evitar validación clínica. Nutriente/base/unidad se comparan como combinación, no solo por nombre de nutriente.
- **Fechas dependientes:** fechas de ingreso, muerte y medición se validan con nacimiento exacto o estimado sin inventar certeza; dudas que ya requieren revisión conservan esa ruta. Inicio/fin, mínimo/máximo y fecha de pago/estado se validan juntos. Los eventos protegidos no se aceptan solo porque sus tipos primitivos sean correctos.
- **Permisos y cambios:** una lista vacía de permisos los retira donde el actor pueda hacerlo; un perfil más amplio no concede automáticamente su lista máxima. La identidad y permisos del cuerpo nunca sustituyen sesión/vínculo vigente.
- **Provisionalidad:** dato obligatorio para ficha completa puede omitirse solo en el flujo que permite provisional con un Faltante; no vuelve opcional el mismo dato al crear una medición o confirmar un pago. La calidad final siempre la calcula el servidor.
- **Copia offline:** `parts` enumera `part_number` entero desde 1, `record_count`, `size_bytes`, `sha256`; `files` enumera file_id/version/size_bytes/sha256. `coverage` contiene por sección selección y estado COMPLETE/PARTIAL; `selection` solo tiene sections, animal_ids, lote_ids e include_photos. Un paquete de selección completa puede seguir siendo parcial respecto de todo el rancho.
- **Reloj offline:** `monotonic_elapsed_ms` es EnteroNoNegativo nullable, `boot_context_id` UUID nullable y `time_confidence` es CONTRASTABLE/UNCERTAIN; server_reference_at y declared_at son Instante nullable. Su presencia no prueba integridad del cliente; se contrasta con autorización e incertidumbre de 4.3.

**Catálogos y filtros de estado.** catalogs/ admite kind de SEX/BREED/COLOR/WEIGHT_MILESTONE/HEALTH_PRODUCT_TYPE/ADMINISTRATION_ROUTE/DOSE_UNIT/NUTRIENT/FINANCE_CATEGORY/SECTION; cada respuesta enumera los valores aplicables con la estructura anterior. status es siempre el enum del recurso consultado, no un enum global que mezcle todos los estados. affiliation_status admite PENDING/ACTIVE/REJECTED/WITHDRAWAL_PENDING/ENDED; direction de transferencias admite INCOMING/OUTGOING. La etiqueta visible permanece en español. Las rutas no aceptan inventar kind o status no publicado por el catálogo/esquema correspondiente.

**Comprobaciones documentales mínimas.** Campo opcional omitido frente a null y cero; contraseña con espacios; teléfono con ceros; un código no reconocido; lista vacía frente a ausencia; cría con faltante explícito frente a medición sin peso; dos referencias de progenitor incompatibles; precio gratuito frente a precio desconocido; pago pendiente frente a liquidado; y campo de solo lectura enviado desde el cliente. Los ejemplos de entrada deben cumplir estas tablas y los errores deben señalar rutas públicas de ADR-002. Ejecutar esas comprobaciones en software sigue pendiente de implementación.

**Referencias de formato consultadas el 17 de noviembre de 2026.** [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html) define UUID y su versión 4; [ITU-T E.164](https://www.itu.int/rec/T-REC-E.164-202602-I/en) respalda el máximo de dígitos del número internacional. Las longitudes y reglas restantes de estas tablas son decisiones de diseño OviApp; no se presentan como obligaciones del Excel ni límites clínicos.

### 1.6.3 Cuentas, autenticación y catálogos — RF-01/04

| Método y ruta relativa | Actor/fase | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| POST `auth/register/` | Público; Posterior para verificación real | `nombre!`, `telefono!`, `email!`, `password!`, `privacy_notice_version!`, `privacy_accepted!: true` | 201 Usuario sin sesión de negocio hasta completar verificaciones exigidas; no acepta perfil ni permisos |
| POST `auth/login/` | Público; Base con cuentas ficticias | `identifier!`, `password!`, `client_type!`: `WEB`/`MOBILE`, `device_id!`, `device_name?` | 200 Sesion o 202 desafío MFA; canal de credenciales según ADR-004; MFA solo Posterior |
| POST `auth/refresh/` | Renovación válida; Base | `refresh_token!` móvil o cookie web, nunca ambos canales contradictorios | 200 Sesion renovada; límite absoluto, rotación y reutilización de ADR-004 |
| POST `auth/logout/` | Cuenta de la sesión; Base | Sin datos si acceso identifica sesión; `refresh_token?` móvil si se usa ese canal | 204; revoca la sesión y limpia cookie, sin borrar cola |
| POST `auth/logout-all/` | Cuenta, autenticación reciente; Base | Sin datos | 204; revoca todas sus sesiones; no permite seleccionar otra cuenta |
| GET `auth/me/` | Cuenta; Base | Sin filtros | 200 Usuario y vínculos disponibles, sin expedientes completos |
| PATCH `auth/me/` | Cuenta; Base | `nombre!` y `base_version!` | 200 Usuario; no cambia contactos, password o rol por esta ruta |
| POST `auth/reauthenticate/` | Cuenta; Base/Posterior MFA | `password!`, `totp_code?` cuando sea obligatorio | 200 `authenticated_at`, `valid_until`; no extiende sesión absoluta |
| POST `auth/phone-verifications/` | Cuenta en verificación; Posterior | `telefono!` | 202 desafío de verificación, sin verificar por el envío |
| POST `auth/email-verifications/` | Cuenta en verificación; Posterior | `email!` | 202 desafío; límites de 2.5 |
| POST `auth/verifications/{challenge_id}/confirm/` | Cuenta destinataria; Posterior | `code!` | 200 resultado seguro; un uso y mismo propósito/destinatario |
| POST `auth/mfa/enrollments/` | Cuenta con identidad comprobada; Posterior | Sin datos | 201 preparación TOTP restringida, secreto solo durante enrolamiento y sin acceso de negocio |
| POST `auth/mfa/enrollments/{id}/confirm/` | Misma cuenta; Posterior | `code!` | 200 confirmación y códigos de recuperación mostrados una vez |
| POST `auth/mfa/verify/` | Desafío de acceso; Posterior | `challenge_id!`, `code!` | 200 Sesion al completar MFA; no acepta desafíos de recuperación como login |
| POST `auth/recovery-requests/` | Público; Posterior | `identifier!` | 202 genérico exista o no cuenta; no da datos sobre el canal de destino |
| POST `auth/recovery-requests/{id}/complete/` | Titular con desafío; Posterior | `code!`, `new_password!`, `recovery_code?` según caso | 200 recuperación completada, sin auto-login; revoca sesiones y secretos anteriores |
| POST `auth/contact-changes/` | Cuenta con reautenticación/MFA; Posterior | `kind!`: `PHONE`/`EMAIL`, `new_value!` | 202 desafío; no cambia inmediatamente el contacto |
| POST `auth/password-changes/` | Cuenta con reautenticación/MFA; Posterior | `current_password!`, `new_password!` | 200 cambio; revoca sesiones y exige nuevo acceso, conservando pendientes |
| GET `catalogs/` | Cuenta; Base | `kind?`, `version?`; sin paginación, catálogo central acotado | 200 códigos, etiquetas, versión, vigencia y unidades; razas/colores no editables por campo |
| GET `permission-profiles/` | Cuenta; Base | Sin filtros; lista acotada | 200 seis perfiles versionados y límites consultables, no concesión automática |

Las operaciones `auth/` no reciben `operation_id` de negocio ni se guardan sus secretos en acuses. `device_id` identifica la instalación mediante UUID, pero no autentica por sí mismo. Confirmar cambios de contacto usa el desafío de verificación ligado a esa solicitud; no se permite verificar un valor distinto. La inscripción de usuarios ficticios se prepara para ensayo, no mediante un endpoint público que omita verificaciones. Operación/soporte administra versiones de perfiles y casos de identidad fuera de las rutas de negocio; no se expone un endpoint de superusuario para clientes.

### 1.6.4 Ranchos, personas y asociaciones — RF-02/03/04

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| GET `ranches/` | Cuenta | `nombre?`, `affiliation_status?` | 200 Lista Rancho accesible; no directorio de todos los productores |
| POST `ranches/` | Cuenta habilitada | `nombre!`, `pais!`, `estado!`, `municipio!`, `localidad!`, `ubicacion_descriptiva!`, `timezone!`; `upp?`, `direccion?`, `latitude?`, `longitude?` | 201 Rancho; el servidor asigna al creador como dueño oficial; coordenadas privadas |
| GET `R/` | Consulta de rancho | Sin filtros | 200 Rancho, datos según ámbito |
| PATCH `R/` | Dueño | Campos de creación que se modifican; motivo para cambios de zona | 200 Rancho; no cambia dueño/afiliación ni cortes cerrados |
| GET `R/members/` | Dueño; cada persona solo su vínculo por `me` | `profile?`, `status?` | 200 Lista Vinculo; no expone contactos innecesarios |
| PATCH `R/members/{id}/permissions/` | Dueño dentro de sus límites | `permissions!`: lista explícita, Motivo | 200 Vinculo; no amplía perfil ni conserva permisos retirados |
| POST `R/members/{id}/revoke/` | Dueño; solo oficial si codueño | Motivo | 200 Vinculo revocado con fecha; no borra autoría ni cambia propietario automáticamente |
| GET `R/invitations/` | Dueño | `status?` | 200 Lista de invitaciones de ese rancho |
| POST `R/invitations/` | Dueño autorizado a invitar ese perfil | `telefono!`, `profile!`, `permissions!` | 201 invitación Pendiente de 7 días, sin mensajes externos ni búsqueda pública de teléfono |
| POST `R/invitations/{id}/cancel/` | Emisor autorizado | Motivo | 200 invitación; solo Pendiente |
| POST `R/invitations/{id}/resend/` | Dueño autorizado | Sin datos adicionales | 200 invitación con nueva vigencia; solo registro interno, no SMS/correo/WhatsApp |
| GET `invitations/` | Destinatario | `status?` | 200 Lista propia; en versión real teléfono verificado |
| POST `invitations/{id}/accept/` | Destinatario verificado | Sin datos adicionales | 200 Vinculo e invitación; revalida emisor y permisos al aceptar |
| POST `invitations/{id}/reject/` | Destinatario | `motivo?` | 200 invitación Rechazada |
| GET `associations/` | Cuenta | `nombre?` | 200 directorio institucional mínimo, no ranchos afiliados ni miembros privados |
| GET `S/ranches/` | Administrador/técnico con asignación | `nombre?`, `affiliation_status?` | 200 Lista del expediente compartido, sin finanzas o clínica extra |
| GET `S/members/` | Administrador | `profile?`, `status?` | 200 Lista de vínculos institucionales |
| POST `S/member-invitations/` | Administrador | `telefono!`, `profile!`: administrador/técnico/veterinario institucional, `ranch_ids?` | 201 invitación interna institucional; aceptación por `invitations/{id}/accept/` y asignación dentro de límites; no invita al rancho al veterinario |
| PATCH `S/members/{id}/assignments/` | Administrador | `ranch_ids!`, Motivo | 200 Vinculo; solo ranchos dentro del ámbito institucional |
| POST `S/members/{id}/revoke/` | Administrador dentro de sus facultades | Motivo | 200 vínculo revocado; no suspende cuenta global |
| POST `R/affiliations/` | Dueño | `association_id!`, `shared_sections!`, `terms_version!`, `terms_accepted!: true` | 201 Solicitud Pendiente; máximo una afiliación activa, sin acceso veterinario automático |
| GET `R/affiliations/` | Dueño y revisión institucional correspondiente | `status?` | 200 historial de vínculos permitido |
| GET `S/affiliation-requests/` | Administrador/técnico asignado | `status?`, `ranch_id?` | 200 Lista Solicitud |
| POST `S/affiliation-requests/{id}/resolve/` | Revisor asignado | `decision!`: `APPROVE`/`REJECT`, Motivo | 200 resolución y vínculo si aprobado; no autoaprobación |
| POST `R/affiliations/{id}/withdraw/` | Cualquier dueño | Motivo | 202 solicitud de salida; detiene compartición opcional y conserva el plazo de 5 días hábiles |
| POST `S/affiliation-requests/{id}/confirm-withdrawal/` | Administrador/técnico competente | Motivo | 200 salida efectiva; valida que la solicitud sea una baja del vínculo |
| GET `S/archives/{affiliation_id}/` | Revisor con derecho histórico | Sin filtros | 200 expediente congelado permitido; no vista viva del rancho después de salir |

Las solicitudes institucionales incluyen `kind` de alta o baja y su identidad; la respuesta de `withdraw/` informa `withdrawal_request_id`, identidad de la solicitud de baja distinta de `meta.request_id` HTTP, para que la ruta de confirmación pueda referenciarla. El vencimiento automático a cinco días hábiles es una tarea de operación del servidor comprobable, no un requisito de que el cliente pulse confirmar. No se admite eliminar el rancho o sus animales desde esta tabla.

### 1.6.5 Animales, identificación e inventario — RF-05/15/16/20

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| GET `R/animals/` | `animals.view` o expediente institucional | `sexo?`, `raza_codigo?`, `etapa?`, `condicion?`, `corral_id?`, `estado_registro?`, `folio?`, `fecha_corte?` | 200 Lista Animal; paginación/orden de ADR-003, corte efectivo de RF-16 |
| POST `R/animals/` | `animals.create` | AnimalCompra más `motivo_ingreso!`: `PURCHASE`/`DONATION`/`REGULARIZATION` | 201 Animal o 202 revisión histórica; rechaza nacimiento/transferencia por esta ruta. Folio ocupado: 409 `ANIMAL_FOLIO_CONFLICT` |
| GET `A/` | Consulta de ficha y campos | Sin filtros | 200 Animal; no expone por defecto historia clínica/finanzas |
| PATCH `A/` | `animals.edit` y regla vigente | `raza_codigo?`, `color_codigo?`, `observaciones?`; no cambia filiación/folio/muerte ni fuerza flags de completitud | 200 Animal; completar datos de nacimiento sujetos a autorización sigue la ruta de corrección, salvo evidencia adjunta |
| POST `A/folio-corrections/` | Editor habilitado | `folio!`, Motivo | 200 Animal e historial; unicidad, sin cambiar identidad |
| POST `A/completions/` | Editor/capturista habilitado | `values!`: solo faltantes identificados de sexo, raza, color, peso/fecha, nacimiento/estimación o Progenitor; Motivo | 200 ficha completada si edición directa permitida; 201 Solicitud Pendiente si afecta nacimiento institucional protegido. No acepta dar por completa una ficha sin datos/evidencia |
| GET `A/identifiers/` | Consulta de identificación | `tipo?`, `status?` | 200 Lista de identificadores e historia permitida |
| POST `A/identifier-requests/` | Dueño | `tipo!`, `accion!`: alta/rectificación/reposición, `valor_nuevo!`, `emisor?`, Motivo, `evidence_ids?`, `sin_evidencia_motivo?` | 201 Solicitud; oficial/institucional requiere técnico competente, manejo interno independiente dueño |
| POST `R/identifier-requests/{id}/resolve/` | Revisor competente según identificador | `decision!`, Motivo | 200 Solicitud/identificador; retira el anterior sin destruirlo |
| GET `A/genealogy/` | Consulta de ficha | Sin filtros; profundidad fija 3 generaciones | 200 nodos, vínculos y certeza permitidos; desconocido distinto de externo; sin datos privados del rancho de ancestros |
| POST `R/external-ancestors/` | Editor de filiación habilitado | `nombre_o_identificador!`, `emisor?`, `folio?`, `sexo!`, `evidence_ids?` | 201 referencia externa; no crea animal activo ni acceso a otro rancho |
| GET `A/history/` | Consulta de ficha y campos | `tipo?`, `fecha_desde?`, `fecha_hasta?` | 200 Lista auditable filtrada por campos; sin edición o borrado |
| GET `R/inventory/` | Consulta inventario | Filtros de animales y `fecha_corte?` | 200 conteos por dimensión, corte y consulta equivalente; no suma provisionales rechazados/duplicados |
| GET `R/corrals/` | Consulta de ubicación | `status?` | 200 Lista corral: id/nombre/estado/version |
| POST `R/corrals/` | Dueño | `nombre!` | 201 corral |
| PATCH `R/corrals/{id}/` | Dueño | `nombre?`, `activo?` | 200 corral; desactivar con animales asignados exige reubicación explícita |
| POST `A/corral-assignments/` | Permiso de ubicación | `corral_id!` nullable, FechaEvento | 200 Animal con corral actual; no inventa un historial general de movimientos de corral |
| GET `R/alerts/` | Miembro destinatario autorizado | `tipo?`, `status?`, `animal_id?` | 200 Lista de avisos de destete/evidencia/revisión; sin información ajena |
| POST `R/alerts/{id}/acknowledge/` | Destinatario | `silenciar?` | 200 aviso reconocido; no registra un destete o tratamiento ficticio |

Una regularización no permite saltarse revisión de eventos históricos afiliados. `condicion` en filtros se limita al código de condición reproductiva, con enum de 5.3 en el esquema, y no mezcla sanidad, etapa o estado de inventario. Las fichas completas aplican los campos exigidos por 5.1 aunque la entrada permita desconocidos para conservar provisionalidad. RF-12 no tiene endpoint: QR sigue fuera de la versión.

### 1.6.6 Reproducción, partos y correcciones — RF-06/07/19

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| GET `R/breeding-events/` | Consulta reproducción | `madre_id?`, `fecha_desde?`, `fecha_hasta?` | 200 Lista Evento de empadre/monta |
| POST `R/breeding-events/` | `reproduction.capture` | `madre_ids!`, `semental_ids!`, `fecha_inicio!`, `fecha_fin?`, `responsable_id!`, `certeza!`, `evidence_ids?` | 201 Evento con miembros exactos; no declara gestación por sí mismo |
| GET `A/pregnancies/` | Consulta reproducción | `status?` | 200 Lista gestación; no sustituye evaluaciones profesionales |
| POST `A/pregnancies/` | Veterinario competente habilitado | `breeding_event_id?`, `fecha_diagnostico!`, `responsable_id!`, `resultado!`, `observaciones?`, `evidence_ids?` | 201 Evento de diagnóstico; fecha/certeza separadas del empadre |
| POST `A/pregnancy-losses/` | Captura habilitada; valoración por veterinario | FechaEvento, `gestacion_id!`, `motivo?`, `valoracion_profesional_id?` | 201 Evento o revisión por falta de certeza; no crea crías nacidas ni las suma a mortalidad de vivos |
| POST `A/birth-reservations/` | Captura de parto | Sin datos adicionales | 201 reserva con `id`, `expires_at`, `heartbeat_seconds: 10`; 409 `STATE_CONFLICT` si otra reserva vigente |
| POST `A/birth-reservations/{id}/heartbeat/` | Misma cuenta/dispositivo poseedor | Identidad de reserva; sin versión de ficha | 200 reserva, vence a 30 s del latido confirmado; no reactiva una reserva expirada |
| DELETE `A/birth-reservations/{id}/` | Poseedor | Sin datos adicionales | 204; libera solo esa reserva, nunca borra un parto |
| GET `R/births/` | Consulta reproducción | `madre_id?`, `fecha_desde?`, `fecha_hasta?`, `status?` | 200 Lista Parto |
| POST `R/births/` | `reproduction.capture` | Parto; `reservation_id?` en línea | 201 Parto y crías atómicos; 202 `UNDER_REVIEW` ante posible duplicado/excepción institucional; foto pendiente no duplica el alta |
| GET `R/births/{id}/` | Consulta del evento/campos | Sin filtros | 200 Parto e historial permitido; no cambia el padre usando el semental actual |
| POST `R/births/{id}/corrections/` | Dueño/trabajador corrector habilitado | `changes!`, Motivo, `evidence_ids?`, `sin_evidencia_motivo?` | 200 Parto corregido si edición directa permitida; 409 `STATE_CONFLICT` si exige solicitud institucional |
| GET `R/correction-requests/` | Solicitante/revisor con ámbito | `status?`, `kind?`, `animal_id?` | 200 Lista Solicitud |
| POST `R/correction-requests/` | `corrections.request` | `kind!`, `resource_id!`, `resource_version!`, `proposed_changes!`, Motivo, `evidence_ids?`, `sin_evidencia_motivo?`, `previous_request_id?` | 201 Solicitud Pendiente en línea; no aplica cambios ni entra en cola offline |
| GET `R/correction-requests/{id}/` | Solicitante/revisor autorizado | Sin filtros | 200 Solicitud con versiones comparables |
| POST `R/correction-requests/{id}/cancel/` | Solicitante | Motivo | 200 Solicitud Cancelada, solo Pendiente |
| GET `S/correction-requests/` | Administrador/técnico asignado | `status?`, `ranch_id?`, `kind?` | 200 Lista institucional; no expedientes fuera de asignación |
| POST `R/correction-requests/{id}/resolve/` | Autoridad competente, distinta del solicitante si institucional | `decision!`: `APPROVE`/`REJECT`, `resource_version!`, Motivo | 200 ResultadoResolucion; aplica decisión y cambio juntos; 409 si cambió recurso; nunca reabre resueltas |
| GET `R/duplicate-reviews/` | Dueño independiente o revisor institucional | `status?` | 200 Lista de capturas sospechosas sin nuevas crías en inventario |
| POST `R/duplicate-reviews/{id}/resolve/` | Autoridad de 3.5 | `decision!`: `LINK_DUPLICATE`/`ADMIT_DISTINCT`, `first_resource_version!`, Motivo | 200 resolución y acuse actualizado; no borra primer parto ni incorpora dos veces el segundo |

`changes` y `proposed_changes` no son JSON libre: para `BIRTH_CORRECTION` admiten fecha/hora, gestación, padre/certidumbre y datos de crías identificadas; `ANIMAL_ANNULMENT` exige ficha exacta y comprobación de descendencia/eventos; `ANIMAL_CONSOLIDATION` exige identidad canónica, identidad duplicada y versiones; `DEATH_CORRECTION`/`DEATH_ANNULMENT` se limitan al evento de muerte. Se validan por tipo con 3.4/7.2. Reducir el número de crías ya registradas enumera las fichas erróneas; no borra animales por disminuir un contador. Una filiación individual protegida usa el mismo trámite y conserva genealogía. Solicitudes independientes que necesiten autorización de dueño se resuelven bajo ese ámbito; la ruta no concede facultad institucional al dueño.

La reserva es un recurso temporal con identidad e idempotencia; los latidos y liberación no requieren `base_version` del animal ni operación persistente nueva cada diez segundos, pero sí comprobar propietario de la reserva. La confirmación de parto en línea comprueba la reserva si se emitió; offline no exige un token de reserva central imposible de obtener sin red y aplica detección de duplicados al sincronizar.

### 1.6.7 Pesos, sanidad, destete y evaluación — RF-08/11/15

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| GET `A/weights/` | Consulta pesos | `hito?`, `fecha_desde?`, `fecha_hasta?` | 200 Lista Evento/Peso, sin interpolar hitos |
| POST `A/weights/` | `weights.capture` | Peso | 201 Evento; valida animal y fecha, no cambia nacimiento o aptitud |
| POST `A/weights/{id}/corrections/` | Corrector de medición habilitado | `peso_kg?`, `fecha_efectiva?`, Motivo | 200 evento versionado con anterior conservado |
| GET `health-products/` | Veterinario y usuarios que pueden capturar/consultar sanidad | `tipo?`, `nombre?`, `status?` | 200 Lista de definiciones públicas de producto, no tratamientos privados |
| POST `health-products/` | Veterinario autorizado | `nombre!`, `tipo!`, `unidad!`; `principio_activo?`, `concentracion?`, `via?`, `fabricante?`, `fuente?` | 201 producto versionado; no comparte pacientes ni receta automáticamente |
| PATCH `health-products/{id}/` | Veterinario autor/editor habilitado | Datos administrativos del producto o `activo?` | 200 versión nueva; aplicaciones históricas mantienen la suya |
| GET `A/treatments/` | Consulta sanitaria | `producto_id?`, `fecha_desde?`, `fecha_hasta?` | 200 Lista Evento/Sanidad con campos clínicos autorizados |
| POST `A/treatments/` | `health.capture` | Sanidad | 201 Evento; no concede diagnóstico/prescripción al trabajador |
| POST `R/treatment-batches/` | Captura sanitaria habilitada | Sanidad, `animal_ids!`, `excluded_animal_ids?` con motivos | 201 lote con miembros efectivamente incluidos; no se alteran por modificar luego el corral |
| GET `R/treatment-batches/{id}/` | Consulta sanitaria | Sin filtros | 200 lote, incluidos/excluidos y resultados |
| POST `A/treatments/{id}/corrections/` | `health.edit`, campos profesionales solo veterinario | Campos corregidos de Sanidad y Motivo | 200 versión e historial; no reescribe silenciosamente aplicación |
| POST `A/isolations/` | `isolation.manage` | FechaEvento, Motivo | 201 Evento; sin campo de fotografía |
| POST `A/reintegrations/` | `isolation.manage` | FechaEvento, Motivo | 201 Evento; mantiene alertas y discrepancias profesionales |
| GET `A/reproductive-evaluations/` | Consulta clínica habilitada | `fecha_desde?`, `fecha_hasta?` | 200 Lista de evaluaciones permitidas |
| POST `A/reproductive-evaluations/` | Veterinario competente | FechaEvento, `resultado!`: enum de aptitud de 1.6.2, `protocolo_ref!`, `observaciones!`, `mediciones?`, `evidence_ids?`, `proxima_revision?` | 201 evaluación; no deduce aptitud por edad o perímetro |
| GET `R/weaning-settings/` | Consulta de configuración | Sin filtros | 200 `dias_referencia`, versión y fecha; inicial 75 |
| POST `R/weaning-settings/previews/` | `weaning.configure` | `dias_referencia!`, `aplicar_existentes!`, Motivo | 201 vista previa con id, versiones y crías afectadas; no cambia fechas |
| POST `R/weaning-settings/apply/` | `weaning.configure` | `preview_id!`, `preview_version!` | 200 configuración; revalida afectadas y confirma explícitamente existentes; no cambia destetes realizados |
| GET `R/weanings/` | Consulta destetes | `animal_id?`, `fecha_desde?`, `fecha_hasta?` | 200 Lista Evento |
| POST `R/weanings/` | `weaning.capture` | FechaEvento, `crias!`: animal/versión, peso conocido o motivo de falta, corral destino nullable | 201 evento y crías realmente destetadas; madre solo finaliza ciclo al completar las activas |

Los esquemas de muerte/aislamiento/reintegración rechazan la propiedad de foto; no se exige evidencia visual inexistente. La carga de archivos de otros tipos no convierte esos formularios en capturas con fotografía. En un lote sanitario se rechaza referencia ajena antes de aplicar; una exclusión se muestra en el resultado y no se presenta como aplicada. Las dosis y retiros tienen las unidades de 6.1, y no se convierte mg a mL sin concentración validada.

### 1.6.8 Nutrición y fórmulas — RF-09

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| GET `R/ingredients/` | `nutrition.view` | `nombre?`, `status?` | 200 Lista Ingrediente/versiones aplicables |
| POST `R/ingredients/` | `nutrition.manage` | Ingrediente | 201 versión de ingrediente, análisis no validado se identifica |
| POST `R/ingredients/{id}/versions/` | `nutrition.manage` | Ingrediente y Motivo | 201 nueva versión; no sobrescribe precios/análisis usados |
| GET `R/nutrition-profiles/` | Consulta nutricional | `categoria?`, `status?` | 200 Lista PerfilNutricional |
| POST `R/nutrition-profiles/` | Veterinario/asesor competente reconocido | PerfilNutricional | 201 perfil en borrador; no aprueba profesionalmente por crearlo |
| POST `R/nutrition-profiles/{id}/validate/` | `nutrition.validate` competente | `evidence_ids!`, Motivo | 200 perfil validado si límites, fuentes y ámbito completos |
| GET `R/formulas/` | `nutrition.view` | `nombre?`, `status?`, `perfil_id?` | 200 Lista Formula |
| POST `R/formulas/` | `nutrition.manage` | Formula | 201 borrador; rechaza suma fuera de tolerancia |
| GET `R/formulas/{id}/` | Consulta nutrición | `version?` | 200 Formula y estado de evaluación |
| POST `R/formulas/{id}/versions/` | `nutrition.manage` | Formula y Motivo | 201 nueva versión; no edita versión validada |
| POST `R/formula-evaluations/` | Consulta/cálculo nutricional autorizado | `formula_id!`, `formula_version!`, `perfil_id!`, `perfil_version!`, `sustituciones?`: ingrediente/version/fracción | 201 evaluación aritmética con versión, costo, incumplimientos o No evaluable; no aprobación clínica |
| POST `R/formulas/{id}/validate/` | Veterinario/asesor competente con `nutrition.validate` | `evaluation_id!`, `evaluation_version!`, `evidence_ids!`, Motivo | 200 versión validada; exige evaluar todos los límites del perfil vigente |
| GET `A/diet-assignments/` | Consulta nutricional | `status?`, `fecha_desde?`, `fecha_hasta?` | 200 Lista asignaciones y pendientes de reevaluación |
| POST `A/diet-assignments/` | Perfil autorizado para esa asignación | `formula_id!`, `formula_version!`, `cantidad_diaria_kg!`, `fecha_inicio!`, `fecha_fin?`, Motivo | 201 asignación; valida etapa/condición y no suma perfiles incompatibles |

La conservación local de un borrador de dieta no permite validar o publicar sin conexión. Un trabajador solo consulta/captura lo concedido y no obtiene validación profesional por disponer de estos endpoints. No se agrega una fórmula automática de proyección basada en F-11 ni un algoritmo que recomiende alimento sin perfil suficiente.

### 1.6.9 Bajas, salidas y transferencias — RF-17 y RF-05/16

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| GET `A/deaths/` | Consulta historial | Sin filtros adicionales | 200 Lista Evento de muerte, incluidas anuladas marcadas |
| POST `A/deaths/` | Permiso de captura de muerte | FechaEvento, `causa?` nullable para pendiente | 201 muerte; sin foto, fuera de inventario vivo desde fecha efectiva |
| POST `A/deaths/{id}/corrections/` | Dueño/corrector independiente | `fecha_efectiva?`, `causa?`, Motivo | 200 evento corregido; en afiliado exige correction-request, 409 si intenta evitarlo |
| POST `A/deaths/{id}/annul/` | Autoridad independiente habilitada | Motivo | 200 anulación única y situación previa válida; afiliado usa resolución institucional; conflicto ante salida posterior incompatible |
| POST `R/external-exits/` | Dueño confirmador; captura factual habilitada según tipo | FechaEvento, `animal_ids!`, `versiones_origen!`, `tipo!`: venta externa/donación/sacrificio, Motivo, `destinatario_externo?`, `importe_mxn?`, `evidence_ids?`, `alertas_reconocidas?` | 201 Movimiento; sin crear cuenta o aceptación ficticia; sacrificio no exige foto |
| POST `A/missing-reports/` | Captura habilitada | FechaEvento, Motivo | 201 extravío reportado, separado de muerte |
| POST `A/missing-reports/{id}/resolve/` | Corrector habilitado | `decision!`: `RECOVERED`/`CLOSED`, FechaEvento, Motivo | 200 Evento; cierre no declara muerte automática |
| GET `R/transfers/` | Dueño/miembro con consulta de movimientos | `direction?`: entrada/salida, `status?` | 200 Lista Movimiento sin finanzas ajenas |
| POST `R/transfers/` | `movements.prepare` | Traslado | 201 borrador, no cambia propiedad ni inventario |
| GET `R/transfers/{id}/` | Parte autorizada | Sin filtros | 200 Movimiento, propuesta y advertencias |
| POST `R/transfers/{id}/confirm/` | Dueño origen con `movements.confirm` | `versiones_origen!`, `alertas_reconocidas!` | 200 propuesta Pendiente de aceptación con vencimiento; no saca animales |
| POST `R/transfers/{id}/cancel/` | Dueño origen antes de aceptar | Motivo | 200 Cancelada; solo borrador/pendiente |
| POST `R/transfers/{id}/accept/` | Dueño destino | `folios_destino!`: animal/folio, `fecha_entrega!`, `alertas_reconocidas!`, `versiones_origen!` | 200 Aceptada con periodos/folios e identidades conservadas; lote atómico; folio ocupado 409 |
| POST `R/transfers/{id}/reject/` | Dueño destino | Motivo | 200 Rechazada; no cambia pertenencia |
| POST `R/movement-corrections/` | Autoridad del movimiento | `movement_id!`, `movement_version!`, `proposed_changes!`, Motivo, `evidence_ids?` | 201 Solicitud; si ya aceptado bilateral exige confirmación de ambas partes |
| POST `R/movement-corrections/{id}/resolve/` | Parte autorizada que aún debe consentir | `decision!`, `movement_version!`, Motivo | 200 resolución o consentimiento pendiente; no aplica rectificación bilateral con una sola parte |

En rutas de transferencias, `R` puede ser el origen para listar/confirmar/cancelar y el destino para listar/aceptar/rechazar; el servidor valida el papel exacto y que el mismo movimiento involucre ese rancho. Se ofrece a cada parte solo lo compartible, sin descargar la ficha actual del otro rancho. La misma cuenta dueña de ambos conserva los dos actos explícitos y sus versiones. Los traslados se realizan en línea; offline solo conserva borradores. Un hecho de sacrificio se registra por permiso factual conforme a 7.3; no otorga autorización sanitaria. Una venta confirmada puede proponer un asiento, pero no declara cobro sin el registro financiero correspondiente.

### 1.6.10 Finanzas e indicadores — RF-10/18

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| GET `R/financial-entries/` | `finance.view` | `tipo?`, `categoria_codigo?`, `estado_pago?`, `fecha_desde?`, `fecha_hasta?`, `animal_id?` | 200 Lista Asiento; clínica/afiliación no concede consulta |
| POST `R/financial-entries/` | `finance.capture` | Asiento | 201 Asiento; compromisos separados de cobros/pagos, periodo abierto |
| POST `R/financial-entries/{id}/payments/` | `finance.capture` | `fecha_pago!`, `importe_mxn!`, `comprobante_id?` | 201 Pago; periodo abierto de fecha_pago, saldo pendiente no negativo, sin duplicar el asiento. Cada pago conserva importe e identidad; el estado PAID solo se alcanza al liquidar el compromiso y los pagos parciales muestran saldo pendiente |
| POST `R/financial-entries/{id}/adjustments/` | Corrector financiero habilitado | Asiento compensatorio, Motivo | 201 ajuste enlazado; conserva original y cierre; no borra pagos |
| GET `R/financial-periods/` | `finance.view` | `periodo?`: YYYY-MM | 200 Lista periodo con estado, totales y versión |
| POST `R/financial-periods/` | Encargado con `finance.capture` | `periodo!`: YYYY-MM | 201 periodo abierto sin asientos inventados; un periodo ya existente produce 409 `STATE_CONFLICT` y se consulta el actual |
| POST `R/financial-periods/{id}/prepare/` | Encargado financiero | Motivo | 200 preparación con partidas/faltantes; sin cerrar |
| POST `R/financial-periods/{id}/close/` | Dueño con `finance.close` | Motivo | 200 cierre en línea, versión revisada y partidas pendientes visibles |
| POST `R/financial-periods/{id}/reopen/` | Dueño autorizado | Motivo | 200 reapertura versionada; no elimina documento emitido |
| GET `R/indicators/` | Consulta indicadores; financieros solo `finance.view` | `fecha_desde?`, `fecha_hasta?`, `cohorte_id?`, `fecha_corte?`, `codigos?`: lista separada por coma | 200 lista acotada Indicador para el alcance; no mezcla cohortes o denominador cero |
| GET `R/reports/inventory/` | Consulta inventario | Filtros inventario y corte | 200 resumen reconciliable con lista de animales |
| GET `R/reports/cash/` | `finance.view` | `fecha_desde!`, `fecha_hasta!` | 200 cobros/pagos/saldo y compromisos separados, MXN; no utilidad neta |
| GET `R/reports/feed-budget/` | Consulta nutricional y costos autorizados | `formula_id!`, `formula_version!`, `animal_ids!` como UUID separados por coma, `fecha_desde!`, `fecha_hasta!` | 200 presupuesto y supuestos; no consumo observado ni receta profesional |

`codigos` se limita a los indicadores de 8.1, con un código publicado por fórmula; no permite solicitar una expresión SQL. Los periodos mensuales se crean automáticamente al primer asiento o preparación autorizada del mes; `prepare/` requiere un periodo existente y no inventa datos para llenarlo. `fecha_desde/fecha_hasta` no admite orden inverso y el corte no incorpora eventos futuros. El resultado de una razón con denominador cero es `valor: null`, `quality: NOT_CALCULABLE` y explicación, conservando el tipo de ADR-008. Presupuesto usa la fórmula y sus versiones, sin trasladar automáticamente ventas previstas de Excel a ingresos reales.

### 1.6.11 Oferta comercial — RF-21

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| GET `offers/` | Miembro autorizado de la audiencia | `association_id?`, `raza_codigo?`, `sexo?`, `municipio?`, `status?` | 200 Lista Oferta con campos públicos autorizados; no acceso completo al animal |
| GET `offers/{id}/` | Audiencia autorizada o autor | Sin filtros | 200 Oferta y contacto consentido; no realiza pago ni envía mensajes |
| POST `R/offers/` | Dueño o `commercial.prepare` | Oferta | 201 Borrador; no publica por preparar |
| PATCH `R/offers/{id}/` | Preparador habilitado | Campos de Oferta editables mientras Borrador/Pausada | 200 Oferta; no actualiza estado por PATCH ni cambia de animal |
| POST `R/offers/{id}/publish/` | Dueño con `commercial.publish` | `campos_publicos_confirmados!`, `audiencia_confirmada!` | 200 Publicada; comprueba fotos, animal activo y consentimiento |
| POST `R/offers/{id}/pause/` | Dueño/publicador habilitado | Motivo | 200 Pausada |
| POST `R/offers/{id}/reserve/` | Dueño/publicador habilitado | `nota_reserva?` sin datos personales innecesarios | 200 Reservada; no cambia propiedad ni crea cobro |
| POST `R/offers/{id}/close/` | Dueño/publicador habilitado | `motivo_cierre!`, `movement_id?` obligatorio si venta confirmada | 200 Cerrada; no registra una venta inexistente |

Una reserva se deshace pasando expresamente a Pausada con motivo y volviendo a publicar tras validar. El servidor cierra disponibilidad cuando muerte, sacrificio, salida o retiro de permiso la hacen inválida, aunque ningún cliente pulse cerrar. La exposición fuera de asociación sigue la confirmación expresa de 12; no se habilita un catálogo público anónimo de expedientes.

### 1.6.12 Excel, archivos y auditoría — RF-13 y contratos transversales

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| POST `R/imports/` | `data.import` | Multipart: archivo XLSX, `template_version!`, `operation_id!` | 201 simulación con `id`, `version`, unidades válidas, errores y revisiones. No aplica datos; límites 10 MB/5,000 filas/20 MB descomprimidos de 9.2 |
| GET `R/imports/{id}/` | Autor o encargado autorizado | Sin filtros | 200 simulación o resultado confirmado, con conteos y acuses |
| GET `R/imports/{id}/units/` | Encargado autorizado | `status?`, `sheet?` | 200 Lista de unidades: fila o parto indivisible; hoja/fila/campo/código/mensaje |
| POST `R/imports/{id}/confirm/` | `data.import` vigente | `unit_ids!`: selección explícita, `simulation_version!` | 200 informe con resultado de cada unidad; revalida referencias/versiones. Unidades válidas independientes pueden aplicarse aunque otras se rechacen; nunca medio parto |
| POST `R/exports/` | `data.export` por secciones | `sections!`, `fecha_corte!`, `animal_ids?`, `fecha_desde?`, `fecha_hasta?` | 201 exportación preparada con id/manifiesto; corte consistente y fragmentos si supera límites, sin truncamiento |
| GET `R/exports/{id}/` | Autor con permiso actual | Sin filtros | 200 manifiesto: alcance, corte, versiones, archivos, conteos y faltantes |
| POST `R/exports/{id}/download/` | Permiso actual de cada parte | `part_number!` | 200 acceso temporal de máximo 300 s al archivo de exportación; no expone evidencia por URL pública |
| POST `files/` | Captura/evidencia autorizada | Multipart de ADR-006: `file_id!`, `operation_id!`, `resource_id!` o acuse propio, `purpose!`, `sha256!`, `file!` | 201 archivo Disponible o error; una foto no crea animal. Límites y metadatos de ADR-006 |
| GET `files/{file_id}/` | Permiso del registro asociado | Sin filtros | 200 id, tipo, bytes, hash, versión y estado; sin clave AWS o vínculo permanente |
| POST `files/{file_id}/download/` | Consulta/evidencia vigente | Sin datos de negocio | 200 `url`, `expires_at`, `file_id`, versión; no requiere `base_version` ni crea una mutación de ficha |
| GET `R/audit-events/` | Consulta autorizada del hecho/campos | `resource_type?`, `resource_id?`, `fecha_desde?`, `fecha_hasta?` | 200 Lista: acción, actor, fechas, motivo y cambios permitidos; sin secretos o auditoría global de seguridad |

`POST files/` no puede adjuntar una foto al animal incorrecto cambiando `resource_id`: el propósito y acuse deben referir el recurso autorizado. Las referencias de archivos llegan después al registro por el servicio de asociación de ADR-006, sin un PATCH genérico de evidencias protegidas. La confirmación de importación genera identidades de operación estables por origen y unidad; repetir la confirmación no aplica de nuevo las unidades ya recibidas. Si se corrige el archivo se crea otra simulación y se comparan identidades/versiones existentes. La retención del XLSX original de importación es 30 días; la fuente documental F-11 no se trata como una carga operativa ni se borra por ese plazo.

Importación y exportación se preparan de forma síncrona dentro de sus límites en esta primera implementación; la respuesta 201 solo existe cuando el informe/archivo está durable y disponible. Si falla se responde con error seguro y se permite recuperar por operación; no se devuelve un 202 que dependa de un trabajador en segundo plano no definido. La entrega del binario es excepción al envoltorio. Cada parte respeta sus límites, permisos y referencias; exportación de datos no habilita exportar archivos privados de otros ámbitos.

**Plantilla personalizada.** La generación/entrega de plantillas debe aplicar [DOC-005 §9.4](../requerimientos/REGLAS_DE_NEGOCIO.md#plantilla-doc005): contexto precargado por servidor, origen estable ligado a la emisión, Metadatos oculta/protegida y hojas de captura editables. La persona no introduce identificadores técnicos de ese contexto. En simulación y confirmación se contrasta la procedencia y se comprueban sesión, rancho y permisos vigentes; los bloqueos de Excel no son una autorización ni garantizan confidencialidad. El usuario exportador original no sustituye al actor actual. Metadatos incompletos, origen desconocido o discrepancia con el contexto emitido producen 400 `VALIDATION_ERROR`; un recurso fuera del ámbito consultable conserva 404 `NOT_FOUND` y una acción prohibida sobre ámbito visible, 403 `PERMISSION_DENIED`, conforme a ADR-002. No se agrega una ruta supuestamente disponible: el mecanismo de descarga y el almacenamiento del contexto de emisión deben concretarse al implementar este flujo.

### 1.6.13 Sincronización y consulta offline — RF-14

| Método y ruta relativa | Actor | Entrada o filtros | Resultado y regla particular |
|---|---|---|---|
| POST `sync/authorization/` | Cuenta/dispositivo con ámbitos vigentes | `device_id!`, `ranch_ids!`, `sections!` | 201 autorización con id, permisos efectivos, referencia temporal y vencimiento máximo 7 días; el servidor no concede todo lo solicitado automáticamente |
| POST `sync/operations/` | Mismo autor activo; ámbito actual o entrega histórica restringida | Sobre Operacion definido abajo | Estado y `meta.receipt` de ADR-005; 202 revisión no significa aplicado |
| GET `sync/operations/{operation_id}/` | Autor activo de la operación | Sin filtros | 200 Acuse; 404 genérico si inexistente/ajeno; canal restringido omite recursos privados |
| POST `offline/downloads/` | Cuenta/dispositivo y consulta vigente | `operation_id!`, `authorization_id!`, `device_id!`, `ranch_id!`, `sections!`, `animal_ids?`, `lote_ids?`, `include_photos!` | 201 manifiesto de copia preparada; selección explícita y capacidades de ADR-007 |
| GET `offline/downloads/{download_id}/` | Mismo autor/dispositivo y permiso actual | Sin filtros | 200 manifiesto con corte/cobertura/partes/huellas; no renueva vigencia |
| GET `offline/downloads/{download_id}/parts/{part_number}/` | Mismo autor/dispositivo y permiso actual | Parte entera desde 1, solo las publicadas | 200 archivo JSON de parte, sin envoltorio según ADR-007; 404 si parte inexistente, 409 `STATE_CONFLICT` si paquete vencido/inválido |
| POST `offline/downloads/{download_id}/confirm/` | Mismo autor/dispositivo | `operation_id!` | 200 manifiesto confirmado, o 409 si revisión de acceso/copia ya no válida; no prueba por sí solo que el guardado local funcionó |

**Sobre Operacion.** Campos obligatorios `operation_id`, `device_id`, `ranch_id`, `kind`, `resource_id` nullable para alta, `base_version` nullable para alta, `fecha_efectiva`, `authorization_id`, `capture_context` y `payload`. `capture_context` conserva `declared_at`, `server_reference_at`, `monotonic_elapsed_ms`, `boot_context_id` y `time_confidence`; los campos no comprobables pueden ser null y generan revisión cuando la regla depende del tiempo, no una aprobación automática. Los identificadores y permisos de la autorización se contrastan en servidor. `payload` es exactamente el esquema del tipo registrado, sin actor/rancho arbitrarios y sin volver a anidar `operation_id`. Para una escritura nueva de evento independiente `base_version` es null; una modificación usa la versión de su recurso concreto.

| `kind` admitido offline | Operación de negocio equivalente y datos |
|---|---|
| `ANIMAL_CREATE` | Alta no nacida de 1.6.5: AnimalCompra y motivo de ingreso permitido; regularización sigue su revisión |
| `BIRTH_CREATE` | Parto completo de 1.6.6, sin reserva central obligatoria offline |
| `WEIGHT_CREATE` | Peso de 1.6.7 para `resource_id` del animal |
| `TREATMENT_CREATE` | Sanidad factual de 1.6.7; no confirmación profesional |
| `TREATMENT_BATCH_CREATE` | Lote sanitario, miembros exactos y exclusiones de 1.6.7 |
| `WEANING_CREATE` | Destete por crías seleccionadas de 1.6.7 |
| `CORRAL_ASSIGNMENT` | Corral actual con evento y versión del animal |
| `ISOLATION_CREATE` / `REINTEGRATION_CREATE` | FechaEvento y Motivo; permiso específico ya vigente, sin foto |
| `DEATH_CREATE` / `MISSING_REPORT_CREATE` | Evento factual de 1.6.9, sin declarar autorización o corrección institucional |
| `FINANCIAL_ENTRY_CREATE` | Asiento ordinario con permiso financiero vigente; periodo se revalida |

Se rechaza cualquier otro `kind` con 400; no existe un despachador libre por nombre de ruta/modelo. Lo que 4.1 permite solo como borrador permanece local hasta una acción en línea: invitaciones, permisos, afiliación, solicitudes/resoluciones, validación profesional, venta/transferencia, publicación, cierres e importación no entran en este canal. Se conserva la captura con evidencia de tiempo incierto, sin fingir autorización confiable. Cada tipo usa el mismo servicio y registro de idempotencia que su endpoint en línea; la huella se calcula sobre una representación común de la acción de negocio, no sobre la diferencia de URL o de envoltorio de transporte. No se puede crear dos veces por enviar primero a `births/` y luego a `sync/operations/` con la misma operación.

**Consistencia del sobre.** Si fecha_efectiva aparece también en payload, debe coincidir exactamente con la del sobre; una divergencia devuelve 400 VALIDATION_ERROR sin aplicar el hecho. El actor no se acepta como campo editable. En altas de eventos independientes, resource_id identifica el animal/contexto y base_version es null; el acuse identifica el evento nuevo. Las acciones que editan el animal, como CORRAL_ASSIGNMENT, exigen su versión actual. Las claves de captura no se eliminan ni regeneran para obtener una huella distinta al reenviar.

El vencimiento o pérdida de permiso al descargar no se confunde con un error de número de parte. Los paquetes ajenos devuelven 404 antes de informar estado o vencimiento. El dispositivo declarado debe coincidir con la sesión/autorización; conocer un UUID de dispositivo no concede acceso. La preparación de copia no es un nuevo login ni extiende el vencimiento offline. La confirmación referencia el paquete inmutable de la ruta; no necesita reenviar todo el manifiesto ni introduce una parte cero. El cliente verifica las huellas de las partes publicadas antes de pedir confirmación y activar su copia.

### 1.6.14 Ejemplo completo para el primer ejercicio

**Caso:** registrar un peso con permiso en un animal existente. Los UUID son ficticios válidos y el responsable pertenece al ámbito. Cabeceras: `Authorization: Bearer <credencial real de ensayo>` y `Content-Type: application/json`; no se pega una credencial en este documento.

```text
POST /api/v1/ranches/00000000-0000-4000-8000-000000000001/animals/00000000-0000-4000-8000-000000000002/weights/
```

```json
{
  "operation_id": "00000000-0000-4000-8000-000000000003",
  "fecha_efectiva": "2026-11-17",
  "responsable_id": "00000000-0000-4000-8000-000000000004",
  "peso_kg": 24.5
}
```

La respuesta 201, con `X-Request-ID` igual a `meta.request_id`, incluye:

```json
{
  "success": true,
  "data": {
    "id": "00000000-0000-4000-8000-000000000005",
    "version": 1,
    "created_at": "2026-11-17T18:00:00Z",
    "updated_at": "2026-11-17T18:00:00Z",
    "tipo": "WEIGHT",
    "animal_id": "00000000-0000-4000-8000-000000000002",
    "fecha_efectiva": "2026-11-17",
    "hora_efectiva": null,
    "actor_id": "00000000-0000-4000-8000-000000000004",
    "responsable_id": "00000000-0000-4000-8000-000000000004",
    "peso_kg": 24.5
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000006",
    "receipt": {
      "operation_id": "00000000-0000-4000-8000-000000000003",
      "status": "CONFIRMED",
      "received_at": "2026-11-17T18:00:00Z",
      "resource_id": "00000000-0000-4000-8000-000000000005",
      "resource_version": 1
    }
  }
}
```

Si se envía `peso_kg: 0`, devuelve 400 `VALIDATION_ERROR` con incidencia `field: peso_kg`, `code: OUT_OF_RANGE`, mensaje en español y sin crear medición. Si no puede consultar el animal devuelve 404; si puede consultarlo pero carece de captura devuelve 403. Si se repite la operación válida se conserva la medición, cambia el `request_id` y se devuelve su acuse; si cambia el peso con la misma operación devuelve 409 `IDEMPOTENCY_CONFLICT`. La nueva medición no modifica el nacimiento ni convierte el dato en una evaluación reproductiva.

**Ejercicio de parto.** El equipo construye una petición con madre, fecha, responsable y dos Cria con `client_ref` distintos; confirma que el resultado y el acuse referencian un único parto y las dos identidades. Repite la petición y pierde su respuesta de forma controlada: no aparecen cuatro animales. Luego quita el peso de una cría: solo se admite provisional con faltante explícito, no se inventa cero. Finalmente intenta una corrección institucional con PATCH: se rechaza y se usa la solicitud tipada. La aplicación práctica usa los casos A-05, A-06, A-08 y A-12; no se afirma que ya se ejecutaron.

<a id="ejemplos-api"></a>

#### 1.6.14.A Cómo usar los ejemplos de flujos

Los siguientes son escenarios ficticios independientes, no peticiones ejecutadas ni datos profesionales validados. Los identificadores refieren las cuentas/recursos de ensayo descritos en cada caso. Una respuesta de error alternativa utiliza otra operación cuando cambia la intención; reintentar una misma intención conserva su identidad. Todas las respuestas JSON llevan `X-Request-ID` coincidente con `meta.request_id`. La fecha efectiva y la recepción se muestran por separado. No se incluyen contraseñas, tokens reales ni URL privada de un archivo.

**Criterio de lectura.** Primero identificar actor/permiso, luego entrada, después efecto de negocio y finalmente error/reintento. Los resultados solo son válidos si se cumplen las precondiciones. Las versiones y claves de catálogo de ejemplo son parte de los datos de ensayo, no se asume que existan en un servidor aún no implementado.

#### 1.6.14.B Parto con dos crías y foto pendiente

**Precondiciones:** cuenta capturista 4 autorizada en rancho 1; madre 10 y gestación 11 válidas. No hay un parto coincidente ni corte institucional incumplido. El catálogo del ensayo publica `PELIBUEY` y `BLANCO` con sus etiquetas de 5.1. La reserva en línea se obtuvo por la ruta específica; en la entrega offline no se exige reserva central.

`POST /api/v1/ranches/00000000-0000-4000-8000-000000000001/births/`


```json
{
  "operation_id": "00000000-0000-4000-8000-000000000014",
  "madre_id": "00000000-0000-4000-8000-00000000000a",
  "gestacion_id": "00000000-0000-4000-8000-00000000000b",
  "fecha_efectiva": "2026-11-17",
  "responsable_id": "00000000-0000-4000-8000-000000000004",
  "reservation_id": "00000000-0000-4000-8000-00000000000e",
  "crias": [
    {
      "client_ref": "00000000-0000-4000-8000-00000000000c",
      "folio": "CR-001",
      "condicion_nacimiento": "LIVE",
      "sexo": "FEMALE",
      "raza_codigo": "PELIBUEY",
      "color_codigo": "BLANCO",
      "padre": {
        "tipo": "UNKNOWN",
        "certeza": "DECLARED",
        "motivo": "No se dispone de información verificable del padre."
      },
      "peso_nacimiento_kg": 3.2,
      "faltantes": [
        {
          "field": "evidence_ids",
          "motivo": "La fotografía está pendiente de envío por conectividad.",
          "responsable_id": "00000000-0000-4000-8000-000000000004"
        }
      ]
    },
    {
      "client_ref": "00000000-0000-4000-8000-00000000000d",
      "folio": "CR-002",
      "condicion_nacimiento": "LIVE",
      "sexo": "MALE",
      "raza_codigo": "PELIBUEY",
      "color_codigo": "BLANCO",
      "padre": {
        "tipo": "UNKNOWN",
        "certeza": "DECLARED",
        "motivo": "No se dispone de información verificable del padre."
      },
      "peso_nacimiento_kg": 3.4,
      "faltantes": [
        {
          "field": "evidence_ids",
          "motivo": "La fotografía está pendiente de envío por conectividad.",
          "responsable_id": "00000000-0000-4000-8000-000000000004"
        }
      ]
    }
  ],
  "evidence_ids": []
}
```

**HTTP 201:** el parto y ambas fichas quedan guardados; el acuse señala evidencia pendiente. No es necesario esperar a la foto para conservar el hecho.

```json
{
  "success": true,
  "data": {
    "id": "00000000-0000-4000-8000-000000000017",
    "version": 1,
    "created_at": "2026-11-17T18:00:00Z",
    "updated_at": "2026-11-17T18:00:00Z",
    "tipo": "BIRTH",
    "fecha_efectiva": "2026-11-17",
    "hora_efectiva": null,
    "responsable_id": "00000000-0000-4000-8000-000000000004",
    "actor_id": "00000000-0000-4000-8000-000000000004",
    "madre_id": "00000000-0000-4000-8000-00000000000a",
    "gestacion_id": "00000000-0000-4000-8000-00000000000b",
    "nacidos_vivos": 2,
    "mortinatos": 0,
    "crias": [
      {
        "id": "00000000-0000-4000-8000-000000000015",
        "version": 1,
        "created_at": "2026-11-17T18:00:00Z",
        "updated_at": "2026-11-17T18:00:00Z",
        "folio": "CR-001",
        "sexo": "FEMALE",
        "raza_codigo": "PELIBUEY",
        "color_codigo": "BLANCO",
        "fecha_ingreso": "2026-11-17",
        "fecha_nacimiento": "2026-11-17",
        "edad_estimada": null,
        "estado_inventario": "ACTIVE",
        "etapa": "SUCKLING",
        "condicion": "NO_DIAGNOSIS",
        "estado_registro": "EVIDENCE_PENDING",
        "faltantes": [
          {
            "field": "evidence_ids",
            "motivo": "La fotografía está pendiente de envío por conectividad.",
            "responsable_id": "00000000-0000-4000-8000-000000000004",
            "status": "PENDING",
            "recorded_at": "2026-11-17T18:00:00Z",
            "resolved_at": null,
            "resolution_reason": null
          }
        ],
        "corral_id": null,
        "evidence_ids": []
      },
      {
        "id": "00000000-0000-4000-8000-000000000016",
        "version": 1,
        "created_at": "2026-11-17T18:00:00Z",
        "updated_at": "2026-11-17T18:00:00Z",
        "folio": "CR-002",
        "sexo": "MALE",
        "raza_codigo": "PELIBUEY",
        "color_codigo": "BLANCO",
        "fecha_ingreso": "2026-11-17",
        "fecha_nacimiento": "2026-11-17",
        "edad_estimada": null,
        "estado_inventario": "ACTIVE",
        "etapa": "SUCKLING",
        "condicion": "NO_DIAGNOSIS",
        "estado_registro": "EVIDENCE_PENDING",
        "faltantes": [
          {
            "field": "evidence_ids",
            "motivo": "La fotografía está pendiente de envío por conectividad.",
            "responsable_id": "00000000-0000-4000-8000-000000000004",
            "status": "PENDING",
            "recorded_at": "2026-11-17T18:00:00Z",
            "resolved_at": null,
            "resolution_reason": null
          }
        ],
        "corral_id": null,
        "evidence_ids": []
      }
    ],
    "client_refs": [
      {
        "client_ref": "00000000-0000-4000-8000-00000000000c",
        "animal_id": "00000000-0000-4000-8000-000000000015"
      },
      {
        "client_ref": "00000000-0000-4000-8000-00000000000d",
        "animal_id": "00000000-0000-4000-8000-000000000016"
      }
    ]
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000018",
    "receipt": {
      "operation_id": "00000000-0000-4000-8000-000000000014",
      "status": "EVIDENCE_PENDING",
      "received_at": "2026-11-17T18:00:00Z",
      "resource_id": "00000000-0000-4000-8000-000000000017",
      "resource_version": 1
    }
  }
}
```

**Alternativa inválida:** en un ensayo independiente, la segunda cría trae peso 0 y se utiliza operación 25. HTTP 400; no se guarda el parto ni la primera cría de forma parcial.


```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "El peso debe ser mayor que cero.",
    "details": [
      {
        "field": "crias[1].peso_nacimiento_kg",
        "code": "OUT_OF_RANGE",
        "message": "El peso debe ser mayor que cero."
      }
    ]
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-00000000001a",
    "receipt": {
      "operation_id": "00000000-0000-4000-8000-000000000019",
      "status": "REJECTED",
      "received_at": "2026-11-17T18:00:00Z",
      "resource_id": null,
      "resource_version": null
    }
  }
}
```

**Qué comprobar:** repetir operación 20 sin cambios conserva parto 23 y animales 21/22; cargar su foto por files/ completa evidencia de esas fichas. Otro `operation_id` no evita detectar un posible parto duplicado: puede recibirse para revisión sin crear más crías. Un mortinato conserva ficha/historia, pero no se suma al inventario vivo.

#### 1.6.14.C Corrección institucional sin edición directa

**Precondiciones:** nacimiento 23 protegido por afiliación activa y actualmente en versión 4, en un escenario independiente. La cuenta 4 solicita; un técnico distinto, asignado al rancho, revisará. El cambio propuesto afecta fecha del parto y por eso no se aplica como un PATCH de ficha.

`POST /api/v1/ranches/00000000-0000-4000-8000-000000000001/correction-requests/`


```json
{
  "operation_id": "00000000-0000-4000-8000-00000000001e",
  "kind": "BIRTH_CORRECTION",
  "resource_id": "00000000-0000-4000-8000-000000000017",
  "resource_version": 4,
  "proposed_changes": [
    {
      "field": "fecha_efectiva",
      "value": "2026-11-16"
    }
  ],
  "motivo": "Se capturó la fecha de registro en lugar de la fecha real del parto.",
  "evidence_ids": [],
  "sin_evidencia_motivo": "No existe fotografía del hecho; se presenta explicación para revisión."
}
```

**HTTP 201:** se guarda una solicitud; el parto sigue en versión 4 y con su fecha anterior.

```json
{
  "success": true,
  "data": {
    "id": "00000000-0000-4000-8000-00000000001f",
    "version": 1,
    "created_at": "2026-11-17T18:00:00Z",
    "updated_at": "2026-11-17T18:00:00Z",
    "kind": "BIRTH_CORRECTION",
    "resource_id": "00000000-0000-4000-8000-000000000017",
    "resource_version": 4,
    "proposed_changes": [
      {
        "field": "fecha_efectiva",
        "value": "2026-11-16"
      }
    ],
    "motivo": "Se capturó la fecha de registro en lugar de la fecha real del parto.",
    "evidence_ids": [],
    "status": "PENDING",
    "requested_by": {
      "id": "00000000-0000-4000-8000-000000000004",
      "nombre": "Capturista de ensayo"
    },
    "resolved_by": null,
    "resolved_at": null,
    "resolution_reason": null
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000020",
    "receipt": {
      "operation_id": "00000000-0000-4000-8000-00000000001e",
      "status": "CONFIRMED",
      "received_at": "2026-11-17T18:00:00Z",
      "resource_id": "00000000-0000-4000-8000-00000000001f",
      "resource_version": 1
    }
  }
}
```

El acuse CONFIRMED confirma la creación de la solicitud, no su aprobación. Para aprobar, el técnico utiliza `POST R/correction-requests/{id}/resolve/` con:


```json
{
  "operation_id": "00000000-0000-4000-8000-000000000021",
  "base_version": 1,
  "decision": "APPROVE",
  "resource_version": 4,
  "motivo": "Se revisó la propuesta y su explicación dentro del ámbito asignado."
}
```

Si nadie modificó el parto, HTTP 200 devuelve la Solicitud aprobada en versión 2 y el parto corregido en versión 5, dentro del objeto de resolución definido en 1.6.2.F. Resolución y cambio se guardan juntos. Si el parto ya pasó a versión 5 antes de la aprobación, HTTP 409 y no se aplica la propuesta:


```json
{
  "success": false,
  "error": {
    "code": "VERSION_CONFLICT",
    "message": "El registro cambió; revisa su versión actual antes de resolver.",
    "details": [
      {
        "field": "resource_version",
        "code": "INVALID_VALUE",
        "message": "El registro cambió; revisa su versión actual antes de resolver."
      }
    ]
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000022",
    "receipt": {
      "operation_id": "00000000-0000-4000-8000-000000000021",
      "status": "CONFLICT",
      "received_at": "2026-11-17T18:00:00Z",
      "resource_id": null,
      "resource_version": null
    }
  }
}
```

**Qué comprobar:** el solicitante no aprueba su propia solicitud institucional; un veterinario no resuelve por ser veterinario; repetir una resolución confirmada no aplica otra corrección. Si se modifica la propuesta tras conflicto se reevalúa y se confirma otra operación, sin alterar la ya recibida. No se reabre una solicitud resuelta.

#### 1.6.14.D Transferencia entre dos ranchos

**Precondiciones:** traslado 110 Pendiente de aceptación, versión 2; origen 100 y destino 101. Animales 102/103 continúan en el origen, en versiones 5/7. El dueño del origen ya confirmó la propuesta; el actor de esta petición es dueño autorizado del destino. No existen alertas sanitarias que deban reconocerse en este ensayo.

`POST /api/v1/ranches/00000000-0000-4000-8000-000000000065/transfers/00000000-0000-4000-8000-00000000006e/accept/`


```json
{
  "operation_id": "00000000-0000-4000-8000-00000000006f",
  "base_version": 2,
  "folios_destino": [
    {
      "animal_id": "00000000-0000-4000-8000-000000000066",
      "folio": "DEST-001"
    },
    {
      "animal_id": "00000000-0000-4000-8000-000000000067",
      "folio": "DEST-002"
    }
  ],
  "fecha_entrega": "2026-11-17",
  "alertas_reconocidas": [],
  "versiones_origen": [
    {
      "animal_id": "00000000-0000-4000-8000-000000000066",
      "version": 5
    },
    {
      "animal_id": "00000000-0000-4000-8000-000000000067",
      "version": 7
    }
  ]
}
```

**HTTP 200:** cambia la pertenencia de ambos animales una sola vez, conservando sus identidades y los folios anteriores en historia.

```json
{
  "success": true,
  "data": {
    "id": "00000000-0000-4000-8000-00000000006e",
    "version": 3,
    "created_at": "2026-11-16T18:00:00Z",
    "updated_at": "2026-11-17T18:00:00Z",
    "tipo": "TRANSFER",
    "animal_ids": [
      "00000000-0000-4000-8000-000000000066",
      "00000000-0000-4000-8000-000000000067"
    ],
    "origen_ranch_id": "00000000-0000-4000-8000-000000000064",
    "destino_ranch_id": "00000000-0000-4000-8000-000000000065",
    "fecha_entrega": "2026-11-17",
    "status": "ACCEPTED",
    "folios_destino": [
      {
        "animal_id": "00000000-0000-4000-8000-000000000066",
        "folio": "DEST-001"
      },
      {
        "animal_id": "00000000-0000-4000-8000-000000000067",
        "folio": "DEST-002"
      }
    ],
    "expires_at": null
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000070",
    "receipt": {
      "operation_id": "00000000-0000-4000-8000-00000000006f",
      "status": "CONFIRMED",
      "received_at": "2026-11-17T18:00:00Z",
      "resource_id": "00000000-0000-4000-8000-00000000006e",
      "resource_version": 3
    }
  }
}
```

**Alternativa con folio ocupado:** en un escenario independiente, operación 113 propone DEST-001 ya utilizado. HTTP 409; no se transfiere solo el otro animal ni se renombra una ficha existente.


```json
{
  "success": false,
  "error": {
    "code": "ANIMAL_FOLIO_CONFLICT",
    "message": "El folio ya está registrado en el rancho destino.",
    "details": [
      {
        "field": "folios_destino[0].folio",
        "code": "ALREADY_EXISTS",
        "message": "El folio ya está registrado en el rancho destino."
      }
    ]
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000072",
    "receipt": {
      "operation_id": "00000000-0000-4000-8000-000000000071",
      "status": "CONFLICT",
      "received_at": "2026-11-17T18:00:00Z",
      "resource_id": null,
      "resource_version": null
    }
  }
}
```

**Qué comprobar:** un trabajador puede preparar un borrador si tiene permiso, pero no acepta como dueño; la propuesta pendiente no retira animales del origen. Un destino fuera de ámbito produce 404 genérico. El comprador no recibe finanzas ajenas y el vendedor no recibe hechos privados posteriores a la salida. Cambiar los folios tras un conflicto usa nueva operación.

#### 1.6.14.E Importación con unidades independientes

**Datos de ensayo:** un XLSX ficticio de plantilla OviApp v1 contiene tres unidades: peso válido 201, grupo parto/crías inválido 202 y otro peso válido 203. Se describe el contrato; no se afirma que ese archivo de prueba se haya generado o importado. La simulación 200, versión 1, ya informó el error del grupo indivisible.

La carga inicial es `POST R/imports/`, multipart con `operation_id`, `template_version: 1.0` y los bytes XLSX. HTTP 201 devuelve la simulación y no crea animales/pesos. El encargado confirma expresamente las unidades por `POST R/imports/{id}/confirm/`:


```json
{
  "operation_id": "00000000-0000-4000-8000-0000000000cc",
  "base_version": 1,
  "simulation_version": 1,
  "unit_ids": [
    "00000000-0000-4000-8000-0000000000c9",
    "00000000-0000-4000-8000-0000000000ca",
    "00000000-0000-4000-8000-0000000000cb"
  ]
}
```

**HTTP 200:** la petición de confirmar fue procesada y el resultado enumera qué unidades se aplicaron y cuáles no. No anuncia éxito de todas las filas.

```json
{
  "success": true,
  "data": {
    "id": "00000000-0000-4000-8000-0000000000c8",
    "version": 2,
    "created_at": "2026-11-17T18:00:00Z",
    "updated_at": "2026-11-17T18:00:00Z",
    "status": "CONFIRMED",
    "template_version": "1.0",
    "total_units": 3,
    "valid_units": 2,
    "rejected_units": 1,
    "review_units": 0,
    "results": [
      {
        "unit_id": "00000000-0000-4000-8000-0000000000c9",
        "status": "CONFIRMED",
        "errors": [],
        "receipt": {
          "operation_id": "00000000-0000-4000-8000-0000000000cd",
          "status": "CONFIRMED",
          "received_at": "2026-11-17T18:00:00Z",
          "resource_id": "00000000-0000-4000-8000-0000000000d2",
          "resource_version": 1
        }
      },
      {
        "unit_id": "00000000-0000-4000-8000-0000000000ca",
        "status": "REJECTED",
        "errors": [
          {
            "field": "crias[1].peso_nacimiento_kg",
            "code": "OUT_OF_RANGE",
            "message": "El peso debe ser mayor que cero."
          }
        ],
        "receipt": {
          "operation_id": "00000000-0000-4000-8000-0000000000ce",
          "status": "REJECTED",
          "received_at": "2026-11-17T18:00:00Z",
          "resource_id": null,
          "resource_version": null
        }
      },
      {
        "unit_id": "00000000-0000-4000-8000-0000000000cb",
        "status": "CONFIRMED",
        "errors": [],
        "receipt": {
          "operation_id": "00000000-0000-4000-8000-0000000000cf",
          "status": "CONFIRMED",
          "received_at": "2026-11-17T18:00:00Z",
          "resource_id": "00000000-0000-4000-8000-0000000000d3",
          "resource_version": 1
        }
      }
    ]
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-0000000000d0",
    "receipt": {
      "operation_id": "00000000-0000-4000-8000-0000000000cc",
      "status": "CONFIRMED",
      "received_at": "2026-11-17T18:00:00Z",
      "resource_id": "00000000-0000-4000-8000-0000000000c8",
      "resource_version": 2
    }
  }
}
```

**Qué comprobar:** no se guarda ninguna cría del grupo 202. Repetir confirmación devuelve los acuses sin repetir pesos. Si cambió la versión de la simulación, HTTP 409 VERSION_CONFLICT, sin aplicar selección obsoleta. Si el archivo tiene macros, vínculos externos o excede límites, se rechaza antes de crear una simulación utilizable. El informe conserva hoja/fila/campo en las unidades consultables; corregir el XLSX requiere otra simulación, con comparación de identidades ya aplicadas.

#### 1.6.14.F Captura offline, respuesta perdida y acuse

**Precondiciones:** cuenta 4, dispositivo 301 y autorización 300 para el rancho 1; captura dentro de la semana autorizada, con permiso de pesos vigente. Animal 302 existe. Los instantes de ensayo no afirman que un contador enviado por un cliente sea por sí solo prueba confiable; el servidor lo contrasta como exige 4.3.

`POST /api/v1/sync/operations/`


```json
{
  "operation_id": "00000000-0000-4000-8000-00000000012f",
  "device_id": "00000000-0000-4000-8000-00000000012d",
  "ranch_id": "00000000-0000-4000-8000-000000000001",
  "kind": "WEIGHT_CREATE",
  "resource_id": "00000000-0000-4000-8000-00000000012e",
  "base_version": null,
  "fecha_efectiva": "2026-11-17",
  "authorization_id": "00000000-0000-4000-8000-00000000012c",
  "capture_context": {
    "declared_at": "2026-11-17T15:30:00Z",
    "server_reference_at": "2026-11-17T15:00:00Z",
    "monotonic_elapsed_ms": 1800000,
    "boot_context_id": "00000000-0000-4000-8000-000000000131",
    "time_confidence": "CONTRASTABLE"
  },
  "payload": {
    "fecha_efectiva": "2026-11-17",
    "responsable_id": "00000000-0000-4000-8000-000000000004",
    "peso_kg": 24.5
  }
}
```

El servidor guarda la medición 304 y su acuse en la misma transacción; su respuesta inicial sería HTTP 201, pero el teléfono no la recibe. La cola conserva operación 303. Al recuperar red consulta:

`GET /api/v1/sync/operations/00000000-0000-4000-8000-00000000012f/`

**HTTP 200:**


```json
{
  "success": true,
  "data": {
    "operation_id": "00000000-0000-4000-8000-00000000012f",
    "status": "CONFIRMED",
    "received_at": "2026-11-17T18:00:00Z",
    "resource_id": "00000000-0000-4000-8000-000000000130",
    "resource_version": 1
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000132"
  }
}
```

El móvil persiste el acuse y marca la captura Confirmada. No cambia operation_id ni vuelve a dar de alta el peso. Si la consulta falla por red conserva la cola; si responde 404 reenvía el mismo sobre, protegido por la restricción única central. Un 404 no prueba que una entrega anterior no siga en curso.

**Alternativa de reutilización incorrecta:** después del guardado se intenta enviar la operación 303 con peso 28.0. HTTP 409; la medición 304 sigue en 24.5:


```json
{
  "success": false,
  "error": {
    "code": "IDEMPOTENCY_CONFLICT",
    "message": "Esta operación ya fue recibida con otro contenido.",
    "details": [
      {
        "field": null,
        "code": "INVALID_VALUE",
        "message": "Esta operación ya fue recibida con otro contenido."
      }
    ]
  },
  "meta": {
    "request_id": "00000000-0000-4000-8000-000000000133"
  }
}
```

Un error por reutilizar contenido no recibe un acuse nuevo que reemplace el anterior: la consulta de 303 conserva su resultado confirmado. Después de retirar permiso, el canal restringido solo recibe capturas históricas admitidas y devuelve acuses mínimos con resource_id/resource_version null; no permite consultar la medición o descargar fichas. La captura incierta va a revisión; nunca se declara oportuna solo por la hora editable del teléfono.

#### 1.6.14.G Comprobación de aprendizaje por flujo

| Flujo | Resultado que el equipo debe explicar | Fallo que debe poder detectar |
|---|---|---|
| Parto | Un evento y sus crías como unidad; evidencia pendiente visible | No guardar media unidad ni duplicar ante reintento |
| Corrección | Crear solicitud no aplica cambio; aprobar exige versión revisada | No autoaprobación institucional ni edición fuera de trámite |
| Transferencia | Confirmación de origen y aceptación de destino, identidades conservadas | No traslado parcial o elección de propietario por PATCH |
| Importación | Resultado por unidad y resumen reconciliado | No tratar 200 como éxito de todas las filas |
| Offline | Identidad estable y consulta de acuse tras respuesta perdida | No usar request_id o un UUID nuevo para repetir la intención |

Los casos negativos comunes incluyen 401 sin credenciales, 403 sin acción permitida y 404 ante recurso ajeno/inexistente. Estos ejemplos documentan comportamientos esperados; las pruebas de ejecución se registrarán cuando exista software. OTP/SMS/TOTP continúan fuera del prototipo y no son una precondición inventada para las cuentas ficticias de estos ejercicios.

### 1.6.15 Cobertura y comprobación antes de implementar

| Requisitos originales conservados | Endpoints de referencia |
|---|---|
| RF-01 | 1.6.3, ADR-004; OTP/SMS y TOTP Posterior |
| RF-02/03/04 | 1.6.4; catálogos de perfiles en 1.6.3 |
| RF-05/15/16/20 | 1.6.5 y eventos/evaluaciones de 1.6.6–1.6.7 |
| RF-06/07/19 | 1.6.6, solicitudes y resoluciones tipadas |
| RF-08/11 | 1.6.7, permisos, configuración y eventos reales |
| RF-09 | 1.6.8, cálculo separado de validación profesional |
| RF-10/18 | 1.6.10 y reglas/fórmulas de 8 |
| RF-12 | Fuera de versión, sin endpoint QR |
| RF-13 | 1.6.12 y plantilla de 9; no ejecución de fórmulas de Excel |
| RF-14 | 1.6.13, ADR-005/007 y cobertura exacta de 4 |
| RF-17 | 1.6.9, corrección institucional según 1.6.6 |
| RF-21 | 1.6.11, sin pagos ni adjudicación automática |

**Orden de aprendizaje.** Primera integración: login/me, lista de ranchos, lista/detalle de animal, catálogos y un peso. Segunda: alta por compra, parto con crías y correcciones, incluida evidencia pendiente. Tercera: cola, reintento, acuse y copia offline. Después se incorporan módulos sanitarios, nutricionales, institucionales, movimientos, finanzas y comercial con sus permisos. Esta secuencia no excluye funciones comprometidas ni declara un calendario de implementación.

**Comprobación requerida.** Cada método/ruta debe tener permiso, tipo de entrada, respuesta de éxito, errores comunes y al menos un caso negativo; el contrato generado en OpenAPI debe coincidir con estos datos, no solo con el serializer interno. QA prueba aislamiento por ruta y referencias, rechazo de campos desconocidos, concurrencia/versiones, repetición por ambos canales, estados protegidos y excepciones sin cuerpo/archivo. Los esquemas concretos de biblioteca, migraciones y pruebas automatizadas se crearán durante implementación, sin introducir ahora archivos ejecutables o afirmar una API terminada.

<a id="cierre-doc-002"></a>

### 1.6.16 Cierre documental de DOC-002

**Corte:** 17 de noviembre de 2026. ADR-001 a ADR-008, contratos de endpoints por módulo, diccionario compartido y ejemplos de los flujos principales quedan integrados como base de diseño de DOC-002. La revisión documental alineó envoltorios, catálogos, nulabilidad, estados, acuses, versiones y separación entre creación, aprobación y aplicación. El ejemplo de resolución distingue versión de solicitud y versión del recurso; la importación declara resultados por unidad y el envío offline verifica coherencia entre sobre y contenido.

**Comprobaciones realizadas:** integridad de los ejemplos JSON, formato de UUID de los ejemplos nuevos, consistencia entre solicitudes y acuses, conteos de los escenarios, enlaces locales, continuidad de los ocho ADR, ausencia de métodos/rutas duplicados y conservación de RF-01–RF-21. Se revisaron permisos y excepciones contra las secciones normativas del SRS. Son comprobaciones de documentación; no pruebas de seguridad, rendimiento, transacciones o clientes ejecutándose.

**Pendientes de implementación:** traducir tipos y rutas a los esquemas OpenAPI/serializers de la API, revisar la traducción con ambos clientes, implementar reglas y permisos y ejecutar los criterios de QA. OTP/SMS y TOTP se mantienen después del prototipo. No se acredita proveedor contratado, infraestructura configurada, acta institucional de aprobación ni liberación de software. Un cambio posterior del contrato se revisa y versiona conforme a ADR-008; el cierre documental no impide corregir hallazgos reales durante implementación.
