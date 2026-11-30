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

- **Transición:** *(integración final, pruebas, entrega)*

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
*(pendiente)*

### Carla — Experta en Maven
*(pendiente)*

### Pablo Menchén — Experto en Programación
*(pendiente)*

### Ángel — Experto en Inteligencia Artificial
*(pendiente)*
