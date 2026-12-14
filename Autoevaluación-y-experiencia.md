# 🪞 Autoevaluación y experiencia

El enunciado pide que **todos los miembros del grupo** incorporen aquí una autoevaluación y una autocrítica de su experiencia en el proyecto. La autocrítica no tiene por qué ser negativa: se trata de identificar si hemos mejorado como ingenieros software.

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
*(pendiente)*

### Pablo Santillana — Secretario
*(pendiente)*

### Óscar — Experto en Git
Mi rol en el equipo ha sido doble: Experto en Git y Secretario. Como experto en Git me encargué del diseño de ramas y de las releases: abrí `release/0.1.0`, `release/0.2.0` y `release/0.3.0` (#207, #225, #247) y la vuelta a `develop` (#248), y dejé escritos el criterio de ramas y versiones (D-29, D-30), la plantilla de *pull request* y el check que impide llegar a `main` desde una rama que no sea `release/*` o `hotfix/*` (#206).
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

### Carla — Experta en Maven
*(pendiente)*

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
*(pendiente)*
