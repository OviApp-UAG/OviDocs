# OviApp — Guía del proyecto para el equipo

Versión 0.10 · Actualizada el 12 de noviembre de 2026.

Esta es la referencia común para entender OviApp, también llamado AgroTech, y consultar las reglas del trabajo del rancho. La especificación formal y sus criterios de aceptación están en [REQUERIMIENTOS.md](../requerimientos/REQUERIMIENTOS.md).

**Estado del proyecto:** se prepara un prototipo académico con datos de prueba para la asociación ganadera y profesores de la UAG. Las respuestas incorporadas por el usuario son las definiciones vigentes del proyecto y se integran directamente en las secciones 2–4. Su fuente es F-07: ediciones del usuario y solicitud de actualización del 12 de noviembre de 2026. Esto confirma su uso documental; la aprobación formal del alcance y del SRS sigue pendiente, como indica la propia respuesta del usuario. Las dudas concretas se concentran en la sección 5.

## 1. Qué problema resolvemos

OviApp ayuda a productores ovinos a registrar información desde el celular y convertirla en datos útiles para administrar su rancho: animales, nacimientos, crecimiento, alimentación, gastos y resultados del productor. La consulta también debe poder hacerse desde computadora.

Hoy se apoyan en libretas, pizarrones y Excel. A veces el trabajador anota lo sucedido y el dueño lo captura; en otros ranchos el encargado registra directamente.

La reunión menciona ranchos desde 10–20 hasta 1,000 animales y uso diario o semanal. Son referencias del levantamiento, no límites de capacidad acordados. La visión es comenzar en Jalisco y crecer después; la primera entrega es el prototipo de la sección 4.

## 2. Quién usa la aplicación

Las facultades siguientes integran las respuestas del usuario (F-07) y el contexto de la reunión (F-06). El ámbito de acceso es independiente de la posibilidad de modificar un registro bloqueado.

| Persona | Facultades y ámbito definidos | Detalle pendiente |
|---|---|---|
| Productor o dueño | Consulta toda la información de su rancho. Captura información y concede permisos a trabajadores. Solicita cambios de nacimientos; no puede modificarlos directamente después de registrarlos | Altas de cuenta, propiedad de varios ranchos y permisos detallados por operación |
| Encargado o trabajador | Participa en un único rancho y consulta o captura las secciones que el dueño le autoriza. Puede registrar sanidad y validar aislamiento por cuarentena o tratamiento dentro de su ámbito | Matriz de acciones, correcciones y exportaciones permitidas por sección |
| Asociación | Consulta toda la información de sus ranchos afiliados, incluidos costos y fórmulas. Los cambios se realizan a partir de solicitudes; no edita información libremente. Autoriza correcciones de nacimientos y valida correcciones de muerte con pruebas | Protocolo de solicitudes, facultades para otros cambios y alta/revocación de afiliaciones |
| Técnico evaluador | F-06 le atribuye consulta de afiliados y corrección de nacimientos con evidencia | Definir si es rol independiente o facultad de la asociación y quién le asigna ranchos |
| Veterinario | Registra, valida y corrige información sanitaria; valida aislamiento por cuarentena o tratamiento | Quién le concede acceso, a qué ranchos y si tiene otras facultades; no se define acceso transversal automático |

Un productor no consulta ranchos ajenos. La asociación accede a sus afiliados; el técnico requiere un ámbito asignado que aún debe precisarse. Las cuentas de trabajadores son individuales y vinculadas al rancho; no implican compartir contraseñas. Las restricciones también se aplican a fotos, reportes, exportaciones y QR.

## 3. Cómo funciona el trabajo del rancho

### Ficha e inventario de animales

Cada ovino tiene ficha e historial. El inventario contempla Hembras, Sementales y Crías. La ficha reúne:

- Identificación interna/arete, chip o SINIIGA y folio de registro genealógico cuando corresponda; son identificadores distintos.
- Rancho, raza, color, sexo, nacimiento, edad, motivo de ingreso y fotografía según el evento correspondiente.
- Criador y propietario actual: una venta cambia al propietario, no quién lo crió.
- Madre, padre y crías, con navegación entre fichas y antecedentes reproductivos.
- Pesos y eventos de su vida: destete, sanidad, alimentación, traslados, venta y fallecimiento.
- Circunferencia testicular en machos cuando proceda; campeonatos con fecha y foto si se incluyen en la entrega.

**Identificación definida por el usuario:** el folio interno se conserva de por vida y es único dentro del rancho; puede repetirse entre ranchos. No se establece como clave única global del sistema. El SINIIGA es único a nivel nacional y puede agregarse después del nacimiento; no es obligatorio disponer de él para dar de alta una cría. Falta precisar formatos, obligatoriedad de los demás campos, reemplazo de aretes y tratamiento del folio al transferir un animal (P-05).

Los padres externos o desconocidos se muestran con la etiqueta «Borrego externo». Queda pendiente cómo conservar la identidad de un progenitor externo conocido y distinguirla de la ausencia de información (P-15); la etiqueta por sí sola no identifica a un mismo progenitor.

Sexo, etapa de vida, situación reproductiva, ubicación y estado sanitario son dimensiones diferentes. Una hembra puede estar en lactancia y además en tratamiento.

#### Modelo de estados de los ovinos

Se conserva el modelo incorporado por el usuario. El destete de la madre ocurre cuando todas sus crías han sido destetadas. Los umbrales de edad, excepciones y reglas sanitarias/nutricionales que requieren al especialista permanecen en P-17, P-21 y P-22; el modelo no acredita validación profesional de esas reglas.

##### Estado general

```mermaid
stateDiagram-v2
direction LR
[*] --> Activo : Nacimiento o compra
Activo --> Vendido : Venta (bloqueada si hay retiro vigente)
Activo --> Sacrificado : Sacrificio (bloqueado si hay retiro vigente)
Activo --> Muerto : Muerte
Activo --> Extraviado : Perdida

Vendido --> [*]
Sacrificado --> [*]
Muerto --> [*]
Extraviado --> [*]
```

##### Estados internos de Activo

```mermaid
stateDiagram-v2
direction LR
state Activo {
	direction RL
	%% ========== SEXO ==========
	state "Sexo" as SEXO {
		[*] --> Hembra : nace hembra
		[*] --> Macho : nace macho
	}
	--

	%% ========== ETAPA DE VIDA ==========
	state "Etapa de vida" as ETAPA {
		[*] --> CorderoLactante
		CorderoLactante --> Recria : destete
		Recria --> Joven : edad
		Joven --> Adulto : edad o primer servicio
		Adulto --> Viejo : edad o desgaste
	}
	--

	%% ========== UBICACION ==========
	state "Ubicacion" as UBI {
		[*] --> SinAsignar
		SinAsignar --> Corral : asignar corral
		Corral --> SinAsignar : retirar asignacion
		Corral --> Separada : separar por enfermedad o parto
		Separada --> Corral : reintegracion
	}
	--

	%% ========== APTITUD REPRODUCTIVA (ambos sexos) ==========
	state "Aptitud reproductiva" as APT {
		[*] --> NoApto
		NoApto --> Apto : madurez sexual
		Apto --> Descanso : descanso programado
		Descanso --> Apto : fin del descanso
		Apto --> DesechoRepro : desecho reproductivo
		Descanso --> DesechoRepro : desecho reproductivo
	}
	--

	%% ========== CICLO GESTACIONAL (solo hembra) ==========
	state "Ciclo gestacional (hembra)" as GEST {
		[*] --> Vacia
		Vacia --> Servida : monta o inseminacion
		Servida --> Gestante : diagnostico positivo
		Servida --> Vacia : diagnostico negativo
		Gestante --> Vacia : parto
		Gestante --> Vacia : aborto
	}
	--

	%% ========== LACTANCIA (solo hembra) ==========
	state "Lactancia (hembra)" as LACT {
		[*] --> NoLactando
		NoLactando --> Lactando : parto
		Lactando --> Seca : destete de todas las crias
		Seca --> Lactando : parto
		Seca --> NoLactando : fin de ciclo
	}
	--

	%% ========== CONDICION DEL MACHO ==========
	state "Condicion del macho" as COND {
		[*] --> Entero
		Entero --> Castrado : castracion (irreversible)
	}
	--

	%% ========== ESTADO SANITARIO ==========
	state "Estado sanitario" as SAN {
		[*] --> Sano
		Sano --> Observacion : sintoma o aborto
		Observacion --> Sano : descartado
		Observacion --> Enfermo : diagnostico
		Enfermo --> EnTratamiento : inicio de tratamiento
		EnTratamiento --> PeriodoRetiro : fin de dosis
		PeriodoRetiro --> Sano : fin del retiro
		Enfermo --> Cronico : diagnostico cronico
		Cronico --> EnTratamiento : recaida
	}
}

note right of Activo
	REGLAS ENTRE REGIONES
		- Macho: sin Gestante ni Lactando
		- Cordero lactante: NoApto
		- Gestante: fuera de lote de monta
		- Lactando: requiere cria activa vinculada
		- PeriodoRetiro bloquea venta, sacrificio y leche
		- Enfermo contagioso: Cuarentena obligatoria
		- Castrado: no puede ser reproductor
		- Salir de Activo congela todas las regiones
end note
```


### Nacimientos y correcciones

El control de nacimientos impide aumentar libremente después la cantidad de crías declaradas. El flujo consiste en localizar a la madre, capturar fecha y número de crías, registrar cada cría y adjuntar foto de madre/crías. La regla de partida exige madre gestante; los registros históricos sin gestación previa necesitan una excepción todavía por definir (P-17).

Las respuestas del usuario establecen lo siguiente:

- **Corte por mes calendario:** el alta directa corresponde al mismo mes en que nació el animal. Si nace el último día del mes, ese día es el único disponible para el alta directa. La referencia anterior a «30 días» queda sustituida por esta definición.
- **Bloqueo de edición:** desde que el productor registra el nacimiento, pierde la posibilidad de modificarlo directamente. Cualquier corrección se solicita a la asociación con evidencia fotográfica.
- **Reserva durante la captura:** al iniciar el registro, se bloquea para evitar capturas simultáneas. Si no se completa, vuelve a habilitarse para que otra persona lo termine. Falta definir qué se reserva, cuándo se libera y cómo funciona entre dispositivos sin conexión (P-07/P-23).
- **Fuera de periodo:** las altas y modificaciones extemporáneas pasan por la asociación, que autoriza los cambios con evidencia.
- **Captura offline:** el usuario indica que se toma la fecha del momento en que se sube y que solo se envía si está dentro del periodo válido. Falta distinguir si esa fecha es la de recepción para validar el plazo o si también modifica algún dato del evento; no se decide sustituir la fecha real de nacimiento (P-23).

Como criterio de integridad del análisis, un parto y sus crías deben conservarse completos y sin duplicarse por reintentos. La trazabilidad propuesta conserva original, cambios, motivo, evidencia, solicitante, resolutor y fechas. Sus campos exactos y el protocolo de resolución siguen en P-03; no son una aprobación adicional del usuario.

### Pesos, lactancia y destete

Se registran pesos al nacimiento, 60 días cuando aplique, destete, 120 días, 150 días y evaluación/evento. Cada medición tiene fecha y unidad. El peso de destete no sustituye automáticamente otro hito; la edad se obtiene de nacimiento y fecha de consulta.

La fecha prevista de destete es nacimiento más duración configurada por el productor. **El valor inicial indicado por el usuario es 75 días y la configuración aplica a todo el rancho.** Las referencias de 60 y 90 días son alternativas mencionadas en la reunión, no otros valores iniciales.

El aviso no cambia el estado por sí solo. Al confirmar el destete se registra el peso y destino de las crías. En un destete parcial, la madre permanece en lactancia hasta que todas sus crías hayan sido destetadas; entonces pasa a mantenimiento y recibe la dieta correspondiente. Si falta una dieta, el sistema acepta el cambio y muestra una advertencia de animal sin dieta asignada.

P-12 conserva únicamente los detalles no respondidos: quién puede cambiar la configuración además del productor y cómo afecta a fechas previstas ya existentes. El tratamiento de una madre cuyas crías fallecen antes del destete está en P-17.

### Sanidad, corrales y alimentación

#### Sanidad y ubicación

La cartilla sanitaria se registra por animal o por lote y cubre vacunas, vitaminas, selenio y desparasitación. Los campos obligatorios definidos son **fecha, producto, dosis, responsable y próxima aplicación**. Registran dueño, veterinario y trabajador; validan o corrigen dueño y veterinario, dentro de su ámbito de acceso.

En una aplicación por lote se pueden excluir animales. El registro conserva la lista de los que realmente recibieron la aplicación y permite consultar ese evento desde la cartilla individual de cada uno.

Se guarda el corral asignado actualmente al animal; no se lleva historial de fechas y movimientos entre corrales. La cuarentena y el tratamiento implican aislarlo y son validados por veterinario o trabajador. Las unidades de dosis, reglas profesionales y casos sin próxima aplicación todavía deben precisarse (P-22).

#### Alimentación

Las dietas se asignan automáticamente según la etapa o estado del animal y se pueden modificar individualmente. Se consideran lactancia, crecimiento, desarrollo, engorda y mantenimiento. El MVZ proporciona fórmulas, proteínas, energía y datos de referencia. Los ingredientes tienen costo por kilogramo.

El usuario puede sustituir ingredientes. La aplicación comprueba el resultado usando los porcentajes adecuados y aportes nutricionales que estén registrados; no se inventan valores ni reglas profesionales. Faltan el catálogo completo, unidades, rangos y ejemplos validados para especificar esa comprobación (P-21).

**No se mantiene un registro de la dieta suministrada.** Esto no responde todavía si se conservan versiones de fórmulas y precios para explicar costos pasados; esa relación queda en P-09/P-21. Sin registro de consumo no debe presentarse un costo calculado con cantidades previstas como gasto observado de alimentación.

### Mortalidad, venta e historia

Todos los roles pueden registrar muertes dentro de su ámbito de acceso. La causa puede quedar pendiente. El animal fallecido sale del inventario vivo a la fecha de muerte reportada; los indicadores se actualizan con esa fecha y se conservan ficha, parentesco y eventos. Las correcciones de muerte se envían a la asociación con pruebas para su validación.

Otros tipos de baja se registran con su opción correspondiente; falta detallar sus datos y flujos. En una transferencia, el comprador accede al historial completo del animal y el vendedor conserva la información hasta la fecha de venta, sin recibir actualizaciones posteriores.

El usuario indica que la información se mantiene hasta que el dueño decide desecharla y que la asociación conserva acceso incluso después de la baja. **P-04 debe precisar qué significa desechar:** retirar de la vista del dueño, archivar o eliminar físicamente. No se afirma que un borrado físico permita a la vez acceso permanente de la asociación.

Para evaluar a una madre se conservan sus crías nacidas, cuáles sobrevivieron y cuáles fallecieron, con causa cuando esté disponible. Esa evaluación es manual; no se define una decisión automática de tratamiento o descarte. La supervivencia de crías vinculada a una madre no equivale a mortalidad de la propia madre.

### Sin conexión y sincronización

La captura sin cobertura guarda la información en el dispositivo hasta recuperar conexión y después sincroniza automáticamente. Se distingue «guardado en este dispositivo» de «confirmado para el rancho».

- **Cobertura:** el objetivo del usuario es que la mayor parte del programa funcione offline. Aún falta una lista verificable de operaciones incluidas; no se presenta esa intención como cobertura total ya especificada (P-06).
- **Persistencia:** las capturas pendientes se mantienen hasta recuperar conexión. Los límites de almacenamiento y el comportamiento si se llena o pierde el dispositivo siguen por definir (P-06/P-20).
- **Fotografías:** se exige una foto por registro en solicitudes de cambio, nacimientos y campeonatos; el tamaño máximo indicado es 5 MB. Si la foto falla al sincronizar, se solicita una nueva. Formatos y tratamiento de un envío parcial siguen pendientes (P-06/P-22/P-23).
- **Conflictos:** la regla indicada es conservar los datos del último registro realizado. Falta determinar qué marca temporal fija ese orden, qué pasa con empates y cómo se aplica a campos bloqueados o eventos incompatibles (P-07). No se adopta silenciosamente el orden de llegada al servidor.
- **Revocación:** se rechazan las solicitudes pendientes del usuario revocado y se bloquea su acceso a los datos. El mecanismo para hacerlo efectivo en un dispositivo desconectado sigue pendiente (P-08/P-22).
- **Nacimientos:** aplican la reserva temporal, bloqueo definitivo para el productor, cierre mensual y ruta de autorización de la asociación descritos en su sección. La regla del último registro no autoriza por sí misma modificar un nacimiento bloqueado.

### Excel, indicadores y economía

El productor quiere capturar en la aplicación y generar la **Sábana XLSX** para enviarla a asociación/técnico. También se ha solicitado importación, pero sus reglas de errores y duplicados siguen abiertas. El resumen describe A–X: folio, ADN, chip, fechas, edades, pesos, circunferencia, progenitores/folios, raza, parto, concepción, color, sexo y fecha de corte. Faltan los archivos originales para comprobar tipos y columnas; en particular, no confundir «tipo de destete» y «tipo de parto».

Los indicadores muestran rancho, periodo, población y datos faltantes. El usuario incluye KPIs bien definidos en la demostración; la lista final y las fórmulas cotejadas todavía no están aportadas. El resumen describe:

| Indicador              | Base reportada; pendiente de cotejo con Excel                                                      |
| ---------------------- | -------------------------------------------------------------------------------------------------- |
| Preñez                 | Hembras preñadas / expuestas al empadre                                                            |
| Partos entre preñadas  | Hembras paridas / preñadas                                                                         |
| Partos entre expuestas | Partos / hembras expuestas; confirmar eventos frente a hembras únicas                              |
| Prolificidad           | Crías nacidas / ovejas paridas                                                                     |
| Duración del ciclo     | Empadre + gestación + lactancia + descanso                                                         |
| Días de engorda        | (Peso final − peso de destete) / ganancia diaria de peso en engorda                                |
| Costo de alimento      | Convertir materia seca a alimento tal como se ofrece y aplicar precio de la unidad correspondiente |

Las razones se multiplican por 100 cuando se muestran como porcentaje. Los dos indicadores de partos tienen denominadores distintos. No mezclar proyecciones de un modelo con datos observados; definir denominador cero, faltantes, periodos y redondeos con especialistas. El resumen tiene cifras y descripciones que requieren cotejo, no corrección automática: enumera cinco hojas tras decir cuatro y muestra un costo de engorda que no coincide exactamente al multiplicar las cifras redondeadas visibles.

Conocer gastos, ventas y resultado económico es una necesidad central. Ingresos menos alimento no equivale necesariamente a utilidad neta: faltan categorías como medicamentos, mano de obra, transporte, compra de animales e infraestructura, así como periodo y forma de asignarlas. La entrega todavía no tiene un alcance económico concreto (P-09).

### Funciones sin decisión de inclusión en la entrega

QR para ficha comercial/técnica y exposiciones, campeonatos, nutrición avanzada, marketplace y subastas aparecen en el levantamiento. No hay lista concreta de funciones diferidas. La comprobación de sustituciones descrita en alimentación es una necesidad definida por el usuario; no debe confundirse con otras funciones de nutrición avanzada aún sin detalle. QR no implica acceso público a todos los datos; ventas/subastas no implican pagos o pujas ya definidos.

## 4. Primera entrega y arquitectura

### Entrega académica definida por el usuario

| Aspecto | Definición vigente | Precisión que falta |
|---|---|---|
| Propósito | Entregar un prototipo funcional a la asociación ganadera y profesores de la UAG; lo presentan los miembros del equipo con datos de prueba | Personas/funciones que aceptarán formalmente la entrega |
| Presentación | Teco Week Invierno; plazo indicado por el usuario: «3 semanas» | Fecha de calendario y desde cuándo se cuenta el plazo; no se calcula una fecha sin ese dato |
| Evaluación | Entregar el prototipo y cumplir los requisitos; el usuario indica que no hay una rúbrica adicional | Identificar qué requisitos y subfunciones se exigirán para aceptar la entrega |
| Flujos de demostración | Registro completo de nacimientos, fórmulas de dietas, estados de las borregas y KPIs bien definidos | Datos y resultados esperados de cada escenario; lista y fórmulas de los KPIs |
| Amplitud | Incluir la mayor cantidad posible de funciones manteniendo el flujo adecuado | Lista finita de RF/subfunciones comprometidos; «las mayores posibles» no permite verificar completitud |
| Diferimientos | Omitir funciones que no aporten valor y puedan retirarse sin romper el flujo | Nombres concretos y efecto de cada exclusión; sanidad y economía no tienen decisión expresa de entrega |
| Aprobación formal | Sin aprobación formal, según la respuesta del usuario | Aceptante, versión, fecha y evidencia del alcance aceptado |

La recomendación inicial de la reunión era comenzar con ficha, pesajes e indicadores; la definición actual de la demostración incorpora nacimientos, dietas y estados. Se conserva la recomendación como antecedente, sin sustituir lo que el usuario acaba de definir. Nacimientos se relaciona con RF-05/06/07/19; dietas con RF-09; estados con RF-05/08/11/17; KPIs con RF-10 y sus datos de entrada. Esa relación no compromete automáticamente todos los subflujos de esos RF.

El objetivo académico está definido. La preparación para uso real requerirá soporte, respaldo, recuperación y seguridad comprobados. El trabajo autorizado en este chat continúa siendo ingeniería sin programación.

### Tecnologías y recursos indicados por el usuario

| Elemento | Elección indicada | Detalle aún no definido |
|---|---|---|
| Aplicación móvil | Flutter | Versiones y dispositivos objetivo |
| Web de la asociación | Django, con comportamiento de PWA | Mecanismos concretos de instalación, caché, actualización y operaciones offline de la web |
| Nube | AWS, buscando operar con recursos gratuitos | Cuenta/plan disponible, servicios, región, límites, vigencia y comprobación del costo |
| API compartida | Reglas y permisos comunes para móvil y web, según el boceto adoptado por el usuario | Tecnología de la API y ubicación de alojamiento; no se deducen automáticamente de la elección de Django para la web |
| Datos e imágenes | Base de datos y almacenamiento de imágenes separados en el boceto | Motor, servicios concretos, respaldo y recuperación |

Flutter, Django y AWS ya son elecciones indicadas por el usuario para el prototipo, no simples ejemplos del asistente. Esto no acredita una comparación técnica, contratación ni viabilidad dentro de los recursos disponibles. Las menciones anteriores de Python, SQL Server y otras alternativas no constituyen elecciones adicionales de componentes.

La expectativa de usar recursos gratuitos de AWS no equivale a un presupuesto ni a una garantía de costo cero. Deben comprobarse las condiciones aplicables a la cuenta antes de comprometer servicios. Referencia consultada en la revisión anterior del 2026-11-12: [AWS Free Tier](https://aws.amazon.com/free/).

### Boceto lógico de arquitectura

Se usa la vista que el usuario pidió incorporar a esta guía. Describe responsabilidades y comunicación; no fija la ubicación física de los componentes dentro de AWS ni acredita un despliegue existente.

```mermaid
flowchart LR
    subgraph TELEFONO["Dispositivo del productor / encargado"]
        MOVIL["App móvil: Flutter"]
        LOCAL["Datos locales y capturas pendientes"]
        MOVIL <--> LOCAL
    end

    WEB["Web de la asociación: Django / PWA"]
    API["API compartida: reglas y permisos"]
    BD["Base de datos"]
    OBJ["Almacenamiento de imágenes"]

    MOVIL <-->|HTTPS / sincronización| API
    WEB <-->|HTTPS| API
    API <--> BD
    API <--> OBJ
```

La API aplica el ámbito de usuario, rancho y afiliación antes de consultar o modificar datos. La base y los objetos tienen conexiones separadas con la API; la base conserva la referencia al archivo y sus metadatos. El móvil conserva sus capturas pendientes hasta sincronizar. El diagrama no resuelve por sí mismo el orden de conflictos, los bloqueos offline ni el éxito parcial entre un registro y su imagen.

La web está identificada para la asociación; el acceso del productor desde computadora sigue siendo una necesidad y debe concretarse su interfaz. No se crean permisos exclusivos por el nombre de una caja.

S3 y RDS siguen siendo servicios por evaluar, no elecciones concretas: [acceso temporal a objetos en S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) y [seguridad de RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.html), referencias consultadas en la revisión anterior del 2026-11-12. No se ha contratado ni desplegado infraestructura en este chat.

## 5. Dudas que siguen pendientes

Se conservan P-01–25 para mantener la trazabilidad. Cada fila contiene el detalle aún no resuelto; las respuestas integradas no se vuelven a preguntar.

| ID | Pendiente actual |
|---|---|
| P-01 | Protocolo de solicitudes de cambios de la asociación para datos distintos de nacimientos y muerte; permisos detallados de exportación |
| P-02 | Separar técnico evaluador de asociación y veterinario; quién concede el ámbito del técnico/veterinario y qué ranchos abarca |
| P-03 | Campos y evidencias exactos de una corrección de nacimiento, autorización/rechazo, trazabilidad y reversión; el bloqueo del productor al registrar ya está definido |
| P-04 | Qué significa desechar información por decisión del dueño y cómo se conserva el acceso de la asociación después de una baja; distinguir vista, archivo y eliminación |
| P-05 | Campos obligatorios, formatos, reemplazo de aretes y folio en transferencias; el folio vitalicio por rancho y el alta posterior de SINIIGA ya están definidos |
| P-06 | Lista exacta de operaciones offline de móvil/web, límites de almacenamiento y envío parcial de fotos; conservar pendientes hasta reconexión ya está definido |
| P-07 | Marca temporal y desempate del «último registro»; conflictos con eventos bloqueados, reserva de nacimientos y dispositivos desconectados |
| P-08 | Alta/revocación de cuentas, afiliaciones y varias asociaciones; efecto operativo de revocación offline. El trabajador participa en un solo rancho |
| P-09 | Alcance económico de la entrega, categorías de costos/ingresos, periodo, asignación y cálculo de costos sin registro de dieta suministrada |
| P-10 | Fecha exacta de Teco Week y origen de «3 semanas», RF/subfunciones exigidos, aceptante y recursos gratuitos comprobados; propósito y ausencia de rúbrica adicional ya indicados |
| P-11 | KPIs de la demo, fórmulas cotejadas, cohortes, excepciones, denominador cero, datos faltantes y redondeos |
| P-12 | Facultades para cambiar duración del destete y efecto sobre fechas previstas existentes; valor inicial de 75 días, alcance por rancho y destete parcial ya definidos |
| P-13 | Plantilla XLSX, duplicados, actualizaciones y aceptación total/parcial de importación |
| P-14 | Inclusión de QR, contenido/permisos y acceso público, autenticado u offline |
| P-15 | Profundidad genealógica, referencia «4 ovejas» e identidad de progenitores externos conocidos frente a desconocidos; etiqueta «Borrego externo» definida |
| P-16 | Mediciones obligatorias, unidades y tolerancias a hitos de 120/150 días |
| P-17 | Umbrales y excepciones del modelo de estados, ingreso de adultos, nacimiento histórico y lactancia si fallecen todas las crías |
| P-18 | Datos/pruebas y flujo de corrección de muerte, otras categorías de baja y ejecución de transferencias; causa pendiente y efecto desde la muerte reportada ya definidos |
| P-19 | Dispositivos/navegadores, consulta del productor desde computadora y metas de tiempo/errores de captura |
| P-20 | Capacidad, concurrencia, volumen de fotos/datos, pérdida tolerable y recuperación; servicios concretos y alojamiento de API/web en AWS |
| P-21 | Catálogos, unidades, porcentajes y datos nutricionales del MVZ, reglas de sustitución y ejemplos validados; versiones de fórmulas/precios sin historial de dieta suministrada |
| P-22 | Unidades y excepciones de la cartilla, validación profesional del modelo sanitario; formatos/retención de fotos y protección local. Datos de prueba para demo ya definidos |
| P-23 | Hora/zona del corte mensual, fecha de recepción frente a nacimiento/captura offline, reserva y liberación de registros y fotos pendientes al cerrar mes |
| P-24 | Recibir y cotejar XLSX originales de Proyección y Sábana anonimizados |
| P-25 | Inclusión futura y reglas de publicación comercial, negociación, subastas y posibles pagos |

**Siguiente prioridad:** concretar P-10 y P-11 para la demostración; resolver P-23/P-07 para nacimientos offline y P-21 para dietas. Cotejar P-24 si Excel o los cálculos dependen de sus archivos. Resolver el resto según las funciones comprometidas, sin declarar cerrada una entrega cuyo listado sigue abierto.

Referentes de las fuentes: Dr. Uriel y productores/asociación; MVZ Álvaro Ramírez Leal; Mtro. Manuel Alejandro Meléndez Aldana; docentes para alcance académico. Se mencionan seis asesores de Agropecuaria sin lista nominal. El usuario identifica al MVZ como proveedor de datos nutricionales; no se inventan asignaciones, nombres adicionales ni fechas de respuesta.

## 6. Cómo mantener los requerimientos

Esta guía es dueña del contexto, reglas y preguntas. [REQUERIMIENTOS.md](../requerimientos/REQUERIMIENTOS.md) conserva comportamiento y aceptación, con RF-01–20 y RNF-01–04 originales; RF-21 es el candidato comercial posterior. No renumerar por reorganizar archivos.

Cada requisito debe especificar ID, actor, comportamiento, condiciones, resultado verificable, fuente, prioridad, estado y pendientes. Las definiciones del usuario se escriben directamente y se atribuyen a F-07; los criterios elaborados por el asistente siguen siendo propuestas de verificación. No se confunde una regla documental con software implementado o probado.

Al recibir una respuesta, registrar fecha de incorporación, persona/función, contenido y evidencia. Distinguir reportado, definido por el usuario, validado con el interesado y aprobado formalmente; las sugerencias del asistente siguen como propuestas. La fecha de incorporación no demuestra la fecha de una entrevista anterior.

Antes de cerrar una versión, revisar escenarios de acceso a rancho ajeno; parto con reintento; alta el último día de mes y reconexión posterior; corrección con foto; destete parcial; muerte sin pérdida de historia; conflicto offline; Excel con errores y cálculos con faltantes. No hay pruebas de software ejecutadas.

Mantener formularios móviles claros, etiquetas además de color y mensajes que no pierdan la captura. Para uso real, definir quién mantiene el sistema, atiende problemas, respalda/recupera datos y permite exportarlos. Las elecciones técnicas indicadas por el usuario necesitan contrastarse con alcance y RNF; no equivalen a una validación de capacidad o costo.

## 7. Fuentes y evidencia

| Fuente | Uso |
|---|---|
| F-01: AgroTech Resumen.docx, versión 2026-11-10 | Consolidado leído en sesión anterior; archivo ya no presente. No era acta de aprobación |
| F-02: [AgroTech Resumen.pdf](../fuentes/AgroTech%20Resumen.pdf) | Consolidado disponible; no se cotejó equivalencia exacta con DOCX |
| F-03: chat «Opinión del proyecto», ID 6aeeabda-65fc-83e8-8cc8-151644c8d7a1 | Contexto de SRS y demo; leído el 2026-11-11. Sugerencias no aprobadas |
| F-04: [OviApp-UAG/OviApp](https://github.com/OviApp-UAG/OviApp) | Repositorio; consulta del árbol remoto 2026-11-11, no estado remoto actualizado |
| F-05: instrucciones de este chat | Ingeniería sin programación; consolidación solicitada por el usuario el 2026-11-12 |
| F-06: [Resumen Reunion.pdf](../fuentes/Resumen%20Reunion.pdf) | Sesión 2026-11-10, 20 páginas revisadas. Roles/offline pp. 3,14,16; nacimientos p. 4; módulos pp. 5–7; certificados/Excel pp. 8–13; alcance pp. 2,14,20 |
| F-07: respuestas editadas por el usuario en esta guía y mensaje de actualización del 2026-11-12 | Tabla de roles, apartados «Resultados/Respuestas obtenidas», tabla de primera entrega y boceto. El usuario solicita tratarlas como definiciones actuales. Responsable: usuario de este chat; fecha de integración: 2026-11-12. No se atribuyen a una entrevista, especialista o acta no aportados |

### Trazabilidad de las respuestas integradas de F-07

| Tema y evidencia documental del usuario | Requisitos relacionados | Límites conservados |
|---|---|---|
| Roles: trabajador en un rancho, asociación cambia por solicitudes y facultades sanitarias | RF-03/04/08/19; RNF-02 | P-01/02/08 |
| Folio vitalicio por rancho, SINIIGA posterior y etiqueta «Borrego externo» | RF-05/15/20 | P-05/15 |
| Corte por mes, bloqueo al registrar y autorización de asociación | RF-06/07/19 | P-03/07/23 |
| Destete: 75 días iniciales, configuración por rancho, parcial y aviso sin dieta | RF-08/09/11 | P-12/17/21 |
| Cartilla obligatoria, animales incluidos y corral actual sin movimientos | RF-08 | P-22 |
| Dietas por estado, sustituciones con datos del MVZ, costo por kg y sin registro de dieta suministrada | RF-09/10/18 | P-09/11/21 |
| Muerte: causa pendiente, corrección por asociación, fecha efectiva e historia comprador/vendedor | RF-05/10/16/17/20 | P-04/18 |
| Offline: conservar pendientes, fotos de 5 MB, último registro y revocación | RF-04/06/07/14/19; RNF-02/07 | P-06/07/08/22/23 |
| Prototipo para asociación/UAG, datos de prueba, Teco Week «3 semanas», Flutter/Django/AWS y boceto adoptado | Alcance; RF-06/09/10 y estados; RNF-01/03/04 | P-10/11/19/20/21 |

No se cotejó F-06 con grabación ni XLSX originales. La actualización integra respuestas del usuario; no afirma nuevas entrevistas, validación profesional, aprobación formal del SRS, contratación de servicios ni software probado. Las fuentes PDF y el respaldo histórico se conservan.

## 8. Acuerdos y cambios

| Fecha | Cambio o acuerdo | Estado |
|---|---|---|
| 2026-11-11 | Base documental inicial, sin programación | Borrador |
| 2026-11-12 | Incorporación del resumen de reunión y sus aclaraciones; preguntas de corte/Excel y candidato comercial | Reportado, sin aprobación del SRS |
| 2026-11-12 | Usuario pide simplificar a una guía de consulta y requerimientos aparte | Organización aplicada; documentos anteriores respaldados fuera de docs |
| 2026-11-12 | Consulta del usuario sobre cómo completar la sección 4 (F-05); el asistente incorpora plantilla de decisiones, subconjunto candidato y escenario de aceptación, sin asignar responsables ni fechas de entrega | Propuesto por el asistente; sin validación ni aprobación de alcance |
| 2026-11-12 | Usuario consulta cómo dibujar cajas de arquitectura e incluirlas en Markdown, con imagen de referencia (F-05); el asistente incorpora ejemplo Mermaid y explicación en la sección 4, con referencias oficiales | Ejemplo documental ilustrativo; sin decisión de arquitectura ni cambios de requisitos |
| 2026-11-12 | Usuario solicita revisión de su boceto móvil/web–API–AWS (imagen de este chat, F-05); el asistente registra ajustes de conexiones, permisos, offline y límites de alojamiento, con fuentes oficiales | Análisis propuesto; sin aprobación de arquitectura, proveedor ni costo cero |
| 2026-11-12 | El usuario pide sustituir su boceto por la vista lógica propuesta por el asistente (F-05: «cambia mi boceto por eso q hiciste tu»); se reemplaza el diagrama de la sección 4 y se ajustan sus notas | Sustitución documental autorizada por el usuario; sin aprobación formal de SRS, proveedor ni despliegue |
| 2026-11-12 | El usuario confirma que completó respuestas en la guía y solicita sustituir suposiciones por definiciones actuales (F-07); se integran roles, reglas, entrega y tecnologías, se retiran dudas respondidas y se sincroniza el SRS conservando sus IDs | Definiciones documentales confirmadas por el usuario; pendientes específicos en sección 5, sin aprobación formal del SRS |
| 2026-11-12 | El usuario solicita los README de OviDocs, OviAPI, OviWeb y OviMobile y propone retirar la carpeta docs porque OviDocs se dedica a documentación (F-05). Se trasladan la guía, los requerimientos y los dos PDF a la raíz de OviDocs, se ajustan las referencias y se redactan los cuatro README a partir de las definiciones vigentes | Organización documental autorizada; sin cambios de requisitos ni aprobación adicional del alcance. Los README distinguen responsabilidades previstas de implementación existente |
| 2026-11-12 | El usuario solicita organizar OviDocs en carpetas por tipo de documento y agregar gitignore en los cuatro repositorios (F-05). Confirma que AGENTS.md debe ignorarse y permanecer local. Se organiza la guía en proyecto/, la especificación en requerimientos/ y los PDF en fuentes/; se actualizan el índice y las referencias | Organización y exclusiones autorizadas; fuentes conservadas, sin cambios de requisitos. AGENTS.md no se publica |

**Siguiente paso:** cerrar el listado de RF/subfunciones de la demo y la fecha de calendario; completar KPIs, datos nutricionales y reglas temporales de sincronización. La guía 0.10 y los requerimientos 0.4 reflejan las respuestas incorporadas, con sus pendientes. El README de OviDocs es el índice de proyecto/, requerimientos/ y fuentes/; los README orientan al equipo entre los cuatro repositorios. Esta reorganización no modifica requisitos ni acredita software implementado, probado o desplegado.
