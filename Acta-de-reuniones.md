# Acta de reunión nº 01 — Reunión de arranque

**Fecha:** 06/10/2026 · **Hora:** [hh:mm] – [hh:mm] · **Lugar/medio:** Discord
**Asistentes:** Diego Pérez (coordinador), Oscar, Carla, Pablo Menchén, Pablo Santillana, Ángel.
**Redacta el acta:** Pablo Santillana

## Orden del día

1. Presentación del equipo y asignación de roles.
2. Herramientas de trabajo (agente IA y modelo, Visual Paradigm, comunicación).
3. Funcionamiento del repositorio (Kanban, issues, Git Flow, colaboradores y Pull Requests).
4. Reparto de tareas para la semana (asignación de bloques temáticos y desglose definitivo de los Requisitos Funcionales).

## Desarrollo y decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| D01 | Roles base: Diego actúa como coordinador del repositorio y Pablo Santillana redacta las actas iniciales. | Organización interna del grupo. |
| D02 | Agente IA: VS Code + GitHub Copilot. | Licencia UCLM gratuita y recomendación del enunciado. |
| D03 | Gestión en GitHub: Todos los miembros pueden hacer Pull Requests a `develop`. Se obligará a añadir al menos un revisor por PR antes de fusionar. | Garantizar la revisión de código cruzada. |
| D04 | Toda decisión se convierte en un issue asignado y una tarjeta del Kanban. | Asegurar la trazabilidad. |
| D05 | Desglose de Requisitos y Casos de Uso: Se ha refinado la lista del enunciado hasta obtener un catálogo definitivo de **38 Requisitos Funcionales (RF)**. Cada miembro creará los Issues correspondientes a los RF de su bloque temático. | Aumentar el nivel de detalle y facilitar el desarrollo en iteraciones futuras. |

## Tareas asignadas (Semana del 6 de octubre)

| Tarea (Bloque Temático y RFs Asignados) | Responsable | Fecha límite | Issue |
| :--- | :--- | :--- | :--- |
| Añadir a los miembros/profesor como colaboradores y configurar Kanban | Diego | 13/10/2026 | #[Número] |
| **Bloque Paciente** (Citas y seguimiento): Redactar Issues del **RF01 al RF10** | Diego | 13/10/2026 | #[Número] |
| **Bloque Médico** (Prescripción y agendas): Redactar Issues del **RF11 al RF17** | Oscar | 13/10/2026 | #[Número] |
| **Bloque Realización** (Informes e imagen): Redactar Issues del **RF18 al RF21** | Carla | 13/10/2026 | #[Número] |
| **Bloque Admisión** (Gestión de pacientes y citas): Redactar Issues del **RF23 al RF29** | Pablo Menchén | 13/10/2026 | #[Número] |
| **Bloque Estadísticas y Auditoría:** Redactar Issues **RF22, RF31, RF34, RF35, RF37 y RF38** | Pablo Santillana | 13/10/2026 | #[Número] |
| **Bloque Administración:** Redactar Issues de configuración e integración **RF32, RF33 y RF36** | Ángel | 13/10/2026 | #[Número] |
| Redactar y publicar el Acta 01 en la Wiki | Pablo Santillana | 13/10/2026 | #[Número] |

# Acta de reunión nº 02 — Priorización de Casos de Uso

**Fecha:** 13/10/2026 · **Hora:** [hh:mm] – [hh:mm] · **Lugar/medio:** Discord
**Asistentes:** Diego Pérez (coordinador), Oscar, Carla, Pablo Menchén, Pablo Santillana, Ángel.
**Redacta el acta:** Pablo Santillana

## Orden del día

1. Revisión de los 38 Casos de Uso (CU) subidos al tablero Kanban.
2. **Priorización de todos los Casos de Uso (CU)** del sistema.
3. Organización de tareas para la próxima iteración.

## Desarrollo y decisiones

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| D01 | Revisión del Kanban: Se confirma que todos los miembros han creado los Issues de sus respectivos bloques temáticos y los han enlazado correctamente. | Mantener la trazabilidad del proyecto al día. |
| **D02** | **Priorización de CUs: Se ha evaluado y asignado un nivel de prioridad a todos y cada uno de los Casos de Uso (CU) del repositorio.** | **Es un paso obligatorio para poder planificar qué CUs entrarán en la Fase de Elaboración (para definir la arquitectura) y cuáles se dejarán para la Fase de Construcción.** |

## Tareas asignadas (Semana del 13 de octubre)

| Tarea | Responsable | Fecha límite | Issue |
| :--- | :--- | :--- | :--- |
| Actualizar las etiquetas (labels) de prioridad en los Issues de GitHub | Todos (en sus respectivos CUs) | 20/10/2026 | #[Número] |
| Juntar las partes del diagrama general de Casos de Uso en PlantUML | Todos | 20/10/2026 | #[Número] |
| Redactar y publicar el Acta 02 en la Wiki | Pablo Santillana | 20/10/2026 | #[Número] |
| Comenzar a estimar los tiempos de desarrollo para planificar las iteraciones | Todos | 20/10/2026 | #[Número] |

## Próxima reunión

**Fecha:** 20/10/2026
**Objetivo:** Revisar el diagrama global de PlantUML finalizado, revisar las estimaciones de tiempo y cerrar la planificación de la primera iteración de desarrollo.