# 🧪 Casos de prueba

Diseño de los casos de prueba de cada caso de uso con las cuatro técnicas del Tema 4: **clases de equivalencia (CE)**, **valores límite (VL)**, **conjetura de errores (ERR)** y **combinación**. Cada caso indica el test JUnit que lo implementa (`Clase#método`), de modo que la tabla y el código se pueden comprobar uno contra otro. Los resultados de ejecutar estos tests (Surefire y JaCoCo) van en la página de informes de pruebas.

Convenciones: **V** = clase válida, **NV** = clase no válida. *"Vacío"* incluye `null`, cadena vacía y solo espacios o tabuladores.

## Cómo añadir los casos de prueba de un CU

Cada responsable añade una sección `## CUxx · Nombre` en orden de número, con cuatro subapartados:

1. **Clases de equivalencia**: tabla `Parámetro | Clases válidas | Clases no válidas`, con las clases numeradas (V1, NV1…).
2. **Valores límite**: el valor probado, el resultado esperado y el test.
3. **Conjetura de errores**: el caso, el resultado esperado y el test.
4. **Combinación**: un caso con todas las clases válidas y un caso por cada clase no válida, con el test que lo cubre.

Después, en el índice, se cambia "Pendiente" por el enlace a la sección.

## Índice

| CU | Responsable | Tablas |
|---|---|---|
| CU01 | Diego | Pendiente |
| CU02 | Diego | Pendiente |
| CU03 | Diego | Pendiente |
| CU04 | Pablo S. | Pendiente |
| CU05 | Ángel | Pendiente |
| CU06 | Carla | Pendiente |
| CU07 | Pablo S. | Pendiente |
| CU08 | Carla | Pendiente |
| CU09 | Ángel | Pendiente |
| CU10 | Óscar | ✅ [Ver tablas](#cu10--acceso-a-información-sobre-pruebas-de-seguimiento-y-revisiones-periódicas) |
| CU11 | Óscar | ✅ [Ver tablas](#cu11--solicitud-de-pruebas-diagnósticas) |
| CU12 | Óscar | ✅ [Ver tablas](#cu12--prescripción-de-pruebas-de-seguimiento) |
| CU13 | Óscar | ✅ [Ver tablas](#cu13--generación-automática-de-citas-de-seguimiento) |
| CU14 | Óscar | ✅ [Ver tablas](#cu14--gestión-de-solicitudes-de-pruebas) |
| CU15 | Ángel | Pendiente |
| CU16 | Pablo S. | Pendiente |
| CU17 | Carla | Pendiente |
| CU18 | Carla | Pendiente |
| CU19 | Carla | Pendiente |
| CU20 | Carla | Pendiente |
| CU21 | Carla | Pendiente |
| CU22 | Óscar | Pendiente |
| CU23 | Diego | Pendiente |
| CU24 | Diego | Pendiente |
| CU25 | Pablo M. | Pendiente |
| CU26 | Pablo S. | Pendiente |
| CU27 | Pablo M. | Pendiente |
| CU28 | Pablo M. | Pendiente |
| CU29 | Pablo M. | Pendiente |
| CU30 | Pablo M. | Pendiente |
| CU31 | Pablo S. | Pendiente |
| CU32 | Diego | Pendiente |
| CU33 | Ángel | Pendiente |
| CU34 | Ángel | Pendiente |
| CU35 | Pablo S. | Pendiente |
| CU36 | Ángel | Pendiente |
| CU37 | Pablo M. | Pendiente |
| CU38 | Pablo S. | Pendiente |

---

## CU10 · Acceso a información sobre pruebas de seguimiento y revisiones periódicas

`paciente/seguimiento/PlanSeguimientoServiceTest` · operación `consultarPlan(idPaciente)`

### Clases de equivalencia

| Parámetro / elemento | Clases válidas | Clases no válidas |
|---|---|---|
| `idPaciente` | V1: paciente identificado (`PAC-1`) | NV1: vacío · NV2: paciente inexistente (`PAC-99`) · NV3: usuario que no es paciente (`MED-1`) |
| Seguimientos del paciente | V2: uno o más · V3: ninguno | — |
| Estado del seguimiento | V4: activo · V5: finalizado (se muestra sin revisiones pendientes) | — |
| Número de revisiones | V6: fijado (se estiman todas las pendientes) · V7: indefinido (solo las próximas 4) | — |
| Tipo de prueba | V8: en el catálogo, con requisitos · V9: en el catálogo, sin requisitos | NV4: retirado del catálogo (se muestra sin fallar) |

### Valores límite

| Caso | Resultado esperado | Test |
|---|---|---|
| Revisión que cae **hoy** frente a una de **ayer** | La de hoy está pendiente; la de ayer no | `#revisionDeHoyYDeAyer` |
| Seguimiento indefinido | Exactamente `PROXIMAS_REVISIONES_SIN_FIN` = 4 revisiones | `#indefinido` |
| Seguimiento activo con todas sus revisiones pasadas | 0 revisiones pendientes | `#todasPasadas` |
| Paciente con 0 seguimientos | Plan vacío, no error | `#sinSeguimientos` |
| Número de la revisión | Empieza en 1 y exige fecha | `#revisionPrevista` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Un paciente intenta ver el plan de otro | Solo ve los suyos | `#soloLosSuyos` |
| La consulta | Solo lee: no guarda ni cambia la prescripción | `#soloLectura` |
| Tipo de prueba retirado del catálogo | Se muestra con un nombre genérico, sin fallar | `#tipoFueraDelCatalogo` |
| Servicio sin alguna dependencia; plan o seguimiento sin identificador | `NullPointerException` con un mensaje que dice qué falta | `#dependencias`, `#identificadores` |

### Combinación

| Caso | Paciente | Seguimientos | Estado | Revisiones | Tipo | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V4 | V6 | V8 | Objetivo, frecuencia, prueba, inicio, revisiones pendientes numeradas e indicaciones del catálogo | `#datosDelSeguimiento`, `#todasLasPendientes`, `#indicacionesDelCatalogo` |
| C2 | V1 | V2 | V4 | V7 | V9 | 4 próximas revisiones, sin indicaciones | `#indefinido`, `#sinIndicaciones` |
| C3 | V1 | V2 | V5 | V6 | V8 | Se muestra, sin revisiones pendientes | `#finalizado` |
| C4 | V1 | V2 (activos y finalizados) | V4 + V5 | — | — | Primero los activos y, en cada grupo, el más reciente primero | `#activosPrimero` |
| C5 | V1 | V3 | — | — | — | Plan vacío | `#sinSeguimientos` |
| C6 | V1 | V2 | V4 | V6 | **NV4** | Se muestra sin fallar | `#tipoFueraDelCatalogo` |
| C7 | **NV1/NV2/NV3** | — | — | — | — | `SecurityException`, no ve ningún plan | `#noPaciente` |

---

## CU11 · Solicitud de pruebas diagnósticas

`medico/solicitudes/SolicitudPruebasServiceTest` · operación `solicitar(idMedico, DatosSolicitud)`

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado (`MED-1`) | NV1: vacío · NV2: usuario que no es médico (`ADM-1`, `PAC-1`) |
| `datos` | V2: objeto con datos | NV3: `null` |
| `idPaciente` | V3: paciente existente a cargo del médico (`PAC-1`) | NV4: vacío · NV5: paciente de otro médico · NV6: paciente inexistente |
| `codigoTipoPrueba` | V4: código del catálogo | NV7: vacío · NV8: código fuera del catálogo |
| `indicacionClinica` | V5: texto no vacío | NV9: vacío (`" "`, `"\t\n"`) |
| `justificacion` | V6: texto no vacío | NV10: vacío |
| `prioridad` | V7: `URGENTE` · V8: `PREFERENTE` · V9: `ORDINARIA` | NV11: `null` |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `indicacionClinica`, `justificacion` | Texto con espacios al principio y al final | Se guarda sin los espacios sobrantes | `#normalizaEspacios` |
| `indicacionClinica`, `justificacion` | Solo espacios o `"\t\n"` (justo por debajo de "texto no vacío") | `IllegalArgumentException` | `#indicacionObligatoria`, `#justificacionObligatoria` |
| `prioridad` | Los tres valores del enumerado | Se aceptan todos | `#aceptaLasTresPrioridades` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos no válidos | `SecurityException`: los permisos se comprueban antes que los datos | `#permisosAntesQueDatos` |
| Paciente inexistente frente a paciente de otro médico | El mismo error, para no revelar qué pacientes existen (D-11) | `#pacienteInexistenteMismoErrorQueAjeno` |
| Mensaje de error con un paciente ajeno | No contiene el identificador del paciente | `#mensajeSinIdPaciente` |
| Dos solicitudes seguidas | Identificadores distintos | `#idsDistintos` |
| Servicio construido con dependencias `null` | `NullPointerException` al construirlo | `#dependenciasNulas` |

### Combinación (cada CE no válida en un caso propio; las válidas, combinadas)

| Caso | `idMedico` | `idPaciente` | Tipo | Indicación | Justificación | Prioridad | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | V5 | V6 | V7/V8/V9 | Solicitud `PENDIENTE` con id; queda entre las pendientes de Admisión | `#devuelveIdYEstadoInicial`, `#aceptaLasTresPrioridades`, `#guardaSolicitudVinculada`, `#apareceEnPendientes` |
| C2 | **NV1/NV2** | V3 | V4 | V5 | V6 | V7 | `SecurityException`, no se guarda nada | `#usuarioNoMedicoRechazado` |
| C3 | V1 | **NV5** | V4 | V5 | V6 | V7 | `SecurityException` | `#pacienteDeOtroMedico` |
| C4 | V1 | **NV6** | V4 | V5 | V6 | V7 | `SecurityException` (mismo mensaje que C3) | `#pacienteInexistenteMismoErrorQueAjeno` |
| C5 | V1 | **NV4** | V4 | V5 | V6 | V7 | `IllegalArgumentException` | `#pacienteObligatorio` |
| C6 | V1 | V3 | **NV7** | V5 | V6 | V7 | `IllegalArgumentException` | `#tipoObligatorio` |
| C7 | V1 | V3 | **NV8** | V5 | V6 | V7 | `IllegalArgumentException` | `#tipoFueraDeCatalogo` |
| C8 | V1 | V3 | V4 | **NV9** | V6 | V7 | `IllegalArgumentException` | `#indicacionObligatoria` |
| C9 | V1 | V3 | V4 | V5 | **NV10** | V7 | `IllegalArgumentException` | `#justificacionObligatoria` |
| C10 | V1 | V3 | V4 | V5 | V6 | **NV11** | `IllegalArgumentException` | `#prioridadObligatoria` |
| C11 | V1 | `datos = null` (**NV3**) | | | | | `IllegalArgumentException` | `#rechazaDatosNulos` |

---

## CU12 · Prescripción de pruebas de seguimiento

`medico/seguimiento/PrescripcionSeguimientoServiceTest` y `seguimiento/PeriodicidadTest` · operación `prescribir(idMedico, DatosPrescripcion)`

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado | NV1: vacío · NV2: no médico |
| `idPaciente` | V2: paciente a su cargo | NV3: vacío · NV4: de otro médico · NV5: inexistente |
| `codigoTipoPrueba` | V3: del catálogo | NV6: vacío · NV7: fuera del catálogo |
| `motivo` | V4: `CONTROL_NODULOS`, `REVISION_ONCOLOGICA` o `CRIBADO` · V5: `OTRO` con observaciones | NV8: `null` · NV9: `OTRO` sin observaciones |
| `observaciones` | V6: vacías (motivo distinto de `OTRO`) · V7: de 1 a 1.000 caracteres | NV10: más de 1.000 caracteres |
| `intervalo` | V8: de 1 a 60 | NV11: `null` · NV12: menor que 1 · NV13: mayor que 60 |
| `unidad` | V9: `SEMANAS` · V10: `MESES` | NV14: `null` |
| `numeroRevisiones` | V11: de 1 a 20 · V12: sin indicar (indefinido) | NV15: menor que 1 · NV16: mayor que 20 |
| `fechaInicio` | V13: hoy o posterior | NV17: `null` · NV18: anterior a hoy |

### Valores límite

| Parámetro | Valores válidos probados | Valores no válidos probados | Test |
|---|---|---|---|
| `intervalo` (rango 1 – 60) | 1, 2, 59, 60 | `Integer.MIN_VALUE`, −1, 0, 61 | `PeriodicidadTest#intervalosValidos`, `#intervalosNoValidos`; `PrescripcionSeguimientoServiceTest#intervaloFueraDeRango` (0 y 61) |
| `numeroRevisiones` (rango 1 – 20) | 1, 2, 19, 20 | −1, 0, 21 | `PeriodicidadTest#revisionesValidas`, `#revisionesNoValidas` |
| `observaciones` (máx. 1.000) | 1.000 caracteres | 1.001 caracteres | `#limiteObservaciones` |
| `fechaInicio` (≥ hoy) | hoy | ayer | `#inicioHoy`, `#inicioAyer` |
| Fechas previstas | La revisión que cae justo hoy se incluye; con un máximo de 0 fechas, lista vacía | — | `PeriodicidadTest#incluyeHoy`, `#maximoCero` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Sin datos (`null`) | `IllegalArgumentException` | `#sinDatos` |
| Paciente de otro médico frente a paciente inexistente | El mismo error y sin identificadores (D-11) | `#pacienteAjeno` |
| Usuario sin permisos **y** datos no válidos | `SecurityException` antes que la validación | `#permisosAntesQueDatos` |
| Dos prescripciones seguidas | Identificadores distintos | `#identificadoresDistintos` |
| Consultar las prescripciones de un paciente sin ninguna | Lista vacía, no error | `#sinPrescripciones` |
| Prescripción finalizada | Se consulta sin próximas fechas | `#finalizadaSinFechas` |
| Fábrica con un repositorio compartido | No duplica la prescripción de ejemplo | `#noDuplica` |

### Combinación

| Caso | Médico | Paciente | Tipo | Motivo / observaciones | Periodicidad | Inicio | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V3 | V4 / V6 | V8 + V9/V10 + V11 | V13 | Prescripción `ACTIVA` guardada una vez y vinculada a paciente, médico y prueba; devuelve las próximas fechas | `#prescripcionValida`, `#cualquierUnidad`, `#guardadaYVinculada`, `#activaConFechas` |
| C2 | V1 | V2 | V3 | V5 (cada motivo con observaciones) | V8 + V12 | V13 | Prescripción `ACTIVA` indefinida | `#cualquierMotivoConObservaciones` |
| C3 | **NV1/NV2** | V2 | V3 | V4 | V8 | V13 | `SecurityException` | `#noMedico` |
| C4 | V1 | **NV4/NV5** | V3 | V4 | V8 | V13 | `SecurityException` sin identificadores | `#pacienteAjeno` |
| C5 | V1 | **NV3** | V3 | V4 | V8 | V13 | `IllegalArgumentException` | `#sinPaciente` |
| C6 | V1 | V2 | **NV6/NV7** | V4 | V8 | V13 | `IllegalArgumentException` | `#sinTipo`, `#tipoFueraDeCatalogo` |
| C7 | V1 | V2 | V3 | **NV8** | V8 | V13 | `IllegalArgumentException` | `#sinMotivo` |
| C8 | V1 | V2 | V3 | **NV9** | V8 | V13 | `IllegalArgumentException` | `#otroSinObservaciones` |
| C9 | V1 | V2 | V3 | V5 + **NV10** | V8 | V13 | `IllegalArgumentException` | `#limiteObservaciones` |
| C10 | V1 | V2 | V3 | V4 | **NV11/NV12/NV13** | V13 | `IllegalArgumentException` | `#sinIntervalo`, `#intervaloFueraDeRango` |
| C11 | V1 | V2 | V3 | V4 | **NV14** | V13 | `IllegalArgumentException` | `#sinUnidad` |
| C12 | V1 | V2 | V3 | V4 | V8 | **NV17/NV18** | `IllegalArgumentException` | `#sinFecha`, `#inicioAyer` |

---

## CU13 · Generación automática de citas de seguimiento

`administracion/seguimiento/GeneracionCitasSeguimientoServiceTest` · operaciones `generarNecesidadesVencidas()` (la lanza el temporizador) y `consultarPendientes(idAdministrativo)`

Aquí la entrada no la escribe un usuario: son las prescripciones guardadas y la fecha del reloj. Las clases de equivalencia se definen sobre el estado de cada prescripción y la fecha de sus revisiones respecto a hoy.

### Clases de equivalencia

| Elemento | Clases válidas (generan necesidades) | Clases que no generan o no válidas |
|---|---|---|
| Estado de la prescripción | V1: `ACTIVA` | NV1: finalizada |
| Fecha de la revisión respecto a hoy | V2: pasada · V3: hoy | NV2: futura (mañana o después) |
| Número de revisiones | V4: limitado (no pasa del total) · V5: indefinido (hasta hoy) | — |
| Paciente de la prescripción | V6: existe | NV3: ya no existe |
| Tipo de prueba | V7: en el catálogo | NV4: retirado del catálogo |
| Necesidad ya generada para esa revisión | V8: no existe todavía | NV5: ya existe (no se duplica) |
| Usuario que consulta o lanza la generación | V9: administrativo | NV6: no administrativo |
| Estado de la necesidad (consulta) | V10: `PENDIENTE` | NV7: asignada (no aparece) |

### Valores límite

| Caso | Resultado esperado | Test |
|---|---|---|
| Revisión que vence **hoy** frente a la de **mañana** | La de hoy se genera; la de mañana no | `#venceHoyYNoManana` |
| Prescripción que empieza mañana | No genera nada | `#empiezaManana` |
| Periodicidad con 2 revisiones y 10 semanas transcurridas | Solo 2 necesidades, no 10 | `#respetaElNumeroDeRevisiones` |
| Indefinida cada 2 semanas, empezada hace 4 | 3 necesidades (−4, −2 y 0 semanas) | `#indefinido` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| El temporizador se ejecuta dos veces el mismo día | No repite necesidades | `#dosEjecuciones` |
| Vence la siguiente revisión | Solo se genera la nueva | `#soloLaNueva` |
| Una prescripción no válida entre varias válidas | Se omite y no impide generar las demás | `#noBloqueaLasDemas` |
| Constructor con dependencias `null` | `NullPointerException` | `#constructorConNulos` |

### Combinación

| Caso | Estado | Fecha | Paciente | Tipo | Ya generada | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V2 + V3 | V6 | V7 | V8 | Necesidades `PENDIENTE` con prescripción, paciente, prueba y nº de revisión | `#venceHoyYNoManana`, `#conservaOrigen` |
| C2 | V1 | **NV2** | V6 | V7 | V8 | Nada | `#empiezaManana` |
| C3 | **NV1** | V2 | V6 | V7 | V8 | Nada; no cuenta como evaluada | `#finalizada` |
| C4 | V1 | V2 | **NV3** | V7 | V8 | Se omite | `#pacienteInexistente` |
| C5 | V1 | V2 | V6 | **NV4** | V8 | Se omite | `#pruebaInexistente` |
| C6 | V1 | V3 | V6 | V7 | **NV5** | No se duplica | `#dosEjecuciones` |
| C7 | Consulta por V9 | — | — | — | — | Pendientes ordenadas por fecha prevista; las asignadas no aparecen | `#pendientesOrdenadas`, `#asignadaNoApareceEnPendientes` |
| C8 | Consulta o generación por **NV6** | — | — | — | — | `SecurityException` | `#sinPermisos` |

---

## CU14 · Gestión de solicitudes de pruebas

`medico/solicitudes/GestionSolicitudesServiceTest` · operaciones `consultar`, `detalle`, `modificar` y `eliminar`

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado | NV1: vacío · NV2: no médico |
| `idSolicitud` | V2: solicitud propia | NV3: solicitud de otro médico · NV4: solicitud inexistente |
| Estado de la solicitud (para modificar o eliminar) | V3: `PENDIENTE` | NV5: `CITADA` · NV6: `REALIZADA` · NV7: `INFORMADA` · NV8: `CANCELADA` |
| `datos` de la modificación | V4: objeto con datos | NV9: `null` |
| `codigoTipoPrueba` | V5: código del catálogo | NV10: vacío · NV11: fuera del catálogo |
| `indicacionClinica`, `justificacion` | V6: texto no vacío | NV12: vacío |
| `prioridad` | V7: cualquiera de las tres | NV13: `null` |
| Solicitudes del médico (consulta) | V8: una o más · V9: ninguna | — |

### Valores límite

| Caso | Resultado esperado | Test |
|---|---|---|
| Médico con 0 solicitudes | Lista vacía, no error | `#sinSolicitudes` |
| Dos solicitudes con la misma fecha | Se ordenan por identificador para que el orden sea estable | `#empateOrdenadoPorId` |
| Estado frontera entre gestionable y no gestionable: `PENDIENTE` frente a `CITADA` | Solo `PENDIENTE` se puede modificar o eliminar | `#gestionableSegunEstado`, `#noModificaNoPendiente`, `#noEliminaNoPendiente` |
| Eliminar una solicitud ya eliminada (`CANCELADA`) | `IllegalStateException` | `#noSeEliminaDosVeces` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Solicitud inexistente frente a ajena | El mismo error, para no revelar cuáles existen | `#inexistenteMismoErrorQueAjena` |
| Mensaje de error con una solicitud ajena | No incluye su identificador | `#mensajeSinIdentificadores` |
| Tipo de prueba retirado del catálogo | La consulta muestra su código como nombre | `#tipoRetiradoDelCatalogo` |
| Consultar | No escribe nada en el repositorio | `#consultarNoEscribe` |
| Usuario sin permisos **y** datos no válidos | `SecurityException` antes que la validación | `#permisosAntesQueDatos` |
| Datos no válidos **y** solicitud no pendiente | Error de datos antes que el de estado | `#datosAntesQueEstado` |
| Modificar | Conserva paciente, prescriptor, fecha y estado | `#modificarConservaLoInmutable` |

### Combinación

| Caso | Operación | Médico | Solicitud | Estado | Datos | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | consultar | V1 | — | — | — | Solo las suyas, de la más reciente a la más antigua, con el nombre del tipo | `#soloLasSuyasOrdenadas`, `#datosDeCadaSolicitud` |
| C2 | modificar | V1 | V2 | V3 | válidos | Solicitud actualizada | `#modificaPendiente` |
| C3 | eliminar | V1 | V2 | V3 | — | Pasa a `CANCELADA` y se conserva (borrado lógico) | `#eliminaPendiente` |
| C4 | detalle / modificar / eliminar | V1 | **NV3** | V3 | válidos | `SecurityException`; no cambia nada | `#noVeLaDeOtro`, `#noModificaLaDeOtro`, `#noEliminaLaDeOtro` |
| C5 | modificar / eliminar | V1 | **NV4** | — | válidos | El mismo error que C4 | `#inexistenteMismoErrorQueAjena` |
| C6 | modificar | V1 | V2 | **NV5–NV8** | válidos | `IllegalStateException`; no cambia nada | `#noModificaNoPendiente` |
| C7 | eliminar | V1 | V2 | **NV5–NV8** | — | `IllegalStateException`; no cambia nada | `#noEliminaNoPendiente` |
| C8 | las cuatro | **NV1/NV2** | V2 | V3 | válidos | `SecurityException` en todas | `#rechazaATodas` |
| C9 | modificar | V1 | V2 | V3 | **NV9** | `IllegalArgumentException` | `#sinDatos` |
| C10 | modificar | V1 | V2 | V3 | tipo **NV10** / **NV11** | `IllegalArgumentException` | `#tipoObligatorio`, `#tipoFueraDeCatalogo` |
| C11 | modificar | V1 | V2 | V3 | indicación o justificación **NV12** | `IllegalArgumentException` | `#indicacionObligatoria`, `#justificacionObligatoria` |
| C12 | modificar | V1 | V2 | V3 | prioridad **NV13** | `IllegalArgumentException` | `#prioridadObligatoria` |
