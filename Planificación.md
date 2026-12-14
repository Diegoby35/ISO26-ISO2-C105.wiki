# 📅 Planificación del proyecto (PUD)

Planificación del Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica (SESCAM) según el Proceso Unificado de Desarrollo: fases, iteraciones, estimaciones (en horas y en tokens), costes, fechas, releases y versiones.

> **Resumen:** 38 CU (1 RF = 1 CU = 1 iteración) · 6 personas · 30 €/h · Inicio el 06/10/2026 · Línea base de la arquitectura el 09/11 · Releases el 16/11 (v0.1.0), el 03/12 (v0.2.0) y el 07/12 (v0.3.0) · Entrega el **15/12/2026 (v1.0.0)** · Presupuesto **39.040 €** (43.360 € con contingencia) · ≈ 13,5 M tokens
>
> **Plan v3 (30/11/2026):** las iteraciones pendientes se han replanificado (D-31). Las fechas de esta página son las del **plan original y no se modifican**; las nuevas están en el [apartado 10. Plan v3](#10-plan-v3-replanificación-del-30112026).
>
> **Cambio de alcance (10/12/2026, D-52):** no se hace cliente móvil. Los CU del paciente se usan desde el móvil y la tableta con el cliente web adaptable (RNF-03) y el módulo `cliente-movil` se retiró del repositorio el 11/12/2026. Lo que dice esta página sobre el `cliente-movil` es el plan original y **se mantiene sin cambios**; el cambio está en el [apartado 11](#11-cambio-de-alcance-cliente-móvil-10122026-d-52).
>
> **Plan v4 (12/12/2026, D-54):** se añade la release `v0.3.0` el 12/12, la `v1.0.0` pasa al 13/12 o al 14/12 y la Release 3 se reparte según las issues. Incluye la lista de lo que queda por corregir antes de la entrega: [apartado 12. Plan v4](#12-plan-v4-replanificación-del-12122026).

---


## 1. Enfoque, parámetros base y supuestos

El PUD se apoya en tres características: está **dirigido por casos de uso**, es **iterativo e incremental** y está **centrado en la arquitectura**. Para este proyecto vinculamos cada requisito funcional (RF) con un caso de uso (CU) y cada CU con una iteración. Así sabemos en todo momento qué se construye, cuándo y con qué versión de cada componente, y evitamos el no determinismo del *vibe coding*: el agente de IA solo trabaja sobre el CU de la iteración en curso, con los contratos que ha diseñado el equipo.

Seguimos los pasos de la metodología del Tema 1 (T.01.02): identificar los RF (38 RF, ver [[Requisitos y casos de uso|Requisitos-y-Casos-de-uso]]), mapearlos a CU, priorizar los CU, asignarlos a iteraciones y fases, estimar el esfuerzo RADIT, secuenciar las iteraciones y calcular el coste, la duración y la fecha final.

**Parámetros y restricciones del proyecto**

| Parámetro | Valor | Origen |
|---|---|---|
| Equipo | 6 ingenieros de software con perfil similar (sin especialidades) | Equipo |
| Coste por hora | 30 €/h por persona | Decisión del equipo |
| Jornada | 40 h/semana por persona (8 h/día). Capacidad del equipo: 48 h-persona por día laborable | Enunciado |
| Coste de la Iteración 0 | 1.000 € (recursos humanos) | Enunciado |
| Coste de la Iteración N | 2.000 € (recursos humanos) | Enunciado |
| Mapeo de alcance | 1 RF = 1 CU = 1 iteración | Enunciado (simplificación recomendada) |
| Fecha límite de entrega del producto | 15 de diciembre de 2026 | Enunciado / sesión de arranque |
| Entrega del Trabajo de Teoría 1 | 13 de noviembre de 2026 | Enunciado |
| Calendario laboral | Lunes a viernes. No laborables en el periodo: 2/11 (traslado de Todos los Santos en Castilla-La Mancha) y 8/12 (Inmaculada Concepción) | Decreto 44/2025 de CLM |
| Arquitectura | Cliente/servidor con MVC: un módulo `servidor` y dos clientes (`cliente-web` y `cliente-movil`) | Enunciado y Acta 03 (20/10) |
| Stack de desarrollo | Java 21 y proyecto multimódulo Apache Maven, con el cliente web en HTML generado en Java (sin frameworks); Visual Paradigm y PlantUML para los modelos | Enunciado (Java, Maven, Visual Paradigm) y D-17 (sustituye a la idea inicial de Spring Boot) |
| Stack de soporte (AI4SE) | VS Code + GitHub Copilot (licencia de estudiante UCLM, 0 €) y una suscripción compartida de Claude (20 €/mes) para tareas de arquitectura | Acta 01 (D02) para Copilot; Claude, decisión del equipo |

> **Cambio respecto al plan inicial (D-17):** al principio se pensó en Spring Boot. Al empezar la construcción el equipo decidió generar el HTML del cliente en Java, con el servidor HTTP del JDK y comunicación simulada (D-13), para que todo el código quede dentro de Maven, se pruebe con JUnit y cuente para la cobertura de JaCoCo. La API REST real se deja para una fase posterior (D-17, fase 2).

**Supuestos adicionales** (también recogidos en `DECISIONS.md`):

- Cada iteración la ejecuta el equipo completo sobre un único CU, como pide el enunciado. Dentro de la iteración, el trabajo de cliente y de servidor se reparte en dos *sub-issues* (como ya están creados en GitHub), que avanzan en paralelo sobre la misma interfaz.
- Las integraciones con SSO, HCE, admisión y RIS/PACS se diseñan como interfaces y se prueban con sistemas simulados (dobles de prueba), porque no tenemos acceso a sistemas hospitalarios reales.
- Por la simplificación 1:1, el plan se parece a una cascada de 38 miniiteraciones. Lo aceptamos para aprender a controlar el proceso, y lo compensamos agrupando las iteraciones en releases y manteniendo la arquitectura en módulos con bajo acoplamiento.

## 2. Roles y responsabilidades: ingenieros y agentes de IA

El equipo decide y la IA ejecuta: los ingenieros se encargan de los requisitos, la priorización, la planificación, el análisis y diseño de cada CU, la arquitectura, el diseño de las pruebas y la revisión. El agente implementa el diseño y los casos de prueba y los ejecuta. "El ingeniero diseña las interfaces; la IA implementa los contratos".

| Tarea de ingeniería | Responsable principal | Herramienta | Función del humano |
|---|---|---|---|
| Requisitos y CU | Humano | Visual Paradigm / GitHub Issues | Creación, priorización y validación |
| Análisis y diseño del CU | Humano (la IA puede aconsejar) | Visual Paradigm / PlantUML | Decide y aprueba los diagramas |
| Interfaces y contratos | Humano | Interfaces Java / controladores Spring | Especificación formal de entradas y salidas |
| Implementación | IA | GitHub Copilot / Claude | Supervisión e integración en el módulo Maven |
| Pruebas unitarias y de integración | Híbrido: el humano diseña y la IA implementa | JUnit 5 / Mockito / Copilot | Comprobar la cobertura y que los tests prueban algo real |
| Revisión y aprobación | Humano | Pull requests de GitHub | Inspección obligatoria antes del *merge* en `develop` |

La responsabilidad final del desarrollo es de los miembros humanos del equipo.

## 3. Priorización de los casos de uso

En la reunión del 13/10 (Acta 02) se asignó una prioridad a cada CU, que está en el campo *Priority* (P0, P1, P2) del tablero del proyecto en GitHub. Los criterios fueron, por este orden:

1. **Riesgo arquitectónico.** Primero van los CU que fijan la arquitectura: seguridad y roles, configuración del catálogo de pruebas, auditoría y entidades centrales (paciente y cita).
2. **Valor para el cliente y dependencias.** Después, el ciclo clínico mínimo: solicitar una prueba, citarla, realizarla e informarla. Un CU no puede ir antes que aquellos de los que depende. Por ejemplo, CU13 (generación automática de citas) depende de CU12 (prescripción de seguimiento) y de CU25 (citas).
3. **Funcionalidades complementarias.** Al final, las estadísticas, el *feedback* del paciente y los reportes.

El resultado son tres bloques de prioridad:

- **P0:** núcleo y arquitectura base (13 CU).
- **P1:** módulos esenciales, portal del paciente e integración con sistemas hospitalarios (20 CU).
- **P2:** analítica, *feedback* y reportes (5 CU).

## 4. Estimación del esfuerzo (RADIT) y efecto de la IA

**Método.** Estimar 38 CU uno a uno con precisión no es realista en la fase de Inicio, así que clasificamos cada CU en tres clases de complejidad y estimamos el esfuerzo RADIT de cada clase, con y sin agente de IA. Las horas son horas-persona del equipo para el CU completo (cliente y servidor).

- **Baja (B):** consultas sencillas o cambios de estado (por ejemplo, consultar o confirmar una cita).
- **Media (M):** gestión con reglas de negocio (altas, cancelaciones, listas de espera, informes operativos).
- **Alta (A):** CU que fijan la arquitectura, integran sistemas externos o automatizan procesos (roles y permisos, configuración, auditoría, citas con concurrencia, integración HL7/FHIR/DICOM, generación automática de citas, visor de imágenes).

| Clase | R | A | D | I | T | Total con IA | Total sin IA | Duración con IA (equipo de 6) |
|---|---|---|---|---|---|---|---|---|
| Baja (7 CU) | 1 | 2 | 4 | 6 (15) | 5 (7) | **18 h** | 29 h | 0,375 días |
| Media (23 CU) | 2 | 4 | 7 (8) | 9 (22) | 8 (11) | **30 h** | 47 h | 0,625 días |
| Alta (8 CU) | 3 | 7 | 12 (13) | 14 (35) | 12 (17) | **48 h** | 75 h | 1 día |

*Entre paréntesis, la estimación sin agentes de IA cuando es distinta.*

**Cómo afecta la IA a cada disciplina.** La IA reduce sobre todo la Implementación (aproximadamente un 60 %) y, en menor medida, las Pruebas (alrededor del 30 %), porque escribe el código y los tests a partir de los contratos. Apenas reduce el Diseño, y no reduce nada los Requisitos ni el Análisis, porque son responsabilidad humana. Las horas de Implementación y de Pruebas "con IA" incluyen el tiempo de **revisión humana** del código generado: la IA genera código en minutos, pero el cuello de botella pasa a ser la inspección y la aprobación del PR.

| Disciplina | Horas con IA | Horas sin IA | Reducción |
|---|---|---|---|
| Requisitos | 77 | 77 | 0 % |
| Análisis | 162 | 162 | 0 % |
| Diseño | 285 | 316 | 10 % |
| Implementación | 361 | 891 | 59 % |
| Pruebas | 315 | 438 | 28 % |
| **Total 38 CU** | **1.200 h** | **1.884 h** | **36 %** |

**Sesgo de optimismo.** El agente estima el tiempo de generar código, no el de revisarlo y corregirlo, así que sus estimaciones tienden a ser optimistas. Para compensarlo, las horas incluyen la revisión y dejamos 3 días laborables de **contingencia** (144 h, el 12 % del esfuerzo de construcción) antes de la Iteración N. Si el esfuerzo real se desvía más de un 20 % de lo estimado en dos iteraciones seguidas, se replanifica en la reunión semanal.

**Parámetros de la IA.** Aunque el agente puede trabajar 24x7, cada entrega espera a que la revise un humano, así que la duración se calcula con la capacidad del equipo (48 h-persona/día). Usamos Copilot, con modelos orientados a código, para implementar: un modelo especializado necesita menos ciclos de revisión, y eso ahorra tiempo y tokens. Claude se reserva para tareas de arquitectura.

**Estimación en tokens.** Estimamos el consumo del agente por clase de CU a partir de tres valores:

- **Interacciones** (peticiones al agente) por CU, incluidas las rondas de corrección tras la revisión humana.
- **Tokens de entrada** por interacción: unos 12.000, entre el issue, los contratos, `DECISIONS.md` y los ficheros del módulo que el agente lee.
- **Tokens de salida** por interacción: unos 1.500 (código, tests y explicaciones).

| Clase | Interacciones por CU | Entrada por CU | Salida por CU | Total por CU | CU | Total de la clase |
|---|---|---|---|---|---|---|
| Baja | 15 | 180.000 | 22.500 | 202.500 | 7 | 1,42 M |
| Media | 25 | 300.000 | 37.500 | 337.500 | 23 | 7,76 M |
| Alta | 40 | 480.000 | 60.000 | 540.000 | 8 | 4,32 M |
| **Total** | **1.000 interacciones** | **12,0 M** | **1,5 M** | | **38** | **≈ 13,5 M tokens** |

Casi el 90 % de los tokens son de entrada: el agente gasta más leyendo contexto que escribiendo código. Por eso mantener `DECISIONS.md` y las issues breves y precisas reduce el consumo. Además, un modelo especializado en código, que acierta antes, necesita menos interacciones por CU.

Con las licencias elegidas (Copilot con licencia de estudiante y una suscripción de Claude), el coste por token es 0 € mientras no se superen los cupos de uso de cada plan. Las 1.000 interacciones salen a unas 33 por persona y semana durante las 5 semanas de Elaboración y Construcción. Si se superaran los cupos, se pasaría a un modelo más barato para las tareas sencillas (CU de clase baja y tests), en lugar de pagar uso adicional.

En la It. 1 pediremos al agente su propia estimación de tokens para CU33 y la compararemos con esta. La diferencia se registrará en `DECISIONS.md` y servirá para ajustar las interacciones por CU.

## 5. Fases, iteraciones y calendario

Fases e hitos del PUD en este proyecto:

| Fase | Iteraciones | Fechas | Hito |
|---|---|---|---|
| Inicio | It. 0 | 06/10/2026 – 30/10/2026 | Objetivo de ciclo de vida: requisitos, CU, prioridades, plan, repositorio, Git Flow y wiki |
| Elaboración | It. 1 – 5 | 03/11/2026 – 09/11/2026 | Línea base de la arquitectura del sistema |
| Construcción | It. 6 – 38 | 09/11/2026 – 07/12/2026 | Capacidad operacional inicial (Release 3) |
| Reserva de contingencia | — | 09/12/2026 – 11/12/2026 | Absorber desviaciones (sesgo de optimismo) |
| Transición | It. N | 14/12/2026 – 15/12/2026 | Entrega del producto (v1.0.0) |

**Iteración 0: Inicio (06/10 – 30/10).** Coincide con las reuniones de los martes 6, 13, 20 y 27 de octubre. En ella:

- Se crean el repositorio, Git Flow (`main` y `develop`), la plantilla de issue "Caso de uso", el tablero Kanban, la wiki y el fichero de decisiones.
- Se obtienen el catálogo de 38 RF con sus issues y *sub-issues*, el diagrama general de CU en Visual Paradigm y la priorización.
- Se decide pasar a una arquitectura cliente/servidor (Acta 03).
- Se prepara la estructura Maven (pom padre, `servidor`, `cliente-web` y `cliente-movil`).
- Se elabora esta planificación.

**Elaboración (It. 1 – 5).** Contiene los CU que crean las entidades centrales, es decir, los que más riesgo arquitectónico tienen. Al terminarla debe existir la línea base de la arquitectura: capas MVC en cliente y servidor, seguridad y roles, persistencia de paciente y cita, auditoría y configuración del catálogo. Además, en la Elaboración se definen las interfaces (puertos) de integración con los sistemas hospitalarios. Su implementación se hace en CU36, que el equipo priorizó como P1. Las iteraciones de Construcción se apoyan en esa base sin tomar nuevas decisiones de arquitectura.

**Construcción (It. 6 – 38).** Desarrolla el resto de CU por bloques de prioridad (P0, P1 y P2).

**Iteración N: Transición (14/12 – 15/12).** Integra los módulos Maven, ejecuta las pruebas de integración, carga y rendimiento, prepara el empaquetado y el despliegue en preproducción, y redacta el manual de usuario y la formación. Termina con la entrega del producto (v1.0.0).

Como todo el equipo trabaja en cada CU, una iteración dura entre 0,375 y 1 día laborable, y en un mismo día pueden cerrarse dos iteraciones. La fecha de inicio indica el día en que empieza la iteración y la fecha de fin el día en que se integra su PR en `develop`.

### Elaboración: bloque P0 de arquitectura (It. 1 – 5)

| It. | CU | Caso de uso | Actor principal | Clase | Horas | Inicio | Fin | Responsable del CU |
|---|---|---|---|---|---|---|---|---|
| 1 | CU33 | Gestionar roles y permisos (RBAC) | Administrador | A | 48 | 03/11 | 03/11 | Ángel |
| 2 | CU32 | Configurar parámetros del sistema (catálogo de pruebas, protocolos, horarios, políticas) | Administrador | A | 48 | 04/11 | 04/11 | Diego |
| 3 | CU35 | Auditoría de accesos a datos clínicos (registro inmutable) | Administrador | A | 48 | 05/11 | 05/11 | Pablo S. |
| 4 | CU23 | Dar de alta y modificar datos de pacientes | Administrativo | M | 30 | 06/11 | 06/11 | Diego |
| 5 | CU25 | Creación y reprogramación de citas | Administrativo | A | 48 | 06/11 | 09/11 | Pablo M. |

### Construcción: bloque P0, ciclo clínico (It. 6 – 13)

| It. | CU | Caso de uso | Actor principal | Clase | Horas | Inicio | Fin | Responsable del CU |
|---|---|---|---|---|---|---|---|---|
| 6 | CU27 | Gestión de la agenda diaria de los médicos | Administrativo | M | 30 | 09/11 | 10/11 | Pablo M. |
| 7 | CU11 | Solicitud de pruebas diagnósticas con prioridad | Médico | A | 48 | 10/11 | 11/11 | Óscar |
| 8 | CU14 | Gestión de solicitudes de pruebas | Médico | M | 30 | 11/11 | 11/11 | Óscar |
| 9 | CU15 | Consulta del estado de las solicitudes | Médico | B | 18 | 11/11 | 12/11 | Ángel |
| 10 | CU16 | Gestión de agendas de realización | Médico | M | 30 | 12/11 | 12/11 | Pablo S. |
| 11 | CU17 | Consulta de agendas de realización | Médico | B | 18 | 12/11 | 13/11 | Carla |
| 12 | CU20 | Registro de realización de la prueba | Médico | M | 30 | 13/11 | 13/11 | Carla |
| 13 | CU18 | Creación de informes de las pruebas | Médico | M | 30 | 13/11 | 16/11 | Carla |

### Construcción: bloque P1, portal del paciente, gestión avanzada e integración (It. 14 – 33)

| It. | CU | Caso de uso | Actor principal | Clase | Horas | Inicio | Fin | Responsable del CU |
|---|---|---|---|---|---|---|---|---|
| 14 | CU01 | Consulta de citas programadas | Paciente | B | 18 | 16/11 | 16/11 | Diego |
| 15 | CU02 | Confirmación de citas programadas | Paciente | B | 18 | 16/11 | 17/11 | Diego |
| 16 | CU03 | Solicitud de cambio de citas | Paciente | M | 30 | 17/11 | 17/11 | Diego |
| 17 | CU04 | Solicitud de cancelación de citas | Paciente | M | 30 | 17/11 | 18/11 | Pablo S. |
| 18 | CU05 | Notificaciones y recordatorios de citas y preparación | Paciente | M | 30 | 18/11 | 19/11 | Ángel |
| 19 | CU06 | Notificación de disponibilidad de informes | Paciente | M | 30 | 19/11 | 19/11 | Carla |
| 20 | CU07 | Consulta del historial de pruebas | Paciente | B | 18 | 19/11 | 20/11 | Pablo S. |
| 21 | CU10 | Información sobre pruebas de seguimiento y revisiones | Paciente | B | 18 | 20/11 | 20/11 | Óscar |
| 22 | CU12 | Prescripción de pruebas de seguimiento | Médico | M | 30 | 20/11 | 23/11 | Óscar |
| 23 | CU13 | Generación automática de citas de seguimiento | Sistema (temporizador) | A | 48 | 23/11 | 24/11 | Óscar |
| 24 | CU19 | Consulta de informes e imágenes (visor DICOM) | Médico | A | 48 | 24/11 | 25/11 | Carla |
| 25 | CU21 | Registro de incidencias de la prueba | Médico | M | 30 | 25/11 | 25/11 | Carla |
| 26 | CU24 | Baja de un paciente | Administrativo | M | 30 | 25/11 | 26/11 | Diego |
| 27 | CU26 | Cancelación de una cita | Administrativo | M | 30 | 26/11 | 26/11 | Pablo S. |
| 28 | CU28 | Gestionar la lista de espera | Administrativo | M | 30 | 27/11 | 27/11 | Pablo M. |
| 29 | CU29 | Gestionar las prioridades de las citas | Administrativo | M | 30 | 27/11 | 30/11 | Pablo M. |
| 30 | CU30 | Gestionar huecos en la agenda | Administrativo | M | 30 | 30/11 | 30/11 | Pablo M. |
| 31 | CU31 | Informes operativos de ocupación, esperas y cancelaciones | Administrativo | M | 30 | 30/11 | 01/12 | Pablo S. |
| 32 | CU34 | Auditoría de actividades del sistema | Administrador | M | 30 | 01/12 | 02/12 | Ángel |
| 33 | CU36 | Integración con sistemas hospitalarios (SSO, HCE, admisión, RIS/PACS con HL7/FHIR/DICOM) | Administrador | A | 48 | 02/12 | 03/12 | Ángel |

### Construcción: bloque P2, analítica, *feedback* y reportes (It. 34 – 38)

| It. | CU | Caso de uso | Actor principal | Clase | Horas | Inicio | Fin | Responsable del CU |
|---|---|---|---|---|---|---|---|---|
| 34 | CU08 | Comunicar incidencias (paciente) | Paciente | M | 30 | 03/12 | 03/12 | Diego |
| 35 | CU09 | Responder encuestas de satisfacción | Paciente | B | 18 | 03/12 | 04/12 | Diego |
| 36 | CU22 | Estadísticas de solicitudes del médico | Médico | M | 30 | 04/12 | 04/12 | Pablo S. |
| 37 | CU37 | Estadísticas globales del servicio | Administrador | M | 30 | 04/12 | 07/12 | Pablo S. |
| 38 | CU38 | Reportes de uso del sistema | Administrador | M | 30 | 07/12 | 07/12 | Pablo S. |

El responsable de cada CU es quien redactó su issue según el reparto por bloques del Acta 01. En el tablero todavía no hay *assignees*, así que hay que asignarlos. CU30 no aparecía en ese reparto y se asigna a Pablo Menchén por pertenecer al bloque de Admisión. Esta asignación debe confirmarse en acta. El responsable dirige el CU, pero no puede aprobar su propio PR.

## 6. Plan de releases e hitos de entrega

| Release | Tras | Fecha | Versión del producto | Contenido | Hito |
|---|---|---|---|---|---|
| **Release 1**: MVP operativo | It. 13 | 16/11/2026 | **v0.1.0** | Seguridad y administración (CU32, CU33, CU35), pacientes y citas (CU23, CU25, CU27) y ciclo clínico del médico (CU11, CU14, CU15, CU16, CU17, CU20, CU18) | Operación básica completa en el hospital |
| **Release 2**: portal del paciente, gestión avanzada e integración | It. 33 | 03/12/2026 | **v0.2.0** | Paciente (CU01–CU07, CU10), seguimiento (CU12, CU13), informes e imágenes (CU19), incidencias de la prueba (CU21), gestión administrativa avanzada (CU24, CU26, CU28–CU31) auditoría de actividades (CU34) e integración con los sistemas hospitalarios (CU36) | Interacción directa del ciudadano con el SESCAM |
| **Release 3**: versión funcional completa | It. 38 | 07/12/2026 | **v0.3.0** | *Feedback* del paciente (CU08, CU09) y cuadro de mando analítico (CU22, CU37, CU38) | Capacidad operacional inicial (fin de la Construcción) |
| **Entrega final** | It. N | 15/12/2026 | **v1.0.0** | Sistema integrado, probado, empaquetado, desplegado y documentado | Entrega del producto |

> **Plan v3 (30/11/2026):** las iteraciones pendientes se han replanificado (D-31). Las fechas de esta página son las del **plan original y no se modifican**; las nuevas están en el [apartado 10. Plan v3](#10-plan-v3-replanificación-del-30112026).

El fin de la Elaboración (It. 5, 09/11) es un hito interno y no genera release. Cada release se cierra con una rama `release/x.y.z` que se fusiona en `main` con su etiqueta.

## 7. Presupuesto

**Coste de recursos humanos (30 €/h):**

| Concepto | Horas | Coste |
|---|---|---|
| Iteración 0: Inicio (coste fijado por el enunciado) | — | 1.000 € |
| Iteraciones 1 – 38: Elaboración y Construcción (8 CU A × 48 h + 23 CU M × 30 h + 7 CU B × 18 h) | 1.200 h | 36.000 € |
| Iteración N: Transición (coste fijado por el enunciado) | — | 2.000 € |
| **Subtotal de recursos humanos** | | **39.000 €** |

**Coste de licencias y otros costes:**

| Concepto | Coste |
|---|---|
| GitHub Copilot (licencia de estudiante UCLM, 6 personas) | 0 € |
| Claude, 1 suscripción compartida, noviembre y diciembre (2 meses × 20 €) | 40 € |
| Visual Paradigm (licencia académica) y GitHub con licencia de estudiante (repositorio privado, wiki, Projects y Actions) | 0 € |
| Equipos de los propios estudiantes y consumo eléctrico | No se imputan (recursos propios) |
| Consumo estimado de tokens (≈ 13,5 M, ver apartado 4) | 0 € (incluido en las suscripciones mientras no se superen sus cupos) |
| **Subtotal de licencias** | **40 €** |

**Resumen:**

| | Importe |
|---|---|
| Presupuesto base (recursos humanos y licencias) | **39.040 €** |
| Reserva de contingencia (144 h × 30 €/h), solo se gasta si hay desviaciones | 4.320 € |
| **Presupuesto máximo con contingencia** | **43.360 €** |

En un proyecto real habría otros costes que aquí no se incluyen: la infraestructura de preproducción y producción (servidores, base de datos y copias de seguridad), la conectividad con la red del SESCAM, el certificado TLS, el cumplimiento del Esquema Nacional de Seguridad y la amortización de los equipos. Lo dejamos indicado como riesgo de presupuesto.

**Comparación con un desarrollo sin agentes de IA:**

| | Con IA | Sin IA |
|---|---|---|
| Esfuerzo de los 38 CU | 1.200 h | 1.884 h |
| Duración de los 38 CU | 25 días laborables | 39,25 días laborables |
| Fin de la Construcción | 07/12/2026 | ≈ 30/12/2026 |
| Fecha de entrega | 15/12/2026 (con 3 días de reserva) | ≈ 4/01/2027: **no cumple el plazo** |
| Coste de recursos humanos | 39.000 € | 59.520 € |
| Licencias de IA | 40 € | 0 € |
| **Total** | **39.040 €** | **59.520 €** |

El uso de agentes ahorra unas 684 horas (20.520 €) con 40 € en licencias y es lo que permite cumplir la fecha del 15 de diciembre. El ahorro se concentra en la implementación y las pruebas.

## 8. Seguimiento y control de la planificación

- **Reuniones semanales** los martes, con acta en la wiki. Cada decisión o compromiso del acta se convierte en un issue con responsable y fecha.
- **Trazabilidad:** acta → issue del CU (plantilla "Caso de uso") → *sub-issues* de cliente y servidor → rama `feature/CUxx-…` → *pull request* → versión del módulo.
- **Tablero** del proyecto en GitHub ("ISO2-C105 · Radiodiagnóstico SESCAM"), con columnas Backlog, Ready, In progress, In review y Done, y vistas Backlog, Priority board, Team items, Roadmap y My items. En cada issue se rellenan *Priority*, *Size* (clase B = S, M = M, A = L), *Estimate* (horas estimadas), *Start date* y *Target date* (fechas de este plan) y el *assignee*, para que la vista Roadmap refleje este calendario. El avance se compara con el plan usando Insights.
- **Horas:** cada issue recoge la estimación en horas (con y sin agente, como pide el enunciado) y las horas reales, para medir la desviación. Las horas reales de cada CU se apuntan en la tabla compartida del equipo **[Horas reales por caso de uso](https://docs.google.com/spreadsheets/d/1BZ7wUw8qlvN3Po8fxCYtzeA8Z1SMwfoJJaBoKM27cew/edit?usp=sharing)** (hoja de cálculo de Google, solo lectura con el enlace), que calcula la desviación frente a la estimación con IA y el resumen por persona. Cuando esté completa, su resumen se copiará a esta página.
- **Desviaciones:** primero se consume la reserva de contingencia. Si no basta, se replanifica en la reunión semanal (por ejemplo, reduciendo el alcance de los CU de P2) y se explican las causas en el acta y en `DECISIONS.md`.

---

## 9. Plan de versiones (Semantic Versioning)

Usamos `MAJOR.MINOR.PATCH` a dos niveles.

**Producto** (versión del pom padre `radiodiagnostico`):

- Mientras está en desarrollo lleva el sufijo `-SNAPSHOT`.
- Cada release quita el sufijo y se etiqueta en `main`: R1 `v0.1.0`, R2 `v0.2.0`, R3 `v0.3.0`.
- La entrega final de la Transición es la `v1.0.0`, la primera con la API pública estable.

**Módulos** (`servidor`, `cliente-web` y `cliente-movil`), cada uno con su propia versión en su `pom.xml`:

- **MINOR:** sube al integrar en `develop` un CU que añade funcionalidad al módulo, sin romper la compatibilidad.
- **PATCH:** sube con correcciones (`bugfix` o `hotfix`) y refactorizaciones sin cambio funcional.
- **MAJOR:** queda en 0 durante el desarrollo, porque la API todavía puede cambiar. Pasa a 1.0.0 en la entrega final.

Todos los CU afectan al `servidor` y al `cliente-web`. Solo los CU del paciente (CU01–CU10) afectan también al `cliente-movil`.

| Hito | `servidor` | `cliente-web` | `cliente-movil` | Producto |
|---|---|---|---|---|
| Inicio (It. 0) | 0.0.0 | 0.0.0 | 0.0.0 | 0.1.0-SNAPSHOT |
| Fin de la Elaboración (It. 5) | 0.5.0 | 0.5.0 | 0.0.0 | 0.1.0-SNAPSHOT |
| Release 1 (It. 13) | 0.13.0 | 0.13.0 | 0.0.0 | **v0.1.0** |
| Release 2 (It. 33) | 0.33.0 | 0.33.0 | 0.8.0 | **v0.2.0** |
| Release 3 (It. 38) | 0.38.0 | 0.38.0 | 0.10.0 | **v0.3.0** |
| Entrega (It. N) | 1.0.0 | 1.0.0 | 1.0.0 | **v1.0.0** |

La versión del módulo tras cada CU es 0.*k*.0, donde *k* es el número de CU integrados en ese módulo. El título del issue de cada CU indica la versión esperada ("CU25 – Creación y reprogramación de citas (servidor v0.5.0)"), de modo que la planificación, el issue, la rama y el `pom.xml` cuentan la misma historia.

### Numeración real de los módulos (actualización del 30/11/2026)

Los módulos empezaron en `1.0.0` en lugar de `0.0.0`, así que la numeración real es **1.*k*.0** en vez de 0.*k*.0: cada CU que añade funcionalidad sigue subiendo un MINOR y cada corrección un PATCH. La tabla original se mantiene arriba como plan inicial; esta es la que se sigue a partir de ahora:

| Hito | `servidor` | `cliente-web` | `cliente-movil` | Producto |
|---|---|---|---|---|
| Inicio (It. 0) | 1.0.0 | 1.0.0 | 1.0.0 | 0.1.0-SNAPSHOT |
| Fin de la Elaboración (It. 5) | 1.5.0 | 1.5.0 | 1.0.0 | 0.1.0-SNAPSHOT |
| Release 1 (It. 13) | 1.13.0 | 1.13.0 | 1.0.0 | **v0.1.0** |
| Release 2 (It. 33) | 1.33.0 | 1.33.0 | 1.8.0 | **v0.2.0** |
| Release 3 (It. 38) | 1.38.0 | 1.38.0 | 1.10.0 | **v0.3.0** |
| Entrega (It. N) | 2.0.0 | 2.0.0 | 2.0.0 | **v1.0.0** |

- La versión del **producto** (pom padre) sigue el plan original: `v0.1.0`, `v0.2.0`, `v0.3.0` y `v1.0.0`. Las etiquetas de `main` llevan siempre la versión del producto, nunca la de un módulo.
- **No se saltan versiones:** cada CU usa la siguiente versión libre de `develop` y la reserva al empezar, para que dos ramas abiertas no suban a la misma.
- En la entrega final, los módulos pasan a `2.0.0` (cambio de MAJOR: primera API pública estable).
- El seguimiento real de cada iteración (versión con la que se integró cada CU, fechas y desviaciones) está en [Iteraciones (PUD)](Iteraciones-(PUD)).

> **Pendiente de confirmar en reunión:** las versiones de los hitos futuros de esta tabla y el paso a `2.0.0` en la entrega.
>
> **Nota (11/12/2026, D-52):** la columna `cliente-movil` de las dos tablas ya no se aplica, porque el módulo se retiró. Las tablas se dejan como estaban; ver el [apartado 11](#11-cambio-de-alcance-cliente-móvil-10122026-d-52).

---

## 10. Plan v3 (replanificación del 30/11/2026)

> **Versión 3 del plan.** Todo lo anterior es la **planificación original**, que se mantiene visible y sin cambios. Esta versión solo cambia las fechas de las iteraciones pendientes y de las releases 2 y 3. Decisión: **D-31** de [`DECISIONS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md). Motivos de los retrasos: [Acta nº 06](Acta-de-reuniones#acta-de-reunión-nº-06--seguimiento-de-la-release-1-y-registro-de-desviaciones). Seguimiento real: [Iteraciones (PUD)](Iteraciones-(PUD)).

**Por qué.** Las iteraciones 1 a 13 terminaron entre 5 y 19 días tarde, así que las fechas originales de las iteraciones 14 a 38 ya no eran viables. El trabajo pendiente se reparte entre los seis miembros y se hace en paralelo, en lugar de una iteración tras otra.

### Releases: plan original y Plan v3

| Release | Versión | Plan original | Plan v3 | Cambio |
|---|---|---|---|---|
| Release 1 | `v0.1.0` | 16/11/2026 (13 CU) | Cerrada el 27/11/2026 con sus 13 CU y rehecha el 30/11/2026 (D-30) | Entregada tarde, con el mismo contenido |
| Release 2 | `v0.2.0` | 03/12/2026 | **viernes 11/12/2026** · cerrada el **08/12/2026** con 13 CU ([Release v0.2.0](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v0.2.0), PR #228) | **Alcance previsto** (plan original y Plan v3, que solo cambia la fecha): los 20 CU de las iteraciones 14 a 33, hasta el CU36 (el CU34 ya estaba en la R2, iteración 32). **Alcance publicado** en la `v0.2.0`: 13 CU; el último que entró fue el CU19. Quedaron fuera CU02, CU03, CU06, CU10, CU30, CU31 y CU36 ([Iteraciones (PUD)](Iteraciones-(PUD))) |
| Release 3 | `v0.3.0` | 07/12/2026 | **lunes 14/12/2026** | Los mismos 5 CU: CU08, CU09, CU22, CU37 y CU38 |
| Entrega final | `v1.0.0` | 15/12/2026 | 15/12/2026 | Sin cambios |

### Fecha de fin de cada CU pendiente

| Responsable | CU y fecha de fin |
|---|---|
| Ángel | CU05 lun 30/11 · CU34 mié 02/12 · CU36 mié 09/12 |
| Diego | CU01 mar 01/12 · CU02 jue 03/12 · CU03 mié 09/12 · CU24 vie 11/12 |
| Pablo Santillana | CU26 lun 30/11 · CU04 mié 02/12 · CU07 vie 04/12 · CU31 mié 09/12 |
| Pablo Menchén | CU28 lun 30/11 · CU29 jue 03/12 · CU30 mié 09/12 |
| Óscar | CU12 lun 30/11 · CU13 vie 04/12 · CU10 mié 09/12 |
| Carla | CU21 lun 30/11 · CU19 vie 04/12 · CU06 jue 10/12 |

> **Aviso (10/12/2026): el CU03 se ha entregado un día tarde sobre el Plan v3.** Su fin era el miércoles 09/12. El PR #235 se abrió ese día, pero entró en conflicto con el CU30 (#234 y #236), que se integró antes en `develop`, y los conflictos se resolvieron el jueves 10/12: se actualizó la rama con `develop`, la D-48 del CU03 quedó detrás de la D-47 del CU30 y la versión pasó a la `1.32.0`. Se integró el mismo 10/12 (PR #235); el fin real está en [Iteraciones (PUD)](Iteraciones-(PUD)).

A 30/11/2026 ya están integrados en `develop` el CU12 (28/11), el CU28 y el CU26 (30/11).

**Cómo se sigue:** al integrar cada CU se apunta su fin real, su versión y su release en [Iteraciones (PUD)](Iteraciones-(PUD)). Si una fecha del Plan v3 deja de ser viable, se decide en reunión, se registra en `DECISIONS.md` y se publica una nueva versión del plan, sin borrar las anteriores.

---

## 11. Cambio de alcance: cliente móvil (10/12/2026, D-52)

> Este apartado se añade el 11/12/2026 **sin cambiar nada de lo anterior**, como pidió la profesora. Decisión: **D-52** de [`DECISIONS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md), aprobada por la profesora el 10/12/2026 y recogida en el acta nº 07.

**Qué decía el plan.** La arquitectura tenía un servidor y dos clientes, `cliente-web` y `cliente-movil` (apartado 1). La Elaboración preparaba los dos módulos (apartado 5). Los CU del paciente (CU01–CU10) se hacían también en el móvil, y el `cliente-movil` tenía sus versiones por hito: 1.8.0 en la R2, 1.10.0 en la R3 y 2.0.0 en la entrega (apartado 9).

**Qué se ha decidido.**

- No se desarrolla un cliente móvil nativo. Los CU del paciente se usan desde el móvil y la tableta con el **cliente web adaptable**, que es lo que promete el Trabajo de Teoría 1 (ET.01, RNF-03).
- El módulo `cliente-movil`, que solo tenía la estructura inicial y un test de arranque, se retira del repositorio en un PR propio para que quede en el historial.
- La arquitectura sigue admitiendo otros clientes: un cliente nuevo sería otro submódulo de `cliente` que use los mismos contratos `I*Service`. No hay API REST ni app nativa; quedan como evolución futura.

**Cómo se ha hecho.**

| Fecha | Cambio | PR |
|---|---|---|
| 11/12/2026 | Se retira `cliente-movil` y el cliente web pasa a ser adaptable (etiqueta `viewport`, tablas que se desplazan dentro de su caja, botones y campos de 44 px y casillas de 24 px en el móvil). `cliente-web` 1.33.1 (PATCH) | [#241](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/241) |
| 11/12/2026 | Corrección de textos de la D-52 y nueva medición con el CU36 integrado. `cliente-web` 1.34.1 (PATCH) | [#242](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/242) |

**Efecto en el plan.**

- No cambia el número de CU ni sus fechas: los CU del paciente ya se estaban haciendo en el cliente web (D-17 y D-41).
- Las versiones del `cliente-movil` del apartado 9 dejan de usarse; el `servidor` y el `cliente-web` siguen su numeración.
- La comprobación del RNF-03 (anchos de 360 a 1920 px) está en [Calidad (ISO 25010)](Calidad-(ISO-25010)).

---

## 12. Plan v4 (replanificación del 12/12/2026)

> **Versión 4 del plan.** Se añade el 12/12/2026 **sin cambiar nada de lo anterior**: el plan original, el [Plan v3](#10-plan-v3-replanificación-del-30112026) y el [cambio de alcance del cliente móvil](#11-cambio-de-alcance-cliente-móvil-10122026-d-52) siguen como estaban. Decisión: **D-54** de [`DECISIONS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md), recogida en el [Acta nº 07](Acta-de-reuniones#acta-de-reunión-nº-07--seguimiento-de-la-release-2-cambio-de-alcance-y-plan-v4) (D01 y D02). Seguimiento real: [Iteraciones (PUD)](Iteraciones-(PUD)).

**Por qué.**

- En una revisión en clase, la profesora indicó que deberíamos haber hecho más releases. No se puede rehacer lo ya publicado, así que se añade una release más antes de la entrega.
- La `v0.2.0` se publicó el 08/12/2026 sin siete CU de la Release 2 (CU02, CU03, CU06, CU10, CU30, CU31 y CU36). Ya están integrados en `develop`, pero no estaban en ninguna release.
- El Plan v3 no repartía los CU de la Release 3, y el responsable de varios de ellos no coincidía con el de sus issues.

### Releases: Plan v3 y Plan v4

| Release | Versión | Plan v3 | Plan v4 | Qué lleva |
|---|---|---|---|---|
| Release 3 | `v0.3.0` | lunes 14/12/2026 (CU08, CU09, CU22, CU37 y CU38) | **sábado 12/12/2026** · publicada ese día ([Release v0.3.0](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v0.3.0), PR #247; vuelta a `develop` en el PR #248) | Los siete CU que no entraron en la `v0.2.0`, el CU22 (#240), el CU08 (#243 y #244), el cliente web adaptable (D-52, #241 y #242) y los diagramas de análisis y diseño del CU36 (#246). La rama `release/0.3.0` la crea Óscar |
| Entrega final | `v1.0.0` | 15/12/2026 | **domingo 13/12/2026 o, como muy tarde, lunes 14/12/2026** · publicada el **14/12/2026** ([Release v1.0.0](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v1.0.0), PR #255; vuelta a `develop` en el PR #256) | El CU09 (#252), el CU37 (#251) y el CU38 (#249), con la iteración N (integración, pruebas y documentación). Se entrega el 15/12/2026 |

**Versiones.** La `v0.3.0` sale con el `servidor` y el `cliente-web` en `1.36.0`. Las notas de la release en GitHub listan los CU que lleva y la versión de cada módulo. Después, como pide la D-30, la release vuelve a `develop` y el producto (pom padre) pasa a `1.0.0-SNAPSHOT`, porque la siguiente release es la de la entrega. **La `v1.0.0`** sale con el `servidor` y el `cliente-web` en `1.39.0`; al volver a `develop` el producto pasa a `1.1.0-SNAPSHOT`, porque la `1.0.0` ya está publicada.

### Responsables y fecha de fin de los CU de la Release 3 del plan original

Cada CU lo hace la persona asignada en su issue (acta nº 07, D01).

| CU | Plan original | Responsable real | Fin (Plan v4) | Estado a 14/12/2026 |
|---|---|---|---|---|
| CU08 - Comunicar incidencias | Diego | Carla | — | ✅ Integrado el 12/12 (#243 y #244, `1.36.0`) |
| CU22 - Estadísticas de solicitudes del médico | Pablo Santillana | Óscar | — | ✅ Integrado el 12/12 (#240, `1.35.0`) |
| CU09 - Encuestas de satisfacción | Diego (issue asignada a Ángel) | Diego | domingo 13/12 | ✅ Integrado el 14/12 a las 02:49 (#252, `1.39.0`, D-57) |
| CU37 - Estadísticas globales del servicio | Pablo Santillana | Pablo Menchén | domingo 13/12 | ✅ Integrado el 13/12 (#251, `1.38.0`) |
| CU38 - Reportes de uso del sistema | Pablo Santillana | Pablo Santillana | domingo 13/12 | ✅ Integrado el 13/12 (#249, `1.37.0`) |

### Lo que queda por corregir antes de la entrega

Lista revisada el 12/12/2026 contra el repositorio, las issues y la wiki. Antes de publicar el plan ya se corrigieron la fila del CU22 en [Iteraciones (PUD)](Iteraciones-(PUD)) (Óscar) y el acta nº 07, con la PR #244 y las decisiones D-28 y D-29 del periodo (Pablo Santillana). Además, Óscar hizo el 12/12 los diagramas de análisis y diseño del CU36 (PR #246), que era el único CU integrado que figuraba como «se diagramará cuando esté implementado». Al corregir cada punto se marca aquí con la fecha.

| # | Qué falta | Dónde | Responsable | Para |
|---|---|---|---|---|
| 1 | ✅ **Hecho el 13/12/2026** (Pablo Menchén lo pasó a la tabla de motivos de la Release 2). Pasar el motivo del retraso del CU30 a la tabla de motivos de la Release 2 (ahora está en la fila de la iteración) | [Iteraciones (PUD)](Iteraciones-(PUD)) | Pablo Menchén | `v0.3.0` |
| 2 | ✅ **Hecho el 14/12/2026** (Ángel lo confirmó en el acta nº 06). Confirmar el motivo del retraso del CU33 y del CU15 (siguen «pendiente de confirmar») | [Acta nº 06](Acta-de-reuniones#acta-de-reunión-nº-06--seguimiento-de-la-release-1-y-registro-de-desviaciones) | Ángel | 13/12 |
| 3 | ⚠️ **Casi hecho (14/12/2026):** las issues del CU05 y del CU34 ya están cerradas; falta la versión y las casillas RADIT de la #60 (Diego, acta nº 08). Cerrar las issues ya integradas del CU05 (#62, #85 y #86) y del CU34 (#144 y #145), y la #60 del CU03, que además sigue con «vX.Y.Z» en el título. *La #60 se cerró el 13/12 con una nota (Diego).* | Issues | Ángel y Diego | 13/12 |
| 4 | ✅ **Hecho el 13/12/2026.** Pasar las issues del CU09 (#43, #93 y #94) a Diego | Issues | Diego | 13/12 |
| 5 | ✅ **Hecho el 14/12/2026** (#43 `v1.39.0`, #20 `v1.38.0` y #56 `v1.37.0`). Poner la versión en el título de las issues del CU09, el CU37 y el CU38 al terminarlos | Issues | Responsable de cada CU | `v1.0.0` |
| 6 | ✅ **Hecho el 14/12/2026** (los 38 CU tienen su tabla). Tablas de casos de prueba del CU09, el CU37 y el CU38 | [Casos de prueba](Casos-de-prueba) | Responsable de cada CU | `v1.0.0` |
| 7 | ✅ **Hecho el 14/12/2026.** Diagramas de análisis y diseño de los 38 CU: el PR #250, con los 28 que no estaban en el #239 ni en el #246 (incluidos el CU09 y el CU37), se fusionó el 14/12 | [Diagramas de análisis y diseño](Diagramas-de-análisis-y-diseño) | Equipo | `v1.0.0` |
| 8 | ✅ **Hecho el 14/12/2026.** Volver a medir el RNF-03 con las pantallas de los CU integrados después del CU36 (CU22, CU08, CU09, CU37 y CU38): 39 páginas, ninguna se sale del ancho ni tiene controles pequeños | [Calidad (ISO 25010)](Calidad-(ISO-25010)) | Carla | `v1.0.0` |
| 9 | ✅ **Hecho el 14/12/2026** (las seis autoevaluaciones están publicadas). Autoevaluación de los seis miembros (todas siguen «pendiente») | [Autoevaluación y experiencia](Autoevaluación-y-experiencia) | Todos | 14/12 |
| 10 | ✅ **Hecho el 14/12/2026** (38 de 38 CU con su tiempo real). Horas de cada CU en el Excel | Excel de horas | Todos | 14/12 |

**Cómo se sigue:** igual que en el Plan v3. Al integrar cada CU se apunta su fin real, su versión y su release en [Iteraciones (PUD)](Iteraciones-(PUD)). Si una fecha del Plan v4 deja de ser viable, se decide en reunión, se registra en `DECISIONS.md` y se publica una nueva versión del plan, sin borrar las anteriores.
