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