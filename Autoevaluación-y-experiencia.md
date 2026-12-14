# 🪞 Autoevaluación y experiencia

El enunciado pide que **todos los miembros del grupo** incorporen aquí una autoevaluación y una autocrítica de su experiencia en el proyecto. La autocrítica no tiene por qué ser negativa: se trata de identificar si hemos mejorado como ingenieros software.

## Diario del proyecto

Lo más importante que nos ha pasado, por orden, con los errores que nos hicieron cambiar la planificación y lo que aprendimos de GitHub y de Maven.

| Fecha | Qué pasó | Qué cambió o qué aprendimos |
|---|---|---|
| 03/10/2026 | Se crea el repositorio y la primera estructura del proyecto. | Primer contacto con GitHub en equipo: permisos, ramas y *pull requests*. A varios nos costó al principio hasta clonar el proyecto y abrirlo en Visual Studio Code. |
| 26/10/2026 | Planificación inicial en la wiki: casos de uso por prioridad, iteraciones del PUD, responsables y estimación de tiempo y de tokens. | La estimación se hizo pensando en trabajar sin IA, y luego la realidad fue muy distinta, unas veces más rápida y otras mucho más lenta. |
| 09/11/2026 | `pom.xml` padre con los módulos `servidor` y `cliente` (#162) y CI de Maven en GitHub Actions (#165). | Aprendimos a organizar un proyecto Maven multimódulo y a que cada PR pase `mvn verify` en la CI antes de fusionarse. |
| 16/11/2026 | Se integra el primer caso de uso, el CU11 (#168), con la convención de paquetes por actor y funcionalidad y JaCoCo al 75 %. | Quedó fijado el patrón que seguimos en todos los CU: contrato en el servidor, implementación, fábrica con datos de ejemplo, cliente web y pruebas. |
| 17–24/11/2026 | Muchas PR abiertas a la vez: varias subían la misma versión o tocaban el mismo `DECISIONS.md`, y al fusionarlas en otro orden aparecieron saltos de versión y conflictos. | Acordamos reservar en la wiki el número de decisión y de versión antes de abrir cada PR y fusionar en el orden en que se abren. |
| 27/11/2026 | Cerramos la Release 1 integrando `develop` directamente en `main` (#199) y corregimos la versión con un `hotfix/1.13.0` (#202). | Fue nuestro error de Git Flow más importante: a `main` solo debe llegar una rama `release/*` o `hotfix/*`. Además, JaCoCo pasó a hacer fallar el build por debajo del 75 % (#201). |
| 30/11/2026 | Revisión de la profesora: faltaban releases y varios commits no se habían hecho con la cuenta de la UCLM. Rehicimos la entrega con `release/0.1.0` y la etiqueta `v0.1.0` (D-30, #207), creamos el `.mailmap` y publicamos el Plan v3. | Desde entonces todas las subidas a `main` se hacen desde una rama `release`, con su etiqueta, sus notas y su vuelta a `develop`, y el check del repositorio impide hacerlo de otra forma (#206). |
| 08/12/2026 | Release `v0.2.0` (#228) con 13 CU. | Siete CU de la Release 2 no llegaron a tiempo y entraron después en `develop`. |
| 10–11/12/2026 | La profesora aprueba quitar el cliente móvil y hacer un único cliente web adaptable (D-52, RNF-03, #241). Se mide en el navegador a seis anchos. | Cambio de alcance documentado en la planificación sin borrar el plan anterior. Aprendimos a medir un requisito no funcional en lugar de darlo por hecho. |
| 12/12/2026 | La profesora nos indica que deberíamos haber hecho más releases. Publicamos el Plan v4 (D-54) y la `v0.3.0` (#247) con los siete CU que faltaban, el CU22 y el CU08. | Más releases y más pequeñas, y cada CU de la Release 3 lo hace la persona asignada en su issue. |
| 13–14/12/2026 | Se integran el CU38 (#249), el CU37 (#251) y el CU09 (#252), los diagramas de los 38 CU (#250) y la nueva medición del RNF-03. | Con todos los CU integrados preparamos la release de la entrega, `v1.0.0`. |

## Experiencia general del equipo

### Por fases
- **Inicio (It. 0):** 
En esta fase costo principalmente dominar el sistema de GitHub y el control de versiones, también hubo que llegar a un consenso sobre como se organizarían los casos de uso en el futuro y quién haría cada CU, también hizo falta tiempo para dominar la organización en ramas del proyecto.

- **Elaboración (It. 1–5):** 
En esta fase se empezaron a desarrollar los archivos Markdown con contexto para que la IA que implemente el código siguiera siempre las mismas directrices.
Asentamos la línea base de la arquitectura separando `servidor` y `cliente-web` mediante contratos explícitos. También definimos los paquetes compartidos del dominio para que varios casos de uso trabajaran sobre los mismos datos sin duplicar modelos. Lo que más costó fue coordinar las dependencias entre Pull Requests cuando había que modificar un contrato compartido sin pisarnos el trabajo, y documentar a tiempo en `DECISIONS.md`

- **Construcción:**
Hemos ido sufriendo retrasos con respecto a la planificación porque al inicio no teníamos bien decididos los detalles del sistema, también aparecían errores o cosas que estaban incompletas en el código lo que aparte de obligarte a modificar las líneas de código te obligaba a crear nuevos test que cubrieran la parte nueva del sistema. También había por ejemplo restricciones que no se contemplaban en la implementación y que permitían acciones ilegales dentro de la aplicación, eso también había que irlo arreglando y testeando de nuevo.

- **Transición:** 
En esta parte no hemos sufrido muchos problemas, todo ha ido bien con las integraciones a main execepto en la primera release donde por desconocimiento subimos directamente de develop a main sin pasar por una rama release pero fué solucionado a tiempo y a partir de ahí se hizo correctamente siempre 

### Problemas del equipo y cómo los resolvimos
| Problema | Cómo lo resolvimos | Qué haríamos distinto |
| --- | --- | --- |
| Surgió un desfase con las versiones: teníamos dos *pull requests*, cada una con un versionado diferente, que cuando fueron aprobadas descolocaron las versiones provocando saltos en ellas. | Se modificó la versión "al vuelo" directamente en cada rama problemática, pero tardamos demasiado en llegar a un consenso para la modificación de las versiones. Todo esto está reflejado en [DECISIONS.md](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md) **D-24**. | Vamos a tener una visión más clara del versionado e intentaremos que haya un consenso previo para poder solventar estos problemas sin tener que debatir nada. |
| Otro problema estaba relacionado con los conflictos que lanza una *pull request*, ya que teníamos varias abiertas. Si se hubieran mergeado en orden de llegada no habrían surgido conflictos entre ellas, pero al mergear primero las más nuevas comenzaron a salir conflictos por todos lados. | Se resolvió yendo a cada *pull request* no mergeada, bajando los cambios de `develop` a local, fusionando y resolviendo todos los conflictos. | Desde entonces intentamos que las *pull requests* se vayan mergeando a `develop` en el mismo orden en el que se van abriendo. |

## Autoevaluación del grupo

**Nota que creemos que vamos a sacar: 8,5.**

**Por qué.** Hemos implementado los 38 casos de uso del enunciado, cada uno con su parte de servidor y de cliente web, sus pruebas JUnit y una cobertura muy por encima del 75 % que exige el build. Todo el código ha entrado por *pull request* con la CI en verde y la revisión de otro compañero, y las decisiones están documentadas y numeradas en `DECISIONS.md`. Hemos publicado tres releases antes de la entrega siguiendo Git Flow, y hay diagramas de análisis y diseño de todos los CU, casos de prueba en la wiki, actas, planificación con sus replanificaciones y medición de calidad (RNF-03). No ponemos más nota porque la primera entrega a `main` se hizo sin rama `release`, hicimos menos releases de las que debíamos, y varios CU se retrasaron mucho respecto al plan original, lo que nos obligó a replanificar dos veces (Plan v3 y Plan v4).

**Traza de un requisito: RF20 (registro de la realización de la prueba).**

| Paso | Dónde | Qué hay |
|---|---|---|
| Requisito | [Requisitos y casos de uso](Requisitos-y-Casos-de-uso) | RF20 → CU20, actor médico |
| Planificación | [Planificación](Planificación) y [Iteraciones (PUD)](Iteraciones-(PUD)) | Iteración It12, Release 1, responsable Carla; fin real el 23/11, con su desviación registrada |
| Issues | [#32](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/32), con las sub-issues de cliente [#115](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/115) y de servidor [#116](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/116) | Contrato, criterios de aceptación y casillas RADIT |
| Análisis y diseño | **D-20** en `DECISIONS.md` y [diagramas del CU20](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/docs/diagramas/README.md) | Reglas del registro y clases y secuencias de análisis y diseño |
| Implementación | Rama `feature/CU20` y PR [#183](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/183) (`servidor` 1.6.0) | `IRegistroRealizacionService`, `RegistroRealizacionServiceImpl`, su cliente web y su decorador de auditoría (CU35) |
| Pruebas | `RegistroRealizacionServiceTest` y [Casos de prueba](Casos-de-prueba#cu20--registro-de-realización-de-la-prueba) | Clases de equivalencia, valores límite y errores de cada criterio; correcciones tras la revisión en el PR #186 |
| Release | [`v0.1.0`](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v0.1.0) (30/11/2026, PR #207) | El CU20 aparece en las notas de la release con su PR y su versión |

---
## Autoevaluación individual

Guía para cada apartado:
1. **Qué he hecho:** CU, issues y PR propios, rol en el equipo.
2. **Qué he aprendido:** PUD, Git Flow, Maven, pruebas, diseño de contratos…
3. **Uso de la IA:** en qué me ha ayudado, qué he tenido que corregir o rechazar y cómo lo he revisado.
4. **Problemas y cómo los resolví.**
5. **Autocrítica:** qué haría mejor, y si creo que he mejorado como ingeniero software.
6. **Valoración del proyecto** (cómo lo veo en general).

### Diego Pérez — Coordinador

**Qué he hecho.** Como coordinador he llevado el seguimiento del proyecto y de la wiki, y he sido el responsable de siete casos de uso, cada uno con su parte de servidor y de cliente web: CU32 (#188), CU23 (#192; el primer PR, #180, se cerró sin integrar y hubo que rehacerlo), CU24 (#220 con el cambio del modelo compartido de pacientes y #221 con el caso de uso), CU01 (#224), CU02 (#232), CU03 (#235) y CU09 (#252), que pasó de Ángel a mí en el acta nº 07. Después de la revisión de la profesora del 30/11 me encargué de las correcciones de coordinación: la vuelta de la `v0.1.0` a `develop`, el registro de desviaciones y el acta nº 06, el Plan v3 (D-31) y la correspondencia de las cuentas de los commits con el `.mailmap` (D-33) (#209, #210 y #213). También he mantenido coherentes la wiki y las issues de mis casos de uso (Iteraciones, Decisiones, Casos de prueba y tablero).

---

**Qué he aprendido.** Al principio me costó coger el ritmo y entender cómo encajaba todo: las ramas, las versiones, las decisiones, las issues y la wiki. Poco a poco lo fui pillando, hasta que al final seguía el mismo proceso en cada caso de uso casi de forma automática: reservar el número de decisión y la versión, crear la rama `feature` desde `develop`, implementar el servidor y el cliente con sus pruebas, pasar `mvn clean verify`, abrir el PR con la plantilla y, al integrarlo, actualizar la wiki y el tablero. He aprendido Git Flow de verdad (cada caso de uso en su rama y su PR, a `main` solo desde `release` o `hotfix`), el versionado MINOR por caso de uso, a trabajar con un proyecto Maven multimódulo y a diseñar las pruebas con clases de equivalencia, valores límite y conjetura de errores. También he entendido por qué un cambio en un modelo compartido va en su propio PR (D-15) y por qué conviene no tocar el código de los demás si se puede evitar.

---

**Uso de la IA.** He usado Claude Code para implementar los casos de uso, sus pruebas y la documentación. Mi forma de trabajar ha sido revisar todo antes de hacer el commit y pedirle que consultara antes de decidir nada que no fuera suyo. Le he tenido que corregir y frenar varias veces: no dejé que añadiera un estado nuevo a `EstadoCita` en el CU02, porque obligaba a cambiar el código de seis casos de uso de mis compañeros, y lo resolvimos con un registro propio de confirmaciones; decidí yo el alcance del CU03 (solo la parte del paciente); y, tras la revisión de Carla, aprendí a no dar por confirmado en el acta nada que el equipo no hubiera confirmado.

---

**Problemas y cómo los resolví.** Los problemas más repetidos fueron los conflictos entre PR abiertos a la vez y la numeración de decisiones y versiones. En el CU03 el PR entró en conflicto con el CU30, que se integró antes, y lo entregué un día tarde: lo resolví trayendo `develop` a mi rama y reordenando las decisiones. Para evitarlo empecé a reservar la decisión y la versión en la wiki al empezar cada caso de uso. También hubo un caso en el que mis datos de ejemplo ocupaban el mismo hueco que los de otro caso de uso y rompían su test; lo arreglé cambiando mis datos, sin tocar su test.

---

**Autocrítica.** Empecé despacio y mis casos de uso de la Release 2 terminaron tarde respecto al plan original, en parte porque antes dediqué tiempo a las correcciones de coordinación que pidió la profesora. Como coordinador debería haber organizado antes la numeración y el orden de integración de los PR, en vez de ir resolviendo los conflictos cuando aparecían. Aun así, creo que sí he mejorado como ingeniero del software: ahora entiendo para qué sirve planificar, documentar las decisiones y que cada cambio pase pruebas y la revisión de otra persona antes de entrar.

---

**Nota individual que creo que merezco: 8,5.** He terminado mis siete casos de uso con sus pruebas, he asumido el caso de uso que se reasignó en la última semana y me he encargado de las correcciones de coordinación del 30/11. No me pongo más porque al principio me costó arrancar y varios de mis casos de uso terminaron tarde.

---

**Valoración del proyecto.** El proyecto me parece muy completo: están implementados todos los casos de uso con sus pruebas y hay trazabilidad desde el requisito y la issue hasta el PR, la versión y la release. Ha sido exigente por la cantidad de casos de uso y por coordinar a seis personas, pero es el trabajo en el que más he aprendido cómo funciona un equipo de desarrollo real.

### Pablo Santillana — Secretario

**Qué he hecho.** Me he encargado de siete casos de uso, cada uno con su parte de servidor, su cliente web y sus pruebas:
- CU16, gestión de agendas de realización (#174, 17/11).
- CU35, auditoría de accesos a datos clínicos (#184, 23/11), con los decoradores que dejan la traza de los demás casos de uso.
- CU26, cancelación de una cita (#208, 30/11).
- CU07, historial de pruebas del paciente (#222, 07/12).
- CU04, solicitud de cancelación por el paciente (#223, 07/12).
- CU31, informes operativos (#233, 09/12).
- CU38, reportes de uso del sistema con descarga en CSV y PDF (#249, 13/12). En el mismo PR corregí el filtro de incidencias del CU31 que salió en la revisión.

Al principio redacté las issues del bloque de estadísticas y auditoría (RF22, RF31, RF34, RF35, RF37 y RF38). Como secretario he redactado y publicado las actas nº 01 a 05 y la nº 07, y he llevado buena parte de la wiki:
- la fila de cada CU en Iteraciones, con su desviación y su motivo;
- las tablas de casos de prueba de mis siete CU;
- las decisiones en la página de Decisiones y la reserva de números antes de cada PR.

También he revisado PR de compañeros, como el #212 y el #251 del CU37. En el #251 subí yo las correcciones de la revisión: el `.gitignore`, la dependencia con el CU38 y la D-56.

---

**Qué he aprendido.** Lo que más me ha servido es entender el flujo completo de un caso de uso en un equipo: reservar la decisión y la versión, crear la rama desde `develop`, abrir el PR con su descripción y sus `Closes`, esperar a la CI y a la revisión, y después cerrar la documentación (issue con su versión, iteración, casos de prueba y horas). He aprendido a resolver conflictos trayendo `develop` a mi rama cuando otro PR se fusionaba antes que el mío, como pasó con el CU07 y el CU04 frente al CU34 y con el CU31 frente al CU02. También he aprendido a diseñar contratos entre servidor y cliente reutilizando modelos compartidos sin romper los de otros. Por ejemplo, el CU38 lee los registros del CU34 y del CU35 sin tener datos propios. En pruebas, he aprendido a escribir las tablas de clases de equivalencia, valores límite y conjetura de errores a partir de los tests reales, y no al revés.

---

**Uso de la IA.** He usado Claude Code para implementar mis casos de uso y sus pruebas, para preparar las actas a partir del historial del repositorio y para las tablas de casos de prueba. También lo he usado para revisar lo que me pasaban los compañeros antes de publicarlo. Por ejemplo, el borrador del acta nº 07 traía cosas del trabajo de teoría y PR que no estaban bien, y se corrigieron antes de subirla. Lo que he intentado es no aceptar nada sin comprobarlo contra GitHub: qué PR estaban realmente fusionados, qué tests existían o qué versión tocaba. He tenido que corregir o rechazar cosas, como una descripción de PR que daba por hecha una prueba manual que yo no había hecho, o datos de un acta que no coincidían con el repositorio.

---

**Problemas y cómo los resolví.** Mis primeros casos de uso se retrasaron respecto al plan original, el CU35 bastante (+18 días), y el CU04 y el CU07 se me juntaron con el trabajo de teoría de Testing. Lo resolví con el Plan v3 y dejando registrado el motivo de cada retraso en Iteraciones y en las actas. Otro problema fue que no tenía Maven instalado en mi ordenador, así que dependía de la integración continua para saber si el build pasaba. Por eso revisaba siempre que el PR saliera en verde antes de pedir la revisión.

---

**Autocrítica.** Debería haber empezado antes los casos de uso de la Release 2 y no dejar que se me acumularan con las entregas de otras asignaturas. También debería haber revisado antes la coherencia entre el plan, las issues y las actas: algunas cosas, como los responsables de la tabla de requisitos o las casillas RADIT de las issues, se corrigieron al final. Buena parte del código la generó la IA y mi trabajo fue sobre todo dirigirla, revisarla y comprobarla. Aun así, creo que sí he mejorado como ingeniero del software: ahora entiendo por qué se planifica, se documenta cada decisión y nada entra en `develop` sin pruebas y sin revisión.

---

**Nota individual que creo que merezco: 8,5.** He terminado mis siete casos de uso con sus pruebas, he cumplido como secretario con las actas y he mantenido al día la parte de la wiki que me tocaba, además de revisar el trabajo de compañeros. No me pongo más por los retrasos de mis primeros CU y porque parte de la documentación de mis issues se completó al final.

---

**Valoración del proyecto.** Lo veo completo y bien trazado, desde el requisito hasta la release. Lo más difícil ha sido coordinarnos seis personas con tantos PR a la vez, y lo que más me llevo es haber trabajado como en un equipo real, con revisiones, releases y documentación viva.

### Óscar — Experto en Git
Mi rol en el equipo ha sido el de Experto en Git. Me encargué del diseño de ramas y de las releases: abrí `release/0.1.0`, `release/0.2.0` y `release/0.3.0` (#207, #225, #247) y la vuelta a `develop` (#248), y dejé escritos el criterio de ramas y versiones (D-29, D-30), la plantilla de *pull request* y el check que impide llegar a `main` desde una rama que no sea `release/*` o `hotfix/*` (#206).
Casos de uso: CU10 (#229), CU11 (#168 y refactor #173), CU12 (#200), CU13 (#214), CU14 (#182) y CU22 (#240), cada uno con su parte de servidor y de cliente web.
En la estructura del proyecto monté el pom padre con los módulos `servidor` y `cliente` (#162), el workflow de CI de Maven (#165), los módulos `cliente-web` y `cliente-movil` (#154, #169) y JaCoCo con cobertura mínima del 75 % (#173). Definí también la estrategia del cliente web y su esqueleto común (#178, #179, D-17). En documentación, hice los diagramas de análisis y diseño de los 38 CU con Visual Paradigm (#239, #246, #250), la página de calidad ISO 25010 y el borrador de iteraciones (PUD).
Además he ayudado a los compañeros cuando tenían dudas sobre cómo subir a `main`. En la primera entrega cometimos dos fallos: subimos de `develop` a `main` sin pasar por una rama `release`, y subimos a `main` muy pocas veces, solo al terminar los casos de uso de cada prioridad, cuando lo correcto era subir cada vez que se añadía una funcionalidad nueva. Me encargué de que el equipo entendiera esos errores y, a partir de ahí, se subió a `main` mucho más a menudo y siempre desde una rama `release`.

---

Gracias a esta responsabilidad sobre el diseño de ramas he entendido con claridad qué es y para qué sirve cada tipo de rama (`feature`, `develop`, `release`, `hotfix`, `main`) y cuándo hay que pasar de unas a otras. También he aprendido a organizar un proyecto Maven multimódulo, a mantener una cobertura mínima de pruebas unitarias y a trabajar con contratos explícitos entre servidor y cliente.

---

La IA ha sido fundamental en la generación de código, con las personas supervisándolo, y también ha ayudado bastante en los diagramas y la documentación. Eso nos ha permitido centrarnos en seguir la planificación y en comprobar que el código y la documentación generados eran de calidad.
Los problemas que tuvimos son los ya descritos arriba: las dos subidas erróneas a `main` en la primera entrega, que se corrigieron a tiempo, y los de versionado y conflictos entre *pull requests*.

---

Como ingeniero, he entendido bien los pasos que debe seguir un equipo para llevar a cabo un proyecto. Sobre todo he aprendido que no se trata solo de generar código, sino de construir a su alrededor un sistema útil y funcional, y de coordinarse con un equipo grande.
Del resultado final me gusta el producto, pero lo que más me gusta es la wiki: cogimos ideas y referencias de los trabajos anteriores mejor valorados y quisimos añadir fotos y referencias y mantener una documentación cuidada. En general, estoy muy satisfecho con el trabajo del equipo.

---

**Nota que me pongo: 8,5 / 10.** He cumplido con mis seis casos de uso (servidor y cliente web), con la estructura Maven, las releases y los diagramas y la documentación que me tocaban, y he ayudado al equipo a entender Git Flow. No me pongo más porque, siendo el experto en Git, los dos fallos de la primera entrega (subir de `develop` a `main` sin `release` y subir poco a `main`) eran de mi área y debí evitarlos desde el principio, no corregirlos después. Además, buena parte del código la generó la IA y mi aportación fue sobre todo supervisarlo.

### Carla — Experta en Maven

**Qué he hecho.** Me he encargado de siete casos de uso: CU17 (#181), CU20 (#183), CU18 (#185), CU21 (#215), CU19 (#227), CU06 (#237) y CU08 (#243 y la corrección #244), además de las correcciones del CU17 y el CU20 tras la revisión (#186). Como experta en Maven configuré JaCoCo para que el build falle si la cobertura baja del 75 % (#201) e hice el hotfix `1.13.0` con su vuelta a `develop` (#202 y #203). También preparé la release `v0.2.0` (#228) y su vuelta a `develop` (#230), el cliente web adaptable con la retirada del cliente móvil (RNF-03, D-52, #241 y #242), la D-54 con el Plan v4 (#245) y el cierre de decisiones pendientes (#197). Al principio del proyecto hice la página de Planificación de la wiki y después el Excel de horas por caso de uso. He revisado unas veinte PR de mis compañeros.

---

**Qué he aprendido.** Empecé muy perdida. Cuando hubo que ponerse con el código no sabía ni abrir el proyecto en Visual Studio Code ni hacer una pull request, y al principio no entendía cosas como qué significa `-SNAPSHOT` en el `pom.xml` o por qué hay que subir la versión en cada caso de uso. Poco a poco he ido entendiendo Git Flow de verdad: que cada caso de uso va en su rama y en su propia PR aunque sea un arreglo, que a `main` solo llega lo que pasa por una rama `release` o `hotfix`, cuándo se cierra un hotfix y cómo se devuelve a `develop`, y que los commits tienen que ir con la cuenta de la universidad. Con Maven he aprendido a leer y tocar el `pom.xml` padre y el de cada módulo, a usar `mvn clean verify` antes de subir nada y a configurar Surefire y JaCoCo. Al final del proyecto hacía yo sola cosas que al principio me parecían imposibles, como preparar la release `v0.2.0` o revisar la PR de un compañero y decirle exactamente qué le faltaba.

---

**Uso de la IA.** He usado Claude Code para implementar mis casos de uso, sus pruebas y la documentación, y GitHub Copilot como segunda opinión para revisar las PR. Lo que me ha funcionado ha sido no aceptar nada sin entenderlo: le pedía que me explicara cada cambio, que me lo abriera en Visual Studio Code para revisarlo antes de hacer el commit y que lo comprobara contra el enunciado, la teoría y lo que ya había en el repositorio, sin inventarse nada. Muchas veces pasaba las observaciones de Copilot a Claude y al revés, y así salieron correcciones de concurrencia y de coherencia de estados en el CU18, el CU20 y el CU21. También he tenido que frenarla o corregirla: por ejemplo, no dejé que creara mi rama a partir de la de un compañero en vez de desde `develop`, rehíce las estimaciones de horas porque las primeras no eran realistas y le pedí comprobar si de verdad hacía falta el cliente móvil, lo que acabó en la D-52.

---

**Problemas y cómo los resolví.** Lo que más me costó fueron las versiones y los conflictos entre PR. Varias veces dos PR abiertas a la vez subían la misma versión o tocaban el mismo `DECISIONS.md`, y había que acordar el orden de fusión, traer `develop` a la rama y resolver los conflictos sin perder lo del otro. También tuve dudas sobre qué podía arreglar yo de otros casos de uso y qué tenía que pedir a su responsable; lo resolví hablándolo con el equipo y apuntándolo en `DECISIONS.md` y en las actas. Al principio mezclé en una sola PR arreglos de varios casos de uso y mis compañeros me dijeron que debía ir uno por PR; desde entonces lo he hecho así.

---

**Autocrítica.** Al principio dependía mucho de preguntar cada paso y tardaba más que mis compañeros en los primeros casos de uso, porque necesitaba entender todo antes de subirlo. También me habría venido bien leer el enunciado con más calma antes de algunas decisiones. Aun así, creo que sí he mejorado como ingeniera del software: ahora entiendo para qué sirve tener una planificación y revisarla cuando no se cumple, por qué se documentan las decisiones y por qué cada cambio tiene que estar probado y revisado por otra persona antes de entrar.

---

**Nota individual que creo que merezco: 9.** He terminado mis siete casos de uso con sus pruebas, he asumido tareas de integración del equipo como la release `v0.2.0`, el hotfix `1.13.0`, el cliente web adaptable (RNF-03) y su medición, y he revisado y ayudado a corregir mucho trabajo de mis compañeros, sobre todo en los últimos días antes de la entrega. Mis primeros casos de uso tuvieron retrasos y necesitaron correcciones, pero la mejora desde entonces ha sido muy grande y creo que se ve en el trabajo de las últimas semanas.

---

**Valoración del proyecto.** Lo veo bastante completo: los casos de uso están implementados con sus pruebas, hay trazabilidad desde el requisito hasta la release y hemos ido corrigiendo lo que nos indicaba la profesora. Ha sido un proyecto exigente por la cantidad de casos de uso y la coordinación entre seis personas, pero es el que más me ha enseñado sobre cómo se trabaja en un equipo de desarrollo real.

### Pablo Menchén — Experto en Programación
Yo me he encargado de los casos de uso: CU30 (#234 y fix #236), CU37 (#251), CU28 (#204), CU29 (#217), CU25 (#170 y fix 193) y CU27 (#189 y fix #196)
También estuve junto con Oscar retocando la estructura maven del sistema y los archivo pom.xml en los inicios del proyecto.

---

De todas las cosas que he aprendido haciendo este trabajo, la que considero mas importante es el uso de gitflow y todo el ecosistema de git en general ya que hasta el momento apenas lo había utilizado de forma muy básica y ahora estoy totalmente familiarizado con todas las funcionalidades de git; el control de versiones, la gestión de un proyecto y las ramas.
También he aprendido como funciona Maven y un archivo pom.xlm, dos cosas aunque no eran totalmente desconocidas había obviado completamente en todos los proyectos anteriores a este. 

---

La IA ha ayudado fundamentalmente en la implementación y ha sido de gran ayuda en algunas decisiones como el tipo de comunicación que habría entre el cliente y el servidor. En este proyecto he terminado de aprender a usarla como un agente independiente y no solamente contenida en un sistema de chat.
En lo que respecta a en que he mejorado como ingeniero del software, he entendido porque las metodologías de desarrollo como PUD son necesarias para poder construir un sistema sobre todo entre varias personas. He aprendido a valorar el hecho de tener una planificación, unas fases que seguir para implementar una nueva funcionalidad.

---

En general veo el proyecto bastante bien, creo que todos nos hemos esforzado para cubrir todos los requisitos del problema, las cosas que no se consideraban en el enunciado y los problemas que iban surgiendo

### Ángel — Experto en Inteligencia Artificial

**Qué he hecho.** Me he encargado de cinco casos de uso, cada uno con su parte de servidor, su cliente web y sus pruebas:
- CU33, gestión de roles y permisos (#177, 17/11). El primer PR (#175) lo cerré sin integrar y lo rehíce.
- CU15, consulta de solicitudes de pruebas por el médico (#190, 25/11), con la corrección #198 para usar el modelo común de solicitudes (D-10).
- CU34, auditoría de actividades del sistema (#218, 07/12), con su propio registro de eventos, separado de la auditoría clínica del CU35.
- CU05, notificaciones y recordatorios de citas (#216, 08/12). En la corrección #226 recuperé su decisión (D-43), que se había perdido al integrarlo, y apliqué lo que salió en la revisión.
- CU36, integración con los sistemas hospitalarios (#238, 11/12). Configura las conexiones con el SSO, la HCE, Admisión y el RIS/PACS, avisa de los fallos de conexión y los deja en la auditoría del CU34. Además, implementa el `IRisPacs` que dejó preparado el CU19.

En la wiki he hecho:
- la fila de cada uno de mis CU en Iteraciones, con su desviación y su motivo;
- las tablas de casos de prueba de mis cinco CU;
- mis decisiones (D-27, D-38, D-43 y D-50) en la página de Decisiones, con la reserva de números antes de cada PR;
- la página de la Parte Testing.

Al empezar el proyecto también redacté las notas de las primeras reuniones.

---

**Qué he aprendido.** Lo que más me ha servido es entender cómo se trabaja con Git Flow en un equipo: cada caso de uso en su rama desde `develop`, su PR con la plantilla y sus `Closes`, la CI en verde y la revisión de un compañero antes de entrar. He aprendido a resolver conflictos trayendo `develop` a mi rama cuando otros PR se integraban antes. Con el CU36 tuve que hacerlo con el CU03, el CU06 y el cliente web adaptable, sin quitar nada de lo suyo. También he aprendido a conectar mi caso de uso con el de otro a través de su interfaz sin cambiar su lógica: el CU36 usa el mismo contrato del RIS/PACS que el CU19. En pruebas, he aprendido a diseñar los casos con clases de equivalencia, valores límite y conjetura de errores y a que cada fila de la tabla apunte a un test real.

---

**Uso de la IA.** He usado Claude Code para generar el código de mis casos de uso, tanto del servidor como del cliente web, y sus pruebas, además de la documentación (`DECISIONS.md` y los README) y las tablas de casos de prueba de la wiki. Lo que mejor me ha funcionado ha sido pedirle que siguiera el estilo de lo que ya habían hecho mis compañeros y que me enseñara qué ficheros cambiaba y el resultado de `mvn clean verify` antes de subir nada. También he tenido que frenarla y corregirla:
- En el CU36 tocó una línea de la fábrica del CU19. No la subí hasta hablarlo con Carla, y además pidió que se corrigiera un comentario.
- En el CU34 se usó la numeración que nos indicaron en la revisión sin comprobar las PR abiertas.
- En los commits se ponía como coautora, y le pedí que no lo hiciera.

---

**Problemas y cómo los resolví.** El mayor problema fue la numeración del CU34. Al actualizar la rama usé la D-38 y la 1.22.0 sin ver que el PR del CU07 ya las tenía, y hubo que renumerar el CU07 y el CU04. Además, abrí el PR contra `main` por error, falló el check de Git Flow y tuve que cambiarlo a `develop` y cerrar el duplicado (#219). Desde entonces reviso las PR abiertas y anuncio por el grupo la decisión y la versión antes de empezar, como hice con la D-50 del CU36. En el CU05, la decisión se perdió al resolver conflictos y la recuperé en un PR de corrección. También hubo un error en la planificación: el CU09 aparecía a mi nombre y al final lo hizo Diego.

---

**Autocrítica.** Mis primeros casos de uso llegaron tarde. El CU33 (+14 días) y el CU15 (+13) se retrasaron en parte por causas de todo el equipo, la estructura Maven y la estrategia del cliente, pero en la Release 2 empecé el CU34 y el CU05 más tarde de lo planificado. Debería haber comprobado la numeración y las PR abiertas desde el principio, no después de que chocara el CU34. Buena parte del código la generó la IA y mi trabajo fue sobre todo dirigirla, revisarla y comprobarla. Aun así, creo que sí he mejorado como ingeniero del software: ahora entiendo por qué se reserva cada número, se documenta cada decisión y nada entra en `develop` sin pruebas y sin revisión.

---

**Nota individual que creo que merezco: 9.** Creo que he trabajado bien: he terminado mis cinco casos de uso con sus pruebas, su documentación y su parte de la wiki, y el CU36 conecta con el trabajo de otros sin romperlo. He tenido algunos retrasos, pero he ido corrigiendo lo que me indicaban mis compañeros y la profesora, y desde el CU34 he cambiado mi forma de trabajar para no volver a chocar con los demás.

---

**Valoración del proyecto.** Lo veo completo y bien trazado, desde el requisito hasta la release. Lo más difícil ha sido coordinarnos con tantos PR abiertos a la vez, y lo que más me llevo es haber trabajado como en un equipo de desarrollo real, con revisiones, releases y documentación al día.

---
## Evaluación de la asignatura

**Lo que más nos ha gustado** es haber hecho un proyecto parecido a uno real: un equipo de seis personas, Git Flow con releases y hotfix, integración continua, revisión de código y documentación viva en la wiki. Hemos entendido para qué sirven el PUD, la planificación y el control de versiones porque hemos sufrido lo que pasa cuando no se siguen. También nos ha gustado poder usar la IA como herramienta de trabajo, explicando cómo la usábamos y revisando lo que generaba.

**Lo que menos nos ha gustado** es la carga de trabajo de las últimas semanas, con muchas entregas de distintas asignaturas coincidiendo en las mismas fechas, y que al principio costara entender qué se esperaba exactamente en cada entrega (releases, qué va en la wiki, qué va en las actas).

**Lo que cambiaríamos:** una sesión al principio dedicada solo a Git y GitHub en equipo (ramas, *pull requests*, conflictos y releases) y un ejemplo de release y de wiki bien hechas desde el primer día. Las revisiones de la profesora durante el proyecto nos han ayudado mucho; nos habría venido bien tenerlas antes.

---
## Consejos para los alumnos del año que viene

1. Aprended Git y GitHub antes de escribir código: ramas, *pull requests*, conflictos y cómo se sube a `main` con una rama `release`.
2. Haced releases pequeñas y a menudo, no una al final de cada prioridad.
3. Configurad desde el principio los commits con la cuenta de la universidad.
4. Reservad el número de versión y de decisión antes de abrir cada PR, y fusionad en el orden en que se abren.
5. Documentad cada decisión en `DECISIONS.md` en el mismo PR que la aplica, y mantened la wiki al día a la vez que el código.
6. Si usáis IA, no subáis nada que no entendáis: pedidle que os explique cada cambio, revisadlo y contrastadlo con el enunciado y la teoría.
7. Revisad las PR de los compañeros en serio, probándolas en local con `mvn clean verify`.
8. Cuando la planificación no se cumpla, replanificad pronto y dejad registrado por qué, sin borrar el plan anterior.
