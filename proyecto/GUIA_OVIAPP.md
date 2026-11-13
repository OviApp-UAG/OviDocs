# OviApp — Guía del proyecto para el equipo

Versión 0.13 · Actualizada el 13 de noviembre de 2026.

Esta es la referencia común para entender OviApp, también llamado AgroTech, y consultar las reglas del trabajo del rancho. La especificación formal y sus criterios de aceptación están en [REQUERIMIENTOS.md](../requerimientos/REQUERIMIENTOS.md).

**Estado del proyecto:** se prepara un prototipo académico con datos de prueba para la asociación ganadera y profesores de la UAG. Las secciones 2–4 describen roles, reglas de negocio, alcance y arquitectura. La aprobación formal del alcance y del SRS sigue pendiente. Las dudas concretas se concentran en la sección 5.

## 1. Qué problema resolvemos

OviApp ayuda a productores ovinos a registrar información desde el celular y convertirla en datos útiles para administrar su rancho: animales, nacimientos, crecimiento, alimentación, gastos y resultados del productor. La consulta también debe poder hacerse desde computadora.

Hoy se apoyan en libretas, pizarrones y Excel. A veces el trabajador anota lo sucedido y el dueño lo captura; en otros ranchos el encargado registra directamente.

La reunión menciona ranchos desde 10–20 hasta 1,000 animales y uso diario o semanal. Son referencias del levantamiento, no límites de capacidad acordados. La visión es comenzar en Jalisco y crecer después; la primera entrega es el prototipo de la sección 4.

## 2. Quién usa la aplicación

Las facultades de cada rol se describen a continuación. El ámbito de acceso es independiente de la posibilidad de modificar un registro bloqueado.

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

**Identificación de los animales:** el folio interno se conserva de por vida y es único dentro del rancho; puede repetirse entre ranchos. No se establece como clave única global del sistema. El SINIIGA es único a nivel nacional y puede agregarse después del nacimiento; no es obligatorio disponer de él para dar de alta una cría. Falta precisar formatos, obligatoriedad de los demás campos, reemplazo de aretes y tratamiento del folio al transferir un animal (P-05).

Los padres externos o desconocidos se muestran con la etiqueta «Borrego externo». Queda pendiente cómo conservar la identidad de un progenitor externo conocido y distinguirla de la ausencia de información (P-15); la etiqueta por sí sola no identifica a un mismo progenitor.

Sexo, etapa de vida, situación reproductiva, ubicación y estado sanitario son dimensiones diferentes. Una hembra puede estar en lactancia y además en tratamiento.

#### Modelo de estados de los ovinos

El modelo separa el estado general y los estados internos del animal. El destete de la madre ocurre cuando todas sus crías han sido destetadas. Los umbrales de edad, excepciones y reglas sanitarias/nutricionales que requieren al especialista permanecen en P-17, P-21 y P-22; el modelo no acredita validación profesional de esas reglas.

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

El registro de nacimientos sigue estas reglas:

- **Corte por mes calendario:** el alta directa corresponde al mismo mes en que nació el animal. Si nace el último día del mes, ese día es el único disponible para el alta directa.
- **Bloqueo de edición:** desde que el productor registra el nacimiento, pierde la posibilidad de modificarlo directamente. Cualquier corrección se solicita a la asociación con evidencia fotográfica.
- **Reserva durante la captura:** al iniciar el registro, se bloquea para evitar capturas simultáneas. Si no se completa, vuelve a habilitarse para que otra persona lo termine. Falta definir qué se reserva, cuándo se libera y cómo funciona entre dispositivos sin conexión (P-07/P-23).
- **Fuera de periodo:** las altas y modificaciones extemporáneas pasan por la asociación, que autoriza los cambios con evidencia.
- **Captura offline:** el envío toma como referencia el momento de subida y solo se admite dentro del periodo válido. Falta distinguir si esa fecha se usa únicamente para validar el plazo o si afecta a algún dato del evento; la fecha real de nacimiento debe distinguirse de la de recepción (P-23).

Como criterio de integridad del análisis, un parto y sus crías deben conservarse completos y sin duplicarse por reintentos. La trazabilidad propuesta conserva original, cambios, motivo, evidencia, solicitante, resolutor y fechas. Sus campos exactos y el protocolo de resolución siguen pendientes en P-03.

### Pesos, lactancia y destete

Se registran pesos al nacimiento, 60 días cuando aplique, destete, 120 días, 150 días y evaluación/evento. Cada medición tiene fecha y unidad. El peso de destete no sustituye automáticamente otro hito; la edad se obtiene de nacimiento y fecha de consulta.

La fecha prevista de destete es nacimiento más duración configurada por el productor. **El valor inicial es 75 días y la configuración aplica a todo el rancho.** Las referencias de 60 y 90 días son alternativas mencionadas en la reunión, no otros valores iniciales.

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

La información se mantiene hasta que el dueño decide desecharla y la asociación conserva acceso incluso después de la baja. **P-04 debe precisar qué significa desechar:** retirar de la vista del dueño, archivar o eliminar físicamente. No se afirma que un borrado físico permita a la vez acceso permanente de la asociación.

Para evaluar a una madre se conservan sus crías nacidas, cuáles sobrevivieron y cuáles fallecieron, con causa cuando esté disponible. Esa evaluación es manual; no se define una decisión automática de tratamiento o descarte. La supervivencia de crías vinculada a una madre no equivale a mortalidad de la propia madre.

### Sin conexión y sincronización

La captura sin cobertura guarda la información en el dispositivo hasta recuperar conexión y después sincroniza automáticamente. Se distingue «guardado en este dispositivo» de «confirmado para el rancho».

- **Cobertura:** el objetivo es que la mayor parte del programa funcione offline. Aún falta una lista verificable de operaciones incluidas; no se presenta esa intención como cobertura total ya especificada (P-06).
- **Persistencia:** las capturas pendientes se mantienen hasta recuperar conexión. Los límites de almacenamiento y el comportamiento si se llena o pierde el dispositivo siguen por definir (P-06/P-20).
- **Fotografías:** se exige una foto por registro en solicitudes de cambio, nacimientos y campeonatos; el tamaño máximo indicado es 5 MB. Si la foto falla al sincronizar, se solicita una nueva. Formatos y tratamiento de un envío parcial siguen pendientes (P-06/P-22/P-23).
- **Conflictos:** la regla indicada es conservar los datos del último registro realizado. Falta determinar qué marca temporal fija ese orden, qué pasa con empates y cómo se aplica a campos bloqueados o eventos incompatibles (P-07). No se adopta silenciosamente el orden de llegada al servidor.
- **Revocación:** se rechazan las solicitudes pendientes del usuario revocado y se bloquea su acceso a los datos. El mecanismo para hacerlo efectivo en un dispositivo desconectado sigue pendiente (P-08/P-22).
- **Nacimientos:** aplican la reserva temporal, bloqueo definitivo para el productor, cierre mensual y ruta de autorización de la asociación descritos en su sección. La regla del último registro no autoriza por sí misma modificar un nacimiento bloqueado.

### Excel, indicadores y economía

El productor quiere capturar en la aplicación y generar la **Sábana XLSX** para enviarla a asociación/técnico. También se ha solicitado importación, pero sus reglas de errores y duplicados siguen abiertas. El resumen describe A–X: folio, ADN, chip, fechas, edades, pesos, circunferencia, progenitores/folios, raza, parto, concepción, color, sexo y fecha de corte. Faltan los archivos originales para comprobar tipos y columnas; en particular, no confundir «tipo de destete» y «tipo de parto».

Los indicadores muestran rancho, periodo, población y datos faltantes. La demostración contempla KPIs con definiciones verificables; la lista final y las fórmulas cotejadas siguen pendientes. El resumen describe:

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

QR para ficha comercial/técnica y exposiciones, campeonatos, nutrición avanzada, marketplace y subastas aparecen en el levantamiento. No hay lista concreta de funciones diferidas. La comprobación de sustituciones descrita en alimentación es una función prevista; no debe confundirse con otras funciones de nutrición avanzada aún sin detalle. QR no implica acceso público a todos los datos; ventas/subastas no implican pagos o pujas ya definidos.

## 4. Primera entrega y arquitectura

### Entrega académica

| Aspecto | Definición vigente | Precisión que falta |
|---|---|---|
| Propósito | Entregar un prototipo funcional a la asociación ganadera y profesores de la UAG; lo presentan los miembros del equipo con datos de prueba | Personas/funciones que aceptarán formalmente la entrega |
| Presentación | Teco Week Invierno | Fecha de calendario pendiente de confirmar |
| Evaluación | Entregar el prototipo y cumplir los requisitos; no se dispone de una rúbrica adicional | Identificar qué requisitos y subfunciones se exigirán para aceptar la entrega |
| Flujos de demostración | Registro completo de nacimientos, fórmulas de dietas, estados de las borregas y KPIs bien definidos | Datos y resultados esperados de cada escenario; lista y fórmulas de los KPIs |
| Amplitud | Incluir la mayor cantidad posible de funciones manteniendo el flujo adecuado | Lista finita de RF/subfunciones comprometidos; «las mayores posibles» no permite verificar completitud |
| Diferimientos | Omitir funciones que no aporten valor y puedan retirarse sin romper el flujo | Nombres concretos y efecto de cada exclusión; sanidad y economía no tienen decisión expresa de entrega |
| Aprobación formal | Pendiente | Aceptante, versión, fecha y evidencia del alcance aceptado |

El resumen de reunión plantea comenzar con ficha, pesajes e indicadores. Los flujos de la demostración se describen en la tabla anterior. Nacimientos se relaciona con RF-05/06/07/19; dietas con RF-09; estados con RF-05/08/11/17; KPIs con RF-10 y sus datos de entrada. Esa relación no compromete automáticamente todos los subflujos de esos RF.

El objetivo académico está definido. La preparación para uso real requerirá soporte, respaldo, recuperación y seguridad comprobados.

### Arquitectura general y stack tecnológico

Dos clientes —la aplicación móvil y el portal de la asociación— consumen una **API REST centralizada sobre HTTPS**. La API concentra autenticación, autorización y reglas de negocio; accede a **PostgreSQL** como base de datos relacional central y a **Amazon S3** para imágenes y evidencias. El móvil utiliza **SQLite** para persistencia local y capturas pendientes de sincronización.

El diseño contempla **una instancia Amazon EC2 con Linux**, con la API y PostgreSQL en **contenedores distintos**, gestionados mediante **Docker Compose**. El contenedor de API utiliza Django REST Framework y Gunicorn; el contenedor de PostgreSQL utiliza un volumen persistente. Ambos se comunican por una red interna privada y PostgreSQL no se expone públicamente. Amazon S3 permanece como servicio separado dentro de AWS.

| Componente | Tecnología o definición | Detalles pendientes |
|---|---|---|
| Aplicación móvil | Flutter + Dart | Versiones y dispositivos objetivo |
| Persistencia móvil | SQLite | Estructura local, migraciones, protección y límites de almacenamiento |
| Portal de la asociación | React + TypeScript + Vite | Versiones, navegadores y alcance PWA/offline |
| Backend | Python + Django REST Framework + Gunicorn, en un contenedor de la instancia EC2 | Versiones, contratos de endpoints y configuración de entrada HTTPS |
| Base de datos central | PostgreSQL en otro contenedor de la misma EC2, con volumen persistente | Versión, dimensionamiento, respaldo y recuperación |
| Infraestructura cloud | AWS; Amazon EC2 con Linux para API y DB | Cuenta/plan, región, tamaño de instancia, alojamiento del portal, límites y costos |
| Contenedores | Docker Compose; API y DB en contenedores separados con conexión interna privada | Versiones, configuración de red, volúmenes y operación |
| Almacenamiento de imágenes | Amazon S3 | Buckets, permisos, acceso a objetos, retención y recuperación |
| Autenticación | Centralizada en la API | Mecanismo de sesión o tokens, expiración, renovación y recuperación de acceso |
| Autorización | RBAC + permisos por rancho | Matriz por operación y ámbito de afiliación de la asociación |
| Comunicación | REST API sobre HTTPS | Contratos, errores, reintentos y sincronización |
| Control de versiones | GitHub | Organización del trabajo del equipo |

La intención de aprovechar recursos gratuitos de AWS está sujeta a las condiciones de la cuenta y al consumo real. Las elecciones tecnológicas no acreditan contratación, costo cero ni infraestructura desplegada.

### Diseño de arquitectura y alojamiento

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

La API conserva las responsabilidades de usuarios, asociaciones, ranchos, ovinos, reproducción, sanidad, nutrición, finanzas y reportes, además de sincronización, auditoría y acceso al almacenamiento. Esta distribución no incorpora automáticamente todas sus funciones a la demostración; la lista comprometida continúa pendiente en P-10.

La API aplica el rol, el ámbito de rancho y la afiliación antes de consultar o modificar información. Autenticación identifica a la persona; autorización determina qué operaciones y datos puede utilizar. Incluir veterinarios en el cliente móvil no les concede acceso transversal a todos los ranchos.

PostgreSQL conserva los datos del dominio y las referencias y metadatos de imágenes; S3 conserva los objetos. SQLite mantiene los datos locales y las capturas pendientes del móvil. Esta separación no resuelve por sí misma el orden de conflictos, los bloqueos offline, la revocación de acceso ni el envío parcial de registros e imágenes.

API y DB comparten la misma instancia EC2, pero se ejecutan en contenedores separados. Los clientes acceden a la API por HTTPS y no se conectan directamente a PostgreSQL. El volumen conserva la persistencia de la base; la política de respaldo y recuperación se define por separado. Ambos servicios comparten los recursos y la disponibilidad de la instancia.

La entrada HTTPS del diagrama representa el acceso a la API; la terminación TLS y su configuración siguen pendientes. El portal está orientado a la asociación, pero su alojamiento, la consulta del productor desde computadora y los mecanismos concretos de PWA/offline continúan por precisar. La instancia, los volúmenes, la red, la operación y los costos requieren definición en P-20. Esta vista describe el diseño previsto, no un despliegue existente.

## 5. Dudas que siguen pendientes

Los pendientes P-01–25 identifican los detalles aún no resueltos del proyecto.

| ID | Pendiente actual |
|---|---|
| P-01 | Protocolo de solicitudes de cambios de la asociación para datos distintos de nacimientos y muerte; permisos detallados de exportación |
| P-02 | Separar técnico evaluador de asociación y veterinario; quién concede el ámbito del técnico/veterinario y qué ranchos abarca |
| P-03 | Campos y evidencias exactos de una corrección de nacimiento, autorización/rechazo, trazabilidad y reversión; el bloqueo del productor al registrar ya está definido |
| P-04 | Qué significa desechar información por decisión del dueño y cómo se conserva el acceso de la asociación después de una baja; distinguir vista, archivo y eliminación |
| P-05 | Campos obligatorios, formatos, reemplazo de aretes y folio en transferencias; el folio vitalicio por rancho y el alta posterior de SINIIGA ya están definidos |
| P-06 | Lista exacta de operaciones offline de móvil/web, límites de almacenamiento y envío parcial de fotos; conservar pendientes hasta reconexión ya está definido |
| P-07 | Marca temporal y desempate del «último registro»; conflictos con eventos bloqueados, reserva de nacimientos y dispositivos desconectados |
| P-08 | Alta/revocación de cuentas, afiliaciones y varias asociaciones; mecanismo de sesión o tokens de la API centralizada, expiración, renovación y recuperación de acceso; efecto operativo de revocación offline. El trabajador participa en un solo rancho |
| P-09 | Alcance económico de la entrega, categorías de costos/ingresos, periodo, asignación y cálculo de costos sin registro de dieta suministrada |
| P-10 | Fecha exacta de Teco Week, RF/subfunciones exigidos, aceptante y recursos gratuitos comprobados |
| P-11 | KPIs de la demo, fórmulas cotejadas, cohortes, excepciones, denominador cero, datos faltantes y redondeos |
| P-12 | Facultades para cambiar duración del destete y efecto sobre fechas previstas existentes; valor inicial de 75 días, alcance por rancho y destete parcial ya definidos |
| P-13 | Plantilla XLSX, duplicados, actualizaciones y aceptación total/parcial de importación |
| P-14 | Inclusión de QR, contenido/permisos y acceso público, autenticado u offline |
| P-15 | Profundidad genealógica, referencia «4 ovejas» e identidad de progenitores externos conocidos frente a desconocidos; etiqueta «Borrego externo» definida |
| P-16 | Mediciones obligatorias, unidades y tolerancias a hitos de 120/150 días |
| P-17 | Umbrales y excepciones del modelo de estados, ingreso de adultos, nacimiento histórico y lactancia si fallecen todas las crías |
| P-18 | Datos/pruebas y flujo de corrección de muerte, otras categorías de baja y ejecución de transferencias; causa pendiente y efecto desde la muerte reportada ya definidos |
| P-19 | Dispositivos/navegadores, consulta del productor desde computadora y metas de tiempo/errores de captura |
| P-20 | Capacidad, concurrencia y dimensionamiento de la EC2 compartida por API y DB; versiones y configuración de Linux, Docker Compose y Gunicorn; red privada, entrada HTTPS/TLS y volúmenes persistentes; respaldo, pérdida tolerable y recuperación; alojamiento del portal, región y costos de AWS; configuración, permisos y retención de S3 |
| P-21 | Catálogos, unidades, porcentajes y datos nutricionales del MVZ, reglas de sustitución y ejemplos validados; versiones de fórmulas/precios sin historial de dieta suministrada |
| P-22 | Unidades y excepciones de la cartilla, validación profesional del modelo sanitario; formatos/retención de fotos y protección local. Datos de prueba para demo ya definidos |
| P-23 | Hora/zona del corte mensual, fecha de recepción frente a nacimiento/captura offline, reserva y liberación de registros y fotos pendientes al cerrar mes |
| P-24 | Recibir y cotejar XLSX originales de Proyección y Sábana anonimizados |
| P-25 | Inclusión futura y reglas de publicación comercial, negociación, subastas y posibles pagos |

**Siguiente prioridad:** concretar P-10 y P-11 para la demostración; resolver P-23/P-07 para nacimientos offline y P-21 para dietas. Cotejar P-24 si Excel o los cálculos dependen de sus archivos. Resolver el resto según las funciones comprometidas, sin declarar cerrada una entrega cuyo listado sigue abierto.

Referentes de las fuentes: Dr. Uriel y productores/asociación; MVZ Álvaro Ramírez Leal; Mtro. Manuel Alejandro Meléndez Aldana; docentes para alcance académico. Se mencionan seis asesores de Agropecuaria sin lista nominal. Los datos nutricionales dependen del MVZ; las asignaciones y fechas de respuesta siguen por concretar.

## 6. Cómo mantener los requerimientos

Esta guía es dueña del contexto, reglas y preguntas. [REQUERIMIENTOS.md](../requerimientos/REQUERIMIENTOS.md) conserva comportamiento y aceptación, con RF-01–20 y RNF-01–04 originales; RF-21 es el candidato comercial posterior. No renumerar por reorganizar archivos.

Cada requisito debe especificar ID, actor, comportamiento, condiciones, resultado verificable, fuente documental cuando exista, prioridad, estado y pendientes. Los criterios de aceptación son propuestas de verificación hasta su validación. Una definición de diseño no acredita software implementado o probado.

Distinguir requisitos reportados, propuestas, definiciones de diseño, validaciones con los interesados y aprobaciones formales. Registrar la fuente documental y la evidencia disponible sin atribuir a un documento decisiones que no contiene.

Antes de cerrar una versión, revisar escenarios de acceso a rancho ajeno; parto con reintento; alta el último día de mes y reconexión posterior; corrección con foto; destete parcial; muerte sin pérdida de historia; conflicto offline; Excel con errores y cálculos con faltantes. No hay pruebas de software ejecutadas.

Mantener formularios móviles claros, etiquetas además de color y mensajes que no pierdan la captura. Para uso real, definir quién mantiene el sistema, atiende problemas, respalda/recupera datos y permite exportarlos. Las elecciones técnicas necesitan contrastarse con alcance y RNF; no equivalen a una validación de capacidad o costo.

## 7. Fuentes documentales

| Fuente | Contenido de referencia |
|---|---|
| F-02: [AgroTech Resumen.pdf](../fuentes/AgroTech%20Resumen.pdf) | Consolidado documental del levantamiento de AgroTech |
| F-06: [Resumen Reunion.pdf](../fuentes/Resumen%20Reunion.pdf) | Reunión del 10 de noviembre de 2026. Roles y operación offline: pp. 3, 14 y 16; nacimientos: p. 4; módulos: pp. 5–7; certificados y Excel: pp. 8–13; alcance: pp. 2, 14 y 20 |

Estas fuentes documentan el levantamiento. Su inclusión no implica aprobación formal del SRS ni validación del diseño técnico. Se conservan sus identificadores para mantener las referencias existentes.

### Trazabilidad por tema

| Tema del proyecto | Requisitos relacionados | Pendientes relacionados |
|---|---|---|
| Roles: trabajador en un rancho, asociación cambia por solicitudes y facultades sanitarias | RF-03/04/08/19; RNF-02 | P-01/02/08 |
| Folio vitalicio por rancho, SINIIGA posterior y etiqueta «Borrego externo» | RF-05/15/20 | P-05/15 |
| Corte por mes, bloqueo al registrar y autorización de asociación | RF-06/07/19 | P-03/07/23 |
| Destete: 75 días iniciales, configuración por rancho, parcial y aviso sin dieta | RF-08/09/11 | P-12/17/21 |
| Cartilla obligatoria, animales incluidos y corral actual sin movimientos | RF-08 | P-22 |
| Dietas por estado, sustituciones con datos del MVZ, costo por kg y sin registro de dieta suministrada | RF-09/10/18 | P-09/11/21 |
| Muerte: causa pendiente, corrección por asociación, fecha efectiva e historia comprador/vendedor | RF-05/10/16/17/20 | P-04/18 |
| Offline: conservar pendientes, fotos de 5 MB, último registro y revocación | RF-04/06/07/14/19; RNF-02/07 | P-06/07/08/22/23 |
| Prototipo para asociación/UAG, datos de prueba y presentación en Teco Week | Alcance; RF-06/09/10 y estados; RNF-01/03/04 | P-10/11/19/20/21 |

El diseño técnico de la sección 4 complementa las reglas de negocio y distribuye las responsabilidades entre los cuatro repositorios. Los permisos de negocio y los pendientes de sincronización, capacidad y aceptación se mantienen independientes de la elección tecnológica.

El cotejo con los XLSX originales sigue pendiente. Los documentos fuente se conservan en `fuentes/`.

## 8. Siguientes pasos

Cerrar el listado de RF y subfunciones de la demostración y su fecha de calendario; completar los KPIs, los datos nutricionales y las reglas temporales de sincronización. Los pendientes específicos se mantienen en la sección 5.
