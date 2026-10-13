# REQUISITOS FUNCIONALES PT2

RF-01: El medico debe poder solicitar pruebas de diagnosis seleccionando un tipo de catálogo, con indicación clínica, justificación y nivel de prioridad(urgente, preferente, ordinario)

RF-02: El medico debe poder prescribir pruebas de seguimiento indicando su periodicidadpo

RF-03: El sistema debe generar automáticamente nuevas solicitudes de cita pendientes de asignación según la periodicidad indicada a partir de las prescripciones de seguimiento,

RF-04: El medico debe poder modificar/eliminar estados de solicitudes y agendas de realización disponible mientras no hayan sido realizadas

RF-05:  El medico debe poder consultar estados de solicitudes y agendas de realización disponible mientras no hayan sido realizadas

RF-06: El sistema debe mantener un catalogo de tipos de prueba con modalidad, equipo/sala, duración estimada, preparación previa, contraste y consentimiento, requisitos de seguridad, prioridad y posibilidad de seguimiento periodico

---

RF-01: El paciente debe poder consultar sus citas programadas, con tipo de prueba, fecha, hora, lugar, estado e instrucciones de preparación.

RF-02: El paciente debe poder confirmar su asistencia a una cita pendiente.

RF-03: El paciente debe poder solicitar el cambio de una cita indicando el motivo y sus franjas preferidas. El cambio lo resuelve el personal de Admisión.

RF-04: El paciente debe poder cancelar una cita indicando el motivo, de forma que el hueco quede libre en la agenda.

RF-05: El sistema debe enviar automáticamente recordatorios de las citas al paciente con la antelación configurada.

RF-06: El sistema debe notificar al paciente las instrucciones de preparación previa de la prueba (ayuno, contraste, consentimiento).

RF-07: El sistema debe notificar al paciente cuando el informe de una prueba realizada esté disponible.

RF-08: El paciente debe poder consultar el historial de sus pruebas realizadas y acceder a sus informes.

RF-09: El paciente debe poder consultar sus pruebas de seguimiento y revisiones periódicas, con su periodicidad y la próxima revisión prevista.

---

RF-13: El personal de administración debe poder dar de alta a un paciente, darlo de baja y modificar sus datos en el sistema.

RF-14: El personal de administración debe poder programar una cita a petición de un médico completando un formulario, además podrá reagendarla modificando ese mismo formulario o eliminarla

RF-15: El personal de administración debe poder gestionar las agendas diarias de los médicos a través del sistema

RF-16:  El personal de administración debe poder gestionar la lista de espera de pacientes además de asignar prioridades a una de las citas y el sistema debe permitir visualizar u organizar los huecos libres en la agenda.

---

RF-07: El médico debe poder registrar la realización de una prueba que tenga cita asignada, indicando fecha, hora y observaciones, siempre que se hayan confirmado la preparación previa y el consentimiento cuando el tipo de prueba lo requiera.

RF-08: El médico debe poder registrar las incidencias ocurridas durante la realización de una prueba, indicando tipo, descripción y gravedad.

RF-09: El médico debe poder marcar una prueba como no realizada indicando el motivo, de forma que se notifique al personal de Admisión la necesidad de reprogramarla.

RF-10: El médico debe poder crear el informe de una prueba realizada de sus pacientes, indicando hallazgos, conclusión y recomendaciones, y guardarlo como borrador o firmarlo.

RF-11: El médico debe poder consultar los informes de sus pacientes, filtrando por paciente, fecha o tipo de prueba, y acceder a las imágenes asociadas.

RF-12: El sistema debe impedir la modificación de un informe firmado, permitiendo únicamente crear una nueva versión y conservando la anterior.

RF-13: El sistema debe notificar al paciente cuando se firme un informe, y registrar en auditoría la creación y la consulta de informes e imágenes.

RF-14: El sistema debe disponer de un visor de imágenes compatible con DICOM que permita al médico desplazarse entre cortes, ampliar, ajustar brillo y contraste, y medir.

RF-15: El sistema debe mostrar los metadatos básicos del estudio (paciente, modalidad y fecha) y obtener los estudios desde el RIS/PACS a través de una interfaz.

RF-10: El paciente debe poder comunicar una incidencia asociada a una cita o prueba, indicando el tipo (trato, espera, instalaciones, error de citación u otro) y una descripción.

RF-11: El sistema debe notificar al personal de Admisión las incidencias comunicadas por los pacientes y mantener su estado (abierta o cerrada).

RF-12: El paciente debe poder responder una encuesta de satisfacción de una prueba realizada, puntuándola y añadiendo un comentario opcional, con una única respuesta por prueba.

RF-16 El administrador debe poder configurar los parámetros como son los horarios, los protocolos, las políticas de citación y prioridades.

RF-17 El administrador debe de poder gestionar los roles y los permisos

RF-18 El administrador gestionara la integración de otros sistemas operativos del hospital.

RF-19 El administrador debe encargarse de la autenticación y el control de acceso
