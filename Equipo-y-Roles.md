# 👥 Equipo y Roles

Esta página recoge quién forma parte del equipo, qué rol desempeña cada persona y cómo nos organizamos para trabajar en el proyecto.

---

## 🧑‍💻 Miembros del equipo

| | Miembro | Rol | GitHub | Correo |
|:-:|---|:-:|---|---|
| <img src="https://github.com/Diegoby35.png" width="45"> | **Diego Pérez Camacho** | 🧭 Coordinador | [@Diegoby35](https://github.com/Diegoby35) | Diego.Perez22@alu.uclm.es |
| <img src="https://github.com/pablosky40.png" width="45"> | **Pablo Santillana Fernández** | 📝 Secretario | [@pablosky40](https://github.com/pablosky40) | Pablo.Santillana@alu.uclm.es |
| <img src="https://github.com/oscarpl06.png" width="45"> | **Óscar Puebla López** | 🌿 Experto en Git | [@oscarpl06](https://github.com/oscarpl06) | Oscar.Puebla1@alu.uclm.es |
| <img src="https://github.com/carlarr19.png" width="45"> | **Carla Rodríguez Romero** | 📦 Experta en Maven | [@carlarr19](https://github.com/carlarr19) | Carla.Rodriguez8@alu.uclm.es |
| <img src="https://github.com/pabloMenchen06.png" width="45"> | **Pablo Menchén Sánchez** | 💻 Experto en Programación | [@pabloMenchen06](https://github.com/pabloMenchen06) | Pablo.Menchen1@alu.uclm.es |
| <img src="https://github.com/Angel35-2006.png" width="45"> | **Ángel Sánchez-Mateos Camacho** | 🤖 Experto en Inteligencia Artificial | [@Angel35-2006](https://github.com/Angel35-2006) | Angel.Sanchez31@alu.uclm.es |

---|:-:|---|
| <img src="https://github.com/Diegoby35.png" width="45"> | **Diego Pérez Camacho** | 🧭 Coordinador | [[@Diegoby35](https://github.com/Diegoby35)](https://github.com/Diegoby35) |
| <img src="https://github.com/oscarpl06.png" width="45"> | **Óscar Puebla López** | 📝 Secretario | [[@oscarpl06](https://github.com/oscarpl06)](https://github.com/oscarpl06) |
| <img src="https://github.com/pablosky40.png" width="45"> | **Pablo Santillana Fernández** | 🤝 Colaborador | [[@pablosky40](https://github.com/pablosky40)](https://github.com/pablosky40) |
| <img src="https://github.com/pabloMenchen06.png" width="45"> | **Pablo Menchén Sánchez** | 🤝 Colaborador | [[@pabloMenchen06](https://github.com/pabloMenchen06)](https://github.com/pabloMenchen06) |
| <img src="https://github.com/Angel35-2006.png" width="45"> | **Ángel Sánchez-Mateos Camacho** | 🤝 Colaborador | [[@Angel35-2006](https://github.com/Angel35-2006)](https://github.com/Angel35-2006) |
| <img src="https://github.com/carlarr19.png" width="45"> | **Carla Rodríguez Romero** | 🤝 Colaboradora | [[@carlarr19](https://github.com/carlarr19)](https://github.com/carlarr19) |

---

## 📋 Descripción de los roles

### 🧭 Coordinador
Responsable de la organización general del proyecto.
- Planifica las tareas y reparte el trabajo entre los miembros.
- Supervisa el progreso y el cumplimiento de los plazos.
- Revisa y aprueba los *Pull Requests* antes de integrarlos en la rama principal.
- Hace de punto de contacto con el profesor/cliente.
- Toma la decisión final cuando no hay consenso.

### 📝 Secretario
Responsable de la documentación y la comunicación interna.
- Redacta las actas de las reuniones (asistentes, temas tratados y acuerdos).
- Mantiene actualizada la Wiki del repositorio.
- Registra las decisiones importantes y los cambios de planificación.
- Convoca las reuniones y recuerda las fechas de entrega.

### 🌿 Experto en Git
Responsable del control de versiones.
- Diseña el flujo de ramas (Git Flow) y el criterio de versiones.
- Prepara las ramas `release/x.y.z`, las etiquetas y la vuelta de cada release a `develop`.
- Ayuda al resto del equipo con las dudas de Git.

### 📦 Experto en Maven
Responsable de la construcción del proyecto.
- Mantiene el pom padre y los módulos `servidor` y `cliente`.
- Configura la cobertura mínima con JaCoCo y la integración continua.

### 💻 Experto en Programación
Responsable de la calidad del código.
- Cuida la estructura del código y las convenciones de programación.
- Ayuda a resolver los problemas de implementación del equipo.

### 🤖 Experto en Inteligencia Artificial
Responsable del uso de la IA en el proyecto.
- Mantiene las guías y el contexto que sigue el agente de IA.
- Ayuda a revisar y corregir el código y la documentación que genera.

### 🤝 Todos los miembros (colaboradores)
Además de su rol, cada miembro desarrolla los CU que se le asignan.
- Implementa las funcionalidades asignadas en su *issue* correspondiente.
- Sigue las convenciones de código y de commits acordadas.
- Documenta su trabajo y abre *Pull Requests* para su revisión.
- Revisa el código de sus compañeros cuando se le solicita.
- Participa activamente en las reuniones del equipo.

---

## 🔄 Forma de trabajo

1. **Asignación:** cada tarea se crea como un *issue* y se asigna a un miembro.
2. **Desarrollo:** se trabaja en una rama propia (`feature/nombre-tarea`), nunca directamente sobre `main`.
3. **Revisión:** al terminar, se abre un *Pull Request* que debe revisar al menos otro miembro.
4. **Integración:** una vez aprobado por otra persona, el PR se fusiona en `develop` ("Create a merge commit", sin borrar la rama). A `main` solo llegan las ramas `release/x.y.z` y `hotfix/x.y.z`, nunca `develop` ni una `feature/*` (D-30).

### ✍️ Convención de commits
| Prefijo | Uso |
|---|---|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de errores |
| `docs:` | Cambios en la documentación |
| `style:` | Formato, sin cambios de lógica |
| `refactor:` | Reestructuración del código |

### 📧 Cuentas de los commits
Los commits se hacen con la cuenta de la universidad (`@alu.uclm.es`, D-30). Algunos commits antiguos se hicieron con otra cuenta; el historial no se reescribe y la correspondencia queda aquí, en la [D-33](https://github.com/Diegoby35/ISO26-ISO2-C105/blob/develop/DECISIONS.md) y en el fichero `.mailmap` del repositorio.

| Correo usado en el commit | Nombre de autor | Corresponde a | Hasta |
|---|---|---|---|
| `dieguitopeca@gmail.com` | `Diegoby35`, `Diegoby_35` | **Diego Pérez Camacho**, `Diego.Perez22@alu.uclm.es` (GitHub @Diegoby35) | 30/11/2026 (después: cuenta de la universidad) |
| `207023007+carlarr19@users.noreply.github.com` | Carla Rodríguez Romero | **Carla Rodríguez Romero**, `carla.rodriguez8@alu.uclm.es` (GitHub @carlarr19) | 27/11/2026 |
| `pmenchen521@gmail.com` | `pabMs-005` | **Pablo Menchén Sánchez**, `Pablo.Menchen1@alu.uclm.es` (segunda cuenta de GitHub @pabMs-005; su cuenta buena es @pabloMenchen06) | 17/11/2026 |

---

## 💬 Comunicación

- **Canal principal:** grupo del equipo para el día a día.
- **GitHub Issues:** para tareas, errores y propuestas.
- **Reuniones:** semanales, con acta redactada por el Secretario y publicada en la Wiki.

> 💡 Si tienes cualquier duda sobre tu tarea, coméntala en el *issue* correspondiente o consúltala con el Coordinador.