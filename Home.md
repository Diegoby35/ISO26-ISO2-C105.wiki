# Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica — SESCAM · Grupo C105

Proyecto de **Ingeniería del Software II** (curso 2026/27, ESI - UCLM). Desarrollamos el sistema con el **Proceso Unificado de Desarrollo (PUD)**: dirigido por casos de uso, iterativo e incremental y centrado en la arquitectura, con un caso de uso (CU) por iteración.

> **Entrega del producto:** 15/12/2026 (v1.0.0) · **Repositorio:** [Diegoby35/ISO26-ISO2-C105](https://github.com/Diegoby35/ISO26-ISO2-C105) · **Tablero:** [ISO2-C105 · Radiodiagnóstico SESCAM](https://github.com/users/Diegoby35/projects/1)

## 📂 Contenido de la wiki

| Apartado | Qué contiene |
|---|---|
| 🗺️ [Planificación](Planificación) | Fases e iteraciones del PUD, estimaciones, presupuesto, releases y plan de versiones |
| 🔁 [Iteraciones (PUD)](Iteraciones-(PUD)) | Estado real de cada CU: responsable, issue, rama, PR y fecha de integración |
| 📋 [Requisitos y Casos de uso](Requisitos-y-Casos-de-uso) | Catálogo de los 38 requisitos funcionales y su correspondencia con los CU |
| 🧭 [Decisiones](Decisiones) | Resumen de las decisiones de diseño y de proceso (D-01, D-02…) con enlace a `decisions.md` |
| 🌿 [Gestión de la Configuración](Gestión-de-la-Configuración) | Git Flow, ramas, Pull Requests, integración continua y versionado semántico |
| 📝 [Actas de reuniones](Acta-de-reuniones) | Actas semanales: orden del día, decisiones y tareas con su issue |
| 👥 [Equipo y Roles](Equipo-y-Roles) | Miembros, roles y forma de comunicarnos |
| 🪞 [Autoevaluación y experiencia](Autoevaluación-y-experiencia) | Experiencia del proyecto y autoevaluación y autocrítica de cada miembro |

## 📝 Actas de reunión

| Acta | Fecha | Tema |
|---|---|---|
| [Acta 01](Acta-de-reuniones#acta-de-reunión-nº-01--reunión-de-arranque-y-configuración-de-git) | 06/10/2026 | Arranque y configuración de Git |
| [Acta 02](Acta-de-reuniones#acta-de-reunión-nº-02--priorización-de-casos-de-uso-y-diagrama-global) | 13/10/2026 | Priorización de casos de uso y diagrama global |
| [Acta 03](Acta-de-reuniones#acta-de-reunión-nº-03--reestructuración-cliente-servidor-y-planificación) | 20/10/2026 | Reestructuración cliente-servidor y planificación |
| [Acta 04](Acta-de-reuniones#acta-de-reunión-nº-04--revisión-de-requisitos-replanificación-y-reparto-de-tareas) | 27/10/2026 | Revisión de requisitos, replanificación y reparto de tareas |
| [Acta 05](Acta-de-reuniones#acta-de-reunión-nº-05--arranque-de-programación-y-relaciones-entre-casos-de-uso) | — | Arranque de la programación y relaciones entre casos de uso |

## 📁 Documentos del repositorio

| Documento | Para qué sirve |
|---|---|
| [`decisions.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/decisions.md) | Registro completo de decisiones y supuestos (D-01…) |
| [`GUIA_DESARROLLO_CU.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/GUIA_DESARROLLO_CU.md) | Cómo se implementa un CU: paquetes, excepciones, tests, frontend e instrucciones para la IA |
| [`README.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/README.md) | Descripción del repositorio |
| [`cliente/cliente-web/README.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/cliente/cliente-web/README.md) | Cómo arrancar el cliente web y probar cada CU con los datos de ejemplo |
| Diagramas de Visual Paradigm | *(pendiente de enlazar: subirlos a `docs/` y poner aquí el enlace)* |

## 🛠️ Tecnologías

| Herramienta | Uso |
|---|---|
| Java 21 + Apache Maven (multimódulo) | `servidor`, `cliente/cliente-web` y `cliente/cliente-movil` |
| JUnit Jupiter + JaCoCo | Pruebas unitarias y cobertura mínima del 75 % |
| GitHub (Git Flow, Issues, Projects, Actions, Wiki) | Gestión de la configuración y del trabajo |
| Visual Paradigm 18.0 | Diagramas de casos de uso y modelos |
| VS Code + GitHub Copilot / Claude | Desarrollo asistido por IA (el equipo diseña los contratos; la IA los implementa bajo revisión) |
