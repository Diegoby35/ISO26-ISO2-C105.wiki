# Uso de la Inteligencia Artificial

En este proyecto la Inteligencia Artificial se ha integrado como una **herramienta de ejecución controlada**, utilizada principalmente para implementar el código fuente, generar la estructura de paquetes y redactar las baterías de pruebas unitarias.

Siguiendo la filosofía metodológica de la asignatura (*"el ingeniero diseña las interfaces y contratos; la IA implementa los contratos"*), **se ha prohibido explícitamente el *vibe coding***: ningún agente tiene libertad para tomar decisiones arquitectónicas por omisión ni para generar código sin una especificación previa y una revisión humana posterior.

---

## 1. Control Arquitectónico y Mantenibilidad

Para evitar que los distintos agentes utilizados por los miembros del equipo generaran soluciones heterogéneas o incompatibles entre sí, se establecieron tres restricciones obligatorias antes de escribir cualquier línea de código:

* **Estructura de paquetes predefinida:** La organización modular y la jerarquía de paquetes que genera la IA están totalmente condicionadas por las especificaciones de `GUIA_DESARROLLO_CU.md` (lectura obligatoria antes de iniciar cualquier caso de uso), evitando tanto la duplicación de entidades de dominio como la creación de paquetes acoplados a identificadores de casos de uso.
* **Convenciones estrictas de nombrado:** El agente no decide libremente el nombre de las clases, interfaces o DTO; debe ajustarse a los patrones de nomenclatura fijados en `GUIA_DESARROLLO_CU.md` (`I*Service`, `*ServiceImpl`, `Datos*`, `Resultado*`, `*Controlador`, `*Http`, `Vista*Html`, entre otros).
* **Flujo de comunicación estandarizado:** La conexión entre la capa cliente y el servidor no queda a criterio del modelo. Si cada agente hubiera resuelto esa comunicación de forma distinta, la mantenibilidad del sistema habría sido inviable. Por ello, todo agente debe consultar y respetar el flujo de datos y desacoplamiento por interfaces definido en `AGENTS.md`.

---

## 2. Documentación de Contexto para Agentes de IA

Para que los agentes trabajen con precisión, respeten la arquitectura del sistema y consuman únicamente los tokens estrictamente necesarios, el repositorio incorpora cuatro archivos Markdown especializados:

### [`CLAUDE.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/INSTRUCTIONS_AI/CLAUDE.md) — Gobernanza, Metodología y Control de Calidad
* **Qué es:** El documento raíz de directrices globales, flujo de trabajo en Git y reglas de gobernanza para los agentes de IA.
* **Por qué es importante:** Delimita la frontera entre el trabajo del ingeniero humano y el del agente, asegurando que toda decisión de diseño pase por revisión humana y quede trazada en el repositorio.
* **Finalidad:**
  * Imponer el flujo de ramas **Git Flow** (`feature/CUxx-*` a partir de `develop`, prohibiendo commits directos en `main` o `develop`) y el **Versionado Semántico** por módulo (decisión `D-30`).
  * Exigir el cumplimiento de las normas de pruebas (JUnit 6 puro sin Mockito y cobertura mínima del 75 % en JaCoCo).
  * Garantizar la trazabilidad en *commits* y *Pull Requests* (identificando qué parte generó la IA y qué validó el equipo) y velar por la seguridad clínica (sin datos personales reales ni credenciales).

### [`AGENTS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/INSTRUCTIONS_AI/AGENTS.md) — Arquitectura del Sistema, Flujo de Datos y Ahorro de Tokens
* **Qué es:** La guía de navegación arquitectónica y el protocolo operativo de optimización de contexto del proyecto.
* **Por qué es importante:** Proporciona al agente una visión exacta de cómo está construido el sistema y evita que explore carpetas a ciegas o conecte las capas de forma inconsistente entre distintos casos de uso.
* **Finalidad:**
  * Definir el *stack* técnico (Maven multimódulo, Java 21 sin frameworks externos, persistencia hilo-segura en memoria y servidor HTTP embebido) y el mapa de directorios clave.
  * Fijar el **flujo estándar de comunicación** entre `cliente-web` y `servidor` (`HTTP → Controlador → I*Service → ServiceImpl → Repository → VistaHtml`).
  * Establecer el **Protocolo Obligatorio de Ahorro de Tokens**: obliga al agente a consultar `REPO_MAP.md` antes de abrir archivos, realizar lecturas quirúrgicas por rango de líneas (sin leer ficheros completos de más de 150 líneas) e ignorar directorios compilados o generados (`target/`, `.git/`).

### [`GUIA_DESARROLLO_CU.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/INSTRUCTIONS_AI/GUIA_DESARROLLO_CU.md) — Normativa Técnica de Diseño, Implementación y Pruebas
* **Qué es:** El manual técnico detallado que traduce la metodología PUD y las disciplinas RADIT a reglas concretas de programación en Java.
* **Por qué es importante:** Elimina la ambigüedad en el diseño interno de cada funcionalidad, impidiendo que la IA introduzca lógica de negocio en la interfaz web, rompa el encapsulamiento o escriba pruebas informales.
* **Finalidad:**
  * Regular el empaquetado por subsistema (*Clean Packaging*) y las convenciones exactas de nombrado de clases y contratos.
  * Fijar las reglas de negocio del backend (preservación del historial clínico `D-12`, inyección de `java.time.Clock` para determinismo temporal y jerarquía estándar de excepciones: `SecurityException`, `IllegalArgumentException`, `IllegalStateException`).
  * Estandarizar el diseño formal de pruebas unitarias en JUnit 6 (patrón AAA, agrupación con `@Nested`, clases de equivalencia, valores límite y dobles escritos a mano).
  * Especificar la arquitectura del frontend web (separación entre `Respuesta`, `Controlador`, `Http` y `VistaHtml`, traducción uniforme de errores y escapado obligatorio de HTML).

### [`REPO_MAP.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/INSTRUCTIONS_AI/REPO_MAP.md) — Índice Estructural de Símbolos (Grafo de Conocimiento Ligero)
* **Qué es:** Un índice compacto y actualizado del código fuente que actúa como mapa estructural del repositorio, generado localmente mediante un script en Python (`scripts/generate_repo_map.py`) sin coste de tokens de IA.
* **Por qué es importante:** Sin este índice, un agente necesita listar directorios y abrir decenas de archivos completos para entender qué clases y métodos ya existen en el proyecto, disparando el gasto de tokens y el riesgo de duplicar código creado por otros compañeros.
* **Finalidad:**
  * Ofrecer al agente una vista inmediata de todas las clases, interfaces, *records*, *enums*, firmas de métodos y sus números de línea exactos (`Lxx`) agrupados por módulo Maven (`servidor` y `cliente-web`).
  * Permitir que el agente localice en una sola lectura dónde debe integrar un nuevo caso de uso o qué repositorios compartidos debe reutilizar.
  * Mantenerse sincronizado automáticamente en el entorno local de cada desarrollador mediante *Git Hooks* (`post-commit`, `post-merge` y `post-checkout`).

---

## 3. Resumen Comparativo de Artefactos de IA

| Archivo | Rol principal | Qué regula o aporta | Impacto en el desarrollo |
| :--- | :--- | :--- | :--- |
| **`CLAUDE.md`** | Gobernanza y flujo de trabajo | Git Flow, SemVer, trazabilidad de PR, seguridad y prohibición de *vibe coding*. | Garantiza calidad, control humano (*Human-in-the-Loop*) y cumplimiento normativo del repositorio. |
| **`AGENTS.md`** | Arquitectura y ahorro de tokens | Stack técnico, mapa de carpetas, flujo cliente-servidor y reglas de lectura quirúrgica. | Asegura consistencia entre módulos y evita el desperdicio de tokens en exploraciones innecesarias. |
| **`GUIA_DESARROLLO_CU.md`** | Manual técnico PUD / RADIT | Paquetes, naming de clases, reglas de negocio, frontend HTML y pruebas JUnit 6. | Estandariza el diseño interno de todos los casos de uso y facilita alcanzar $\ge 75\%$ de cobertura. |
| **`REPO_MAP.md`** | Índice automático de código | Listado de tipos, firmas de métodos y líneas exactas (`Lxx`) por módulo Maven. | Permite localizar dependencias al instante y reduce drásticamente el consumo de tokens por tarea. |

---

## 4. Flujo de Trabajo Aplicado en Cada Caso de Uso

1. **Contexto y ubicación:** El agente lee `CLAUDE.md`, `AGENTS.md` y `REPO_MAP.md` para situarse en la arquitectura y localizar los contratos existentes sin recorrer todo el árbol de archivos.
2. **Especificación y reglas:** Consulta `GUIA_DESARROLLO_CU.md`, `DECISIONS.md` y `Especificacion_CU.md` para verificar las decisiones vigentes y los criterios de aceptación del caso de uso.
3. **Implementación por capas:** Desarrolla el contrato del servidor (`I*Service`, DTO, `*ServiceImpl`, auditoría), la capa web (`Controlador`, `Http`, `VistaHtml`) y las pruebas unitarias en JUnit 6 siguiendo estrictamente las convenciones establecidas.
4. **Verificación y actualización del mapa:** Se ejecuta `mvn verify` para validar compilación, tests y cobertura JaCoCo ($\ge 75\%$), se regenera `REPO_MAP.md` y un miembro del equipo revisa el código antes de aprobar la *Pull Request* hacia `develop`.