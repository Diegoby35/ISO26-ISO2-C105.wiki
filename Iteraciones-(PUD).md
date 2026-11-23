# 🔁 Iteraciones (PUD)

Seguimiento real de cada iteración frente a la [Planificación](Planificación): un CU por iteración, con su responsable, la issue, la rama y el PR con el que se integró en `develop`. Sirve para el control de la planificación (apartado 8 del plan) y para medir las desviaciones.

> **Estado a 23/11/2026.** Actualizar esta tabla cada vez que se integra un PR. Leyenda: ✅ integrado en `develop` · 🔍 en revisión (PR abierto) · 🛠️ en desarrollo · ⏳ pendiente.

## Elaboración — P0 arquitectura (It. 1–5)

| It. | CU | Caso de uso | Responsable | Fin previsto | Estado | Issue / PR |
|---|---|---|---|---|---|---|
| 1 | CU33 | Gestionar roles y permisos | Ángel | 03/11 | ✅ | #29 · PR #177 |
| 2 | CU32 | Configurar parámetros del sistema | Diego | 04/11 | 🛠️ | #28 |
| 3 | CU35 | Auditoría de accesos a datos clínicos | Pablo S. | 05/11 | ✅ 23/11 | #46 · PR #184 |
| 4 | CU23 | Dar de alta y modificar datos de pacientes | Diego | 06/11 | 🛠️ PR #180 cerrado sin integrar | #8 |
| 5 | CU25 | Creación y reprogramación de citas | Pablo M. | 09/11 | ✅ servidor (PR #170) y pantalla (PR #179) · issue abierta | #9 |

## Construcción — P0 ciclo clínico (It. 6–13)

| It. | CU | Caso de uso | Responsable | Fin previsto | Estado | Issue / PR |
|---|---|---|---|---|---|---|
| 6 | CU27 | Gestión de la agenda diaria de los médicos | Pablo M. | 10/11 | ⏳ | #17 |
| 7 | CU11 | Solicitud de pruebas diagnósticas | Óscar | 11/11 | ✅ | #48 · PR #168, #171 |
| 8 | CU14 | Gestión de solicitudes de pruebas | Óscar | 11/11 | ✅ | #51 · PR #182 |
| 9 | CU15 | Consulta del estado de las solicitudes | Ángel | 12/11 | ⚠️ issue cerrada, rama `feature/CU-15` sin integrar *(revisar)* | #52 |
| 10 | CU16 | Gestión de agendas de realización | Pablo S. | 12/11 | ✅ | #53 · PR #174 |
| 11 | CU17 | Consulta de agendas de realización | Carla | 13/11 | ✅ | #54 · PR #181 |
| 12 | CU20 | Registro de realización de la prueba | Carla | 13/11 | ✅ 23/11 | #32 · PR #183 |
| 13 | CU18 | Creación de informes de las pruebas | Carla | 16/11 | ✅ 23/11 · issue abierta | #35 · PR #185 |

## Construcción — P1 (It. 14–33) y P2 (It. 34–38)

Todavía sin empezar (⏳). Responsables y fechas previstas en la [Planificación](Planificación), apartado 5.

| Bloque | CU | Responsables |
|---|---|---|
| Portal del paciente | CU01–CU07, CU10 | Diego |
| Seguimiento | CU12, CU13 | Óscar |
| Informes, imágenes e incidencias | CU19, CU21 | Carla |
| Admisión avanzada | CU24, CU26, CU28, CU29, CU30 | Pablo M. |
| Informes operativos y auditoría del sistema | CU31, CU34 | Pablo S. |
| Integración hospitalaria | CU36 | Ángel |
| P2: feedback, estadísticas y reportes | CU08, CU09, CU22, CU37, CU38 | Diego, Pablo S. y ver plan |

## Desviaciones y acciones

| Desviación | Causa | Acción |
|---|---|---|
| La Release 1 (It. 13, prevista el 16/11) no está cerrada: faltan CU32, CU23, CU27 y CU15 (el CU20, el CU35 y el CU18 se integraron el 23/11, una semana tarde) | Sesgo de optimismo en la estimación (iteraciones de 0,375–1 día con todo el equipo) y CU que dependen de otros (D-15) | Usar la reserva de contingencia (09–11/12), priorizar los P0 pendientes y revisar el alcance de P1/P2 en el Acta 06 |
| Dependencias entre CU que tocan los mismos ficheros (p. ej. CU20 y CU35) | Varios CU modifican el arranque común y modelos compartidos | Acordar el orden de integración (D-15), actualizar con `develop` antes del PR y reservar números de decisión (D-21/D-22/D-23) |
| Cambio de tecnología del cliente (de Spring Boot a HTML generado en Java) | Decisión D-17 | Actualizado en la Planificación |
