# OviApp — Guía del proyecto

**Versión:** 1.0 · **Actualizada:** 15 de noviembre de 2026.

Esta guía explica el contexto, alcance y organización de OviApp, también denominado AgroTech en el levantamiento. La especificación normativa completa está en el [SRS](../requerimientos/REQUERIMIENTOS.md); sus fichas RF, datos, reglas, objetivos RNF y criterios de aceptación determinan el comportamiento requerido.

**Estado:** definición documental completa para revisión y aprobación; no acredita software implementado, pruebas ejecutadas, validación clínica o autorización de producción. La documentación diferencia el hito académico de la operación institucional.

## 1. Qué problema resuelve OviApp

Productores y asociaciones necesitan reunir la información que hoy distribuyen entre libretas, pizarrones y Excel: animales, partos, filiación, crecimiento, sanidad, alimentación, movimientos y resultados del rancho. La captura debe ser comprensible para trabajo de campo y tolerar conectividad limitada; la consulta institucional debe separar ranchos y responsabilidades.

La versión definida incluye cuentas, ranchos independientes y afiliación, invitaciones/permisos, ficha e inventario, nacimientos/correcciones, sanidad y destete, nutrición, indicadores, finanzas, Excel, bajas, ventas, transferencias y publicación básica de ofertas. Se conservan RF-01 a RF-20 y el adicional RF-21. QR queda fuera de esta versión; pagos electrónicos, subastas, emisión fiscal, certificación gubernamental e integración directa con SINIIGA no se incluyen.

El 27 de noviembre de 2026 es el hito de demostración académica para la UAG, con asociación inventada y datos de prueba. No es una afirmación de que la versión completa estará implementada o liberada ese día. La fecha operativa se fija con estimación y aceptación reales. La preparación para uso institucional requiere las evidencias de la sección 5.

## 2. Personas, cuentas y ámbitos

Una persona conserva su cuenta al colaborar en distintos ranchos; su teléfono verificado sirve para invitarla y su identidad interna permanece estable. Se distingue dueño oficial/custodio, codueños, trabajadores y miembros institucionales. Cada vínculo mantiene sus permisos; cambiar de rancho no traslada facultades.

| Perfil | Función y límite esencial |
|---|---|
| Dueño | Administra su rancho, invita, autoriza usuarios y operaciones dentro de sus facultades. Solo un dueño invita a otro dueño; solo el oficial retira codueños |
| Trabajador | Consulta y captura operativa predeterminadas. Edición, aislamiento, reintegración, bajas o captura financiera requieren permisos específicos; no obtiene aprobación clínica o institucional |
| Veterinario particular | Consulta clínica, sanidad, aptitud, productos y nutrición dentro de competencia y permisos. Necesita invitación individual del dueño |
| Administrador de asociación | Administra miembros, afiliaciones, ámbitos y resoluciones institucionales; no obtiene propiedad ni acceso irrestricto a finanzas privadas |
| Técnico evaluador | Revisa ranchos y trámites asignados. No reemplaza al veterinario ni suspende cuentas globales |
| Veterinario de asociación | Funciones veterinarias con perfil institucional; el administrador lo incorpora y cada dueño debe invitarlo. Afiliación no concede acceso automático |

Los permisos efectivos combinan perfil vigente, concesión individual, vínculo activo y regla del evento. Nadie se eleva privilegios. Un límite restrictivo de perfil no deja facultades antiguas activas; una ampliación no las concede por defecto. Un trabajador puede tener vínculos explícitos separados sin duplicar su cuenta.

Crear un rancho no requiere asociación. Se permite una afiliación institucional activa por rancho en esta versión. La afiliación comparte un expediente definido, sin abrir datos de todos los productores entre sí. Clínica y finanzas adicionales requieren finalidad y concesión expresas. La baja no elimina el rancho ni permite consulta viva de hechos posteriores; el archivo institucional queda acotado.

Primer acceso y recuperación requieren internet. Después existe autorización offline de hasta 7 días; al vencer se bloquea el negocio, conservando pendientes. Cerrar sesión no los borra ni permite a otra cuenta verlos. Una persona que adquiere un número reciclado no hereda accesos.

Consulta y edición son permisos distintos. El historial se ve con permiso de consulta de la ficha y sus campos, sin revelar otros ámbitos. Las matrices y detalles están en [SRS §2](../requerimientos/REQUERIMIENTOS.md#permisos) y [SRS §4](../requerimientos/REQUERIMIENTOS.md#offline).

## 3. Trabajo del rancho

### Ficha e identificación

Cada animal conserva identidad interna permanente y folios de manejo por rancho/estancia. El folio lo captura la persona, admite hasta 20 caracteres y se compara normalizado para evitar duplicados dentro del rancho. Se conserva la historia al transferir.

Arete, SINIIGA, chip y registro genealógico son identificadores distintos. Arete y SINIIGA pueden agregarse después del nacimiento. La reposición o rectificación se realiza por trámite con historial, sin sobrescribir libremente una identidad oficial. OviApp no expide identificadores o certificados gubernamentales.

Una ficha completa de cría exige los datos definidos en el SRS. La falta de peso, evidencia o certeza de filiación permite un registro provisional marcado, sin inventar datos. Comprados admiten edad aproximada en años/meses y padres desconocidos; sexo, raza, color, peso actual y foto son necesarios para completar el alta.

Raza y color se eligen de catálogos centrales versionados. Pesos en kg con hasta dos decimales. La genealogía muestra padres, abuelos y bisabuelos, diferencia desconocido de externo conocido y no certifica por sí misma genética o pureza.

### Partos y correcciones

Se selecciona la madre, fecha del parto y número de crías; después se completan las fichas generadas. Cancelar una ficha antes del alta reduce el total. El parto y sus fichas se confirman como unidad y los reintentos no crean animales nuevos.

El padre sugerido corresponde a la gestación que originó el parto, con grado de certeza; no al último semental hoy asignado. Se permiten regularizaciones justificadas y filiación desconocida/presunta cuando no existe evidencia suficiente.

En afiliados, el corte es por mes calendario en America/Mexico_City. La captura contrastable oportuna puede llegar después sin volverse extemporánea por recepción; un reloj editable no acredita el plazo. Los nacimientos anteriores a la afiliación conservan edición directa; los registrados durante ella requieren la ruta institucional mientras siga activa. Al salir se recupera edición directa con historial, sin borrar la versión institucional ni atribuirle certificación.

Estados de solicitudes: Pendiente, Aprobada, Rechazada y Cancelada. Solo Pendiente se cancela. Administrador/técnico con ámbito revisa y aplica sobre la versión comprobada; el veterinario no obtiene ese poder por su perfil. Una resolución no se borra ni se reabre: una reversión se compensa con otra corrección autorizada.

Una cría real que fallece conserva nacimiento y muerte. Una ficha ya guardada por error se anula o consolida por resolución, conservando rastro y vínculos. No existe eliminación general de fichas de animales.

### Conectividad y duplicados

La reserva de una madre en línea vence a los 30 segundos desde el último latido y se renueva cada 10 segundos mientras se captura. Salir intenta liberarla de inmediato. Tras reiniciar se ofrece continuar o descartar el borrador sin abrirlo automáticamente ni mantener una reserva vencida.

Offline solo hay protección local: dos teléfonos sin red no pueden comprobar sus reservas entre sí. Se conserva el primer parto recibido y un segundo posible duplicado queda en revisión sin más crías en inventario. Revisan asociación en afiliados y dueños en independientes.

El móvil conserva capturas y ofrece sincronización/reintento con estados y acuses. La PWA solo consulta información descargada elegida por el usuario. Permisos, invitaciones, solicitudes, resoluciones, publicación y movimientos definitivos requieren red. La regla general de “último envío gana” se sustituye por versiones y conflicto visible cuando corresponde.

Al conocer un retiro de acceso se oculta la copia. Las capturas anteriores válidas se reciben por un mecanismo restringido sin devolver información del rancho; después del acuse durable se eliminan las copias locales. Las posteriores se rechazan y las inciertas van a revisión. No se promete borrado remoto inmediato en un teléfono desconectado.

Si falla una foto, la ficha queda Pendiente de evidencia con alerta; se completa la misma, sin repetir el alta. Si de diez registros hay ocho acuses, solo se reintentan dos. Cola y descargas están separadas por cuenta y protegidas.

### Sanidad, alimentación y destete

Sanidad exige fecha, producto, cantidad/unidad de dosis, vía, motivo y responsables según el SRS. Próxima aplicación es opcional cuando no corresponde. Los lotes conservan miembros realmente incluidos y exclusiones.

El veterinario agrega productos que puede usar en los ranchos a los que tenga acceso, sin compartir sus tratamientos privados. La valoración profesional no se concede al trabajador. Dueño, veterinario y trabajador con permiso específico pueden aislar/reintegrar con fecha, motivo y responsable obligatorios, sin foto; ello no concede edición general de cartilla.

El retiro sanitario se registra por veterinario con alertas por destino y tratamiento. El sistema no inventa un periodo ni certifica inocuidad. Registrar un hecho de venta/sacrificio no es una autorización sanitaria.

Nutrición conserva ingredientes, análisis, bases, precios y fórmulas versionadas. Sin datos o perfil profesional suficiente se muestra No evaluable. Los ejemplos aritméticos del SRS son sintéticos y no son raciones validadas para animales. Presupuesto de alimento no equivale a consumo observado.

El destete previsto inicia en 75 días y se configura por rancho. Una notificación no cambia etapas. El destete real puede ser parcial y actualiza solo las crías seleccionadas; la pérdida de todas requiere revisión del ciclo de la madre, sin fingir un cambio fisiológico automático.

### Inventario, finanzas y movimientos

Inventario y resultados usan fechas efectivas, separan provisionales/duplicados y reconcilian cada total con su lista. Etapa, reproducción, lactancia, sanidad y corral son dimensiones diferentes. Edad o medida no validan automáticamente aptitud reproductiva.

Muerte exige fecha y responsable, con causa pendiente admitida y sin foto. Mantiene historia y parentesco. Corrección/anulación: asociación en afiliados; dueño o trabajador corrector habilitado en independientes. Una anulación por error restaura una vez el estado válido y recalcula vistas, con trazabilidad.

Las transferencias requieren confirmación de origen y aceptación de destino; una pendiente no saca al animal ni cambia propiedad. Se conserva identidad global e historia y se asigna folio disponible en destino. El vendedor no ve hechos privados posteriores y el comprador no recibe las finanzas ajenas. Movimiento registrado no sustituye documentación oficial.

Finanzas iniciales usan caja administrativa en MXN, distinguen compromisos de pagos y corrigen periodos con ajustes/versiones. Un saldo no se presenta como utilidad neta. La oferta comercial no procesa dinero, adjudica propiedad por reserva o revela el expediente completo.

El detalle verificable está en [SRS](../requerimientos/REQUERIMIENTOS.md), incluyendo fórmulas, tipos de dato, límites, plantillas XLSX y casos de aceptación.

<a id="arquitectura"></a>

## 4. Arquitectura y organización de la API

### Arquitectura general y stack tecnológico

Dos clientes consumen una API REST centralizada sobre HTTPS. El móvil utiliza Flutter/Dart y SQLite; el portal de asociación utiliza React/TypeScript/Vite y funciona como PWA offline de consulta. La API centraliza autenticación, permisos y reglas de negocio.

API y PostgreSQL comparten una instancia Amazon EC2 Linux en contenedores separados con Docker Compose. La API utiliza Django REST Framework y Gunicorn; PostgreSQL tiene red interna privada, volumen persistente y no se expone públicamente. Amazon S3 permanece separado para imágenes y evidencias. Los clientes no acceden directamente a PostgreSQL.

| Componente | Definición conservada |
|---|---|
| OviMobile | Flutter + Dart; persistencia móvil SQLite |
| OviWeb | React + TypeScript + Vite; portal/PWA |
| OviAPI | Python + Django REST Framework + Gunicorn; API REST única |
| Datos centrales | PostgreSQL en contenedor distinto de API sobre la misma EC2 |
| Alojamiento | AWS, EC2 Linux y Docker Compose |
| Evidencias | Amazon S3 separado, privado y autorizado por la API |
| Acceso | Autenticación centralizada; RBAC y ámbito por rancho/asociación |
| Comunicación | REST sobre HTTPS |
| Control de versiones | GitHub, cuatro repositorios |

### Diagrama de arquitectura y alojamiento

```mermaid
flowchart TB
    subgraph MOVIL["OviMobile · dueños, trabajadores y veterinarios"]
        APP["Flutter + Dart"]
        LOCAL["SQLite · datos locales y capturas pendientes"]
        APP <--> LOCAL
    end
    WEB["OviWeb · React + TypeScript + Vite<br/>Portal de la asociación"]

    subgraph AWS["AWS Cloud"]
        subgraph EC2["Amazon EC2 · una máquina virtual Linux"]
            subgraph COMPOSE["Docker Compose"]
                API["Contenedor API<br/>Django REST Framework + Gunicorn<br/>Autenticación · RBAC · permisos por rancho"]
                DB["Contenedor DB<br/>PostgreSQL · sin acceso público"]
                VOL[("Volumen persistente de PostgreSQL")]
                API <-->|Conexión interna privada| DB
                DB <--> VOL
            end
        end
        S3["Amazon S3<br/>Imágenes y evidencias"]
        API <-->|Subida y consulta de objetos| S3
    end

    APP <-->|REST / HTTPS · sincronización| API
    WEB <-->|REST / HTTPS| API
```

El diagrama describe diseño previsto, no infraestructura desplegada. API y DB comparten recursos y disponibilidad de EC2; no se promete alta disponibilidad automática. El volumen persistente no sustituye respaldo.

### Operación de los componentes

PostgreSQL conserva hechos, relaciones, versiones y referencias de evidencia; S3 conserva objetos; SQLite mantiene descargas y colas móviles. La PWA no incorpora escritura offline. Las políticas de reserva, duplicados, permisos históricos, tiempos y reintentos son requisitos del SRS, no consecuencias automáticas de usar estas tecnologías.

La región, tamaño de instancia, versiones concretas y alojamiento/entrada HTTPS del portal se registrarán en la documentación de despliegue. No son decisiones arquitectónicas nuevas de esta integración ni condiciones ya implementadas. Deben cumplir capacidad, continuidad, privacidad y respaldo del SRS. No se presupone gratuidad de AWS o autorización de gasto.

### Estructura conceptual de la API

La organización por módulos expresa responsabilidades del dominio. Es una estructura de referencia, no un inventario de código ya implementado.

```text
OviAPI/
├── config/
├── apps/
│   ├── accounts/
│   ├── associations/
│   ├── ranches/
│   ├── animals/
│   ├── reproduction/
│   ├── health/
│   ├── nutrition/
│   ├── finances/
│   ├── reports/
│   ├── synchronization/
│   ├── auditing/
│   └── storage/
└── manage.py
```

Usuarios, asociaciones, ranchos, animales, reproducción, sanidad, nutrición, finanzas, reportes, sincronización, auditoría y acceso al almacenamiento pertenecen a la misma API. La separación modular no implica nuevos servicios o bases de datos.

## 5. Estado de definición y condiciones de producción

El SRS integra las definiciones correspondientes a P-01 a P-25. La [matriz de cierre](../requerimientos/REQUERIMIENTOS.md#cierre) distingue funciones definidas, exclusiones y evidencias externas; no mantiene esas preguntas como decisiones de producto vacías.

| Condición | Evidencia que falta obtener en la ejecución real |
|---|---|
| G-01 Producto y operación | Aprobación de versión, responsables reales, calendario viable y presupuesto autorizado |
| G-02 Profesional | Perfiles nutricionales, protocolos y criterios clínicos aprobados por MVZ/asesor competente |
| G-03 Privacidad | Entidad operadora, responsables, avisos, finalidades, compartición y conservación revisadas |
| G-04 Pruebas | Implementación y resultados de usuarios, seguridad, carga, restauración y aceptación |

El SRS contiene 21 identificadores RF, con RF-12 excluido de esta versión, 10 RNF y 30 escenarios A-01 a A-30. Especificar un objetivo no acredita haberlo alcanzado. Los responsables, firmas o resultados se incorporan cuando exista evidencia; no se simulan.

## 6. Lectura y mantenimiento de los documentos

La guía conserva contexto y arquitectura; el SRS conserva obligaciones, datos, límites y aceptación. Las fuentes en la sección 7 conservan el origen documental. Las reglas detalladas se actualizan en el SRS y después se revisan sus resúmenes, vínculos y trazabilidad de la guía.

No se renumeran RF-01 a RF-20 o RNF-01 a RNF-04. Los adicionales mantienen su origen, y un requisito excluido conserva identificador sin convertirse en una obligación de implementar. Se distingue definición, aprobación formal, implementación y comprobación.

Cambios posteriores registran versión, impacto y aprobación responsable en los documentos correspondientes. Las evidencias se vinculan a su requisito y versión. Los ejemplos son ficticios o anonimizados; no contienen credenciales o datos reales de productores.

## 7. Fuentes documentales del proyecto

| Fuente | Documento disponible y contenido |
|---|---|
| F-02 | [AgroTech Resumen.pdf](../fuentes/AgroTech%20Resumen.pdf): levantamiento documental original |
| F-06 | [Resumen Reunion.pdf](../fuentes/Resumen%20Reunion.pdf): reunión de levantamiento del 10 de noviembre de 2026 |
| F-10 | [Definición de producto de OviApp, corte 2026-11-15](../fuentes/DEFINICION_PRODUCTO_2026-11-15.md): definición de alcance, reglas, objetivos y ejemplos integrada en el SRS |

F-02 y F-06 documentan el levantamiento; F-10 documenta la definición posterior de producto. No se atribuyen a los PDF reglas o cálculos que no contienen. Ninguna fuente constituye por sí sola una aprobación formal, validación clínica, certificación o evidencia de software funcionando.

Las fuentes externas de ingeniería, privacidad y dominio se documentan en las referencias del SRS y de F-10; no se confunden con documentos de levantamiento de la asociación.

## 8. Rutas de consulta por tema

| Necesidad | Especificación |
|---|---|
| Alcance y exclusiones | [SRS §1](../requerimientos/REQUERIMIENTOS.md#alcance) |
| Cuentas, roles, afiliación y permisos | [SRS §2](../requerimientos/REQUERIMIENTOS.md#permisos) |
| Partos, correcciones y corte | [SRS §3](../requerimientos/REQUERIMIENTOS.md#nacimientos) |
| Descargas, tiempos y sincronización | [SRS §4](../requerimientos/REQUERIMIENTOS.md#offline) |
| Identificación, genealogía y etapas | [SRS §5](../requerimientos/REQUERIMIENTOS.md#datos) |
| Sanidad, nutrición y destete | [SRS §6](../requerimientos/REQUERIMIENTOS.md#sanidad) |
| Conservación, mortalidad y movimientos | [SRS §7](../requerimientos/REQUERIMIENTOS.md#movimientos) |
| Indicadores y finanzas | [SRS §8](../requerimientos/REQUERIMIENTOS.md#economia) |
| XLSX y portabilidad | [SRS §9](../requerimientos/REQUERIMIENTOS.md#excel) |
| RNF, soporte y recuperación | [SRS §10](../requerimientos/REQUERIMIENTOS.md#calidad) |
| Aceptación y trazabilidad RF/RNF | [SRS §11](../requerimientos/REQUERIMIENTOS.md#aceptacion) |
| Oferta comercial | [SRS §12](../requerimientos/REQUERIMIENTOS.md#comercial) |
| Cierre y condiciones de liberación | [SRS §13](../requerimientos/REQUERIMIENTOS.md#cierre) |
