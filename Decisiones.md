# 🧭 Decisiones

Las decisiones de diseño y de proceso del proyecto se registran en el fichero **[`DECISIONS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md)** del repositorio, junto al código, para que cada decisión viaje con el cambio que la origina (mismo PR). Esta página es el índice; el detalle (motivo, consecuencias y pendientes) está en el fichero.

> Las decisiones **D01–D05** de las [actas](Acta-de-reuniones) son acuerdos de organización del equipo. Las **D-01, D-02…** (con guion) son las decisiones del proyecto registradas en `DECISIONS.md`.

## Decisiones vigentes en `develop`

| ID | Decisión | Ámbito / CU |
|---|---|---|
| D-01 | Trazabilidad requisito → caso de uso → iteración (1 RF = 1 CU = 1 iteración) | Proceso |
| D-02 | Fases e iteraciones de planificación (Iteración 0 e Iteración N) | Proceso |
| D-03 | Arquitectura por componentes con contratos (interfaces) | Arquitectura |
| D-04 | Integraciones hospitalarias (SSO, HCE, admisión, RIS/PACS) detrás de contratos y simuladas | Arquitectura |
| D-05 | Roles y permisos: acceso mínimo necesario a la información clínica | Seguridad |
| D-06 | Catálogo de pruebas y prioridades clínicas (urgente, preferente, ordinaria) | Dominio |
| D-07 | Seguimiento y citas: separar la prescripción de seguimiento de las citas concretas | Dominio |
| D-08 | Calidad y pruebas: criterios de aceptación → pruebas; datos ficticios | Calidad |
| D-09 | Gestión del trabajo y de la configuración: ramas, PR, Semantic Versioning, wiki | Proceso |
| D-10 | Modelo común de solicitud de prueba (paquete compartido `solicitud`) | CU11, CU14, CU15… |
| D-11 | Un médico solo solicita pruebas para pacientes a su cargo | CU11 |
| D-12 | Gestión de citas, restricciones de reprogramación y preservación del historial | CU25 |
| D-13 | Comunicación cliente-servidor simulada (el cliente llama a las interfaces del servidor) | Arquitectura |
| D-14 | Agendas de realización y su gestión por el médico (modelo compartido `agenda`) | CU16 |
| D-15 | Casos de uso que dependen de otros: modelo compartido, quién lo crea, revisión y orden de integración | Proceso |
| D-16 | Reparto entre el CU16 (gestión) y el CU17 (consulta) de agendas | CU16, CU17 |
| D-17 | Estrategia de desarrollo del cliente: HTML generado en Java dentro de cada CU, REST en una fase posterior | Arquitectura / cliente |
| D-18 | Consulta de agendas de realización por el médico | CU17 |
| D-19 | Gestión de solicitudes de pruebas por el médico | CU14 |
| D-20 | Registro de la realización de la prueba por el médico (vínculo cita-solicitud; se retira `marcarCitaRealizada` del CU25) | CU20 |
| D-21 | Alta y modificación de los datos de los pacientes (modelo compartido de fichas de paciente) | CU23 |
| D-22 | Auditoría de accesos a datos clínicos: registro de solo añadir y decoradores sobre CU11, CU14, CU20 y CU25 | CU35 |
| D-23 | Creación de informes de las pruebas por el médico | CU18 |
| D-24 | Gestión de agenda diaria de los médicos por el administrativo | CU27 |
| D-25 | Configuración de parámetros del sistema por el administrador (catálogo de pruebas y horario de citación compartidos) | CU32 |
| D-26 | Duración estándar de franja para detección de solapamientos en citas | CU25 |
| D-27 | Consulta de solicitudes de pruebas por el médico (solo las suyas, sobre el modelo común de la D-10; filtros opcionales y auditada) | CU15 |
| D-28 | Prescripción de pruebas de seguimiento por el médico (modelo compartido `seguimiento` con periodicidad explícita de semanas o meses) | CU12 |
| D-29 | Gestión de la lista de espera por el administrativo | CU28 |
| D-30 | Entrega de la Release 1 y criterio de versionado y ramas (a `main` solo `release/*` y `hotfix/*`; las etiquetas `vX.Y.Z` son del producto) | Proceso |
| D-31 | Registro de desviaciones y replanificación (Plan v3) | Proceso |
| D-32 | Cancelación de una cita por el administrativo (la cita pasa a `CANCELADA` y no se borra; registro compartido de cancelaciones de solo añadir) | CU26 |
| D-33 | Cuentas de autor de los commits (Diego, Carla y Pablo Menchén) | Proceso |
| D-34 | Generación automática de citas de seguimiento (modelo compartido `necesidadcita`, sin duplicados por periodo, lanzada por un temporizador) | CU13 |
| D-35 | Registro de incidencias de la prueba por el médico (modelo compartido `incidencia`, solo se añaden; con tipo, gravedad y descripción) | CU21 |
| D-36 | Sistema de prioridades en lista de espera | CU29 |
| D-37 | Baja de un paciente por el administrativo (baja lógica: la ficha y el historial se conservan) | CU24 |
| D-38 | Auditoría de actividades del sistema (modelo compartido `actividad` de solo añadir, separado de la auditoría clínica del CU35) | CU34 |
| D-39 | Consulta del historial de pruebas realizadas por el paciente (control de acceso del paciente en el modelo compartido) | CU07 |
| D-40 | Solicitud de cancelación de citas por el paciente (reutiliza el repositorio de cancelaciones del CU26) | CU04 |
| D-41 | Consulta de citas programadas por el paciente (el lugar es la sala o el médico, porque el sistema no tiene centros) | CU01 |
| D-42 | Consulta de informes e imágenes por el médico (solo sus pacientes y el informe firmado vigente; imágenes a través del adaptador `IRisPacs`) | CU19 |
| D-43 | Recepción de notificaciones y recordatorios de citas (los programa y remite un temporizador; envío simulado detrás de `IEnvioNotificaciones`) | CU05 |
| D-44 | Acceso del paciente a sus pruebas de seguimiento y revisiones periódicas (solo lectura sobre las prescripciones del CU12) | CU10 |
| D-45 | Confirmación de citas programadas por el paciente (registro propio de confirmaciones, sin cambiar `EstadoCita`) | CU02 |
| D-46 | Informes operativos de ocupación, esperas y cancelaciones (periodo obligatorio de hasta 366 días y exportación a CSV) | CU31 |
| D-47 | Gestión de huecos en la agenda | CU30 |
| D-48 | Solicitud de cambio de citas programadas por el paciente (registro propio de peticiones, sin cambiar la cita; la gestión por Admisión queda pendiente) | CU03 |
| D-49 | Notificación de disponibilidad de informes (avisos aparte de los recordatorios del CU05, uno por versión vigente del informe) | CU06 |
| D-50 | Integración con los sistemas hospitalarios (SSO, HCE, Admisión y RIS/PACS simulados; estándares por sistema; fallos en la auditoría del CU34; el RIS/PACS del CU19 detrás de `IRisPacs`) | CU36 |
| D-51 | Estadísticas de solicitudes del médico (solo sus solicitudes, sin datos de pacientes; periodo obligatorio de hasta 366 días y exportación a CSV) | CU22 |
| D-52 | Un único cliente web adaptable a ordenador, móvil y tableta; se retira el cliente móvil (aprobada por la profesora el 10/12/2026) | RNF-03 |
| D-53 | Comunicar incidencias del paciente y gestionarlas desde Admisión (registro propio, aparte de las del CU21; aviso a Admisión simulado antes de guardar) | CU08 |
| D-54 | Plan v4: release `v0.3.0` el 12/12/2026 y `v1.0.0` antes de la entrega; cada CU de la Release 3 lo hace el responsable de su issue (acta nº 07) | Proceso |
| D-55 | Reportes de uso del sistema (histórico hasta ayer, a partir de los registros del CU34 y el CU35; datos agregados por tipo de usuario, caso de uso y día; descarga en CSV y PDF generada por el servidor) | CU38 |
| D-56 | Estadísticas globales del servicio| CU37 |
| D-57 | Responder encuesta de satisfacción (una respuesta por prueba realizada, puntuación de 1 a 5 y comentario opcional; las consultas no tienen encuesta) | CU09 |

## Números reservados

| ID | Para | Motivo |
|---|---|---|
| D-49 y versión `1.33.0` | CU06 - Notificación de disponibilidad de informes (Carla), rama `feature/CU06` | Ya las usa en su rama el 10/12/2026. Integrada el 11/12/2026 ([PR #237](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/237)) |
| D-50 y versión `1.34.0` | CU36 - Gestionar la integración con sistemas hospitalarios (Ángel) | Reservadas el 10/12/2026: la D-48 y la `1.32.0` son del CU03 (PR #235) y la D-49 y la `1.33.0` del CU06. Integrada el 11/12/2026 ([PR #238](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/238)) |
| D-51 y versión `1.35.0` | CU22 - Estadísticas de solicitudes del médico (Óscar), PR #240 | Usadas el 10/12/2026: la D-48/`1.32.0` es del CU03 (#235), la D-49/`1.33.0` del CU06 (#237) y la D-50/`1.34.0` del CU36 (#238). Integrada el 12/12/2026 ([PR #240](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/240)) |
| D-52 y `cliente-web` `1.33.1` (PATCH) | Cliente web adaptable y retirada del cliente móvil (Carla), PR #241 | Usadas el 10/12/2026: la D-51 ya la tenía el CU22. Es una corrección, así que solo sube el PATCH del `cliente-web`. Integrada el 11/12/2026; la corrección de textos de la [PR #242](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/242) sube a `1.34.1` |
| D-53 y versión `1.36.0` | CU08 - Comunicar incidencias (Carla), PR #243 | Reservadas el 11/12/2026: la D-51 y la `1.35.0` son del CU22 (PR #240) y la D-52 del cliente web adaptable. Integrada el 12/12/2026 ([PR #243](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/243)); el límite conocido del aviso se documentó en la [PR #244](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/244), sin cambiar la versión |
| D-54 (sin versión) | Plan v4: release `v0.3.0` y reparto real de la Release 3 (Carla), rama `feature/plan-v4` | Reservada el 12/12/2026 en el acta nº 07. Es de planificación, como la D-31, así que no cambia la versión de ningún módulo. Integrada el 12/12/2026 ([PR #245](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/245)) |
| D-55 y versión `1.37.0` | CU38 - Reportes de uso del sistema (Pablo Santillana), PR #249 | Reservadas el 13/12/2026, después de la `v0.3.0`. El CU09 y el CU37 toman las siguientes libres (D-56 y `1.38.0`, D-57 y `1.39.0`) en el orden en que las reserven. Integradas el 13/12/2026 ([PR #249](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/249)). |
| D-56 y versión `1.38.0` | CU37 - Estadísticas globales del servicio (Pablo Menchén), PR #251 | La D-55 y la `1.37.0` son del CU38 (PR #249). Añadida el 13/12/2026 en la revisión del #251 |
| D-57 y versión `1.39.0` | CU09 - Responder encuesta de satisfacción (Diego), PR #252 | Reservadas el 13/12/2026: `develop` está en la D-56 y la `1.38.0` (CU37, PR #251). Integrada el 14/12/2026 (PR #252) |

## Cómo se registra una decisión

1. Se añade en `DECISIONS.md` con el **siguiente número libre** (comprobar `develop` antes de numerar).
2. Formato: **Decisión · Motivo · Consecuencias · Pendiente del equipo**.
3. Va en el **mismo PR** que el código que la aplica, y se enlaza desde el acta de la reunión en que se acordó.
4. Si dos PR abiertos usan el mismo número, el que se integre en segundo lugar se renumera. Si se sabe de antemano que varias ramas van a crear decisiones a la vez, se **reservan los números** en esta página.
