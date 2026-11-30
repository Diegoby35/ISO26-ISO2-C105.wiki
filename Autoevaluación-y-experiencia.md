# 🪞 Autoevaluación y experiencia

El enunciado pide que **todos los miembros del grupo** incorporen aquí una autoevaluación y una autocrítica de su experiencia en el proyecto. La autocrítica no tiene por qué ser negativa: se trata de identificar si hemos mejorado como ingenieros software.

## Experiencia general del equipo

### Por fases
- **Inicio (It. 0):** *(qué salió bien y qué costó: requisitos, priorización, Git Flow, wiki…)*
- **Elaboración (It. 1–5):** *(línea base de la arquitectura, modelos compartidos…)*
- **Construcción:** *(ritmo real frente al plan, dependencias entre CU, revisiones de PR…)*
- **Transición:** *(integración final, pruebas, entrega)*

### Problemas del equipo y cómo los resolvimos
| Problema | Cómo lo resolvimos | Qué haríamos distinto |
| --- | --- | --- |
| Surgió un desfase con las versiones: teníamos dos *pull requests*, cada una con un versionado diferente, que cuando fueron aprobadas descolocaron las versiones provocando saltos en ellas. | Se modificó la versión "al vuelo" directamente en cada rama problemática, pero tardamos demasiado en llegar a un consenso para la modificación de las versiones. Todo esto está reflejado en `[DECISIONS.md](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md)` ***D-24***. | Vamos a tener una visión más clara del versionado e intentaremos que haya un consenso previo para poder solventar estos problemas sin tener que debatir nada. |
| Otro problema estaba relacionado con los conflictos que lanza una *pull request*, ya que teníamos varias abiertas. Si se hubieran mergeado en orden de llegada no habrían surgido conflictos entre ellas, pero al mergear primero las más nuevas comenzaron a salir conflictos por todos lados. | Se resolvió yendo a cada *pull request* no mergeada, bajando los cambios de `develop` a local, fusionando y resolviendo todos los conflictos. | Desde entonces intentamos que las *pull requests* se vayan mergeando a `develop` en el mismo orden en el que se van abriendo. |

### Uso de la IA en el proyecto
En este proyecto hemos utilizado la IA básicamente para programar el código y generar los paquetes, esto último es muy importante aclarar que la estructura de paquetes que la IA montaba estaba totalmente condicionada a una serie de especificaciones que de declaran en el archivo `GUIA_DESARROLLO.md` un archivo que el agente de IA debía leer al empezar con la implementación, otra decisión que la IA no tenía permitido tomar libremente es el nombre de las clases el cual también predefinido por unas pautas escritas también en el archivo `GUIA_DESARROLLO.md`, el flujo de comunicación entre el cliente y el servidor tampoco es algo que se deja a criterio del agente de IA ya que si lo hicieramos así, cada agente de cada alumno hubiera hecho esa conexión de una manera diferente lo que sería desastroso a nivel de mantenibilidad por ello, la IA puede consultar cual es el flujo de comunicaciones del archivo ´AGENTS.md´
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
