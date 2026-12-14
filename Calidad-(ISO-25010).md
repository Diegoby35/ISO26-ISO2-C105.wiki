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
| **Usabilidad** | Reconocibilidad, facilidad de aprendizaje, operabilidad, protección frente a errores y **accesibilidad** | Lo usan pacientes, médicos y administrativos sin formación técnica | Menú de inicio por actor. HTML accesible (`lang="es"`, cada campo con su etiqueta, errores con `role="alert"`). Mensajes de error comprensibles para el usuario, que conservan lo que había escrito. Confirmación tras cada acción Cliente web **adaptable** a ordenador, móvil y tableta (RNF-03, D-52): ver [RNF-03](#rnf-03--cliente-web-adaptable-cómo-se-comprueba) |

## Características no priorizadas por ahora

| Característica | Motivo | Cuándo se trata |
|---|---|---|
| Eficiencia de desempeño | Los datos están en memoria y la comunicación cliente-servidor es simulada (D-13), así que no hay tiempos reales que medir | Pruebas de carga y rendimiento en la Transición (It. N) |
| Fiabilidad | Sin despliegue ni persistencia real todavía | Transición, al desplegar en preproducción |
| Portabilidad | Java 21 y Maven ya son multiplataforma; no se exige instalación en entornos distintos. *(11/12/2026: la **adaptabilidad** a distintos tamaños de pantalla sí se asegura con el RNF-03, ver abajo)* | Empaquetado en la Transición |

## Métricas

| Métrica | Característica | Umbral | Estado |
|---|---|---|---|
| Cobertura de líneas (JaCoCo) por módulo | Mantenibilidad (testabilidad) | ≥ 75 % | ✅ Vigente: `mvn verify` y la CI fallan por debajo (D-08) |
| Criterios de aceptación con al menos un test | Adecuación funcional | 100 % de los CU integrados | ✅ Se cumple, medido el 14/12/2026: los 38 CU tienen su tabla en [Casos de prueba](Casos-de-prueba), con el test de cada criterio, y cada PR lo marca en su lista de comprobación. Aprobada en el [acta nº 08](Acta-de-reuniones#acta-de-reunión-nº-08--cierre-de-la-release-3-y-preparación-de-la-entrega-final-v100) (D01) |
| Operaciones de cada servicio con test de acceso denegado | Seguridad | 100 % | ✅ Se cumple, medido el 14/12/2026 por servicio: los 38 servicios lanzan `SecurityException` y los 38 tienen al menos un test que lo comprueba. Aprobada en el [acta nº 08](Acta-de-reuniones#acta-de-reunión-nº-08--cierre-de-la-release-3-y-preparación-de-la-entrega-final-v100) (D01) |
| Operaciones sobre datos clínicos que quedan auditadas | Seguridad (responsabilidad) | 100 % de los servicios clínicos montados con su decorador | ✅ Se cumple, medido el 14/12/2026: los 26 servicios con datos de pacientes tienen su decorador `*ServiceAuditado` montado en `AplicacionClienteWeb`. Los 12 restantes no tocan datos clínicos (CU16, CU17, CU22, CU27, CU31, CU32, CU33 y CU37), registran en la auditoría del sistema (CU34, CU36 y CU38) o son la propia auditoría (CU35). Aprobada en el [acta nº 08](Acta-de-reuniones#acta-de-reunión-nº-08--cierre-de-la-release-3-y-preparación-de-la-entrega-final-v100) (D01) |
| PR integrados con la CI en verde y una revisión aprobada | Adecuación funcional y mantenibilidad | 100 % | ✅ Vigente: regla del repositorio |
| Páginas que se salen del ancho de la pantalla, de 360 a 1920 px | Usabilidad y portabilidad (adaptabilidad) | 0 | ✅ 0 de 39 páginas el 14/12/2026, con los 38 CU (RNF-03, D-52) |
| Botones y campos de menos de 44 px de alto y casillas de menos de 24 px, hasta 768 px | Usabilidad (operabilidad y accesibilidad) | 0 | ✅ 0 el 14/12/2026 (RNF-03, D-52) |

> **D-08, cerrado en el [acta nº 08](Acta-de-reuniones#acta-de-reunión-nº-08--cierre-de-la-release-3-y-preparación-de-la-entrega-final-v100):** la D01 aprueba las tres métricas propuestas, que el 14/12/2026 se midieron y se cumplen, y la D02 deja escrita la estrategia de pruebas de integración y sistema que se ha seguido (CI con `mvn verify` y JaCoCo ≥ 75 %, pruebas de la parte web en local y medición del RNF-03). Las pruebas de carga y rendimiento y el despliegue quedan fuera de la entrega.

## RNF-03 · Cliente web adaptable: cómo se comprueba

*Añadido el 11/12/2026 (D-52). El detalle completo está en [`docs/WIKI_CALIDAD_ISO25010.md`](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/docs/WIKI_CALIDAD_ISO25010.md).*

**Requisito (memoria del ET.01, 3.3.2):** todas las funcionalidades de cada actor se pueden usar desde ordenador, teléfono móvil y tableta con el cliente web adaptable, con anchos de 360 a 1920 px. No hay app móvil nativa ni API REST: el cliente web llama directamente a las interfaces del servidor (D-13, D-17), y esas dos cosas quedan como evolución futura.

**Cómo está hecho:** todas las pantallas generan su cabecera con `PaginaHtml.cabecera`, que lleva la etiqueta `viewport` y unas reglas comunes:

- ninguna caja se sale de la pantalla;
- una tabla que no cabe se desplaza dentro de su propia caja. Todas las tablas del cliente son de datos, con cabeceras, que es lo que exceptúa el criterio 1.4.10 de WCAG 2.1;
- hasta 768 px, los botones y campos miden al menos 44 px de alto y las casillas 24 px (criterio 2.5.8 de WCAG 2.2).

El test `PaginaHtmlTest.cabeceraAdaptable` comprueba que la cabecera lleva estas reglas, no su efecto en pantalla. El efecto se comprueba midiendo en el navegador.

**Medición (11/12/2026, `develop` con el CU36):** 33 páginas (el inicio y los 32 enlaces del menú) y 31 páginas de error, a 360, 375, 768, 1024, 1280 y 1920 px.

**Nueva medición (14/12/2026, `develop` con los 38 CU, `servidor` y `cliente-web` 1.39.0):** se repite con las pantallas de los CU integrados después del CU36 (CU22, CU08 del paciente y de Admisión, CU09, CU37 y CU38). Son **39 páginas** (el inicio y los 38 enlaces del menú), tal como se abren y con los datos de ejemplo, a los mismos seis anchos. Ninguna se sale del ancho, ningún botón, desplegable o campo baja de 44 px de alto hasta 768 px, ningún botón baja de 44 px de ancho y las 56 casillas y botones de opción (30 de ellos del CU09) miden al menos 24 px. Las 41 tablas que salen son de datos, con cabeceras (`th`). Además se abrieron las **37 páginas que reciben parámetros** con identificadores que no existen y muy largos, sin espacios: 32 muestran su mensaje de error, las otras 5 (`/estadisticas-solicitudes`, `/citas`, `/agenda-diaria`, `/informes-operativos` y `/reportes-uso`) muestran la pantalla sin datos, y ninguna se sale del ancho ni tiene controles pequeños a 360 y 768 px.

| Ancho | Dispositivo | Antes del cambio (28 páginas) | 11/12 (33 páginas) | 14/12 (39 páginas) | Botones y campos de menos de 44 px | Casillas de menos de 24 px |
|---|---|---|---|---|---|---|
| 360 px | Móvil pequeño | 19 se salían | 0 | **0** | 0 | 0 |
| 375 px | Móvil | — | 0 | **0** | 0 | 0 |
| 768 px | Tableta | — | 0 | **0** | 0 | 0 |
| 1024 px | Tableta horizontal | — | 0 | **0** | — | — |
| 1280 px | Escritorio | 1 (`/lista-espera`) | 0 | **0** | — | — |
| 1920 px | Escritorio grande | — | 0 | **0** | — | — |

| Móvil (375 px) | Tabla desplazada en el móvil | Tableta (768 px) | Escritorio (1280 px) |
|---|---|---|---|
| ![CU01 en el móvil](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/docs/capturas/rnf-03/movil-375-cu01-mis-citas.jpg?raw=true) | ![CU04: columna Cancelar](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/docs/capturas/rnf-03/movil-375-cu04-tabla-desplazada.jpg?raw=true) | ![CU17 en la tableta](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/docs/capturas/rnf-03/tableta-768-cu17-agendas.jpg?raw=true) | ![CU01 en el escritorio](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/docs/capturas/rnf-03/escritorio-1280-cu01-mis-citas.jpg?raw=true) |

**Límites:** se ha medido con el modo de dispositivo del navegador (Chromium), no en teléfonos reales, y falta Safari de iOS. No se midieron los resultados de enviar cada formulario. Las pantallas de los CU integrados después del CU36 (CU22, CU08, CU09, CU37 y CU38) ya se midieron el 14/12/2026, antes de la `v1.0.0`.
