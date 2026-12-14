# Acta de reunión nº 01 — Reunión de arranque y configuración de Git

**Fecha:** 06/10/2026 · **Hora:** 16:00-17:15 · **Lugar/medio:** ALU(Escuela Superior de Informatica)
**Asistentes:** Diego Pérez (coordinador), Oscar, Carla, Pablo Menchén, Pablo Santillana, Ángel.
**Redacta el acta:** Pablo Santillana

## Orden del día

1. Presentación del equipo y asignación de roles para el proyecto de ISO II.
2. Configuración del entorno de estudiante (licencias UCLM y GitHub Education).
3. Metodología de trabajo colaborativo con Git y GitHub (Git Flow, ramas y Pull Requests).
4. Reparto de tareas para la semana (asignación de bloques temáticos y desglose definitivo de los Requisitos Funcionales).

## Desarrollo y decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| D01 | **Roles base:** Diego actúa como coordinador del repositorio y Pablo Santillana redacta las actas iniciales. | Organización interna del grupo para la asignatura. |
| D02 | **Herramientas (Versión Estudiante):** Usaremos VS Code + GitHub Copilot, aprovechando el *GitHub Student Developer Pack* con nuestros correos de la UCLM (@alu.uclm.es). | Aprovechar las licencias académicas gratuitas recomendadas en el enunciado. |
| D03 | **Estrategia Git Flow Académica:** Para aprender a trabajar en equipo sin romper el código de los demás, nadie programará en `main` o `develop`. Cada miembro creará su propia rama `feature/nombre-tarea` para trabajar aislado. | Aplicar la teoría de control de versiones de la asignatura. |
| D04 | **Pull Requests y Revisiones:** Todos los miembros harán Pull Requests hacia `develop`. Para practicar, será obligatorio añadir al menos a un compañero como revisor antes de fusionar el código. | Fomentar la revisión de código cruzada y ayudarnos si alguien se atasca con un comando de Git. |
| D05 | **Desglose de Requisitos y Casos de Uso:** Se ha refinado la lista del enunciado hasta obtener un catálogo definitivo de **38 Requisitos Funcionales (RF)**. Cada miembro creará los Issues correspondientes a los RF de su bloque temático. | Aumentar el nivel de detalle y facilitar el desarrollo en iteraciones futuras]. |

## Tareas asignadas (Semana del 6 de octubre)

| Tarea (Bloque Temático y RFs Asignados) | Responsable | Fecha límite | Issue |
| :--- | :--- | :--- | :--- |
| Añadir a los miembros/profesor como colaboradores y configurar Kanban | Diego | 13/10/2026 | #[Número] |
| **Bloque Paciente** (Citas y seguimiento): Redactar Issues del **RF01 al RF10** | Diego | 13/10/2026 | #[Número] |
| **Bloque Médico** (Prescripción y agendas): Redactar Issues del **RF11 al RF17** | Oscar | 13/10/2026 | #[Número] |
| **Bloque Realización** (Informes e imagen): Redactar Issues del **RF18 al RF21** | Carla| 13/10/2026 | #[Número] |
| **Bloque Admisión** (Gestión de pacientes y citas): Redactar Issues del **RF23 al RF29** | Pablo Menchén | 13/10/2026 | #[Número] |
| **Bloque Estadísticas y Auditoría:** Redactar Issues **RF22, RF31, RF34, RF35, RF37 y RF38** | Pablo Santillana | 13/10/2026 | #[Número] |
| **Bloque Administración:** Redactar Issues de configuración e integración **RF32, RF33 y RF36** | Ángel | 13/10/2026 | #[Número] |
| Redactar y publicar el Acta 01 en la Wiki | Pablo Santillana | 13/10/2026 | #[Número] |

## Dudas para el profesor
Creacion de ramas y estructuracion del sistema

# Acta de reunión nº 02 — Priorización de Casos de Uso y Diagrama Global

**Fecha:** 13/10/2026 · **Hora:** 16:00-17:00 · **Lugar/medio:** ALU(Escuela Superior de Informatica)
**Asistentes:** Diego Pérez (coordinador), Oscar, Carla, Pablo Menchén, Pablo Santillana, Ángel.
**Redacta el acta:** Pablo Santillana

## Orden del día

1. Revisión de los 38 Casos de Uso (CU) subidos al tablero Kanban por todos los miembros.
2. **Priorización de todos los Casos de Uso (CU)** del sistema.
3. Integración de los modelos individuales en un único diagrama global (Visual Paradigm).
4. Organización de tareas para la próxima iteración (estimaciones de tiempo).

## Desarrollo y decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| D01 | **Revisión del Kanban:** Se confirma que todos los miembros han creado los Issues de sus respectivos bloques temáticos con la plantilla correcta. | Mantener la trazabilidad del proyecto al día. |
| **D02** | **Priorización de CUs:** Se ha evaluado y asignado un nivel de prioridad a todos los Casos de Uso mediante etiquetas (*labels*) en GitHub (Ej: `priority: high`, `priority: low`). | **Paso obligatorio para poder planificar qué CUs entrarán en la Fase de Elaboración (arquitectura base) y cuáles se dejarán para Construcción.** |
| D03 | **Unificación del Diagrama:** Cada miembro dibujará su módulo y enviará su archivo `.vpp`. Diego (coordinador) se encargará de integrarlos todos en un único proyecto maestro de Visual Paradigm. | Consolidar la visión global del sistema y evitar conflictos al editar un mismo archivo simultáneamente. |

## Tareas asignadas (Semana del 13 de octubre)

| Tarea | Responsable | Fecha límite | Issue |
| :--- | :--- | :--- | :--- |
| Actualizar las etiquetas (*labels*) de prioridad en los Issues de GitHub | Todos (en sus respectivos CUs) | 20/10/2026 | #[Número] |
| Exportar y enviar los diagramas individuales (`.vpp`) de cada bloque | Todos | 16/10/2026 | #[Número] |
| Integrar los diagramas en un único proyecto global de Visual Paradigm | Diego | 20/10/2026 | #[Número] |
| Redactar y publicar el Acta 02 en la Wiki | Pablo Santillana | 20/10/2026 | #[Número] |
| Comenzar a estimar los tiempos de desarrollo para planificar las iteraciones | Todos | 20/10/2026 | #[Número] |

## Próxima reunión

**Fecha:** 20/10/2026
**Objetivo:** Aprobar el diagrama global de Visual Paradigm finalizado, debatir las estimaciones de tiempo propuestas por cada miembro y cerrar la planificación de la Iteración 1 (Fase de Elaboración).

# Acta de reunión nº 03 — Reestructuración Cliente-Servidor y Planificación

**Fecha:** 20/10/2026 · **Hora:** 16:00-17:00 · **Lugar/medio:** ALU(Escuela Superior de Informatica)
**Asistentes:** Diego Pérez (coordinador), Oscar, Carla, Pablo Menchén, Pablo Santillana, Ángel.
**Redacta el acta:** Pablo Santillana

## Orden del día

1. Revisión de las estimaciones de tiempo de los Casos de Uso.
2. **Urgente:** Reestructuración de los Casos de Uso (CU) y del diagrama global hacia una arquitectura Cliente-Servidor (C/S).
3. Aprobación final del diagrama general unificado.
4. Cierre de la planificación de la primera iteración (Fase de Elaboración).

## Desarrollo y decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| **D01** | **Cambio de Arquitectura (Cliente-Servidor):** Tras indicaciones de la profesora, se abandona el enfoque monolítico. Todos los Casos de Uso se reestructurarán separando explícitamente las responsabilidades del Cliente (Frontend/Vista) y del Servidor (Backend/Lógica y BD). | Cumplir con los requisitos reales de evaluación de la asignatura para el diseño del sistema. |
| **D02** | **Actualización de Issues en GitHub:** Cada miembro debe editar sus *Issues* actuales para reescribir los "Contratos e interfaces" y los "Criterios de aceptación" adaptándolos al modelo Cliente-Servidor (peticiones API, separación de cálculos, etc.). | Mantener la documentación y trazabilidad de los requisitos actualizada. |
| D03 | **Actualización del Diagrama Global:** El diagrama de Visual Paradigm se modificará para incluir dos grandes bloques (límites del sistema): "Aplicación Cliente" y "Servidor Central", conectándolos entre sí. | Reflejar visualmente la arquitectura C/S exigida. |
| D04 | **Estimaciones de Tiempo:** Se han debatido y fijado las horas estimadas para los Casos de Uso más críticos del sistema. | Necesario para poder repartir la carga de trabajo de forma realista. |
| D05 | **Planificación Iteración 1:** Se acuerda qué Casos de Uso (de prioridad alta) entrarán en la primera iteración de desarrollo (Fase de Elaboración) para establecer la línea base de la nueva arquitectura. | Seguir la metodología iterativa del Proceso Unificado (PUD). |

## Tareas asignadas (Semana del 20 de octubre)

| Tarea | Responsable | Fecha límite | Issue |
| :--- | :--- | :--- | :--- |
| Editar y adaptar los Casos de Uso propios a la arquitectura Cliente-Servidor en GitHub | Todos | 27/10/2026 | #[Número] |
| Actualizar el diagrama global en Visual Paradigm separando Frontend y Backend | Diego (Coordinador) / Todos | 27/10/2026 | #[Número] |
| Actualizar los Issues en GitHub (Kanban) con los tiempos estimados | Todos | 27/10/2026 | #[Número] |
| Redactar y publicar el Acta 03 en la Wiki | Pablo Santillana | 27/10/2026 | #[Número] |

## Próxima reunión

**Fecha:** 27/10/2026
**Objetivo:** Revisar que todos los Casos de Uso estén correctamente adaptados a Cliente-Servidor, validar el diagrama de Visual Paradigm final y hacer seguimiento del inicio de la Iteración 1.
# Acta de reunión nº 04 — Revisión de Requisitos, Replanificación y Reparto de Tareas

**Fecha:** 27/10/2026 · **Hora:** 16:00-18:00 · **Lugar/medio:** ALU (Escuela Superior de Informática) / Discord
**Asistentes:** Diego Pérez (coordinador), Oscar, Carla, Pablo Menchén, Pablo Santillana, Ángel.
**Redacta el acta:** Pablo Santillana

## Orden del día

1. Puesta en común y revisión definitiva de todos los requisitos funcionales y no funcionales del sistema.
2. Replanificación global del proyecto teniendo en cuenta el alcance real de los requisitos reestructurados.
3. Reparto definitivo de los casos de uso (CU) entre los miembros del equipo.
4. Asignación de tareas y directrices para comenzar la programación e implementación del trabajo.

## Desarrollo y decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| **D01** | **Consolidación de Requisitos:** Se han integrado y validado conjuntamente todos los requisitos funcionales y no funcionales del sistema en el repositorio. | Asegurar que todo el equipo trabaja sobre el mismo alcance y visión unificada del proyecto. |
| **D02** | **Replanificación y Ajuste de Fases:** Se ha adaptado la planificación temporal y el tablero Kanban para reflejar los cambios estructurales derivados de la arquitectura y el desglose final de requisitos. | Mantener una estimación realista del esfuerzo y alinear las iteraciones con el Proceso Unificado de Desarrollo (PUD). |
| **D03** | **Reparto Definitivo de Casos de Uso:** Se han distribuido formalmente los casos de uso finales entre los 6 integrantes del grupo para iniciar de forma individualizada la fase de desarrollo y codificación. | Asignar responsabilidades claras a cada miembro y dar inicio a la programación del proyecto. |

## Tareas asignadas (Semana del 27 de octubre)

| Tarea | Responsable | Fecha límite | Issue |
| :--- | :--- | :--- | :--- |
| Actualizar los *Issues* y tarjetas del Kanban con los casos de uso definitivos repartidos | Todos | 03/11/2026 | #[Número] |
| Unificar el diagrama global de casos de uso en Visual Paradigm (versión final) | Diego | 03/11/2026 | #[Número] |
| Iniciar la implementación y codificación de los casos de uso asignados en la rama de trabajo | Todos | 03/11/2026 | #[Número] |
| Redactar y publicar el Acta 04 en la Wiki | Pablo Santillana | 03/11/2026 | #[Número] |

## Próxima reunión

**Fecha:** 03/11/2026
**Objetivo:** Puesta en común de los primeros avances en la codificación, resolución de posibles conflictos o dudas técnicas con Git y revisión del estado de las tareas de la iteración.

# Acta de reunión nº 05 — Arranque de Programación y Relaciones entre Casos de Uso

**Fecha:** 17/11/2026 · **Hora:** 16:00 – 17:00 · **Lugar/medio:** ALU (Escuela Superior de Informática) / Discord
**Asistentes:** Diego Pérez (coordinador), Oscar, Carla, Pablo Menchén, Pablo Santillana, Ángel.
**Redacta el acta:** Pablo Santillana

## Orden del día

1. Arranque de la programación de los casos de uso asignados a cada miembro.
2. Identificación y revisión de las relaciones y dependencias entre casos de uso.
3. Puesta en común técnica del equipo para acordar cómo implementar los casos de uso relacionados.
4. Seguimiento de ramas, Pull Requests y tablero Kanban.

## Desarrollo y decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| **D01** | **Inicio de la programación por casos de uso:** Se da comienzo formal a la implementación del código correspondiente a los casos de uso asignados a cada integrante del equipo. | Avanzar en el desarrollo funcional del sistema sobre la base acordada. |
| **D02** | **Identificación de relaciones entre casos de uso:** Se han revisado los puntos de conexión y dependencias entre distintos casos de uso para evitar duplicidades o inconsistencias. | Asegurar la coherencia del flujo entre módulos y facilitar la integración posterior. |
| **D03** | **Acuerdo técnico conjunto:** Los miembros del equipo hemos puesto en común cómo abordar la implementación de los casos de uso relacionados, alineando criterios técnicos y de interfaz/comunicación. | Evitar bloqueos o criterios dispares al programar funcionalidades que interactúan entre sí. |

## Tareas asignadas (Semana del 17 de noviembre)

| Tarea | Responsable | Fecha límite | Issue |
| :--- | :--- | :--- | :--- |
| Avanzar en la programación de los casos de uso asignados en su rama correspondiente | Todos | 24/11/2026 | #[Número] |
| Coordinar y aplicar los acuerdos técnicos en los casos de uso con dependencias entre sí | Todos | 24/11/2026 | #[Número] |
| Abrir Pull Requests hacia `develop` con revisión cruzada al completar avances | Todos | 24/11/2026 | #[Número] |
| Redactar y publicar el acta en la Wiki | Pablo Santillana | 24/11/2026 | #[Número] |

## Próxima reunión

**Fecha:** 24/11/2026
**Objetivo:** Revisar el avance de la programación de los casos de uso, comprobar cómo se resuelven las relaciones entre ellos en el código y resolver dudas o conflictos técnicos.

---

# Acta de reunión nº 06 — Seguimiento de la Release 1 y registro de desviaciones

**Fecha de referencia:** 24/11/2026 (fecha de seguimiento prevista en el acta nº 05) · **Tipo:** registro de seguimiento, **sin reunión presencial**: ese día el equipo no se reunió, por lo que no hay hora, lugar ni asistentes.
**Redacta el acta:** Diego Pérez (coordinador), a partir de las fechas de la wiki y del historial del repositorio. Publicada el 30/11/2026.

> El apartado **Registro de desviaciones** se añadió el 30/11/2026, tras la revisión de la profesora, a partir de las fechas de la página [Iteraciones (PUD)](Iteraciones-(PUD)) y de la historia de `develop` y de `DECISIONS.md`. Es una **propuesta**: cada motivo lo tiene que confirmar el responsable de su CU, y los que aún no lo están se marcan como *pendiente de confirmar por su responsable*.

## Orden del día

1. Revisar el avance de la programación de los casos de uso y las relaciones entre ellos (objetivo fijado en el acta nº 05).
2. Estado de los Pull Requests hacia `develop`.
3. Registro de las desviaciones de las iteraciones 1 a 13 respecto a la planificación original.

## Desarrollo y decisiones

**Estado a 24/11/2026.** Desde el acta nº 05 se han integrado en `develop`: CU17 (#181, 18/11), CU14 (#182, 21/11), CU20 (#183), CU35 (#184), CU18 (#185) y CU32 (#188) el 23/11, y CU27 (#189) y las correcciones de CU17 y CU20 (#186) el 24/11. Seguían abiertos CU23 y CU15, que se integraron el 25/11 (#192 y #190).

### Registro de desviaciones (iteraciones 1 a 13 de la Release 1)

> **Hemos tenido retrasos con respecto a lo que teníamos planificado.** Las 13 iteraciones de la Release 1 empezaron entre 3 y 19 días más tarde de lo previsto y terminaron entre 5 y 19 días tarde. La Release 1, planificada para el 16/11/2026 como `v0.1.0`, se cerró el 27/11/2026 y no se etiquetó correctamente como `v0.1.0` hasta el 30/11/2026 (D-30).

Las fechas previstas son las de la [Planificación](Planificación) original, que **no se modifica**. Inicio y fin reales, versión y release de cada iteración: [Iteraciones (PUD)](Iteraciones-(PUD)).

**Causas comunes**

| ID | Causa | Iteraciones afectadas |
| :--- | :--- | :--- |
| **C1** | **Estructura Maven multimódulo tardía:** el pom padre, los módulos `servidor` y `cliente` y la integración continua no estuvieron en `develop` hasta el 09/11 (PR #159 a #167). Antes no había una base común sobre la que abrir las ramas de los CU, y las iteraciones 1 a 8 estaban previstas entre el 03/11 y el 11/11. | It1 – It13 |
| **C3** | **Estrategia del cliente web decidida el 17/11 (D-17):** hasta entonces no estaba claro cómo hacer las pantallas, y los CU no se podían cerrar con su parte de cliente. | It1, It5, It7, It10, It11 |
| **C4** | **Dependencias entre CU (D-10, D-15):** algunos CU necesitaban el modelo común o el código de otro CU ya integrado, y se priorizó el flujo clínico del médico. | It2 – It4, It8, It9, It11 – It13 |

**Motivo por iteración**

| Iteración | CU | Fin previsto | Fin real | Desviación | Motivo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| It1 | CU33 | 03/11 | 17/11 | +14 d | C1 y C3: empezó el 14/11, en cuanto hubo estructura Maven, y se integró el 17/11 con la parte del cliente. *Confirmado por Ángel el 14/12.* |
| It2 | CU32 | 04/11 | 23/11 | +19 d | C4: reutiliza el control de acceso del administrador del CU35 (`IControlAccesoAdministrador`, D-25), integrado el 23/11, y aplica el horario de citación al CU25 (16/11). |
| It3 | CU35 | 05/11 | 23/11 | +18 d | C4: la auditoría decora los servicios de los demás CU, así que se hizo cuando estos estaban integrados. *Confirmado por Pablo Santillana el 12/12.* |
| It4 | CU23 | 06/11 | 25/11 | +19 d | C4: el primer PR (#180) se cerró por conflictos con `develop` y hubo que rehacerlo (#191 y #192), con la ficha del paciente auditable. |
| It5 | CU25 | 09/11 | 16/11 | +7 d | C1: empezó el 14/11, al tener la estructura Maven. El retraso en el mergeo de este CU se debió a que aún quedaba por decidir como iba a estar diseñado el frontend (cliente) ni como iba a ser la comunicación cliente-servidor |
| It6 | CU27 | 10/11 | 24/11 | +14 d | La agenda diaria es un modelo propio, distinto de las agendas del CU16 y del CU17, según la D-24. Hubo que plantear un nuevo sistema de agendas, además después de ser terminado esta agenda no estaba  correctamente vinculada al resto del sistema y hubo que realizar modificaciones en ese aspecto asi como rehacer los test con nuevos casos y valores de prueba |
| It7 | CU11 | 11/11 | 16/11 | +5 d | C1: empezó el 14/11, al tener la estructura Maven. Además, el responsable no pudo avanzar antes por el límite de uso de la herramienta de IA (tokens). *Confirmado por Óscar el 30/11.* |
| It8 | CU14 | 11/11 | 21/11 | +10 d | C4: gestiona las solicitudes que crea el CU11, integrado el 16/11. Además, el responsable no pudo dedicarle tiempo antes por la preparación de un examen parcial de otra asignatura. *Confirmado por Óscar el 30/11.* |
| It9 | CU15 | 12/11 | 25/11 | +13 d | C4: hubo que adaptarlo al modelo común de solicitudes (D-10), con una corrección posterior (#198). *Confirmado por Ángel el 14/12.* |
| It10 | CU16 | 12/11 | 17/11 | +5 d | C1 y C3. *Confirmado por Pablo Santillana el 12/12.* |
| It11 | CU17 | 13/11 | 18/11 | +5 d | C1, C3 y C4: empezó el 17/11, el día en que se cerró la estrategia del cliente web (D-17) y se integró el CU16 (#174), cuyas agendas consulta el CU17. *Confirmado por Carla el 30/11.* |
| It12 | CU20 | 13/11 | 23/11 | +10 d | C4: dependía de los cambios acordados en el CU25 y en el modelo común `Cita`. Además, CU17, CU20 y CU18 los hizo la misma responsable, uno detrás de otro: el CU20 empezó el 21/11, después de terminar el CU17. *Confirmado por Carla el 30/11.* |
| It13 | CU18 | 16/11 | 23/11 | +7 d | C4: el informe se hace sobre una prueba ya realizada (CU20, integrado el mismo 23/11). *Confirmado por Carla el 30/11.* |

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| **D01** | El equipo reconoce los retrasos respecto a la planificación. La tabla anterior es el registro de desviaciones de la Release 1; los motivos marcados como pendientes los completará su responsable. | Lo pide la profesora (revisión del 30/11) y la D-31. |
| **D02** | Las fechas originales del plan no se cambian; las iteraciones pendientes se replanifican en una nueva versión del plan (Plan v3, D-31). | Mantener visible la planificación original. |
| **D03** | Al empezar cada CU se reservan su versión y su número de decisión. | Evitar versiones repetidas o saltadas (de 1.8.0 a 1.10.0, D-30). |

## Tareas asignadas

| Tarea | Responsable | Fecha límite | Issue |
| :--- | :--- | :--- | :--- |
| Confirmar o corregir el motivo del retraso de sus CU en esta acta | Responsable de cada CU | 02/12/2026 | — |
| Publicar el Plan v3 en la wiki manteniendo el plan original visible (D-31) | Por asignar | 02/12/2026 | — |

---

# Acta de reunión nº 07 — Seguimiento de la Release 2, cambio de alcance y Plan v4

**Fecha:** 12/12/2026 · **Tipo:** registro de seguimiento antes de la release `v0.3.0`, preparado a partir de los acuerdos del grupo del equipo, del historial del repositorio y de la wiki.
**Redacta el acta:** Pablo Santillana (secretario), con un primer borrador de Carla. Publicada el 12/12/2026.
**Periodo que recoge:** desde el acta nº 06 (seguimiento del 24/11/2026, publicada el 30/11/2026, que llega hasta las integraciones del 25/11) hasta el 12/12/2026.

## Orden del día

1. Estado de los casos de uso y de los Pull Requests integrados en `develop` desde el acta nº 06.
2. Releases: la `v0.1.0` rehecha, la `v0.2.0` y la indicación de la profesora de hacer más releases.
3. Desviaciones de las iteraciones de la Release 2 sobre el Plan v3.
4. Cambio de alcance: se retira el cliente móvil (D-52).
5. Cambios de responsable de los CU de la Release 3.
6. Plan v4: releases que quedan hasta la entrega del 15/12.
7. Decisiones y tareas pendientes.

## Desarrollo y decisiones

### 1. Trabajo integrado desde el acta nº 06

| Fecha | Responsable | Qué se ha integrado | PR |
| :--- | :--- | :--- | :--- |
| 27/11 | Óscar | Paso de `develop` a `main` para cerrar la Release 1 ("Release MVP") | #199 |
| 27/11 – 28/11 | Carla | JaCoCo para la compilación por debajo del 75 %, `hotfix/1.13.0` (versión del CU15, etiqueta `v1.13.0`) y su vuelta a `develop` | #201, #202, #203 |
| 28/11 | Óscar | CU12 - Prescripción de pruebas de seguimiento | #200 |
| 30/11 | Óscar | D-30, plantilla de PR y comprobación de la rama que va a `main`; release `v0.1.0` | #206, #207 |
| 30/11 | Diego | Vuelta de la `v0.1.0` a `develop`, D-33 (cuentas de autor y `.mailmap`), D-31 y acta nº 06 | #209, #210, #213 |
| 30/11 | Pablo Menchén | CU28 - Lista de espera; archivos locales del `.gitignore`; grafo de conocimientos y `agents.md` | #204, #211, #212 |
| 30/11 | Pablo Santillana | CU26 - Cancelación de una cita | #208 |
| 01/12 | Óscar | CU13 - Citas de seguimiento automáticas | #214 |
| 02/12 | Carla | CU21 - Registro de incidencias de la prueba | #215 |
| 07/12 | Diego | CU24 - Baja de un paciente (modelo compartido y CU) | #220, #221 |
| 07/12 | Pablo Santillana | CU07 - Historial de pruebas y CU04 - Solicitud de cancelación | #222, #223 |
| 07/12 | Pablo Menchén | CU29 - Prioridades en la lista de espera | #217 |
| 07/12 | Ángel | CU34 - Auditoría de actividades | #218 |
| 08/12 | Ángel | CU05 - Notificaciones y recordatorios, y su corrección | #216, #226 |
| 08/12 | Diego | CU01 - Consulta de citas programadas | #224 |
| 08/12 | Carla | CU19 - Consulta de informes e imágenes; release `v0.2.0` y su vuelta a `develop` | #227, #228, #230 |
| 08/12 | Óscar | CU10 - Pruebas de seguimiento y revisiones periódicas | #229 |
| 09/12 | Diego | CU02 - Confirmación de citas | #232 |
| 09/12 | Pablo Santillana | CU31 - Informes operativos | #233 |
| 10/12 | Pablo Menchén | CU30 - Huecos en la agenda y su corrección | #234, #236 |
| 10/12 | Diego | CU03 - Solicitud de cambio de citas | #235 |
| 11/12 | Carla | CU06 - Disponibilidad de informes; cliente web adaptable y retirada del cliente móvil (D-52) | #237, #241 |
| 11/12 | Ángel | CU36 - Integración con los sistemas hospitalarios | #238 |
| 11/12 | Óscar | Diagramas de análisis y diseño de 9 CU (Visual Paradigm) | #239 |
| 12/12 | Carla | Corrección de la D-52 (CU32 y medición con el CU36), aprobada por Óscar | #242 |
| 12/12 | Óscar | CU22 - Estadísticas de solicitudes del médico (`1.35.0`), después del #242 | #240 |
| 12/12 | Carla | CU08 - Comunicar incidencias (`1.36.0`, D-53), después del #240, y límite conocido de la D-53 (avisar a Admisión antes de guardar la incidencia) | #243, #244 |
| 12/12 | Carla | D-54: Plan v4 (release `v0.3.0` y reparto real de la Release 3) | #245 |
| 12/12 | Óscar | Diagramas de análisis y diseño del CU36 (Visual Paradigm) | #246 |

**Cerrados sin integrar:** #205 (sustituido por el #206), #219 (duplicado del #218), #225 (primer intento de la `v0.2.0`, sustituido por el #228) y #231 (`main` → `develop`, no hacía falta tras el #230).

**Abiertos a 12/12/2026:** ninguno. Con el #243, el #244 y el #245 integrados, todo lo previsto para la `v0.3.0` está en `develop`.

**Decisiones de diseño registradas en el periodo:** la D-28, la D-29 y de la D-32 a la D-54 de [`DECISIONS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md): una por cada CU integrado (la D-28 del CU12 y la D-29 del CU28, que el acta nº 06 no nombra), más la D-33 (cuentas de autor), la D-52 (cliente móvil) y la D-54 (Plan v4). La D-30 y la D-31 ya se recogieron en el acta nº 06. La D-53 es la del CU08 (#243) y la D-54, la del Plan v4 (#245, punto 6). Las decisiones del CU09, el CU37 y el CU38 se reservan a partir de la D-55, junto con su versión, al empezar cada CU (acta nº 06, D03).

### 2. Releases

- El 27/11/2026 se llevó `develop` a `main` para cerrar la Release 1 (#199) y se hizo el `hotfix/1.13.0` (#202). Como esa entrega no seguía el esquema de versiones, la Release 1 se rehízo y etiquetó como `v0.1.0` el 30/11/2026 (D-30, #207).
- La Release 2 (`v0.2.0`) se publicó el 08/12/2026 (PR #228). El Plan v3 la fijaba el 11/12. Salió sin siete CU que todavía no estaban integrados: CU02, CU03, CU06, CU10, CU30, CU31 y CU36. Están en `develop` y entran en la siguiente release.
- En una revisión en clase, la profesora indicó que deberíamos haber hecho más releases. Como ya teníamos muchos CU hechos, no se podía rehacer lo anterior. Por eso se cerró la `v0.2.0` sin esperar a todos sus CU, y ahora se hará una release más antes de la entrega final (punto 6).

### 3. Desviaciones de la Release 2 sobre el Plan v3

La fecha de fin real y el motivo de cada iteración están en [Iteraciones (PUD)](Iteraciones-(PUD)). Fuera de plazo respecto al Plan v3 quedaron:
- CU01 (+7 días), CU05 (+8), CU02 (+6), CU04 (+5) y CU34 (+5);
- CU19 (+4), CU29 (+4), CU07 (+3), CU21 (+2) y CU36 (+2);
- CU03 (+1), CU06 (+1) y CU30 (+1).

Terminaron en la fecha del Plan v3 o antes: CU12, CU13, CU10, CU24, CU26, CU28 y CU31.

Las causas principales son el arrastre de la Release 1, el orden de trabajo de cada responsable y los conflictos entre PR que tocaban los mismos ficheros (`AplicacionClienteWeb`, `VistaInicioHtml`, `DECISIONS.md` y la versión de los `pom.xml`).

### 4. Cambio de alcance: cliente móvil (D-52)

El 10/12/2026 se decidió no desarrollar un cliente móvil nativo y usar el cliente web adaptable en el móvil y la tableta, que es lo prometido en el Trabajo de Teoría 1 (RNF-03). La profesora lo aprobó el mismo día.
- El módulo `cliente-movil`, que solo tenía la estructura inicial, se retiró en el #241.
- El #242 corrigió los textos de la decisión y repitió la medición con el CU36 integrado.

Está en la [Planificación](Planificación) (apartado 11), sin cambiar el plan anterior.

### 5. Cambios de responsable

Al revisar la planificación se vio que el responsable de varios CU de la Release 3 no coincidía con el de las issues. Se acuerda que **cada CU lo hace la persona asignada en su issue**, y que Diego se queda el CU09, que estaba asignado a Ángel, para darle más tiempo.

| CU | Responsable en el plan original | Responsable real |
| :--- | :--- | :--- |
| CU08 - Comunicar incidencias | Diego | Carla |
| CU09 - Encuestas de satisfacción | Diego (issue asignada a Ángel) | Diego |
| CU22 - Estadísticas de solicitudes del médico | Pablo Santillana | Óscar |
| CU37 - Estadísticas globales del servicio | Pablo Santillana | Pablo Menchén |
| CU38 - Reportes de uso del sistema | Pablo Santillana | Pablo Santillana |

### 6. Plan v4

- **Release `v0.3.0`, 12/12/2026:** el #240 y el #243 ya están integrados, así que se hace ese mismo día. Lleva los siete CU que no entraron en la `v0.2.0`, el CU22, el CU08 y la D-52. Crea la rama `release/0.3.0` Óscar.
- **Última release, 13/12/2026 o, como muy tarde, el 14/12/2026:** cuando estén integrados el CU09, el CU37 y el CU38. Es la `v1.0.0` que se entrega el 15/12/2026, con la iteración N (integración, pruebas y documentación).
- El Plan v4 se publica en la Planificación (apartado 12) y en la decisión D-54 (#245), sin borrar los planes anteriores.

### 7. Decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| **D01** | Cada CU de la Release 3 lo hace el responsable asignado en su issue; Diego se queda el CU09. | Que la planificación, las issues y el trabajo real coincidan (enunciado, coherencia entre plan, actas e issues). |
| **D02** | Se publica el Plan v4: `v0.3.0` el 12/12 y la última release antes de la entrega, sin cambiar los planes anteriores (D-54). | Indicación de la profesora de hacer más releases, y lo que dice la D-31. |
| **D03** | Se retira el cliente móvil y se usa el cliente web adaptable (D-52). | Aprobado por la profesora el 10/12/2026. |
| **D04** | Los PR que tocan la versión se integran en el orden #242 → #240 → #243 (los tres, integrados el 12/12, y después la corrección #244). | Los números de versión reservados (`1.34.1`, `1.35.0` y `1.36.0`) no bajan. |

## Tareas asignadas

| Tarea | Responsable | Fecha límite |
| :--- | :--- | :--- |
| Añadir lo del CU08 en la wiki (Iteraciones, casos de prueba, Calidad e issues) | Carla | 12/12/2026 |
| Crear la rama `release/0.3.0` y publicar la `v0.3.0` | Óscar | 12/12/2026 |
| Actualizar la fila del CU36 en Iteraciones (integrado el 11/12, PR #238) | Ángel | 12/12/2026 |
| Pasar el motivo del retraso del CU30 a la tabla de desviaciones de Iteraciones (ahora está en la fila de la iteración) | Pablo Menchén | 12/12/2026 |
| Añadir sus decisiones a la tabla de la página Decisiones de la wiki | Autor de cada decisión | 13/12/2026 |
| CU09 y pasarse sus issues (#43, #93 y #94) | Diego | 13/12/2026 |
| CU37 | Pablo Menchén | 13/12/2026 |
| CU38 | Pablo Santillana | 13/12/2026 |
| Confirmar el motivo del retraso del CU33 y del CU15 en el acta nº 06 (los del CU35 y el CU16 los confirmó Pablo Santillana el 12/12) | Ángel | 13/12/2026 |
| Volver a medir el RNF-03 con los CU integrados después del CU36 | Carla | 14/12/2026 |
| Última release (`v1.0.0`) | Óscar | 14/12/2026 |
| Autoevaluación en la wiki y horas en el Excel | Todos | 14/12/2026 |

---

# Acta de reunión nº 08 — Cierre de la Release 3 y preparación de la entrega final (`v1.0.0`)

**Fecha:** 14/12/2026 · **Tipo:** registro de seguimiento y cierre de la release `v1.0.0`, preparado a partir de los acuerdos del grupo del equipo, del historial del repositorio y de la wiki.
**Redacta el acta:** Pablo Santillana (secretario), a partir de un guion del equipo. Publicada el 14/12/2026 y actualizada ese mismo día con la `v1.0.0`.
**Periodo que recoge:** desde el acta nº 07 (12/12/2026, antes de la `v0.3.0`) hasta el 14/12/2026.

## Orden del día

1. Trabajo integrado en `develop` desde el acta nº 07.
2. Releases: la `v0.3.0` y la `v1.0.0`.
3. Desviaciones de la Release 3 sobre el Plan v4.
4. Calidad: aprobación de las métricas de la D-08, estrategia de pruebas y nueva medición del RNF-03.
5. Límites conocidos que quedan fuera de la entrega.
6. Estado de la wiki y autoevaluación.
7. Decisiones y tareas hasta la entrega.

## Desarrollo y decisiones

### 1. Trabajo integrado desde el acta nº 07

Todos los PR los ha aprobado y fusionado una persona distinta del autor: Carla todos menos el #254, que es suyo y lo fusionó Óscar.

| Fecha | Responsable | Qué se ha integrado | PR |
| :--- | :--- | :--- | :--- |
| 12/12 | Óscar | Release `v0.3.0`: rama `release/0.3.0` → `main` y etiqueta `v0.3.0` | #247 |
| 12/12 | Óscar | Vuelta de la `v0.3.0` a `develop` (D-30); `develop` pasa a `1.0.0-SNAPSHOT` | #248 |
| 13/12 | Pablo Santillana | CU38 - Reportes de uso del sistema (`1.37.0`, D-55) y corrección del CU31 (D-46) | #249 |
| 13/12 | Pablo Menchén | CU37 - Estadísticas globales del servicio (`1.38.0`, D-56) | #251 |
| 14/12 | Diego | CU09 - Responder encuesta de satisfacción (`1.39.0`, D-57) | #252 |
| 14/12 | Óscar | Diagramas de análisis y diseño de los 28 CU que faltaban: con el #239 y el #246 ya están los 38 | #250 |
| 14/12 | Carla | Medición del RNF-03 del 14/12 en `docs/WIKI_CALIDAD_ISO25010.md`, fusionado por Óscar | #254 |
| 14/12 | Óscar | README de la raíz del repositorio | #253 |
| 14/12 | Óscar | Release `v1.0.0`: rama `release/1.0.0` → `main` y etiqueta `v1.0.0` | #255 |
| 14/12 | Óscar | Vuelta de la `v1.0.0` a `develop` (D-30); `develop` pasa a `1.1.0-SNAPSHOT` | #256 |

**Abiertos a 14/12/2026:** ninguno.

**Issues cerradas en el periodo:** CU08 (#42, #91 y #92), CU22 (#18, #119 y #120), CU38 (#56, #152 y #153), CU37 (#20, #150 y #151), CU03 (#60, cerrada el 13/12 con la parte de Admisión pendiente, ver punto 5), CU09 (#43, #93 y #94) y las del CU05 y el CU34 de Ángel (#62, #85, #86, #144 y #145). No queda ninguna issue abierta.

**Decisiones registradas en el periodo:** D-55 (CU38), D-56 (CU37) y D-57 (CU09) en [`DECISIONS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md), las tres con su fila en [Decisiones](Decisiones).

**Con esto los 38 CU están integrados en `develop`** (`servidor` y `cliente-web` 1.39.0).

### 2. Releases

- **`v0.3.0`:** publicada el 12/12/2026, como decía el Plan v4 (#247), con su vuelta a `develop` (#248). Lleva 9 CU: los siete que no entraron en la `v0.2.0` (CU02, CU03, CU06, CU10, CU30, CU31 y CU36), el CU22 y el CU08, además del cliente web adaptable (D-52) y los diagramas del CU36.
- **`v1.0.0`:** publicada el 14/12/2026, el último día que permitía el Plan v4, con la rama `release/1.0.0` → `main` (#255, creada por Óscar y aprobada por Carla), la etiqueta `v1.0.0` y su [Release](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v1.0.0). Después volvió a `develop` (#256, D-30), que pasa a `1.1.0-SNAPSHOT`. Lleva el CU09, el CU37 y el CU38 (`servidor` y `cliente-web` 1.39.0), los diagramas de los 38 CU, el README de la raíz y la medición del RNF-03. Es la versión que se entrega el 15/12/2026.

### 3. Desviaciones de la Release 3 sobre el Plan v4

Datos de [Iteraciones (PUD)](Iteraciones-(PUD)), comparando con el fin previsto en el plan original, el Plan v3 (D-31) y el Plan v4 (D-54):

| CU | Fin real | Plan original | Plan v3 (14/12) | Plan v4 (13/12) |
| :--- | :--- | :--- | :--- | :--- |
| CU38 (Pablo Santillana) | 13/12 | +6 días | 1 día antes | En fecha |
| CU37 (Pablo Menchén) | 13/12 | +6 días | 1 día antes | En fecha |
| CU09 (Diego) | 14/12, 02:49 | +10 días | En fecha | +1 día |

- El CU09 se retrasó porque Diego se lo quedó en el acta nº 07 (D01) para dar más tiempo a Ángel, y lo empezó el 13/12.
- Los diagramas de análisis y diseño de todos los CU (punto 7 del Plan v4) se terminaron el 14/12 con el #250.
- La `v1.0.0` salió el 14/12, en el último día que permitía el Plan v4 y antes de la entrega del 15/12.

### 4. Calidad

- **Métricas de la D-08:** el 14/12 se midieron las tres métricas propuestas en [Calidad (ISO 25010)](Calidad-(ISO-25010)) y se cumplen todas:
  - criterios de aceptación con al menos un test: 38 de 38 CU;
  - servicios con test de acceso denegado: 38 de 38;
  - servicios con datos clínicos auditados: 26 de 26.

  Se aprueban en esta acta (D01).
- **Estrategia de pruebas de integración y sistema** (la otra parte pendiente de la D-08): se deja escrita la que se ha seguido de verdad (D02):
  - `mvn verify` en la CI de cada PR, con las pruebas unitarias de los dos módulos y el mínimo del 75 % de JaCoCo;
  - pruebas de la parte web en local (controlador, HTTP y vista de cada CU, y el arranque de `AplicacionClienteWeb` con todas las rutas);
  - la medición del RNF-03 sobre `develop` con los 38 CU.

  Las pruebas de carga y rendimiento, el empaquetado y el despliegue en preproducción que la iteración N tenía en la [Planificación](Planificación) no se hacen antes del 15/12.
- **RNF-03 (cliente web adaptable):** nueva medición del 14/12 con los 38 CU: 39 páginas a seis anchos, ninguna se sale del ancho y no hay controles pequeños (Carla). Con esto está hecho el punto 8 del Plan v4, y la medición ya está también en el repositorio (#254).

### 5. Límites conocidos (fuera de la entrega)

- **CU03:** la pantalla de Admisión para gestionar las peticiones de cambio no está hecha (D-48). El registro ya ofrece `buscarPendientes()`.
- **CU08:** avisar a Admisión antes de guardar la incidencia (límite de la D-53, #244).
- **RNF-03:** medido con el modo de dispositivo del navegador, no en teléfonos reales ni en Safari de iOS.
- **Iteración N:** sin pruebas de carga y rendimiento, empaquetado ni despliegue (punto 4).

### 6. Wiki y autoevaluación

- [Autoevaluación y experiencia](Autoevaluación-y-experiencia): ya están el diario del proyecto, la autoevaluación del grupo (nota 8,5 y traza del RF20 hasta la release), la evaluación de la asignatura, los consejos y **las autoevaluaciones individuales de los seis**.
- [Casos de prueba](Casos-de-prueba): los 38 CU tienen su tabla (punto 6 del Plan v4).
- [Planificación](Planificación): la tabla de la Release 3 ya tiene el CU09, el CU37 y el CU38 integrados, y los puntos 4, 5, 7 y 8 del Plan v4 están hechos.
- [Iteraciones (PUD)](Iteraciones-(PUD)): están las filas del CU09, el CU37 y el CU38. En la del CU37 la desviación pone "-1 día", que es respecto al Plan v3; respecto al fin previsto, que es lo que pone el resto de la columna, son +6 días.

### 7. Decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| **D01** | Se aprueban las tres métricas de calidad propuestas en la D-08, que el 14/12 se midieron y se cumplen. | Lo dejaba pendiente la D-08; con esto se cierra esa parte. |
| **D02** | La estrategia de pruebas de integración y sistema de la Transición es la del punto 4: CI con `mvn verify` y JaCoCo ≥ 75 %, pruebas de la web en local y medición del RNF-03. Las pruebas de carga y el despliegue quedan fuera. | La otra parte pendiente de la D-08; se registra lo que se ha hecho de verdad. |
| **D03** | La `v1.0.0` es la versión que se entrega el 15/12, con los 38 CU. | Plan v4 (D-54). |
| **D04** | La pantalla de Admisión del CU03 queda como límite conocido y no entra en la entrega. | D-48; no da tiempo antes del 15/12. |

## Tareas asignadas

Al actualizar el acta con la `v1.0.0` ya estaban hechas la revisión del #253 y del #254, la `v1.0.0` con su vuelta a `develop`, la aprobación de las métricas en Calidad (Carla) y la `v1.0.0` en Iteraciones y en la Planificación (Óscar). Quedan:

| Tarea | Responsable | Fecha límite |
| :--- | :--- | :--- |
| Poner la versión en el título de la #60 (CU03, `v1.32.0`) y marcar sus casillas RADIT | Diego | 15/12/2026 |
| Corregir la desviación del CU37 en Iteraciones (+6 días sobre el fin previsto) | Pablo Menchén | 15/12/2026 |
| Revisar cada uno sus horas en el Excel | Todos | 15/12/2026 |
