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
| CU01 | Diego | ✅ [Ver tablas](#cu01--consulta-de-citas-programadas) |
| CU02 | Diego | ✅ [Ver tablas](#cu02--confirmación-de-citas-programadas) |
| CU03 | Diego | ✅ [Ver tablas](#cu03--solicitud-de-cambio-de-citas-programadas) |
| CU04 | Pablo S. | ✅ [Ver tablas](#cu04--solicitud-de-cancelación-de-citas-programadas) |
| CU05 | Ángel | ✅ [Ver tablas](#cu05--recepción-de-notificaciones-y-recordatorios-de-citas) |
| CU06 | Carla | ✅ [Ver tablas](#cu06--notificación-de-disponibilidad-de-informes) |
| CU07 | Pablo S. | ✅ [Ver tablas](#cu07--consulta-del-historial-de-pruebas-realizadas) |
| CU08 | Carla | ✅ [Ver tablas](#cu08--comunicar-incidencias) |
| CU09 | Diego | ✅ [Ver tablas](#cu09--responder-encuesta-de-satisfacción) (PR #252) |
| CU10 | Óscar | ✅ [Ver tablas](#cu10--acceso-a-información-sobre-pruebas-de-seguimiento-y-revisiones-periódicas) |
| CU11 | Óscar | ✅ [Ver tablas](#cu11--solicitud-de-pruebas-diagnósticas) |
| CU12 | Óscar | ✅ [Ver tablas](#cu12--prescripción-de-pruebas-de-seguimiento) |
| CU13 | Óscar | ✅ [Ver tablas](#cu13--generación-automática-de-citas-de-seguimiento) |
| CU14 | Óscar | ✅ [Ver tablas](#cu14--gestión-de-solicitudes-de-pruebas) |
| CU15 | Ángel | ✅ [Ver tablas](#cu15--consulta-del-estado-de-las-solicitudes-de-pruebas) |
| CU16 | Pablo S. | ✅ [Ver tablas](#cu16--gestión-de-agendas-de-realización-disponibles) |
| CU17 | Carla | ✅ [Ver tablas](#cu17--consulta-de-agendas-de-realización-disponibles) |
| CU18 | Carla | ✅ [Ver tablas](#cu18--creación-de-informes-de-las-pruebas) |
| CU19 | Carla | ✅ [Ver tablas](#cu19--consulta-de-informes-e-imágenes) |
| CU20 | Carla | ✅ [Ver tablas](#cu20--registro-de-realización-de-la-prueba) |
| CU21 | Carla | ✅ [Ver tablas](#cu21--registro-de-incidencias-de-la-prueba) |
| CU22 | Óscar | ✅ [Ver tablas](#cu22--estadísticas-de-solicitudes-del-médico) |
| CU23 | Diego | ✅ [Ver tablas](#cu23--dar-de-alta-y-modificar-datos-de-los-pacientes) |
| CU24 | Diego | ✅ [Ver tablas](#cu24--baja-de-un-paciente) |
| CU25 | Pablo M. | ✅ [Ver tablas](#cu25--creación-y-reprogramación-de-citas)|
| CU26 | Pablo S. | ✅ [Ver tablas](#cu26--cancelación-de-una-cita) |
| CU27 | Pablo M. | ✅ [Ver tablas](#cu27--gestión-de-la-agenda-diaria)|
| CU28 | Pablo M. | ✅ [Ver tablas](#cu28--gestionar-la-lista-de-espera)|
| CU29 | Pablo M. | ✅ [Ver tablas](#cu29--gestionar-las-prioridades-en-la-lista-de-espera)|
| CU30 | Pablo M. | ✅ [Ver tablas](#cu30--gestionar-huecos-en-la-agenda)|
| CU31 | Pablo S. | ✅ [Ver tablas](#cu31--informes-operativos-de-ocupación-esperas-y-cancelaciones) |
| CU32 | Diego | ✅ [Ver tablas](#cu32--configurar-parámetros-del-sistema) |
| CU33 | Ángel | ✅ [Ver tablas](#cu33--gestionar-roles-y-permisos) |
| CU34 | Ángel | ✅ [Ver tablas](#cu34--auditoría-de-actividades-del-sistema) |
| CU35 | Pablo S. | ✅ [Ver tablas](#cu35--auditoría-de-accesos-a-datos-clínicos) |
| CU36 | Ángel | ✅ [Ver tablas](#cu36--gestionar-la-integración-con-sistemas-hospitalarios) |
| CU37 | Pablo M. | ✅ [Ver tablas](#cu37--estadísticas-globales-del-servicio)|
| CU38 | Pablo S. | ✅ [Ver tablas](#cu38--reportes-de-uso-del-sistema) |

---

## CU01 · Consulta de citas programadas

`paciente/citas/ConsultaCitasPacienteServiceTest` · operación `consultarCitas(idPaciente, FiltroCitas(desde, hasta, tipo, estado))`

Reloj fijo en el test: `AHORA` = 07/12/2026 10:00.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idPaciente` | V1: paciente identificado con citas (`PAC-1`) · V2: paciente identificado sin citas (`PAC-3`) | NV1: vacío o usuario que no es paciente |
| `filtro` | V3: `null` o sin criterios (todas las citas) · V4: con fechas, tipo y estado | NV2: `desde` posterior a `hasta` |
| Estado y fecha de la cita | V5: programada o reprogramada desde `AHORA` (bloque *próximas*) · V6: realizada (bloque *realizadas*) · V7: cancelada, o programada ya pasada (bloque *otras*) | — |
| Tipo de cita | V8: prueba con solicitud y tipo del catálogo · V9: consulta médica | — |
| Datos incompletos de la cita | V10: prueba sin solicitud o con un tipo fuera del catálogo (sale como *Prueba diagnóstica*) · V11: prueba sin sala (lugar *Por asignar*) | — |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Fecha de la cita | Justo `AHORA` | Es *próxima* | `Bloques#limiteDeAhora` |
| Fecha de la cita | `AHORA` − 1 minuto | Ya es pasada y va a *otras* | `Bloques#limiteDeAhora` |
| `desde` / `hasta` | Citas del mismo día que `desde` y que `hasta` | Se incluyen (los extremos cuentan) | `Filtros#porFechas` |
| `desde` / `hasta` | `desde` un día después de `hasta` | `IllegalArgumentException` | `Filtros#rangoInvertido` |
| Listado | Paciente sin citas | Tres bloques vacíos, sin error | `Listado#sinCitas` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** filtro no válido | `SecurityException`: el permiso se comprueba antes que el filtro | `Listado#permisosAntesQueFiltro` |
| Citas de otro paciente | No aparecen nunca | `Listado#listadoCompleto` |
| Modificar las listas del resultado | `UnsupportedOperationException`: son inmutables | `Listado#listasInmutables` |
| Cita cancelada futura / cita realizada | La cancelada no es *próxima*; la realizada nunca va a *otras* | `Bloques#canceladaYRealizada` |
| Prueba sin solicitud o con un tipo que no está en el catálogo | Sale como *Prueba diagnóstica*, sin fallar | `Datos#pruebaSinTipoConocido` |
| Prueba que todavía no tiene sala | Lugar *Por asignar* | `Datos#sinLugar` |
| Servicio con dependencias `null` o resultado incompleto | `NullPointerException` | `Fabrica#nulos` |

### Combinación

| Caso | `idPaciente` | `filtro` | Citas | Resultado esperado | Test |
|---|---|---|---|---|---|
| C1 | V1 | V3 | V5, V6 y V7, de V8 y V9 | Cada cita en su bloque, con fecha, hora, lugar, tipo y estado; próximas de la más cercana a la más lejana y las demás de la más reciente a la más antigua | `Listado#listadoCompleto`, `Datos#datosDeCadaCita`, `Bloques#orden` |
| C2 | V1 | V4 | Las de C1 | Solo las que cumplen todos los criterios | `Filtros#porTipoYEstado`, `Filtros#porFechas` |
| C3 | V1 | V3 | V10 y V11 | Tipo genérico y lugar *Por asignar* | `Datos#pruebaSinTipoConocido`, `Datos#sinLugar` |
| C4 | V2 | V3 | — | Bloques vacíos | `Listado#sinCitas` |
| C5 | **NV1** | V3 | — | `SecurityException` | `Listado#soloPacientes` |
| C6 | V1 | **NV2** | — | `IllegalArgumentException` | `Filtros#rangoInvertido` |

---

## CU02 · Confirmación de citas programadas

`paciente/confirmaciones/ConfirmacionCitasServiceTest` · operaciones `confirmar(idPaciente, idsCitas)` y `consultarAgenda(idPaciente)`

Reloj fijo en el test: `AHORA` = 08/12/2026 10:00.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idPaciente` | V1: paciente identificado (`PAC-1`) | NV1: vacío o usuario que no es paciente (`MED-1`) |
| `idsCitas` | V2: una cita · V3: varias citas (se ignoran las repetidas y las vacías) | NV2: `null`, lista vacía o solo valores vacíos |
| Cada cita elegida | V4: cita del propio paciente | NV3: cita de otro paciente (`PAC-2`) · NV4: cita inexistente |
| Estado de la cita | V5: `PROGRAMADA` · V6: `REPROGRAMADA` | NV5: `CANCELADA` · NV6: `REALIZADA` |
| Fecha de la cita | V7: posterior a `AHORA` | NV7: igual a `AHORA` o anterior |
| Confirmación previa | V8: sin confirmar, o confirmada antes de reprogramarla (ya no vale) | NV8: con una confirmación vigente |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Fecha de la cita | Justo `AHORA` | `IllegalStateException` (ya ha pasado) | `Errores#limiteDeHora` |
| Fecha de la cita | `AHORA` + 1 minuto | Se confirma | `Errores#limiteDeHora` |
| `idsCitas` | Lista vacía y lista solo con huecos | `IllegalArgumentException` | `Errores#sinSeleccion` |
| `idsCitas` | Una cita repetida y huecos junto a dos citas válidas | Se confirman las dos, una vez cada una | `ConfirmarDesdeLaAgenda#confirmaVarias` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Una de las citas elegidas no se puede confirmar | No se confirma ninguna (todas o ninguna) | `Registro#todasONinguna` |
| Cita de otro paciente frente a cita inexistente | El mismo error, sin el identificador, y no se confirma nada (D-39) | `Permisos#citaAjenaOInexistente` |
| Confirmar dos veces la misma cita | La segunda falla: ya estaba confirmada | `Errores#yaConfirmada` |
| La cita se reprograma después de confirmarla | La confirmación deja de valer y se puede confirmar otra vez | `Registro#reprogramadaSeVuelveAConfirmar` |
| La cita se cancela o cambia de hora | La confirmación deja de valer | `EstadoActualizado#confirmacionVigente` |
| Confirmar cambia el estado de la cita compartida | No: sigue `PROGRAMADA`; la confirmación va en su propio registro (D-45) | `Registro#guardaLaConfirmacion` |
| La consulta de citas del CU01 | Muestra la cita como confirmada | `EstadoActualizado#consultaDelCu01` |
| Servicio o resultados con datos obligatorios `null` | `NullPointerException` | `FabricaYModelo#obligatorios` |

### Combinación

| Caso | `idPaciente` | `idsCitas` | Cita | Estado | Fecha | Confirmación previa | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V4 | V5 | V7 | V8 | Confirmada, con aviso y la agenda actualizada; el registro guarda la hora confirmada y el momento | `ConfirmarDesdeLaAgenda#confirmaUna`, `Registro#guardaLaConfirmacion`, `EstadoActualizado#agendaDelCu02` |
| C2 | V1 | V3 | V4 | V5 y V6 | V7 | V8 | Se confirman todas, en orden de fecha | `ConfirmarDesdeLaAgenda#confirmaVarias` |
| C3 | **NV1** | V2 | V4 | V5 | V7 | V8 | `SecurityException` y no se confirma nada | `Permisos#noPaciente` |
| C4 | V1 | **NV2** | | | | | `IllegalArgumentException` | `Errores#sinSeleccion` |
| C5 | V1 | V3 | **NV3** junto a una V4 | V5 | V7 | V8 | `SecurityException` y no se confirma ninguna | `Permisos#citaAjenaOInexistente` |
| C6 | V1 | V2 | **NV4** | | | | `SecurityException` (mismo mensaje que C5) | `Permisos#citaAjenaOInexistente` |
| C7 | V1 | V2 | V4 | **NV5/NV6** | V7 | V8 | `IllegalStateException` | `Errores#estadoNoConfirmable` |
| C8 | V1 | V2 | V4 | V5 | **NV7** | V8 | `IllegalStateException` | `Errores#limiteDeHora` |
| C9 | V1 | V2 | V4 | V5 | V7 | **NV8** | `IllegalStateException` | `Errores#yaConfirmada` |

---

## CU03 · Solicitud de cambio de citas programadas

`paciente/cambios/SolicitudCambioCitasServiceTest` · operaciones `solicitarCambio(idPaciente, DatosSolicitudCambio(idCita, motivo, preferencias))` y `consultarAgenda(idPaciente)`

Reloj fijo en el test: `AHORA` = 09/12/2026 10:00 (`HOY` = 09/12/2026). Cada preferencia es un día y una franja (`MANANA`, `TARDE` o `INDIFERENTE`). Solo está hecha la parte del paciente; la gestión por Admisión sigue pendiente (D-48, #60).

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idPaciente` | V1: paciente identificado (`PAC-1`) | NV1: vacío o usuario que no es paciente (`MED-1`) |
| `datos` | V2: objeto con datos | NV2: `null` |
| `idCita` | V3: cita del propio paciente | NV3: vacío · NV4: cita de otro paciente (`PAC-2`) · NV5: cita inexistente |
| Estado de la cita | V4: `PROGRAMADA` · V5: `REPROGRAMADA` | NV6: `CANCELADA` · NV7: `REALIZADA` |
| Fecha de la cita | V6: posterior a `AHORA` | NV8: igual a `AHORA` o anterior |
| Solicitudes previas de la cita | V7: ninguna, o una ya atendida o rechazada | NV9: una pendiente |
| `motivo` | V8: texto de 1 a 500 caracteres | NV10: vacío · NV11: más de 500 caracteres |
| `preferencias` | V9: de 1 a 3, cada una con día y franja, desde mañana y sin repetir | NV12: `null` o lista vacía · NV13: más de 3 · NV14: una incompleta (sin día, sin franja o `null`) · NV15: día de hoy o anterior · NV16: una repetida |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `motivo` | 500 caracteres | Se acepta | `Errores#limiteDelMotivo` |
| `motivo` | 501 caracteres | `IllegalArgumentException` | `Errores#limiteDelMotivo` |
| Día preferido | `HOY` | `IllegalArgumentException` | `Preferencias#limiteDeFecha` |
| Día preferido | `HOY` + 1 (mañana) | Se acepta | `Preferencias#limiteDeFecha` |
| Número de preferencias | 3 | Se guardan las tres, en orden | `Preferencias#tresOpciones` |
| Número de preferencias | 4 | `IllegalArgumentException` | `Preferencias#opcionesNoValidas` |
| Fecha de la cita | Justo `AHORA` | `IllegalStateException` (ya ha pasado) | `Errores#limiteDeHora` |
| Fecha de la cita | `AHORA` + 1 minuto | Se registra la solicitud | `Errores#limiteDeHora` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Pedir el cambio cambia la cita | No: la cita sigue con su estado y su hora; la petición va a su propio registro | `Solicitar#solicita` |
| Pedir otro cambio de una cita con una solicitud pendiente | `IllegalStateException`; si la anterior se rechazó o atendió, sí se puede | `Registro#unaPendientePorCita` |
| Cita de otro paciente frente a cita inexistente | El mismo error, sin el identificador, y no se registra nada (D-39) | `Permisos#citaAjenaOInexistente` |
| Preferencias no válidas | No se registra ninguna solicitud | `Preferencias#opcionesNoValidas` |
| Admisión consulta las pendientes | Ve las de todos los pacientes, de la más antigua a la más reciente, sin las ya atendidas | `Registro#pendientesParaAdmision` |
| Identificadores vacíos en el registro o solicitud `null` | Listas vacías y `NullPointerException` | `Registro#registroDatosVacios` |
| Servicio o resultados con datos obligatorios `null` | `NullPointerException` | `FabricaYModelo#obligatorios` |

### Combinación

| Caso | `idPaciente` | `idCita` | Estado | Fecha | Previas | `motivo` | `preferencias` | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | V6 | V7 | V8 | V9 | Solicitud `PENDIENTE` con aviso; la cita no cambia y la agenda la marca | `Solicitar#solicita`, `Solicitar#agendaConSolicitud` |
| C2 | V1 | V3 | V5 | V6 | V7 | V8 | V9 | Se registra igual | `Solicitar#reprogramada` |
| C3 | **NV1** | V3 | V4 | V6 | V7 | V8 | V9 | `SecurityException` | `Permisos#noPaciente` |
| C4 | V1 | `datos = null` (**NV2**) | | | | | | `IllegalArgumentException` | `Errores#faltanDatos` |
| C5 | V1 | **NV3** | | | | V8 | V9 | `IllegalArgumentException` | `Errores#faltanDatos` |
| C6 | V1 | **NV4/NV5** | V4 | V6 | V7 | V8 | V9 | `SecurityException` (el mismo mensaje en los dos) | `Permisos#citaAjenaOInexistente` |
| C7 | V1 | V3 | **NV6/NV7** | V6 | V7 | V8 | V9 | `IllegalStateException` | `Errores#estadoNoCambiable` |
| C8 | V1 | V3 | V4 | **NV8** | V7 | V8 | V9 | `IllegalStateException` | `Errores#limiteDeHora` |
| C9 | V1 | V3 | V4 | V6 | **NV9** | V8 | V9 | `IllegalStateException` | `Registro#unaPendientePorCita` |
| C10 | V1 | V3 | | | | **NV10** | V9 | `IllegalArgumentException` | `Errores#faltanDatos` |
| C11 | V1 | V3 | V4 | V6 | V7 | **NV11** | V9 | `IllegalArgumentException` | `Errores#limiteDelMotivo` |
| C12 | V1 | V3 | V4 | V6 | V7 | V8 | **NV12–NV16** | `IllegalArgumentException` (un caso por clase) | `Preferencias#opcionesNoValidas`, `Preferencias#limiteDeFecha` |

---

## CU04 · Solicitud de cancelación de citas programadas

`paciente/cancelaciones/CancelacionCitasPacienteServiceTest` · operaciones `solicitarCancelacion(idPaciente, DatosSolicitudCancelacion(idCita, motivo))` y `consultarAgenda(idPaciente)`

Reloj fijo en el test: `AHORA` = 07/12/2026 10:00.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idPaciente` | V1: paciente identificado (`PAC-1`) | NV1: vacío · NV2: usuario que no es paciente (`ADMVO-1`) o paciente sin ficha (`PAC-99`) |
| `datos` | V2: objeto con datos | NV3: `null` |
| `idCita` | V3: cita del propio paciente | NV4: vacío · NV5: cita de otro paciente (`PAC-2`) · NV6: cita inexistente |
| Estado de la cita | V4: `PROGRAMADA` · V5: `REPROGRAMADA` | NV7: `CANCELADA` · NV8: `REALIZADA` |
| Fecha de la cita | V6: posterior a `AHORA` | NV9: igual a `AHORA` o anterior |
| Tipo de cita | V7: consulta médica · V8: prueba diagnóstica | — |
| `motivo` | V9: texto de 1 a 500 caracteres | NV10: vacío · NV11: más de 500 caracteres |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `motivo` | 500 caracteres | Se acepta y se guarda entero | `Solicitud#longitudMotivo` |
| `motivo` | 501 caracteres | `IllegalArgumentException`, la cita sigue `PROGRAMADA` | `Solicitud#longitudMotivo` |
| Fecha de la cita | `AHORA` + 1 minuto | Se cancela | `Solicitud#citaInminente` |
| Fecha de la cita | Justo `AHORA` y el día anterior | `IllegalStateException` | `Registro#citaPasada` |
| Agenda | Paciente sin citas | Listas de pendientes y canceladas vacías, sin error | `Agenda#agendaVacia` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos `null` | `SecurityException`: el permiso se comprueba antes que los datos | `Titularidad#permisoAntesQueDatos` |
| Cita de otro paciente frente a cita inexistente | El mismo error, sin el identificador de la cita y sin cambiar nada (D-39) | `Titularidad#citaAjenaOInexistente` |
| Cancelar dos veces la misma cita | La segunda falla y queda una sola cancelación | `Registro#dobleCancelacion` |
| 8 solicitudes a la vez sobre la misma cita | Solo una la cancela | `Registro#solicitudesSimultaneas` |
| La cita cancelada se borra | No se borra: pasa a `CANCELADA` y la cancelación queda con origen `PACIENTE` | `Registro#registraCancelacion` |
| Citas canceladas por el administrativo | Salen en la agenda del paciente sin el motivo interno | `Agenda#canceladasPorAdministrativo` |
| Servicio construido con dependencias `null` | `NullPointerException` al construirlo | `#dependenciasObligatorias` |

### Combinación

| Caso | `idPaciente` | `idCita` | Estado | Fecha | `motivo` | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | V6 | V9 | Cita `CANCELADA`, solicitud finalizada con el motivo, hueco libre y fuera de las pendientes | `Solicitud#cancelaCitaProgramada`, `Registro#registraCancelacion`, `Registro#liberaHueco`, `Agenda#canceladaSaleDePendientes` |
| C2 | V1 | V3 | V5 (consulta V7 y prueba V8) | V6 | V9 | Se cancelan las dos | `Solicitud#reprogramadaYPrueba` |
| C3 | **NV1/NV2** | V3 | V4 | V6 | V9 | `SecurityException` al consultar y al cancelar; la cita sigue `PROGRAMADA` | `Titularidad#noPaciente` |
| C4 | V1 | `datos = null` (**NV3**) | | | | `IllegalArgumentException` | `Registro#datosObligatorios` |
| C5 | V1 | **NV4** | | | V9 | `IllegalArgumentException` | `Registro#datosObligatorios` |
| C6 | V1 | **NV5** | V4 | V6 | V9 | `SecurityException` | `Titularidad#citaAjenaOInexistente` |
| C7 | V1 | **NV6** | | | V9 | `SecurityException` (mismo mensaje que C6) | `Titularidad#citaAjenaOInexistente` |
| C8 | V1 | V3 | **NV7/NV8** | V6 | V9 | `IllegalStateException` | `Registro#estadoNoCancelable` |
| C9 | V1 | V3 | V4 | **NV9** | V9 | `IllegalStateException` | `Registro#citaPasada` |
| C10 | V1 | V3 | V4 | V6 | **NV10** | `IllegalArgumentException` | `Registro#datosObligatorios` |
| C11 | V1 | V3 | V4 | V6 | **NV11** | `IllegalArgumentException` | `Solicitud#longitudMotivo` |

---

## CU05 · Recepción de notificaciones y recordatorios de citas

`paciente/notificaciones/NotificacionRecordatoriosServiceTest` · operaciones `programarRecordatorioSegunAntelacion(idCita, antelacionHoras, canal)`, `remitirNotificacionAlCanal(idNotificacion)`, `procesarRecordatoriosPendientes(antelacionHoras, canal)`, `recibirRecordatorios(idSolicitante, idPaciente)`, `marcarComoLeida(idSolicitante, idNotificacion)` y `consultarInstruccionesPreparacion(idSolicitante, idPaciente, idCita)`

### Clases de equivalencia

| Parámetro / elemento | Clases válidas | Clases no válidas |
|---|---|---|
| `idCita` | V1: cita existente (`CIT-1`) | NV1: cita inexistente |
| Estado de la cita al programar | V2: `PROGRAMADA` · V3: `REPROGRAMADA` | NV2: `CANCELADA` · NV3: `REALIZADA` |
| `antelacionHoras` | V4: 1 hora o más | NV4: 0 o negativa |
| `canal` | V5: `APP_MOVIL` · V6: `CORREO_ELECTRONICO` · V7: `SMS` | NV5: correo o SMS de un paciente sin ese dato de contacto (`PAC-2`) |
| La cita al enviar | V8: sigue igual que al programar | NV6: cancelada después de programar · NV7: reprogramada a otra fecha |
| `idSolicitante` | V9: el propio paciente (`PAC-1`) | NV8: vacío · NV9: otro paciente (`PAC-2`) |
| `idNotificacion` (marcar como leído) | V10: recordatorio enviado del paciente | NV10: inexistente · NV11: de otro paciente · NV12: programado sin enviar |
| `idCita` (instrucciones) | V11: cita propia | NV13: cita de otro paciente · NV14: cita inexistente |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `antelacionHoras` | 0, -1 y -24 | `IllegalArgumentException` | `ProgramacionYEnvio#antelacionNoValida` |
| `antelacionHoras` | 1 | No entra ninguna cita (faltan 23 h y 23,5 h) | `Procesamiento#segunAntelacion` |
| `antelacionHoras` | 23, justo lo que falta para `CIT-1` | Entra `CIT-1` y no `CIT-2` (23,5 h) | `Procesamiento#segunAntelacion` |
| `antelacionHoras` | 24 y 72 | Entran las dos citas | `Procesamiento#segunAntelacion` |
| Buzón | Paciente sin recordatorios enviados | Lista vacía, no error | `Buzon#noMuestraProgramados` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Procesar dos veces seguidas | La segunda pasada no programa ni envía nada | `Procesamiento#sinDuplicar` |
| Consultar el buzón | Solo lee: no marca nada como leído (D-43) | `Buzon#consultarNoMarcaComoLeida` |
| Marcar como leído dos veces | La segunda no cambia nada | `Buzon#marcaComoLeida` |
| Recordatorio inexistente, de otro paciente o sin enviar | El mismo error en los tres casos | `Buzon#marcarNoEncontrada` |
| Instrucciones de una cita ajena frente a una inexistente | El mismo error | `Instrucciones#mismoErrorAjenaOInexistente` |
| Un paciente sin el dato del canal en el procesamiento | Esa cita se omite y las demás se envían | `Procesamiento#omiteSinContacto` |

### Combinación

| Caso | `idCita` | Estado | Antelación | Canal | Solicitante / recordatorio | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V4 | V5/V6/V7 | — | Recordatorio programado con las instrucciones de la prueba y enviado a la dirección de cada canal | `ProgramacionYEnvio#programaYRemite`, `ProgramacionYEnvio#direccionPorCanal` |
| C2 | V1 | V2 | V4 | V5 | V9 + V10 | Sale en el buzón como `ENVIADA` y pasa a `LEIDA` al marcarlo | `Buzon#marcaComoLeida` |
| C3 | V11 | — | — | — | V9 | Nombre de la prueba y su preparación | `Instrucciones#propias` |
| C4 | **NV1** | — | V4 | V5 | — | `IllegalArgumentException` | `ProgramacionYEnvio#citaInexistente` |
| C5 | V1 | **NV2/NV3** | V4 | V5 | — | `IllegalStateException`; el procesamiento las ignora | `ProgramacionYEnvio#estadoNoProgramable`, `Procesamiento#ignoraEstados` |
| C6 | V1 | V2 | **NV4** | V5 | — | `IllegalArgumentException` | `ProgramacionYEnvio#antelacionNoValida` |
| C7 | V1 | V2 | V4 | **NV5** | — | `IllegalArgumentException` con el dato que falta | `ProgramacionYEnvio#canalSinContacto` |
| C8 | V1 | **NV6** | V4 | V5 | — | No se envía y el recordatorio queda anulado | `ProgramacionYEnvio#citaCanceladaDespuesDeProgramar` |
| C9 | — | — | — | — | **NV8** | `SecurityException` | `Buzon#marcarSinSolicitante` |
| C10 | — | — | — | — | **NV9** | `SecurityException` en el buzón y en las instrucciones | `Buzon#buzonAjeno`, `Instrucciones#enNombreDeOtro` |
| C11 | — | — | — | — | V9 + **NV10/NV11/NV12** | `IllegalArgumentException` (mismo mensaje) | `Buzon#marcarNoEncontrada` |
| C12 | **NV13/NV14** | — | — | — | V9 | `IllegalArgumentException` (mismo mensaje) | `Instrucciones#mismoErrorAjenaOInexistente` |

---

## CU06 · Notificación de disponibilidad de informes

`paciente/informes/AvisosInformesServiceTest` · operaciones `procesarInformesDisponibles(canal)`, `consultarAvisos(idPaciente)` y `marcarComoLeido(idPaciente, idAviso)`

Reloj fijo en el test: 10/12/2026 9:30. Un informe está **disponible** cuando su versión vigente está firmada (CU18, D-23); el envío se simula con un doble de prueba que se puede hacer fallar.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| Estado del informe | V1: firmado y sin avisar · V2: corrección firmada (versión nueva) | NV1: solo borrador · NV2: ya avisado |
| `canal` | V3: `APP_MOVIL` · V4: `CORREO_ELECTRONICO` con correo · V5: `SMS` con teléfono | NV3: `null` · NV4: correo o SMS sin ese dato de contacto |
| Paciente del informe | V6: con ficha | NV5: sin ficha |
| `idPaciente` (consultar y marcar) | V7: paciente identificado (`PAC-1`) | NV6: `null`, vacío o en blanco · NV7: inexistente (`PAC-NO`) · NV8: no es paciente (`MED-1`) |
| `idAviso` (marcar) | V8: aviso suyo | NV9: `null`, vacío o en blanco · NV10: inexistente · NV11: de otro paciente |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Versiones firmadas sin avisar | Varias a la vez | Solo se avisa de la vigente | `#soloVigente` |
| Contacto del paciente | Sin correo / con correo; sin teléfono / con teléfono | Se avisa solo cuando existe el dato del canal | `#contactoPorCanal` |
| Avisos del paciente | Ninguno | Lista vacía, no error | `#soloLosSuyos` |
| Marcar como leído | Dos veces el mismo aviso | No falla y sigue `LEIDA` | `#idempotente` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Segunda pasada sobre un informe ya avisado | No se repite el aviso | `#sinDuplicados` |
| Borrador de una corrección sobre un informe firmado | No tapa la versión firmada | `#borradorDeCorreccion` |
| El envío falla | No se guarda el aviso y se reintenta en la siguiente pasada | `#envioRechazado` |
| Prueba de un tipo que no está en el catálogo | Se muestra un nombre genérico | `#pruebaSinTipo` |
| Consultar los avisos | No los marca como leídos | `#consultarSoloLee` |
| Aviso inexistente frente a aviso de otro paciente | El mismo `SecurityException`, sin revelar si existe | `#errores` |

### Combinación

| Caso | Informe | Canal / contacto | Paciente | Resultado esperado | Test |
|---|---|---|---|---|---|
| C1 | V1 | V3 | V6 | Aviso enviado por el canal indicado y guardado | `#informeFirmado` |
| C2 | V2 | V3 | V6 | Aviso nuevo de informe actualizado | `#correccion` |
| C3 | V1 (varios) | V3 | V6 | Avisos en el orden en que se firmaron | `#ordenDeFirma` |
| C4 | V1 | V4/V5 | V6 | Aviso enviado | `#contactoPorCanal` |
| C5 | **NV1** | V3 | V6 | Ningún aviso | `#borradorNoAvisa` |
| C6 | **NV2** | V3 | V6 | Ningún aviso nuevo | `#sinDuplicados` |
| C7 | V1 | **NV3** | V6 | `IllegalArgumentException` | `#canalObligatorio` |
| C8 | V1 | **NV4** | V6 | No se avisa | `#contactoPorCanal` |
| C9 | V1 | V3 | **NV5** | No se avisa y cuenta como no avisado | `#pacienteSinFicha` |

| Caso | `idPaciente` | `idAviso` | Resultado esperado | Test |
|---|---|---|---|---|
| C10 | V7 | — | Sus avisos, el más reciente primero, con la cita para abrir la prueba en el CU07 | `#consultar` |
| C11 | V7 | V8 | Aviso `LEIDA` | `#marcarLeido` |
| C12 | **NV6/NV7/NV8** | — | `SecurityException` | `#sinPermiso` |
| C13 | **NV6/NV7** | V8 | `SecurityException` | `#errores` |
| C14 | V7 | **NV9** | `IllegalArgumentException` | `#errores` |
| C15 | V7 | **NV10/NV11** | `SecurityException` | `#errores` |

---

## CU07 · Consulta del historial de pruebas realizadas

`paciente/historial/HistorialPruebasServiceTest` · operaciones `consultarHistorial(idPaciente)` y `consultarPrueba(idPaciente, idCita)` · control de acceso en `paciente/ControlAccesoPacienteRegistradoTest`

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idPaciente` | V1: paciente con ficha (`PAC-1`) | NV1: vacío · NV2: desconocido (`PAC-99`) · NV3: otro rol (`MED-1`) · NV4: con otras mayúsculas (`pac-1`) |
| `idCita` | V2: prueba del propio paciente | NV5: vacío · NV6: prueba de otro paciente · NV7: cita inexistente |
| Tipo de cita | V3: prueba diagnóstica | NV8: consulta médica |
| Estado de la prueba | V4: `REALIZADA` | NV9: `PROGRAMADA` · NV10: `REPROGRAMADA` · NV11: `CANCELADA` |
| Informe | V5: con versión firmada · V6: sin informe firmado (solo borrador) | — |
| Tipo de prueba | V7: del catálogo | V8: sin solicitud o fuera del catálogo (sale con un nombre genérico) |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Historial | Paciente sin pruebas realizadas (`PAC-3`) | Historial vacío, sin error | `Historial#sinPruebas` |
| Orden | Dos pruebas con la misma fecha | Se ordenan por identificador, siempre igual | `Orden#mismaFecha` |
| Fecha de la prueba | Sin registro de realización | Se usa la fecha de la cita | `Orden#fechaDeRealizacion` |
| `idCita` | `null`, `""` y `"   "` | `IllegalArgumentException` | `Detalle#sinCita` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario no paciente **y** cita vacía | `SecurityException`: el permiso se comprueba antes que los datos | `Acceso#permisoAntesQueDatos` |
| Prueba de otro paciente frente a prueba inexistente | El mismo error, sin identificadores | `Acceso#pruebaAjenaOInexistente` |
| Informe corregido (varias versiones) | Se ve la última versión firmada, no la primera | `Detalle#informeVigente` |
| Corrección del informe todavía en borrador | Sigue viéndose la versión firmada, nunca el borrador nuevo | `Detalle#correccionEnBorrador` |
| Solo hay un borrador | No se ve contenido del informe | `Detalle#soloBorrador`, `Historial#informeDisponible` |
| Prueba sin solicitud o con tipo fuera del catálogo | Sale con el nombre genérico "Prueba diagnóstica" | `Detalle#tipoDesconocido` |
| Servicio construido con dependencias `null` | `NullPointerException` | `#dependenciasObligatorias`, `ControlAccesoPacienteRegistradoTest#sinRegistro` |

### Combinación

| Caso | `idPaciente` | `idCita` | Tipo | Estado | Resultado esperado | Test |
|---|---|---|---|---|---|---|
| C1 | V1 | — | — | V4 | Historial con solo sus pruebas realizadas, de la más reciente a la más antigua, indicando cuáles tienen informe | `Historial#soloRealizadasDelPaciente`, `Orden#masRecientePrimero`, `Historial#informeDisponible` |
| C2 | V1 | V2 | V3 | V4 (con V5) | Detalle con el resultado de la última versión firmada | `Detalle#informeVigente` |
| C3 | **NV1–NV4** | V2 | V3 | V4 | `SecurityException` en el historial y en el detalle | `Acceso#noPaciente`, `ControlAccesoPacienteRegistradoTest#noPaciente` |
| C4 | V1 | **NV5** | | | `IllegalArgumentException` | `Detalle#sinCita` |
| C5 | V1 | **NV6** | V3 | V4 | `SecurityException` | `Acceso#pruebaAjenaOInexistente` |
| C6 | V1 | **NV7** | | | `SecurityException` (mismo mensaje que C5) | `Acceso#pruebaAjenaOInexistente` |
| C7 | V1 | V2 | **NV8** | V4 | `IllegalArgumentException` | `Detalle#noEsPrueba` |
| C8 | V1 | V2 | V3 | **NV9/NV10/NV11** | `IllegalStateException` | `Detalle#noRealizada` |

---

## CU08 · Comunicar incidencias

`paciente/incidencias/ComunicacionIncidenciasServiceTest` · operaciones `consultarIncidencias(idPaciente)` y `comunicarIncidencia(idPaciente, datos)` (paciente)
`administracion/incidencias/GestionIncidenciasPacienteServiceTest` · operaciones `consultarIncidencias(idAdministrativo)` y `cerrarIncidencia(idAdministrativo, datos)` (Admisión)

Reloj fijo en los dos tests: 11/12/2026 10:00. El aviso a Admisión se simula con un doble de prueba que se puede hacer fallar (D-53).

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idPaciente` | V1: paciente identificado (`PAC-1`) | NV1: `null`, vacío o en blanco · NV2: no es paciente (`MED-1`) · NV3: inexistente (`PAC-99`) |
| `datos` | V2: con todos los campos | NV4: `null` |
| `idCita` | V3: cita suya, en cualquier estado | NV5: `null`, vacío o en blanco · NV6: de otro paciente · NV7: inexistente |
| `tipo` | V4: cualquiera del catálogo (`RETRASO`, `ATENCION`, `INFORMACION`, `INSTALACIONES`, `OTRA`) | NV8: `null` |
| `descripcion` | V5: de 1 a 1.000 caracteres sin contar los espacios de los extremos | NV9: `null`, vacía o en blanco · NV10: más de 1.000 caracteres |
| `claveEnvio` | V6: identificador nuevo | NV11: `null`, vacío o en blanco · NV12: ya usado |
| `idAdministrativo` | V7: personal de Admisión (`ADMVO-1`) | NV13: `null`, vacío, paciente (`PAC-1`) o médico (`MED-1`) |
| `idIncidencia` (cerrar) | V8: incidencia abierta | NV14: `null`, vacío o en blanco · NV15: inexistente · NV16: ya cerrada |
| `respuesta` (cerrar) | V9: de 1 a 500 caracteres | NV17: `null`, vacía o en blanco · NV18: más de 500 caracteres |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `descripcion` | 1.000 caracteres con espacios a los lados | Se acepta y se guarda sin los espacios (1.000) | `#descripcionLimite` |
| `descripcion` | 1.001 caracteres | `IllegalArgumentException` | `#descripcionLarga` |
| `respuesta` | 500 caracteres / 501 caracteres | Se cierra / `IllegalArgumentException` | `#respuestaLimite` |
| Incidencias en la bandeja de Admisión | Ninguna | Bandeja vacía, no error | `#vacia` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| El mismo formulario enviado dos veces (doble clic) | `IllegalStateException` y no se avisa otra vez | `#dobleEnvio` |
| Dos incidencias iguales con formularios distintos | Se comunican y se avisan las dos | `#dosIguales` |
| El aviso a Admisión falla | No se guarda y el mismo formulario sirve para reintentar | `#avisoFalla` |
| Guardar falla después del aviso | Se relanza el error y se libera el identificador de envío | `#guardarFalla` |
| Cita de otro paciente frente a cita inexistente | El mismo `SecurityException`, sin avisar a Admisión (D-39) | `#citaAjena` |
| La cita ya no está en el sistema | La incidencia se muestra sin fecha (paciente) o sin fecha ni tipo de cita (Admisión) | `#citaDesaparecida`, `#sinCita` |
| Usuario sin permiso | Se rechaza antes de mirar los datos | `#noPaciente`, `#noAdministrativo` |
| Cerrar una incidencia ya cerrada | `IllegalStateException` y no cambia la respuesta | `#yaCerrada` |
| Cada consulta del formulario | Un identificador de envío distinto | `#claveNueva` |

### Combinación

| Caso | `idPaciente` | `idCita` | `tipo` | `descripcion` | `claveEnvio` | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | V5 | V6 | Incidencia abierta, con la fecha del servidor, y aviso a Admisión sin la descripción | `#comunica` |
| C2 | V1 | V3 (cada estado) | V4 | V5 | V6 | Se comunica | `#cualquierEstado` |
| C3 | V1 | V3 | V4 (cada tipo) | V5 | V6 | Se comunica | `#cadaTipo` |
| C4 | **NV1/NV2/NV3** | — | — | — | — | `SecurityException` | `#noPaciente` |
| C5 | V1 | **NV4** (sin datos) | — | — | — | `IllegalArgumentException` | `#sinDatos` |
| C6 | V1 | **NV5** | V4 | V5 | V6 | `IllegalArgumentException` | `#sinCita` |
| C7 | V1 | **NV6/NV7** | V4 | V5 | V6 | `SecurityException` | `#citaAjena` |
| C8 | V1 | V3 | **NV8** | V5 | V6 | `IllegalArgumentException` | `#sinTipo` |
| C9 | V1 | V3 | V4 | **NV9** | V6 | `IllegalArgumentException` | `#sinDescripcion` |
| C10 | V1 | V3 | V4 | **NV10** | V6 | `IllegalArgumentException` | `#descripcionLarga` |
| C11 | V1 | V3 | V4 | V5 | **NV11** | `IllegalArgumentException` | `#sinClave` |
| C12 | V1 | V3 | V4 | V5 | **NV12** | `IllegalStateException` | `#dobleEnvio` |

| Caso | `idAdministrativo` | `idIncidencia` | `respuesta` | Resultado esperado | Test |
|---|---|---|---|---|---|
| C13 | V7 | — | — | Abiertas de la más antigua a la más reciente, con la descripción, el paciente y la cita | `#abiertas` |
| C14 | V7 | V8 | V9 | Queda cerrada con la respuesta, quién y cuándo; el paciente la ve con su estado | `#cierra`, `#verEstado` |
| C15 | **NV13** | — | — | `SecurityException` | `#noAdministrativo` |
| C16 | V7 | — (sin datos) | — | `IllegalArgumentException` | `#sinDatos` |
| C17 | V7 | **NV14** | V9 | `IllegalArgumentException` | `#sinIncidencia` |
| C18 | V7 | **NV15** | V9 | `IllegalArgumentException` | `#noExiste` |
| C19 | V7 | **NV16** | V9 | `IllegalStateException` | `#yaCerrada` |
| C20 | V7 | V8 | **NV17** | `IllegalArgumentException` | `#sinRespuesta` |
| C21 | V7 | V8 | **NV18** | `IllegalArgumentException` | `#respuestaLimite` |

---

## CU09 · Responder encuesta de satisfacción

`paciente/encuestas/EncuestaSatisfaccionServiceTest` · operaciones `responder(idPaciente, DatosEncuesta(idPrueba, puntuacion, comentario))` y `consultarEncuestas(idPaciente)`

Reloj fijo en el test: `AHORA` = 13/12/2026 10:00. Una prueba realizada es una cita de prueba diagnóstica en estado `REALIZADA`, como en el CU07 (D-57).

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idPaciente` | V1: paciente identificado (`PAC-1`) | NV1: vacío o usuario que no es paciente (`MED-1`) |
| `datos` | V2: objeto con datos | NV2: `null` |
| `idPrueba` | V3: prueba del propio paciente | NV3: vacío · NV4: prueba de otro paciente (`PAC-2`) · NV5: prueba inexistente |
| Tipo de la cita | V4: prueba diagnóstica | NV6: consulta médica |
| Estado de la prueba | V5: `REALIZADA` | NV7: `PROGRAMADA`, `REPROGRAMADA` o `CANCELADA` |
| Respuesta previa | V6: sin respuesta | NV8: ya respondida |
| `puntuacion` | V7: entero de 1 a 5 | NV9: `null` · NV10: menor que 1 o mayor que 5 |
| `comentario` | V8: vacío o `null` (sin comentario) · V9: de 1 a 500 caracteres | NV11: más de 500 caracteres |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `puntuacion` | 1 y 5 | Se acepta | `Puntuacion#puntuacionEnLosLimites` |
| `puntuacion` | 0, 6 y −1 | `IllegalArgumentException` y no se guarda nada | `Puntuacion#puntuacionFueraDeLimites` |
| `comentario` | 500 caracteres | Se acepta entero | `Puntuacion#longitudDelComentario` |
| `comentario` | 501 caracteres | `IllegalArgumentException` | `Puntuacion#longitudDelComentario` |
| `comentario` | Solo espacios | Se guarda como sin comentario | `Puntuacion#sinComentario` |
| Listado | Pruebas realizadas de distintas fechas | De la más reciente a la más antigua | `SoloRealizadas#listado` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos `null` | `SecurityException`: el permiso se comprueba antes que los datos | `Permisos#noPaciente` |
| Prueba de otro paciente frente a prueba inexistente | El mismo error, sin el identificador, y no se guarda nada (D-39) | `Permisos#pruebaAjenaOInexistente` |
| Valorar dos veces la misma prueba | La segunda falla y se conserva la primera | `UnaPorPrueba#segundaRespuesta` |
| 8 respuestas a la vez a la misma prueba | Solo se registra una | `UnaPorPrueba#respuestasSimultaneas` |
| Consulta médica realizada | No tiene encuesta: `IllegalArgumentException` | `SoloRealizadas#consulta` |
| Prueba sin registro de realización o con un tipo fuera del catálogo | Usa la fecha de la cita y un nombre genérico, sin fallar | `SoloRealizadas#datosIncompletos` |
| Registro con identificadores vacíos o respuesta `null` | Listas vacías y `NullPointerException`; rechaza una segunda respuesta | `UnaPorPrueba#registro` |
| Servicio o resultados con datos obligatorios `null` o puntuación fuera de 1 a 5 | `NullPointerException` / `IllegalArgumentException` | `FabricaYModelo#obligatorios` |

### Combinación

| Caso | `idPaciente` | `idPrueba` | Tipo | Estado | Previa | `puntuacion` | `comentario` | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | V5 | V6 | V7 | V9 | Respuesta guardada con el momento; la prueba pasa a valoradas | `Puntuacion#conComentario`, `UnaPorPrueba#pasaARespondidas` |
| C2 | V1 | V3 | V4 | V5 | V6 | V7 | V8 | Se guarda sin comentario | `Puntuacion#sinComentario` |
| C3 | **NV1** | V3 | V4 | V5 | V6 | V7 | V8 | `SecurityException` | `Permisos#noPaciente` |
| C4 | V1 | `datos = null` (**NV2**) | | | | | | `IllegalArgumentException` | `Puntuacion#faltanDatos` |
| C5 | V1 | **NV3** | | | | V7 | V8 | `IllegalArgumentException` | `Puntuacion#faltanDatos` |
| C6 | V1 | **NV4/NV5** | V4 | V5 | V6 | V7 | V8 | `SecurityException` (el mismo mensaje en los dos) | `Permisos#pruebaAjenaOInexistente` |
| C7 | V1 | V3 | **NV6** | V5 | V6 | V7 | V8 | `IllegalArgumentException` | `SoloRealizadas#consulta` |
| C8 | V1 | V3 | V4 | **NV7** | V6 | V7 | V8 | `IllegalStateException` | `SoloRealizadas#noRealizada` |
| C9 | V1 | V3 | V4 | V5 | **NV8** | V7 | V8 | `IllegalStateException` | `UnaPorPrueba#segundaRespuesta` |
| C10 | V1 | V3 | V4 | V5 | V6 | **NV9** | V8 | `IllegalArgumentException` | `Puntuacion#faltanDatos` |
| C11 | V1 | V3 | V4 | V5 | V6 | **NV10** | V8 | `IllegalArgumentException` | `Puntuacion#puntuacionFueraDeLimites` |
| C12 | V1 | V3 | V4 | V5 | V6 | V7 | **NV11** | `IllegalArgumentException` | `Puntuacion#longitudDelComentario` |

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

---

## CU15 · Consulta del estado de las solicitudes de pruebas

`medico/solicitudes/ConsultaSolicitudesServiceTest` · operación `consultarSolicitudes(idMedico, filtroPaciente, fechaInicio, fechaFin, estado)`

### Clases de equivalencia

| Parámetro / elemento | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado (`MED-1`) | NV1: vacío · NV2: médico no autorizado (`MED-2`) |
| `filtroPaciente` | V2: sin filtro · V3: paciente, sin distinguir mayúsculas ni espacios | — |
| `fechaInicio` / `fechaFin` | V4: sin fechas · V5: el mismo día | — |
| `estado` | V6: sin filtro · V7: un estado | — |
| Solicitudes del repositorio | V8: las del médico | — (las de otro médico no salen) |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `fechaInicio` y `fechaFin` | El mismo día (11/11) | Entra la solicitud de ese día: las dos fechas se incluyen | `#aplicaFiltros` |
| `filtroPaciente` | `" pac-2 "` | Filtra por `PAC-2` | `#aplicaFiltros` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario no autorizado | `SecurityException` antes de leer el repositorio | `#requiereMedicoAutorizadoAntesDeLeer` |
| Solicitudes de otro médico en el repositorio | No salen: solo se busca por el médico que consulta | `#soloSolicitudesDelMedico` |
| Modificar la lista devuelta | `UnsupportedOperationException` | `#soloSolicitudesDelMedico` |

### Combinación

| Caso | `idMedico` | Paciente | Fechas | Estado | Resultado esperado | Test |
|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V4 | V6 | Sus tres solicitudes, de la más reciente a la más antigua | `#soloSolicitudesDelMedico` |
| C2 | V1 | V3 | V5 | V7 | Solo `SOL-2` | `#aplicaFiltros` |
| C3 | **NV1/NV2** | — | — | — | `SecurityException`, sin leer el repositorio | `#requiereMedicoAutorizadoAntesDeLeer` |

---

## CU16 · Gestión de agendas de realización disponibles

`medico/agendas/GestionAgendasServiceTest` · operaciones `bloquearHueco(idMedico, DatosHueco(idAgenda, inicioHueco, motivo))`, `desbloquearHueco(idMedico, DatosHueco)` y `consultarAgenda(idMedico, idAgenda)` · modelo en `agenda/AgendaRealizacionTest`

En el test: reloj fijo el 16/11/2026, y la agenda `AG-1` va de 9:00 a 10:00 en huecos de 15 minutos (9:00, 9:15, 9:30 y 9:45).

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado y responsable de la agenda (`MED-1`) | NV1: vacío · NV2: usuario que no es médico (`ADM-1`) · NV3: médico que no es el responsable (`MED-2`) |
| `datos` | V2: objeto con datos | NV4: `null` |
| `idAgenda` | V3: agenda existente | NV5: vacío · NV6: agenda inexistente (`AG-99`) |
| Estado de la agenda | V4: `DISPONIBLE` | NV7: `REALIZADA` |
| Fecha de la agenda | V5: hoy o posterior | NV8: anterior a hoy |
| `inicioHueco` | V6: inicio de un hueco de la jornada | NV9: `null` · NV10: fuera de la jornada · NV11: dentro de la jornada pero no es inicio de hueco |
| Estado del hueco | V7: libre (para bloquear) · V8: bloqueado (para desbloquear) | NV12: ya bloqueado (al bloquear) · NV13: libre (al desbloquear) · NV14: con una cita activa (al bloquear) |
| `motivo` (al bloquear) | V9: texto no vacío | NV15: vacío |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `inicioHueco` | 9:45, el último hueco de la jornada | Se gestiona | `GestionPorElResponsable#ultimoHuecoDeLaJornada` |
| `inicioHueco` | 8:45 (antes de empezar), 9:10 (no es inicio de hueco) y 10:00 (fin de la jornada) | `IllegalArgumentException` | `DisponibilidadYPlanificacion#horasLimite` |
| Fecha de la agenda | Hoy | Se gestiona | `GestionPorElResponsable#agendaDeHoy` |
| Fecha de la agenda | Ayer | No es gestionable y no se modifica (`IllegalArgumentException`) | `AgendasNoRealizadas#agendaDeAyer` |
| Duración del hueco | 0 y −15 minutos / 60 minutos (la jornada entera) | `IllegalArgumentException` al crear la agenda / un solo hueco | `AgendaRealizacionTest$Construccion#duracionLimite` |
| Jornada | Justa para un hueco / con un hueco incompleto al final | Un hueco / el incompleto no se ofrece | `AgendaRealizacionTest$Huecos#unSoloHueco`, `#huecoIncompleto` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos con una agenda que no existe | `SecurityException`: no se revela si la agenda existe | `Permisos#permisosAntesQueDatos` |
| Bloquear un hueco que ya tiene una cita programada | `IllegalStateException` (conflicto de planificación) | `DisponibilidadYPlanificacion#noSeBloqueaHuecoOcupado` |
| Huecos con citas canceladas | No cuentan como ocupados | `DisponibilidadYPlanificacion#huecosOcupadosPorCitas` |
| Bloquear dos veces o desbloquear un hueco libre | `IllegalStateException` y solo un guardado | `DisponibilidadYPlanificacion#transicionesInvalidasDelHueco` |
| Modificar la lista de bloqueos o el resultado desde fuera | No se puede; el resultado no lleva datos de pacientes | `AgendaRealizacionTest$Bloqueos#bloqueosInmutables`, `ConstruccionYResultado#resultadoInmutable` |
| Servicio construido con dependencias `null` | `NullPointerException` | `ConstruccionYResultado#constructorExigeDependencias` |

### Combinación

| Caso | `idMedico` | `idAgenda` | Agenda | `inicioHueco` | Hueco | `motivo` | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4, V5 | V6 | V7 | V9 | Hueco bloqueado con su motivo y guardado | `GestionPorElResponsable#bloqueaHuecoLibre` |
| C2 | V1 | V3 | V4, V5 | V6 | V8 | — | Hueco libre de nuevo | `GestionPorElResponsable#desbloqueaHuecoBloqueado` |
| C3 | **NV1/NV2** | V3 | V4, V5 | V6 | V7 | V9 | `SecurityException` al consultar, bloquear y desbloquear; no se guarda | `Permisos#usuarioSinPermisosDeMedico` |
| C4 | **NV3** | V3 | V4, V5 | V6 | V7 | V9 | Puede consultar la agenda, pero modificarla da `SecurityException` | `Permisos#medicoNoModificaAgendaAjena` |
| C5 | V1 | `datos = null` (**NV4**) | | | | | `IllegalArgumentException` | `DisponibilidadYPlanificacion#datosIncorrectos` |
| C6 | V1 | **NV5/NV6** | | V6 | | V9 | `IllegalArgumentException` | `DisponibilidadYPlanificacion#datosIncorrectos` |
| C7 | V1 | V3 | **NV7** | V6 | V7 | V9 | No se consulta como disponible ni se modifica (`IllegalStateException`) | `AgendasNoRealizadas#agendaRealizada` |
| C8 | V1 | V3 | V4, **NV8** | V6 | V7 | V9 | `IllegalArgumentException` | `AgendasNoRealizadas#agendaDeAyer` |
| C9 | V1 | V3 | V4, V5 | **NV9** | | V9 | `IllegalArgumentException` | `DisponibilidadYPlanificacion#datosIncorrectos` |
| C10 | V1 | V3 | V4, V5 | **NV10/NV11** | | V9 | `IllegalArgumentException` | `DisponibilidadYPlanificacion#horasLimite` |
| C11 | V1 | V3 | V4, V5 | V6 | **NV12/NV13** | V9 | `IllegalStateException` | `DisponibilidadYPlanificacion#transicionesInvalidasDelHueco` |
| C12 | V1 | V3 | V4, V5 | V6 | **NV14** | V9 | `IllegalStateException` | `DisponibilidadYPlanificacion#noSeBloqueaHuecoOcupado` |
| C13 | V1 | V3 | V4, V5 | V6 | V7 | **NV15** | `IllegalArgumentException` | `DisponibilidadYPlanificacion#datosIncorrectos` |

---

## CU17 · Consulta de agendas de realización disponibles

`medico/agendas/ConsultaAgendasServiceTest` · operación `consultarAgendas(idMedico, DatosConsultaAgendas(desde, hasta, modalidad, codigoTipoPrueba, idSalaOEquipo))`

Reloj fijo en el test: 16/11/2026 10:00. Agendas: `AG-HOY` (hoy de 9:30 a 10:30), `AG-RX` y `AG-RX-TARDE` (mañana), `AG-TAC` (pasado mañana), `AG-AYER` y `AG-REALIZADA`; en `AG-RX` el hueco de las 9:15 está bloqueado y el de las 9:30 tiene una cita.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado (`MED-1`, `MED-2`) | NV1: `null`, vacío o en blanco · NV2: usuario que no es médico (`ADM-1`) |
| `datos` | V2: objeto con datos (también sin filtros) | NV3: `null` |
| `desde` / `hasta` | V3: sin indicar · V4: `desde` hoy o posterior y `hasta` igual o posterior | NV4: `desde` anterior a hoy · NV5: `hasta` anterior a `desde` |
| `modalidad` | V5: sin indicar · V6: modalidad con agendas | — (una modalidad sin agendas da un resultado vacío) |
| `codigoTipoPrueba` | V7: del catálogo · V8: vacío o en blanco (no filtra) | NV6: fuera del catálogo |
| `idSalaOEquipo` | V9: sala existente, con o sin espacios alrededor | — (una sala que no existe da un resultado vacío) |
| Agenda | V10: no realizada, de hoy en adelante | NV7: de ayer · NV8: `REALIZADA` · NV9: de hoy y ya terminada |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Fecha de la agenda | Hoy / ayer | Aparece / no aparece | `#agendaDeHoyAparece`, `#agendaDeAyerNoAparece` |
| Huecos de hoy (ahora = 10:00) | 9:30 y 9:45 (ya empezados) / 10:00 y 10:15 | No se muestran / se muestran | `#huecosVigentesDeHoy` |
| `desde` | Ayer | `IllegalArgumentException` | `#desdeAyer` |
| `desde` y `hasta` | El mismo día | Solo las agendas de ese día | `#unSoloDia` |
| `hasta` | Anterior a `desde` | `IllegalArgumentException` | `#hastaAnteriorADesde` |
| Rango de fechas | Mañana a pasado mañana | Solo las agendas de esos días | `#rangoDeFechas` |
| Huecos libres | Agenda con 0 libres | Se muestra igualmente, con 0 libres | `#agendaCompletaSeMuestra` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Sin ninguna agenda | Resultado vacío, no error | `#sinAgendasResultadoVacio` |
| Tipo de prueba `null`, vacío o en blanco | No filtra | `#tipoDePruebaVacioNoFiltra` |
| Tipo de prueba y modalidad incompatibles | Los filtros se combinan y no hay resultados | `#filtrosIncompatibles` |
| Usuario sin permisos **y** datos `null` | `SecurityException`: los permisos van antes que los datos | `#permisosAntesQueDatos` |
| Consultar | No guarda nada en agendas ni en citas y los bloqueos siguen igual | `#noGuardaNada` |
| Consultar dos veces seguidas | El mismo resultado | `#consultaRepetible` |
| Servicio construido con dependencias `null` | `NullPointerException` | `#dependenciasNulas` |

### Combinación

| Caso | `idMedico` | Fechas | Modalidad / tipo | Sala | Resultado esperado | Test |
|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V5 | — | Agendas no realizadas de hoy en adelante, ordenadas por fecha y hora, con sala, modalidad, médico, fecha y estado de cada hueco | `#sinFiltrosOrdenadas`, `#informacionDeLaAgenda`, `#estadoDeLosHuecos` |
| C2 | V1 | V3 | V6 | — | Solo las agendas de esa modalidad | `#filtroPorModalidad`, `#modalidadSinAgendas` |
| C3 | V1 | V3 | V7 | — | El tipo se traduce a su modalidad | `#filtroPorTipoDePrueba` |
| C4 | V1 | V3 | V5 | V9 | Solo las agendas de esa sala | `#filtroPorSala`, `#salaInexistente` |
| C5 | V1 (`MED-2`) | V3 | V5 | — | Ve todas las agendas, pero solo son gestionables las suyas | `#otroMedicoVeTodas` |
| C6 | **NV1/NV2** | V3 | V5 | — | `SecurityException` | `#sinPermisos` |
| C7 | V1 | `datos = null` (**NV3**) | | | `IllegalArgumentException` | `#datosNulos` |
| C8 | V1 | **NV4** | V5 | — | `IllegalArgumentException` | `#desdeAyer` |
| C9 | V1 | **NV5** | V5 | — | `IllegalArgumentException` | `#hastaAnteriorADesde` |
| C10 | V1 | V3 | **NV6** | — | `IllegalArgumentException` | `#tipoDePruebaInexistente` |
| C11 | V1 | V3 | V5 | — | Las agendas **NV7**, **NV8** y **NV9** no aparecen | `#agendaDeAyerNoAparece`, `#agendaRealizadaNoAparece`, `#agendaDeHoyTerminada` |

---

## CU18 · Creación de informes de las pruebas

`medico/informes/CreacionInformesServiceTest` · operaciones `consultarPrueba(idMedico, idCita)`, `guardarBorrador(idMedico, DatosInforme(idCita, hallazgos, conclusion, recomendaciones))`, `firmarInforme(idMedico, idCita)` y `crearNuevaVersion(idMedico, idCita)`

Reloj fijo en el test: 20/11/2026 10:00. La prueba `CITA-RX` está realizada (CU20) y es de `PAC-1`, a cargo de `MED-1`.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico a cargo del paciente (`MED-1`) | NV1: `null`, vacío o en blanco · NV2: no es médico (`ADMVO-1`, `PAC-1`) · NV3: médico sin el paciente a su cargo (`MED-2`) |
| `datos` | V2: objeto con datos | NV4: `null` |
| `idCita` | V3: prueba realizada con registro de realización y solicitud `REALIZADA` o `INFORMADA` | NV5: `null` o en blanco · NV6: inexistente · NV7: cita de consulta · NV8: prueba `PROGRAMADA` o `CANCELADA` · NV9: sin registro de realización, sin solicitud o de un tipo fuera del catálogo · NV10: cita, realización y solicitud que no cuadran |
| `hallazgos`, `conclusion`, `recomendaciones` | V4: texto de 1 a 4.000 caracteres · V5: en blanco en un borrador (se guarda `null`) | NV11: más de 4.000 caracteres · NV12: en blanco al firmar |
| Estado del informe | V6: sin informe (crear) · V7: borrador del autor (actualizar o firmar) · V8: firmado (nueva versión) | NV13: firmado (modificar o firmar) · NV14: sin borrador (firmar) · NV15: borrador o sin informe (nueva versión) · NV16: borrador de otro médico |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Cada apartado | 4.000 caracteres / 4.001 | Se acepta / `IllegalArgumentException` | `#longitudMaxima` |
| Apartados de un borrador | En blanco | Se guarda con el apartado a `null` | `#borradorIncompleto` |
| Versión | Primer borrador | Versión 1, sin espacios de sobra | `#primerBorrador` |
| Versión | Firmar la versión 2 | Las dos quedan firmadas y la solicitud sigue `INFORMADA` | `#firmarSegundaVersion` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos `null` | `SecurityException`: los permisos van antes que los datos | `#permisosAntesQueDatos` |
| Prueba de un paciente ajeno frente a prueba inexistente | El mismo mensaje de error (no se revela si existe) | `#pacienteNoACargo` |
| Guardar otra vez | Actualiza el mismo borrador, sin otra versión | `#actualizarBorrador` |
| Nueva versión en borrador | Sigue vigente la última firmada; sin firmar no hay vigente | `#informeVigente` |
| Otro médico a cargo del paciente | Ve la prueba y quién redacta, pero no el contenido del borrador | `#otroMedicoNoVeElBorrador` |
| Varios primeros borradores a la vez (también con dos instancias del servicio) | Una sola versión 1 | `#borradoresALaVez` |
| Dos firmas o dos nuevas versiones a la vez | Solo una sale bien y no hay dos borradores | `#firmasYVersionesALaVez` |
| Servicio construido con dependencias `null` | `NullPointerException` | `#dependenciasObligatorias` |

### Combinación

| Caso | `idMedico` | `idCita` | Apartados | Estado del informe | Operación | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 | — | V6 | Consultar | Muestra la realización y se puede escribir | `#sinInforme` |
| C2 | V1 | V3 | V4 | V6 | Guardar | Borrador versión 1; la solicitud no cambia | `#primerBorrador` |
| C3 | V1 | V3 | V4 | V7 | Firmar | Firmado con su fecha; la solicitud pasa a `INFORMADA` | `#firmar` |
| C4 | V1 | V3 | — | V8 | Nueva versión | Borrador con el mismo contenido que apunta al firmado, que no cambia | `#nuevaVersion` |
| C5 | otro médico a cargo | V3 | — | V8 | Nueva versión | La crea y ese borrador es suyo | `#nuevaVersionDeOtroMedico` |
| C6 | **NV1/NV2** | V3 | V4 | V6 | Todas | `SecurityException`; no se guarda nada | `#usuarioNoAutorizado` |
| C7 | **NV3** | V3 | V4 | V6 | Guardar | `SecurityException` | `#pacienteNoACargo` |
| C8 | V1 | `datos = null` (**NV4**) | | | Guardar | `IllegalArgumentException` | `#datosDeLaCita` |
| C9 | V1 | **NV5/NV7** | V4 | — | Guardar y consultar | `IllegalArgumentException` | `#datosDeLaCita` |
| C10 | V1 | **NV6** | — | — | Consultar | `SecurityException` (mismo mensaje que C7) | `#pacienteNoACargo` |
| C11 | V1 | **NV8** | V4 | — | Guardar y consultar | `IllegalStateException` | `#pruebaNoRealizada` |
| C12 | V1 | **NV9** | — | — | Consultar | `IllegalStateException` | `#pruebaRealizadaIncompleta` |
| C13 | V1 | **NV10** | V4 | — | Guardar y consultar | `IllegalStateException` | `#estadosIncoherentes` |
| C14 | V1 | V3 | **NV11** | V6 | Guardar | `IllegalArgumentException` | `#longitudMaxima` |
| C15 | V1 | V3 | **NV12** | V7 | Firmar | `IllegalArgumentException`; sigue en borrador | `#firmarIncompleto` |
| C16 | V1 | V3 | V4 | **NV13** | Guardar y firmar | `IllegalStateException`; no cambia | `#firmadoCerrado` |
| C17 | V1 | V3 | — | **NV14** | Firmar | `IllegalStateException` | `#firmarSinBorrador` |
| C18 | V1 | V3 | — | **NV15** | Nueva versión | `IllegalStateException` | `#nuevaVersionNoPermitida` |
| C19 | otro médico a cargo | V3 | V4 | **NV16** | Guardar, firmar y nueva versión | Se rechaza (`SecurityException` o `IllegalStateException`) y nada cambia | `#otroMedicoNoLoToca` |

---

## CU19 · Consulta de informes e imágenes

`medico/consultainformes/ConsultaInformesServiceTest` · operaciones `buscarInformes(idMedico, FiltroInformes(idPaciente, desde, hasta, codigoTipoPrueba))`, `consultarInforme(idMedico, idCita)`, `consultarImagenes(idMedico, idCita)` y `tiposDePrueba()`

Reloj fijo en el test: 07/12/2026. El RIS/PACS es un simulador (D-42) al que se le pueden añadir estudios o hacer que no responda.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado (`MED-1`, `MED-2`) | NV1: vacío o en blanco · NV2: médico inexistente (`MED-9`) · NV3: con otras mayúsculas (`med-1`) |
| `idPaciente` (filtro) | V2: sin indicar · V3: paciente a su cargo, con o sin espacios alrededor | NV4: paciente de otro médico (`PAC-2`) · NV5: inexistente (`PAC-9`) |
| `desde` / `hasta` | V4: sin indicar, solo uno o los dos con `desde` ≤ `hasta` | NV6: `desde` posterior a `hasta` |
| `codigoTipoPrueba` | V5: sin indicar · V6: del catálogo | NV7: fuera del catálogo |
| `idCita` (abrir informe o imágenes) | V7: prueba de un paciente a su cargo con informe firmado | NV8: vacía o en blanco · NV9: prueba ajena (`C2`) · NV10: inexistente · NV11: sin informe o solo con un borrador |
| Estudio del PACS | V8: estudio de esa prueba | NV12: no hay estudio · NV13: el PACS no responde · NV14: estudio de otro paciente · NV15: estudio de otra prueba del mismo paciente |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `desde` = `hasta` = 03/12 | Los dos extremos incluidos | Solo la prueba del 03/12 | `#porFechas` |
| `desde` 02/12, `hasta` 04/12 | Intervalo que solo contiene el 03 | Solo la prueba del 03/12 | `#porFechas` |
| Solo `hasta` = 01/12 | El mismo día de la prueba | La prueba del 01/12 | `#porFechas` |
| `desde` = `hasta` = 05/12 | Prueba a las 23:59 | Cuenta en su día | `#porFechas` |
| Solo `desde` = 06/12 | El día siguiente a la última prueba | Lista vacía | `#porFechas` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Paciente ajeno frente a paciente inexistente en el filtro | El mismo error, sin decir cuál de los dos es | `#filtroPacienteAjeno` |
| Prueba ajena frente a prueba inexistente al abrir | El mismo error | `#pruebaAjena` |
| Nueva versión en borrador | Se sigue mostrando la firmada | `#nuevaVersionEnBorrador` |
| Nueva versión ya firmada | Se muestra esa y una sola fila por prueba | `#nuevaVersionFirmada` |
| Paciente dado de baja (CU24) | Sus informes se siguen viendo, marcados | `#deBaja`, `#activo` |
| El PACS no responde | Se avisa sin error y vuelve a funcionar cuando responde | `#pacsCaido` |
| Estudio del PACS de otro paciente o de otra prueba | No se muestra | `#estudioDeOtroPaciente`, `#estudioDeOtraPrueba` |
| Informe cuya cita ya no existe | No rompe el listado | `#datosIncoherentes` |

### Combinación

| Caso | `idMedico` | Filtro | `idCita` | PACS | Resultado esperado | Test |
|---|---|---|---|---|---|---|
| C1 | V1 | V2, V4, V5 | — | — | Solo los informes de sus pacientes, del más reciente al más antiguo, con los datos de la prueba, del catálogo y de la firma | `#soloSusPacientes`, `#orden`, `#datosDelResumen` |
| C2 | V1 | V3 | — | — | Solo los informes de ese paciente | `#porPaciente`, `#pacienteCompartido` |
| C3 | V1 | V6 | — | — | Solo los de ese tipo; el filtro ofrece los tipos del catálogo | `#porTipo`, `#tiposDePrueba` |
| C4 | V1 | V3 + V4 + V6 | — | — | Los filtros se combinan | `#combinados` |
| C5 | V1 | — | V7 | V8 | Informe vigente y estudio con sus series | `#conEstudio` |
| C6 | **NV1/NV2/NV3** | V2 | V7 | — | `SecurityException` al buscar, abrir y ver imágenes | `#medicoNoAutorizado` |
| C7 | V1 | **NV4/NV5** | — | — | `SecurityException` | `#filtroPacienteAjeno` |
| C8 | V1 | **NV6** | — | — | `IllegalArgumentException` | `#fechasAlReves` |
| C9 | V1 | **NV7** | — | — | `IllegalArgumentException` | `#tipoInexistente` |
| C10 | V1 | — | **NV8** | — | `IllegalArgumentException` | `#sinCita` |
| C11 | V1 | — | **NV9/NV10** | — | `SecurityException` | `#pruebaAjena` |
| C12 | V1 | — | **NV11** | — | No aparece y no se puede abrir ni ver sus imágenes | `#soloBorrador`, `#sinInforme` |
| C13 | V1 | — | V7 | **NV12** | Se avisa de que no hay estudio, sin error | `#sinEstudio` |
| C14 | V1 | — | V7 | **NV13** | Se avisa de que el PACS no responde, sin error | `#pacsCaido` |
| C15 | V1 | — | V7 | **NV14/NV15** | El estudio no se muestra | `#estudioDeOtroPaciente`, `#estudioDeOtraPrueba` |

---

## CU20 · Registro de realización de la prueba

`medico/realizacion/RegistroRealizacionServiceTest` · operaciones `consultarCita(idMedico, idCita)` y `registrarRealizacion(idMedico, DatosRealizacion(idCita, fechaHora, observaciones, preparacionConfirmada, consentimientoConfirmado))`

Reloj fijo en el test: 20/11/2026 10:00. El TAC exige preparación y consentimiento; la radiografía (Rx), ninguno.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado (`MED-1`, también con espacios alrededor) | NV1: `null` o en blanco · NV2: no es médico (`ADMVO-1`) |
| `datos` | V2: objeto con datos | NV3: `null` |
| `idCita` | V3: cita de prueba diagnóstica `PROGRAMADA` o `REPROGRAMADA` | NV4: `null`, en blanco o inexistente · NV5: cita de consulta · NV6: `CANCELADA` |
| Solicitud de la cita | V4: `PENDIENTE` o `CITADA`, del mismo paciente y de un tipo del catálogo | NV7: sin solicitud, inexistente o de un tipo fuera del catálogo · NV8: `REALIZADA`, `INFORMADA` o `CANCELADA` · NV9: de otro paciente |
| `fechaHora` | V5: desde el día de la cita hasta ahora | NV10: `null` · NV11: posterior a ahora · NV12: anterior al día de la cita |
| `observaciones` | V6: en blanco (se guarda `null`) · V7: de 1 a 1.000 caracteres | NV13: más de 1.000 caracteres |
| Preparación y consentimiento | V8: confirmados cuando el tipo los exige · V9: el tipo no exige ninguno | NV14: falta alguno de los que exige el tipo |
| Registro previo | V10: la cita no tiene ninguno | NV15: ya registrada |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `fechaHora` | Ahora mismo / un minuto después | Se registra / `IllegalArgumentException` | `#fechaFutura` |
| `fechaHora` | El día de la cita antes de su hora / el día anterior | Se registra / `IllegalArgumentException` | `#diaDeLaCita` |
| `observaciones` | 1.000 caracteres / 1.001 | Se guarda / `IllegalArgumentException` y la cita sigue `PROGRAMADA` | `#longitudObservaciones` |
| `observaciones` | En blanco / con espacios alrededor | `null` / sin los espacios | `#observacionesNormalizadas` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos `null` | `SecurityException`: los permisos van antes que los datos | `#permisosAntesQueDatos` |
| Registrar dos veces la misma cita | El segundo se rechaza y no cambia el primero | `#segundoRegistro` |
| Varias peticiones a la vez sobre la misma cita (también con dos instancias del servicio) | Solo una registra | `#registrosALaVez` |
| Cita cuya solicitud es de otro paciente | No se abre ni se registra; nada cambia | `#solicitudDeOtroPaciente` |
| Cita reprogramada con la solicitud aún `PENDIENTE` | Se puede realizar | `#reprogramadaYPendiente` |
| Servicio construido con dependencias `null` | `NullPointerException` | `#dependenciasObligatorias` |

### Combinación

| Caso | `idMedico` | `idCita` / solicitud | `fechaHora` | Observaciones | Requisitos | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 + V4 | V5 | V7 | V8 | Cita y solicitud `REALIZADA`; se guarda el registro completo y deja de ser registrable | `#registroCompleto`, `#confirmado` |
| C2 | V1 | V3 + V4 | — | — | — | La consulta devuelve el tipo, los requisitos y que es registrable | `#citaPendiente`, `#resultadoSinPreparacion` |
| C3 | **NV1/NV2** | V3 + V4 | V5 | V7 | V9 | `SecurityException`; la cita sigue `PROGRAMADA` | `#usuarioNoAutorizado` |
| C4 | V1 | `datos = null` (**NV3**) | | | | `IllegalArgumentException` | `#datosObligatorios` |
| C5 | V1 | **NV4** | V5 | V7 | V9 | `IllegalArgumentException` | `#citaNoExiste` |
| C6 | V1 | **NV5** | V5 | V7 | V9 | `IllegalArgumentException` | `#citaDeConsulta` |
| C7 | V1 | **NV6** | V5 | V7 | V9 | `IllegalStateException`; se consulta pero no es registrable | `#cancelada`, `#citaCancelada` |
| C8 | V1 | **NV7** | V5 | V7 | V9 | `IllegalStateException` | `#citaSinSolicitudValida` |
| C9 | V1 | **NV8** | V5 | V7 | V9 | `IllegalStateException`; nada cambia | `#estadoDeLaSolicitud`, `#cancelada` |
| C10 | V1 | **NV9** | V5 | V7 | V9 | `IllegalStateException` | `#solicitudDeOtroPaciente` |
| C11 | V1 | V3 + V4 | **NV10** | V7 | V9 | `IllegalArgumentException` | `#datosObligatorios` |
| C12 | V1 | V3 + V4 | **NV11/NV12** | V7 | V9 | `IllegalArgumentException` | `#fechaFutura`, `#diaDeLaCita` |
| C13 | V1 | V3 + V4 | V5 | **NV13** | V9 | `IllegalArgumentException` | `#longitudObservaciones` |
| C14 | V1 | V3 + V4 | V5 | V7 | **NV14** | `IllegalArgumentException`; nada cambia | `#faltaConfirmacion` |
| C15 | V1 | V3 + V4 + **NV15** | V5 | V7 | V9 | `IllegalStateException` | `#segundoRegistro`, `#citaRealizada` |

---

## CU21 · Registro de incidencias de la prueba

`medico/incidencias/RegistroIncidenciasServiceTest` · operaciones `consultarPrueba(idMedico, idCita)` y `registrarIncidencia(idMedico, DatosIncidencia(idCita, tipo, gravedad, descripcion, claveEnvio))`

Reloj fijo en el test: 30/11/2026 10:00. La `claveEnvio` la da cada consulta y evita que el mismo formulario se registre dos veces (doble clic).

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado, aunque no pidiera la prueba | NV1: `null`, vacío o en blanco · NV2: no es médico (`ADMVO-1`) · NV3: médico inexistente |
| `datos` | V2: objeto con datos | NV4: `null` |
| `tipo` | V3: `TECNICA`, `CLINICA` o `PACIENTE` | NV5: `null` |
| `gravedad` | V4: `LEVE`, `MODERADA`, `GRAVE` o `CRITICA` | NV6: `null` |
| `descripcion` | V5: de 1 a 1.000 caracteres sin contar los espacios de los extremos | NV7: vacía o solo con espacios · NV8: más de 1.000 caracteres |
| `claveEnvio` | V6: la de la última consulta, sin usar | NV9: `null`, vacía o en blanco · NV10: ya usada |
| `idCita` | V7: cita de prueba diagnóstica con solicitud del mismo paciente y de un tipo del catálogo | NV11: `null`, vacía o en blanco · NV12: inexistente · NV13: cita de consulta · NV14: sin solicitud · NV15: solicitud de otro paciente · NV16: tipo fuera del catálogo |
| Estado de la cita | V8: `REALIZADA` con su día ya llegado · V9: `PROGRAMADA` o `REPROGRAMADA` con su hora ya alcanzada | NV17: `CANCELADA` · NV18: hora todavía no alcanzada · NV19: `REALIZADA` con un día que no ha llegado |
| Cita y solicitud | V10: coherentes (`PROGRAMADA` con `PENDIENTE` o `CITADA`; `REALIZADA` con `REALIZADA` o `INFORMADA`) | NV20: incoherentes |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `descripcion` | 1, 999 y 1.000 caracteres / 1.001 | Se admite / `IllegalArgumentException` | `#descripcionAdmitida`, `#descripcionLarga` |
| Cita `PROGRAMADA` (ahora = 10:00) | 9:59 y 10:00 / 10:01 | Admite / no admite | `#admite` |
| Cita `REALIZADA` | 30/11 a las 23:59 / 01/12 a las 0:00 | Admite / no admite | `#admite` |
| Prueba que empieza dentro de un minuto | 10:01 | Todavía no admite incidencias | `#futura` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos no válidos | `SecurityException`: los permisos van antes que los datos | `#sinPermiso` |
| El mismo formulario enviado dos veces | Solo se registra una incidencia | `#dobleEnvio` |
| La cita no admite la incidencia | La clave no se gasta y sirve al reintentar | `#claveNoGastada` |
| Falla el guardado | La clave se libera y el mismo formulario sirve al reintentar | `#claveLiberadaSiFallaElGuardado` |
| Varias incidencias, también iguales | De la más reciente a la más antigua; a igual hora, la última primero | `#orden` |
| El resultado | Copia la lista: no se puede modificar desde fuera | `#resultadoInmutable` |
| Servicio construido con dependencias `null` | `NullPointerException` | `#dependenciasObligatorias` |

### Combinación

| Caso | `idMedico` | `idCita` / estado | Tipo y gravedad | Descripción | Clave | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V7 + V8/V9 + V10 | V3 + V4 | V5 | V6 | Incidencia guardada con la fecha del servidor y el médico como autor, asociada a la cita | `#registra`, `#tiposYGravedades`, `#otroMedicoAutorizado` |
| C2 | V1 | V7 (cualquier estado) | — | — | — | La consulta devuelve la prueba sin datos personales y sus incidencias | `#datosDeLaPrueba`, `#consultaEnCualquierEstado` |
| C3 | **NV1/NV2/NV3** | V7 | V3 + V4 | V5 | V6 | `SecurityException`; no se registra ni se consulta | `#sinPermiso` |
| C4 | V1 | `datos = null` (**NV4**) | | | | `IllegalArgumentException` | `#sinDatos` |
| C5 | V1 | V7 | **NV5** | V5 | V6 | `IllegalArgumentException` | `#sinTipo` |
| C6 | V1 | V7 | **NV6** | V5 | V6 | `IllegalArgumentException` | `#sinGravedad` |
| C7 | V1 | V7 | V3 + V4 | **NV7** | V6 | `IllegalArgumentException` | `#sinDescripcion` |
| C8 | V1 | V7 | V3 + V4 | **NV8** | V6 | `IllegalArgumentException` | `#descripcionLarga` |
| C9 | V1 | V7 | V3 + V4 | V5 | **NV9** | `IllegalArgumentException` | `#sinClave` |
| C10 | V1 | V7 | V3 + V4 | V5 | **NV10** | `IllegalStateException`; solo queda una incidencia | `#dobleEnvio` |
| C11 | V1 | **NV11** | V3 + V4 | V5 | V6 | `IllegalArgumentException` al registrar y al consultar | `#sinCita` |
| C12 | V1 | **NV12/NV13** | V3 + V4 | V5 | V6 | `IllegalArgumentException` | `#citaInexistente`, `#noEsPrueba` |
| C13 | V1 | **NV14/NV15/NV16** | V3 + V4 | V5 | V6 | `IllegalStateException` | `#sinSolicitud`, `#solicitudDeOtroPaciente`, `#tipoFueraDeCatalogo` |
| C14 | V1 | **NV17** | V3 + V4 | V5 | V6 | Se consulta, pero al registrar da `IllegalStateException` | `#cancelada` |
| C15 | V1 | **NV18/NV19** | V3 + V4 | V5 | V6 | No admite incidencias | `#futura`, `#realizadaFutura` |
| C16 | V1 | **NV20** | V3 + V4 | V5 | V6 | No admite y al registrar da `IllegalStateException` | `#coherencia`, `#incoherenteNoRegistra` |

---

## CU22 · Estadísticas de solicitudes del médico

`medico/estadisticas/EstadisticasSolicitudesServiceTest` · operación `consultarEstadisticas(idMedico, DatosFiltroEstadisticas(desde, hasta, codigoTipoPrueba, prioridad))` · hoy de los tests: 09/12/2026

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idMedico` | V1: médico autorizado (también con espacios alrededor) | NV1: `null` · NV2: vacío o solo espacios · NV3: no médico (`ADMVO-1`) · NV4: otra escritura (`med-1`) |
| `filtro` | V2: objeto con datos | NV5: `null` |
| `desde`, `hasta` | V3: los dos, desde ≤ hasta, hasta 366 días | NV6: falta alguno · NV7: desde > hasta · NV8: más de 366 días |
| `codigoTipoPrueba` | V4: código del catálogo · V5: vacío o `null` (todos) | NV9: fuera del catálogo |
| `prioridad` | V6: urgente, preferente u ordinaria · V7: `null` (todas) | NV10 (solo en el cliente): texto que no es una prioridad |
| Solicitudes del periodo | V8: del propio médico, en cualquier estado · V9: ninguna | — (las de otros médicos no cuentan) |
| Prescripciones de seguimiento | V10: activas del propio médico | — (otro médico, finalizadas o de otro tipo filtrado no cuentan) |

### Valores límite

| Caso | Resultado esperado | Test |
|---|---|---|
| Periodo de 1 día, de 366 días y de 367 días | Los dos primeros se aceptan; 367 da `IllegalArgumentException` | `#limitesDelPeriodo` |
| Solicitudes del primer y último día del periodo, y del día anterior y posterior | Cuentan las dos primeras, no las de fuera | `#bordesDelPeriodo` |
| Cita con fecha anterior a la solicitud | Cuenta como 0 días de espera | `#citaAnteriorCuentaCero` |
| Prueba el mismo día previsto de la revisión y el día de la siguiente | Cada una cumple su revisión (la ventana incluye el inicio y excluye el de la siguiente) | `#ventanaDeLaRevision` |
| Revisiones antes del periodo, dentro, después de hoy | Solo cuentan las vencidas dentro del periodo y no posteriores a hoy | `#revisionesFueraDelPeriodo` |
| Ninguna revisión vencida | Adherencia 0 %, sin dividir entre 0 | `#sinRevisionesVencidas` |
| Médico sin solicitudes en el periodo | Todo a 0, las tres prioridades presentes y sin uso de recursos | `#sinSolicitudes` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** sin filtro | `SecurityException` antes que la validación | `#permisosAntesQueFiltros` |
| Cita cancelada de la solicitud | No cuenta; vale la que siga activa | `#citaCanceladaNoCuenta` |
| Prueba realizada sin registro del CU20 | Se usa la fecha de la cita realizada | `#realizacionSinRegistro` |
| Pendientes frente a canceladas sin cita | Solo las pendientes cuentan como espera sin citar | `#pendientesSinCitar` |
| Tipo retirado del catálogo | Sale con su código y sin modalidad | `#tipoRetiradoDelCatalogo` |
| Prueba anterior a la revisión, de otro tipo, no realizada, sin solicitud o con una solicitud que no existe | No cumple la revisión | `#pruebasQueNoCumplen` |
| Última revisión de un seguimiento | No tiene siguiente: la cumple cualquier prueba posterior | `#ultimaRevision` |
| Prescripciones de otro médico, finalizadas o de otro tipo filtrado | No cuentan | `#prescripcionesExcluidas` |
| Solicitud nueva o cambio de estado | Aparece en la siguiente consulta (datos en tiempo real, CA4) | `#datosEnTiempoReal` |
| Campos del resultado | Ninguno guarda pacientes, solicitudes ni texto clínico (CA5) | `#sinDatosDePacientes` |
| Listas del resultado | No se pueden modificar | `#listasInmutables` |

### Combinación

| Caso | Médico | Filtro | Periodo | Tipo | Prioridad | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V3 | V5 | V7 | Solicitudes por estado, solo las suyas | `#cuentaPorEstado` |
| C2 | V1 | V2 | V3 | V4 | V6 | Solo las de ese tipo y prioridad | `#filtrosDeTipoYPrioridad` |
| C3 | V1 | V2 | V3 | V5 | V7 | Esperas medias hasta la cita y la realización por prioridad | `#hastaCitaYRealizacion`, `#ordenDePrioridades` |
| C4 | V1 | V2 | V3 | V5 | V7 | Uso por tipo y modalidad, de más a menos solicitado | `#usoPorTipo` |
| C5 | V1 | V2 | V3 | V5 | V7 | Adherencia: vencidas, cumplidas y porcentaje | `#vencidasYCumplidas` |
| C6 | **NV1–NV4** | V2 | V3 | V5 | V7 | `SecurityException` | `#usuarioNoAutorizado` |
| C7 | V1 | **NV5** | — | — | — | `IllegalArgumentException` | `#periodoObligatorio` |
| C8 | V1 | V2 | **NV6** | V5 | V7 | `IllegalArgumentException` | `#periodoObligatorio` |
| C9 | V1 | V2 | **NV7** | V5 | V7 | `IllegalArgumentException` | `#periodoAlReves` |
| C10 | V1 | V2 | **NV8** | V5 | V7 | `IllegalArgumentException` | `#limitesDelPeriodo` |
| C11 | V1 | V2 | V3 | **NV9** | V7 | `IllegalArgumentException` | `#tipoInexistente` |
| C12 | V1 | V2 | V3 | V5 | **NV10** | El cliente responde «Revise los datos» sin llamar al servidor | `EstadisticasSolicitudesControladorTest#prioridadInvalida` |

---

## CU23 · Dar de alta y modificar datos de los pacientes

`administracion/pacientes/GestionPacientesServiceTest` · operaciones `darDeAlta(idAdministrativo, DatosPaciente)`, `modificar(idAdministrativo, idPaciente, DatosPaciente)`, `consultarPacientes(idAdministrativo, filtro)` y `consultarPaciente(idAdministrativo, idPaciente)`

`DatosPaciente(documento, nombre, apellidos, fechaNacimiento, telefono, correo)`. Reloj fijo en el test: `HOY` = 25/11/2026.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrativo` | V1: administrativo (`ADMVO-1`), también con espacios alrededor | NV1: vacío o usuario que no es administrativo |
| `datos` | V2: objeto con datos | NV2: `null` |
| `documento` | V3: DNI o NIE con letra de control correcta, libre (o el mismo del paciente al modificarlo) | NV3: vacío · NV4: formato o letra no válidos · NV5: ya lo tiene otro paciente (aunque esté escrito de otra forma) |
| `nombre` | V4: de 1 a 60 caracteres | NV6: vacío · NV7: más de 60 |
| `apellidos` | V5: de 1 a 100 caracteres | NV8: vacío · NV9: más de 100 |
| `fechaNacimiento` | V6: hoy o anterior | NV10: `null` · NV11: futura |
| `telefono` (opcional) | V7: vacío · V8: de 9 a 15 cifras, con `+` opcional | NV12: menos de 9 o más de 15 cifras · NV13: con caracteres no válidos |
| `correo` (opcional) | V9: vacío · V10: formato válido de hasta 254 caracteres | NV14: formato no válido · NV15: más de 254 |
| `idPaciente` (modificar y consultar) | V11: paciente existente y activo | NV16: vacío · NV17: inexistente · NV18: dado de baja (CU24) |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `nombre` / `apellidos` | 60 / 100 caracteres | Se acepta | `Alta#longitudDelNombre` |
| `nombre` / `apellidos` | 61 / 101 caracteres | `IllegalArgumentException` | `Alta#longitudDelNombre` |
| `fechaNacimiento` | `HOY` | Se acepta | `Alta#fechaDeNacimiento` |
| `fechaNacimiento` | `HOY` + 1 día | `IllegalArgumentException` | `Alta#fechaDeNacimiento` |
| `telefono` | 9 y 15 cifras | Se acepta | `Alta#telefonoEnLosLimites` |
| `telefono` | 8 y 16 cifras | `IllegalArgumentException` | `Alta#telefonoNoValido` |
| `correo` | 254 caracteres | Se acepta | `Alta#longitudDelCorreo` |
| `correo` | 255 caracteres | `IllegalArgumentException` | `Alta#longitudDelCorreo` |
| Listado | Filtro sin coincidencias | Lista vacía, sin error | `Consulta#sinResultados` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos no válidos | `SecurityException`: el permiso se comprueba antes que los datos, y no cambia nada | `Permisos#rechazaANoAdministrativos` |
| Mismo DNI/NIE escrito de otra forma (minúsculas, espacios) | Se detecta como repetido | `Alta#documentoRepetido` |
| Cambiar el DNI/NIE de un paciente | El antiguo queda libre para otro | `Modificacion#documentoLiberado` |
| Modificar con datos no válidos o el DNI/NIE de otro | Se rechaza y la ficha no cambia | `Modificacion#datosNoValidos`, `Modificacion#documentoDeOtro` |
| Dos altas seguidas | Identificadores distintos | `Alta#identificadoresDistintos` |
| Otro CU (CU11) usa las fichas | Ve el paciente modificado; un paciente nuevo existe pero sin médico a cargo (D-11) | `Modificacion#elCu11UsaLasMismasFichas`, `Modificacion#pacienteNuevoSinMedico` |
| Paciente dado de baja (CU24) | No sale en el listado ni buscándolo, y su ficha no se modifica | `Consulta#sinPacientesDeBaja`, `Consulta#noModificaUnPacienteDeBaja` |
| Servicio sin repositorio, control de acceso o reloj | `NullPointerException` | `Fabrica#dependenciasObligatorias` |

### Combinación

| Caso | Operación | Clases | Resultado esperado | Test |
|---|---|---|---|---|
| C1 | Alta | V1, V2, V3, V4, V5, V6, V8, V10 | Ficha guardada con identificador generado y datos normalizados | `Alta#altaCompleta` |
| C2 | Alta | V1, V2, V3, V4, V5, V6, V7, V9 | Se da de alta sin teléfono ni correo | `Alta#altaSinContacto` |
| C3 | Modificar | V1, V11 y datos válidos | La ficha conserva su identificador y el cambio se ve en la consulta y el listado | `Modificacion#modificaLaFicha` |
| C4 | Consultar | V1 sin filtro / con filtro | Todos por apellidos / coincidencias por identificador, nombre o documento | `Consulta#sinFiltro`, `Consulta#conFiltro` |
| C5 | Todas | **NV1** | `SecurityException` | `Permisos#rechazaANoAdministrativos` |
| C6 | Alta | **NV2**, **NV3**, **NV4** | `IllegalArgumentException` | `Alta#documentoNoValido` |
| C7 | Alta | **NV5** | `IllegalArgumentException` | `Alta#documentoRepetido` |
| C8 | Alta | **NV6**, **NV8** | `IllegalArgumentException` | `Alta#nombreObligatorio` |
| C9 | Alta | **NV7**, **NV9** | `IllegalArgumentException` | `Alta#longitudDelNombre` |
| C10 | Alta | **NV10**, **NV11** | `IllegalArgumentException` | `Alta#fechaDeNacimiento` |
| C11 | Alta | **NV12**, **NV13** | `IllegalArgumentException` | `Alta#telefonoNoValido` |
| C12 | Alta | **NV14**, **NV15** | `IllegalArgumentException` | `Alta#correoNoValido`, `Alta#longitudDelCorreo` |
| C13 | Modificar y consultar | **NV16**, **NV17** | `IllegalArgumentException` | `Modificacion#pacienteInexistente` |
| C14 | Modificar | **NV18** | Se rechaza y la ficha no cambia | `Consulta#noModificaUnPacienteDeBaja` |

---

## CU24 · Baja de un paciente

`administracion/bajas/BajaPacientesServiceTest` · operaciones `darDeBaja(idAdministrativo, DatosBaja(idPaciente, motivo))`, `consultarPacientesActivos(idAdministrativo, filtro)` y `consultarPaciente(idAdministrativo, idPaciente)`

Reloj fijo en el test: `HOY` = 07/12/2026. La baja es lógica: la ficha y el historial se conservan (D-37).

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrativo` | V1: administrativo (`ADMVO-1`), también con espacios alrededor | NV1: vacío o usuario que no es administrativo |
| `datos` | V2: objeto con datos | NV2: `null` |
| `idPaciente` | V3: paciente existente y activo | NV3: vacío · NV4: inexistente · NV5: ya dado de baja |
| `motivo` | V4: texto de 1 a 500 caracteres | NV6: vacío o en blanco · NV7: más de 500 caracteres |
| `filtro` (consulta) | V5: vacío (todos los activos) · V6: identificador, nombre o documento | — |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `motivo` | 500 caracteres | Se acepta | `Datos#motivoMaximo` |
| `motivo` | Vacío y 501 caracteres | `IllegalArgumentException` y el paciente sigue activo | `Datos#motivoFueraDeLimites` |
| Listado | Filtro sin coincidencias | Lista vacía, sin error | `Consulta#sinResultados` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos no válidos | `SecurityException`: el permiso se comprueba antes que los datos, y no cambia nada | `Permisos#permisosAntesQueDatos`, `Permisos#rechaza` |
| Dar de baja dos veces al mismo paciente | La segunda falla y se conserva la primera baja | `Baja#bajaRepetida` |
| 8 bajas a la vez del mismo paciente | Solo se registra una | `Baja#bajasSimultaneas` |
| El paciente de baja en los listados | No sale en el del CU24 ni en el del CU23, ni buscándolo | `Baja#desapareceDeLosListados` |
| La baja borra la ficha | No: la ficha y su relación asistencial se conservan (D-12, D-21) | `Baja#conservaLaFicha` |
| Confirmación antes de la baja | Muestra al paciente sin fecha, motivo ni aviso; rechaza uno ausente o inexistente | `Consulta#confirmacion`, `Consulta#confirmacionNoValida` |
| Modificar el listado devuelto | `UnsupportedOperationException` | `Consulta#listadoInmutable` |
| Servicio con dependencias `null` | `NullPointerException` | `Fabrica#dependenciasNulas` |

### Combinación

| Caso | `idAdministrativo` | `idPaciente` | `motivo` | Resultado esperado | Test |
|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | Baja guardada con la fecha de hoy y el motivo limpio, con aviso; el paciente desaparece de los listados | `Baja#baja`, `Baja#desapareceDeLosListados` |
| C2 | V1 (consulta, V5/V6) | — | — | Pacientes activos que coinciden por identificador, nombre o documento | `Consulta#buscar` |
| C3 | **NV1** | V3 | V4 | `SecurityException` en todas las operaciones | `Permisos#rechaza` |
| C4 | V1 | `datos = null` (**NV2**) | | `IllegalArgumentException` | `Datos#sinDatos` |
| C5 | V1 | **NV3/NV4** | V4 | `IllegalArgumentException` | `Datos#datosNoValidos` |
| C6 | V1 | **NV5** | V4 | Se rechaza y se conserva la primera baja | `Baja#bajaRepetida` |
| C7 | V1 | V3 | **NV6** | `IllegalArgumentException` | `Datos#datosNoValidos`, `Datos#motivoFueraDeLimites` |
| C8 | V1 | V3 | **NV7** | `IllegalArgumentException` | `Datos#motivoFueraDeLimites` |

---

## CU25 · Creación y reprogramación de citas

`GestionCitasAdminServiceTest` · operación `programarCita(idAdministrativo, DatosCrearCita)` y operaciones de consulta, cancelación y reprogramación. Reloj fijo: `AHORA` = 14/11/2026 10:00 UTC.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrativo` | V1: usuario autorizado (`admin-carmen`) | NV1: nulo, vacío, espacios o usuario sin permisos |
| Datos de creación | V2: DTO completo con paciente identificado, tipo y fecha futura | NV2: DTO nulo; NV3: paciente nulo o en blanco, tipo nulo, fecha nula o pasada |
| Tipo y recursos | V4: consulta con doctor y sala/recurso · V5: prueba diagnóstica con sala/equipo y sin doctor | NV4: consulta sin doctor · NV5: prueba sin sala/equipo |
| Cita para reprogramar | V6: cita existente activa y nueva fecha futura sin conflictos | NV6: identificador nulo, en blanco o inexistente · NV7: fecha nula o pasada · NV8: cita realizada o cancelada |
| Disponibilidad del horario | V7: paciente, doctor y sala/equipo disponibles en el horario | NV9: solapamiento con cita activa del paciente, doctor o sala/equipo |
| Solicitud asociada | V8: vínculo opcional con una solicitud de prueba | — |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Fecha de programación | `AHORA` − 1 minuto | `IllegalArgumentException`; no se acepta una cita pasada | `GestionCitasAdminServiceTest#validacionesCreacionCita` |
| Fecha de reprogramación | `AHORA` − 1 segundo | `IllegalArgumentException` | `GestionCitasAdminServiceTest#validacionesReprogramacion` |
| Nueva fecha de reprogramación | En el pasado | `IllegalArgumentException` | `GestionCitasAdminServiceTest#reprogramarFechaPasadaFalla` |
| Identificadores | Nulos o en blanco | Se rechazan; permisos con `SecurityException` e identificadores/datos con `IllegalArgumentException` | `GestionCitasAdminServiceTest#validacionesUsuarioAdmin`, `#validacionesCreacionCita`, `#validacionesReprogramacion` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario no administrativo intenta programar o reprogramar | `SecurityException` | `GestionCitasAdminServiceTest#noAdminNoPuedeProgramar`, `#noAdminNoPuedeReprogramar` |
| Solicitud de consulta sin doctor o prueba sin sala/equipo | `IllegalArgumentException` | `GestionCitasAdminServiceTest#consultaSinDoctorFalla`, `#pruebaDiagnosticaSinSalaFalla` |
| Paciente, doctor o sala/equipo ya ocupados | `IllegalStateException`; no se crea ni reprograma la cita | `GestionCitasAdminServiceTest#pacienteConCitaSolapadaLanzaExcepcion`, `#doctorOcupadoLanzaExcepcion`, `#salaOcupadaLanzaExcepcion`, `#conflictosAlReprogramar` |
| Reprogramar una cita realizada o cancelada | `IllegalStateException` | `GestionCitasAdminServiceTest#reprogramarCitaRealizadaFalla`, `CitaTest#reprogramarCitaCanceladaFalla` |
| Datos o cita inexistentes al consultar, cancelar o reprogramar | `IllegalArgumentException` | `GestionCitasAdminServiceTest#validacionesReprogramacion`, `#validacionesCancelacionYConsulta` |
| Cancelar una cita válida | Estado `CANCELADA` | `GestionCitasAdminServiceTest#validacionesCancelacionYConsulta` |
| Constructor con dependencias nulas | `NullPointerException` | `GestionCitasAdminServiceTest#constructorNulos` |

### Combinación

| Caso | Clases combinadas | Resultado esperado | Test |
|---|---|---|---|
| C1 | V1 + V2 + V4 + V7 | Se programa una consulta futura con doctor, estado `PROGRAMADA` y datos conservados | `GestionCitasAdminServiceTest#consultaConDoctorExitoso` |
| C2 | V1 + V2 + V5 + V8 | Se programa una prueba sin doctor, con sala y vínculo a solicitud | `GestionCitasAdminServiceTest#pruebaDiagnosticaSinDoctorExitoso`, `#programarConSolicitud` |
| C3 | V1 + V6 + V7 | Cambia fecha/hora y estado a `REPROGRAMADA`; mantiene paciente, doctor y tipo | `GestionCitasAdminServiceTest#reprogramacionModificaSoloFechaHora` |
| C4 | NV1 | Se rechaza al usuario no autorizado | `GestionCitasAdminServiceTest#noAdminNoPuedeProgramar` |
| C5 | NV2–NV3 | Se rechazan DTO o datos obligatorios inválidos | `GestionCitasAdminServiceTest#validacionesCreacionCita` |
| C6 | NV4–NV5 | Se rechaza la combinación inválida de tipo y recurso | `GestionCitasAdminServiceTest#consultaSinDoctorFalla`, `#pruebaDiagnosticaSinSalaFalla` |
| C7 | NV6–NV7 | Se rechazan identificador o nueva fecha inválidos | `GestionCitasAdminServiceTest#validacionesReprogramacion` |
| C8 | NV8 | No se reprograma una cita realizada o cancelada | `GestionCitasAdminServiceTest#reprogramarCitaRealizadaFalla`, `CitaTest#reprogramarCitaCanceladaFalla` |
| C9 | NV9 | El conflicto de agenda impide crear o reprogramar | `GestionCitasAdminServiceTest#doctorOcupadoLanzaExcepcion`, `#salaOcupadaLanzaExcepcion`, `#pacienteConCitaSolapadaLanzaExcepcion`, `#conflictosAlReprogramar` |

---

## CU26 · Cancelación de una cita

`administracion/cancelaciones/CancelacionCitasServiceTest` · operaciones `cancelarCita(idAdministrativo, DatosCancelacion(idCita, motivo))` y `consultarCitasPaciente(idAdministrativo, idPaciente)`

Reloj fijo en el test: `AHORA` = 30/11/2026 10:00.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrativo` | V1: administrativo (`ADMVO-1`), también con espacios alrededor | NV1: vacío · NV2: usuario que no es administrativo (`MED-1`, `PAC-2`) |
| `datos` | V2: objeto con datos | NV3: `null` |
| `idCita` | V3: cita existente | NV4: vacío · NV5: cita inexistente |
| Estado de la cita | V4: `PROGRAMADA` · V5: `REPROGRAMADA` | NV6: `CANCELADA` · NV7: `REALIZADA` |
| Fecha de la cita | V6: posterior a `AHORA` | NV8: anterior a `AHORA` |
| `motivo` | V7: texto de 1 a 500 caracteres | NV9: vacío · NV10: más de 500 caracteres |
| `idPaciente` (consulta) | V8: paciente con o sin citas | NV11: vacío |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `motivo` | 500 caracteres | Se acepta | `Cancelacion#motivoMaximo` |
| `motivo` | 501 caracteres | `IllegalArgumentException` | `Cancelacion#datosNoValidos` |
| `idAdministrativo` | `" ADMVO-1 "` | Se acepta y se guarda sin espacios | `Permisos#administrativoConEspacios` |
| Fecha de la cita | Un día antes de `AHORA` | `IllegalStateException` y la cita sigue `PROGRAMADA` | `Cancelacion#estadosNoCancelables` |
| Consulta | Paciente sin citas | Las dos listas vacías | `Consulta#pacienteSinCitas` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos `null` | `SecurityException`: los permisos van antes que los datos | `Permisos#usuariosSinPermiso` |
| La cita cancelada se borra | No se borra (D-12): pasa a `CANCELADA` y queda el registro con motivo, usuario y fechas | `Cancelacion#cancelaCita` |
| El hueco de la cita cancelada | Queda libre para el médico y para el paciente | `Cancelacion#liberaHueco` |
| Cancelar dos veces la misma cita | La segunda da `IllegalStateException` | `Cancelacion#dobleCancelacion` |
| Una cita cancelada sigue saliendo como cancelable | No: pasa al historial de cancelaciones con su motivo | `Consulta#historialDeCancelaciones` |
| Servicio construido con dependencias `null` | `NullPointerException` | `#dependenciasObligatorias` |

### Combinación

| Caso | `idAdministrativo` | `idCita` | Estado | Fecha | `motivo` | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | V6 | V7 | Cita `CANCELADA`, registro de la cancelación y hueco libre | `Cancelacion#cancelaCita`, `Cancelacion#liberaHueco` |
| C2 | V1 | — | V4/V5 | V6 | — | La consulta devuelve solo las citas programadas o reprogramadas futuras, de la más próxima a la más lejana | `Consulta#citasCancelables` |
| C3 | **NV1/NV2** | V3 | V4 | V6 | V7 | `SecurityException` al consultar y al cancelar; la cita sigue `PROGRAMADA` | `Permisos#usuariosSinPermiso` |
| C4 | V1 | `datos = null` (**NV3**) | | | | `IllegalArgumentException` | `Cancelacion#datosNoValidos` |
| C5 | V1 | **NV4** | | | V7 | `IllegalArgumentException` | `Cancelacion#datosNoValidos` |
| C6 | V1 | **NV5** | | | V7 | `IllegalArgumentException` | `Cancelacion#datosNoValidos` |
| C7 | V1 | V3 | **NV6/NV7** | V6 | V7 | `IllegalStateException` | `Cancelacion#estadosNoCancelables` |
| C8 | V1 | V3 | V4 | **NV8** | V7 | `IllegalStateException` | `Cancelacion#estadosNoCancelables` |
| C9 | V1 | V3 | V4 | V6 | **NV9** | `IllegalArgumentException` | `Cancelacion#datosNoValidos` |
| C10 | V1 | V3 | V4 | V6 | **NV10** | `IllegalArgumentException` | `Cancelacion#datosNoValidos` |
| C11 | V1 | — | | | | Consulta sin paciente (**NV11**): `IllegalArgumentException` | `Consulta#pacienteObligatorio` |

---

## CU27 · Gestión de la agenda diaria

`GestionAgendaDiariaServiceTest`, `EventoAgendaMedicoTest`, `EventoAgendaMedicoRepositoryEnMemoriaTest`, `AgendaDiariaControladorTest`, `AgendaDiariaHttpTest` y `VistaAgendaDiariaHtmlTest` · consulta diaria y operaciones de crear/modificar eventos de agenda. Reloj fijo del servicio: `AHORA` = 24/11/2026 10:00 UTC.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| Usuario | V1: administrativo autorizado | NV1: usuario no administrativo |
| Consulta diaria | V2: doctor identificado y fecha indicada; devuelve los eventos de ese doctor y día ordenados por hora | NV2: doctor nulo o en blanco, o fecha nula |
| Creación de evento | V3: doctor, fecha, inicio, fin y tipo válidos; franja disponible | NV3: DTO nulo, doctor vacío, fecha/inicio/fin/tipo nulos o inicio igual/posterior al fin |
| Modificación de evento | V4: evento existente y nueva franja válida, sin solapar con otro evento | NV4: DTO nulo, identificador vacío/inexistente, inicio/fin nulos o incoherentes, tipo nulo |
| Solapamiento | V5: intervalos sin intersección; otro doctor u otro día no genera conflicto | NV5: intervalos que se solapan para el mismo doctor y día |
| Evento | V6: identificador y doctor no vacíos, fecha y tipo presentes; descripción opcional | NV6: identificador/doctor nulos o en blanco; fecha o tipo nulos |
| Descripción | V7: texto, nulo o en blanco (estos dos últimos se normalizan a cadena vacía) | — |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Inicio y fin del evento | Inicio igual a fin o posterior al fin | `IllegalArgumentException` | `EventoAgendaMedicoTest#rechazarHorasIncoherentes`, `GestionAgendaDiariaServiceTest#rechazarCreacionDatosInvalidos` |
| Intervalo frente a evento 10:00–12:00 | 10:30–11:30, 09:00–13:00, 09:30–10:30 o 11:30–12:30 | Se considera solapamiento | `EventoAgendaMedicoTest#detectarSolapamientos` |
| Límite del intervalo ocupado | El nuevo intervalo termina justo a las 10:00 o empieza justo a las 12:00 | No se considera solapamiento | `EventoAgendaMedicoTest#detectarSolapamientos` |
| Modificación | Mover un evento para que empiece justo cuando termina otro (12:00–13:00) | Se acepta; los extremos contiguos no se solapan | `GestionAgendaDiariaServiceTest#advertenciaSolapamientoAlModificar` |
| Franja nueva | 17:00–18:00, libre | Evento creado correctamente | `AgendaDiariaHttpTest#getYPostCrear` |
| Consulta diaria | Lista vacía | Mensaje informativo de que no hay eventos | `VistaAgendaDiariaHtmlTest#pantallaConsultaVacia` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario no administrativo consulta, crea, modifica o consulta un evento | `SecurityException` | `GestionAgendaDiariaServiceTest#rechazarSiNoEsAdministrativo` |
| El servicio rechaza parámetros de creación o consulta diaria | `IllegalArgumentException` | `GestionAgendaDiariaServiceTest#rechazarCreacionDatosInvalidos`, `#validacionConsultaDiaria` |
| El identificador de evento no existe o es inválido | `IllegalArgumentException` | `GestionAgendaDiariaServiceTest#consultarEventoPorId`, `#validacionModificacion` |
| Se crea o modifica con solapamiento del mismo doctor y día | `IllegalStateException` con aviso de conflicto | `GestionAgendaDiariaServiceTest#advertenciaSolapamientoAlCrear`, `#advertenciaSolapamientoAlModificar` |
| Se modifica un evento sin cambiar su franja | No se detecta un falso conflicto consigo mismo | `GestionAgendaDiariaServiceTest#modificarMismoHorarioSinFalsoSolapamiento` |
| El solapamiento ocurre en otro doctor u otro día | No se produce conflicto | `GestionAgendaDiariaServiceTest#advertenciaSolapamientoAlCrear` |
| Las consultas del repositorio reciben doctor/fecha nulos o identificador vacío | Devuelven resultado vacío | `EventoAgendaMedicoRepositoryEnMemoriaTest#guardarYBuscarPorId`, `#buscarPorDoctorYFecha`, `#buscarPorDoctor` |
| Descripción nula o en blanco | Se normaliza a cadena vacía | `EventoAgendaMedicoTest#descripcionOpcional` |
| El servicio devuelve error de permisos, validación o conflicto | El controlador traduce a `PERMISOS`, `VALIDACION` o `CONFLICTO` | `AgendaDiariaControladorTest#errorPermisos`, `#errorValidacion`, `#errorConflicto` |
| Formulario nulo en cliente web | Error de validación | `AgendaDiariaControladorTest#formularioNulo` |
| Texto controlado por el usuario contiene HTML/script | Se escapa en la página, sin insertarlo como marcado ejecutable | `VistaAgendaDiariaHtmlTest#pantallaCrearEscapaXSS` |

### Combinación

| Caso | Clases combinadas | Resultado esperado | Test |
|---|---|---|---|
| C1 | V1 + V2 + V3 + V5 + V6 + V7 | Se consulta la agenda y se crea un evento válido en una franja libre; se conserva su contenido | `GestionAgendaDiariaServiceTest#crearEventoValido` |
| C2 | V1 + V4 + V5 | Se modifica un evento existente a una franja libre y se actualizan tipo y descripción | `GestionAgendaDiariaServiceTest#advertenciaSolapamientoAlModificar`, `#modificarMismoHorarioSinFalsoSolapamiento` |
| C3 | NV1 | Se rechazan las operaciones de un usuario no administrativo | `GestionAgendaDiariaServiceTest#rechazarSiNoEsAdministrativo` |
| C4 | NV2 | Se rechaza una consulta diaria sin doctor o fecha | `GestionAgendaDiariaServiceTest#validacionConsultaDiaria` |
| C5 | NV3 | Se rechaza la creación con DTO o campos obligatorios inválidos | `GestionAgendaDiariaServiceTest#rechazarCreacionDatosInvalidos` |
| C6 | NV4 | Se rechaza una modificación con identificador o datos inválidos | `GestionAgendaDiariaServiceTest#validacionModificacion` |
| C7 | NV5 | Se impide la creación o modificación si hay solapamiento para ese doctor y día | `GestionAgendaDiariaServiceTest#advertenciaSolapamientoAlCrear`, `#advertenciaSolapamientoAlModificar` |
| C8 | NV6 | Se rechaza un evento con identificador/doctor inválidos o fecha/tipo nulos | `EventoAgendaMedicoTest#rechazarIdInvalido`, `#rechazarDoctorInvalido`, `#rechazarFechaOTipoNulo` |

---

## CU28 · Gestionar la lista de espera

`GestionListaEsperaServiceTest` · operaciones `consultarListaEspera`, `anadirEntrada` y `retirarEntrada`. Reloj fijo del servicio: 29/11/2026 12:00 UTC. La vista y el controlador web tienen tests complementarios.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| Usuario | V1: personal administrativo autorizado | NV1: usuario nulo, en blanco o no administrativo |
| Alta: paciente y solicitud | V2: paciente y solicitud existentes, vinculados entre sí | NV2: paciente/solicitud obligatorios nulos o en blanco · NV3: paciente o solicitud inexistentes, o solicitud de otro paciente |
| Estado de solicitud | V3: solicitud `PENDIENTE` y elegible | NV4: solicitud `CITADA`, `REALIZADA`, `INFORMADA` o `CANCELADA` |
| Prioridad y observaciones | V4: prioridad válida; observaciones opcionales normalizadas y de hasta 500 caracteres | NV5: prioridad nula · NV6: observaciones de más de 500 caracteres |
| Inclusión activa | V5: no hay otra entrada activa para la solicitud | NV7: ya existe una entrada activa para la misma solicitud |
| Consulta | V6: filtro opcional por paciente, tipo de prueba y/o prioridad; nulo o vacío equivale a no filtrar | — |
| Retirada | V7: identificador de entrada activa | NV8: identificador nulo, en blanco o inexistente · NV9: entrada ya retirada |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Reloj de inclusión | `29/11/2026 12:00 UTC` | La entrada usa exactamente el instante del `Clock` y queda `ACTIVA` | `GestionListaEsperaServiceTest#anadeSolicitudValida` |
| Observaciones de alta | 500 caracteres | Aceptadas y conservadas | `GestionListaEsperaServiceTest#rechazaCamposObligatorios` |
| Observaciones de alta | 501 caracteres | `IllegalArgumentException` | `GestionListaEsperaServiceTest#rechazaCamposObligatorios` |
| Prioridad e instante de llegada | Prioridad igual con llegadas distintas; prioridad superior aunque haya llegado después | Orden por prioridad y, en empate, por llegada más antigua | `GestionListaEsperaServiceTest#ordenaPorPrioridadYLlegada` |
| Filtros | Nulos o en blanco | Se tratan como criterios ausentes | `GestionListaEsperaServiceTest#filtraPorCriterios` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Operación solicitada por un usuario no autorizado | `SecurityException`; no se altera el repositorio | `GestionListaEsperaServiceTest#rechazaNoAdministrativos` |
| Solicitud no pendiente, duplicada activa o retirada repetida | `IllegalStateException` | `GestionListaEsperaServiceTest#rechazaEstadosNoElegibles`, `#rechazaDuplicadoActivo`, `#rechazaRetiradaInvalida` |
| Datos obligatorios, paciente o solicitud inexistentes/no coincidentes | `IllegalArgumentException` | `GestionListaEsperaServiceTest#rechazaCamposObligatorios`, `#rechazaInexistentesOCruzados` |
| Retirar una entrada activa | Pasa a `RETIRADA`, deja de aparecer en activas y se conserva en el repositorio | `GestionListaEsperaServiceTest#retiraEntradaActiva` |
| Retirar entrada inexistente o ya retirada | `IllegalArgumentException` para identificador inexistente y `IllegalStateException` si ya está retirada | `GestionListaEsperaServiceTest#rechazaRetiradaInvalida` |
| Texto de observación con marcado | Se presenta escapado en HTML | `VistaListaEsperaHtmlTest#listadoYSeguridad`, `#altaConErrorYValoresConservados` |

### Combinación

| Caso | Clases combinadas | Resultado esperado | Test |
|---|---|---|---|
| C1 | V1 + V2 + V3 + V4 + V5 | Alta válida, marca temporal fija, estado activo y ordenación por prioridad/llegada | `GestionListaEsperaServiceTest#anadeSolicitudValida`, `#ordenaPorPrioridadYLlegada` |
| C2 | V1 + V6 | Cada filtro aplicado limita los resultados y los filtros ausentes no restringen la lista | `GestionListaEsperaServiceTest#filtraPorCriterios` |
| C3 | V1 + V7 | Se retira la entrada y deja de estar en la lista activa, pero queda preservada | `GestionListaEsperaServiceTest#retiraEntradaActiva` |
| C4 | NV1 | Se deniega la operación | `GestionListaEsperaServiceTest#rechazaNoAdministrativos` |
| C5 | NV2–NV3 | Se rechaza el alta con datos incompletos o referencias inválidas | `GestionListaEsperaServiceTest#rechazaCamposObligatorios`, `#rechazaInexistentesOCruzados` |
| C6 | NV4 | Se rechaza la solicitud en estado no elegible | `GestionListaEsperaServiceTest#rechazaEstadosNoElegibles` |
| C7 | NV5–NV7 | Se rechaza prioridad/dato inválido o duplicado activo | `GestionListaEsperaServiceTest#rechazaCamposObligatorios`, `#rechazaDuplicadoActivo` |
| C8 | NV8–NV9 | Se rechaza identificador inválido o entrada retirada | `GestionListaEsperaServiceTest#rechazaRetiradaInvalida` |

---

## CU29 · Gestionar las prioridades en la lista de espera

`GestionListaEsperaServiceTest#modificaPrioridadYReordenaConservandoFecha` y `#rechazaModificacionesInvalidas`; el controlador y el flujo HTTP reutilizan la gestión de lista de espera del CU28.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| Usuario | V1: personal administrativo autorizado | NV1: usuario no administrativo |
| Entrada | V2: entrada activa existente | NV2: identificador nulo, en blanco o inexistente · NV3: entrada retirada |
| Nueva prioridad | V3: prioridad distinta de la actual (`ORDINARIA`, `PREFERENTE` o `URGENTE`) | NV4: prioridad nula o igual a la actual |
| Motivo/observaciones | V4: motivo opcional; nulo o en blanco conserva las observaciones previas; motivo no vacío sustituye el texto | NV5: motivo de más de 500 caracteres |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Motivo de cambio | 500 caracteres | Aceptado y conservado | `GestionListaEsperaServiceTest#conservaObservacionesSiMotivoBlanco` |
| Motivo de cambio | 501 caracteres | `IllegalArgumentException` | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |
| Motivo de cambio | Nulo o en blanco | Se mantienen las observaciones previas | `GestionListaEsperaServiceTest#conservaObservacionesSiMotivoBlanco` |
| Prioridad e inclusión | Sube una entrada más antigua a `URGENTE` frente a otra urgente más reciente | Conserva la fecha de inclusión y queda antes en la cola | `GestionListaEsperaServiceTest#modificaPrioridadYReordenaConservandoFecha` |
| Nueva prioridad | Igual a la prioridad actual | `IllegalStateException`; no se acepta un cambio sin cambio efectivo | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos | `SecurityException` | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |
| Entrada no encontrada o identificador inválido | `IllegalArgumentException` | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |
| Entrada retirada | `IllegalStateException` | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |
| Repetir la prioridad actual | `IllegalStateException` | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas`, `ListaEsperaHttpTest#postModificarPrioridad` |
| Cambio válido | Actualiza solo prioridad/observaciones, conserva fecha de inclusión y no modifica la prioridad de la solicitud vinculada | `GestionListaEsperaServiceTest#modificaPrioridadYReordenaConservandoFecha` |
| Prioridad introducida como texto desconocido en el controlador | Se envía como `null` al servicio para que la validación la rechace | `ListaEsperaControladorTest#modificarPrioridad` |

### Combinación

| Caso | Clases combinadas | Resultado esperado | Test |
|---|---|---|---|
| C1 | V1 + V2 + V3 + V4 | Cambia prioridad y motivo, conserva la fecha de inclusión y reordena la lista sin cambiar la solicitud | `GestionListaEsperaServiceTest#modificaPrioridadYReordenaConservandoFecha` |
| C2 | NV1 | Se deniega al usuario no autorizado | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |
| C3 | NV2 | Se rechaza el identificador de entrada inválido o inexistente | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |
| C4 | NV3 | No se puede modificar una entrada retirada | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |
| C5 | NV4 | Se rechaza prioridad nula o sin cambio efectivo | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas`, `ListaEsperaHttpTest#postModificarPrioridad` |
| C6 | NV5 | Se rechaza el motivo que supera 500 caracteres | `GestionListaEsperaServiceTest#rechazaModificacionesInvalidas` |

---

## CU30 · Gestionar huecos en la agenda

`GestionHuecosAgendaServiceTest` · operaciones `consultarHuecosDisponibles` y `asignarHueco`. Reloj fijo: `AHORA` = 10/12/2026 10:00 UTC; la agenda de ejemplo contiene huecos futuros. El test parametrizado de asignación concentra las entradas inválidas y estados de conflicto.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| Usuario | V1: personal administrativo autorizado | NV1: usuario nulo, en blanco o no administrativo |
| Consulta de huecos | V2: modalidad opcional; agendas futuras con huecos libres, no bloqueados ni ocupados | — |
| Hueco | V3: hueco futuro perteneciente a la agenda y libre | NV2: agenda inexistente · NV3: hora nula, fuera de agenda o que no corresponde a un hueco · NV4: hueco pasado, bloqueado u ocupado |
| Entrada de lista de espera | V4: entrada activa con solicitud pendiente y modalidad compatible con la agenda | NV5: entrada inexistente · NV6: solicitud no pendiente · NV7: modalidad incompatible · NV8: paciente con otra cita activa a esa hora |
| Datos de asignación | V5: DTO con identificadores de agenda/entrada y hora obligatorios | NV9: DTO nulo o identificadores/hora nulos o en blanco |
| Hueco liberado | V6: hueco disponible por cancelación | — |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Fecha del hueco | Día anterior a `AHORA` | Se excluye de los huecos disponibles y no se puede asignar | `GestionHuecosAgendaServiceTest#detectaYDestacaCancelados`, `#rechazaAsignacionesInvalidas` |
| Fecha del hueco | 11/12/2026, posterior a `AHORA` | Puede mostrarse si está libre y cumple el resto de condiciones | `GestionHuecosAgendaServiceTest#detectaYDestacaCancelados` |
| Hueco cancelado | Cita cancelada en la franja | Se muestra como liberado por cancelación | `GestionHuecosAgendaServiceTest#detectaYDestacaCancelados` |
| Dos asignaciones simultáneas | Dos solicitudes para el mismo hueco | Solo una asignación tiene éxito | `GestionHuecosAgendaServiceTest#concurrenciaMismoHueco` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Consulta o asignación por usuario no autorizado | `SecurityException` | `GestionHuecosAgendaServiceTest#rechazaNoAdministrativos` |
| DTO, agenda, hora o entrada obligatorios inválidos/inexistentes | `IllegalArgumentException` con mensaje de validación | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| Hueco pasado, bloqueado u ocupado | `IllegalStateException` | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| Modalidad de la solicitud incompatible con la agenda | `IllegalStateException` | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| Solicitud no pendiente o paciente ya citado en ese horario | `IllegalStateException` | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| Asignación válida | Crea cita, pasa la solicitud a `CITADA`, retira la entrada y elimina el hueco/entrada de los resultados activos | `GestionHuecosAgendaServiceTest#asignaHuecoCorrectamente` |
| Carrera por asignar el mismo hueco | Una operación gana; la otra se rechaza como conflicto | `GestionHuecosAgendaServiceTest#concurrenciaMismoHueco` |
| Resultado de fábrica construido con listas nulas | Listas vacías, no nulas | `FabricaGestionHuecosAgendaTest#resultadoHuecosNormalizaNulos` |

### Combinación

| Caso | Clases combinadas | Resultado esperado | Test |
|---|---|---|---|
| C1 | V1 + V2 + V3 + V4 + V5 | Se asigna una entrada compatible al hueco libre; se crea la cita y se actualizan solicitud, lista y disponibilidad | `GestionHuecosAgendaServiceTest#asignaHuecoCorrectamente` |
| C2 | V1 + V2 + V6 | El hueco libre por cancelación se destaca y solo se sugieren entradas compatibles sin conflicto de paciente | `GestionHuecosAgendaServiceTest#detectaYDestacaCancelados` |
| C3 | NV1 | Se deniega la operación | `GestionHuecosAgendaServiceTest#rechazaNoAdministrativos` |
| C4 | NV2 | Se rechaza la agenda inexistente | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| C5 | NV3 | Se rechaza la hora nula o que no corresponde a un hueco de la agenda | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| C6 | NV4 | Se rechaza el hueco pasado, bloqueado u ocupado | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| C7 | NV5 | Se rechaza la entrada inexistente | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| C8 | NV6 | Se rechaza la solicitud que no está pendiente | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| C9 | NV7 | Se rechaza la modalidad incompatible | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| C10 | NV8 | Se rechaza el paciente que ya tiene una cita activa en ese horario | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |
| C11 | NV9 | Se rechaza el DTO o los campos obligatorios nulos/en blanco | `GestionHuecosAgendaServiceTest#rechazaAsignacionesInvalidas` |

---

## CU31 · Informes operativos de ocupación, esperas y cancelaciones

`administracion/informes/InformesOperativosServiceTest` · operación `generarInforme(idAdministrativo, DatosInformeOperativo(desde, hasta, idMedico, codigoTipoPrueba))` · exportación en `cliente/web/administracion/informes/ExportadorCsvInformeOperativoTest`

Reloj fijo en el test: `HOY` = 09/12/2026, `AHORA` = 10:00.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrativo` | V1: administrativo (`ADMVO-1`) | NV1: vacío · NV2: otro rol (`MED-1`, `PAC-1`) · NV3: desconocido (`ADMIN-1`) |
| `datos` | V2: objeto con datos | NV4: `null` |
| `desde`, `hasta` | V3: las dos fechas, con `desde` ≤ `hasta` y como mucho 366 días | NV5: falta `desde` · NV6: falta `hasta` · NV7: `desde` posterior a `hasta` · NV8: más de 366 días |
| `idMedico` | V4: vacío (todos los médicos) · V5: un médico | — |
| `codigoTipoPrueba` | V6: vacío (todos los tipos) · V7: código del catálogo | NV9: código fuera del catálogo |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Periodo | Citas a las 0:00 del primer día y a las 23:59 del último | Se incluyen; las de las 23:59 del día anterior y las 0:00 del siguiente, no | `Filtros#periodoInclusivo` |
| Periodo | Un solo día (`desde` = `hasta`) | Se admite | `Filtros#filtrosVacios` |
| Periodo | 366 días justos | Se admite | `Filtros#periodoMaximo` |
| Periodo | 367 días | `IllegalArgumentException` | `Filtros#periodoInvalido` |
| `idMedico`, `codigoTipoPrueba` | `"  "` y `""` | Cuentan como "todos" | `Filtros#filtrosVacios` |
| Porcentajes | Sin citas atendidas ni canceladas / agenda con todos los huecos bloqueados / sin esperas | 0, sin dividir entre cero | `Citas#sinCitas`, `Carga#todoBloqueado`, `EsperasEIncidencias#sinEsperas` |
| Carga | Médico filtrado sin citas | Sale con todo a cero | `Carga#medicoSinCitas` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos `null` | `SecurityException`: el permiso va antes que los filtros | `Acceso#permisoAntesQueFiltros` |
| El informe expone datos clínicos | No lleva pacientes, citas, solicitudes ni la descripción de las incidencias | `Acceso#sinDatosClinicos` |
| Citas antiguas canceladas sin registro de cancelación | Se cuentan aparte, sin perderse | `Citas#cancelacionesPorOrigen` |
| Huecos ocupados por citas canceladas | No cuentan como ocupados | `Carga#ocupacionAgenda` |
| Texto con el separador o que empieza como una fórmula al exportar | Se entrecomilla y se neutraliza la fórmula (inyección CSV) | `ExportadorCsvInformeOperativoTest#celdas` |
| Servicio construido con dependencias `null` | `NullPointerException` | `#dependenciasObligatorias` |

### Combinación

| Caso | `idAdministrativo` | Periodo | `idMedico` | `codigoTipoPrueba` | Resultado esperado | Test |
|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | V6 | Informe completo: resumen de citas, carga por médico, ocupación, cancelaciones, esperas e incidencias | `Citas#resumen`, `Carga#cargaPorMedico`, `Carga#ocupacionAgenda`, `EsperasEIncidencias#esperas`, `EsperasEIncidencias#incidencias` |
| C2 | V1 | V3 | V5 | V6 | Solo las consultas del médico y las pruebas que realizó | `Filtros#filtroMedico` |
| C3 | V1 | V3 | V4 | V7 | Solo las pruebas de ese tipo, sin consultas | `Filtros#filtroTipo`, `Carga#filtrosAgendas` |
| C4 | **NV1/NV2/NV3** | V3 | V4 | V6 | `SecurityException` | `Acceso#noAdministrativo` |
| C5 | V1 | `datos = null` (**NV4**) | | | `IllegalArgumentException` | `Filtros#periodoInvalido` |
| C6 | V1 | **NV5/NV6** | V4 | V6 | `IllegalArgumentException` | `Filtros#periodoInvalido` |
| C7 | V1 | **NV7** | V4 | V6 | `IllegalArgumentException` | `Filtros#periodoInvalido` |
| C8 | V1 | **NV8** | V4 | V6 | `IllegalArgumentException` | `Filtros#periodoInvalido` |
| C9 | V1 | V3 | V4 | **NV9** | `IllegalArgumentException` | `Filtros#tipoInexistente` |

---

## CU32 · Configurar parámetros del sistema

`administrador/configuracion/ConfiguracionSistemaServiceTest` · operaciones `guardarTipoPrueba(idAdministrador, DatosTipoPrueba)`, `guardarHorarioCitacion(idAdministrador, DatosHorarioCitacion)` y `consultarConfiguracion(idAdministrador)`

`DatosTipoPrueba(codigo, nombre, modalidad, preparacionPrevia, requiereContraste, requiereConsentimiento, requisitosSeguridad)` · `DatosHorarioCitacion(diasLaborables, apertura, cierre)`. Un código nuevo da de alta el tipo de prueba y uno que ya existe lo modifica (D-25).

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrador` | V1: administrador (`ADMIN-1`), también con espacios alrededor | NV1: vacío o usuario que no es administrador |
| `datos` | V2: objeto con datos | NV2: `null` |
| `codigo` | V3: letras y números en mayúsculas con guiones entre ellos, hasta 20 caracteres (se normaliza: `mamo` → `MAMO`) · V4: código nuevo (alta) · V5: código existente (modificación) | NV3: vacío · NV4: espacios, guion al principio o al final, guiones dobles, `_` o `Ñ` · NV5: más de 20 caracteres |
| `nombre` | V6: de 1 a 100 caracteres | NV6: vacío · NV7: más de 100 |
| `modalidad` | V7: una de la enumeración | NV8: `null` |
| `preparacionPrevia`, `requisitosSeguridad` | V8: hasta 500 caracteres (o vacíos) | NV9: más de 500 |
| `diasLaborables` | V9: al menos un día | NV10: ninguno |
| `apertura` / `cierre` | V10: apertura anterior al cierre | NV11: alguna `null` · NV12: apertura igual o posterior al cierre |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `codigo` | 20 caracteres | Se acepta | `Validacion#limiteDelCodigo` |
| `codigo` | 21 caracteres | `IllegalArgumentException` | `Validacion#limiteDelCodigo` |
| `nombre` | 100 caracteres / 101 / vacío | Se acepta / `IllegalArgumentException` / `IllegalArgumentException` | `Validacion#limiteDelNombre` |
| `preparacionPrevia` y `requisitosSeguridad` | 500 caracteres / 501 | Se acepta / `IllegalArgumentException` | `Validacion#limiteDeLosTextos` |
| `apertura` / `cierre` | Un minuto entre las dos | Se acepta | `Validacion#horarioDeUnMinuto` |
| `apertura` / `cierre` | Iguales | `IllegalArgumentException` | `Validacion#rechazaHorariosNoValidos` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos no válidos | `SecurityException`: el permiso se comprueba antes que los datos | `Permisos#permisosAntesQueDatos` |
| Sin usuario | Se rechaza por permisos | `Permisos#sinUsuario` |
| El mismo código en minúsculas o con espacios | Modifica el tipo existente, sin duplicarlo ni cambiar su posición | `Configurar#normalizaElCodigo`, `Configurar#modificaUnTipoExistente` |
| Código no válido | No se guarda nada | `Validacion#rechazaCodigosNoValidos` |
| Un tipo de prueba recién dado de alta | Se puede solicitar al momento en el CU11 | `AplicacionInmediata#elCu11VeElTipoNuevo` |
| Cambiar el horario de citación | El CU25 lo aplica a la siguiente cita, sin tocar las ya dadas | `AplicacionInmediata#elCu25AplicaElHorarioNuevo` |

### Combinación

| Caso | Operación | Clases | Resultado esperado | Test |
|---|---|---|---|---|
| C1 | Tipo de prueba | V1, V2, V3, V4, V6, V7, V8 | Alta del tipo nuevo al final del catálogo | `Configurar#daDeAltaUnTipoNuevo` |
| C2 | Tipo de prueba | V1, V2, V3, V5, V6, V7, V8 | Modifica el tipo sin duplicarlo | `Configurar#modificaUnTipoExistente` |
| C3 | Horario | V1, V2, V9, V10 | Guarda el horario y lo devuelve | `Configurar#guardaElHorario` |
| C4 | Consulta | V1 | Catálogo y horario vigentes, sin aviso | `Configurar#consultaLaConfiguracion` |
| C5 | Todas | **NV1** | `SecurityException` y no cambia nada | `Permisos#rechazaANoAdministradores`, `Permisos#sinUsuario` |
| C6 | Tipo de prueba | **NV2**, **NV8** | `IllegalArgumentException` | `Validacion#modalidadYDatosObligatorios` |
| C7 | Tipo de prueba | **NV3**, **NV4** | `IllegalArgumentException` | `Validacion#rechazaCodigosNoValidos` |
| C8 | Tipo de prueba | **NV5** | `IllegalArgumentException` | `Validacion#limiteDelCodigo` |
| C9 | Tipo de prueba | **NV6**, **NV7** | `IllegalArgumentException` | `Validacion#limiteDelNombre` |
| C10 | Tipo de prueba | **NV9** | `IllegalArgumentException` | `Validacion#limiteDeLosTextos` |
| C11 | Horario | **NV10**, **NV11**, **NV12** | `IllegalArgumentException` | `Validacion#rechazaHorariosNoValidos` |

---

## CU33 · Gestionar roles y permisos

`GestionRolesServiceTest` · operaciones `asignarOModificarRol(idSolicitante, idUsuarioObjetivo, nuevoRol)`, `asignarPermiso(idSolicitante, idUsuarioObjetivo, permiso)` y `buscarUsuarios(idSolicitante, filtroNombre)`

### Clases de equivalencia

| Parámetro / elemento | Clases válidas | Clases no válidas |
|---|---|---|
| `idSolicitante` | V1: administrador activo (`ADM-1`) | NV1: usuario que no es administrador (`MED-1`) |
| `idUsuarioObjetivo` | V2: usuario existente (`MED-1`) | — |
| `nuevoRol` | V3: otro rol (`ADMINISTRATIVO`) | — |
| Administradores activos | V4: el cambio deja al menos uno | NV2: quitarle el rol al único que queda |
| `permiso` | V5: permiso nuevo (`GESTION_CITAS`) | — |

### Valores límite

| Caso | Resultado esperado | Test |
|---|---|---|
| Queda 1 administrador activo y se le cambia el rol | `IllegalStateException`: el sistema no se puede quedar sin administrador | `#noSePuedeDejarElSistemaSinAdministradorActivo` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| El administrador se quita a sí mismo el rol | `IllegalStateException` si es el único | `#noSePuedeDejarElSistemaSinAdministradorActivo` |
| Un médico intenta cambiar el rol de un paciente | `SecurityException` | `#noAdministradorNoPuedeGestionarRoles` |

### Combinación

| Caso | `idSolicitante` | `idUsuarioObjetivo` | Rol | Administradores | Permiso | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V3 | V4 | V5 | `MED-1` pasa a administrativo y tiene el permiso nuevo | `#administradorPuedeCambiarRolYPermisos` |
| C2 | **NV1** | V2 | V3 | V4 | — | `SecurityException` | `#noAdministradorNoPuedeGestionarRoles` |
| C3 | V1 | V2 (el propio `ADM-1`) | `MEDICO` | **NV2** | — | `IllegalStateException` | `#noSePuedeDejarElSistemaSinAdministradorActivo` |

---

## CU34 · Auditoría de actividades del sistema

`administrador/actividad/AuditoriaSistemaServiceTest` · operación `consultarEventos(idAdministrador, DatosConsultaActividad(idUsuario, desde, hasta, tipo))`

### Clases de equivalencia

| Parámetro / elemento | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrador` | V1: administrador del sistema | NV1: otro rol (`MED-1`) · NV2: vacío o `null` |
| `idUsuario` | V2: sin filtro (`null` o en blanco) · V3: usuario, sin distinguir mayúsculas ni espacios | — |
| `desde` / `hasta` | V4: sin fechas o solo una · V5: `desde` anterior o igual a `hasta` | NV3: `desde` posterior a `hasta` |
| `tipo` | V6: sin filtro · V7: un tipo de evento | — |
| Resultado | V8: con eventos · V9: sin coincidencias | — |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `desde` = `hasta` | 01/12 y 01/12 | Entran los eventos de las 08:00 y de las 23:59 | `Consulta#rangoDeFechasIncluyeLimites` |
| `desde` | 02/12 | Entra el evento de las 00:00 del 02/12 | `Consulta#rangoDeFechasIncluyeLimites` |
| `hasta` | 01/12 | Entra el de las 23:59 y no el de las 00:00 del día siguiente | `Consulta#rangoDeFechasIncluyeLimites` |
| `desde` > `hasta` | 02/12 a 01/12 | `IllegalArgumentException` | `Consulta#fechasInvertidas` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario no administrador **y** fechas no válidas | `SecurityException`: los permisos se comprueban antes que los filtros | `Permisos#permisosAntesQueDatos` |
| Intentar cambiar el resultado | `UnsupportedOperationException`; los eventos no cambian (D-38) | `Inmutabilidad#resultadoDeSoloLectura` |
| La propia consulta a la auditoría | Queda registrada y no sale en su propio resultado | `AuditoriaDeLaAuditoria#consultaCorrectaRegistrada` |
| Consulta denegada o con fechas no válidas | También queda registrada, como `DENEGADO` o `FALLIDO` | `AuditoriaDeLaAuditoria#rechazosRegistrados` |
| Servicio construido con dependencias `null` | `NullPointerException` | `#dependenciasObligatorias` |

### Combinación

| Caso | `idAdministrador` | `idUsuario` | Fechas | `tipo` | Resultado esperado | Test |
|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V4 | V6 | Todos los eventos, del más reciente al más antiguo | `Consulta#sinFiltros`, `Consulta#usuarioEnBlanco` |
| C2 | V1 | V3 | V4 | V6 | Solo los de ese usuario | `Consulta#porUsuario` |
| C3 | V1 | V2 | V4 | V7 | Solo los de ese tipo | `Consulta#porTipo` |
| C4 | V1 | V3 | V5 | V7 | Solo el cierre de sesión de `MED-1` del 02/12 | `Consulta#filtrosCombinados` |
| C5 | V1 | V3 (`PAC-9`) | V4 | V6 | Lista vacía (V9) | `Consulta#sinCoincidencias` |
| C6 | **NV1/NV2** | — | — | — | `SecurityException` | `Permisos#noAdministrador` |
| C7 | V1 | V2 | **NV3** | V6 | `IllegalArgumentException` | `Consulta#fechasInvertidas` |

---

## CU35 · Auditoría de accesos a datos clínicos

`administrador/auditoria/AuditoriaAccesosServiceTest` · operación `consultarAccesos(idAdministrador, DatosConsultaAuditoria(idPaciente, desde, hasta))` · registro de las trazas en `auditoria/RegistroAccesosClinicosTest` (`registrar(casoDeUso, idUsuario, idPaciente, recurso, idRecurso, operacion, resultado)`)

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrador` | V1: administrador del sistema (`ADMIN-1`) | NV1: vacío · NV2: otro rol (`MED-1`) |
| `datos` | V2: objeto con datos | NV3: `null` |
| `idPaciente` | V3: paciente con accesos · V4: paciente sin accesos | NV4: vacío |
| `desde`, `hasta` | V5: sin fechas · V6: solo una de las dos · V7: las dos, con `desde` ≤ `hasta` | NV5: `desde` posterior a `hasta` |
| Traza (`registrar`) | V8: caso de uso, recurso, operación y resultado informados | NV6: falta alguno de los cuatro |
| `idUsuario` de la traza | V9: usuario informado · V10: vacío (se guarda como "(desconocido)") | — |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Periodo | `desde` = `hasta` = ayer | Solo las trazas de ayer, el día entero | `HistorialDeUnPaciente#rangoDeFechasInclusivo` |
| Periodo | Solo `desde` o solo `hasta` | Desde ese día en adelante / hasta ese día | `HistorialDeUnPaciente#rangoDeFechasInclusivo` |
| Consulta | Paciente sin accesos o rango sin trazas | Lista vacía, sin error | `HistorialDeUnPaciente#sinAccesos` |
| Traza | Usuario, paciente y recurso vacíos o con espacios | Usuario "(desconocido)"; paciente y recurso a `null` | `RegistroAccesosClinicosTest$Registro#datosVaciosDeLaTraza` |
| Búsqueda en el registro | Paciente con espacios en los extremos | Se encuentran sus trazas | `RegistroAccesosClinicosTest$ConsultaPorPaciente#buscarPorPaciente` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos no válidos | `SecurityException`: los permisos van antes que los datos | `Permisos#permisosAntesQueDatos` |
| Accesos denegados | También aparecen, porque sirven para resolver reclamaciones de privacidad | `HistorialDeUnPaciente#incluyeDenegados` |
| Modificar la lista del resultado o las listas del registro | No se puede, y la consulta no cambia el registro | `SoloLectura#resultadoInmutable`, `RegistroAccesosClinicosTest$Inmutabilidad#listasNoModificables` |
| Borrar o modificar trazas | El contrato del registro no tiene ninguna operación para hacerlo | `RegistroAccesosClinicosTest$Inmutabilidad#contratoSoloDeAnadir` |
| Añadir una traza `null` | Se rechaza | `RegistroAccesosClinicosTest$Inmutabilidad#trazaNula` |
| Buscar con paciente `null`, vacío o sin trazas | No devuelve nada | `RegistroAccesosClinicosTest$ConsultaPorPaciente#pacientesSinTrazas` |

### Combinación

| Caso | `idAdministrador` | `idPaciente` | Periodo | Resultado esperado | Test |
|---|---|---|---|---|---|
| C1 | V1 | V3 | V5 | Solo los accesos del paciente, del más reciente al más antiguo, con los denegados | `HistorialDeUnPaciente#accesosDelPaciente`, `HistorialDeUnPaciente#incluyeDenegados` |
| C2 | V1 | V3 | V6/V7 | Solo los accesos del rango, con los días extremos enteros | `HistorialDeUnPaciente#rangoDeFechasInclusivo` |
| C3 | V1 | V4 | V5 | Lista vacía | `HistorialDeUnPaciente#sinAccesos` |
| C4 | **NV1/NV2** | V3 | V5 | `SecurityException` | `Permisos#sinPermisos` |
| C5 | V1 | `datos = null` (**NV3**) | | `IllegalArgumentException` | `HistorialDeUnPaciente#datosIncorrectos` |
| C6 | V1 | **NV4** | V5 | `IllegalArgumentException` | `HistorialDeUnPaciente#datosIncorrectos` |
| C7 | V1 | V3 | **NV5** | `IllegalArgumentException` | `HistorialDeUnPaciente#datosIncorrectos` |
| C8 | Registro de una traza con V8 y V9 | | | La traza queda con la hora del reloj y se añade al registro | `RegistroAccesosClinicosTest$Registro#registrarAnadeLaTraza` |
| C9 | Registro de una traza con **NV6** | | | `NullPointerException` y no se guarda nada | `RegistroAccesosClinicosTest$Registro#camposObligatorios` |

---

## CU36 · Gestionar la integración con sistemas hospitalarios

`administrador/integraciones/IntegracionesServiceTest` · operaciones `guardarConexion(idAdministrador, DatosConexion(sistema, direccion, estandar, activa, tiempoEsperaSegundos))`, `comprobarConexiones(idAdministrador)` y `consultarIntegraciones(idAdministrador)`. El adaptador del RIS/PACS se prueba en `integracion/pacs/RisPacsIntegradoTest`.

### Clases de equivalencia

| Parámetro / elemento | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrador` | V1: administrador del sistema (`ADMIN-1`, también con espacios alrededor) | NV1: otro rol (`MED-1`) o en minúsculas (`admin-1`) · NV2: vacío o `null` |
| `sistema` | V2: SSO, HCE, Admisión o RIS/PACS | NV3: sin datos o sin sistema |
| `direccion` | V3: URL `https` completa, sin usuario ni contraseña (también `HTTPS`) | NV4: vacía · NV5: otro esquema, sin host, con credenciales o con espacios · NV6: más de 200 caracteres |
| `estandar` | V4: uno de los del sistema (RIS/PACS: DICOM o HL7; HCE y Admisión: HL7 o FHIR; SSO: SAML u OpenID Connect) | NV7: un estándar que no es del sistema |
| `activa` | V5: activa · V6: desactivada | — |
| `tiempoEsperaSegundos` | V7: de 1 a 60 | NV8: menor que 1 o mayor que 60 |
| Estado del sistema al comprobar | V8: responde · V9: no responde | — |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `tiempoEsperaSegundos` | 1, 2, 59 y 60 | Se guarda | `Validacion#tiempoValido` |
| `tiempoEsperaSegundos` | 0, -1 y 61 | `IllegalArgumentException` | `Validacion#tiempoNoValido` |
| `direccion` | 200 caracteres | Se guarda | `Validacion#longitudDireccion` |
| `direccion` | 201 caracteres | `IllegalArgumentException` («no puede tener más de 200 caracteres») | `Validacion#longitudDireccion` |
| Conexiones activas | 0 | No se comprueba nada; aviso «No hay ninguna conexión activa que comprobar» | `Comprobacion#sinActivas` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario no administrador **y** datos no válidos | `SecurityException`: los permisos se comprueban antes que los datos | `Permisos#permisosAntesQueDatos` |
| Cambiar una conexión sin permisos | No cambia nada y queda en la auditoría del CU34 como `DENEGADO` | `Permisos#intentoDenegadoRegistrado` |
| Configuración no válida | No se guarda y queda en la auditoría del CU34 como `FALLIDO` | `Validacion#noValidaRegistrada` |
| Estándar que no es del sistema | El mensaje dice cuáles admite («solo admite estos estándares: HL7, FHIR») | `Estandares#mensajeConLosAdmitidos` |
| Guardar otra vez el mismo sistema | Sustituye la conexión y vuelve a «sin comprobar» | `Configuracion#sustituye` |
| El sistema vuelve a responder | Pasa a «conectada», pero la alerta anterior se conserva | `Comprobacion#vuelveAResponder` |
| Varios fallos seguidos | Una alerta por fallo, la más reciente primero | `Comprobacion#alertasMasRecientePrimero` |
| Intentar cambiar el resultado | `UnsupportedOperationException` | `Comprobacion#resultadoDeSoloLectura` |
| CU19 con la conexión del RIS/PACS sin configurar o desactivada | `PacsNoDisponibleException` sin llamar al PACS y sin registrar un fallo | `RisPacsIntegradoTest$Configuracion#noActiva` |
| CU19 con el RIS/PACS caído | Alerta, fallo en el CU34 y el informe se sigue viendo con el aviso | `RisPacsIntegradoTest$PerdidaDeConexion#noResponde`, `#integracionConElCu19` |
| Servicio o adaptador construido con dependencias `null` | `NullPointerException` | `#dependenciasObligatorias` (en los dos tests) |

### Combinación

| Caso | `idAdministrador` | `sistema` | `direccion` | `estandar` | `activa` | Tiempo | Resultado esperado | Test |
|---|---|---|---|---|---|---|---|---|
| C1 | V1 | V2 | V3 | V4 | V5 | V7 | Se guarda, queda «sin comprobar» y el cambio se registra en el CU34 | `Configuracion#guardaConexion`, `Estandares#admitidos` |
| C2 | V1 | V2 | V3 | V4 | V6 | V7 | Se guarda como «desactivada» | `Configuracion#desactivada` |
| C3 | V1 | V2 | V3 (`HTTPS`) | V4 | V5 | V7 | Se guarda | `Validacion#esquemaEnMayusculas` |
| C4 | V1 | — | — | — | V5 + V8 | — | Al comprobar, los sistemas quedan «conectados», sin alertas | `Comprobacion#todosResponden` |
| C5 | V1 | — | — | — | V5 + V9 | — | El sistema queda «sin conexión», con alerta, aviso y `FALLO_INTEGRACION` en el CU34 (CA3) | `Comprobacion#sistemaCaido` |
| C6 | **NV1/NV2** | V2 | V3 | V4 | V5 | V7 | `SecurityException` en las tres operaciones | `Permisos#noAdministrador` |
| C7 | V1 | **NV3** | V3 | V4 | V5 | V7 | `IllegalArgumentException` | `Validacion#sinDatosNiSistema` |
| C8 | V1 | V2 | **NV4** | V4 | V5 | V7 | `IllegalArgumentException` | `Validacion#direccionVacia` |
| C9 | V1 | V2 | **NV5** | V4 | V5 | V7 | `IllegalArgumentException` | `Validacion#direccionNoValida` |
| C10 | V1 | V2 | **NV6** | V4 | V5 | V7 | `IllegalArgumentException` | `Validacion#longitudDireccion` |
| C11 | V1 | V2 | V3 | **NV7** | V5 | V7 | `IllegalArgumentException` y no se guarda nada | `Estandares#noAdmitidos` |
| C12 | V1 | V2 | V3 | V4 | V5 | **NV8** | `IllegalArgumentException` | `Validacion#tiempoNoValido` |

---

## CU37 · Estadísticas globales del servicio

`EstadisticasGlobalesServiceTest`, `EstadisticasGlobalesControladorTest`,
`EstadisticasGlobalesHttpTest`, `VistaEstadisticasGlobalesHtmlTest`,
`AplicacionClienteWebTest` y `SolicitudRepositoryEnMemoriaTest`.
Reloj fijo: `HOY` = 13/12/2026. La tendencia cubre doce meses, desde
01/01/2026 hasta hoy.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrador` | V1: administrador autorizado (`ADMIN-1`) | NV1: nulo o solo espacios · NV2: usuario sin rol de administrador (`MED-1`) |
| Datos operativos | V2: solicitudes y citas registradas, con distintos estados · V3: repositorios vacíos (consulta válida, sin actividad) | — |
| Fecha de solicitud/cita para la tendencia | V4: fecha entre 01/01/2026 y 13/12/2026, ambas incluidas | NV3: fecha anterior al inicio o posterior a hoy; no se cuenta en la tendencia |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| Inicio de la tendencia | 01/01/2026 | Se incluye en el primer mes | `EstadisticasGlobalesServiceTest#tendenciaDoceMeses` |
| Fecha anterior al inicio | 31/12/2025 | Se excluye de la tendencia y de la distribución por tipo | `EstadisticasGlobalesServiceTest#tendenciaDoceMeses` |
| Fin de la tendencia | 13/12/2026 | Se incluye en el mes actual | `EstadisticasGlobalesServiceTest#tendenciaDoceMeses` |
| Fecha posterior a hoy | 14/12/2026 | Se excluye de la tendencia y de la distribución por tipo | `EstadisticasGlobalesServiceTest#tendenciaDoceMeses` |
| Cantidad de meses | Doce meses | Se devuelven doce puntos de tendencia | `EstadisticasGlobalesServiceTest#tendenciaDoceMeses`, `#sinActividad` |
| Actividad | Cero solicitudes y citas | Porcentajes a cero, sin división por cero | `EstadisticasGlobalesServiceTest#sinActividad` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario nulo, en blanco o no autorizado consulta las estadísticas | `SecurityException`, antes de calcular | `EstadisticasGlobalesServiceTest#rechazaUsuariosSinPermiso` |
| El controlador recibe `SecurityException`, `IllegalArgumentException` o `IllegalStateException` | Traduce la excepción a `PERMISOS`, `VALIDACION` o `CONFLICTO` | `EstadisticasGlobalesControladorTest#traduceErrores` |
| Consulta sin permiso desde HTTP | Se presenta el error y un enlace para volver | `EstadisticasGlobalesHttpTest#sinPermisos`, `VistaEstadisticasGlobalesHtmlTest#formularioYError` |
| El nombre de un tipo contiene HTML/script | Se escapa; no se inserta como marcado ejecutable | `VistaEstadisticasGlobalesHtmlTest#muestraGraficasYEscapa` |
| Consulta global del repositorio de solicitudes | Incluye solicitudes de distintos estados y devuelve una lista inmutable | `SolicitudRepositoryEnMemoriaTest#obtieneTodasLasSolicitudes` |
| No hay registros operativos | Se presenta una tendencia vacía de actividad, sin error | `EstadisticasGlobalesServiceTest#sinActividad` |

### Combinación

| Caso | Clases combinadas | Resultado esperado | Test |
|---|---|---|---|
| C1 | V1 + V2 + V4 | El administrador ve recuentos por rol y estado, más tendencia y uso por tipo | `EstadisticasGlobalesServiceTest#resumeEstadosYRoles`, `#tendenciaDoceMeses` |
| C2 | V1 + V3 | La consulta autorizada sin actividad devuelve doce meses con valores cero | `EstadisticasGlobalesServiceTest#sinActividad` |
| C3 | NV1 | Se rechaza un identificador nulo o compuesto solo por espacios | `EstadisticasGlobalesServiceTest#rechazaUsuariosSinPermiso` |
| C4 | NV2 | Se rechaza a un usuario que no es administrador | `EstadisticasGlobalesServiceTest#rechazaUsuariosSinPermiso`, `EstadisticasGlobalesHttpTest#sinPermisos` |
| C5 | NV3 | Las fechas fuera del periodo no alteran la tendencia ni el uso por tipo | `EstadisticasGlobalesServiceTest#tendenciaDoceMeses` |
| C6 | V1 + resultado agregado | La ruta integrada publica la pantalla con gráficas y aparece en el menú | `EstadisticasGlobalesHttpTest#consulta`, `AplicacionClienteWebTest#rutasRegistradas` |

---

## CU38 · Reportes de uso del sistema

`administrador/reportes/ReportesUsoServiceTest` · operaciones `generarReporte(idAdministrador, DatosReporteUso(desde, hasta, tipoUsuario))` y `exportarReporte(idAdministrador, DatosReporteUso, FormatoReporte)` · ficheros en `administrador/reportes/ExportadoresReporteUsoTest` · periodos rápidos del cliente en `cliente/web/administrador/reportes/ReportesUsoControladorTest`

Reloj fijo en el test: `HOY` = 13/12/2026 10:00, `AYER` = 12/12/2026.

### Clases de equivalencia

| Parámetro | Clases válidas | Clases no válidas |
|---|---|---|
| `idAdministrador` | V1: administrador del sistema (`ADMIN-1`), también con espacios alrededor | NV1: vacío o solo espacios · NV2: otro rol (`MED-1`, `ADMVO-1`, `PAC-1`) · NV3: con otras mayúsculas (`admin-1`) |
| `datos` | V2: objeto con datos | NV4: `null` |
| `desde`, `hasta` | V3: las dos fechas, `desde` ≤ `hasta` ≤ `AYER`, como mucho 366 días | NV5: falta `desde` · NV6: falta `hasta` · NV7: `desde` posterior a `hasta` · NV8: `hasta` es hoy o posterior · NV9: más de 366 días |
| `tipoUsuario` | V4: `null` (todos) · V5: un rol (`MEDICO`, `PACIENTE`…) | — |
| `formato` (al descargar) | V6: `CSV` · V7: `PDF` | NV10: `null` (en el cliente, también un formato desconocido como `xlsx`) |
| Periodo del cliente | V8: *Último mes* (mes natural anterior) · V9: *Último trimestre* (tres meses naturales anteriores) · V10: *Personalizado* con fechas | NV11: personalizado sin fechas o con fechas mal escritas |
| Tipo de usuario del cliente | V11: vacío o el nombre de un rol, en mayúsculas o minúsculas | NV12: un tipo que no existe (`DIRECTOR`) |

### Valores límite

| Parámetro | Valor | Resultado esperado | Test |
|---|---|---|---|
| `hasta` | `AYER` | Se admite | `Periodo#soloPeriodosCerrados` |
| `hasta` | `HOY` (también con `desde` = `HOY`) | `IllegalArgumentException`: el reporte es histórico | `Periodo#soloPeriodosCerrados` |
| Periodo | 366 días justos | Se admite | `Periodo#periodoMaximo` |
| Periodo | 367 días | `IllegalArgumentException` | `Periodo#periodoMaximo` |
| Periodo | Un solo día (`desde` = `hasta` = `AYER`) | 1 día, con la actividad de las 0:00 a las 23:59 | `Periodo#unSoloDia` |
| Extremos | Un inicio de sesión del día anterior a `desde` a las 23:59 y una acción de hoy | No entran | `Periodo#extremosDelPeriodo` |
| Actividad | Periodo sin ningún registro | Resumen a cero, listas por caso de uso y por día vacías, sin error | `Contenido#periodoSinActividad` |
| Filtro | Tipo de usuario sin actividad | Solo su fila, a cero | `FiltroTipoUsuario#tipoSinActividad` |
| PDF | Línea de más de 90 caracteres / 200 días de actividad | Se parte en varias líneas / sigue en varias páginas numeradas | `ExportadoresReporteUsoTest$Pdf#lineaLarga`, `#variasPaginas` |
| Periodos rápidos | En enero | El mes y el trimestre anteriores son del año anterior | `ReportesUsoControladorTest$Periodos#cambioDeAno` |

### Conjetura de errores

| Caso | Resultado esperado | Test |
|---|---|---|
| Usuario sin permisos **y** datos `null` o fechas al revés | `SecurityException`: el permiso se comprueba antes que los datos | `Permisos#permisoAntesQueDatos` |
| Un usuario que solo tiene intentos rechazados | No cuenta como usuario activo | `Contenido#rechazadosNoSonActivos` |
| Fallos de integración del CU36 en el registro de eventos | No cuentan como uso | `Contenido#sinFallosDeIntegracion` |
| Usuarios que no están en el directorio de roles | Salen aparte, como "Sin rol conocido" | `Contenido#porTipoUsuario` |
| El reporte o el fichero llevan identificadores de usuarios o pacientes | No: ni el CSV ni el PDF los llevan (D-05) | `Descarga#sinIdentificadores` |
| Generar el reporte cambia los registros o el propio reporte | No: dos generaciones seguidas dan lo mismo y no se toca el registro de accesos | `Trazabilidad#noCambiaLosRegistros` |
| Las generaciones y los intentos rechazados no quedan en la auditoría | Quedan en el CU34 como `CORRECTO`, `DENEGADO` o `FALLIDO` | `Trazabilidad#registraGeneraciones`, `Trazabilidad#registraRechazos` |
| Celdas del CSV que empiezan como una fórmula (`=`, `+`, `-`, `@`) o con el separador | Se neutralizan o se entrecomillan (inyección CSV) | `ExportadoresReporteUsoTest$Csv#formulas`, `#celdas` |
| Texto del PDF con `(`, `)`, `\`, tildes, ñ o caracteres que no existen en WinAnsi | Se escapan, se codifican en WinAnsi o salen como `?` | `ExportadoresReporteUsoTest$Pdf#cadenas` |
| Referencias del PDF mal calculadas | Cada objeto está en la posición que dice su tabla `xref` | `ExportadoresReporteUsoTest$Pdf#tablaDeReferencias` |
| Modificar las listas del reporte o el contenido del fichero desde fuera | No se puede | `Contenido#reporteInmutable`, `Construccion#archivoInmutable` |
| Servicio construido con dependencias `null` | `NullPointerException` | `Construccion#dependenciasObligatorias` |

### Combinación

| Caso | `idAdministrador` | Periodo | `tipoUsuario` | `formato` | Resultado esperado | Test |
|---|---|---|---|---|---|---|
| C1 | V1 | V3 | V4 | — | Reporte con el resumen, el uso por tipo de usuario, por caso de uso y por día | `Contenido#resumen`, `Contenido#porTipoUsuario`, `Contenido#porCasoDeUso`, `Contenido#porDia` |
| C2 | V1 | V3 | V5 | — | Solo cuenta lo de ese tipo de usuario | `FiltroTipoUsuario#soloMedicos` |
| C3 | V1 | V3 | V4 | V6 | CSV `reporte-uso_2026-12-01_2026-12-12.csv`, UTF-8 con marca, con los mismos datos que el reporte | `Descarga#csv`, `Descarga#mismosDatos` |
| C4 | V1 | V3 | V5 | V7 | PDF válido `..._medico.pdf` con el texto del reporte | `Descarga#pdf` |
| C5 | V1 | V8/V9/V10 (cliente) | V11 | — | El cliente calcula las fechas del periodo elegido y las envía al servidor | `ReportesUsoControladorTest$Periodos#mesAnterior`, `#trimestreAnterior`, `#personalizado` |
| C6 | **NV1/NV2/NV3** | V3 | V4 | V6 | `SecurityException` al generar y al descargar | `Permisos#soloAdministrador` |
| C7 | V1 | `datos = null` (**NV4**) o **NV5/NV6** | | | `IllegalArgumentException` | `Periodo#periodoObligatorio` |
| C8 | V1 | **NV7** | V4 | — | `IllegalArgumentException` | `Periodo#fechasAlReves` |
| C9 | V1 | **NV8** | V4 | — | `IllegalArgumentException` | `Periodo#soloPeriodosCerrados` |
| C10 | V1 | **NV9** | V4 | — | `IllegalArgumentException` | `Periodo#periodoMaximo` |
| C11 | V1 | V3 | V4 | **NV10** | `IllegalArgumentException` | `Descarga#formatoObligatorio`, `ReportesUsoControladorTest$Descarga#formatoDesconocido` |
| C12 | V1 | **NV11** (cliente) | V4 | — | Error de validación en la página | `ReportesUsoControladorTest$Errores#periodoNoValido` |
| C13 | V1 | V8 | **NV12** (cliente) | — | Error de validación con el tipo escrito | `ReportesUsoControladorTest$Errores#tipoDesconocido` |
