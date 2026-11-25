# Inventario de diagramas de OviApp

Esta carpeta reúne **58 diagramas** para la revisión de ingeniería de software, Bases de Datos, POO y arquitectura. Los vínculos llevan a la vista específica. Las vistas de clases de sesión y almacenamiento de OviMobile están contrastadas con el código; las demás documentan el diseño. Los diagramas de casos de uso, actividades, componentes y despliegue usan Mermaid con las convenciones descritas en cada documento.

| ID | Tipo | Vista | Trazabilidad |
|---|---|---|---|
| ARQ-01 | Componentes | [Clientes, módulos y persistencia](01_arquitectura.md#componentes) | Guía §4, SRS §1.3 |
| ARQ-02 | Despliegue | [Demo con Render y AWS](01_arquitectura.md#despliegue-demo) | DOC-008, F-13 |
| ER-01 | Entidad relación | [Mapa general del núcleo](02_entidad_relacion.md#nucleo-original) | DOC-003 §1.7.9 |
| ER-02 | Entidad relación | [Identidad, vínculos y afiliación](02_entidad_relacion.md#er-acceso) | RF-01 a RF-04 |
| ER-03 | Entidad relación | [Identidad ovina, estancias y folios](02_entidad_relacion.md#er-produccion) | RF-05 y RF-16 |
| ER-04 | Entidad relación | [Traslados, salidas y ofertas](02_entidad_relacion.md#er-movimientos) | RF-05, RF-16 y RF-21 |
| ER-05 | Entidad relación | [Compromisos, pagos y periodos](02_entidad_relacion.md#er-finanzas) | RF-10 y RF-18 |
| ER-06 | Entidad relación | [Sincronización e intercambio](02_entidad_relacion.md#er-sincronizacion) | RF-13, RF-14 y RNF-08 |
| ER-07 | Entidad relación | [Gestaciones, partos y genealogía](02_entidad_relacion.md#er-reproduccion) | RF-06, RF-15 y RF-20 |
| ER-08 | Entidad relación | [Pesajes, eventos y captura por lote](02_entidad_relacion.md#er-eventos) | RF-08, RF-11, RF-15 y RF-17 |
| ER-09 | Entidad relación | [Correcciones, resoluciones y evidencia](02_entidad_relacion.md#er-evidencias) | RF-07, RF-19 y ADR-006 |
| ER-10 | Entidad relación | [Ingredientes, fórmulas y dietas](02_entidad_relacion.md#er-nutricion) | RF-09 |
| CU-01 | Casos de uso | [Cuenta, sesión y recuperación](03_casos_de_uso.md#cuentas-y-acceso) | RF-01 |
| CU-02 | Casos de uso | [Inventario, ficha e identificación](03_casos_de_uso.md#produccion-y-sanidad) | RF-05 · RF-15 · RF-16 · RF-20 |
| CU-03 | Casos de uso | [Correcciones y revisión institucional](03_casos_de_uso.md#revision-y-economia) | RF-07 · RF-19 |
| CU-04 | Casos de uso | [Invitaciones, equipo y permisos](03_casos_de_uso.md#equipo-y-vinculos) | RF-04 |
| CU-05 | Casos de uso | [Ranchos, afiliación y expediente](03_casos_de_uso.md#ranchos-y-afiliacion) | RF-02 · RF-03 |
| CU-06 | Casos de uso | [Reproducción, partos y crías](03_casos_de_uso.md#reproduccion-y-partos) | RF-06 · RF-15 · RF-20 |
| CU-07 | Casos de uso | [Pesajes, destete y sanidad](03_casos_de_uso.md#manejo-y-sanidad) | RF-08 · RF-11 · RF-15 |
| CU-08 | Casos de uso | [Nutrición, fórmulas y dietas](03_casos_de_uso.md#nutricion-y-dietas) | RF-09 |
| CU-09 | Casos de uso | [Consulta offline, captura y sincronización](03_casos_de_uso.md#sincronizacion-y-offline) | RF-14 |
| CU-10 | Casos de uso | [Traslados, bajas y mortalidad](03_casos_de_uso.md#movimientos-y-bajas) | RF-05 · RF-16 · RF-17 |
| CU-11 | Casos de uso | [Finanzas y cierre de periodos](03_casos_de_uso.md#finanzas-y-cierre) | RF-18 |
| CU-12 | Casos de uso | [Indicadores y reportes por ámbito](03_casos_de_uso.md#indicadores-y-reportes) | RF-10 · RF-16 |
| CU-13 | Casos de uso | [Importación, exportación y portabilidad](03_casos_de_uso.md#intercambio-xlsx) | RF-13 |
| CU-14 | Casos de uso | [Oferta comercial de animales](03_casos_de_uso.md#oferta-comercial) | RF-21 |
| ACT-01 | Actividades | [Captura de parto](04_actividades.md#captura-parto) | RF-06, RF-14 y A-05 a A-08 |
| ACT-02 | Actividades | [Solicitud de corrección](04_actividades.md#flujo-correccion) | RF-07 y RF-19 |
| ACT-03 | Actividades | [Transferencia entre ranchos](04_actividades.md#flujo-transferencia) | RF-05 y RF-16 |
| ACT-04 | Actividades | [Destete parcial o total](04_actividades.md#flujo-destete) | RF-11 |
| ACT-05 | Actividades | [Importación XLSX](04_actividades.md#flujo-xlsx) | RF-13, A-21 y A-30 |
| ACT-06 | Actividades | [Preparación y cierre financiero](04_actividades.md#flujo-cierre) | RF-18 |
| CL-01 | Clases | [Animales, estancias e identificación](05_clases.md#dominio-ovino) | RF-05, RF-16 y DOC-003 |
| CL-02 | Clases | [Sesión y cambio de rancho](05_clases.md#poo-movil) | Observer en OviMobile |
| CL-03 | Clases | [Almacenamiento móvil por cuenta](05_clases.md#poo-almacenamiento) | Repository y composición en OviMobile |
| CL-04 | Clases | [Partos, crías y mediciones](05_clases.md#partos-y-mediciones) | RF-06, RF-08 y RF-15 |
| CL-05 | Clases | [Solicitudes, resoluciones y evidencia](05_clases.md#correcciones-y-evidencia) | RF-07, RF-19 y ADR-006 |
| CL-06 | Clases | [Transferencias y pertenencia](05_clases.md#movimientos-y-estancias) | RF-05 y RF-16 |
| CL-07 | Clases | [Compromisos, pagos y periodos](05_clases.md#asientos-y-pagos) | RF-18 |
| CL-08 | Clases | [Cuentas, vínculos e invitaciones](05_clases.md#cuentas-y-ambitos) | RF-01 y RF-04 |
| SEC-01 | Secuencia | [Registro de parto con dos crías](06_secuencias.md#secuencia-parto) | RF-06, RF-14 y A-06 |
| SEC-02 | Secuencia | [Recuperación del acuse de una captura](06_secuencias.md#secuencia-reintento) | RF-14 y ADR-005 |
| SEC-03 | Secuencia | [Sesión y consulta autorizada](06_secuencias.md#secuencia-sesion) | RF-01, RNF-02 y ADR-004 |
| EST-01 | Estados | [Solicitud de corrección](07_estados.md#estado-correccion) | RF-07 y RF-19 |
| EST-02 | Estados | [Invitación interna](07_estados.md#estado-invitacion) | RF-04 |
| EST-03 | Estados | [Transferencia entre ranchos](07_estados.md#estado-transferencia) | RF-05 y RF-16 |
| EST-04 | Estados | [Operación offline y acuse](07_estados.md#estado-operacion) | RF-14 y ADR-005 |
| EST-05 | Estados | [Periodo financiero](07_estados.md#estado-periodo) | RF-18 |
| EST-06 | Estados | [Cuenta de usuario](07_estados.md#estado-cuenta) | RF-01 y reglas §2.5 |
| EST-07 | Estados | [Vínculo de acceso](07_estados.md#estado-vinculo) | RF-04 y ADR-004 |
| EST-08 | Estados | [Afiliación a la asociación](07_estados.md#estado-afiliacion) | RF-02, RF-03 y reglas §2.4 |
| EST-09 | Estados | [Inventario del animal](07_estados.md#estado-inventario) | RF-05, RF-16 y RF-17 |
| EST-10 | Estados | [Calidad y admisión de la ficha](07_estados.md#estado-calidad-ficha) | RF-05, RF-06, RF-17 y DOC-003 |
| EST-11 | Estados | [Gestación](07_estados.md#estado-gestacion) | RF-06 y RF-15 |
| EST-12 | Estados | [Lactancia y destete de la camada](07_estados.md#estado-lactancia) | RF-11 y reglas §6.4 |
| EST-13 | Estados | [Oferta de un animal](07_estados.md#estado-oferta) | RF-21 |
| EST-14 | Estados | [Carga de evidencia](07_estados.md#estado-evidencia) | ADR-006 y DOC-003 |
| EST-15 | Estados | [Versión de fórmula o perfil nutricional](07_estados.md#estado-formula) | RF-09 y reglas §6.3 |

Para defender la base de datos, presentar ER-01 como mapa inicial y acompañar ER-07 con el [ejemplo de normalización a 3FN](../arquitectura/MODELO_DE_DATOS.md#normalizacion-3fn). Para la evaluación técnica, revisar la [correspondencia con las otras evidencias](../requerimientos/ACEPTACION.md#evaluacion-academica). El alcance y las reglas vigentes permanecen en el [SRS](../requerimientos/REQUERIMIENTOS.md#mapa-del-srs).
