# 🔁 Iteraciones (PUD)

Seguimiento real de cada iteración frente a la [Planificación](Planificación) original, que **no se modifica**: un CU por iteración, con su inicio y fin previstos, su inicio y fin reales, la versión del módulo con la que se integró en `develop` y la release que lo entrega. Es el **registro de desviaciones** del apartado 8 del plan; el motivo de cada retraso se explica en el acta correspondiente.

> **Estado a 30/11/2026.** Cómo se obtiene cada dato:
> - **Inicio y fin previstos:** tablas del apartado 5 de la [Planificación](Planificación).
> - **Inicio real:** fecha del primer commit de la rama del CU.
> - **Fin real:** fecha en que se fusionó su PR en `develop` (el fin de iteración que define el plan).
> - **Versión del módulo:** versión de `servidor` y `cliente-web` (siempre iguales) en ese merge.
> - **Desviación:** días naturales entre el fin previsto y el fin real.
>
> Leyenda: ✅ integrado · 🔍 PR abierto · ⏳ pendiente. Actualizar al integrar cada PR.

## Elaboración: P0 arquitectura (It. 1 – 5)

| Iteración | Caso de uso | Inicio previsto | Inicio real | Fin previsto | Fin real | Desviación | Versión del módulo | Release | PR |
|---|---|---|---|---|---|---|---|---|---|
| It1 | CU33 Gestionar roles y permisos | 03/11 | 14/11 | 03/11 | ✅ 17/11 | +14 días | servidor 1.2.0 | R1 | #177 |
| It2 | CU32 Configurar parámetros del sistema | 04/11 | 23/11 | 04/11 | ✅ 23/11 | +19 días | servidor 1.10.0 | R1 | #188 |
| It3 | CU35 Auditoría de accesos a datos clínicos | 05/11 | 23/11 | 05/11 | ✅ 23/11 | +18 días | servidor 1.7.0 | R1 | #184 |
| It4 | CU23 Alta y modificación de pacientes | 06/11 | 25/11 | 06/11 | ✅ 25/11 | +19 días | servidor 1.12.0 | R1 | #192 (el #180 se cerró sin integrar) |
| It5 | CU25 Creación y reprogramación de citas | 06/11 | 14/11 | 09/11 | ✅ 16/11 | +7 días | servidor 1.1.0 (pantalla: 1.3.0) | R1 | #170, #179 · correcciones #193, #195 (1.12.1) |

## Construcción: P0 ciclo clínico (It. 6 – 13)

| Iteración | Caso de uso | Inicio previsto | Inicio real | Fin previsto | Fin real | Desviación | Versión del módulo | Release | PR |
|---|---|---|---|---|---|---|---|---|---|
| It6 | CU27 Agenda diaria de los médicos | 09/11 | 23/11 | 10/11 | ✅ 24/11 | +14 días | servidor 1.11.0 | R1 | #189 · corrección #196 (1.12.2) |
| It7 | CU11 Solicitud de pruebas diagnósticas | 10/11 | 14/11 | 11/11 | ✅ 16/11 | +5 días | servidor 1.1.0 | R1 | #168 · refactorización #173 |
| It8 | CU14 Gestión de solicitudes de pruebas | 11/11 | 21/11 | 11/11 | ✅ 21/11 | +10 días | servidor 1.5.0 | R1 | #182 |
| It9 | CU15 Consulta del estado de las solicitudes | 11/11 | 14/11 | 12/11 | ✅ 25/11 | +13 días | servidor 1.11.0 (no subió) | R1 | #190 · corrección #198 |
| It10 | CU16 Gestión de agendas de realización | 12/11 | 16/11 | 12/11 | ✅ 17/11 | +5 días | servidor 1.2.0 | R1 | #174 |
| It11 | CU17 Consulta de agendas de realización | 12/11 | 17/11 | 13/11 | ✅ 18/11 | +5 días | servidor 1.4.0 | R1 | #181 · correcciones #186 (1.10.1) |
| It12 | CU20 Registro de realización de la prueba | 13/11 | 21/11 | 13/11 | ✅ 23/11 | +10 días | servidor 1.6.0 | R1 | #183 |
| It13 | CU18 Creación de informes de las pruebas | 13/11 | 23/11 | 16/11 | ✅ 23/11 | +7 días | servidor 1.8.0 | **R1** (cierre) | #185 |

**Release 1:** prevista el 16/11 como `v0.1.0`. Se cerró el 27/11 con los 13 CU de esta tabla, pero llevando `develop` directamente a `main` (rama `hotfix/1.13.0`, PR #202) y con la etiqueta `v1.13.0`, que es la versión del servidor y no la del producto. Por indicación de la profesora se rehízo el 30/11/2026 como `release/0.1.0` → `main` (PR #207) con la etiqueta **`v0.1.0`** y su [Release](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v0.1.0); `develop` volvió a recibir la release y pasó a `0.2.0-SNAPSHOT` (PR #209). La etiqueta `v1.13.0` no se borra y se explica en la D-30. Tras el cierre del 27/11, los módulos de `develop` pasaron a `1.14.0-SNAPSHOT` (PR #203). Fechas nuevas de las iteraciones pendientes: [Plan v3](Planificación#10-plan-v3-replanificación-del-30112026).

## Construcción: P1 (It. 14 – 33)

| Iteración | Caso de uso | Inicio previsto | Inicio real | Fin previsto | Fin replanificado (Plan v3) | Fin real | Desviación | Versión del módulo | Release | PR |
|---|---|---|---|---|---|---|---|---|---|---|
| It14 | CU01 Consulta de citas programadas | 16/11 | 07/12 | 16/11 | mar 01/12 | ✅ 08/12 | +22 días | servidor 1.25.0 | R2 (v0.2.0) | #224 |
| It15 | CU02 Confirmación de citas | 16/11 | 08/12 | 17/11 | jue 03/12 | ✅ 09/12 | +22 días | servidor 1.29.0 | R2 en el plan; la v0.2.0 se publicó el 08/12 sin él, así que entra en la siguiente release (`develop` ya está en 0.3.0-SNAPSHOT) | #232 |
| It16 | CU03 Solicitud de cambio de citas | 17/11 | 09/12 | 17/11 | mié 09/12 | 🔍 PR abierto | — | servidor 1.32.0 (reservada) | R2 en el plan; entra en la siguiente release, como el CU02 | #235 |
| It17 | CU04 Solicitud de cancelación de citas | 17/11 | 07/12 | 18/11 | mié 02/12 | ✅ 07/12 | +19 días (+5 sobre el Plan v3) | servidor 1.24.0 | R2 (v0.2.0) | #223 |
| It18 | CU05 Notificaciones y recordatorios | 18/11 | 01/12 | 19/11 | lun 30/11 | ✅ 08/12 | +19 días (+8 sobre el Plan v3) | servidor 1.27.0 | R2 (v0.2.0) | #216 · corrección #226 |
| It19 | CU06 Notificación de disponibilidad de informes | 19/11 | — | 19/11 | jue 10/12 | ⏳ | — | — | R2 | — |
| It20 | CU07 Consulta del historial de pruebas | 19/11 | 07/12 | 20/11 | vie 04/12 | ✅ 07/12 | +17 días (+3 sobre el Plan v3) | servidor 1.23.0 | R2 (v0.2.0) | #222 |
| It21 | CU10 Información sobre pruebas de seguimiento | 20/11 | — | 20/11 | mié 09/12 | ⏳ | — | — | R2 | — |
| It22 | CU12 Prescripción de pruebas de seguimiento | 20/11 | 27/11 | 23/11 | lun 30/11 | ✅ 28/11 | +5 días | servidor 1.14.0 | R2 | #200 |
| It23 | CU13 Citas de seguimiento automáticas | 23/11 | — | 24/11 | vie 04/12 | ⏳ | — | — | R2 | — |
| It24 | CU19 Consulta de informes e imágenes | 24/11 | — | 25/11 | vie 04/12 | ⏳ | — | — | R2 | — |
| It25 | CU21 Registro de incidencias de la prueba | 25/11 | 30/11 | 25/11 | lun 30/11 | 🔍 PR abierto (01/12) | +6 días como mínimo (+1 sobre el Plan v3) | servidor 1.18.0 (en revisión) | R2 | #215 |
| It26 | CU24 Baja de un paciente | 25/11 | 07/12 | 26/11 | vie 11/12 | ✅ 07/12 | +11 días | servidor 1.21.0 | R2 (v0.2.0) | #220 (modelo), #221 |
| It27 | CU26 Cancelación de una cita | 26/11 | 30/11 | 26/11 | lun 30/11 | ✅ 30/11 | +4 días (sin retraso sobre el Plan v3) | servidor 1.16.0 | R2 (v0.2.0) | #208 |
| It28 | CU28 Gestionar la lista de espera | 27/11 | 29/11 | 27/11 | lun 30/11 | ✅ 30/11 | +3 días | servidor 1.15.0 | R2 | #204 |
| It29 | CU29 Prioridades de las citas | 27/11 | — | 30/11 | jue 03/12 | ✅ 3/12 | Sin retraso | servidor 1.19.0 | R2 | #207 |
| It30 | CU30 Huecos en la agenda | 30/11 | — | 30/11 | mié 09/12 | ✅ 09/12 | Sin retraso | servidor 1.31.0 | R2 | #234 |
| It31 | CU31 Informes operativos | 30/11 | 09/12 | 01/12 | mié 09/12 | ✅ 09/12 | +8 días (sin retraso sobre el Plan v3) | servidor 1.30.0 | R2 en el plan; la v0.2.0 se publicó el 08/12 sin él, así que entra en la siguiente release (`develop` ya está en 0.3.0-SNAPSHOT) | #233 |
| It32 | CU34 Auditoría de actividades del sistema | 01/12 | 03/12 | 02/12 | mié 02/12 | ✅ 07/12 | +5 días (+5 sobre el Plan v3) | servidor 1.22.0 | R2 (v0.2.0) | #218 (el #219, duplicado, se cerró sin integrar) |
| It33 | CU36 Integración con sistemas hospitalarios | 02/12 | — | 03/12 | mié 09/12 | ⏳ | — | — | **R2** (cierre) | — |

## Construcción: P2 (It. 34 – 38)

| Iteración | Caso de uso | Inicio previsto | Inicio real | Fin previsto | Fin replanificado (Plan v3) | Fin real | Desviación | Versión del módulo | Release | PR |
|---|---|---|---|---|---|---|---|---|---|---|
| It34 | CU08 Comunicar incidencias | 03/12 | — | 03/12 | lun 14/12 (R3) | ⏳ | — | — | R3 | — |
| It35 | CU09 Encuestas de satisfacción | 03/12 | — | 04/12 | lun 14/12 (R3) | ⏳ | — | — | R3 | — |
| It36 | CU22 Estadísticas de solicitudes del médico | 04/12 | — | 04/12 | lun 14/12 (R3) | ⏳ | — | — | R3 | — |
| It37 | CU37 Estadísticas globales del servicio | 04/12 | — | 07/12 | lun 14/12 (R3) | ⏳ | — | — | R3 | — |
| It38 | CU38 Reportes de uso del sistema | 07/12 | — | 07/12 | lun 14/12 (R3) | ⏳ | — | — | **R3** (cierre) | — |

> Las fechas previstas de las iteraciones pendientes (It14 – It38) son las del plan original. Si dejan de ser viables, las nuevas fechas se deciden en reunión, se registran en `DECISIONS.md` y se publican en una **nueva versión del plan**, sin borrar la original. Desde el 30/11/2026 la columna **Fin replanificado (Plan v3)** recoge las fechas nuevas ([Plan v3](Planificación#10-plan-v3-replanificación-del-30112026), D-31); el fin previsto original no se toca.

## Desviaciones observadas

| Desviación | Datos | Causa | Acción |
|---|---|---|---|
| Las iteraciones empezaron tarde | It1 – It13 empezaron entre **3 y 19 días** después de lo previsto y terminaron entre **5 y 19 días** tarde | Sesgo de optimismo (iteraciones de 0,375 – 1 día con todo el equipo) y reestructuración del proyecto Maven hasta el 09/11 | Motivo de cada retraso: [Acta nº 06](Acta-de-reuniones#acta-de-reunión-nº-06--seguimiento-de-la-release-1-y-registro-de-desviaciones); replanificar It14 – It38 en reunión |
| Release 1 fuera de fecha y mal etiquetada | Prevista 16/11 `v0.1.0`; cerrada 27/11 como `v1.13.0`, de `develop` a `main` sin rama `release` | Se confundió la versión del módulo con la del producto | Rehacer `release/0.1.0` → `main` con etiqueta `v0.1.0`; explicarlo en `DECISIONS.md` |
| Versiones repetidas o saltadas | CU11 y CU25 integraron con 1.1.0; CU33 y CU16 con 1.2.0; CU15 no subió versión; **1.9.0 no se usó** (de 1.8.0 a 1.10.0); 1.13.0 fue la del hotfix | Varias ramas abiertas a la vez subiendo la misma versión | Reservar la versión y el número de decisión al empezar cada CU, como se hizo con la D-21/D-22/D-23 |
| CU que dependen de otros | CU20 y CU35, CU25 y CU26 tocan los mismos ficheros | Modelos compartidos y arranque común | Regla D-15: orden de integración y actualizar con `develop` antes del PR |
| Cambio de tecnología del cliente | De Spring Boot a HTML generado en Java | Decisión D-17 | Actualizado en la Planificación |

### Motivo por iteración (Release 2)

Igual que el registro de la Release 1 del [Acta nº 06](Acta-de-reuniones#acta-de-reunión-nº-06--seguimiento-de-la-release-1-y-registro-de-desviaciones): cada responsable añade la fila de su CU al abrir o integrar su PR, y se recoge en la siguiente acta.

| Iteración | CU | Fin previsto | Fin Plan v3 | Fin real | Desviación | Motivo |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| It25 | CU21 | 25/11 | 30/11 | PR #215 abierto el 30/11, pendiente de integrar | +6 días como mínimo sobre el plan original; +1 sobre el Plan v3 | C4 y orden de trabajo: la misma responsable hizo antes CU17, CU20 y CU18; entre el 28/11 y el 30/11 llevó el hotfix de la Release 1 a `develop` (PR #203) y revisó la memoria del trabajo de teoría. El CU21 empezó el 30/11 (primer commit), el mismo día que el Plan v3 fijó como fin. Del 30/11 al 01/12 el PR pasó varias rondas de revisión (bloqueo compartido con el CU20, coherencia entre cita y solicitud, citas realizadas de días futuros, identificador de envío contra el doble clic) y se cerraron con el equipo las decisiones de la D-35 (gravedad en 4 niveles, 1.000 caracteres, admisión en el CU31). Además hubo que actualizar la rama con `develop` tras integrar el CU13 y pasar de la versión 1.17.0 y la D-34, que ya había usado el CU13, a la 1.18.0 y la D-35. *Confirmado por Carla el 01/12.* |
| It27 | CU26 | 26/11 | 30/11 | ✅ 30/11 | +4 días sobre el plan original; sin retraso sobre el Plan v3 | Arrastre de la Release 1: las iteraciones P0 terminaron entre 5 y 19 días tarde y el CU26 empezó con el Plan v3 ya en marcha. Usa el modelo de citas del CU25 (D-15). Se cerró el día que fijaba el Plan v3. |
| It20 | CU07 | 20/11 | 04/12 | ✅ 07/12 | +17 días sobre el plan original; +3 sobre el Plan v3 | Orden de trabajo del responsable (primero el CU26) y la entrega del trabajo de teoría 2 (Testing). Al abrir el PR coincidió con el CU34 en el número de decisión y en la versión, y hubo que actualizar la rama con `develop` y renumerar a la D-39 y la 1.23.0. |
| It17 | CU04 | 18/11 | 02/12 | ✅ 07/12 | +19 días sobre el plan original; +5 sobre el Plan v3 | Mismos motivos que el CU07, con el que comparte el control de acceso del paciente (los dos empezaron el 07/12). Reutiliza el repositorio de cancelaciones del CU26. Se renumeró a la D-40 y la 1.24.0 tras integrar el CU07. |
| It31 | CU31 | 01/12 | 09/12 | ✅ 09/12 | +8 días sobre el plan original; sin retraso sobre el Plan v3 | Último CU del responsable en el Plan v3. El PR #233 entró en conflicto con el CU02 (#232), integrado justo antes: se actualizó la rama con `develop` (D-45 del CU02 antes que la D-46, versión 1.30.0) y se integró el mismo día. |
| It32 | CU34 | 02/12 | 02/12 | ✅ 07/12 | +5 días sobre el plan original; +5 sobre el Plan v3 | Orden de trabajo del responsable: primero el CU05 (PR #216 abierto el 01/12), así que el CU34 empezó el 03/12, un día después del fin que fijaba el Plan v3. El PR #218 se abrió contra `main` por error y falló la comprobación de origen de Git Flow; se cambió a `develop` y se cerró el #219, que estaba duplicado. Al actualizar la rama con `develop` se numeró con la D-38 y la 1.22.0 que se indicaron en la revisión, sin comprobar que el PR del CU07 ya las tenía reservadas, y hubo que renumerar el CU07 y el CU04 (ver sus filas). Desde entonces el responsable revisa las PR abiertas y anuncia la numeración por el grupo antes de empezar. |
| It18 | CU05 | 19/11 | 30/11 | ✅ 08/12 | +19 días sobre el plan original; +8 sobre el Plan v3 | Arrastre de la Release 1: el CU05 empezó el 01/12, un día después del fin que fijaba el Plan v3. El PR #216 (abierto el 01/12) pasó varias rondas de revisión: actualizar la rama con `develop` y cambiar la versión (la 1.23.0 se la quedó el CU07) y conectar el CU05 con la aplicación web (ruta, enlace en la página de inicio y temporizador). Se integró el 08/12, pero la decisión del CU05 se perdió en la integración, así que se abrió el PR #226 con la D-43 y la 1.27.0 y los cambios pedidos en la revisión: la consulta (GET) ya no marca los recordatorios como leídos, el envío va detrás de `IEnvioNotificaciones` (D-04), el mismo error para una cita inexistente o ajena y un recordatorio nuevo al reprogramar la cita (CU25). Se integró el mismo 08/12, después del CU19 (#227, D-42 y 1.26.0). |
| It26 | CU24 | 26/11 | 11/12 | ✅ 07/12 | +11 días sobre el plan original; sin retraso sobre el Plan v3 | Orden de trabajo del responsable: antes de empezar sus CU de la Release 2 hizo las correcciones que pidió la profesora el 30/11 (rehacer la Release 1 con `release/0.1.0`, registro de desviaciones y Acta nº 06, Plan v3 y D-31, cuentas de los commits con la D-33) y las que señaló la revisión de Carla. El CU24 empezó el 07/12. Cambia el modelo compartido de pacientes (baja lógica), así que según la D-15 fue en un PR propio (#220) antes que el del CU (#221). |
| It14 | CU01 | 16/11 | 01/12 | ✅ 08/12 | +22 días sobre el plan original; +7 sobre el Plan v3 | Mismo orden de trabajo que el CU24, hecho justo después (empezó el 07/12). Es el primer CU del paciente que muestra las citas y el CU02 y el CU03 dependen de él. Se reservaron la D-41 y la 1.25.0 al abrir el PR (#224), que se integró el 08/12 después de actualizar la rama con `develop`. |
| It15 | CU02 | 17/11 | 03/12 | ✅ 09/12 | +22 días sobre el plan original; +6 sobre el Plan v3 | Depende del CU01, así que empezó cuando este estuvo integrado (08/12). Se decidió no añadir un estado `CONFIRMADA` a `EstadoCita`, que habría obligado a cambiar el código de otros seis CU, y guardar las confirmaciones en un registro propio (D-45). |
| It16 | CU03 | 17/11 | 09/12 | PR #235 abierto el 09/12, pendiente de integrar | +22 días como mínimo sobre el plan original; sin retraso sobre el Plan v3 si se integra el 09/12 | Hecho a continuación del CU02. Usa la D-48 y la 1.32.0 porque la D-47 y la 1.31.0 están reservadas para el CU30 (PR #234), abierto antes. |

## Numeración de versiones real

Los módulos empezaron en `1.0.0` en vez de `0.0.0` (ver [Gestión de la Configuración](Gestión-de-la-Configuración), apartado 5). Correspondencia entre lo planificado y lo real tras cada hito:

| Hito | Plan `servidor` / `cliente-web` | Real `servidor` / `cliente-web` | Producto (pom padre) |
|---|---|---|---|
| Inicio (It. 0) | 0.0.0 | 1.0.0 | 0.1.0-SNAPSHOT |
| Release 1 (It. 13) | 0.13.0 | 1.13.0 (en `main`, 27/11) | `v0.1.0` (rehecha el 30/11 desde `release/0.1.0`, PR #207) |
| Tras CU12 y CU28 | — | 1.15.0 (30/11) | 0.2.0-SNAPSHOT tras rehacer la R1 |
