# 🧩 Diagramas de casos de uso: Cliente y Servidor

Siguiendo el [Acta 03](Acta-de-reuniones) (arquitectura Cliente-Servidor), el diagrama general se descompone en dos diagramas grandes: **Aplicación Cliente** y **Servidor Central**. Dentro de cada uno hay un diagrama por cada caso de uso (CU01–CU38). Las funciones de cada CU salen de los contratos *Cliente* y *Servidor* de [Requisitos y Casos de uso](Requisitos-y-Casos-de-uso).

## 📋 Índice

- [Diagrama de la Aplicación Cliente](#-diagrama-de-la-aplicación-cliente)
- [Diagrama del Servidor Central](#-diagrama-del-servidor-central)
- [Diagramas por caso de uso](#-diagramas-por-caso-de-uso)

---

## 🖥️ Diagrama de la Aplicación Cliente

<a href="diagramas/diagrama_cliente.png"><img src="diagramas/diagrama_cliente.png" alt="Diagrama Aplicación Cliente" width="100%"/></a>

*(Pulsa la imagen para verla a tamaño completo.)*

---

## 🗄️ Diagrama del Servidor Central

<a href="diagramas/diagrama_servidor.png"><img src="diagramas/diagrama_servidor.png" alt="Diagrama Servidor Central" width="100%"/></a>

*(Pulsa la imagen para verla a tamaño completo.)*

---

## 🔎 Diagramas por caso de uso

### Pacientes

#### CU01 · Consulta de citas programadas

| Cliente | Servidor |
|:-:|:-:|
| ![CU01 cliente](diagramas/cliente_CU01.png) | ![CU01 servidor](diagramas/servidor_CU01.png) |

#### CU02 · Confirmación de citas programadas

| Cliente | Servidor |
|:-:|:-:|
| ![CU02 cliente](diagramas/cliente_CU02.png) | ![CU02 servidor](diagramas/servidor_CU02.png) |

#### CU03 · Solicitud de cambio de citas programadas

| Cliente | Servidor |
|:-:|:-:|
| ![CU03 cliente](diagramas/cliente_CU03.png) | ![CU03 servidor](diagramas/servidor_CU03.png) |

#### CU04 · Solicitud de cancelación de citas programadas

| Cliente | Servidor |
|:-:|:-:|
| ![CU04 cliente](diagramas/cliente_CU04.png) | ![CU04 servidor](diagramas/servidor_CU04.png) |

#### CU05 · Recepción de notificaciones y recordatorios de citas

| Cliente | Servidor |
|:-:|:-:|
| ![CU05 cliente](diagramas/cliente_CU05.png) | ![CU05 servidor](diagramas/servidor_CU05.png) |

#### CU06 · Notificación de disponibilidad de informes

| Cliente | Servidor |
|:-:|:-:|
| ![CU06 cliente](diagramas/cliente_CU06.png) | ![CU06 servidor](diagramas/servidor_CU06.png) |

#### CU07 · Consulta del historial de pruebas realizadas

| Cliente | Servidor |
|:-:|:-:|
| ![CU07 cliente](diagramas/cliente_CU07.png) | ![CU07 servidor](diagramas/servidor_CU07.png) |

#### CU08 · Comunicar incidencias

| Cliente | Servidor |
|:-:|:-:|
| ![CU08 cliente](diagramas/cliente_CU08.png) | ![CU08 servidor](diagramas/servidor_CU08.png) |

#### CU09 · Responder encuesta de satisfacción

| Cliente | Servidor |
|:-:|:-:|
| ![CU09 cliente](diagramas/cliente_CU09.png) | ![CU09 servidor](diagramas/servidor_CU09.png) |

#### CU10 · Acceso a información sobre pruebas de seguimiento y revisiones periódicas

| Cliente | Servidor |
|:-:|:-:|
| ![CU10 cliente](diagramas/cliente_CU10.png) | ![CU10 servidor](diagramas/servidor_CU10.png) |

### Médicos

#### CU11 · Solicitud de pruebas diagnósticas

| Cliente | Servidor |
|:-:|:-:|
| ![CU11 cliente](diagramas/cliente_CU11.png) | ![CU11 servidor](diagramas/servidor_CU11.png) |

#### CU12 · Prescripción de pruebas de seguimiento

| Cliente | Servidor |
|:-:|:-:|
| ![CU12 cliente](diagramas/cliente_CU12.png) | ![CU12 servidor](diagramas/servidor_CU12.png) |

#### CU13 · Generación automática de citas de seguimiento

| Cliente | Servidor |
|:-:|:-:|
| ![CU13 cliente](diagramas/cliente_CU13.png) | ![CU13 servidor](diagramas/servidor_CU13.png) |

#### CU14 · Gestión de solicitudes de pruebas

| Cliente | Servidor |
|:-:|:-:|
| ![CU14 cliente](diagramas/cliente_CU14.png) | ![CU14 servidor](diagramas/servidor_CU14.png) |

#### CU15 · Consulta del estado de solicitudes de pruebas

| Cliente | Servidor |
|:-:|:-:|
| ![CU15 cliente](diagramas/cliente_CU15.png) | ![CU15 servidor](diagramas/servidor_CU15.png) |

#### CU16 · Gestión de agendas de realización disponibles

| Cliente | Servidor |
|:-:|:-:|
| ![CU16 cliente](diagramas/cliente_CU16.png) | ![CU16 servidor](diagramas/servidor_CU16.png) |

#### CU17 · Consulta de agendas de realización disponibles

| Cliente | Servidor |
|:-:|:-:|
| ![CU17 cliente](diagramas/cliente_CU17.png) | ![CU17 servidor](diagramas/servidor_CU17.png) |

#### CU18 · Creación de informes

| Cliente | Servidor |
|:-:|:-:|
| ![CU18 cliente](diagramas/cliente_CU18.png) | ![CU18 servidor](diagramas/servidor_CU18.png) |

#### CU19 · Consulta de informes e imágenes

| Cliente | Servidor |
|:-:|:-:|
| ![CU19 cliente](diagramas/cliente_CU19.png) | ![CU19 servidor](diagramas/servidor_CU19.png) |

#### CU20 · Registro de realización de la prueba

| Cliente | Servidor |
|:-:|:-:|
| ![CU20 cliente](diagramas/cliente_CU20.png) | ![CU20 servidor](diagramas/servidor_CU20.png) |

#### CU21 · Registro de incidencias de la prueba

| Cliente | Servidor |
|:-:|:-:|
| ![CU21 cliente](diagramas/cliente_CU21.png) | ![CU21 servidor](diagramas/servidor_CU21.png) |

#### CU22 · Estadísticas de solicitudes del médico

| Cliente | Servidor |
|:-:|:-:|
| ![CU22 cliente](diagramas/cliente_CU22.png) | ![CU22 servidor](diagramas/servidor_CU22.png) |

### Personal administrativo / admisión

#### CU23 · Dar de alta y modificar datos de los pacientes

| Cliente | Servidor |
|:-:|:-:|
| ![CU23 cliente](diagramas/cliente_CU23.png) | ![CU23 servidor](diagramas/servidor_CU23.png) |

#### CU24 · Baja de un paciente

| Cliente | Servidor |
|:-:|:-:|
| ![CU24 cliente](diagramas/cliente_CU24.png) | ![CU24 servidor](diagramas/servidor_CU24.png) |

#### CU25 · Creación y reprogramación de citas

| Cliente | Servidor |
|:-:|:-:|
| ![CU25 cliente](diagramas/cliente_CU25.png) | ![CU25 servidor](diagramas/servidor_CU25.png) |

#### CU26 · Cancelación de una cita

| Cliente | Servidor |
|:-:|:-:|
| ![CU26 cliente](diagramas/cliente_CU26.png) | ![CU26 servidor](diagramas/servidor_CU26.png) |

#### CU27 · Gestión de agenda diaria

| Cliente | Servidor |
|:-:|:-:|
| ![CU27 cliente](diagramas/cliente_CU27.png) | ![CU27 servidor](diagramas/servidor_CU27.png) |

#### CU28 · Gestionar la lista de espera

| Cliente | Servidor |
|:-:|:-:|
| ![CU28 cliente](diagramas/cliente_CU28.png) | ![CU28 servidor](diagramas/servidor_CU28.png) |

#### CU29 · Gestionar las prioridades de las citas

| Cliente | Servidor |
|:-:|:-:|
| ![CU29 cliente](diagramas/cliente_CU29.png) | ![CU29 servidor](diagramas/servidor_CU29.png) |

#### CU30 · Gestionar huecos en la agenda

| Cliente | Servidor |
|:-:|:-:|
| ![CU30 cliente](diagramas/cliente_CU30.png) | ![CU30 servidor](diagramas/servidor_CU30.png) |

#### CU31 · Informes operativos de ocupación y esperas

| Cliente | Servidor |
|:-:|:-:|
| ![CU31 cliente](diagramas/cliente_CU31.png) | ![CU31 servidor](diagramas/servidor_CU31.png) |

### Administradores del sistema

#### CU32 · Configurar parámetros del sistema

| Cliente | Servidor |
|:-:|:-:|
| ![CU32 cliente](diagramas/cliente_CU32.png) | ![CU32 servidor](diagramas/servidor_CU32.png) |

#### CU33 · Gestionar roles y permisos

| Cliente | Servidor |
|:-:|:-:|
| ![CU33 cliente](diagramas/cliente_CU33.png) | ![CU33 servidor](diagramas/servidor_CU33.png) |

#### CU34 · Auditoría de actividades del sistema

| Cliente | Servidor |
|:-:|:-:|
| ![CU34 cliente](diagramas/cliente_CU34.png) | ![CU34 servidor](diagramas/servidor_CU34.png) |

#### CU35 · Auditoría de accesos a datos clínicos

| Cliente | Servidor |
|:-:|:-:|
| ![CU35 cliente](diagramas/cliente_CU35.png) | ![CU35 servidor](diagramas/servidor_CU35.png) |

#### CU36 · Gestionar la integración con sistemas hospitalarios

| Cliente | Servidor |
|:-:|:-:|
| ![CU36 cliente](diagramas/cliente_CU36.png) | ![CU36 servidor](diagramas/servidor_CU36.png) |

#### CU37 · Estadísticas globales del servicio

| Cliente | Servidor |
|:-:|:-:|
| ![CU37 cliente](diagramas/cliente_CU37.png) | ![CU37 servidor](diagramas/servidor_CU37.png) |

#### CU38 · Reportes de uso del sistema

| Cliente | Servidor |
|:-:|:-:|
| ![CU38 cliente](diagramas/cliente_CU38.png) | ![CU38 servidor](diagramas/servidor_CU38.png) |

