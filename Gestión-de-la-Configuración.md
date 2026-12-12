# 🌿 Gestión de la Configuración

Cómo controlamos los cambios del proyecto: repositorio, ramas, Pull Requests, integración continua y versiones. Aplica la decisión D-09 y los acuerdos D03 y D04 del [Acta 01](Acta-de-reuniones).

## 1. Elementos de configuración

| Elemento | Dónde está |
|---|---|
| Código fuente (proyecto Maven multimódulo) | `pom.xml` padre, `servidor/`, `cliente/cliente-web/`, `cliente/cliente-movil/` *(el `cliente-movil` se retiró el 11/12/2026, D-52)* |
| Pruebas | `src/test/java` de cada módulo (JUnit Jupiter) |
| Decisiones de diseño y de proceso | [`DECISIONS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md) |
| Guía para implementar un CU | [`GUIA_DESARROLLO_CU.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/GUIA_DESARROLLO_CU.md) |
| Requisitos, CU y tareas | Issues de GitHub (plantilla "Caso de uso", con sub-issues de Cliente y Servidor) y [tablero del proyecto](https://github.com/users/Diegoby35/projects/1) |
| Planificación, actas y documentación | Esta wiki |
| Integración continua | `.github/workflows` (GitHub Actions) |

## 2. Ramas (Git Flow)

| Rama | Uso | Quién escribe |
|---|---|---|
| `main` | Versiones entregadas (releases etiquetadas) | Solo mediante PR desde una rama `release/x.y.z` o `hotfix/x.y.z`, aprobado por otra persona; **nunca** desde `develop` ni desde una `feature/*` (D-30) |
| `release/x.y.z` | Cerrar una versión del producto: sale de `develop`, solo admite correcciones y se fusiona en `main` (etiqueta `vX.Y.Z`) y de vuelta en `develop` | Quien prepara la release, con PR aprobado por otra persona |
| `hotfix/x.y.z` | Corregir una incidencia de una versión **ya entregada**: sale de `main`, sube el PATCH del producto y vuelve a `main` y a `develop`. No sirve para introducir versiones pendientes | Quien corrige la incidencia, con PR aprobado por otra persona |
| `develop` | Integración: siempre compila y pasa las pruebas | Solo mediante PR revisado |
| `feature/CUxx` | Trabajo de un caso de uso (servidor, cliente, pruebas y documentación) | El responsable del CU |
| `feature/<tarea>` | Tareas que no son un CU (estructura Maven, frontend común, documentación…) | Quien la tiene asignada |

**Reglas:**
- Nadie programa directamente en `main` ni en `develop`.
- Cada rama sale de `develop` **actualizado** (`git checkout develop`, `git pull`, `git checkout -b feature/CUxx`).
- No se suben ficheros generados ni copias locales (`target/`, `bin/`, `.zip`…). Se añaden al commit solo las rutas del CU (`git add servidor/src …`), nunca `git add .` a ciegas, y se revisa `git status` antes de cada commit.

## 3. Pull Requests y revisión

1. Al terminar el CU, el responsable abre un **PR hacia `develop`** con la plantilla: `Closes #<issue>`, qué incluye, cómo se ha probado y avisos para los compañeros afectados.
2. **Al menos un compañero debe aprobarlo** antes de integrarlo (regla del repositorio). Si el PR toca código o modelos de otro CU, se pide revisión a su responsable (D-15).
3. La **integración continua** debe estar en verde.
4. Tras el merge, las issues se cierran solas (`Closes`) y pasan a **Done** en el tablero.

**Estados del tablero:** Backlog → Ready → In progress → In review (PR abierto) → Done (integrado en `develop`).

### Casos de uso que dependen de otros (D-15)
- El modelo compartido (`solicitud`, `cita`, `agenda`, `auditoria`…) lo crea el primer CU que lo necesita; los demás lo reutilizan.
- Si dos PR abiertos tocan los mismos ficheros (por ejemplo `AplicacionClienteWeb` o `DECISIONS.md`), se acuerda el orden y **el segundo se actualiza con `develop`** y resuelve los conflictos antes de integrarse.

## 4. Integración continua y calidad

- **GitHub Actions** ejecuta el *workflow* **"Build con Maven"** en cada PR: compila todos los módulos y pasa todas las pruebas.
- **JaCoCo** mide la cobertura de líneas; el umbral acordado es del **75 %**.
- Las pruebas siguen la sección 5 de la guía: JUnit Jupiter, `@Nested` por criterio de aceptación, estructura *Preparar / Ejecutar / Comprobar* y dobles de prueba escritos a mano.

## 5. Versiones (Semantic Versioning)

`MAJOR.MINOR.PATCH`, con dos niveles (ver el apartado 9 de la [Planificación](Planificación)):
- **Producto** (pom padre): `-SNAPSHOT` durante el desarrollo; cada release se etiqueta en `main` (R1 `v0.1.0`, R2 `v0.2.0`, R3 `v0.3.0`) y la entrega final es la **`v1.0.0`**.
- **Módulos** (`servidor`, `cliente-web`, `cliente-movil`): **MINOR** sube al integrar un CU que añade funcionalidad; **PATCH** con correcciones y refactorizaciones sin cambio funcional. *(El `cliente-movil` se retiró el 11/12/2026 con la D-52.)*

| Módulo | Versión en `develop` (10/12/2026) |
|---|---|
| `servidor` | 1.30.0-SNAPSHOT (tras el CU02, 1.29.0, y el CU31, 1.30.0) |
| `cliente-web` | 1.30.0-SNAPSHOT |
| `cliente-movil` | 1.0.0-SNAPSHOT, sin cambios: sigue siendo un esqueleto. Los CU del paciente integrados (CU01, CU02, CU04, CU05, CU07, CU10, CU19) se han hecho en el `cliente-web` (D-17 y D-41); si la parte móvil entra en la `v1.0.0` está pendiente de decidir en reunión **Actualización 11/12/2026:** se decidió no hacerlo (D-52, aprobada por la profesora el 10/12/2026) y el módulo se retiró del repositorio ([PR #241](https://github.com/Diegoby35/ISO26-ISO2-C105/pull/241)). Los CU del paciente se usan desde el móvil con el `cliente-web` adaptable (RNF-03) |

> **A 11/12/2026:** `servidor` 1.34.0-SNAPSHOT y `cliente-web` 1.34.0-SNAPSHOT, tras el CU03 (1.32.0), el CU06 (1.33.0), la D-52 (`cliente-web` 1.33.1) y el CU36 (1.34.0). El reactor ya no tiene el `cliente-movil`.

> **Desviación respecto al plan:** la planificación preveía versiones `0.k.0` (k = nº de CU integrados, MAJOR en 0 hasta la entrega). En la práctica los módulos empezaron en `1.0.0` y suben un MINOR por CU (`1.8.0` el 23/11, tras el CU20, el CU35 y el CU18). **Pendiente del equipo:** mantener la numeración actual y actualizar el plan, o volver a la `0.k.0` en la próxima release.

## 6. Releases

| Release | Iteración | Fecha prevista | Estado |
|---|---|---|---|
| R1 `v0.1.0` | It. 13 | 16/11/2026 | Etiquetada el 30/11/2026 desde `release/0.1.0` (PR #207, D-30): [Release v0.1.0](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v0.1.0). Vuelta a `develop`: PR #209 |
| R2 `v0.2.0` | It. 33 | 03/12/2026 (Plan v3: 11/12/2026) | Etiquetada el 08/12/2026 desde `release/0.2.0` (PR #228): [Release v0.2.0](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v0.2.0), 13 CU, `servidor` y `cliente-web` 1.27.0. Vuelta a `develop`: PR #230 (`0.3.0-SNAPSHOT`) |
| R3 `v0.3.0` | It. 38 | 07/12/2026 (Plan v3: 14/12/2026; Plan v4: 12/12/2026) | Etiquetada el 12/12/2026 desde `release/0.3.0` (PR #247): [Release v0.3.0](https://github.com/Diegoby35/ISO26-ISO2-C105/releases/tag/v0.3.0), 9 CU, `servidor` y `cliente-web` 1.36.0. Vuelta a `develop`: PR #248 (`1.0.0-SNAPSHOT`) |
| Entrega `v1.0.0` | It. N | 15/12/2026 | — |
