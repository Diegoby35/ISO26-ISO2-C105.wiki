# 📋 Requisitos funcionales y casos de uso
 
---
 
## 🧑 Pacientes
 
| ID | Requisito |
|:-:|---|
| **RF01** | El paciente podrá consultar sus citas programadas. |
| **RF02** | El paciente podrá confirmar sus citas programadas. |
| **RF03** | El paciente podrá solicitar el cambio de sus citas programadas. |
| **RF04** | El paciente podrá solicitar la cancelación de sus citas programadas. |
| **RF05** | El paciente podrá recibir notificaciones y recordatorios de sus citas, así como su preparación previa. |
| **RF06** | El paciente podrá recibir notificaciones de la disponibilidad de sus informes. |
| **RF07** | El paciente podrá consultar el historial de sus pruebas realizadas. |
| **RF08** | El paciente podrá comunicar incidencias. |
| **RF09** | El paciente podrá responder encuestas de satisfacción. |
| **RF10** | El paciente podrá acceder a información sobre sus pruebas de seguimiento y revisiones periódicas. |
 
---
 
## 🩺 Médicos
 
> ℹ️ Los médicos tienen, además, las funcionalidades de paciente que les apliquen.
 
| ID | Requisito |
|:-:|---|
| **RF11** | El médico podrá solicitar pruebas diagnósticas indicando la indicación clínica, la justificación y el nivel de prioridad (urgente, preferente u ordinario). |
| **RF12** | El médico podrá prescribir pruebas de seguimiento con una periodicidad (por ejemplo, control de nódulos, revisiones oncológicas o cribados). |
| **RF13** | El sistema generará automáticamente la necesidad de nuevas citas a partir de las pruebas de seguimiento prescritas. |
| **RF14** | El médico podrá gestionar sus solicitudes de pruebas. |
| **RF15** | El médico podrá consultar el estado de sus solicitudes de pruebas. |
| **RF16** | El médico podrá gestionar las agendas de realización disponibles. |
| **RF17** | El médico podrá consultar las agendas de realización disponibles. |
| **RF18** | El médico podrá crear informes de las pruebas de sus pacientes. |
| **RF19** | El médico podrá consultar los informes e imágenes de sus pacientes. |
| **RF20** | El médico podrá registrar la realización de una prueba. |
| **RF21** | El médico podrá registrar incidencias. |
| **RF22** | El médico podrá consultar estadísticas de sus solicitudes: tiempos de espera, uso de recursos y adherencia al seguimiento. |
 
---
 
## 🗂️ Personal administrativo / admisión
 
| ID | Requisito |
|:-:|---|
| **RF23** | El personal administrativo podrá dar de alta y modificar los datos de los pacientes. |
| **RF24** | El personal administrativo podrá dar de baja pacientes. |
| **RF25** | El personal administrativo podrá crear y reprogramar citas. |
| **RF26** | El personal administrativo podrá cancelar/eliminar una cita. |
| **RF27** | El personal administrativo podrá gestionar las agendas diarias de los médicos. |
| **RF28** | El personal administrativo podrá gestionar las listas de espera. |
| **RF29** | El personal administrativo podrá gestionar las prioridades de las citas. |
| **RF30** | El personal administrativo podrá gestionar los huecos de agenda. |
| **RF31** | El personal administrativo podrá generar informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones. |
 
---
 
## ⚙️ Administradores del sistema
 
| ID | Requisito |
|:-:|---|
| **RF32** | El administrador podrá configurar los parámetros del sistema (tipos de pruebas, protocolos, horarios, políticas de citación y prioridades). |
| **RF33** | El administrador podrá gestionar los roles y permisos de los usuarios. |
| **RF34** | El administrador podrá auditar las actividades realizadas en el sistema. |
| **RF35** | El administrador podrá auditar los accesos a los datos clínicos. |
| **RF36** | El administrador podrá gestionar la integración con otros sistemas hospitalarios (SSO, HCE, admisión y RIS/PACS). |
| **RF37** | El administrador podrá generar estadísticas globales. |
| **RF38** | El administrador podrá generar reportes de uso. |

---

# 🧩 Casos de uso

> Cada requisito RFxx se corresponde con un caso de uso CUxx (1 RF = 1 CU = 1 iteración). El detalle de cada caso está en su issue padre, dividida en dos sub-issues: **Cliente** y **Servidor**.

| CU | RF | Caso de uso | Issue | Cliente | Servidor |
|:-:|:-:|---|:-:|:-:|:-:|
| **CU01** | RF01 | Consulta de citas programadas | [#58](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/58) | [#77](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/77) | [#78](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/78) |
| **CU02** | RF02 | Confirmación de citas programadas | [#59](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/59) | [#79](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/79) | [#80](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/80) |
| **CU03** | RF03 | Solicitud de cambio de citas programadas | [#60](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/60) | [#81](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/81) | [#82](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/82) |
| **CU04** | RF04 | Solicitud de cancelación de citas programadas | [#61](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/61) | [#83](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/83) | [#84](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/84) |
| **CU05** | RF05 | Recepción de notificaciones y recordatorios de citas | [#62](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/62) | [#85](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/85) | [#86](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/86) |
| **CU06** | RF06 | Notificación de disponibilidad de informes | [#63](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/63) | [#87](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/87) | [#88](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/88) |
| **CU07** | RF07 | Consulta del historial de pruebas realizadas | [#64](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/64) | [#89](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/89) | [#90](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/90) |
| **CU08** | RF08 | Comunicar incidencias | [#42](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/42) | [#91](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/91) | [#92](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/92) |
| **CU09** | RF09 | Responder encuesta de satisfacción | [#43](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/43) | [#93](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/93) | [#94](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/94) |
| **CU10** | RF10 | Acceso a información sobre pruebas de seguimiento y revisiones periódicas | [#65](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/65) | [#95](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/95) | [#96](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/96) |
| **CU11** | RF11 | Solicitud de pruebas diagnósticas | [#48](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/48) | [#97](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/97) | [#98](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/98) |
| **CU12** | RF12 | Prescripción de pruebas de seguimiento | [#49](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/49) | [#99](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/99) | [#100](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/100) |
| **CU13** | RF13 | Generación automática de citas de seguimiento | [#50](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/50) | [#101](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/101) | [#102](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/102) |
| **CU14** | RF14 | Gestión de solicitudes de pruebas | [#51](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/51) | [#103](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/103) | [#104](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/104) |
| **CU15** | RF15 | Consulta del estado de solicitudes de pruebas | [#52](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/52) | [#105](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/105) | [#106](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/106) |
| **CU16** | RF16 | Gestión de agendas de realización disponibles | [#53](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/53) | [#107](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/107) | [#108](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/108) |
| **CU17** | RF17 | Consulta de agendas de realización disponibles | [#54](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/54) | [#109](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/109) | [#110](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/110) |
| **CU18** | RF18 | Creación de informes | [#35](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/35) | [#111](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/111) | [#112](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/112) |
| **CU19** | RF19 | Consulta de informes e imágenes | [#36](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/36) | [#113](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/113) | [#114](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/114) |
| **CU20** | RF20 | Registro de realización de la prueba | [#32](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/32) | [#115](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/115) | [#116](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/116) |
| **CU21** | RF21 | Registro de incidencias de la prueba | [#33](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/33) | [#117](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/117) | [#118](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/118) |
| **CU22** | RF22 | Estadísticas de solicitudes del médico | [#18](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/18) | [#119](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/119) | [#120](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/120) |
| **CU23** | RF23 | Dar de alta y modificar datos de los pacientes | [#8](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/8) | [#121](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/121) | [#122](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/122) |
| **CU24** | RF24 | Baja de un paciente | [#47](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/47) | [#123](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/123) | [#125](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/125) |
| **CU25** | RF25 | Creación y reprogramación de citas | [#9](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/9) | [#126](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/126) | [#127](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/127) |
| **CU26** | RF26 | Cancelación de una cita | [#66](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/66) | [#128](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/128) | [#129](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/129) |
| **CU27** | RF27 | Gestión de agenda diaria | [#17](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/17) | [#130](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/130) | [#131](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/131) |
| **CU28** | RF28 | Gestionar la lista de espera | [#67](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/67) | [#132](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/132) | [#133](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/133) |
| **CU29** | RF29 | Gestionar las prioridades de las citas | [#68](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/68) | [#134](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/134) | [#135](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/135) |
| **CU30** | RF30 | Gestionar huecos en la agenda | [#69](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/69) | [#136](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/136) | [#137](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/137) |
| **CU31** | RF31 | Informes operativos de ocupación y esperas | [#19](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/19) | [#138](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/138) | [#139](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/139) |
| **CU32** | RF32 | Configurar parámetros del sistema | [#28](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/28) | [#140](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/140) | [#141](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/141) |
| **CU33** | RF33 | Gestionar roles y permisos | [#29](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/29) | [#142](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/142) | [#143](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/143) |
| **CU34** | RF34 | Auditoría de actividades del sistema | [#21](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/21) | [#144](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/144) | [#145](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/145) |
| **CU35** | RF35 | Auditoría de accesos a datos clínicos | [#46](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/46) | [#146](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/146) | [#147](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/147) |
| **CU36** | RF36 | Gestionar la integración con sistemas hospitalarios | [#30](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/30) | [#148](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/148) | [#149](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/149) |
| **CU37** | RF37 | Estadísticas globales del servicio | [#20](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/20) | [#150](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/150) | [#151](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/151) |
| **CU38** | RF38 | Reportes de uso del sistema | [#56](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/56) | [#152](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/152) | [#153](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/153) |

---

## 🧑 Pacientes

<details>
<summary><b>CU01 · Consulta de citas programadas</b> (RF01)</summary>

**Issue:** [#58](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/58) · **Sub-issues:** Cliente [#77](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/77) · Servidor [#78](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/78)

**Contratos e interfaces**

- Cliente: El paciente abre su agenda y solicita consultar citas; la interfaz muestra filtros de fecha, tipo y estado y el resultado recibido.
- Servidor: Autoriza el acceso a la agenda del paciente, consulta las citas vinculadas a su identidad y devuelve fecha, hora, centro, tipo de prueba y estado, diferenciando futuras y realizadas.

**Criterios de aceptación**

- El paciente puede consultar el listado completo de sus citas programadas
- El sistema muestra la fecha, hora, centro, tipo de prueba y estado de cada cita
- El paciente puede identificar fácilmente las citas futuras y las ya realizadas

**Decisiones**

- La consulta de citas se realizará desde el perfil del paciente y la agenda asociada

</details>

<details>
<summary><b>CU02 · Confirmación de citas programadas</b> (RF02)</summary>

**Issue:** [#59](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/59) · **Sub-issues:** Cliente [#79](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/79) · Servidor [#80](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/80)

**Contratos e interfaces**

- Cliente: El paciente selecciona una o varias citas y envía la confirmación; la interfaz muestra el resultado y el estado actualizado.
- Servidor: Valida que las citas pertenecen al paciente y admiten confirmación, registra el cambio de estado y devuelve la agenda actualizada.

**Criterios de aceptación**

- El paciente puede confirmar una cita programada desde la vista de agenda o detalle de la cita
- El sistema registra la confirmación asociada a la cita seleccionada
- La cita confirmada se muestra con un estado actualizado en la agenda del paciente

**Decisiones**

- La confirmación será un cambio de estado explícito de la cita tras la acción del paciente

</details>

<details>
<summary><b>CU03 · Solicitud de cambio de citas programadas</b> (RF03)</summary>

**Issue:** [#60](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/60) · **Sub-issues:** Cliente [#81](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/81) · Servidor [#82](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/82)

**Contratos e interfaces**

- Cliente: El paciente selecciona una cita, indica motivo y franjas preferidas y envía la solicitud de cambio; puede consultar el estado de esa petición.
- Servidor: Verifica la relación paciente-cita, registra la solicitud sin cambiar por sí mismo la cita asignada y la deja disponible para resolución por Admisión.

**Criterios de aceptación**

- El paciente puede solicitar un cambio de una cita ya programada
- El sistema permite indicar la nueva opción preferida para la cita
- La petición de cambio queda registrada para su revisión o gestión por personal sanitario o administrativo

**Decisiones**

- La solicitud de cambio se diferenciará de la cancelación para conservar trazabilidad de la demanda del paciente

</details>

<details>
<summary><b>CU04 · Solicitud de cancelación de citas programadas</b> (RF04)</summary>

**Issue:** [#61](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/61) · **Sub-issues:** Cliente [#83](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/83) · Servidor [#84](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/84)

**Contratos e interfaces**

- Cliente: El paciente selecciona una cita, indica el motivo de cancelación y envía la solicitud; recibe confirmación del resultado.
- Servidor: Valida titularidad y estado de la cita, registra la cancelación, actualiza su disponibilidad y evita futuros recordatorios de esa cita.

**Criterios de aceptación**

- El paciente puede solicitar la cancelación de una cita previamente programada
- El sistema registra la cancelación y actualiza el estado de la cita
- La cita cancelada queda excluida de la agenda del paciente y de las notificaciones futuras

**Decisiones**

- La cancelación se gestionará como una solicitud con estado finalizado en la agenda del paciente

</details>

<details>
<summary><b>CU05 · Recepción de notificaciones y recordatorios de citas</b> (RF05)</summary>

**Issue:** [#62](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/62) · **Sub-issues:** Cliente [#85](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/85) · Servidor [#86](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/86)

**Contratos e interfaces**

- Cliente: El paciente recibe y consulta el recordatorio y las instrucciones de preparación en el canal habilitado.
- Servidor: Programa y genera el recordatorio según la cita y la antelación configurada; obtiene las instrucciones asociadas y remite la notificación al canal del paciente.

**Criterios de aceptación**

- El paciente recibe notificaciones y recordatorios de sus citas programadas
- El sistema informa sobre la preparación previa recomendada antes de la prueba o visita
- La notificación se presenta con suficiente antelación y con un formato claro para el paciente

**Decisiones**

- Los mensajes se enviarán por canal configurable y mantendrán el contexto de la cita y la preparación previa

</details>

<details>
<summary><b>CU06 · Notificación de disponibilidad de informes</b> (RF06)</summary>

**Issue:** [#63](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/63) · **Sub-issues:** Cliente [#87](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/87) · Servidor [#88](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/88)

**Contratos e interfaces**

- Cliente: El paciente recibe el aviso y abre el informe desde la notificación o desde su historial.
- Servidor: Detecta que el informe está disponible, genera el aviso y proporciona un acceso sujeto a la autorización del paciente.

**Criterios de aceptación**

- El paciente recibe una notificación cuando un informe médico está disponible
- El sistema permite acceder al informe desde la notificación o desde el historial del paciente
- La disponibilidad del informe se actualiza en el estado correspondiente en el sistema

**Decisiones**

- La notificación de informes se gestionará de forma diferenciada de los recordatorios de citas

</details>

<details>
<summary><b>CU07 · Consulta del historial de pruebas realizadas</b> (RF07)</summary>

**Issue:** [#64](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/64) · **Sub-issues:** Cliente [#89](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/89) · Servidor [#90](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/90)

**Contratos e interfaces**

- Cliente: El paciente solicita su historial y selecciona una prueba para consultar el detalle, resultado e informe asociado.
- Servidor: Autoriza el acceso, recupera las pruebas realizadas vinculadas al paciente, las ordena por fecha y devuelve solo la información que este puede consultar.

**Criterios de aceptación**

- El paciente puede consultar el historial de pruebas realizadas en su perfil
- El sistema presenta de forma ordenada las pruebas realizadas por fecha
- El paciente puede acceder a la información asociada a cada prueba y su resultado

**Decisiones**

- El historial incluirá pruebas realizadas y los informes vinculados, sin exponer información no autorizada

</details>

<details>
<summary><b>CU08 · Comunicar incidencias</b> (RF08)</summary>

**Issue:** [#42](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/42) · **Sub-issues:** Cliente [#91](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/91) · Servidor [#92](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/92)

**Contratos e interfaces**

- Cliente: El paciente selecciona una cita o prueba, informa tipo y descripción de la incidencia y envía el formulario.
- Servidor: Valida la asociación con el paciente, registra la incidencia como abierta y notifica al personal de Admisión; permite consultar y actualizar su estado conforme a permisos.
- Sistema externo: Admisión recibe la notificación mediante el canal o interfaz definido para el proyecto.

**Criterios de aceptación**

- Se notifica a Admisión cada incidencia comunicada por un paciente
- La incidencia mantiene su estado (abierta o cerrada)

**Decisiones**

- Admisión es el receptor de las incidencias de los pacientes

</details>

<details>
<summary><b>CU09 · Responder encuesta de satisfacción</b> (RF09)</summary>

**Issue:** [#43](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/43) · **Sub-issues:** Cliente [#93](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/93) · Servidor [#94](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/94)

**Contratos e interfaces**

- Cliente: Tras una prueba realizada, el paciente envía una puntuación y, opcionalmente, un comentario; la interfaz confirma el registro.
- Servidor: Verifica que la prueba pertenece al paciente, está realizada y no tiene ya una respuesta; registra una única encuesta asociada a la prueba.

**Criterios de aceptación**

- Solo se puede responder la encuesta de una prueba realizada
- Se puntúa y se puede añadir un comentario opcional
- Hay una única respuesta por prueba

**Decisiones**

- La encuesta se vincula a la prueba, no a la cita

</details>

<details>
<summary><b>CU10 · Acceso a información sobre pruebas de seguimiento y revisiones periódicas</b> (RF10)</summary>

**Issue:** [#65](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/65) · **Sub-issues:** Cliente [#95](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/95) · Servidor [#96](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/96)

**Contratos e interfaces**

- Cliente: El paciente consulta las pruebas de seguimiento y revisiones, su frecuencia, objetivo, indicaciones y fecha estimada.
- Servidor: Autoriza el acceso y devuelve el plan y la información de seguimiento vinculados al paciente, sin permitir que la consulta modifique la prescripción.

**Criterios de aceptación**

- El paciente puede acceder a información clara sobre sus pruebas de seguimiento y revisiones periódicas
- El sistema presenta la frecuencia, el objetivo y la fecha estimada de cada revisión o prueba
- La información queda disponible para el paciente en un apartado específico de su historial clínico

**Decisiones**

- La información sobre seguimientos y revisiones periódicas se mostrará como parte del plan de seguimiento del paciente

</details>


---

## 🩺 Médicos

<details>
<summary><b>CU11 · Solicitud de pruebas diagnósticas</b> (RF11)</summary>

**Issue:** [#48](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/48) · **Sub-issues:** Cliente [#97](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/97) · Servidor [#98](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/98)

**Contratos e interfaces**

- Cliente: El médico selecciona paciente y tipo del catálogo e introduce indicación clínica, justificación y prioridad urgente, preferente u ordinaria; envía la solicitud y recibe confirmación.
- Servidor: Comprueba la identidad y permisos del médico, valida los datos y valores permitidos, guarda la solicitud vinculada al paciente, prescriptor y tipo de prueba, y devuelve su identificador y estado inicial.

**Criterios de aceptación**

- Un médico puede registrar una solicitud diagnóstica indicando la indicación clínica, la justificación y una prioridad válida.
- El sistema valida que los campos obligatorios están completos y conserva la solicitud asociada al paciente, al médico prescriptor y al tipo de prueba.
- La solicitud queda disponible para su gestión, citación y seguimiento posterior.
- Un usuario sin permisos de médico no puede crear esta solicitud.

**Decisiones**

- Se registran de forma explícita la indicación clínica, la justificación y la prioridad para mantener la trazabilidad de la prescripción.
- La fase y la versión del módulo quedan pendientes de la planificación del equipo.

</details>

<details>
<summary><b>CU12 · Prescripción de pruebas de seguimiento</b> (RF12)</summary>

**Issue:** [#49](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/49) · **Sub-issues:** Cliente [#99](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/99) · Servidor [#100](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/100)

**Contratos e interfaces**

- Cliente: El médico elige paciente y prueba de seguimiento, especifica periodicidad (por ejemplo, control de nódulos, revisión oncológica o cribado) y envía la prescripción.
- Servidor: Autoriza al médico, valida y persiste la prescripción y su periodicidad, vinculándola al paciente para que pueda consultarse y alimentar futuras necesidades de cita.

**Criterios de aceptación**

- Un médico autorizado puede prescribir una prueba de seguimiento indicando la periodicidad correspondiente.
- El sistema conserva la prescripción y la relación con el paciente y el médico responsable.
- La prescripción queda disponible para generar futuras citas y para su posterior consulta.
- Un usuario sin permisos de médico no puede crear esta prescripción.

**Decisiones**

- La periodicidad se modela como dato explícito para poder derivar automáticamente nuevas citas y revisiones.
- Los tipos de periodicidad concretos se definen en análisis y validación clínica.

</details>

<details>
<summary><b>CU13 · Generación automática de citas de seguimiento</b> (RF13)</summary>

**Issue:** [#50](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/50) · **Sub-issues:** Cliente [#101](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/101) · Servidor [#102](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/102)

**Contratos e interfaces**

- Cliente: No requiere una acción humana de inicio; el resultado generado queda disponible para que Admisión lo consulte y asigne.
- Servidor: Un temporizador inicia la evaluación de prescripciones activas vencidas según su periodicidad; el servidor crea una nueva necesidad de cita pendiente de asignación, conserva la referencia a la prescripción y paciente y evita generar duplicados para el mismo periodo.
- Actor de sistema: Temporizador del servidor.

**Criterios de aceptación**

- El sistema genera automáticamente nuevas solicitudes de cita pendientes de asignación cuando se cumple la periodicidad de una prescripción de seguimiento.
- Cada cita generada conserva el origen de la prescripción y la información del paciente asociado.
- Las nuevas solicitudes quedan preparadas para su asignación y gestión por el personal correspondiente.
- La generación se realiza solo para prescripciones válidas y activas.

**Decisiones**

- La generación automática se limita a las prescripciones de seguimiento y no sustituye la revisión humana sobre la programación.
- La regla de generación y las fechas futuras se definen en la capa de negocio y se revisan con el equipo clínico.

</details>

<details>
<summary><b>CU14 · Gestión de solicitudes de pruebas</b> (RF14)</summary>

**Issue:** [#51](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/51) · **Sub-issues:** Cliente [#103](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/103) · Servidor [#104](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/104)

**Contratos e interfaces**

- Cliente: El médico consulta sus solicitudes y puede pedir modificación o eliminación de las que sigan pendientes/no realizadas; confirma la acción seleccionada.
- Servidor: Filtra por médico autenticado, comprueba permisos y estado antes de cada operación, aplica el cambio permitido y devuelve la solicitud actualizada; rechaza las acciones no válidas sin alterar datos.

**Criterios de aceptación**

- Un médico puede gestionar sus solicitudes de pruebas, tales como consultarlas, modificarlas o eliminarlas según el estado vigente.
- El sistema identifica qué solicitudes pertenecen al médico y permite actuar solo sobre ellas.
- Las operaciones de gestión se aplican únicamente a solicitudes que aún no han sido realizados.
- Un usuario sin permisos de médico no puede gestionar solicitudes ajenas.

**Decisiones**

- La gestión se restringe a solicitudes del propio médico y a estados no realizados, alineando el caso de uso con la regla del requisito.
- La política exacta de modificación y eliminación se definirá durante el análisis funcional y la revisión clínica.

</details>

<details>
<summary><b>CU15 · Consulta del estado de solicitudes de pruebas</b> (RF15)</summary>

**Issue:** [#52](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/52) · **Sub-issues:** Cliente [#105](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/105) · Servidor [#106](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/106)

**Contratos e interfaces**

- Cliente: El médico consulta y filtra sus solicitudes por paciente, prueba, fecha o estado; la vista muestra el estado vigente.
- Servidor: Autoriza el acceso a solicitudes del médico, recupera y devuelve los estados actualizados; esta operación es de solo lectura y no cambia solicitudes ni agendas.

**Criterios de aceptación**

- Un médico autorizado puede consultar el estado de sus solicitudes de pruebas en cualquier momento durante su ciclo de vida vigentes para la consulta.
- El sistema muestra el estado actual de cada solicitud, indicando si está pendiente, asignada, en curso o cerrada.
- La información mostrada corresponde a la solicitud y no permite alterar el estado de la misma.
- El caso de uso no modifica los datos del sistema ni las agendas de realización.

**Decisiones**

- La consulta se limita a solicitudes asociadas al médico y a sus permisos.
- El detalle del estado y los filtros se concretarán en análisis para asegurar trazabilidad y usabilidad.

</details>

<details>
<summary><b>CU16 · Gestión de agendas de realización disponibles</b> (RF16)</summary>

**Issue:** [#53](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/53) · **Sub-issues:** Cliente [#107](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/107) · Servidor [#108](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/108)

**Contratos e interfaces**

- Cliente: El médico consulta una agenda disponible y envía una operación de gestión permitida para una agenda aún no realizada.
- Servidor: Autoriza al médico, valida disponibilidad, estado y conflictos de planificación, persiste solo los cambios válidos y devuelve la agenda actualizada o el motivo del rechazo.

**Criterios de aceptación**

- Un médico autorizado puede gestionar las agendas de realización disponibles que aún no hayan sido realizadas.
- El sistema permite consultar y operar sobre la disponibilidad de las agendas según el estado y la planificación vigente.
- Las acciones de gestión se aplican únicamente a agendas todavía no realizadas.
- Un usuario sin permisos de médico no puede alterar la planificación de agendas ajenas.

**Decisiones**

- La gestión de agendas se limita a los recursos disponibles y a las agendas no realizadas, según el requisito.
- El detalle de las operaciones de gestión se revisará en análisis para evitar conflictos de programación.

</details>

<details>
<summary><b>CU17 · Consulta de agendas de realización disponibles</b> (RF17)</summary>

**Issue:** [#54](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/54) · **Sub-issues:** Cliente [#109](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/109) · Servidor [#110](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/110)

**Contratos e interfaces**

- Cliente: El médico consulta agendas disponibles y filtra por fecha, tipo de prueba, modalidad o recurso; la interfaz muestra horarios y huecos.
- Servidor: Autoriza la consulta y devuelve disponibilidad vigente para los recursos accesibles; la lectura no reserva, bloquea ni modifica huecos.

**Criterios de aceptación**

- Un médico autorizado puede consultar las agendas de realización disponibles antes de la realización de la prueba.
- El sistema muestra la disponibilidad vigente y la información relevante para decidir la asignación.
- La consulta no modifica ni bloquea la agenda durante la operación.
- El caso de uso está limitado a agendas y recursos accesibles según el perfil del médico.

**Decisiones**

- La consulta es una operación de lectura que complementa la gestión de agendas y no sustituye la validación de la admisión o del personal responsable.
- Los filtros y el detalle informativo se concretarán durante el análisis funcional.

</details>

<details>
<summary><b>CU18 · Creación de informes</b> (RF18)</summary>

**Issue:** [#35](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/35) · **Sub-issues:** Cliente [#111](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/111) · Servidor [#112](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/112)

**Contratos e interfaces**

- Cliente: El médico redacta hallazgos, conclusión y recomendaciones; puede guardar el informe como borrador o solicitar su firma.
- Servidor: Verifica que la prueba se ha realizado y corresponde a un paciente accesible al médico, valida los campos y permisos, persiste el borrador o firma el informe; un informe firmado no se modifica, se versiona según las reglas del sistema.

**Criterios de aceptación**

- Solo se puede crear el informe de una prueba realizada de sus pacientes
- El informe contiene hallazgos, conclusión y recomendaciones

**Decisiones**

- Un informe firmado queda cerrado y solo se versiona

</details>

<details>
<summary><b>CU19 · Consulta de informes e imágenes</b> (RF19)</summary>

**Issue:** [#36](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/36) · **Sub-issues:** Cliente [#113](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/113) · Servidor [#114](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/114)

**Contratos e interfaces**

- Cliente: El médico filtra informes por paciente, fecha o tipo de prueba, abre un informe y solicita visualizar las imágenes asociadas.
- Servidor: Autoriza el acceso a los datos del paciente, recupera informes y metadatos y solicita los estudios al RIS/PACS a través de un adaptador cuando esté disponible; devuelve el resultado autorizado al cliente.
- Sistema externo: RIS/PACS proporciona estudios e imágenes mediante la interfaz acordada, simulable durante el desarrollo.

**Criterios de aceptación**

- Un médico solo accede a informes e imágenes de sus pacientes
- Se puede filtrar por paciente, fecha y tipo de prueba
- Desde el informe se accede a las imágenes asociadas

**Decisiones**

- La creación (CU18) y la consulta (CU19) de informes se tratan como casos de uso separados

</details>

<details>
<summary><b>CU20 · Registro de realización de la prueba</b> (RF20)</summary>

**Issue:** [#32](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/32) · **Sub-issues:** Cliente [#115](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/115) · Servidor [#116](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/116)

**Contratos e interfaces**

- Cliente: El médico abre una cita asignada, confirma preparación previa y consentimiento cuando se requieran e introduce fecha, hora y observaciones de realización.
- Servidor: Verifica cita y permisos, comprueba los requisitos de preparación/consentimiento, impide registrar dos veces la misma realización y persiste los datos; devuelve el nuevo estado.

**Criterios de aceptación**

- Solo se puede registrar una prueba que tenga cita asignada
- No se puede registrar dos veces la realización de la misma cita
- Si el tipo de prueba exige preparación previa o consentimiento y no están confirmados, no se puede marcar como realizada
- Se guardan fecha, hora y observaciones

**Decisiones**

- Se mantiene al médico como actor que registra la realización, como indica el enunciado, aunque en la práctica pueda hacerlo un técnico

</details>

<details>
<summary><b>CU21 · Registro de incidencias de la prueba</b> (RF21)</summary>

**Issue:** [#33](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/33) · **Sub-issues:** Cliente [#117](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/117) · Servidor [#118](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/118)

**Contratos e interfaces**

- Cliente: El médico registra tipo, descripción y gravedad de una incidencia desde la cita o prueba.
- Servidor: Valida datos y permisos, asocia la incidencia a la cita/prueba y guarda fecha y autor; devuelve confirmación del registro.

**Criterios de aceptación**

- Toda incidencia se guarda con tipo, descripción, gravedad, fecha y autor
- La incidencia siempre está asociada a una cita o prueba

**Decisiones**

- Las incidencias de la realización, que registra el médico, se tratan aparte de las que comunica el paciente (CU29)

</details>

<details>
<summary><b>CU22 · Estadísticas de solicitudes del médico</b> (RF22)</summary>

**Issue:** [#18](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/18) · **Sub-issues:** Cliente [#119](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/119) · Servidor [#120](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/120)

**Contratos e interfaces**

- Cliente: El médico autenticado solicita estadísticas y aplica filtros por periodo, tipo de prueba o prioridad; puede exportar o imprimir el resultado.
- Servidor: Autoriza la consulta y calcula las métricas usando exclusivamente las solicitudes del médico autenticado; devuelve datos agregados sin permitir su modificación.

**Criterios de aceptación**

- El médico autenticado solo puede visualizar las estadísticas correspondientes a las pruebas que él mismo ha solicitado.
- El sistema calcula y muestra correctamente los tiempos de espera promedio y el uso de recursos técnicos.
- El médico puede filtrar dinámicamente la información por fechas y tipo de prueba.
- Los datos se obtienen en tiempo real a partir del registro de pruebas.
- El caso de uso permite consultar y exportar datos, pero no modificarlos.

**Decisiones**

- La visualización de datos se limita estrictamente a las solicitudes del médico autenticado por motivos de privacidad.
- El detalle exacto de las gráficas a mostrar y el formato de exportación se concretarán en la fase de análisis.
- La consulta de estadísticas se desacoplará del módulo de realización de pruebas para no sobrecargar la base de datos principal.

</details>


---

## 🗂️ Personal administrativo / admisión

<details>
<summary><b>CU23 · Dar de alta y modificar datos de los pacientes</b> (RF23)</summary>

**Issue:** [#8](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/8) · **Sub-issues:** Cliente [#121](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/121) · Servidor [#122](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/122)

**Contratos e interfaces**

- Cliente: El administrativo autorizado consulta pacientes y envía un formulario para dar de alta o modificar una ficha.
- Servidor: Autentica y autoriza al administrativo, valida los campos obligatorios y reglas de identidad, crea o actualiza la ficha persistente y devuelve la ficha resultante o errores de validación.

**Criterios de aceptación**

- El usuario puede rellenar todos los campos obligatorios y dar de alta al paciente exitosamente
- El usuario puede modificar algún campo después de la creación y este cambio se ve reflejado en todo el sistema
- Solo un usuario con credencial administrativo puede acceder a esta funcionalidad

**Decisiones**

- Los campos que debe tener el formulario se especificarán en la fase de análisis

</details>

<details>
<summary><b>CU24 · Baja de un paciente</b> (RF24)</summary>

**Issue:** [#47](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/47) · **Sub-issues:** Cliente [#123](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/123) · Servidor [#125](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/125)

**Contratos e interfaces**

- Cliente: El administrativo busca un paciente, solicita su baja y confirma la acción; la interfaz deja de mostrarlo entre los pacientes activos.
- Servidor: Autoriza la operación y aplica una baja lógica, preservando la ficha e historial clínico; excluye al paciente de los listados de activos y devuelve confirmación.

**Criterios de aceptación**

- Solo un usuario con credencial administrativo puede acceder a esta funcionalidad
- Tras borrar a un paciente, este ya no vuelve a aparecer en los listados de pacientes ingresados

**Decisiones**

- Los campos que debe tener el formulario se especificarán en la fase de análisis
- El borrado de un paciente nunca se hace efectivo, simplemente su ficha de oculta para mantener un historial clinico de todos los pacientes que hayan estado alguna vez ingresados

</details>

<details>
<summary><b>CU25 · Creación y reprogramación de citas</b> (RF25)</summary>

**Issue:** [#9](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/9) · **Sub-issues:** Cliente [#126](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/126) · Servidor [#127](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/127)

**Contratos e interfaces**

- Cliente: El administrativo solicita crear o reprogramar una cita mediante el formulario correspondiente, con paciente, tipo y fecha/hora.
- Servidor: Autoriza al administrativo, valida los campos requeridos según el tipo, disponibilidad y conflictos, guarda la cita o reprogramación y devuelve el estado actualizado; conserva las citas ya realizadas según las reglas del sistema.

**Criterios de aceptación**

- En funcion del tipo de cita, los campos del formulario varian (Ej: Se asigna un doctor si es una consulta pero no si es una prueba)
- La cita una vez tiene lugar se marca como que se ha dado lugar
- Al entrar en el formulario para reprogramar una cita, el sistema solo te permite modificar los campos de hora y dia
- Solo un usuario con credencial administrativo puede acceder a esta funcionalidad

**Decisiones**

- La cita una vez pasada y cumplida no se elimina con el proposito de mantener un historial clinico del paciente

</details>

<details>
<summary><b>CU26 · Cancelación de una cita</b> (RF26)</summary>

**Issue:** [#66](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/66) · **Sub-issues:** Cliente [#128](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/128) · Servidor [#129](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/129)

**Contratos e interfaces**

- Cliente: El administrativo selecciona una cita y confirma su cancelación desde la interfaz.
- Servidor: Autoriza la operación, valida que la cita puede cancelarse, registra su estado de cancelación y actualiza las vistas y disponibilidad relacionadas; conserva trazabilidad en lugar de borrar físicamente el registro.

**Criterios de aceptación**

- Solo un usuario con credencial administrativo puede acceder a esta funcionalidad
- Al cancelar el personal una cita, al paciente ya no le aparece en sus interfaces

**Decisiones**

A diferencia de la baja de un paciente, al cancelar una cita, esta si desaparece del sistema de forma persistente

</details>

<details>
<summary><b>CU27 · Gestión de agenda diaria</b> (RF27)</summary>

**Issue:** [#17](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/17) · **Sub-issues:** Cliente [#130](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/130) · Servidor [#131](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/131)

**Contratos e interfaces**

- Cliente: El administrativo selecciona médico y día, consulta su agenda y envía la creación o modificación de un evento.
- Servidor: Autoriza la operación, valida datos y detecta solapamientos con eventos existentes del mismo médico y día; persiste cambios válidos o devuelve una advertencia sin duplicar eventos.

**Criterios de aceptación**

- El sistema permite crear y modificar eventos en las agendas de cada doctor
- El programa muestra una advertencia al intentar crear un evento que solape otro ya existente en el mismo dia con el mismo doctor
- Solo un usuario con credencial administrativo puede acceder a esta funcionalidad

**Decisiones**

- El detalle exacto de campos que debe albergar el formulario se concretará durante el análisis.

</details>

<details>
<summary><b>CU28 · Gestionar la lista de espera</b> (RF28)</summary>

**Issue:** [#67](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/67) · **Sub-issues:** Cliente [#132](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/132) · Servidor [#133](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/133)

**Contratos e interfaces**

- Cliente: El administrativo consulta y filtra la lista de espera y envía solicitudes para añadir o retirar pacientes.
- Servidor: Autoriza las operaciones, valida la relación del paciente y la solicitud, persiste las entradas de espera y devuelve la lista actualizada.

**Criterios de aceptación**

- El sistema permite añadir, consultar y eliminar pacientes de una lista de espera.
- Solo un usuario con credencial administrativo puede acceder a esta funcionalidad

**Decisiones**

- El detalle exacto de campos del formulario para añadir a lista de espera se concretará durante el análisis.

</details>

<details>
<summary><b>CU29 · Gestionar las prioridades de las citas</b> (RF29)</summary>

**Issue:** [#68](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/68) · **Sub-issues:** Cliente [#134](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/134) · Servidor [#135](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/135)

**Contratos e interfaces**

- Cliente: El administrativo consulta una entrada de lista de espera y asigna o modifica su prioridad mediante los valores definidos.
- Servidor: Autoriza la operación, valida el nivel permitido y actualiza la prioridad persistente asociada a la cita/entrada; devuelve el valor vigente.

**Criterios de aceptación**

- El sistema permite asignar y modificar un nivel de prioridad a los pacientes que se encuentran en la lista de espera.
- Solo un usuario con credencial administrativo puede acceder a esta funcionalidad

**Decisiones**

- Los niveles definitivos de prioridad se concretarán durante el análisis.

</details>

<details>
<summary><b>CU30 · Gestionar huecos en la agenda</b> (RF30)</summary>

**Issue:** [#69](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/69) · **Sub-issues:** Cliente [#136](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/136) · Servidor [#137](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/137)

**Contratos e interfaces**

- Cliente: El administrativo consulta huecos disponibles y solicita asignar manualmente un paciente de la lista de espera a un hueco seleccionado.
- Servidor: Revalida que el hueco siga libre y que la entrada de espera sea válida, registra la asignación y actualiza agenda y lista de espera de forma consistente; devuelve el resultado.

**Criterios de aceptación**

- El sistema detecta y muestra los huecos que quedan libres en las agendas (ej. por cancelaciones).
- El sistema permite asignar de forma manual un paciente de la lista de espera a un hueco liberado, eliminándolo de la lista tras la asignación.
- Solo un usuario con credencial administrativo puede acceder a esta funcionalidad

**Decisiones**

- La sugerencia de pacientes idóneos para un hueco liberado será manual o asistida, nunca de asignación 100% automática, para que el administrativo mantenga el control.

</details>

<details>
<summary><b>CU31 · Informes operativos de ocupación y esperas</b> (RF31)</summary>

**Issue:** [#19](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/19) · **Sub-issues:** Cliente [#138](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/138) · Servidor [#139](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/139)

**Contratos e interfaces**

- Cliente: El personal administrativo consulta y filtra informes por periodo, médico o tipo de prueba y solicita su exportación.
- Servidor: Agrega ocupación, esperas y cancelaciones, autoriza por rol y devuelve datos operativos sin exponer detalles clínicos de los pacientes.

**Criterios de aceptación**

- El personal administrativo puede visualizar la carga de trabajo de todos los médicos para gestionar mejor los huecos.
- El sistema muestra con precisión el número de citas atendidas frente a las canceladas.
- Los reportes se pueden filtrar por rangos de fechas específicos y exportar.
- El usuario administrativo no tiene acceso al detalle clínico de las pruebas en esta vista, solo a los datos operativos.

**Decisiones**

- Los informes operativos se generan agrupando los datos del módulo de agendas y citas.
- Se restringe el acceso a datos clínicos en este caso de uso para cumplir con la privacidad del paciente.

</details>


---

## ⚙️ Administradores del sistema

<details>
<summary><b>CU32 · Configurar parámetros del sistema</b> (RF32)</summary>

**Issue:** [#28](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/28) · **Sub-issues:** Cliente [#140](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/140) · Servidor [#141](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/141)

**Contratos e interfaces**

- Cliente: El administrador consulta y modifica tipos de prueba, protocolos, horarios, políticas de citación y prioridades en el panel de configuración.
- Servidor: Comprueba el rol de administrador, valida consistencia de parámetros, persiste los cambios y los aplica a los flujos pertinentes; devuelve confirmación o errores de validación.

**Criterios de aceptación**

- Un administrador puede configurar los parámetros del sistema (tipos de prueba, protocolos, horarios, etc.).
- El sistema valida que los datos introducidos sean correctos antes de guardar la configuración.
- Los cambios realizados quedan guardados de forma persistente y se aplican de inmediato al flujo de citas del resto del sistema.
- Un usuario sin permisos de administrador del sistema no puede acceder a este panel de configuración.

**Decisiones**

- Los parámetros generales se gestionan de forma centralizada para asegurar que las políticas y prioridades se apliquen uniformemente a todos los módulos.
- El modelo exacto de datos para las políticas de citación y protocolos queda pendiente de revisión de la arquitectura del equipo.

</details>

<details>
<summary><b>CU33 · Gestionar roles y permisos</b> (RF33)</summary>

**Issue:** [#29](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/29) · **Sub-issues:** Cliente [#142](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/142) · Servidor [#143](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/143)

**Contratos e interfaces**

- Cliente: El administrador busca usuarios, consulta roles y permisos y solicita asignar, modificar o revocar asignaciones.
- Servidor: Autoriza solo a administradores, valida la matriz permitida y evita dejar al sistema sin un administrador activo; aplica cambios RBAC y devuelve su resultado. La autorización se verifica en cada operación protegida, no solo en la interfaz.

**Criterios de aceptación**

- Un administrador del sistema puede gestionar los roles y permisos de la plataforma de forma integral.
- El sistema permite clasificar y asignar a los usuarios en los tipos definidos: Pacientes, Médicos, Personal Administrativo/Admisión y Administradores.
- El sistema valida que las modificaciones de seguridad no dejen a la plataforma sin, al menos, un administrador activo.
- Un usuario que no tenga el rol de administrador no puede acceder a esta interfaz ni modificar los permisos de ningún usuario.

**Decisiones**

- Se implementará un control de acceso basado en roles (RBAC - Role-Based Access Control) que se consultará en cada petición al servidor para garantizar la seguridad.
- La matriz exacta de qué permisos concretos tiene cada rol (más allá de lo básico) queda pendiente de ser definida en la fase de análisis.

</details>

<details>
<summary><b>CU34 · Auditoría de actividades del sistema</b> (RF34)</summary>

**Issue:** [#21](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/21) · **Sub-issues:** Cliente [#144](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/144) · Servidor [#145](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/145)

**Contratos e interfaces**

- Cliente: El administrador consulta registros de actividad y filtra por usuario, fecha o tipo de evento en modo de solo lectura.
- Servidor: Registra eventos administrativos y de sesión con los datos de auditoría definidos, aplica controles de acceso y devuelve los registros sin permitir alterarlos desde el cliente.

**Criterios de aceptación**

- El sistema registra automáticamente acciones administrativas y de sesión de todos los usuarios.
- El administrador puede monitorizar el uso general de la plataforma para detectar anomalías o errores.
- Los registros de auditoría son inmutables (solo lectura).

**Decisiones**

- Se separa la auditoría de sistema de la auditoría clínica para no saturar las búsquedas y mejorar el rendimiento.
- Los eventos de sesión y configuración se guardarán con un nivel de retención estándar de seguridad.

</details>

<details>
<summary><b>CU35 · Auditoría de accesos a datos clínicos</b> (RF35)</summary>

**Issue:** [#46](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/46) · **Sub-issues:** Cliente [#146](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/146) · Servidor [#147](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/147)

**Contratos e interfaces**

- Cliente: El administrador autorizado consulta trazas clínicas por paciente o historia clínica para revisar accesos y modificaciones.
- Servidor: Registra de forma obligatoria y protegida las operaciones de consulta, descarga, creación y modificación de datos clínicos; conserva trazas inmutables, autoriza la consulta y devuelve resultados auditables.

**Criterios de aceptación**

- El sistema traza de forma obligatoria cualquier visualización, descarga, creación o modificación de un informe, prueba diagnóstica o cita de un paciente.
- El administrador puede auditar el historial de accesos a la historia de un paciente concreto para resolver reclamaciones de privacidad.
- Trazabilidad estricta: nadie puede borrar los accesos a los datos médicos.

**Decisiones**

- Este caso de uso responde directamente a los requisitos legales de la Ley de Protección de Datos de Salud (LOPD/RGPD).
- Se implementará un sistema de almacenamiento de logs de alta seguridad para estas trazas clínicas.

</details>

<details>
<summary><b>CU36 · Gestionar la integración con sistemas hospitalarios</b> (RF36)</summary>

**Issue:** [#30](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/30) · **Sub-issues:** Cliente [#148](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/148) · Servidor [#149](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/149)

**Contratos e interfaces**

- Cliente: El administrador configura conexiones y consulta su estado o alertas de fallo.
- Servidor: Gestiona adaptadores y contratos para SSO, HCE, Admisión y RIS/PACS, valida la configuración, intercambia información con los sistemas externos según permisos y estándares acordados y registra fallos; las integraciones pueden simularse mediante interfaces.
- Actores de sistema externos: SSO, HCE, Admisión y RIS/PACS interactúan con el servidor, no directamente con la base de datos ni con la interfaz cliente.

**Criterios de aceptación**

- Un administrador puede configurar la conexión de la aplicación con los sistemas centrales del hospital (inicio de sesión único SSO, Historia Clínica Electrónica HCE, admisión y RIS/PACS).
- El sistema debe ser capaz de intercambiar información médica utilizando los estándares de salud habituales (DICOM, HL7 y FHIR)].
- Si el sistema pierde la conexión con los servicios del hospital, debe registrar el fallo y mostrar un aviso.
- Un usuario sin permisos de administrador no puede modificar estas conexiones.

**Decisiones**

- Para que el programa se entienda sin problemas con el resto del hospital, es obligatorio usar estándares médicos estándar (DICOM, HL7, FHIR).
- Los detalles técnicos exactos de cómo se realizará cada conexión se decidirán más adelante durante el diseño técnico de la arquitectura.

</details>

<details>
<summary><b>CU37 · Estadísticas globales del servicio</b> (RF37)</summary>

**Issue:** [#20](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/20) · **Sub-issues:** Cliente [#150](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/150) · Servidor [#151](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/151)

**Contratos e interfaces**

- Cliente: El administrador solicita estadísticas globales y visualiza indicadores agregados del servicio.
- Servidor: Autoriza por rol, agrega datos operativos de todos los ámbitos permitidos y devuelve métricas para su representación; los cálculos pesados pueden ejecutarse de forma asíncrona.

**Criterios de aceptación**

- Solo los usuarios con rol de Administrador pueden acceder a estas métricas.
- El sistema agrega y procesa los datos de todos los médicos, pacientes y administrativos del hospital para ofrecer una visión panorámica.
- Las estadísticas se muestran de forma visual (gráficos de barras, líneas de tendencia, etc.).

**Decisiones**

- Para no penalizar el rendimiento del sistema en tiempo real, las estadísticas globales más pesadas (como el rendimiento anual) podrían calcularse mediante procesos asíncronos o en horas de baja carga.
- La vista proporciona una visión técnica e integral, sin entrar en la gestión diaria clínica.

</details>

<details>
<summary><b>CU38 · Reportes de uso del sistema</b> (RF38)</summary>

**Issue:** [#56](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/56) · **Sub-issues:** Cliente [#152](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/152) · Servidor [#153](https://github.com/Diegoby35/ISO26-ISO2-C105/issues/153)

**Contratos e interfaces**

- Cliente: El administrador selecciona periodo y tipo de usuario, solicita un reporte histórico y descarga el archivo en formato disponible.
- Servidor: Autoriza la solicitud, consulta métricas históricas, genera el reporte en formato estándar permitido y devuelve el archivo; mantiene este flujo separado de las estadísticas operativas en tiempo real.

**Criterios de aceptación**

- El administrador puede generar un reporte detallado del uso de la plataforma para un periodo de tiempo concreto (ej. último mes, último trimestre).
- El sistema permite descargar estos reportes en formatos estándar (PDF/CSV) para su análisis externo o presentación a gerencia.
- El módulo de reportes está separado de las estadísticas en tiempo real para consultas históricas.

**Decisiones**

- Se separa la generación de reportes de uso de las gráficas de estadísticas globales (CU19) para mantener interfaces más limpias y no saturar el panel principal.

</details>

---

## 🔗 Correspondencia requisito → caso de uso → iteración

Aplicamos la simplificación del enunciado **1 RF = 1 CU = 1 iteración** (D-01): el CU tiene el mismo número que su requisito. La prioridad se acordó en el [Acta 02](Acta-de-reuniones) y la iteración y el responsable salen de la [Planificación](Planificación). El estado real de cada iteración está en [Iteraciones (PUD)](Iteraciones-(PUD)) y cada CU tiene su issue (con sub-issues de Cliente y Servidor) en el [tablero](https://github.com/users/Diegoby35/projects/1).

| RF | CU | Prioridad | Iteración | Responsable |
|---|---|---|---|---|
| RF01 | CU01 | P1 | It. 14 | Diego |
| RF02 | CU02 | P1 | It. 15 | Diego |
| RF03 | CU03 | P1 | It. 16 | Diego |
| RF04 | CU04 | P1 | It. 17 | Pablo S. |
| RF05 | CU05 | P1 | It. 18 | Diego |
| RF06 | CU06 | P1 | It. 19 | Diego |
| RF07 | CU07 | P1 | It. 20 | Pablo S. |
| RF08 | CU08 | P2 | It. 34 | Diego |
| RF09 | CU09 | P2 | It. 35 | Diego |
| RF10 | CU10 | P1 | It. 21 | Diego |
| RF11 | CU11 | P0 | It. 7 | Óscar |
| RF12 | CU12 | P1 | It. 22 | Óscar |
| RF13 | CU13 | P1 | It. 23 | Óscar |
| RF14 | CU14 | P0 | It. 8 | Óscar |
| RF15 | CU15 | P0 | It. 9 | Ángel |
| RF16 | CU16 | P0 | It. 10 | Pablo S. |
| RF17 | CU17 | P0 | It. 11 | Carla |
| RF18 | CU18 | P0 | It. 13 | Carla |
| RF19 | CU19 | P1 | It. 24 | Carla |
| RF20 | CU20 | P0 | It. 12 | Carla |
| RF21 | CU21 | P1 | It. 25 | Carla |
| RF22 | CU22 | P2 | It. 36 | Pablo S. |
| RF23 | CU23 | P0 | It. 4 | Diego |
| RF24 | CU24 | P1 | It. 26 | Pablo M. |
| RF25 | CU25 | P0 | It. 5 | Pablo M. |
| RF26 | CU26 | P1 | It. 27 | Pablo S. |
| RF27 | CU27 | P0 | It. 6 | Pablo M. |
| RF28 | CU28 | P1 | It. 28 | Pablo M. |
| RF29 | CU29 | P1 | It. 29 | Pablo M. |
| RF30 | CU30 | P1 | It. 30 | Pablo M. |
| RF31 | CU31 | P1 | It. 31 | Pablo S. |
| RF32 | CU32 | P0 | It. 2 | Diego |
| RF33 | CU33 | P0 | It. 1 | Ángel |
| RF34 | CU34 | P1 | It. 32 | Ángel |
| RF35 | CU35 | P0 | It. 3 | Pablo S. |
| RF36 | CU36 | P1 | It. 33 | Ángel |
| RF37 | CU37 | P2 | It. 37 | *(ver plan)* |
| RF38 | CU38 | P2 | It. 38 | *(ver plan)* |
