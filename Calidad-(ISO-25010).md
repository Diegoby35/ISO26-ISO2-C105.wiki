# ✅ Calidad del producto (ISO/IEC 25010)

Características de calidad que el equipo seleccionó para el sistema y cómo se aseguran. La selección es la de la decisión **D-08 — Calidad y pruebas** de [`DECISIONS.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md): *corrección funcional, seguridad y confidencialidad, mantenibilidad, interoperabilidad, usabilidad y testabilidad*. Aquí se relacionan con el modelo de calidad del producto de la norma ISO/IEC 25010.

> En la revisión de 2023 de la norma, la **usabilidad** pasa a llamarse *capacidad de interacción* y la **portabilidad**, *flexibilidad*. Usamos los nombres de la versión de 2011.

## Características seleccionadas

| Característica ISO 25010 | Subcaracterísticas | Por qué es prioritaria en un sistema de radiodiagnóstico | Cómo se asegura hoy (evidencia) |
|---|---|---|---|
| **Adecuación funcional** | Completitud, **corrección** y pertinencia funcional | Un error en una cita, una prioridad o un informe afecta directamente al paciente | Cada caso de uso tiene criterios de aceptación en su issue y cada uno se prueba con un `@Nested` (casos CE, VL y ERR) ([guía, sección 5](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/GUIA_DESARROLLO_CU.md)). Los PR solo se integran con la CI en verde y con la revisión de un compañero |
| **Seguridad** | **Confidencialidad**, integridad, no repudio, **responsabilidad** y autenticidad | Datos clínicos protegidos (RGPD y normativa sanitaria) | Acceso mínimo por rol (D-05): cada servicio comprueba el rol **antes** que los datos y lanza `SecurityException`. Registro de solo añadir de cada acceso a datos clínicos, incluidos los denegados (D-22, CU35). Las vistas solo reciben los datos que el actor puede ver y escapan todo texto (evita inyección de HTML) |
| **Mantenibilidad** | **Modularidad**, reusabilidad, analizabilidad, modificabilidad y **capacidad de ser probado** (testabilidad) | Proyecto de 38 CU desarrollado por 6 personas en paralelo y con asistencia de IA | Módulos Maven separados (servidor y clientes) y paquetes por actor y funcionalidad. Contratos `I*Service` con DTO inmutables (D-03). Modelos compartidos sin duplicar (D-10, D-15). Reglas y excepciones comunes en la guía. Dependencias inyectadas (repositorios, control de acceso y `Clock`) para probar sin infraestructura. **Cobertura mínima del 75 % por módulo con JaCoCo, obligatoria en la CI** (D-08, 27/11) |
| **Compatibilidad** | Coexistencia e **interoperabilidad** | El sistema debe integrarse con SSO, historia clínica, admisión y RIS/PACS del SESCAM | Las integraciones hospitalarias van detrás de contratos y se simulan (D-04); su implementación está en el CU36 (HL7/FHIR/DICOM). El cliente solo conoce las interfaces del servidor (D-13), así que pasar a REST en la fase 2 no cambia los controladores ni las vistas (D-17) |
| **Usabilidad** | Reconocibilidad, facilidad de aprendizaje, operabilidad, protección frente a errores y **accesibilidad** | Lo usan pacientes, médicos y administrativos sin formación técnica | Menú de inicio por actor. HTML accesible (`lang="es"`, cada campo con su etiqueta, errores con `role="alert"`). Mensajes de error comprensibles para el usuario, que conservan lo que había escrito. Confirmación tras cada acción |

## Características no priorizadas por ahora

| Característica | Motivo | Cuándo se trata |
|---|---|---|
| Eficiencia de desempeño | Los datos están en memoria y la comunicación cliente-servidor es simulada (D-13), así que no hay tiempos reales que medir | Pruebas de carga y rendimiento en la Transición (It. N) |
| Fiabilidad | Sin despliegue ni persistencia real todavía | Transición, al desplegar en preproducción |
| Portabilidad | Java 21 y Maven ya son multiplataforma; no se exige instalación en entornos distintos | Empaquetado en la Transición |

## Métricas

| Métrica | Característica | Umbral | Estado |
|---|---|---|---|
| Cobertura de líneas (JaCoCo) por módulo | Mantenibilidad (testabilidad) | ≥ 75 % | ✅ Vigente: `mvn verify` y la CI fallan por debajo (D-08) |
| Criterios de aceptación con al menos un test | Adecuación funcional | 100 % de los CU integrados | Propuesta, pendiente de aprobar en reunión |
| Operaciones de cada servicio con test de acceso denegado | Seguridad | 100 % | Propuesta, pendiente de aprobar en reunión |
| Operaciones sobre datos clínicos que quedan auditadas | Seguridad (responsabilidad) | 100 % de los servicios clínicos montados con su decorador | Propuesta, pendiente de aprobar en reunión |
| PR integrados con la CI en verde y una revisión aprobada | Adecuación funcional y mantenibilidad | 100 % | ✅ Vigente: regla del repositorio |

> **Pendiente del equipo (D-08):** aprobar las métricas propuestas y la estrategia de pruebas de integración y sistema para la Transición.
