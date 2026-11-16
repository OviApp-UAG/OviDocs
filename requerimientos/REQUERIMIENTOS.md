# Especificación de requisitos de software de OviApp

**Documento:** SRS de OviApp.

**Versión:** 1.0 · **Fecha:** 15 de noviembre de 2026.

**Estado documental:** completo para revisión y aprobación.

**Estado de validación:** sin acta de aprobación ni resultados de pruebas de software adjuntos.

**Responsable de producto:** Ivan Ramos de la Torre.

Este SRS define el comportamiento verificable de OviApp para productores, trabajadores, veterinarios y asociaciones. Es la referencia normativa de requisitos funcionales, reglas, datos, interfaces, objetivos de calidad y aceptación. La [guía del proyecto](../proyecto/GUIA_OVIAPP.md) resume el contexto y la arquitectura; las fuentes del levantamiento y de definición se conservan en [fuentes](../fuentes/).

La definición completa de producto F-10 queda integrada en este documento. Se mantienen RF-01 a RF-20 y RNF-01 a RNF-04 originales; RF-21 y RNF-05 a RNF-10 conservan su condición de adicionales respecto del levantamiento. RF-12 se conserva como función excluida de esta versión. Completar el SRS no equivale a aprobar clínicamente parámetros, demostrar capacidad o liberar software.

Los requisitos expresan obligaciones; sus escenarios y ejemplos son criterios de comprobación, no evidencia de ejecución. Las únicas evidencias externas necesarias para autorizar uso real se identifican como G-01 a G-04 en la sección 13. No se requiere volver a responder un cuestionario funcional para redactar esta versión.

## Lectura y términos

| Término | Significado en este SRS |
|---|---|
| Ámbito | Rancho, asociación o expediente concreto en el que una persona puede actuar |
| Dueño | Perfil administrativo de propietario/custodio declarado; no acredita por sí mismo título legal |
| Perfil y permiso | Máximo de facultades permitidas y concesión individual vigente para una operación |
| Parto y cría | Evento de nacimiento y ficha individual vinculada; una confirmación no debe guardar medio conjunto |
| Borrador | Captura aún no confirmada; no es un animal admitido al inventario |
| Provisional | Hecho guardado con faltantes o evidencia pendiente, visible como tal |
| Tiempo contrastable | Marca de captura relacionada con una referencia de servidor y su incertidumbre; no solo reloj editable |
| Idempotencia | Repetir una misma operación devuelve su resultado sin crear duplicados |
| Acuse | Confirmación durable de recepción o resultado identificable de una operación |
| RPO | Máxima pérdida temporal central que debe tolerar la recuperación desde respaldo |
| RTO | Tiempo máximo objetivo para recuperar el servicio tras un incidente |
| Validación y aprobación | Comprobación especializada y aceptación formal; ninguna se presume por existir un documento |

Rutas de lectura: [alcance](#alcance), [requisitos funcionales](#requisitos-funcionales), [roles y permisos](#permisos), [nacimientos](#nacimientos), [offline](#offline), [datos](#datos), [sanidad y nutrición](#sanidad), [movimientos y conservación](#movimientos), [indicadores y finanzas](#economia), [Excel](#excel), [RNF y operación](#calidad), [aceptación](#aceptacion) y [trazabilidad/cierre](#cierre).

<a id="alcance"></a>

## 1. Alcance y entrega

### 1.1 Finalidad y fechas

OviApp permite administrar inventario, reproducción, genealogía, sanidad, alimentación, ingresos, gastos, movimientos e información de asociaciones. Cada persona utiliza una cuenta y cambia entre los ámbitos autorizados sin memorizar identificadores largos.

El 27 de noviembre de 2026 se conserva como hito académico de demostración ante profesores UAG, con datos ficticios. No se afirma que todas las funciones estén implementadas para ese día. La versión oficial se libera cuando cumpla la aceptación funcional, operativa, sanitaria y de privacidad; su fecha se fija tras estimar y comprobar el trabajo completo. No existe una rúbrica UAG aportada. El prototipo es el entregable académico obligatorio; la documentación apoya ingeniería y mantenimiento.

### 1.2 Funciones comprometidas del producto

P0 significa imprescindible para integridad, acceso o continuidad. P1 significa función incluida de administración. Ambas prioridades deben aceptarse para liberar la versión completa; no significan que P1 esté fuera. Se conservan RF-01 a RF-20 originales y RF-21 adicional.

| ID | Función y límite verificable | Decisión | Cliente | Prioridad |
|---|---|---|---|---|
| RF-01 | Registro, acceso, recuperación, sesiones y desbloqueo offline | Incluida | Ambos | P0 |
| RF-02 | Crear ranchos independientes, consultar y solicitar afiliación | Incluida | Ambos | P0 |
| RF-03 | Consulta institucional de afiliados y expedientes compartidos por ámbito | Incluida | Web | P0 |
| RF-04 | Invitación por teléfono, aceptación, permisos y revocación | Incluida | Ambos, en línea | P0 |
| RF-05 | Ficha, identificadores, altas, etapas, correcciones y movimientos | Incluida | Móvil captura; Web consulta y revisión autorizada | P0 |
| RF-06 | Parto, fichas de crías, evidencia y provisionalidad | Incluida | Móvil | P0 |
| RF-07 | Solicitud de corrección de nacimiento o alta extemporánea | Incluida | Móvil, en línea | P0 |
| RF-08 | Pesos, destete, sanidad, lotes, aislamiento y corral actual | Incluida | Móvil; Web validación autorizada | P0 |
| RF-09 | Ingredientes, fórmulas versionadas, asignación y comparación de sustituciones | Incluida | Ambos según permisos | P1 |
| RF-10 | Indicadores definidos en 8.1, con datos y fórmulas visibles | Incluida | Ambos | P1 |
| RF-11 | Duración de referencia de destete, avisos y confirmación parcial/total | Incluida | Ambos configuración; Móvil captura | P1 |
| RF-12 | Acceso mediante QR | Fuera de esta versión | No aplica | Evolución |
| RF-13 | Importación validada y exportación XLSX propias de OviApp | Incluida | Ambos; importación Web | P1 |
| RF-14 | Captura móvil offline, PWA de consulta y sincronización | Incluida | Ambos | P0 |
| RF-15 | Edad, pesos por hito, progenitores y evaluación reproductiva | Incluida | Móvil; Web consulta autorizada | P1 |
| RF-16 | Inventario, filtros y conteos reconciliables por rancho | Incluida | Ambos | P0 |
| RF-17 | Muerte, corrección, anulación y conservación histórica | Incluida | Móvil captura; Web resolución | P0 |
| RF-18 | Ingresos, gastos, presupuestos y saldo administrativo | Incluida | Ambos | P1 |
| RF-19 | Resolución institucional de solicitudes con auditoría | Incluida | Web, en línea | P0 |
| RF-20 | Padres, abuelos y bisabuelos, incluidos externos y desconocidos | Incluida | Ambos | P1 |
| RF-21 | Publicación de oferta de animales y cierre de oferta al vender | Incluida, adicional | Ambos, en línea | P1 |

También se incluyen bajas por sacrificio y extravío, transferencias entre ranchos y ventas a compradores externos, bajo la sección 7. No se incluyen pagos electrónicos, subastas, facturación fiscal, receta electrónica con validez oficial, expedición de certificados gubernamentales, integración directa con SINIIGA ni transferencia completa de propiedad de un rancho. La publicación no crea un sistema de cobro ni una compraventa jurídicamente certificada.

La compatibilidad exacta con hojas históricas no recibidas no se promete: la primera versión utiliza una plantilla propia explícita. La información veterinaria externa se integra mediante perfiles y referencias verificables, no mediante valores inventados.

### 1.3 Arquitectura que se conserva

Dos clientes consumen una única API REST sobre HTTPS:

| Componente | Definición |
|---|---|
| Aplicación móvil | Flutter + Dart; persistencia local SQLite |
| Portal de asociación | React + TypeScript + Vite; PWA offline de consulta |
| API | Python + Django REST Framework y Gunicorn |
| Base central | PostgreSQL |
| Alojamiento | AWS, una EC2 Linux con Docker Compose |
| Separación dentro de EC2 | API y PostgreSQL en contenedores diferentes; DB en red privada y volumen persistente, sin exposición pública |
| Imágenes y evidencias | Amazon S3 separado de EC2 |
| Identidad y autorización | Autenticación centralizada; RBAC y permisos por ámbito |
| Versionado del proyecto | GitHub, cuatro repositorios: OviDocs, OviAPI, OviWeb y OviMobile |

No se sustituye EC2 por RDS ni se agrega una segunda API, motor de datos o plataforma de clientes. Respaldo, monitoreo y protección de los servicios elegidos son exigencias de operación, no una modificación de esta arquitectura. Las versiones, tamaño de instancia, región y entrada HTTPS se documentarán al implementar y desplegar; deben satisfacer los RNF de 10.


<a id="requisitos-funcionales"></a>

### 1.4 Requisitos funcionales detallados

Cada ficha identifica actor, precondición, obligación, alternativas, aceptación y referencia al detalle normativo del mismo SRS. P0 y P1 son prioridades del alcance incluido; no son evidencia de implementación. Los requisitos adicionales conservan esa condición de origen, aun cuando estén incluidos en esta versión.

<a id="rf-01"></a>

#### RF-01. Cuentas, autenticación y recuperación

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Usuario y soporte autorizado.

**Precondición:** Registro o cuenta existente; conexión para primer acceso y recuperación.

**Comportamiento requerido:** El sistema deberá verificar los medios de contacto, autenticar, recuperar la misma identidad y aplicar sesiones/MFA, límites y bloqueo local definidos en 2.1 y 2.5. Deberá conservar sus vínculos al cambiar de teléfono y revocar sesiones anteriores tras una recuperación confirmada.

**Restricciones y alternativas:** No deberá revelar existencia de cuentas, transferir accesos por reciclar un número ni dar acceso sin evidencia suficiente. El uso offline requiere autorización vigente de 7 días.

**Aceptación:** Credenciales válidas abren solo ámbitos permitidos; código vencido/usado se rechaza; otra cuenta no consulta la cola anterior; al vencer offline se bloquea el negocio sin borrar pendientes.

**Verificación:** A-01, A-03, A-22. **Detalle normativo:** secciones 2.1, 2.5, 4.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-02"></a>

#### RF-02. Registro de ranchos y afiliación

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño, administrador y técnico autorizado.

**Precondición:** Cuenta activa; creador identificado y datos mínimos del rancho.

**Comportamiento requerido:** El sistema deberá crear un rancho independiente, identificar al custodio/dueño oficial y separar creación de solicitud de afiliación. Deberá registrar los estados y fechas efectivas de pertenencia, incluyendo la baja y sus efectos de 2.4.

**Restricciones y alternativas:** No deberá exigir pertenecer a una asociación para usar el rancho, fusionar por similitud ni otorgar acceso veterinario automático. La afiliación institucional activa será como máximo una.

**Aceptación:** Un rancho opera con solicitud pendiente/rechazada; al aceptar solo se habilita el expediente compartido. La baja detiene nuevos accesos y conserva el archivo permitido, sin eliminar al rancho.

**Verificación:** A-02, A-15. **Detalle normativo:** secciones 2.1, 2.4, 7.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-03"></a>

#### RF-03. Consulta institucional de afiliados

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Administrador o técnico con ámbito asignado.

**Precondición:** Afiliación y concesión institucional vigentes; finalidad y secciones compartidas.

**Comportamiento requerido:** El sistema deberá listar y consultar afiliados dentro del ámbito, mantener contexto de rancho visible y separar expedientes vivos de históricos. Deberá condicionar lectura financiera/clínica a concesión expresa y limitar el archivo posterior a la baja.

**Restricciones y alternativas:** No deberá mezclar ranchos, mostrar nuevos eventos de exafiliados ni habilitar modificación libre por el solo perfil institucional.

**Aceptación:** Consultar A no abre B; finalizar afiliación retira acceso vivo, conserva únicamente el expediente histórico permitido y no incluye cambios posteriores.

**Verificación:** A-02, A-03, A-15. **Detalle normativo:** secciones 2.3, 2.4, 7.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-04"></a>

#### RF-04. Invitaciones, permisos y revocación

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño y administradores dentro de su ámbito.

**Precondición:** Cuenta emisora con facultad para la concesión; teléfono destinatario verificado al aceptar.

**Comportamiento requerido:** El sistema deberá tramitar invitaciones, aceptación, caducidad y cancelación; calcular permisos por vínculo, perfil vigente y concesión individual; registrar revocaciones con fecha efectiva y revisar su impacto offline.

**Restricciones y alternativas:** No deberá permitir autoelevar privilegios, aceptar permisos ya retirados o trasladar facultades entre ranchos. Solo dueño invita a otro dueño y solo el oficial retira un codueño.

**Aceptación:** Pendiente no concede acceso; aceptación revalida al emisor; una reducción del perfil limita permisos efectivos y una ampliación no los activa por sí sola. Retiro con pendientes aplica 4.3.

**Verificación:** A-01, A-03, A-23. **Detalle normativo:** secciones 2.1–2.4, 4.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-05"></a>

#### RF-05. Ficha, identificación y ciclo de vida

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño/trabajador con captura; lectores autorizados; revisores pertinentes.

**Precondición:** Rancho activo; permisos y datos de alta según motivo.

**Comportamiento requerido:** El sistema deberá gestionar identidad interna permanente, folios por rancho/estancia, identificadores físicos, datos mínimos, provisionales, historial y movimientos de la sección 5. Deberá preservar la misma identidad al transferir y mantener el criador separado del propietario actual.

**Restricciones y alternativas:** No deberá reutilizar folios del mismo rancho, presentar edad estimada como fecha exacta, sobrescribir aretes sin trámite, borrar fichas ya registradas o duplicar un identificador oficial entre animales distintos.

**Aceptación:** Duplicidad de folio normalizado en A se rechaza y en B no; comprado admite edad aproximada y padres desconocidos; evidencia fallida mantiene la misma ficha provisional; rectificación deja historial.

**Verificación:** A-04, A-12, A-14, A-27. **Detalle normativo:** secciones 5, 7, 9. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-06"></a>

#### RF-06. Registro de partos y crías

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño o trabajador con captura.

**Precondición:** Madre identificada, rancho y permiso vigentes; reserva local/en línea según conectividad.

**Comportamiento requerido:** El sistema deberá generar fichas desde una cantidad, permitir cancelarlas antes del alta, conservar borradores y guardar parto/crías como unidad. Deberá distinguir vivos/mortinatos, certeza de filiación, evidencia y validación temporal.

**Restricciones y alternativas:** No deberá crear animales al pasar de pantalla, reducir nacidos reales por mortalidad, certificar padre por simple asignación de semental ni prometer exclusión global entre teléfonos desconectados.

**Aceptación:** Tres fichas menos una cancelada producen dos; reintentar produce un parto/dos animales; se usa el semental de la gestación correspondiente; coincidencias distintas quedan para revisión sin duplicar inventario.

**Verificación:** A-05, A-06, A-07, A-08, A-09, A-10, A-11, A-12. **Detalle normativo:** secciones 3.1–3.3, 3.5, 4. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-07"></a>

#### RF-07. Solicitud de corrección o alta extemporánea

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Dueño o trabajador solicitante habilitado.

**Precondición:** Nacimiento protegido de rancho afiliado, o alta histórica/extemporánea que requiere revisión.

**Comportamiento requerido:** El sistema deberá recibir en línea la propuesta con campos, motivo y evidencia/justificación, conservar su versión objetivo y permitir cancelar solo mientras esté pendiente. Deberá impedir edición directa que eluda el procedimiento.

**Restricciones y alternativas:** No deberá encolar solicitudes offline, aplicar una corrección al presentar la solicitud, modificar una resuelta ni exigir una fotografía imposible de obtener como única evidencia admisible.

**Aceptación:** Se distingue solicitud pendiente de cambio aplicado; cancelar no altera el evento; otra propuesta posterior refiere la resolución anterior sin borrarla; completar foto faltante conserva el mismo registro.

**Verificación:** A-12, A-13, A-15. **Detalle normativo:** secciones 3.2, 3.4, 4.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-08"></a>

#### RF-08. Eventos productivos, sanidad, aislamiento y corral

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Capturistas habilitados, dueño y veterinarios según acción.

**Precondición:** Animal/miembros exactos de lote; permiso de captura, corrección o valoración aplicable.

**Comportamiento requerido:** El sistema deberá registrar pesos, destete, sanidad, corral actual, aislamiento y reintegración con fechas y responsables. Deberá separar captura administrativa de validación profesional y preservar el conjunto realmente aplicado de un lote.

**Restricciones y alternativas:** No deberá aplicar a excluidos, validar clínicamente por un trabajador, cambiar el estado por una notificación o exigir foto en muerte/aislamiento/reintegración. Próxima aplicación puede faltar cuando no corresponde.

**Aceptación:** Cartilla refleja solo miembros incluidos; dosis numérica y unidad son obligatorias; trabajadores autorizados aíslan/reintegran con fecha/motivo/responsable sin obtener otras facultades clínicas.

**Verificación:** A-16, A-17, A-18. **Detalle normativo:** secciones 2.3, 5.3, 6.1–6.2, 6.4. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-09"></a>

#### RF-09. Ingredientes, fórmulas y dietas

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Dueño/encargado y veterinario competente habilitado.

**Precondición:** Ingredientes, bases de análisis y perfil versionado; permiso según edición o validación.

**Comportamiento requerido:** El sistema deberá conservar análisis/precios/versiones, calcular composición en la misma base, comparar sustituciones, mostrar restricciones y asignar fórmulas por condiciones e individualmente. La aprobación profesional requiere datos completos y validador.

**Restricciones y alternativas:** No deberá sustituir desconocidos por cero, mezclar materia seca con alimento fresco, aprobar solo nutrientes disponibles ni presentar costos previstos como consumo o gasto observado.

**Aceptación:** El ejemplo A/B produce 140 g/kg MS, 10.8 MJ/kg MS y 7.60 MXN/kg fresco; A/C incumple el perfil sintético; 110% se rechaza y análisis faltante produce No evaluable.

**Verificación:** A-19. **Detalle normativo:** secciones 6.3, 8.2. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-10"></a>

#### RF-10. Indicadores productivos y económicos

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Usuario con lectura de los datos de entrada.

**Precondición:** Rancho, cohorte/periodo y fecha de corte seleccionados; datos visibles dentro del ámbito.

**Comportamiento requerido:** El sistema deberá calcular y explicar los indicadores de 8.1, mostrar población, cobertura, versión y calidad, y recalcular vistas ante correcciones efectivas sin sobrescribir informes ya emitidos.

**Restricciones y alternativas:** No deberá convertir faltantes en cero, calcular con denominador cero, atribuir infertilidad a falta de diagnóstico o presentar una proyección como resultado observado.

**Aceptación:** Los ejemplos numéricos de 8.1 coinciden; las cohortes abiertas aparecen provisionales, se muestran entradas del cálculo y el saldo de caja no se llama utilidad neta.

**Verificación:** A-20. **Detalle normativo:** secciones 8.1, 5.3, 7.2. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-11"></a>

#### RF-11. Configuración y confirmación de destete

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Dueño/encargado de configuración y capturista habilitado.

**Precondición:** Cría conocida; duración de referencia del rancho y permisos pertinentes.

**Comportamiento requerido:** El sistema deberá iniciar con referencia de 75 días, versionar cambios, permitir vista previa para crías existentes y emitir avisos sin cambiar estados. Deberá registrar destetes reales parciales/totales y su efecto por cría/madre.

**Restricciones y alternativas:** No deberá cambiar hechos pasados al cambiar configuración, destetar automáticamente en la fecha prevista ni inventar dieta o peso no tomados.

**Aceptación:** Primer destete cambia solo esa cría; completar las activas finaliza el ciclo de crianza de la madre. Un cambio de referencia aplica a nuevas crías por defecto y a existentes solo por confirmación.

**Verificación:** A-16. **Detalle normativo:** secciones 5.3, 6.4. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-12"></a>

#### RF-12. Consulta mediante QR

**Estado y prioridad:** Fuera de esta versión; original; Evolución.

**Actor:** No aplica en esta versión.

**Precondición:** No forma parte de las funciones comprometidas.

**Comportamiento requerido:** Se conserva el identificador original para trazabilidad, pero esta versión no requiere generar o leer QR de animales.

**Restricciones y alternativas:** Un eventual QR no será un permiso de acceso ni una vía pública alternativa para consultar datos privados.

**Aceptación:** Revisión documental de exclusión: no se exige un caso de software para una función no comprometida. No modifica la aceptación de las otras funciones.

**Verificación:** Exclusión documental. **Detalle normativo:** secciones 1.2, 13.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-13"></a>

#### RF-13. Importación, exportación y portabilidad XLSX

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Dueño/encargado con permiso específico por conjunto.

**Precondición:** Plantilla propia v1, rancho y versión; conexión para importar y exportar información vigente.

**Comportamiento requerido:** El sistema deberá previsualizar cargas, validar filas/unidades indivisibles, detectar duplicados, conservar identidades y aplicar confirmación explícita. Deberá exportar solo campos permitidos con metadatos, diccionario y referencias de evidencia autenticadas.

**Restricciones y alternativas:** No deberá ejecutar macros/fórmulas, confirmar automáticamente transferencias o correcciones protegidas, aplicar medio parto ni afirmar compatibilidad con libros históricos no recibidos.

**Aceptación:** Libro válido se aplica una vez; repetido no duplica; errores se localizan por campo; unidad inválida no se confirma y cambiar ámbito en una celda no concede acceso.

**Verificación:** A-21, A-30. **Detalle normativo:** secciones 9, 2.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-14"></a>

#### RF-14. Captura offline y sincronización

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Usuario con autorización local vigente; revisores al recuperar red.

**Precondición:** Inicio previo en línea y copia/autorización seleccionada por cuenta/dispositivo.

**Comportamiento requerido:** El sistema deberá aplicar la cobertura de 4.1, preservar colas, contrastar tiempo y permisos históricos, sincronizar automáticamente cuando pueda ejecutarse y ofrecer reintentos con acuse estable y estado visible.

**Restricciones y alternativas:** La PWA no deberá escribir offline. No se renovará vigencia por reiniciar, duplicarán confirmados, perderán pendientes al cerrar sesión ni se resolverán conflictos mediante último envío ciego.

**Aceptación:** A los 7 días bloquea negocio conservando cola; dos cuentas no comparten datos; revocación procesa anteriores válidos y purga copia tras recepción durable; de diez eventos con ocho acuses reintenta dos.

**Verificación:** A-06, A-08, A-09, A-11, A-22, A-23, A-24, A-25. **Detalle normativo:** secciones 4, 10.1–10.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-15"></a>

#### RF-15. Edad, hitos y evaluación reproductiva

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Lectores habilitados; capturistas de mediciones; veterinario evaluador.

**Precondición:** Animal identificado; fechas/unidades y fuente conocidas o explícitamente estimadas.

**Comportamiento requerido:** El sistema deberá mostrar edad y grado de precisión, seleccionar hitos por ventanas administrativas de 5.3 y conservar mediciones/evaluaciones. La aptitud será una evaluación veterinaria registrada con autor, fecha, resultado y protocolo/evidencia pertinente.

**Restricciones y alternativas:** No deberá deducir fertilidad por edad/medida, presentar una edad aproximada como exacta ni interpolar pesos sin metodología validada.

**Aceptación:** Ventanas y desempates de hitos devuelven la medición real elegible; el profesional puede registrar una evaluación versionada y el trabajador no puede validarla. Padre no cambia al reasignar semental.

**Verificación:** A-07, A-18; comprobación de ventanas de 5.3. **Detalle normativo:** secciones 5.1–5.3, 6.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-16"></a>

#### RF-16. Inventario y agregados del rancho

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Miembros y asociación con lectura autorizada.

**Precondición:** Ámbito y corte definidos; eventos admitidos y versiones válidas.

**Comportamiento requerido:** El sistema deberá contar identidades reales por fecha efectiva y permitir filtros por sexo, raza, etapa, condición, corral y calidad del registro; separar stock vivo, salidas, extravíos, muertos y altas anuladas.

**Restricciones y alternativas:** No deberá sumar borradores o posibles duplicados como altas, sacar un animal por una transferencia aún pendiente ni mezclar la misma identidad dos veces.

**Aceptación:** Ejemplo de 8.1 produce 110 vivos; cada total se reconcilia con su lista; una muerte cambia el corte efectivo y una anulación válida lo recompone sin duplicar.

**Verificación:** A-11, A-14, A-20, A-26, A-27. **Detalle normativo:** secciones 5.3, 7, 8.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-17"></a>

#### RF-17. Mortalidad, rectificación y anulación

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Capturista autorizado; asociación en afiliados; dueño/trabajador corrector en independientes.

**Precondición:** Animal dentro del ámbito; autoridad y estado compatibles.

**Comportamiento requerido:** El sistema deberá admitir fecha y responsable con causa pendiente y sin foto, conservar ficha/descendencia y retirar del inventario vivo desde la fecha efectiva. Corrección/anulación deberá seguir 7.2 y dejar rastro.

**Restricciones y alternativas:** No deberá borrar una muerte real para alterar indicadores, exigir foto de registro ni reanimar por repetir una anulación. Incompatibilidades posteriores requieren resolver antes de aplicar.

**Aceptación:** Registrar muerte sin causa funciona y conserva historia; anulación por error necesita autoridad según afiliación y restituye una vez la situación válida anterior. Corrección retroactiva versiona resultados.

**Verificación:** A-20, A-26. **Detalle normativo:** secciones 7.1–7.3, 8.1. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-18"></a>

#### RF-18. Ingresos, egresos y resultados

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Dueño o encargado financiero habilitado.

**Precondición:** Permiso financiero explícito y rancho, periodo y moneda MXN.

**Comportamiento requerido:** El sistema deberá separar compromisos de cobros/pagos, clasificar y distribuir importes sin duplicarlos, diferenciar presupuesto alimentario de gasto observado, y permitir cierres/ajustes con autorización y versión.

**Restricciones y alternativas:** No deberá abrir finanzas por un permiso clínico, computar transferencias sin dinero como ingresos, sumar monedas distintas, borrar pagos reales por anular una venta o denominar utilidad neta un saldo de alcance parcial.

**Aceptación:** 10,000 cobrados menos 4,700 pagados dan 5,300; repartos suman su origen; repetición no duplica asiento; periodo cerrado solo cambia por ajuste o reapertura autorizada.

**Verificación:** A-20; comprobación de cierre/ajuste de 8.3. **Detalle normativo:** secciones 8.2–8.3, 2.3. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-19"></a>

#### RF-19. Resoluciones institucionales

**Estado y prioridad:** Incluida; original; P0.

**Actor:** Administrador o técnico evaluador con ámbito y revisor independiente.

**Precondición:** Solicitud Pendiente, conexión y versión actual comprobada.

**Comportamiento requerido:** El sistema deberá mostrar propuesta, original, evidencia, tiempos y ámbito; aprobar y aplicar en una operación atómica o rechazar con motivo. Deberá conservar responsables, versión, avisos y plazos de atención.

**Restricciones y alternativas:** No deberá resolver por ausencia de respuesta, autoaprobar por el solicitante, aplicar sobre una versión ya cambiada o borrar una resolución; una reversión será compensatoria y autorizada.

**Aceptación:** Aprobación cambia solo el evento revisado; una versión nueva exige revisar; cancelada/rechazada no aplican y la reducción de fichas se resuelve conservando identidad/historial necesarios.

**Verificación:** A-13, A-14, A-15. **Detalle normativo:** secciones 3.4–3.5, 7.2, 11.2. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-20"></a>

#### RF-20. Parentesco y genealogía

**Estado y prioridad:** Incluida; original; P1.

**Actor:** Usuario con consulta de ficha y ámbito autorizado.

**Precondición:** Vínculos admitidos o faltantes explícitos.

**Comportamiento requerido:** El sistema deberá mostrar padres, abuelos y bisabuelos; distinguir externo conocido, presunto y desconocido, conservar referencias al transferir y evitar ciclos o filiación propia.

**Restricciones y alternativas:** No deberá fusionar desconocidos como un mismo ancestro, inventar certeza genética ni abrir datos privados de otro rancho por navegar la genealogía.

**Aceptación:** Hasta tres generaciones se muestran con su calidad de evidencia; comprado sin padres es admisible; ciclo/autorreferencia se rechaza; historia permitida permanece después de muerte o salida.

**Verificación:** A-07, A-26, A-28. **Detalle normativo:** secciones 3.2, 5.2, 7.4. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.

<a id="rf-21"></a>

#### RF-21. Oferta comercial de animales

**Estado y prioridad:** Incluida; adicional al catálogo original; P1.

**Actor:** Dueño o delegado comercial con confirmación del dueño.

**Precondición:** Animal activo con permisos, fotos y campos elegidos para publicación.

**Comportamiento requerido:** El sistema deberá gestionar oferta, precio/consulta, visibilidad, reserva y cierre vinculados al inventario y al movimiento confirmado, con los datos públicos mínimos de 12.

**Restricciones y alternativas:** No deberá publicar información privada sin consentimiento, procesar pagos, adjudicar propiedad por reserva, mantener disponible un animal muerto/salido ni reutilizar datos del nuevo dueño.

**Aceptación:** Oferta publicada respeta su ámbito; venta o muerte cierra disponibilidad y no expone dirección exacta, teléfonos ajenos o expediente completo. No se crea un cobro dentro de la app.

**Verificación:** A-29. **Detalle normativo:** secciones 12, 7.3–7.4, 6.2. **Fuente de definición vigente:** F-10; el origen documental y condición original/adicional se conservan en la matriz de trazabilidad.


<a id="permisos"></a>

## 2. Cuentas, roles, afiliación y permisos

### 2.1 Identidad, registro e invitaciones

Una persona conserva un identificador interno permanente, no visible como dato para memorizar. El teléfono normalizado con código de país permite localizar e invitar, pero no es la identidad permanente ni prueba de propiedad. Se verifican teléfono y correo de recuperación. Cambiar de número no cambia la cuenta; un número reciclado no transfiere accesos.

Se permite registro con nombre visible, teléfono, correo, contraseña y aceptación del aviso de privacidad. La aplicación explica cada dato solicitado. El teléfono y correo no se publican en directorios generales. Buscar un teléfono exacto para invitar no debe revelar información personal ajena más allá de lo necesario para confirmar al destinatario.

Invitaciones: Pendiente, Aceptada, Rechazada, Cancelada y Caducada. Caducan a los 7 días y pueden reenviarse con nueva vigencia. La aceptación exige sesión y verificación del número destinatario; el servidor vuelve a comprobar autoridad del emisor, rancho y permisos. Si no existe cuenta, la invitación se presenta al verificar el teléfono, sin aceptación automática. El emisor la puede cancelar mientras esté pendiente. No concede acceso antes de aceptar.

Una persona puede ser dueña de varios ranchos, trabajar en varios vínculos autorizados o atender varios como veterinario. El trabajador tiene un rancho de trabajo principal; permitir otro vínculo explícito evita crear cuentas duplicadas cuando cambie de empleo. Cada ámbito aparece separado y el sistema siempre muestra el rancho activo. Nunca se arrastran permisos al cambiar de rancho.

### 2.2 Perfiles y administración

Los permisos efectivos resultan de perfil vigente, concesión individual, vínculo activo y regla de operación. No hay permisos por asociación sin ámbito. Un cambio restrictivo de los límites de un perfil se aplica inmediatamente a sus integrantes en línea y en la siguiente validación offline; no puede conservarse un permiso que haya dejado de estar permitido. Las ampliaciones requieren concesión explícita y no se activan masivamente por defecto.

| Perfil | Funciones máximas | Predeterminados y límites |
|---|---|---|
| Dueño | Administrar rancho, invitar, autorizar usuarios, consultar, capturar y corregir datos permitidos, finanzas, ventas y movimientos | Consulta y administración de su rancho. Solo un dueño invita a otro dueño. No sustituye la aprobación institucional o veterinaria exigida |
| Trabajador | Consulta y captura de inventario, pesos, parto, sanidad, destete; edición, aislamiento, reintegración, bajas y consulta/captura financiera si se conceden expresamente | Consulta y captura operativa activas. Sin administración de personas, finanzas, autorización institucional ni validación clínica por defecto; no confirma transferencias ni cierra finanzas como dueño |
| Veterinario particular | Consulta clínica de ficha, pesos y genealogía, sanidad, aislamiento/reintegración, aptitud reproductiva, productos y nutrición dentro de competencia y permisos | Invitación individual del dueño. Sin finanzas, compraventa, afiliaciones ni correcciones institucionales |
| Administrador de asociación | Gestionar miembros institucionales, afiliaciones, ámbitos de técnicos y resoluciones | No administra la propiedad de los ranchos ni concede por sí mismo acceso a sus veterinarios. No ve datos no compartidos |
| Técnico evaluador | Revisar ranchos asignados, afiliación y solicitudes institucionales | Solo ámbito delegado. No sustituye al veterinario ni puede suspender cuentas globales |
| Veterinario de asociación | Las mismas funciones veterinarias autorizadas, bajo perfil institucional | El administrador lo incorpora; cada dueño lo invita a su rancho. No existe acceso automático por afiliación |

El dueño oficial actúa como custodio administrativo del rancho; los codueños aceptan invitación. Solo el oficial puede retirar un codueño. Un codueño no puede retirar al oficial ni a otros codueños. Ningún retiro elimina sus registros o autoría. Si el último dueño debe suspenderse por seguridad, soporte protege el rancho y resuelve continuidad con evidencia, sin adjudicar propiedad automáticamente. El rol de dueño no constituye un título de propiedad.

El responsable de producto autoriza versiones de perfiles; el operador de plataforma las aplica con registro del cambio y evaluación de impacto. El administrador de asociación configura a sus técnicos y veterinarios dentro de esos límites. El dueño ajusta permisos individuales dentro de su rancho. Nadie puede elevar por sí mismo su perfil o conceder facultades que no posee. Para activar facultades profesionales se comprueban nombre, cédula o acreditación pertinente y ámbito por revisión del responsable institucional; no se autogenera una acreditación ni se afirma consultar un registro profesional inexistente.

Soporte y operación son funciones de plataforma separadas de los seis perfiles de negocio. Soporte no tiene lectura cotidiana de datos del rancho. El acceso excepcional a un expediente requiere caso registrado, autorización correspondiente, tiempo limitado y auditoría; no se activa por conocer el teléfono de alguien.

### 2.3 Permisos por operación

| Operación | Consulta | Captura o modificación | Autorización especial |
|---|---|---|---|
| Ficha, inventario y genealogía | Miembros autorizados; asociación solo expediente compartido | Dueño o trabajador con permiso | Correcciones de nacimiento y filiación según sección 3 |
| Personas y permisos | Dueño; cada persona sus propios vínculos | Dueño dentro de su rancho | Otro dueño solo por invitación de un dueño; retiro de codueño solo oficial |
| Pesos, corral y destete | Miembros con consulta de esas secciones | Dueño/trabajador habilitado | No concede aptitud reproductiva |
| Sanidad | Dueño, trabajador y veterinarios con consulta | Todos con captura; corrección/validación clínica por dueño o veterinario según alcance | La valoración profesional y prescripción corresponden al veterinario |
| Aislamiento y reintegración | Miembros con consulta | Dueño, veterinario o trabajador con permiso específico | No concede validación o edición general de cartilla |
| Aptitud y perfil nutricional profesional | Miembros con consulta | Veterinario autorizado y competente | No aprobación automática por edad, trabajador o algoritmo |
| Fórmulas y precios | Dueño, veterinario habilitado; trabajador si se concede | Dueño gestiona ingredientes/precios y borradores; veterinario valida perfil y fórmula | Solo versiones validadas se presentan como profesionalmente aprobadas |
| Finanzas | Dueño y personas con permiso financiero explícito | Dueño o encargado financiero habilitado | Veterinario no obtiene acceso por atender al rancho; técnico no lo obtiene por afiliación |
| Muerte y otras bajas | Miembros con consulta | Dueño/trabajador habilitado; veterinario si se le concede captura de muerte | Corrección y anulación de muerte según afiliación |
| Transferencia, venta y ofertas | Miembros con permiso de movimiento o comercial | Trabajador prepara borrador; dueño confirma | Transferencia entre cuentas requiere aceptación del dueño destino |
| Resoluciones de asociación | Solicitante y revisores autorizados | Administrador/técnico asignado | No aprobación por el propio solicitante; si no hay revisor independiente se mantiene pendiente hasta asignarlo |
| Exportación/importación | Solo se exportan campos permitidos | Permiso explícito por conjunto; importación en línea | No evita bloqueos, revisiones o aislamiento de ranchos |

El historial se consulta con el mismo permiso de consulta de la ficha y de los campos correspondientes; no revela campos financieros o datos personales que el perfil no puede consultar. No existe permiso genérico para ver historiales de todos los ranchos.

### 2.4 Creación, afiliación y salida

Crear un rancho no requiere asociación. Datos obligatorios: nombre de 2 a 120 caracteres, país, estado, municipio/localidad, ubicación descriptiva, zona horaria y dueño responsable. Dirección precisa y coordenadas son opcionales y privadas. UPP se registra si existe; el sistema no la genera ni declara auténtica sin respaldo.

Una cuenta puede registrar varios ranchos. El alta asigna al creador como dueño oficial. Se advierte una coincidencia de UPP o nombre/ubicación sin revelar datos de terceros; no se fusionan ranchos automáticamente.

Un rancho tendrá como máximo una afiliación institucional activa en esta versión. Puede mantener invitaciones particulares a veterinarios de otras organizaciones. El dueño solicita afiliación, identifica asociación y datos que comparte, y acepta sus condiciones. Administrador o técnico autorizado acepta/rechaza con motivo; pendiente o rechazada no impide operar al rancho independiente.

La afiliación concede al administrador/técnico un expediente institucional de identificación, inventario, nacimientos, filiación y trámites del rancho. La consulta clínica individual o de finanzas se habilita solo cuando sea necesaria, informada y concedida expresamente; no se publica información entre productores. El veterinario institucional continúa necesitando invitación del dueño.

La baja puede solicitarla cualquier dueño. Se registra la petición inmediatamente, detiene nuevas comparticiones opcionales y notifica al responsable institucional. La salida se hace efectiva al confirmarla el técnico/administrador o, si no responde, a los 5 días hábiles; no queda indefinidamente retenida. No resuelve por sí misma una controversia legal. Los trámites pendientes se cierran o remiten expresamente; no quedan solicitudes que puedan editar después de perder el ámbito. El archivo histórico permitido se limita según 7.1.

Los nacimientos anteriores a la afiliación mantienen su edición directa, con historial. Los registrados durante una afiliación activa requieren corrección institucional mientras el vínculo continúe. Al salir, los dueños recuperan edición directa, sin borrar la versión institucional previa ni convertir un dato modificado en certificado. En afiliaciones posteriores se registra una nueva fecha efectiva; no se reescribe la historia de vínculos.

### 2.5 Sesiones, recuperación y seguridad comprensible

Inicio con teléfono o correo y contraseña. Se admiten frases de contraseña de 15 a 128 caracteres, sin imponer símbolos arbitrarios; se bloquean contraseñas comunes o comprometidas, se permiten gestores y pegado. Contraseñas almacenadas mediante hash adecuado; nunca reversibles ni en bitácoras. SMS verifica posesión del teléfono y no es el único factor para acciones sensibles. Recuperación con correo previamente verificado y códigos de recuperación seguros; MFA obligatorio para operación, administradores, técnicos y autorización financiera sensible. Se ofrecen autenticadores accesibles sin depender exclusivamente de cobertura SMS. [S-01][S-02]

Códigos de verificación/recuperación: un uso, 10 minutos de vigencia, máximo 5 intentos por desafío y un nuevo envío cada 60 segundos, máximo 5 envíos por hora por cuenta y origen, con protección adicional contra abuso. Nuevo código invalida el anterior. No se revela si existe una cuenta; la limitación no se convierte en bloqueo permanente de una víctima. Un segundo factor independiente se exige para cambiar teléfono, correo, dueños, credenciales o autorizar transferencias.

Sin acceso al correo ni recuperación alternativa, soporte abre expediente. No toma como prueba suficiente un teléfono recién adquirido ni la declaración de un dueño de otro rancho. Reúne historial verificable, comprobaciones por canales previamente registrados y revisión independiente para cuentas privilegiadas. El caso permanece suspendido si no hay evidencia suficiente; no se inventa identidad. Una recuperación confirmada revoca sesiones y secretos anteriores, conserva identidad y vínculos, y notifica a los canales previos.

La sesión de API tiene acceso corto, renovación revocable ligada al dispositivo y control central de permisos; duración de acceso de 15 minutos y renovación máxima de 30 días con rotación y detección de reutilización. El SRS exige estos comportamientos sin obligar a una librería concreta. En Web, una sesión desatendida se bloquea a los 30 minutos. Operaciones sensibles exigen autenticación reciente de máximo 5 minutos.

El primer inicio requiere internet. La autorización offline dura hasta 7 días desde una validación del servidor, nunca se renueva solo abriendo la app. Se bloquea la aplicación tras 5 minutos sin interacción mediante PIN local o biometría compatible, sin perder formularios. Al vencer los 7 días se bloquean consulta y captura, se conserva la cola y solo quedan disponibles reconectar, recuperar cuenta y soporte.

Cerrar sesión conserva pendientes cifrados y ligados a su cuenta; otra cuenta no puede verlos ni enviarlos como propios. Antes de cerrar se indica cuántos hay y que una desinstalación o pérdida del dispositivo puede destruir datos aún no enviados. Suspensión global por seguridad bloquea nuevas sesiones; no elimina automáticamente ranchos ni transfiere su propiedad.

<a id="nacimientos"></a>

## 3. Nacimientos, solicitudes y cierre mensual

### 3.1 Datos y guardado del parto

Se selecciona la madre, fecha y hora conocida del parto y cantidad de crías. Se genera una ficha por cría, que se completa una a una. Cantidad inicial de 1 a 10; una cantidad mayor se admite mediante confirmación explícita y motivo, sin presentarla como normal o imposible biológicamente. Cancelar ficha antes del alta elimina ese borrador y reduce el total; si se cancelan todas, no se guarda un parto con cero crías.

Un parto confirmado se guarda junto con todas sus fichas en una transacción. Cada cría tiene identidad independiente y folio único por rancho. No se crean animales a medida que se cambia entre pantallas. Cualquier reintento del mismo guardado conserva las mismas identidades y no crea más animales.

Datos para una ficha completa: folio, sexo, raza, color, fecha de nacimiento, madre y padre declarado o motivo de desconocimiento, peso al nacimiento y evidencia del parto. La foto del parto puede servir para su conjunto de crías; no se obliga a una foto diferente de cada recién nacido. El arete y SINIIGA pueden completarse después.

Se permite guardar un registro provisional si no se pudo pesar, identificar sexo, acreditar filiación o completar evidencia. Cada faltante tiene estado explícito y responsable de completarlo. Se conserva la fecha de captura original; completar después no permite modificarla para eludir el corte. El inventario de nacidos reales incluye los provisionales aceptados y los distingue de borradores o duplicados no admitidos. Se exige completar los campos antes de presentar una ficha como completa, evaluada o certificada.

Se distinguen crías nacidas vivas y mortinatos. Un nacido vivo que fallece después tiene nacimiento y muerte; no se reduce el número real del parto ni se borra su ficha. Un mortinato se registra con esa condición y permanece en historia, sin sumarse al inventario vivo. Si no hay un identificador de campo disponible para un mortinato, se asigna un folio auxiliar visible que el usuario confirma; no se exige inventar peso o filiación.

### 3.2 Filiación, gestación previa e históricos

El padre sugerido proviene de la monta/gestación que originó ese parto y nunca del último semental actualmente asignado. Se conserva el vínculo a esa gestación y la calidad de evidencia: declarado, documentado o verificado genéticamente. Solo se utiliza el último estado si existe evidencia; la aplicación no fabrica certeza genética.

Si no existe gestación previa, se permite alta histórica o regularización con motivo, fecha y madre identificada. El padre puede quedar desconocido o presunto cuando la información no existe, hubo varios sementales o no está acreditada. En un rancho afiliado, esa excepción queda para revisión del técnico; no se pierde el registro oportuno por carecer de un evento previo. En uno independiente, el dueño lo registra con las advertencias de calidad. El veterinario puede documentar gestación y evaluación profesional, sin que eso le conceda autorizar correcciones institucionales.

La carga histórica se marca como tal, separa fecha del hecho y fecha de registro y no evade la aprobación para extemporáneos afiliados. No se publica automáticamente como dato certificado. Una modificación posterior del padre conserva versión anterior y evidencia.

### 3.3 Corte, tiempos y reserva

Para ranchos afiliados se utiliza mes calendario y zona America/Mexico_City en esta versión; los instantes se conservan con equivalencia UTC y la zona utilizada. El mes termina antes de las 00:00 del primer día del mes siguiente, incluyendo los segundos finales del último día. La configuración de otros territorios debe mostrar la zona y aplicar una sola regla por periodo, sin recalcular cortes ya cerrados.

Se almacenan por separado fecha efectiva del parto, hora declarada de captura, hora de captura contrastable, recepción del servidor y aceptación definitiva. Una captura contrastable dentro del periodo se admite al sincronizar después, si cumple permisos y validaciones. Capturar en febrero un parto de enero no se vuelve oportuno alterando el teléfono. Si no se puede comprobar el momento, se conserva para revisión como tiempo no verificable y no se rechaza ni se autoriza por simple suposición.

En línea la madre tiene una reserva de 30 segundos renovada cada 10 segundos mientras el formulario está activo. Salir envía liberación inmediata; si falla, caduca por falta de renovación. Tras cierre forzoso el servidor la libera a más tardar 30 segundos desde el último latido recibido, no desde un cierre que no puede observar.

Offline la reserva es local: evita dos capturas simultáneas en ese dispositivo, pero no promete excluir a otros teléfonos sin red. Se muestra esa condición. Al sincronizar se comprueba el mismo parto y se aplica 3.5. La reserva no bloquea de forma perpetua al animal.

El borrador se guarda localmente durante la captura. Al reiniciar no se abre automáticamente el formulario anterior: se ofrece Continuar borrador o Descartar. Continuar obtiene de nuevo la reserva o pasa a revisión de coincidencia; nunca conserva una reserva vencida. Un parto ya guardado provisionalmente, pendiente de foto o en cola no se considera borrador abandonado.

### 3.4 Correcciones y autorizaciones

Mientras esté activa la afiliación, los nacimientos registrados durante ella se modifican por solicitud a la asociación; los anteriores a afiliarse o posteriores a salir tienen edición directa por dueño/trabajador con permiso e historial. Cambiar solo un campo no evita la ruta. Agregar evidencia faltante al mismo registro no equivale a editar los demás datos ni requiere otra autorización.

Solicitantes: dueño o trabajador habilitado. Revisores: administrador o técnico evaluador con ámbito vigente. El perfil veterinario no concede esas facultades. Solicitud con evento, campos y valores propuestos, motivo obligatorio de 10 a 1,000 caracteres y evidencia que respalde el cambio; foto disponible del parto, documentación o justificación de su ausencia cuando no sea posible obtenerla. No se exige producir una foto nueva de un hecho antiguo imposible de fotografiar.

Estados: Pendiente, Aprobada, Rechazada y Cancelada. El solicitante puede cancelar solo Pendiente. El revisor aprueba o rechaza en línea con motivo; aprobar y aplicar el cambio es una sola operación atómica sobre la versión revisada. Si el registro cambió, debe revisarse la versión nueva antes de aprobar. Meta de servicio institucional: primera atención en 3 días hábiles; recordatorio al segundo día y escalamiento al administrador al quinto. La falta de respuesta no aprueba automáticamente una corrección.

Una solicitud resuelta no se reabre ni se borra. Una nueva petición puede referirla si hay nueva evidencia. Revertir una resolución requiere una corrección compensatoria con la misma autorización, historial y justificación. Se registra quién solicitó, resolvió, qué cambió, valores anteriores/nuevos, evidencia, fechas y versión.

Reducir crías guardadas por error anula la ficha inexistente y ajusta el total sin borrar su huella. El solicitante identifica la ficha exacta y el revisor confirma. Si existe descendencia o eventos que indican un animal real, no se permite una anulación ciega: se corrige el vínculo o se resuelve duplicidad conservando eventos y referencias. Dos fichas del mismo animal pueden consolidarse por resolución autorizada, con una identidad canónica y referencias históricas, sin mezclar animales diferentes.

### 3.5 Duplicados y evidencia

Un identificador de operación repetido devuelve el mismo resultado. Para operaciones distintas se buscan coincidencias por rancho, madre y gestación; sin gestación, madre y fecha efectiva del parto. Folios, evidencia y horas apoyan revisión, pero una coincidencia temporal por sí sola no demuestra identidad.

Se conserva el primer parto recibido y el segundo se almacena como Posible duplicado, sin altas nuevas en el inventario. Revisan administradores/técnicos en ranchos afiliados y dueños en independientes. Pueden confirmar duplicidad y enlazar ambos envíos, o acreditar que son hechos distintos y admitir el segundo. Se conserva la evidencia de ambas decisiones. No se borra el primero por orden de llegada de una corrección.

Una foto fallida deja Pendiente de evidencia, mantiene los datos y alerta en la lista de pendientes y la ficha hasta completarla. Dueño o trabajador con permiso puede adjuntarla; se retoma el mismo registro. Se recuerda al día siguiente y se escala al dueño después de 7 días, sin inventar evidencia ni borrar automáticamente el nacimiento. Un dato incompleto no puede declararse oficialmente verificado.

<a id="offline"></a>

## 4. Operación sin conexión y sincronización

### 4.1 Cobertura exacta

| Operación | Móvil sin red | PWA sin red | Resultado al recuperar red |
|---|---|---|---|
| Consultar ficha, inventario, pesos, genealogía y cartilla | Datos descargados elegidos por el usuario | Solo datos descargados elegidos por el usuario | Actualiza permisos, versión y fecha de copia |
| Alta de animal, parto, peso, destete, corral y evento sanitario | Captura local provisional o pendiente | Sin escritura | Validación de permisos, integridad y versiones antes de confirmar |
| Muerte o reporte de extravío | Captura factual pendiente, con fecha efectiva | Sin escritura | Valida evento y actualiza inventario sin duplicar |
| Finanzas ordinarias | Borrador y captura pendiente con permiso ya vigente | Sin escritura | Revalida periodo, permisos y duplicidad |
| Ingredientes, fórmula y asignación de dieta | Consulta de versiones y borradores; cálculo local identificado como tal | Solo consulta descargada | Publicación/validación profesional en línea |
| Evaluación profesional, autorización de corrección o cierre financiero | Se pueden tomar notas de borrador, sin aprobar | No | Requiere autenticación y comprobación vigente en línea |
| Invitación, aceptación, permisos, afiliación y solicitud de corrección | No; sin cola de solicitudes de corrección | No | Se realiza expresamente en línea |
| Venta, transferencia, aceptación y publicación | Borrador sin alterar propiedad o existencia | No | Confirmación y reserva central en línea |
| XLSX | Exportación local solo de datos descargados, marcada como copia; no importación offline | No exportación privada offline | Importación y exportación oficial validan permisos actuales |

La PWA no habilita edición offline ni revisión de solicitudes desde una copia. La revisión exige conexión que permita confirmar la versión y el acuse de la operación; una interrupción no se interpreta como rechazo ni aprobación. Los borradores de solicitudes de corrección no se encolan offline.

### 4.2 Descargas y protección

Cada usuario elige rancho, secciones, animales/lotes y fotografías a descargar. Se muestra tamaño, fecha de actualización y caducidad. Solo se descarga lo permitido, sin contraseñas o secretos. Se pueden retirar copias sincronizadas sin borrar información central; no se pueden eliminar pendientes inadvertidamente.

Móvil: almacenamiento privado cifrado, claves protegidas por el sistema operativo, separación por cuenta y exclusión de copias públicas. Web: descarga voluntaria en dispositivo de confianza, almacenamiento privado por cuenta y origen, cierre o cambio de usuario bloquea las claves. No se almacenan respuestas privadas en una caché pública compartida. En equipos públicos se usa modo sin descarga. La pérdida de almacenamiento del navegador obliga a descargar otra vez; no se promete persistencia que el navegador no garantiza. [S-03][S-04]

Objetivo local comprobable: 5,000 fichas descargadas, 2,000 operaciones pendientes y hasta 200 fotos de 5 MB en móvil con 2 GB libres para OviApp. No son cupos de suscripción ni motivos para eliminar pendientes. Al llegar al espacio disponible se impide iniciar un nuevo guardado que no quepa, se avisa y se ofrecen limpiar descargas ya sincronizadas o conectar. La PWA solicita hasta 150 MB o 10,000 fichas resumidas, lo que se alcance primero y permita el navegador; puede descargar menos con aviso, sin anunciar copia completa.

### 4.3 Tiempo, vigencia y retiro de permisos

La vigencia offline es de 7 días por cuenta/dispositivo, con permiso y fecha de servidor verificables. La app relaciona esa referencia con un contador monotónico y el contexto de arranque. Un reloj alterado, una discontinuidad que impida justificar el tiempo o una vigencia vencida no habilitan una captura retroactiva automática.

Se registra hora declarada, estimación contrastada y nivel de confianza. Una diferencia de más de 5 minutos entre reloj declarado y estimación dispara advertencia y revisión de operaciones sensibles; la tolerancia es de control del sistema, no una extensión del cierre mensual. Si la incertidumbre de la estimación cruza el corte o el instante de revocación, la operación pasa a revisión. Tras reinicio sin referencia suficiente, la captura puede conservarse como no verificable para revisión, pero no como una autorización confiable anterior al corte.

En línea la revocación es inmediata en la siguiente petición. Un dispositivo realmente desconectado puede desconocerla hasta reconectar o vencer su autorización; no se promete borrado remoto instantáneo. Al detectarla se oculta la información del rancho. Se admiten las capturas anteriores al retiro con tiempo contrastable y permisos válidos entonces, sujetas a las demás reglas. Las posteriores se rechazan. Las inciertas se remiten a revisión del dueño/autoridad correspondiente, sin admitirlas solo por el reloj declarado.

La cola anterior se recibe por un canal autenticado de entrega restringida, que solo permite entregar esos pendientes y consultar sus acuses, sin devolver datos del rancho ni conceder acceso general. Tras recepción durable, incluida la cuarentena si corresponde, se eliminan del dispositivo las copias del rancho para esa cuenta. Antes del acuse se conservan únicamente pendientes cifrados e inaccesibles para consulta/edición. Una suspensión de seguridad global se tramita por soporte antes de aceptar esa entrega.

Al cerrar sesión se conservan las colas por cuenta. Una cuenta nueva en el teléfono no las hereda. Al vencer la semana se bloquean todas las operaciones de negocio y se conservan los pendientes, permitiendo reconectar para validarlos. Reiniciar o reinstalar no renueva la vigencia; una reinstalación sin copia de los pendientes puede perderlos y debe advertirse.

### 4.4 Conflictos, lotes y reintentos

Cada operación mantiene identidad estable, autor, ámbito, versión base, fecha efectiva, marca de captura y acuse. No se usa el reloj del teléfono como criterio universal de “último gana”. Los eventos independientes se agregan sin reemplazarse. Cambios concurrentes de campos distintos pueden combinarse si no rompen una regla; dos cambios al mismo campo o a un evento protegido generan Conflicto.

La interfaz muestra valor actual, propuesta, fechas y estado, sin revelar ámbitos ajenos. Resuelve el dueño con permiso, salvo eventos que requieren asociación o valoración veterinaria. Una muerte, venta, transferencia, filiación, cierre de periodo o revocación siempre aplica sus reglas aunque una operación sea la última recibida.

La sincronización empieza automáticamente al recuperar conexión y mientras la app pueda ejecutarse; se permite Sincronizar ahora y Reintentar. No se promete ejecución permanente en segundo plano si el sistema operativo la suspende. Reintentos de red a 5, 15, 60 segundos y después cada 5 minutos con variación, hasta recuperar servicio; errores de validación requieren corregir o resolver, no un bucle automático.

Estados visibles por registro: En dispositivo, Enviando, Confirmado, Pendiente de evidencia, En revisión, Conflicto y Rechazado. Se conserva el motivo y el siguiente paso. Un acuse perdido se consulta por identidad antes de crear otra operación. Si 8 de 10 registros están confirmados, solo se reintentan los otros 2. Un parto y sus crías se confirman como unidad; un envío de lotes sanitarios registra explícitamente sus miembros y resultados, sin declarar aplicado lo que no se aceptó.

Datos recibidos con foto pendiente no se vuelven a dar de alta al reenviar el archivo. La evidencia lleva identidad, tamaño y comprobación de integridad. No se puede anunciar sincronización completa si faltan registros, archivos o revisiones. La lista de pendientes permite conocer el total por cuenta y rancho, sin perder la protección de accesos revocados.

<a id="datos"></a>

## 5. Ficha, genealogía y estados del animal

### 5.1 Identificadores y datos mínimos

| Dato | Regla funcional y formato |
|---|---|
| Identidad interna | Permanente, generada por el sistema, conservada al transferir; no se exige memorizarla |
| Folio del rancho | Lo captura el usuario; 1 a 20 caracteres alfanuméricos, guion o guion bajo. Se recortan espacios y se comparan sin distinguir mayúsculas. No se reutiliza un folio del mismo rancho, aunque el animal ya no esté activo |
| Folio al transferir | Se conserva el folio de origen en historia y se asigna uno disponible en destino; no cambia la identidad del animal ni se afirma unicidad global del folio local |
| Arete de manejo | Opcional al nacimiento; número/texto de hasta 32 caracteres. Se registra emisor, tipo y fecha cuando proceda. La unicidad se comprueba en su rancho y tipo |
| SINIIGA u otro identificador oficial | Opcional hasta obtenerlo; texto preservado con ceros iniciales, emisor y evidencia. Un mismo identificador oficial completo no se asigna a dos animales diferentes. No se inventa un número ni se declara validado por el gobierno solo por capturarlo |
| Chip | Texto de hasta 64 caracteres, opcional; se comprueba duplicidad si se utiliza como identificador individual |
| Folio genealógico | Opcional, con asociación emisora y documento; no es equivalente a SINIIGA ni al folio de manejo |
| Sexo | Macho o Hembra; No determinado solo en ficha provisional, con alerta para completar |
| Raza | Lista versionada central: Blackbelly, Charollais, Dorper, Dorper blanco, Dorset, Hampshire, Katahdin, Pelibuey, Rambouillet, Suffolk, Cruza, Otra y No identificada |
| Color | Lista descriptiva central: Blanco, Negro, Café, Gris, Combinado, Otro y No identificado; no se presenta como clasificación genética |
| Fecha de nacimiento | Fecha conocida o edad aproximada en años/meses con fecha de estimación. No se convierte una edad aproximada en un nacimiento exacto ficticio |
| Motivo de ingreso | Nacimiento, Compra, Transferencia, Donación o Regularización; cada motivo activa el flujo y evidencia correspondiente |
| Madre/padre | Identidad conocida, registro externo documentado, presunto o desconocido, con grado de certeza |
| Criador/propietario | Criador histórico separado de custodio/propietario declarado actual y periodos de permanencia |
| Peso | Kilogramos con hasta 2 decimales, fecha efectiva, tipo de hito y responsable |
| Medición reproductiva | Circunferencia testicular en cm con hasta 2 decimales, fecha y responsable, cuando corresponda; sin aptitud automática por su valor |
| Fotografía | Obligatoria para una ficha completa de nacimiento o compra, con provisionalidad si falla; no se exige para muerte, aislamiento o reintegración |

Las listas de raza y color son fijas para usuarios de campo; su actualización requiere una versión central revisada por el responsable de catálogo y asesor veterinario, sin cambiar registros pasados. Otra y No identificada permiten describir la limitación sin inventar raza. El catálogo inicial de razas se apoya en poblaciones documentadas, no prueba pureza racial. [S-11]

Los valores numéricos deben ser finitos y positivos; los pesos admiten de 0.01 a 9,999.99 kg como límite técnico de captura, no como rango normal ovino. Los rangos biológicos y alertas por raza/edad son parámetros profesionales; un valor extraordinario pide confirmación y motivo. No se declara normal un peso solo por caber en el formato. No se obliga a capturar cero cuando falta una medición.

Un animal comprado requiere folio, sexo, raza, color, peso actual, fecha de ingreso, propietario y fotografía. Admite edad aproximada en años/meses y madre/padre desconocidos. Si no se pudieron obtener todos los datos, se conserva como alta provisional con faltantes visibles. Una foto fallida mantiene Pendiente de evidencia y alerta hasta adjuntarla sobre la misma ficha. Los datos de nacimiento de un comprado no se inventan a partir de su peso actual.

La rectificación de un folio por error exige permiso de edición, motivo, comprobación de unicidad e historial del anterior. No se cambia la identidad interna. No existe un botón general de eliminar animales: se registra el estado real o se anula un alta errónea mediante el procedimiento correspondiente.

### 5.2 Identificación física y genealogía

El arete no es de edición libre. Ante pérdida, daño o captura incorrecta, el dueño registra solicitud de rectificación/reposición con motivo y evidencia disponible. Un técnico competente revisa un identificador institucional u oficial; si se trata de manejo interno independiente, confirma el dueño autorizado. Se conserva el número anterior como retirado, fecha, causa y vínculo al mismo animal. OviApp registra el trámite; no fabrica ni expide identificación oficial o permiso de movilización. [S-05]

La genealogía muestra padres, abuelos y bisabuelos. Un progenitor externo conocido tiene un registro de referencia con identidad, emisor/folio y evidencia; uno desconocido se muestra como Desconocido. Borrego externo identifica al externo, no a todas las ausencias. No se fusionan por nombre o raza. Consultar un ancestro no abre datos privados de su rancho de origen.

Se rechaza ser progenitor de sí mismo o crear ciclos. Con fechas exactas, un progenitor no puede nacer después que su descendiente; estimaciones o datos dudosos generan revisión. Las incompatibilidades de sexo/filiación requieren corrección documentada, no modificación silenciosa. No se certifica parentesco, pureza o ausencia de consanguinidad a partir de información incompleta.

### 5.3 Estados independientes y mediciones

El estado del inventario, etapa administrativa, condición reproductiva, lactancia, estado sanitario y ubicación se manejan por separado. Un adulto puede estar en tratamiento; una madre puede estar gestante y tener otra condición registrada. Las validaciones impedirán combinaciones imposibles sin confundir dimensiones.

| Dimensión | Estados y disparadores |
|---|---|
| Inventario | Activo, Transferencia pendiente, Salido por venta/transferencia/donación, Extravío reportado, Muerto, Sacrificado y Alta anulada; las reservas pendientes no sacan al animal |
| Etapa | Lactante para cría conocida aún no destetada; Recría tras destete y menos de 6 meses; Joven desde 6 a menos de 12; Adulto desde 12 a menos de 72; Mayor desde 72 meses |
| Aptitud reproductiva | No evaluada, Apta, No apta o Requiere reevaluación; siempre por evaluación veterinaria |
| Gestación | Sin diagnóstico, Expuesta/empadre registrado, Gestación confirmada, Gestación finalizada por parto o por pérdida documentada |
| Lactancia de la madre | Ciclo con crías lactantes, Ciclo finalizado por destete y Sin crías activas/requiere revisión |
| Sanidad | Sin alerta registrada, En tratamiento, Aislado y Reintegrado; no equivalen a certificado de buena salud |
| Ubicación | Corral actual o Sin corral asignado; los eventos sanitarios/de movimiento conservan su contexto, sin exigir un historial general de cambios de corral |

Los umbrales de edad son agrupaciones administrativas iniciales de producto, no edades universales de pubertad, fertilidad o descarte. Se versionan y pueden adaptarse por programa validado; una edad aproximada muestra categoría estimada. En animales comprados no se deduce lactancia por faltar un destete histórico: se declara su situación de ingreso y, si falta información, Por confirmar. La aptitud no se deriva automáticamente de esas categorías.

La cría deja de considerarse lactante al registrar su destete real, aunque no coincida con la fecha prevista. Cuando todas las crías activas quedan destetadas, el ciclo de crianza de la madre se finaliza administrativamente. Si todas mueren, se marca Sin crías activas/requiere revisión veterinaria; no se afirma que la producción de leche se detuvo instantáneamente ni se asigna una dieta clínica a ciegas.

Un aborto/pérdida gestacional se registra como evento con fecha, responsable y motivo conocido o pendiente; no crea crías nacidas ni se confunde con mortalidad de nacidos vivos. La captura puede reportarla personal habilitado; la valoración clínica la confirma el veterinario.

Hitos de peso: nacimiento y peso actual en compra para ficha completa; destete cuando se registra; 60, 120 y 150 días son seguimientos recomendados, no inventados si no se tomaron. Cada medición conserva su fecha real y edad real/estimada. Para seleccionar una medición representativa se usa la más cercana al hito dentro de ±7 días para 60 y ±15 días para 120/150; empate: menor distancia, luego la más temprana. Son ventanas administrativas de selección, no una conversión del peso a la edad exacta. Se muestran fecha y distancia al hito. No se interpola peso sin metodología expresamente validada.

La evaluación reproductiva requiere animal, fecha, veterinario, resultado, observaciones y evidencia/mediciones pertinentes al protocolo utilizado. Revisión sugerida por el profesional; no se impone una periodicidad clínica universal. Se conservan evaluaciones anteriores. Cambiar una muerte, destete o gestación recalcula las vistas derivadas sin borrar los eventos originales.

<a id="sanidad"></a>

## 6. Sanidad, alimentación y destete

### 6.1 Registro sanitario

Datos obligatorios por aplicación: animal o lista exacta del lote, fecha efectiva, producto y versión, dosis numérica mayor que cero, unidad, vía, responsable de aplicación y motivo/tipo de evento. La próxima aplicación es opcional si no corresponde otra dosis. La aplicación por lote permite excluir animales y conserva la lista realmente aplicada; una exclusión no se modifica después por cambiar el lote.

Un trabajador habilitado captura, pero no valida ni corrige la cartilla clínica. Dueño o veterinario autorizado pueden corregir datos administrativos con historial; diagnóstico, prescripción, cambio de indicación, validación de aptitud o criterio nutricional profesional requieren veterinario. El responsable de aplicación puede ser diferente del usuario que transcribe y ambos quedan identificados.

El veterinario puede agregar medicamentos/vacunas utilizables en todos los ranchos que atiende con acceso vigente. Datos mínimos: nombre, tipo y unidad de dosis. Además se registran principio activo, concentración, vía, fabricante y referencia cuando se conozcan; sin información suficiente no se generan conversiones o recomendaciones de dosis. El catálogo reutiliza la definición del producto, no comparte tratamientos o pacientes privados entre ranchos.

Unidades iniciales: mL, L, mg, g, kg, UI y dosis/unidad comercial identificada. La cantidad admite hasta 3 decimales; no se compara ni convierte mg a mL sin concentración explícita y verificada. Productos se versionan y desactivan sin cambiar aplicaciones históricas. La dosis no se calcula automáticamente a partir de una etiqueta incompleta.

Periodo de retiro registrado por el veterinario conforme a producto, especie, indicación y tratamiento utilizado: días de espera y fecha de última aplicación, con destino carne/leche por separado cuando corresponda. Cada nueva aplicación actualiza su fecha de finalización. Si concurren tratamientos se muestra el fin más restrictivo de cada destino. Un dato desconocido muestra Retiro no verificado, nunca cero. El periodo se relaciona con la última aplicación y con residuos en alimentos; OviApp no prescribe sus valores. [S-06]

El retiro genera alerta, no impide registrar un hecho real como venta o sacrificio. El movimiento exige reconocer el aviso y dejar responsable, motivo y documentación aportada; no se declara autorizado sanitariamente por aceptar el aviso. No se muestra “apto para consumo” por cálculo automático. La movilización, destino alimentario y documentos aplicables los verifica el responsable competente.

Aislamiento y reintegración: dueño, veterinario o trabajador con el permiso específico. En ambos se exigen fecha, motivo y responsable; sin fotografía. No conceden al trabajador validación clínica general. Reintegrar no borra alertas de tratamiento o retiro ni invalida una indicación veterinaria aún vigente. Si existe una restricción profesional documentada, se registra la discrepancia y se solicita revisión, sin ocultar el estado factual capturado.

### 6.2 Evidencia e imágenes

JPEG, PNG y WebP hasta 5 MB por imagen ya procesada para envío. La app puede convertir fotografías de cámara a un formato admitido y comprimirlas con vista previa; si se pierde legibilidad se pide otra toma. Se valida contenido real y decodificación, no solo extensión. Se elimina metadato de ubicación no necesario. No se aceptan imágenes con contenido ejecutable.

Los objetos S3 son privados. La API autoriza cada acceso y la descarga temporal vence en máximo 5 minutos. Exportar una foto exige permiso equivalente al registro. Cambiar el nombre de una URL no permite consultar otro rancho. Evidencia confirmada se versiona; una sustitución mantiene la anterior según retención. La foto no se elimina por un error de subida de otra.

Nacimiento, compra y publicación completa requieren evidencia; muerte, aislamiento y reintegración no incluyen foto en su formulario. Correcciones aceptan foto o documento pertinente al cambio con justificación si no existe evidencia visual. Campeonatos quedan como observaciones/evidencia genérica de ficha, sin módulo de competencia, puntuación ni certificación en esta versión.

### 6.3 Ingredientes, fórmulas y perfiles de requerimiento

El módulo permite gestionar datos y comparar fórmulas. No incluye diagnóstico ni receta generada sin profesional. Mantiene versiones de ingrediente, análisis y precio aunque no exista bitácora diaria de dieta realmente consumida.

Un ingrediente contiene nombre, unidad de compra, conversión documentada a kg, precio MXN/kg de alimento tal como se suministra, fracción de materia seca, análisis de nutrientes con unidades/base, fecha, fuente y responsable. Un dato ausente queda desconocido. El veterinario competente o asesor de nutrición designado valida análisis y perfiles; el dueño gestiona existencia, precios y borradores sin certificarlos clínicamente.

La fórmula tiene nombre, versión, lista de ingredientes, proporciones, base de cálculo, perfil destino, cantidad diaria propuesta por animal, vigencia, autor y validador. Las fracciones tal como se suministra suman 1 con tolerancia numérica 0.000001. Se rechazan cantidades negativas o un total distinto fuera de esa tolerancia. La versión aprobada queda inmutable; se crea otra para modificarla.

Un perfil de requerimientos identifica especie, categoría, peso/condición y situación fisiológica aplicables; nutrientes y límites mínimos/máximos, restricciones de ingredientes, fuente, unidades, versión y vigencia. No se predeterminan porcentajes de proteína, energía o cantidad de alimento como adecuados para todo ovino. Sin perfil y análisis suficientes el resultado es No evaluable; no “cumple” por validar solo lo que tiene datos. La distinción entre materia seca y alimento tal como se suministra sigue la base de formulación declarada. [S-07]

Cálculo técnico de composición:
- Para fracción fresca x de cada ingrediente, materia seca d, proteína p en g/kg de materia seca y energía e en MJ/kg de materia seca: D = suma(x × d).
- Proteína de la mezcla en g/kg de materia seca = suma(x × d × p) / D.
- Energía en MJ/kg de materia seca = suma(x × d × e) / D.
- Costo por kg fresco = suma(x × precio por kg fresco).
- Si D es cero, falta un nutriente obligatorio o la base no es comparable, no se calcula un cumplimiento.
- Una sustitución conserva y muestra la versión anterior, resultados, restricciones incumplidas y costo. Aprobación profesional solo si todas las restricciones del perfil aplicable están evaluadas y el profesional la valida.

Ejemplo exclusivamente sintético para pruebas de software, no dieta para animales: A tiene d=0.90, p=100, e=10, precio=6; B tiene d=0.90, p=200, e=12, precio=10. Con 60% A y 40% B, D=0.90, proteína=140 g/kg MS, energía=10.8 MJ/kg MS y costo=7.60 MXN/kg fresco. Un perfil ficticio que exige proteína entre 130–160 y energía entre 10.5–11.5 produce cumplimiento aritmético de esas dos condiciones, sin acreditación nutricional real.

Si B se cambia por C con d=0.90, p=150, e=11 y precio=8, proteína=120, energía=10.4 y costo=6.80: incumple ambas condiciones del perfil ficticio. Una fórmula 60% A + 50% B se rechaza por sumar 110%. Una fórmula sin análisis de un nutriente exigido es No evaluable. Los ejemplos no sustituyen los perfiles y casos aprobados para el rancho real.

La asignación de dieta respeta etapa y condición, con posibilidad de ajuste individual por personas autorizadas. Si varias condiciones compiten y no hay perfil combinado validado, se solicita revisión; no se suman recomendaciones independientes. Un cambio clínico conserva la dieta anterior identificada como pendiente de reevaluación hasta asignar otra; no se inventa una nueva dosis de alimento.

### 6.4 Destete y avisos

Duración inicial de referencia: 75 días desde nacimiento. Dueño o encargado con permiso de configuración puede modificarla para su rancho, con motivo y versión. Se aplica por defecto a nacimientos futuros. Para crías existentes se muestra una vista previa de nuevas fechas y solo se actualizan mediante confirmación expresa; nunca se cambia un destete ya realizado.

Aviso dentro de la app 7 días antes, en la fecha prevista y después como pendiente; notificación del dispositivo opcional si el usuario la habilita. La ausencia de notificación no cambia el estado. Reciben dueño y trabajadores encargados con permisos; se puede silenciar un aviso sin registrar un destete ficticio.

Al confirmar se registra animal, fecha real, peso conocido o falta de medición justificada, destino/corral y responsable. Se puede destetar una parte del parto; se actualizan solo esas crías. La madre conserva el ciclo con crías lactantes hasta terminar las activas. Si falta una dieta validada para la nueva etapa se permite el evento y se muestra revisión nutricional pendiente.

<a id="movimientos"></a>

## 7. Conservación, bajas, ventas y transferencias

### 7.1 Conservación y privacidad

No hay eliminación general de fichas. Los hechos erróneos ya guardados se anulan o corrigen con rastro; los borradores sin confirmar sí pueden descartarse. Las fichas de animales muertos, vendidos o transferidos conservan identidad, eventos y genealogía con acceso acotado.

Política inicial de producto, sujeta a la evaluación jurídica de puesta en servicio, sin presentarla como un plazo legal universal:

| Información | Conservación y tratamiento |
|---|---|
| Historia animal y auditoría de negocio | Durante la operación del rancho y al menos 5 años tras su cierre definitivo; después se revisa archivo/disociación. Las referencias genealógicas necesarias para descendientes se preservan sin datos personales innecesarios |
| Datos de contacto de cuentas | Mientras exista finalidad activa; al cancelar se bloquean y tramitan supresión/disociación según caso y obligaciones documentadas |
| Auditoría de acceso y seguridad | 180 días disponibles para investigación; acceso de operación restringido |
| Documentos de evidencia | Mismo plazo y permiso del hecho respaldado; no pueden permanecer públicos por desvincularlos de una pantalla |
| Recuperación/verificación | Secretos con vigencia propia; no se conservan códigos en texto ni se incluyen en historial de negocio |
| Borradores descartados y archivos temporales | Eliminación al descartar; temporales huérfanos como máximo 7 días |
| Copias de respaldo | Rotación de 35 días; una solicitud de eliminación se registra para reaplicarla si se restaura una copia anterior |

El registro de cambios no puede editarse por quienes lo consultan. Se conserva dato anterior/nuevo, acción, causa, actor, fecha efectiva, fecha de servidor, ámbito y referencia de resolución. Los historiales de campos restringidos mantienen su protección. Los registros técnicos no contienen contraseñas, secretos, tokens o fotografías completas. La protección y retención de bitácoras sigue el principio de registrar lo necesario, controlar lectura y definir su disposición. [S-08]

La retirada de un usuario elimina sus copias locales tras entregar pendientes anteriores válidos, según 4.3; no borra la historia central del rancho. La cancelación de una cuenta no elimina animales de otros usuarios. El autor puede conservar una referencia disociada cuando sea necesario preservar la trazabilidad.

Una asociación que pierde afiliación deja de recibir hechos nuevos. Solo conserva un expediente congelado de lo efectivamente compartido y tramitado durante el vínculo, para la finalidad informada, hasta el plazo de archivo aplicable; no acceso vivo perpetuo al rancho. Vencido el plazo o extinguida la finalidad se revisa eliminación/disociación. No se muestran datos añadidos o modificados después de salir. Si un productor conserva copia de un trámite, no adquiere acceso a datos institucionales de terceros.

Antes de recabar datos reales se identifica la entidad operadora, el responsable de cada tratamiento, finalidades, medios de contacto, transferencias necesarias y atención de derechos de acceso, rectificación, cancelación y oposición. La retención no anula esos derechos. Se ofrece solicitud verificable desde la cuenta o soporte, con acuse y seguimiento; revisión jurídica determina excepciones justificadas y plazos aplicables. No se publican credenciales o documentos personales en las ofertas. [S-09]

### 7.2 Mortalidad y anulación

Registro de muerte: animal, fecha efectiva y responsable obligatorios; causa conocida o Pendiente, sin fotografía. Se conserva hora conocida si existe; si solo se sabe la fecha, se identifica esa precisión. El estado deja de ser vivo desde el hecho y se mantiene en historia y genealogía. No se sustituye su fecha por el día que llegó la sincronización.

Capturan dueño, trabajador o veterinario con permiso y ámbito. Completar causa después conserva el cambio y no hace reaparecer al animal. En ranchos afiliados, corrección de fecha/causa y anulación se solicitan a asociación y las resuelve administrador/técnico dentro de su ámbito; en independientes las realiza dueño o trabajador con permiso de corrección. La opinión veterinaria puede respaldar el motivo sin conceder resolución institucional.

La anulación por registro equivocado exige motivo, referencia de muerte y versión; devuelve el animal a su situación válida anterior si no existen movimientos incompatibles. Con una salida posterior o muerte ya anulada, se muestra conflicto para resolución; no se suman animales por repetir el botón. Queda la muerte original marcada anulada y su autor/resolutor. Una muerte real no se borra para mejorar indicadores.

Una corrección retroactiva recalcula inventario e indicadores de los periodos afectados y genera aviso a responsables de cierres; no modifica automáticamente documentos financieros o informes ya emitidos sin una versión de rectificación.

### 7.3 Otras salidas

Se registran venta externa, transferencia, donación, sacrificio y extravío. Datos comunes: animal/lote exacto, fecha efectiva, motivo, responsable y documentación disponible. Sacrificio registra destino y evidencia documental cuando proceda; no exige foto del animal muerto. Extravío tiene Reportado, Recuperado o Cierre, con fechas y responsable. Se muestra separado del stock disponible para movimiento, sin contabilizarlo automáticamente como muerto.

Una salida errónea se rectifica con autoridad de movimiento y auditoría. Una venta ya aceptada por otro dueño no se deshace unilateralmente: requiere devolución o rectificación de ambas partes, sin borrar los periodos anteriores. Muerte o sacrificio reales son estados terminales del inventario vivo; solo una anulación por error documentado puede revertirlos.

La venta a un comprador sin cuenta registra destinatario externo mínimo y la salida. No crea una cuenta, una UPP ni una firma de aceptación ficticias. Si el animal se incorpora más adelante a OviApp, se vincula a su identidad anterior cuando el nuevo dueño acredita la relación y los permisos, en vez de duplicar SINIIGA o inventar genealogía.

### 7.4 Transferencia entre ranchos

Un trabajador con permiso puede preparar un borrador; un dueño del origen confirma. El dueño del destino acepta. Se verifica identidad del animal, pertenencia actual, destino, folios propuestos, fecha de entrega, motivo, estado sanitario/alertas y evidencias necesarias. Estar afiliados a la misma asociación no permite mover animales entre ranchos sin aceptación.

Estados: Borrador, Pendiente de aceptación, Aceptada, Rechazada, Cancelada y Caducada. La pendiente vence a los 7 días; no saca el animal del inventario y reserva su movimiento para evitar dos transferencias simultáneas. Se puede cancelar antes de aceptar. La falta de aceptación no se interpreta como recepción.

La aceptación se realiza en línea. Cambia el periodo de pertenencia de origen a destino de forma atómica y una sola vez. La fecha efectiva de entrega se acuerda y registra; no puede quedar en el futuro si se declara concluida. Un hecho pasado se admite con justificación y comprobación de que no cruza eventos incompatibles; si requiere reconstruir propietarios o registros posteriores pasa a revisión.

Se conserva identidad global del animal y folios históricos. En destino se solicita folio único; una colisión impide confirmar hasta elegir otro, sin cambiar folio de un animal ya existente allí. Un lote se muestra con todas sus excepciones antes de aceptar; la confirmación de ese lote es atómica. Para aceptar solo algunos se crea una lista reducida explícita, sin declarar transferidos los demás.

El comprador accede al historial propio del animal necesario para su manejo y genealogía, respetando datos personales y financieros ajenos. El vendedor conserva copia histórica hasta la fecha efectiva de salida, sin eventos privados posteriores. Las correcciones autorizadas de un hecho anterior se notifican a las partes con ámbito histórico pertinente y quedan versionadas.

El sistema muestra los avisos sanitarios y la documentación aportada. Registrar la transferencia no expide un certificado de movilización, no confirma cumplimiento normativo y no sustituye trámites ante la autoridad. Los procedimientos de identificación y movilización son externos al software. [S-05]

<a id="economia"></a>

## 8. Indicadores y finanzas

### 8.1 Indicadores comprometidos

Todos muestran rancho, periodo/cohorte, fecha de corte, fórmula, numerador, denominador, versión y calidad de datos. No se comparan ranchos usando poblaciones o periodos distintos sin advertencia. “Sin datos” no se convierte en cero. Las correcciones tardías producen una nueva versión del resultado.

| Indicador | Fórmula y población | Ejemplo sintético esperado |
|---|---|---|
| Inventario vivo al corte | Identidades activas cuya entrada efectiva es anterior o igual al corte y sin muerte/salida efectiva anterior o igual | Inicio 100 + 10 nacidos vivos + 5 compras − 2 muertes − 3 salidas = 110; operaciones anuladas no cuentan |
| Preñez por campaña | 100 × hembras con gestación confirmada / hembras únicas expuestas de la campaña, con fecha de diagnóstico de corte y cobertura visible | 8 de 10 = 80%; 2 sin diagnóstico se muestran, no se declaran negativas |
| Parto por gestación confirmada | 100 × episodios de gestación que concluyeron en parto / episodios confirmados de una cohorte con seguimiento concluido | 7 partos de 8 episodios concluidos = 87.50% |
| Prolificidad | Total de crías nacidas, vivas y mortinatas identificadas, / partos válidos del periodo | 11 nacidas en 7 partos = 1.57 crías/parto |
| Mortinatalidad | 100 × mortinatos / total de crías nacidas en los partos de la cohorte | 1 de 11 = 9.09% |
| Mortalidad de nacidos vivos antes del destete | 100 × crías nacidas vivas fallecidas antes de su destete / nacidos vivos de la cohorte; se indica si queda seguimiento abierto | 1 de 10 = 10%; si alguna sigue lactante, resultado provisional |
| Mortalidad general del periodo | 100 × animales que murieron vivos durante el periodo / identidades distintas que estuvieron vivas en el rancho en algún momento del periodo | 2 de 115 en riesgo = 1.74%; salidas no son muertes |
| Ganancia diaria de peso | (Peso posterior − peso anterior) / días reales entre mediciones del mismo animal | (30 − 10)/100 = 0.20 kg/día; fechas iguales: No calculable |
| Tasa de destete por cohorte | 100 × crías destetadas / nacidos vivos del conjunto, con cierre/seguimiento visible | 9 de 10 = 90% |
| Saldo de caja del periodo | Ingresos cobrados − egresos pagados en MXN | 10,000 − 4,700 = 5,300 MXN; no se llama utilidad neta |
| Costo alimentario previsto | Cantidad diaria planificada × precio vigente de fórmula × animales × días | 2 kg × 7.60 × 10 × 5 = 760 MXN previstos, no consumo comprobado |

Los ejemplos son conjuntos independientes salvo cuando se expresa una misma cohorte. En preñez se muestra cobertura diagnóstica; no se infiere infertilidad de un dato faltante. En tasas de seguimiento inconcluso se muestra Provisional. No se atribuye a una fecha de corte una gestación o destete ocurrido después.

Porcentajes a 2 decimales; valores base se calculan sin redondeos intermedios. Un denominador cero produce No calculable y explica la causa. Valores negativos de ganancia pueden ser un dato real o error y se marcan para revisión; no se fuerzan a cero. No se calcula duración o costo por kg de ganancia sin los datos de entrada completos. La definición de estos indicadores es administrativa y debe cotejarse con el programa de la asociación antes de utilizarlos como evaluación oficial.

### 8.2 Registro económico

Moneda inicial MXN. Montos con hasta 2 decimales; cantidades y costos unitarios conservan precisión suficiente y el total de línea se redondea a centavos mediante mitad hacia arriba. No se suman monedas distintas ni se presenta conversión de cambio inventada.

Modelo inicial de caja administrativa: se registran cobros y pagos efectivamente realizados, fecha, categoría, descripción, importe, responsable, contraparte mínima y comprobante opcional. Una obligación pendiente se muestra como compromiso, sin contarse cobrada/pagada. Fecha del hecho y fecha de pago son distintas cuando corresponda.

Categorías iniciales de ingreso: venta de animales, venta de productos, servicios, apoyos y otros identificados. Egresos: alimentación, compra de animales, medicamentos/sanidad, mano de obra, transporte, mantenimiento, servicios e inversión/equipo. Se distingue inversión de gasto operativo en reportes; sin depreciación validada no se denomina utilidad contable.

Cada asiento pertenece a un rancho y puede referir animal, lote, movimiento y periodo. Reparto compartido: directo por animal/lote cuando se conoce o proporcional a animal-día elegible del periodo; se guarda criterio y versión. Los centavos residuales se asignan de forma determinista y el reparto debe sumar el total original. Un reparto no crea egresos duplicados.

Dueño y encargado con permiso financiero capturan; un trabajador ordinario o veterinario no recibe acceso automático. Administrador/técnico de asociación solo accede si existe una finalidad y concesión financiera expresa. La vista de un animal transferido no muestra cuentas privadas de otros propietarios.

Ejemplo de caja: ingreso cobrado 10,000; alimentación 3,000, medicamentos 500, transporte 200 y mano de obra 1,000: egreso 4,700 y saldo 5,300. Compra de equipo se muestra aparte y también afecta caja al pagarse, sin mezclarse silenciosamente con margen operativo.

Los precios y fórmulas nutricionales conservan sus versiones. Sin bitácora de consumo real, alimento planificado es presupuesto; gasto observado proviene de pagos registrados. No se presenta un costo previsto como alimento consumido ni como utilidad neta.

### 8.3 Cierre y corrección financiera

Periodos mensuales con borrador, preparación y revisión por el encargado habilitado, y cierre por un dueño autorizado en línea. Un periodo cerrado no se sobrescribe: se realiza ajuste compensatorio con motivo y referencia, o reapertura autorizada y versionada por el dueño. Asociación no puede reabrir finanzas privadas por aprobar un nacimiento.

Un reintento no duplica un asiento. La venta puede proponer un ingreso enlazado, pero solo se contabiliza como cobrado cuando se confirma importe y pago; una transferencia interna sin dinero no crea ingreso o gasto. Anular una venta o una muerte no borra automáticamente pagos ya ocurridos: se revisan o compensan por separado.

Los reportes muestran alcance de costos, partidas sin clasificar y pagos pendientes. No se emiten CFDI, dictámenes tributarios ni estados financieros certificados. La integración contable o fiscal externa queda fuera de esta versión.

<a id="excel"></a>

## 9. Excel y portabilidad

### 9.1 Plantilla propia y límites

Importación y exportación incluidas, mediante XLSX sin macros y plantilla OviApp v1. No se ha recibido la Sábana ni Proyección históricas originales; no se declara compatibilidad exacta con sus columnas, fórmulas o resultados. Su ausencia no impide la plantilla propia ni los cálculos de 8. Una futura adaptación exige muestras anonimizadas y cotejo; no se atribuye la nueva plantilla a una asociación o a los PDF.

Cada libro incluye Metadatos: versión de plantilla, rancho, fecha de corte, zona horaria, usuario exportador y condición de copia. Las fechas se intercambian en formato ISO AAAA-MM-DD; fechas/horas con zona explícita. Identificadores y teléfonos son texto para conservar ceros. Importes y pesos son números, no fórmulas ejecutables. Celdas que comiencen como fórmulas se exportan como texto cuando son datos de usuario.

| Hoja | Columnas de la versión 1 | Campos obligatorios al importar |
|---|---|---|
| Animales | id_oviapp, id_externo, folio, sexo, raza_codigo, color_codigo, motivo_ingreso, fecha_ingreso, fecha_nacimiento, edad_anios, edad_meses, fecha_estimacion, madre_id_o_ref, padre_id_o_ref, certeza_filiacion, arete, siniiga, chip, criador_ref, propietario_ref, estado_registro | id_externo estable, folio, motivo y fecha de ingreso; datos de ficha completa o provisionalidad explícita. Registro de nacimiento entra por el flujo de partos, no creando madres/crías sueltas sin evento |
| Partos | id_externo, madre_ref, gestacion_ref, fecha_parto, crías_refs, nacidos_vivos, mortinatos, motivo_historico, evidencia_ref | Identidad externa, madre, fecha, fichas referidas y conteo coherente; extemporáneos afiliados quedan para revisión |
| Pesos | id_externo, animal_ref, fecha_medicion, peso_kg, hito, responsable_ref | Todos salvo hito si es pesaje ordinario; valor positivo y fecha válida |
| Sanidad | id_externo, animal_ref, fecha_aplicacion, producto_ref, version_producto, cantidad, unidad, via, responsable_ref, motivo, proxima_fecha | Todos salvo próxima fecha; una fila por animal realmente aplicado |
| Finanzas | id_externo, fecha_hecho, fecha_pago, tipo, categoria, descripcion, importe_mxn, contraparte_ref, animal_o_lote_ref, comprobante_ref, estado_pago | Identidad, fecha de hecho, tipo, categoría, descripción, importe y estado; fecha de pago para cobrado/pagado |
| Movimientos | id_oviapp, animal_ref, tipo, fecha_efectiva, origen_ref, destino_ref, estado, responsable_ref | Exportación; una importación no confirma transferencias, ventas o muertes protegidas sin su flujo |
| Catalogos | código, nombre, versión, vigencia y unidades de catálogo | Solo lectura para el capturista; actualización por administración autorizada |
| Errores | hoja, fila, campo, código, explicación, severidad, acción requerida | Resultado de revisión; no se importa como datos |

Las fotos no se incrustan ni se exponen con URL permanente pública. Una referencia de evidencia exige entrega autenticada y comprobación del permiso; si falta, el registro conserva el faltante. El libro ordinario no exporta secretos ni documentos personales del soporte.

### 9.2 Validación, confirmación y repetición

Importación en línea por dueño o encargado autorizado, máximo 10 MB, 5,000 filas de datos y 20 MB descomprimidos; se rechazan macros, enlaces externos, archivos dañados y expansión abusiva. Exportaciones mayores se fragmentan por rango y conservan el corte; no se truncan sin avisar.

La carga primero simula: muestra nuevas filas, actualizaciones, posibles duplicados, datos faltantes y errores por campo. No ejecuta fórmulas, no da por verdadera una filiación y no abre ámbitos por cambiar el rancho en una celda. Referencias deben existir en ese ámbito o proceder de una hoja validada del mismo libro.

Cada importación incluye origen e identidad estable por fila. La repetición de una fila idéntica devuelve el mismo resultado. Una versión distinta pide comparar y confirmar; sin versión o identidad suficiente no actualiza por coincidencia de nombre. SINIIGA duplicado o folio ocupado genera revisión, no fusión automática.

La unidad de confirmación es una fila de evento o un grupo indivisible como parto y sus crías. Se permite aceptar solo unidades válidas después de una confirmación explícita, y se entrega un resumen completo. No se aplica media genealogía o medio parto. Los errores no admitidos conservan explicación sin cambiar datos centrales. Las actualizaciones se sujetan al control de versiones.

Permisos, cierres financieros, correcciones de nacimiento, estados terminales y aceptación de destino siguen siendo obligatorios. Importar no equivale a aprobar. El informe final muestra aciertos, errores, revisiones y acuses; el archivo original queda en expediente de importación durante 30 días y después solo el resumen auditable, salvo evidencia necesaria para un trámite.

Pruebas de intercambio: libro válido de dos animales y tres pesos; libro con folio repetido, fecha inválida, ámbito ajeno y fórmula maliciosa; repetición del libro válido sin duplicados; parto con una ficha inválida sin alta parcial. Los datos son sintéticos y la generación de esos archivos de ensayo corresponde a la implementación/QA, sin afirmar que se recibieron los originales.

La portabilidad de salida incluye identidades, relaciones, historial permitido, catálogos usados y manifiesto de evidencias por vía autenticada. Un cambio de proveedor puede reconstruir los datos sin depender del teléfono del desarrollador. No incluye secretos operativos ni datos de terceros que el solicitante no tenga derecho a obtener.

<a id="calidad"></a>

## 10. Requisitos no funcionales y operación

### 10.1 Condiciones de evaluación

Objetivos iniciales de diseño para dimensionar y probar la arquitectura elegida; si una prueba falla, se corrige y reevalúa antes de declarar aceptación. No se consideran capacidades ya demostradas.

| Dato | Objetivo de evaluación |
|---|---|
| Capacidad inicial | 50 ranchos, 1,000 animales activos por rancho, 1,000,000 de eventos históricos y 1,000 cuentas; crecimiento por ampliación del despliegue existente tras prueba de carga |
| Simultaneidad | 100 sesiones activas, 20 operaciones de negocio por segundo durante 15 minutos, sin pérdida ni mezcla de datos |
| Volumen diario de ensayo | 10,000 eventos y 1,000 imágenes; imágenes de 0.5 MB típicas y 5 MB para límite |
| Android | Android 10 o posterior; referencia de 4 GB de RAM y 2 GB libres para el caso offline completo; controles adaptados a pantalla de 360 px lógicos o superior |
| Portal | Chrome, Edge y Firefox en versión estable y anterior soportada; Safari estable soportado con comprobación de funciones; 360, 768 y 1,366 px de ancho |
| Conexión normal de ensayo | 5 Mbps bajada, 2 Mbps subida y latencia de 150 ms; también cortes de red y latencia de 1 segundo |
| Offline | 7 días sin red, límites y protección de 4.2; reloj alterado, reinicio, revocación y espacio insuficiente forman parte de QA |
| Idioma | Español de México, etiquetas familiares y ayuda contextual; fechas legibles y zona visible en trámites |
| Evidencia | Datos de prueba y usuarios de demostración separados de producción; nunca credenciales reales dentro de la documentación |

La compatibilidad técnica con una versión antigua de Android no implica que siga recibiendo parches del fabricante. Para datos reales se exige bloqueo del dispositivo, almacenamiento protegido y un equipo que mantenga actualizaciones de seguridad. No se obliga a un productor a comprar un dispositivo concreto sin haber comprobado su compatibilidad. Se publica una lista de dispositivos y navegadores ensayados al liberar; no se promete soporte offline si la función de almacenamiento está deshabilitada. Las versiones se revisan al menos cada 6 meses y se informa el fin de soporte con anticipación.

### 10.2 RNF medibles

Se conservan RNF-01 a RNF-04 originales. RNF-05 a RNF-10 continúan siendo adicionales respecto del levantamiento original; esta revisión les asigna objetivos de producto, sin afirmar aprobación formal o cumplimiento.

| ID | Exigencia | Criterio de aceptación |
|---|---|---|
| RNF-01 | Compatibilidad | Los flujos comprometidos completan el ensayo en la matriz publicada de Android/navegadores, sin bloqueo de consulta/captura por diseño de pantalla |
| RNF-02 | Separación y protección | Cero lecturas/cambios/evidencias/exportaciones de ámbito ajeno en pruebas de permisos, incluidos cambios de identificador, cuenta y caché; revocación según 4.3 |
| RNF-03 | Mantenimiento | Documentación de despliegue, restauración, diccionario, permisos, migraciones y entrega de acceso institucional; otra persona designada logra restaurar el ensayo sin ayuda privada del autor |
| RNF-04 | Usabilidad | Al menos 8 participantes, incluyendo 5 productores/trabajadores y 2 perfiles de asociación o veterinarios; 90% de tareas completas sin intervención, ningún error irreversible. Registrar peso en menos de 60 s y parto de dos crías en menos de 5 min, sin contar tiempo de pesar/fotografiar |
| RNF-05 | Rendimiento | Bajo carga de 10.1, p95 de consulta paginada ≤2 s, guardado sin archivo ≤3 s y consulta local ≤1 s; envío de foto de 5 MB ≤40 s con la conexión especificada; errores de servidor <1% excluyendo validaciones deliberadas |
| RNF-06 | Continuidad | Servicio previsto 24/7; objetivo inicial 99% mensual medido, mantenimiento informado incluido en la cuenta. RPO central ≤15 min; RTO ≤4 h en simulacro con respaldos. No se promete alta disponibilidad con una única EC2 |
| RNF-07 | Integridad/sincronización | Cero eventos duplicados al repetir una operación 20 veces o perder su acuse; cero partos parcialmente confirmados; 1,000 eventos pendientes sin foto se procesan ≤5 min con carga normal. Los conflictos no se resuelven destruyendo datos sin aviso |
| RNF-08 | Auditoría | El 100% de cambios sensibles y resoluciones tiene actor, ámbito, versión, motivo y tiempos; no se puede modificar el historial mediante permisos de captura |
| RNF-09 | Accesibilidad | Web con objetivo WCAG 2.2 AA; contraste mínimo de texto normal 4.5:1 y grande 3:1, etiquetas accesibles, teclado y foco; controles principales de 44 px CSS en Web y 48 px lógicos en móvil como objetivos de producto, sin confundirlos con el mínimo normativo |
| RNF-10 | Portabilidad | Una exportación autorizada y su diccionario permiten reconstruir el conjunto de prueba con sus relaciones y comprobar totales/identidades, sin revelar datos de otros ranchos |

Los objetivos de contraste y accesibilidad se apoyan en W3C; el tamaño elegido para controles principales es una decisión de usabilidad del producto, superior al mínimo de 24 px CSS con excepciones del criterio AA. Zoom al 200% no oculta acciones esenciales. Errores, estados y alertas usan texto e iconos, no solo color. [S-10]

Los mensajes indican qué ocurrió, si se guardó y qué hacer. El estado “Guardado en este teléfono” se distingue de “Sincronizado”. Antes de autorizar, transferir, cambiar dueños o anular, se muestra resumen y confirmación comprensible. La app evita mostrar UUID, códigos de excepción o términos de infraestructura como instrucciones al productor.

### 10.3 Respaldo y recuperación sin cambiar la arquitectura

PostgreSQL conserva respaldo base diario y archivo continuo de WAL fuera de la EC2, en almacenamiento protegido de AWS, con retraso máximo de archivo de 15 minutos. La política busca restaurar un punto del tiempo; un volumen persistente no equivale a un respaldo. S3 conserva versiones y protección contra eliminación accidental; las credenciales de operación no permiten borrar respaldos como tarea cotidiana. La posibilidad de restauración puntual de PostgreSQL se apoya en sus mecanismos de respaldo y WAL. [S-12]

Se conservan respaldos por 35 días, cifrados y con permisos mínimos. Deben incluir DB, manifiesto de evidencias, versiones de configuración necesarias y procedimiento para recuperar secretos por un canal seguro, sin incrustarlos en el respaldo documental. Archivos confirmados en S3 se reconcilian con la DB restaurada; objetos huérfanos o faltantes se informan, no se ocultan.

Restauración mensual en un entorno de ensayo aislado: validar identidades, partos/crías, permisos, inventario, asientos y muestra de fotos, con tiempos y corte recuperado registrados. Ante incidente se informa última captura central recuperable y posibles operaciones afectadas. Reenviar una cola no debe duplicar lo que ya existe. Se respetan solicitudes de supresión/disociación registradas después del respaldo restaurado.

RPO no protege datos que solo estaban en un teléfono no sincronizado. Pérdida o reinstalación sin copia puede perderlos; esa limitación se comunica al usuario. No se afirma pérdida cero cuando no existe tal garantía.

### 10.4 Responsabilidades y gasto

El responsable de producto es Ivan Ramos de la Torre para la definición actual; designa a los responsables funcionales y operativos antes de producción. La UAG acepta la demostración académica, pero no sustituye al operador de servicio ni al responsable de datos para uso institucional.

Debe existir un responsable de operación y suplente con acceso institucional a AWS, DNS, repositorios, respaldo y monitoreo; no se utiliza una cuenta personal de un alumno como único medio de continuidad. El contacto y horario de soporte se publican al activar cada asociación. Fallos críticos de pérdida de datos o exposición se atienden con prioridad inmediata; se informa estado de servicio y acciones, sin ocultar un incidente.

No se autoriza ningún gasto mediante este documento. Antes de desplegar con usuarios reales, el titular de la cuenta AWS aprueba presupuesto, región, capacidad y alertas de consumo al 50%, 80% y 100% del presupuesto registrado. No se supone costo cero ni suficiencia de una capa gratuita. Una alerta de gasto no borra datos ni apaga silenciosamente el servicio.

Se programan actualizaciones y revisión de vulnerabilidades, dependencias y permisos. Un hallazgo crítico de exposición o pérdida impide liberar la versión hasta corregirlo o contenerlo de forma comprobada. El entorno de demostración utiliza datos ficticios, una asociación inventada y el mismo modelo de roles, sin contaminar producción.

<a id="aceptacion"></a>

## 11. Aceptación y aprobación

### 11.1 Escenarios de comprobación

Todos son ensayos por ejecutar; esta revisión documental no los marca como aprobados. Se utiliza una asociación de prueba, dos ranchos A/B, un dueño por rancho, un codueño, un trabajador y perfiles veterinario, técnico y administrador. Los datos, tiempos y cantidades del ensayo son ficticios.

| Caso | RF/RNF | Condición y acción | Resultado que se debe comprobar |
|---|---|---|---|
| A-01 | RF-01/04; RNF-02 | Se invita a un teléfono sin cuenta; luego se registra, verifica y acepta | No hay acceso antes de aceptar; solo se concede el rancho y permisos vigentes, sin otra cuenta por rancho |
| A-02 | RF-02/03 | Se crea A independiente, luego solicita afiliación | A funciona antes de aceptar; pendiente/rechazo no impiden administrar. La afiliación no invita automáticamente a un veterinario |
| A-03 | RF-04 | Un trabajador intenta concederse administración o consultar B | Se rechaza incluso por petición directa a la API y no se filtran datos |
| A-04 | RF-05 | Dos animales en A usan folio ABC-1 y abc-1; otro en B usa ABC-1 | Segunda alta en A se rechaza; B la permite. Identidades globales distintas, sin perder ceros o folios originales |
| A-05 | RF-06 | Se indican tres crías y se cancela una ficha antes de guardar | Quedan dos fichas y total dos, sin animal huérfano ni solicitud de corrección |
| A-06 | RF-06/14; RNF-07 | Se guarda un parto con dos crías y se reintenta 20 veces por pérdida de acuse | Un parto, dos identidades y un resultado estable; no se confirma media transacción |
| A-07 | RF-06/15 | La gestación tiene semental A y luego se asigna B a la madre | El parto propone A con el grado de certeza registrado, no B ni una certificación genética automática |
| A-08 | RF-06/14 | Se captura antes del corte con referencia contrastable; se recibe después | Se conserva la marca original y no se exige extemporaneidad solo por llegada tardía |
| A-09 | RF-06/14 | Se altera el reloj para aparentar captura anterior o se pierde continuidad temporal | Pasa a revisión de tiempo, sin aprobación automática ni borrado del hecho |
| A-10 | RF-06 | Se sale del formulario, se fuerza cierre y se reabre | Salir libera cuando hay comunicación; sin latido vence a 30 s. El borrador no se abre automáticamente y no conserva una reserva vencida |
| A-11 | RF-06/14/19 | Dos teléfonos desconectados guardan el mismo parto | Primero se conserva; segundo queda en revisión sin más crías en inventario; se puede resolver con motivo |
| A-12 | RF-05/06/14 | Falla foto de nacimiento o compra | Permanece la misma ficha provisional con Pendiente de evidencia y alerta; agregarla no duplica inventario |
| A-13 | RF-07/19 | Dueño propone corrección afiliada, cancela otra pendiente y revisor decide | Solo Pendiente puede cancelarse. Aprobar aplica sobre la versión revisada y conserva original; rechazar requiere motivo |
| A-14 | RF-05/19/20 | Se detecta cría guardada por error o ficha duplicada con eventos | Se anula o consolida por autorización, sin borrar historia ni romper descendientes |
| A-15 | RF-02/07 | Se afilia y después sale A | Nacimientos previos mantienen edición directa; los del vínculo requieren revisión mientras siga activo. Al salir recupera edición, sin acceso institucional a hechos nuevos |
| A-16 | RF-08/11 | Se desteta una de dos crías y luego la segunda | Solo las seleccionadas dejan de ser lactantes; el ciclo de la madre se termina al completar las activas, no por una notificación |
| A-17 | RF-08 | Evento sanitario por lote excluye B; próxima aplicación no corresponde | B no recibe evento; las otras cartillas muestran dosis/unidad/responsable. Ausencia de próxima fecha no impide guardar |
| A-18 | RF-08 | Trabajador con permiso aísla/reintegra y luego intenta validar una prescripción | Puede registrar aislamiento/reintegración con fecha/motivo/responsable sin foto; la validación profesional se rechaza |
| A-19 | RF-09 | Se ejecutan fórmula A/B, sustitución C, suma 110% y análisis incompleto de 6.3 | Resultados aritméticos indicados; suma inválida rechazada; falta de datos es No evaluable. Nunca aparece dieta profesional validada sin revisión |
| A-20 | RF-10/16/18 | Se carga el conjunto numérico de 8 | Totales y fórmulas coinciden, se explican cohortes y faltantes, saldo no se llama utilidad neta |
| A-21 | RF-13 | Libro válido, duplicado, fila inválida y un intento de cambiar rancho por celda | Previsualiza; repetir no duplica; unidad inválida no se confirma; no cambia acceso ni evita autorizaciones |
| A-22 | RF-14; RNF-02 | A vence a 7 días y se cierra/cambia de cuenta con pendientes | Se bloquea negocio, se conserva cola cifrada y otra cuenta no la ve |
| A-23 | RF-04/14 | Se retira acceso; hay capturas confiables anteriores y posteriores | Se oculta copia, se reciben anteriores válidas, posteriores se rechazan y se purga copia local tras acuse, sin borrar historia central |
| A-24 | RF-14 | Dos usuarios editan el mismo campo y otro campo independiente | Se conserva cambio independiente o se combina sin romper reglas; mismo campo exige conflicto visible, sin “último gana” ciego |
| A-25 | RF-14 | Se envían diez eventos y solo ocho tienen acuse | Se muestran ocho confirmados y dos pendientes; solo los dos se reintentan |
| A-26 | RF-17 | Se registra muerte sin causa ni foto y luego se anula por error | Sale del vivo desde fecha efectiva; permanece ficha/genealogía. Anulación requiere autoridad según afiliación y no duplica el animal |
| A-27 | RF-05/17/18 | Se intenta vender o transferir un animal dos veces; destino tiene folio ocupado | La reserva/versión central impide doble movimiento. Colisión se corrige antes de aceptar; identidad e historial se conservan |
| A-28 | RF-20 | Se intenta filiación propia, ciclo y progenitor desconocido de comprado | Se rechazan ciclos; desconocido es explícito y no inventa un externo común. Se muestran tres generaciones permitidas |
| A-29 | RF-21 | Se publica oferta y se vende/muere el animal | La oferta deja de estar disponible; no revela dirección/teléfono sin consentimiento ni permite cobrar con la app |
| A-30 | RNF-05/06/10 | Carga, pérdida de EC2, restauración y reconstrucción de exportación | Se miden tiempos, RPO/RTO y completitud; no basta que los archivos existan para dar el ensayo por aprobado |

Los escenarios de nutrición verifican software con datos ficticios. La aceptación profesional de un perfil real se realiza aparte. Los ensayos de privacidad y permisos incluyen archivos, caché, descargas, reportes y campos históricos; no solo pantallas.

### 11.2 Aprobación por función

| Aprobación | Responsable requerido | Evidencia exigida |
|---|---|---|
| Alcance del producto y cambios | Responsable de producto | Versión revisada, alcance incluido/excluido, aceptación y fecha |
| Operación de ranchos/asociación | Representante designado de la asociación y productores de prueba | Revisión de trámites, roles, casos de campo y acta de resultados |
| Reglas veterinarias/nutrición | MVZ o asesor competente formalmente designado | Protocolos, fuentes, perfiles y ejemplos aprobados; sin certificación ficticia |
| Privacidad y tratamiento institucional | Entidad operadora y responsable de datos, con revisión jurídica | Avisos, contratos/encargos, finalidades, plazos y atención de derechos |
| Seguridad, continuidad y despliegue | Operador del servicio y QA | Pruebas de aislamiento, respaldo, restauración, monitoreo y resolución de hallazgos |
| Hito académico | Profesores UAG designados para evaluación | Evidencia académica de la demostración, separada de autorización de producción |

La aprobación registra nombre/función real, fecha, versión y evidencia en el momento de obtenerla. No se rellenan esas firmas de forma anticipada. Los cambios de alcance posteriores pasan por responsable de producto, con impacto y versión; no sobrescriben acuerdos o documentos emitidos.

### 11.3 Trazabilidad de requisitos y aceptación

La fuente exacta de definición vigente de cada RF es F-10 y la sección normativa indicada en su ficha. F-02/F-06 conservan el levantamiento original sin atribuirles posteriores decisiones de producto.

| Requisito | Condición de origen y alcance | Verificación principal |
|---|---|---|
| [RF-01](#rf-01) | Incluida; original | A-01, A-03, A-22 |
| [RF-02](#rf-02) | Incluida; original | A-02, A-15 |
| [RF-03](#rf-03) | Incluida; original | A-02, A-03, A-15 |
| [RF-04](#rf-04) | Incluida; original | A-01, A-03, A-23 |
| [RF-05](#rf-05) | Incluida; original | A-04, A-12, A-14, A-27 |
| [RF-06](#rf-06) | Incluida; original | A-05, A-06, A-07, A-08, A-09, A-10, A-11, A-12 |
| [RF-07](#rf-07) | Incluida; original | A-12, A-13, A-15 |
| [RF-08](#rf-08) | Incluida; original | A-16, A-17, A-18 |
| [RF-09](#rf-09) | Incluida; original | A-19 |
| [RF-10](#rf-10) | Incluida; original | A-20 |
| [RF-11](#rf-11) | Incluida; original | A-16 |
| [RF-12](#rf-12) | Fuera de esta versión; original | Exclusión documental |
| [RF-13](#rf-13) | Incluida; original | A-21, A-30 |
| [RF-14](#rf-14) | Incluida; original | A-06, A-08, A-09, A-11, A-22, A-23, A-24, A-25 |
| [RF-15](#rf-15) | Incluida; original | A-07, A-18; comprobación de ventanas de 5.3 |
| [RF-16](#rf-16) | Incluida; original | A-11, A-14, A-20, A-26, A-27 |
| [RF-17](#rf-17) | Incluida; original | A-20, A-26 |
| [RF-18](#rf-18) | Incluida; original | A-20; comprobación de cierre/ajuste de 8.3 |
| [RF-19](#rf-19) | Incluida; original | A-13, A-14, A-15 |
| [RF-20](#rf-20) | Incluida; original | A-07, A-26, A-28 |
| [RF-21](#rf-21) | Incluida; adicional al catálogo original | A-29 |

| RNF | Condición de origen | Evidencia requerida |
|---|---|---|
| RNF-01 | Original | Matriz de compatibilidad y flujos de 10.1–10.2 |
| RNF-02 | Original | A-03, A-22, A-23 y pruebas de ámbitos sobre archivos/caché |
| RNF-03 | Original | A-30 y recuperación por otra persona con documentación |
| RNF-04 | Original | Ensayo con participantes y umbrales de 10.2 |
| RNF-05 | Adicional | A-30, carga y métricas p95 de 10.2 |
| RNF-06 | Adicional | A-30, monitoreo mensual y ensayo RPO/RTO |
| RNF-07 | Adicional | A-06, A-11, A-23, A-24 y A-25 |
| RNF-08 | Adicional | A-13, A-14, A-26 y revisión de auditoría |
| RNF-09 | Adicional | Comprobación de teclado, lector, contraste, zoom y controles de 10.2 |
| RNF-10 | Adicional | A-21 y A-30 con reconstrucción de exportación |


<a id="comercial"></a>

## 12. Publicación comercial y límites

RF-21 permite a un dueño publicar animales activos de su rancho, o delegar preparación a alguien con permiso comercial y confirmación del dueño. La oferta contiene fotos autorizadas, descripción, raza/sexo/edad conocida o aproximada, identificación pública elegida, precio MXN o Precio a consultar y municipio aproximado. Nunca dirección exacta, teléfonos de trabajadores, documentos personales, notas clínicas privadas o datos de otro propietario.

Visibilidad inicial: miembros autorizados de la asociación. Publicación fuera de ese ámbito requiere elección expresa del dueño y revisión de campos; no hace público el expediente. El contacto muestra solo el medio que el dueño autorice, sin enviar mensajes automáticamente.

Estados: Borrador, Publicada, Pausada, Reservada y Cerrada. Reserva comercial no cambia propietario; cierre por venta se vincula al movimiento confirmado. Muerte, sacrificio, salida confirmada o retiro de permiso bloquean nueva publicación y cierran la disponibilidad que ya no sea válida. Se conserva historial de oferta dentro del alcance autorizado.

Negociación, entrega, documentos y pagos ocurren por medios externos. OviApp registra el hecho administrativo y su evidencia, sin procesar dinero, certificar propiedad ni garantizar la condición sanitaria. No hay subasta o negociación automática. Una oferta no puede reutilizar sin consentimiento la foto o datos de un animal transferido.

<a id="cierre"></a>

## 13. Cierre de definiciones y evidencias externas

Este SRS especifica las funciones incluidas, reglas, límites, datos, interfaces y objetivos verificables. No mantiene casillas de respuesta funcional sin resolver. Las siguientes evidencias no forman parte de una supuesta aprobación documental y condicionan el uso oficial de las funciones afectadas o la puesta en producción:

| Puerta | Evidencia real necesaria | Responsable y momento |
|---|---|---|
| G-01 Aprobación del producto | Aceptación de versión, representantes de asociación y responsables operativos, calendario viable y presupuesto real | Responsable de producto y entidad operadora, antes de comprometer lanzamiento o gasto |
| G-02 Validación profesional | Perfil nutricional de uso real con análisis, protocolos de evaluación/aptitud y criterios sanitarios revisados | MVZ/asesor designado, antes de etiquetar una fórmula o valoración como validada o utilizar parámetros clínicos reales |
| G-03 Privacidad institucional | Identificación de responsables, avisos, bases de tratamiento/compartición y política de plazos revisada | Entidad operadora y responsable de datos, antes de recabar datos reales |
| G-04 Comprobación técnica y de campo | Implementación, pruebas A-01 a A-30, ensayo con usuarios, carga y restauración, con defectos críticos resueltos | Equipo de desarrollo, QA y operador, antes de producción |

Sin G-02 se puede registrar información, hacer borradores y ejecutar ejemplos sintéticos; no se declara aprobado un resultado nutricional o clínico. Sin G-03/G-04 no se usa una demostración con información real para suplir la autorización de servicio. Una eventual integración normativa o formato de tercero exige sus credenciales y documentación, que esta versión no supone existentes.

### 13.1 Correspondencia con pendientes de origen

“Definido” significa contenido especificado en este documento, no prueba ejecutada o firma institucional obtenida. Los identificadores P-01 a P-25 se conservan como temas de trazabilidad histórica. Sus definiciones vigentes están integradas en este SRS; la guía resume el contexto y remite al comportamiento normativo de estas secciones.

| Pendiente | Disposición en este documento |
|---|---|
| P-01 Solicitudes y permisos | Definido en 2, 3.4 y 7; autorizaciones por ámbito y operación |
| P-02 Técnico y veterinario | Definido en 2.2–2.4, con perfiles separados e invitación veterinaria individual |
| P-03 Correcciones | Definido en 3.4–3.5, estados, evidencia, cancelación, compensación y auditoría |
| P-04 Retención | Definido en 7.1; validación jurídica de operación en G-03 |
| P-05 Identificadores y campos | Definido en 5.1–5.2 y 9; reposición controlada y folios por estancia |
| P-06 Offline y límites | Definido en 4 y RNF-07; ensayo en G-04 |
| P-07 Conflictos/reserva | Definido en 3.3–3.5 y 4.3–4.4; sin promesa de exclusión global offline |
| P-08 Cuentas, afiliación, sesión | Definido en 2 y 4.3; responsables reales en G-01/G-03 |
| P-09 Economía | Definido en 6.3 y 8.2–8.3; previstos separados de pagos observados |
| P-10 Entrega | Definido en 1.1 y 11; hito académico separado de lanzamiento, autorización en G-01 |
| P-11 KPIs | Definido en 8.1 con fórmulas, cohortes, faltantes y ejemplos |
| P-12 Destete | Definido en 5.3 y 6.4, valor inicial, cambios y aplicación a existentes |
| P-13 XLSX | Definido en 9 para plantilla propia y confirmación por unidad válida |
| P-14 QR | Fuera de esta versión; no impide cerrar el SRS |
| P-15 Genealogía | Definido en 5.2; tres generaciones y desconocido separado de externo conocido |
| P-16 Mediciones | Definido en 5.1/5.3; ventanas administrativas, unidades y faltantes |
| P-17 Estados y excepciones | Definido en 3.2, 5.3 y 7; parámetros clínicos bajo G-02 |
| P-18 Muerte y transferencias | Definido en 7.2–7.4; inventario y aceptación con trazabilidad |
| P-19 Entorno y aceptación | Objetivos definidos en 10 y 11; mediciones reales bajo G-04 |
| P-20 Infraestructura/operación | Arquitectura conservada en 1.3; exigencias en 10; presupuesto y configuración reales en G-01/G-04 |
| P-21 Nutrición | Modelo y ejemplos sintéticos en 6.3; datos profesionales y aprobación en G-02 |
| P-22 Sanidad y protección | Definido en 4, 6 y 10; validación profesional y privacidad en G-02/G-03 |
| P-23 Fechas y corte | Definido en 3.3 y 4.3, con revisión de tiempo no verificable |
| P-24 XLSX originales | Ausencia resuelta como límite: se usa plantilla propia, sin prometer reproducir hojas no recibidas |
| P-25 Comercial | Incluida publicación básica en 12; pagos, subastas e integraciones oficiales fuera |

### 13.2 Resultado documental

Este SRS queda documentalmente completo, con alcance ampliado y requisitos verificables. La completitud documental no sustituye las evidencias G-01 a G-04. No se declara una versión de software terminada, un gasto aprobado, un dictamen profesional ni una liberación en producción.

La arquitectura de 1.3 es la misma previamente elegida. La justificación de decisiones de coherencia está en el anexo A y sus reglas se desarrollan en las secciones correspondientes. Los valores de capacidad, plazos internos y agrupaciones administrativas son decisiones de diseño para probar y revisar, no hechos medidos ni parámetros biológicos certificados.

<a id="referencias"></a>

## 14. Referencias

Las referencias de proyecto disponibles son las fuentes documentales originales y los documentos locales indicados. Las referencias externas respaldan principios de ingeniería o dominio; no aprueban OviApp, no fijan todos sus objetivos de producto y no sustituyen documentos oficiales particulares de un rancho.

### 14.1 Documentos del proyecto

| Fuente | Documento y uso |
|---|---|
| F-02 | [AgroTech Resumen.pdf](../fuentes/AgroTech%20Resumen.pdf): levantamiento documental original; no se atribuyen a este PDF reglas posteriores que no contiene |
| F-06 | [Resumen Reunion.pdf](../fuentes/Resumen%20Reunion.pdf): reunión de levantamiento del 10 de noviembre de 2026 |
| F-10 | [Definición de producto, corte 2026-11-15](../fuentes/DEFINICION_PRODUCTO_2026-11-15.md): reglas, alcance ampliado, objetivos y ejemplos de cálculo integrados en este SRS |
| Referencia de contexto | [Guía de OviApp](../proyecto/GUIA_OVIAPP.md): lectura del proyecto y arquitectura conservada; no sustituye los requisitos verificables |

F-02 y F-06 son fuentes de levantamiento; F-10 documenta la definición vigente de producto. Sus referencias no equivalen a firmas de aprobación o validación profesional. Los antiguos identificadores de notas sin un documento disponible no se utilizan como evidencia.

### 14.2 Fuentes externas consultadas el 15 de noviembre de 2026

| Ref. | Fuente primaria y aplicación |
|---|---|
| S-01 | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html): autenticación, recuperación y limitaciones de usar la red telefónica como factor; sin afirmar certificación de OviApp |
| S-02 | [OWASP Authentication](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) y [Forgot Password](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html): recuperación, controles de acceso y protección frente a enumeración/abuso |
| S-03 | [OWASP MASVS Storage](https://mas.owasp.org/MASVS/05-MASVS-STORAGE/): protección de información privada y claves en dispositivos |
| S-04 | [MDN Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API) y [Storage quotas and eviction](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria): alcance y límites reales del almacenamiento offline del navegador |
| S-05 | [SENASICA Identificación animal](https://www.gob.mx/senasica/acciones-y-programas/identificacion-animal-353020) y [Movilización](https://www.gob.mx/senasica/acciones-y-programas/movilizacion-de-mercancias): trazabilidad y procedimientos externos; no se aplica automáticamente una norma de otra especie al ovino |
| S-06 | [FDA: registros y residuos de medicamentos](https://www.fda.gov/animal-veterinary/animal-health-literacy/los-registros-adecuados-ayudan-prevenir-los-residuos-ilegales-de-medicamentos-y-garantizar-la): definición de retiro y documentación, como referencia técnica, no normativa mexicana |
| S-07 | [NSW Government: Supplementary feeding sheep](https://www.nsw.gov.au/regional-and-primary-industries/livestock/sheep/supplementary-feeding-sheep): formulación sobre base nutricional y materia seca; no valida los ejemplos sintéticos ni una ración para México |
| S-08 | [OWASP Logging](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html): protección, minimización y disposición de registros |
| S-09 | [LFPDPPP vigente, fuente oficial](https://www.ordenjuridico.gob.mx/Documentos/Federal/html/wo125102.html): tratamiento informado y derechos de personas; requiere revisión según la entidad operadora real |
| S-10 | [W3C WCAG 2.2 contraste](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) y [tamaño de objetivo](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html): criterios de accesibilidad |
| S-11 | [Investigación original: pedigrí de diez poblaciones mexicanas de ovinos](https://www.scielo.org.mx/scielo.php?pid=S2007-11242020000401071&script=sci_arttext): referencias de nombres de poblaciones, no prueba de raza de un animal |
| S-12 | [PostgreSQL: Continuous Archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html): respaldo y restauración puntual del motor elegido, sin cambiarlo por RDS |

## Anexo A. Justificación de decisiones de coherencia

La arquitectura se conserva íntegra. Los siguientes ajustes evitan pérdida de información, falsas certificaciones o promesas que un dispositivo desconectado no puede cumplir.

| Tema | Regla de esta revisión | Motivo |
|---|---|---|
| Alcance | Se incluyen también dietas, indicadores, destete configurable, Excel, finanzas, ventas y transferencias | El producto cubre la administración completa; la demostración académica no define por sí sola una fecha de lanzamiento comercial |
| Cría sobrante durante captura | Cancelar ficha elimina el borrador y disminuye la cantidad | Todavía no existe un alta definitiva |
| Ficha ya registrada por error | Se anula con motivo e historial; no se destruyen eventos o descendientes | Corregir inventario no debe borrar la evidencia de una corrección ni romper genealogías |
| Arete perdido o mal capturado | No se sobrescribe libremente; se permite rectificación o reposición controlada y con historial | Un error de captura o una identificación física extraviada no puede inutilizar la ficha |
| Padre del nacimiento | Se propone el semental de la gestación correspondiente y se conserva el grado de certeza | La asignación de un semental no equivale a una prueba genética; se admite filiación desconocida justificada |
| Bloqueo de la madre | Reserva comprobable en línea; protección local y detección al sincronizar offline | Dos teléfonos desconectados no pueden conocer sus reservas mutuamente |
| Salida o cierre de la app | Liberación en línea al salir o al vencer 30 segundos desde el último latido; borrador recuperable por elección | El servidor no puede conocer el instante exacto de cierre de un proceso |
| Hora y revocación offline | Validación de una marca de captura confiable, vigencia y permisos históricos; revisión si hay incertidumbre | El reloj editable del teléfono no acredita por sí solo que se capturó antes del corte o de la revocación |
| Ediciones simultáneas | Control de versiones; combinación de campos independientes o conflicto visible | El último envío no debe borrar silenciosamente un cambio de otra persona |
| Datos incompletos | Guardado provisional con faltantes explícitos; nunca inventar un peso, padre o evidencia | La exigencia de calidad no debe impedir registrar oportunamente un hecho real |
| Roles y asociación | Permisos por vínculo, sin acceso veterinario automático; perfiles centrales versionados | Una afiliación no concede facultades ilimitadas ni permite conservar permisos ya retirados |
| Baja de afiliación | Confirmación institucional o efecto a los 5 días hábiles sin respuesta, con expediente | El productor no queda retenido indefinidamente por una solicitud sin atención |
| Trabajador en más de un rancho | Una cuenta puede tener otro vínculo explícito, con contexto y permisos separados | Evita duplicar cuentas por cambios de empleo o colaboración entre ranchos, sin conceder acceso por defecto |
| Conservación | Historial operativo conservado con plazos definidos, acceso mínimo y procedimiento de privacidad | El uso oficial necesita trazabilidad y no justifica guardar todos los datos personales para siempre |
| Retiro sanitario | Aviso visible y reconocimiento al registrar un movimiento, sin impedir documentar un hecho | Una captura administrativa no sustituye una autorización sanitaria ni certifica inocuidad |

Estas son decisiones funcionales de la presente versión del SRS. La valoración clínica, los avisos de privacidad y el lanzamiento requieren las evidencias de la sección 13; no se atribuyen a los PDF originales decisiones que no contienen.
