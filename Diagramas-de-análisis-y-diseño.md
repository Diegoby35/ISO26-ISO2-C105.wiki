# Diagramas de análisis y diseño

Diagramas hechos en **Visual Paradigm 18.1** para los 38 casos de uso.

- **Proyecto de Visual Paradigm:** [`docs/diagramas/SESCAM-analisis-diseno.vpp`](https://github.com/Diegoby35/ISO26-ISO2-C105/tree/develop/docs/diagramas), con un paquete por CU.
- **Diagramas de diseño:** salen del código de `develop`: los 9 primeros CU, del 10/12/2026; el CU36, del 12/12/2026, los otros 26, del 13/12/2026, y el CU09 y el CU37, del 14/12/2026: las clases, los métodos públicos y las relaciones reales del cliente web y del servidor.
- **Diagramas de análisis:** usan los estereotipos *boundary*, *control* y *entity* del PUD.

Para cada CU hay 5 diagramas:

1. **Clases de análisis**
2. **Secuencia de análisis**: el escenario principal.
3. **Clases de diseño**
4. **Secuencia de diseño**: la operación principal, desde la petición HTTP hasta los repositorios.
5. **Boceto de pantalla**: la página del cliente web.

Pulsa una imagen para verla a tamaño completo.

> **Auditoría de accesos clínicos (CU35, D-22).** En los CU cuyo servicio se registra envuelto en un decorador `*ServiceAuditado` (CU01 a CU15, CU18 a CU21, CU23 a CU26, CU28 a CU30), las secuencias de diseño dibujan ese decorador entre el controlador y el `*ServiceImpl`, con su llamada a `IAuditoriaClinica.registrar(...)` tras la operación y el registro `DENEGADO` cuando el servicio lanza `SecurityException`. El diagrama de clases de diseño incluye el decorador e `IAuditoriaClinica`, y en el análisis aparece como la clase de control `AuditoriaAccesosClinicos`. El CU29 usa el decorador del CU28 (`GestionListaEsperaServiceAuditado`), que registra el cambio de prioridad con el código `CU29` (D-36). El CU09 registra la valoración como `CREAR` sobre la cita de la prueba (`CITA`). El CU13 registra como usuario `SISTEMA` las necesidades de cita que crea el temporizador. No tienen decorador en el cableado real el CU16, el CU17, el CU22, el CU27, el CU31, el CU32, el CU33 y el CU37 (que solo muestra datos agregados), y el CU35 es la propia auditoría.
>
> **Auditoría del sistema (CU34).** El CU34, el CU36 y el CU38 no tocan datos clínicos: registran sus eventos en la auditoría del sistema a través de `IRegistroActividad`.
>
> **Integración con los sistemas hospitalarios (CU36).** No lleva decorador de auditoría clínica porque no toca datos de pacientes: los cambios de configuración (`CAMBIO_CONFIGURACION`) y los fallos de conexión (`FALLO_INTEGRACION`) se registran en la auditoría del sistema del CU34 a través de `IRegistroActividad`.

## Índice

| CU | Nombre | Actor | Qué muestra |
|---|---|---|---|
| [CU01](#cu01--consulta-de-citas-programadas) | Consulta de citas programadas | Paciente | El paciente filtra sus citas por fechas y estado; se separan en próximas, realizadas y otras, con el nombre de la prueba y si están confirmadas. |
| [CU02](#cu02--confirmación-de-citas-programadas) | Confirmación de citas programadas | Paciente | El paciente marca varias citas y las confirma; solo se aceptan las suyas, pendientes y futuras, y cada confirmación queda registrada. |
| [CU03](#cu03--solicitud-de-cambio-de-citas-programadas) | Solicitud de cambio de citas programadas | Paciente | El paciente pide cambiar una cita con un motivo y fechas o franjas preferidas; se crea una solicitud PENDIENTE que revisa Admisión. |
| [CU04](#cu04--solicitud-de-cancelación-de-citas) | Solicitud de cancelación de citas | Paciente | Flujo del paciente que crea una cancelación que luego ve Admisión. |
| [CU05](#cu05--notificaciones-y-recordatorios-de-citas) | Notificaciones y recordatorios de citas | Paciente / sistema | Un temporizador del sistema programa los recordatorios y los envía por un canal detrás de una interfaz. |
| [CU06](#cu06--notificación-de-disponibilidad-de-informes) | Notificación de disponibilidad de informes | Paciente / sistema | Un temporizador avisa al paciente de cada informe firmado una sola vez por versión, y el paciente consulta sus avisos. |
| [CU07](#cu07--consulta-del-historial-de-pruebas-realizadas) | Consulta del historial de pruebas realizadas | Paciente | El paciente ve sus pruebas realizadas y el resultado de cada una: fecha de realización y versión firmada vigente del informe. |
| [CU08](#cu08--comunicar-incidencias) | Comunicar incidencias | Paciente / Administrativo | El paciente comunica una incidencia sobre una cita suya, se avisa a Admisión y el administrativo la cierra con una respuesta. |
| [CU09](#cu09--responder-encuesta-de-satisfacción) | Responder encuesta de satisfacción | Paciente | El paciente ve sus pruebas realizadas y valora cada una de 1 a 5 con un comentario opcional; solo las suyas, solo las ya realizadas y una sola vez por prueba, y cada acceso queda en la auditoría clínica. |
| [CU10](#cu10--acceso-a-información-sobre-pruebas-de-seguimiento-y-revisiones-periódicas) | Acceso a información sobre pruebas de seguimiento y revisiones periódicas | Paciente | Plan de seguimiento del paciente: cada prescripción con su periodicidad, las próximas revisiones calculadas desde hoy y las indicaciones de preparación. |
| [CU11](#cu11--solicitud-de-pruebas-diagnósticas) | Solicitud de pruebas diagnósticas | Médico | El médico solicita una prueba para un paciente a su cargo; se comprueba el catálogo y se crea la solicitud PENDIENTE con los requisitos de preparación. |
| [CU12](#cu12--prescripción-de-pruebas-de-seguimiento) | Prescripción de pruebas de seguimiento | Médico | El médico prescribe una prueba periódica (motivo, cada cuántas semanas o meses y número de revisiones) para un paciente a su cargo. |
| [CU13](#cu13--generación-automática-de-citas-de-seguimiento) | Generación automática de citas de seguimiento | Administrativo / sistema | Un temporizador convierte cada revisión vencida de las prescripciones activas en una necesidad de cita PENDIENTE, sin duplicados, que el administrativo consulta para citarla. |
| [CU14](#cu14--gestión-de-solicitudes-de-pruebas) | Gestión de solicitudes de pruebas | Médico | El médico modifica o elimina sus solicitudes mientras siguen PENDIENTES; eliminar las pasa a CANCELADA en lugar de borrarlas. |
| [CU15](#cu15--consulta-del-estado-de-solicitudes-de-pruebas) | Consulta del estado de solicitudes de pruebas | Médico | El médico consulta sus solicitudes filtradas por paciente, fechas y estado. |
| [CU16](#cu16--gestión-de-agendas-de-realización) | Gestión de agendas de realización | Médico | Agendas compuestas por huecos, con comprobación de conflictos de sala. |
| [CU17](#cu17--consulta-de-agendas-de-realización-disponibles) | Consulta de agendas de realización disponibles | Médico | Consulta de las agendas no realizadas por fechas, modalidad, tipo de prueba y sala, con el estado de cada hueco y los huecos libres. |
| [CU18](#cu18--creación-de-informes) | Creación de informes | Médico | Ciclo de vida del informe (borrador → firmado → nueva versión) y cambio de la solicitud a INFORMADA. |
| [CU19](#cu19--consulta-de-informes-e-imágenes) | Consulta de informes e imágenes | Médico | Integración con RIS/PACS mediante un adaptador (`IRisPacs`), con aviso si el PACS no está disponible. |
| [CU20](#cu20--registro-de-realización-de-la-prueba) | Registro de realización de la prueba | Médico | El médico registra que la prueba se ha hecho: comprueba preparación y consentimiento si la prueba los exige, marca la cita como realizada y la solicitud como REALIZADA. |
| [CU21](#cu21--registro-de-incidencias-de-la-prueba) | Registro de incidencias de la prueba | Médico | El médico añade incidencias (tipo y gravedad) a una prueba; una clave de envío evita registrar dos veces la misma. |
| [CU22](#cu22--estadísticas-de-solicitudes-del-médico) | Estadísticas de solicitudes del médico | Médico | Estadísticas de las solicitudes del médico: recuento por estado, esperas por prioridad, uso por tipo de prueba y adherencia al seguimiento, con exportación a CSV. |
| [CU23](#cu23--dar-de-alta-y-modificar-datos-de-los-pacientes) | Dar de alta y modificar datos de los pacientes | Administrativo | Alta, búsqueda y modificación de fichas de pacientes con validación del DNI/NIE. |
| [CU24](#cu24--baja-de-un-paciente) | Baja de un paciente | Administrativo | Baja con motivo de un paciente activo; la ficha se conserva y deja de salir entre los activos. |
| [CU25](#cu25--creación-y-reprogramación-de-citas) | Creación y reprogramación de citas | Administrativo | Antes de reprogramar se comprueban el horario de citación y los solapamientos de paciente, médico, sala y agenda diaria. |
| [CU26](#cu26--cancelación-de-una-cita) | Cancelación de una cita | Administrativo | El administrativo cancela una cita futura del paciente con un motivo, y se guarda la cancelación con origen ADMINISTRATIVO. |
| [CU27](#cu27--gestión-de-agenda-diaria) | Gestión de agenda diaria | Administrativo | Eventos de la agenda diaria de cada médico (consulta, guardia, reunión, docencia), sin solapes ni choques con sus citas activas. |
| [CU28](#cu28--gestionar-la-lista-de-espera) | Gestionar la lista de espera | Administrativo | Inclusión de solicitudes en la lista de espera (una entrada activa por solicitud), consulta con filtros y retirada. |
| [CU29](#cu29--gestión-de-prioridades-lista-de-espera) | Gestión de prioridades (lista de espera) | Administrativo | Cambio de prioridad de una entrada y reordenación de la cola por prioridad y fecha de inclusión. |
| [CU30](#cu30--gestionar-huecos-en-la-agenda) | Gestionar huecos en la agenda | Administrativo | Huecos libres de las agendas, con pacientes sugeridos de la lista de espera; al asignar uno se crea la cita, la solicitud pasa a CITADA y la entrada sale de la lista. |
| [CU31](#cu31--informes-operativos) | Informes operativos | Administrativo | Agregación de datos de seis repositorios (citas, agendas, cancelaciones, lista de espera, solicitudes e incidencias) y exportación a CSV. |
| [CU32](#cu32--configurar-parámetros-del-sistema) | Configurar parámetros del sistema | Administrador | Alta y modificación de tipos de prueba del catálogo con sus requisitos, y horario de citación (días, apertura y cierre). |
| [CU33](#cu33--gestionar-roles-y-permisos) | Gestionar roles y permisos | Administrador | Cambio de rol y de permisos de los usuarios; siempre queda al menos un administrador activo. |
| [CU34](#cu34--auditoría-de-actividades-del-sistema) | Auditoría de actividades del sistema | Administrador | Consulta filtrada de los eventos del sistema (sesiones, cambios de administración y fallos de integración); la propia consulta queda registrada. |
| [CU35](#cu35--auditoría-de-accesos-a-datos-clínicos) | Auditoría de accesos a datos clínicos | Administrador | Decoradores `*ServiceAuditado` que registran cada acceso en un registro de solo lectura, y consulta de ese registro por el administrador. |
| [CU36](#cu36--integración-con-los-sistemas-hospitalarios) | Integración con los sistemas hospitalarios | Administrador | Configuración validada de la conexión con SSO, HCE, Admisión y RIS/PACS, y comprobación de las conexiones activas: un sistema que no responde deja una alerta y un evento en la auditoría del sistema. |
| [CU37](#cu37--estadísticas-globales-del-servicio) | Estadísticas globales del servicio | Administrador | Indicadores agregados del hospital sin datos personales: usuarios por rol, solicitudes y citas por estado, tendencia de los últimos doce meses y solicitudes por tipo de prueba. |
| [CU38](#cu38--reportes-de-uso-del-sistema) | Reportes de uso del sistema | Administrador | Reporte de uso de un periodo a partir de los eventos del sistema y los accesos clínicos, por tipo de usuario, caso de uso y día, descargable en CSV o PDF. |

## CU01 · Consulta de citas programadas

**Actor:** Paciente. El paciente filtra sus citas por fechas y estado; se separan en próximas, realizadas y otras, con el nombre de la prueba y si están confirmadas.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU01-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU01-1-clases-analisis.jpg?v=1" alt="CU01 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU01-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU01-2-secuencia-analisis.jpg?v=1" alt="CU01 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU01-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU01-3-clases-diseno.jpg?v=1" alt="CU01 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU01-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU01-4-secuencia-diseno.jpg?v=1" alt="CU01 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU01-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU01-5-boceto.jpg?v=1" alt="CU01 Boceto de pantalla" width="100%"/></a>

## CU02 · Confirmación de citas programadas

**Actor:** Paciente. El paciente marca varias citas y las confirma; solo se aceptan las suyas, pendientes y futuras, y cada confirmación queda registrada.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU02-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU02-1-clases-analisis.jpg?v=1" alt="CU02 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU02-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU02-2-secuencia-analisis.jpg?v=1" alt="CU02 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU02-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU02-3-clases-diseno.jpg?v=1" alt="CU02 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU02-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU02-4-secuencia-diseno.jpg?v=1" alt="CU02 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU02-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU02-5-boceto.jpg?v=1" alt="CU02 Boceto de pantalla" width="100%"/></a>

## CU03 · Solicitud de cambio de citas programadas

**Actor:** Paciente. El paciente pide cambiar una cita con un motivo y fechas o franjas preferidas; se crea una solicitud PENDIENTE que revisa Admisión.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU03-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU03-1-clases-analisis.jpg?v=1" alt="CU03 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU03-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU03-2-secuencia-analisis.jpg?v=1" alt="CU03 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU03-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU03-3-clases-diseno.jpg?v=1" alt="CU03 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU03-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU03-4-secuencia-diseno.jpg?v=1" alt="CU03 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU03-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU03-5-boceto.jpg?v=1" alt="CU03 Boceto de pantalla" width="100%"/></a>

## CU04 · Solicitud de cancelación de citas

**Actor:** Paciente. Flujo del paciente que crea una cancelación que luego ve Admisión.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU04-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU04-1-clases-analisis.jpg?v=2" alt="CU04 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU04-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU04-2-secuencia-analisis.jpg?v=2" alt="CU04 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU04-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU04-3-clases-diseno.jpg?v=2" alt="CU04 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU04-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU04-4-secuencia-diseno.jpg?v=2" alt="CU04 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU04-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU04-5-boceto.jpg?v=2" alt="CU04 Boceto de pantalla" width="100%"/></a>

## CU05 · Notificaciones y recordatorios de citas

**Actor:** Paciente / sistema. Un temporizador del sistema programa los recordatorios y los envía por un canal detrás de una interfaz.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU05-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU05-1-clases-analisis.jpg?v=2" alt="CU05 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU05-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU05-2-secuencia-analisis.jpg?v=2" alt="CU05 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU05-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU05-3-clases-diseno.jpg?v=2" alt="CU05 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU05-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU05-4-secuencia-diseno.jpg?v=2" alt="CU05 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU05-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU05-5-boceto.jpg?v=2" alt="CU05 Boceto de pantalla" width="100%"/></a>

## CU06 · Notificación de disponibilidad de informes

**Actor:** Paciente / sistema. Un temporizador avisa al paciente de cada informe firmado una sola vez por versión, y el paciente consulta sus avisos.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU06-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU06-1-clases-analisis.jpg?v=1" alt="CU06 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU06-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU06-2-secuencia-analisis.jpg?v=1" alt="CU06 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU06-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU06-3-clases-diseno.jpg?v=1" alt="CU06 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU06-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU06-4-secuencia-diseno.jpg?v=1" alt="CU06 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU06-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU06-5-boceto.jpg?v=1" alt="CU06 Boceto de pantalla" width="100%"/></a>

## CU07 · Consulta del historial de pruebas realizadas

**Actor:** Paciente. El paciente ve sus pruebas realizadas y el resultado de cada una: fecha de realización y versión firmada vigente del informe.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU07-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU07-1-clases-analisis.jpg?v=1" alt="CU07 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU07-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU07-2-secuencia-analisis.jpg?v=1" alt="CU07 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU07-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU07-3-clases-diseno.jpg?v=1" alt="CU07 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU07-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU07-4-secuencia-diseno.jpg?v=1" alt="CU07 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU07-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU07-5-boceto.jpg?v=1" alt="CU07 Boceto de pantalla" width="100%"/></a>

## CU08 · Comunicar incidencias

**Actor:** Paciente / Administrativo. El paciente comunica una incidencia sobre una cita suya, se avisa a Admisión y el administrativo la cierra con una respuesta.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU08-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU08-1-clases-analisis.jpg?v=1" alt="CU08 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU08-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU08-2-secuencia-analisis.jpg?v=1" alt="CU08 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU08-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU08-3-clases-diseno.jpg?v=1" alt="CU08 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU08-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU08-4-secuencia-diseno.jpg?v=1" alt="CU08 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU08-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU08-5-boceto.jpg?v=1" alt="CU08 Boceto de pantalla" width="100%"/></a>

## CU09 · Responder encuesta de satisfacción

**Actor:** Paciente. El paciente ve sus pruebas realizadas y valora cada una de 1 a 5 con un comentario opcional; solo las suyas, solo las ya realizadas y una sola vez por prueba, y cada acceso queda en la auditoría clínica.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU09-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU09-1-clases-analisis.jpg?v=1" alt="CU09 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU09-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU09-2-secuencia-analisis.jpg?v=1" alt="CU09 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU09-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU09-3-clases-diseno.jpg?v=1" alt="CU09 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU09-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU09-4-secuencia-diseno.jpg?v=1" alt="CU09 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU09-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU09-5-boceto.jpg?v=1" alt="CU09 Boceto de pantalla" width="100%"/></a>

## CU10 · Acceso a información sobre pruebas de seguimiento y revisiones periódicas

**Actor:** Paciente. Plan de seguimiento del paciente: cada prescripción con su periodicidad, las próximas revisiones calculadas desde hoy y las indicaciones de preparación.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU10-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU10-1-clases-analisis.jpg?v=1" alt="CU10 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU10-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU10-2-secuencia-analisis.jpg?v=1" alt="CU10 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU10-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU10-3-clases-diseno.jpg?v=1" alt="CU10 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU10-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU10-4-secuencia-diseno.jpg?v=1" alt="CU10 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU10-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU10-5-boceto.jpg?v=1" alt="CU10 Boceto de pantalla" width="100%"/></a>

## CU11 · Solicitud de pruebas diagnósticas

**Actor:** Médico. El médico solicita una prueba para un paciente a su cargo; se comprueba el catálogo y se crea la solicitud PENDIENTE con los requisitos de preparación.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU11-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU11-1-clases-analisis.jpg?v=1" alt="CU11 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU11-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU11-2-secuencia-analisis.jpg?v=1" alt="CU11 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU11-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU11-3-clases-diseno.jpg?v=1" alt="CU11 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU11-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU11-4-secuencia-diseno.jpg?v=1" alt="CU11 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU11-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU11-5-boceto.jpg?v=1" alt="CU11 Boceto de pantalla" width="100%"/></a>

## CU12 · Prescripción de pruebas de seguimiento

**Actor:** Médico. El médico prescribe una prueba periódica (motivo, cada cuántas semanas o meses y número de revisiones) para un paciente a su cargo.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU12-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU12-1-clases-analisis.jpg?v=1" alt="CU12 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU12-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU12-2-secuencia-analisis.jpg?v=1" alt="CU12 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU12-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU12-3-clases-diseno.jpg?v=1" alt="CU12 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU12-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU12-4-secuencia-diseno.jpg?v=1" alt="CU12 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU12-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU12-5-boceto.jpg?v=1" alt="CU12 Boceto de pantalla" width="100%"/></a>

## CU13 · Generación automática de citas de seguimiento

**Actor:** Administrativo / sistema. Un temporizador convierte cada revisión vencida de las prescripciones activas en una necesidad de cita PENDIENTE, sin duplicados, que el administrativo consulta para citarla.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU13-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU13-1-clases-analisis.jpg?v=1" alt="CU13 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU13-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU13-2-secuencia-analisis.jpg?v=1" alt="CU13 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU13-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU13-3-clases-diseno.jpg?v=1" alt="CU13 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU13-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU13-4-secuencia-diseno.jpg?v=1" alt="CU13 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU13-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU13-5-boceto.jpg?v=1" alt="CU13 Boceto de pantalla" width="100%"/></a>

## CU14 · Gestión de solicitudes de pruebas

**Actor:** Médico. El médico modifica o elimina sus solicitudes mientras siguen PENDIENTES; eliminar las pasa a CANCELADA en lugar de borrarlas.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU14-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU14-1-clases-analisis.jpg?v=1" alt="CU14 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU14-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU14-2-secuencia-analisis.jpg?v=1" alt="CU14 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU14-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU14-3-clases-diseno.jpg?v=1" alt="CU14 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU14-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU14-4-secuencia-diseno.jpg?v=1" alt="CU14 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU14-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU14-5-boceto.jpg?v=1" alt="CU14 Boceto de pantalla" width="100%"/></a>

## CU15 · Consulta del estado de solicitudes de pruebas

**Actor:** Médico. El médico consulta sus solicitudes filtradas por paciente, fechas y estado.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU15-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU15-1-clases-analisis.jpg?v=1" alt="CU15 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU15-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU15-2-secuencia-analisis.jpg?v=1" alt="CU15 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU15-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU15-3-clases-diseno.jpg?v=1" alt="CU15 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU15-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU15-4-secuencia-diseno.jpg?v=1" alt="CU15 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU15-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU15-5-boceto.jpg?v=1" alt="CU15 Boceto de pantalla" width="100%"/></a>

## CU16 · Gestión de agendas de realización

**Actor:** Médico. Agendas compuestas por huecos, con comprobación de conflictos de sala.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU16-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU16-1-clases-analisis.jpg?v=2" alt="CU16 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU16-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU16-2-secuencia-analisis.jpg?v=2" alt="CU16 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU16-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU16-3-clases-diseno.jpg?v=2" alt="CU16 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU16-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU16-4-secuencia-diseno.jpg?v=2" alt="CU16 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU16-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU16-5-boceto.jpg?v=2" alt="CU16 Boceto de pantalla" width="100%"/></a>

## CU17 · Consulta de agendas de realización disponibles

**Actor:** Médico. Consulta de las agendas no realizadas por fechas, modalidad, tipo de prueba y sala, con el estado de cada hueco y los huecos libres.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU17-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU17-1-clases-analisis.jpg?v=1" alt="CU17 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU17-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU17-2-secuencia-analisis.jpg?v=1" alt="CU17 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU17-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU17-3-clases-diseno.jpg?v=1" alt="CU17 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU17-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU17-4-secuencia-diseno.jpg?v=1" alt="CU17 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU17-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU17-5-boceto.jpg?v=1" alt="CU17 Boceto de pantalla" width="100%"/></a>

## CU18 · Creación de informes

**Actor:** Médico. Ciclo de vida del informe (borrador → firmado → nueva versión) y cambio de la solicitud a INFORMADA.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU18-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU18-1-clases-analisis.jpg?v=2" alt="CU18 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU18-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU18-2-secuencia-analisis.jpg?v=2" alt="CU18 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU18-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU18-3-clases-diseno.jpg?v=2" alt="CU18 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU18-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU18-4-secuencia-diseno.jpg?v=2" alt="CU18 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU18-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU18-5-boceto.jpg?v=2" alt="CU18 Boceto de pantalla" width="100%"/></a>

## CU19 · Consulta de informes e imágenes

**Actor:** Médico. Integración con RIS/PACS mediante un adaptador (`IRisPacs`), con aviso si el PACS no está disponible.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU19-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU19-1-clases-analisis.jpg?v=2" alt="CU19 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU19-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU19-2-secuencia-analisis.jpg?v=2" alt="CU19 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU19-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU19-3-clases-diseno.jpg?v=2" alt="CU19 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU19-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU19-4-secuencia-diseno.jpg?v=2" alt="CU19 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU19-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU19-5-boceto.jpg?v=2" alt="CU19 Boceto de pantalla" width="100%"/></a>

## CU20 · Registro de realización de la prueba

**Actor:** Médico. El médico registra que la prueba se ha hecho: comprueba preparación y consentimiento si la prueba los exige, marca la cita como realizada y la solicitud como REALIZADA.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU20-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU20-1-clases-analisis.jpg?v=1" alt="CU20 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU20-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU20-2-secuencia-analisis.jpg?v=1" alt="CU20 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU20-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU20-3-clases-diseno.jpg?v=1" alt="CU20 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU20-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU20-4-secuencia-diseno.jpg?v=1" alt="CU20 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU20-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU20-5-boceto.jpg?v=1" alt="CU20 Boceto de pantalla" width="100%"/></a>

## CU21 · Registro de incidencias de la prueba

**Actor:** Médico. El médico añade incidencias (tipo y gravedad) a una prueba; una clave de envío evita registrar dos veces la misma.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU21-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU21-1-clases-analisis.jpg?v=1" alt="CU21 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU21-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU21-2-secuencia-analisis.jpg?v=1" alt="CU21 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU21-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU21-3-clases-diseno.jpg?v=1" alt="CU21 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU21-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU21-4-secuencia-diseno.jpg?v=1" alt="CU21 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU21-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU21-5-boceto.jpg?v=1" alt="CU21 Boceto de pantalla" width="100%"/></a>

## CU22 · Estadísticas de solicitudes del médico

**Actor:** Médico. Estadísticas de las solicitudes del médico: recuento por estado, esperas por prioridad, uso por tipo de prueba y adherencia al seguimiento, con exportación a CSV.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU22-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU22-1-clases-analisis.jpg?v=1" alt="CU22 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU22-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU22-2-secuencia-analisis.jpg?v=1" alt="CU22 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU22-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU22-3-clases-diseno.jpg?v=1" alt="CU22 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU22-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU22-4-secuencia-diseno.jpg?v=1" alt="CU22 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU22-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU22-5-boceto.jpg?v=1" alt="CU22 Boceto de pantalla" width="100%"/></a>

## CU23 · Dar de alta y modificar datos de los pacientes

**Actor:** Administrativo. Alta, búsqueda y modificación de fichas de pacientes con validación del DNI/NIE.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU23-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU23-1-clases-analisis.jpg?v=1" alt="CU23 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU23-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU23-2-secuencia-analisis.jpg?v=1" alt="CU23 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU23-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU23-3-clases-diseno.jpg?v=1" alt="CU23 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU23-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU23-4-secuencia-diseno.jpg?v=1" alt="CU23 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU23-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU23-5-boceto.jpg?v=1" alt="CU23 Boceto de pantalla" width="100%"/></a>

## CU24 · Baja de un paciente

**Actor:** Administrativo. Baja con motivo de un paciente activo; la ficha se conserva y deja de salir entre los activos.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU24-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU24-1-clases-analisis.jpg?v=1" alt="CU24 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU24-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU24-2-secuencia-analisis.jpg?v=1" alt="CU24 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU24-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU24-3-clases-diseno.jpg?v=1" alt="CU24 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU24-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU24-4-secuencia-diseno.jpg?v=1" alt="CU24 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU24-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU24-5-boceto.jpg?v=1" alt="CU24 Boceto de pantalla" width="100%"/></a>

## CU25 · Creación y reprogramación de citas

**Actor:** Administrativo. Antes de reprogramar se comprueban el horario de citación y los solapamientos de paciente, médico, sala y agenda diaria.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU25-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU25-1-clases-analisis.jpg?v=2" alt="CU25 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU25-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU25-2-secuencia-analisis.jpg?v=2" alt="CU25 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU25-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU25-3-clases-diseno.jpg?v=2" alt="CU25 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU25-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU25-4-secuencia-diseno.jpg?v=2" alt="CU25 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU25-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU25-5-boceto.jpg?v=2" alt="CU25 Boceto de pantalla" width="100%"/></a>

## CU26 · Cancelación de una cita

**Actor:** Administrativo. El administrativo cancela una cita futura del paciente con un motivo, y se guarda la cancelación con origen ADMINISTRATIVO.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU26-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU26-1-clases-analisis.jpg?v=1" alt="CU26 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU26-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU26-2-secuencia-analisis.jpg?v=1" alt="CU26 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU26-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU26-3-clases-diseno.jpg?v=1" alt="CU26 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU26-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU26-4-secuencia-diseno.jpg?v=1" alt="CU26 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU26-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU26-5-boceto.jpg?v=1" alt="CU26 Boceto de pantalla" width="100%"/></a>

## CU27 · Gestión de agenda diaria

**Actor:** Administrativo. Eventos de la agenda diaria de cada médico (consulta, guardia, reunión, docencia), sin solapes ni choques con sus citas activas.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU27-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU27-1-clases-analisis.jpg?v=1" alt="CU27 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU27-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU27-2-secuencia-analisis.jpg?v=1" alt="CU27 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU27-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU27-3-clases-diseno.jpg?v=1" alt="CU27 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU27-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU27-4-secuencia-diseno.jpg?v=1" alt="CU27 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU27-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU27-5-boceto.jpg?v=1" alt="CU27 Boceto de pantalla" width="100%"/></a>

## CU28 · Gestionar la lista de espera

**Actor:** Administrativo. Inclusión de solicitudes en la lista de espera (una entrada activa por solicitud), consulta con filtros y retirada.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU28-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU28-1-clases-analisis.jpg?v=1" alt="CU28 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU28-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU28-2-secuencia-analisis.jpg?v=1" alt="CU28 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU28-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU28-3-clases-diseno.jpg?v=1" alt="CU28 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU28-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU28-4-secuencia-diseno.jpg?v=1" alt="CU28 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU28-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU28-5-boceto.jpg?v=1" alt="CU28 Boceto de pantalla" width="100%"/></a>

## CU29 · Gestión de prioridades (lista de espera)

**Actor:** Administrativo. Cambio de prioridad de una entrada y reordenación de la cola por prioridad y fecha de inclusión.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU29-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU29-1-clases-analisis.jpg?v=2" alt="CU29 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU29-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU29-2-secuencia-analisis.jpg?v=2" alt="CU29 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU29-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU29-3-clases-diseno.jpg?v=2" alt="CU29 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU29-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU29-4-secuencia-diseno.jpg?v=2" alt="CU29 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU29-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU29-5-boceto.jpg?v=2" alt="CU29 Boceto de pantalla" width="100%"/></a>

## CU30 · Gestionar huecos en la agenda

**Actor:** Administrativo. Huecos libres de las agendas, con pacientes sugeridos de la lista de espera; al asignar uno se crea la cita, la solicitud pasa a CITADA y la entrada sale de la lista.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU30-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU30-1-clases-analisis.jpg?v=1" alt="CU30 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU30-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU30-2-secuencia-analisis.jpg?v=1" alt="CU30 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU30-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU30-3-clases-diseno.jpg?v=1" alt="CU30 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU30-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU30-4-secuencia-diseno.jpg?v=1" alt="CU30 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU30-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU30-5-boceto.jpg?v=1" alt="CU30 Boceto de pantalla" width="100%"/></a>

## CU31 · Informes operativos

**Actor:** Administrativo. Agregación de datos de seis repositorios (citas, agendas, cancelaciones, lista de espera, solicitudes e incidencias) y exportación a CSV.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU31-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU31-1-clases-analisis.jpg?v=2" alt="CU31 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU31-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU31-2-secuencia-analisis.jpg?v=2" alt="CU31 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU31-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU31-3-clases-diseno.jpg?v=2" alt="CU31 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU31-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU31-4-secuencia-diseno.jpg?v=2" alt="CU31 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU31-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU31-5-boceto.jpg?v=2" alt="CU31 Boceto de pantalla" width="100%"/></a>

## CU32 · Configurar parámetros del sistema

**Actor:** Administrador. Alta y modificación de tipos de prueba del catálogo con sus requisitos, y horario de citación (días, apertura y cierre).

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU32-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU32-1-clases-analisis.jpg?v=1" alt="CU32 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU32-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU32-2-secuencia-analisis.jpg?v=1" alt="CU32 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU32-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU32-3-clases-diseno.jpg?v=1" alt="CU32 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU32-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU32-4-secuencia-diseno.jpg?v=1" alt="CU32 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU32-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU32-5-boceto.jpg?v=1" alt="CU32 Boceto de pantalla" width="100%"/></a>

## CU33 · Gestionar roles y permisos

**Actor:** Administrador. Cambio de rol y de permisos de los usuarios; siempre queda al menos un administrador activo.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU33-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU33-1-clases-analisis.jpg?v=1" alt="CU33 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU33-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU33-2-secuencia-analisis.jpg?v=1" alt="CU33 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU33-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU33-3-clases-diseno.jpg?v=1" alt="CU33 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU33-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU33-4-secuencia-diseno.jpg?v=1" alt="CU33 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU33-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU33-5-boceto.jpg?v=1" alt="CU33 Boceto de pantalla" width="100%"/></a>

## CU34 · Auditoría de actividades del sistema

**Actor:** Administrador. Consulta filtrada de los eventos del sistema (sesiones, cambios de administración y fallos de integración); la propia consulta queda registrada.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU34-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU34-1-clases-analisis.jpg?v=1" alt="CU34 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU34-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU34-2-secuencia-analisis.jpg?v=1" alt="CU34 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU34-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU34-3-clases-diseno.jpg?v=1" alt="CU34 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU34-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU34-4-secuencia-diseno.jpg?v=1" alt="CU34 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU34-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU34-5-boceto.jpg?v=1" alt="CU34 Boceto de pantalla" width="100%"/></a>

## CU35 · Auditoría de accesos a datos clínicos

**Actor:** Administrador. Decoradores `*ServiceAuditado` que registran cada acceso en un registro de solo lectura, y consulta de ese registro por el administrador.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU35-1-clases-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU35-1-clases-analisis.jpg?v=2" alt="CU35 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU35-2-secuencia-analisis.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU35-2-secuencia-analisis.jpg?v=2" alt="CU35 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU35-3-clases-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU35-3-clases-diseno.jpg?v=2" alt="CU35 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU35-4-secuencia-diseno.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU35-4-secuencia-diseno.jpg?v=2" alt="CU35 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU35-5-boceto.jpg?v=2"><img src="diagramas/analisis-y-diseno/CU35-5-boceto.jpg?v=2" alt="CU35 Boceto de pantalla" width="100%"/></a>

## CU36 · Integración con los sistemas hospitalarios

**Actor:** Administrador. Configuración validada de la conexión con SSO, HCE, Admisión y RIS/PACS (dirección https, estándar admitido por el sistema y tiempo de espera), y comprobación de las conexiones activas: un sistema que no responde deja una alerta en `MonitorIntegraciones` y un evento `FALLO_INTEGRACION` en la auditoría del sistema.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU36-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU36-1-clases-analisis.jpg?v=1" alt="CU36 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU36-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU36-2-secuencia-analisis.jpg?v=1" alt="CU36 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU36-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU36-3-clases-diseno.jpg?v=1" alt="CU36 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU36-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU36-4-secuencia-diseno.jpg?v=1" alt="CU36 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU36-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU36-5-boceto.jpg?v=1" alt="CU36 Boceto de pantalla" width="100%"/></a>

## CU37 · Estadísticas globales del servicio

**Actor:** Administrador. Indicadores agregados del hospital sin datos personales: usuarios por rol, solicitudes y citas por estado, tendencia de los últimos doce meses y solicitudes por tipo de prueba.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU37-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU37-1-clases-analisis.jpg?v=1" alt="CU37 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU37-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU37-2-secuencia-analisis.jpg?v=1" alt="CU37 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU37-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU37-3-clases-diseno.jpg?v=1" alt="CU37 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU37-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU37-4-secuencia-diseno.jpg?v=1" alt="CU37 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU37-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU37-5-boceto.jpg?v=1" alt="CU37 Boceto de pantalla" width="100%"/></a>

## CU38 · Reportes de uso del sistema

**Actor:** Administrador. Reporte de uso de un periodo a partir de los eventos del sistema y los accesos clínicos, por tipo de usuario, caso de uso y día, descargable en CSV o PDF.

### Clases de análisis

<a href="diagramas/analisis-y-diseno/CU38-1-clases-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU38-1-clases-analisis.jpg?v=1" alt="CU38 Clases de análisis" width="100%"/></a>

### Secuencia de análisis

<a href="diagramas/analisis-y-diseno/CU38-2-secuencia-analisis.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU38-2-secuencia-analisis.jpg?v=1" alt="CU38 Secuencia de análisis" width="100%"/></a>

### Clases de diseño

<a href="diagramas/analisis-y-diseno/CU38-3-clases-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU38-3-clases-diseno.jpg?v=1" alt="CU38 Clases de diseño" width="100%"/></a>

### Secuencia de diseño

<a href="diagramas/analisis-y-diseno/CU38-4-secuencia-diseno.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU38-4-secuencia-diseno.jpg?v=1" alt="CU38 Secuencia de diseño" width="100%"/></a>

### Boceto de pantalla

<a href="diagramas/analisis-y-diseno/CU38-5-boceto.jpg?v=1"><img src="diagramas/analisis-y-diseno/CU38-5-boceto.jpg?v=1" alt="CU38 Boceto de pantalla" width="100%"/></a>
