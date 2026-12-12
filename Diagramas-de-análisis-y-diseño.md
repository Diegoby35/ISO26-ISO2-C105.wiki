# Diagramas de análisis y diseño

Diagramas hechos en **Visual Paradigm 18.1** para 10 casos de uso ya implementados. Se han elegido para cubrir los cuatro actores y estructuras distintas: decorador, adaptador, agregación, temporizador y ordenación.

- **Proyecto de Visual Paradigm:** [`docs/diagramas/SESCAM-analisis-diseno.vpp`](https://github.com/Diegoby35/ISO26-ISO2-C105/tree/develop/docs/diagramas), con un paquete por CU.
- **Diagramas de diseño:** salen del código de `develop` del 10/12/2026 (el CU36, del 12/12/2026): las clases, los métodos públicos y las relaciones reales del cliente web y del servidor.
- **Diagramas de análisis:** usan los estereotipos *boundary*, *control* y *entity* del PUD.

Para cada CU hay 5 diagramas:

1. **Clases de análisis**
2. **Secuencia de análisis**: el escenario principal.
3. **Clases de diseño**
4. **Secuencia de diseño**: la operación principal, desde la petición HTTP hasta los repositorios.
5. **Boceto de pantalla**: la página del cliente web.

Pulsa una imagen para verla a tamaño completo.

> **Auditoría de accesos clínicos (CU35, D-22).** En los CU cuyo servicio se registra envuelto en un decorador `*ServiceAuditado` (CU04, CU05, CU18, CU19, CU25 y CU29), las secuencias de diseño dibujan ese decorador entre el controlador y el `*ServiceImpl`, con su llamada a `IAuditoriaClinica.registrar(...)` tras la operación y el registro `DENEGADO` cuando el servicio lanza `SecurityException`. El diagrama de clases de diseño incluye el decorador e `IAuditoriaClinica`, y en el análisis aparece como la clase de control `AuditoriaAccesosClinicos`. El CU29 usa el decorador del CU28 (`GestionListaEsperaServiceAuditado`), que registra el cambio de prioridad con el código `CU29` (D-36). El CU16 y el CU31 no tienen decorador en el cableado real, y el CU35 es la propia auditoría.
>
> **Integración con los sistemas hospitalarios (CU36).** No lleva decorador de auditoría clínica porque no toca datos de pacientes: los cambios de configuración (`CAMBIO_CONFIGURACION`) y los fallos de conexión (`FALLO_INTEGRACION`) se registran en la auditoría del sistema del CU34 a través de `IRegistroActividad`.

## Índice

| CU | Nombre | Actor | Qué muestra |
|---|---|---|---|
| [CU04](#cu04--solicitud-de-cancelación-de-citas) | Solicitud de cancelación de citas | Paciente | Flujo del paciente que crea una cancelación que luego ve Admisión. |
| [CU05](#cu05--notificaciones-y-recordatorios-de-citas) | Notificaciones y recordatorios de citas | Paciente / sistema | Un temporizador del sistema programa los recordatorios y los envía por un canal detrás de una interfaz. |
| [CU16](#cu16--gestión-de-agendas-de-realización) | Gestión de agendas de realización | Médico | Agendas compuestas por huecos, con comprobación de conflictos de sala. |
| [CU18](#cu18--creación-de-informes) | Creación de informes | Médico | Ciclo de vida del informe (borrador → firmado → nueva versión) y cambio de la solicitud a INFORMADA. |
| [CU19](#cu19--consulta-de-informes-e-imágenes) | Consulta de informes e imágenes | Médico | Integración con RIS/PACS mediante un adaptador (`IRisPacs`), con aviso si el PACS no está disponible. |
| [CU25](#cu25--creación-y-reprogramación-de-citas) | Creación y reprogramación de citas | Administrativo | Antes de reprogramar se comprueban el horario de citación y los solapamientos de paciente, médico, sala y agenda diaria. |
| [CU29](#cu29--gestión-de-prioridades-lista-de-espera) | Gestión de prioridades (lista de espera) | Administrativo | Cambio de prioridad de una entrada y reordenación de la cola por prioridad y fecha de inclusión. |
| [CU31](#cu31--informes-operativos) | Informes operativos | Administrativo | Agregación de datos de seis repositorios (citas, agendas, cancelaciones, lista de espera, solicitudes e incidencias) y exportación a CSV. |
| [CU35](#cu35--auditoría-de-accesos-a-datos-clínicos) | Auditoría de accesos a datos clínicos | Administrador | Decoradores `*ServiceAuditado` que registran cada acceso en un registro de solo lectura, y consulta de ese registro por el administrador. |
| [CU36](#cu36--integración-con-los-sistemas-hospitalarios) | Integración con los sistemas hospitalarios | Administrador | Configuración validada de la conexión con SSO, HCE, Admisión y RIS/PACS, y comprobación de las conexiones activas: un sistema que no responde deja una alerta y un evento en la auditoría del sistema. |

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
