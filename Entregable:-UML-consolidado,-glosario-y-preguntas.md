# Ciclo 1 – UML Consolidado, Glosario y Preguntas

## 1. Información del equipo

### Nombre del equipo

**Los Pichacorta**

### Integrantes

- **Cristian David Huertas Ríos** – 20242020187
- **David Santiago Cruz** – 20242020152
- **Eddie Santiago Rondon Capera** – 20251020108
- **Samuel Leonardo Acosta Cruz** – 20242020156
- **[NOMBRE DEL INTEGRANTE 5]** – [CÓDIGO]

### Líder del equipo

**Cristian David Huertas Ríos** – 20242020187

---

# 2. UML consolidado

Con base en los modelos conceptuales individuales y en las discusiones realizadas por el equipo, se analizaron las diferencias entre las propuestas y se determinaron las clases, atributos y asociaciones más adecuadas para representar el sistema de adopción de mascotas.

El siguiente modelo corresponde al **UML consolidado** del equipo.

### Modelo UML consolidado

[PEGAR AQUÍ LA CAPTURA DEL MODELO UML CONSOLIDADO]


---

# 3. Glosario del modelo

El glosario describe el propósito de las clases y asociaciones que forman parte del modelo UML consolidado.

## 3.1 Glosario de clases

### Paquete `Nucleo`

| Clase | Propósito |
|---|---|
| **Refugio** | Representa al albergue. Se registra con nombre, ciudad, dirección, teléfono, email, descripción y fecha de registro. Es responsable de registrar mascotas y generar reportes de gestión. |
| **Mascota** | Representa al animal disponible para adopción. Contiene información como especie, raza, edad, sexo, tamaño, temperamento, necesidades específicas, requisito de espacio, compatibilidad con niños y otras mascotas, nivel de actividad y estado. |
| **Fotografia** | Representa una fotografía asociada al perfil de una mascota. Contiene información como URL, descripción y si corresponde a la fotografía principal. |
| **EventoVida** | Representa un acontecimiento relevante en la historia de una mascota, como su llegada al refugio, rescate o nacimiento. |

### Paquete `PersonalVeterinario`

| Clase | Propósito |
|---|---|
| **Veterinario** | Representa a un miembro del equipo clínico del refugio. Contiene información de contacto, especialidad y disponibilidad. |
| **Seguimiento** | Representa el proceso de control posterior a una adopción, incluyendo fechas, observaciones y estado del seguimiento. |

### Paquete `Salud`

| Clase | Propósito |
|---|---|
| **RegistroVacunacion** | Representa la aplicación de una vacuna a una mascota, incluyendo fecha de aplicación, próxima fecha, número de lote y observaciones. |
| **EventoMedico** | Representa un evento relacionado con la salud de una mascota, como una enfermedad, cirugía u otra situación médica relevante. |
| **Vacuna** | Representa el tipo de vacuna utilizado en los registros de vacunación. |

### Paquete `Comunidad`

| Clase | Propósito |
|---|---|
| **HistoriaExito** | Representa una historia relacionada con una adopción exitosa. |
| **Mensaje** | Representa una comunicación entre usuarios de la plataforma para resolver dudas o coordinar actividades relacionadas con la adopción. |
| **Actualizacion** | Representa una actualización relacionada con una mascota después de su adopción, como información médica, cambio de dirección o fotografías. |
| **Resena** | Representa la calificación y comentario realizados por un adoptante sobre su experiencia. |
| **Notificacion** | Representa los avisos automáticos enviados por el sistema sobre eventos como citas, vacunación o seguimientos. |

### Paquete `Adopcion`

| Clase | Propósito |
|---|---|
| **Adoptante** | Representa a la persona interesada en adoptar una mascota. Contiene información personal y de contacto. |
| **SolicitudAdopcion** | Representa la solicitud formal realizada por un adoptante para adoptar una mascota. |
| **Adopcion** | Representa el registro de una adopción confirmada. |
| **PruebaConvivencia** | Representa el periodo temporal de convivencia entre el adoptante y la mascota antes de formalizar la adopción. |
| **Retorno** | Representa el registro de devolución de una mascota después de una adopción. |

---

# 4. Glosario de asociaciones

| Asociación | Multiplicidad | Significado |
|---|---|---|
| **Refugio — Veterinario** | 1 a * | Un refugio puede contar con varios veterinarios. |
| **Refugio — Mascota** | 1 a * | Un refugio registra y administra varias mascotas. |
| **Mascota — Fotografia** | 1 a * | Una mascota puede tener varias fotografías. |
| **Mascota — EventoVida** | 1 a * | Una mascota puede tener varios eventos registrados en su historial de vida. |
| **Mascota — RegistroVacunacion** | 1 a * | Una mascota puede tener varios registros de vacunación. |
| **Mascota — EventoMedico** | 1 a * | Una mascota puede tener varios eventos médicos registrados. |
| **RegistroVacunacion — Vacuna** | * a 1 | Cada registro de vacunación corresponde a un tipo de vacuna. |
| **Veterinario — RegistroVacunacion** | 1 a * | Un veterinario puede actualizar varios registros de vacunación. |
| **Veterinario — Seguimiento** | 1 a * | Un veterinario puede encargarse de varios seguimientos. |
| **Seguimiento — Adopcion** | 0..1 a 1 | Un seguimiento puede estar asociado a una adopción específica. |
| **Adoptante — SolicitudAdopcion** | 1 a * | Un adoptante puede realizar varias solicitudes de adopción. |
| **Adoptante — Resena** | 1 a * | Un adoptante puede realizar varias reseñas. |
| **SolicitudAdopcion — Adopcion** | 0..1 a 1 | Una solicitud aprobada puede generar una adopción. |
| **Adopcion — PruebaConvivencia** | 1 a 0..1 | Una adopción puede tener opcionalmente una prueba de convivencia. |
| **Adopcion — Retorno** | 1 a 0..1 | Una adopción puede tener opcionalmente un retorno. |
| **Mascota — HistoriaExito** | 1 a * | Una mascota puede estar asociada a historias de éxito. |
| **Mascota — Mensaje** | 1 a * | Los mensajes pueden estar relacionados con una mascota. |
| **Mascota — Actualizacion** | 1 a * | Una mascota puede tener varias actualizaciones después de su adopción. |
| **Adoptante — Notificacion** | 1 a * | Un adoptante puede recibir varias notificaciones. |

---

# 5. Preguntas al cliente

Durante el análisis del modelo se identificaron algunos aspectos del sistema que requieren mayor claridad. Por esta razón, se plantearon las siguientes preguntas al cliente:

1. ¿Cómo funciona actualmente el proceso de adopción en un refugio, paso a paso?
2. ¿Qué información es obligatoria para publicar una mascota y qué información es opcional?
3. ¿Todo proceso de adopción debe pasar por un periodo de prueba o el refugio decide caso por caso?
4. ¿Cuánto dura el periodo de prueba y quién define su duración?
5. ¿Qué sucede si el adoptante decide no quedarse con la mascota?
6. ¿Puede una mascota ser devuelta más de una vez?
7. ¿Quién decide si una solicitud de adopción es aprobada o rechazada?
8. ¿Puede un adoptante solicitar varias mascotas al mismo tiempo?
9. ¿Los refugios deben tener veterinarios propios o pueden trabajar con veterinarios externos?
10. ¿Con qué frecuencia debe realizarse el seguimiento de una mascota después de ser adoptada?
11. ¿Quién es responsable de mantener actualizado el registro de vacunación?
12. ¿Qué sucede si un adoptante no responde a las solicitudes de actualización o seguimiento?
13. ¿Un refugio puede operar en varias ciudades o cada sede debe manejarse de forma independiente?
14. ¿Existe algún proceso de validación antes de que un refugio pueda registrarse en la plataforma?
15. ¿Qué reportes o estadísticas necesita consultar el refugio?
16. ¿Cualquier persona puede dejar una reseña o únicamente quienes hayan realizado una adopción?
17. ¿Quién aprueba o publica una historia de éxito?
18. ¿Qué canales de comunicación se utilizarán: mensajes internos, correo electrónico, notificaciones push o SMS?
19. ¿Cómo debe manejarse la privacidad de los datos personales de los adoptantes?
20. ¿La plataforma manejará pagos, donaciones o costos de adopción?
21. ¿Cuál es el presupuesto y el plazo estimado para el desarrollo del proyecto?
22. ¿Cuántos refugios y usuarios se espera tener durante el primer año?
23. ¿La plataforma será web, móvil o ambas?
24. ¿Cómo se cargará o migrará la información existente de mascotas y refugios?

---

# 6. Lista de chequeo del modelo

Después de revisar el modelo UML consolidado, se verificó el cumplimiento de los criterios establecidos.

| Elemento | ¿Cumple? |
|---|---|
| Todas las clases tienen al menos un atributo | **Sí cumple** |
| Todas las clases tienen como nombre un sustantivo en singular | **Sí cumple** |
| Los nombres de todas las clases tienen la inicial en mayúscula | **Sí cumple** |
| Si el nombre de la clase es compuesto se utiliza PascalCase | **Sí cumple** |
| Todos los nombres de los atributos inician en minúscula | **Sí cumple** |
| Si el nombre de un atributo es compuesto se utiliza camelCase | **Sí cumple** |
| Ningún atributo de una clase es de tipo List, Array o similar | **Sí cumple** |
| Si existe una asociación con un extremo de cardinalidad muchos, el nombre de esa asociación está en plural | **Sí cumple** |
| Si existe una asociación con un extremo de cardinalidad uno, el nombre de esa asociación está en singular | **Sí cumple** |
| No existe una clase central que representa al sistema | **Sí cumple** |

### Resultado de la revisión
### Modelo UML consolidado
<img width="8926" height="4942" alt="mermaid-diagram-2026-08-16-220136" src="https://github.com/user-attachments/assets/08685860-d365-4b67-b3f5-3cfa79cd50db" />
**El modelo UML consolidado cumple con los elementos establecidos en la lista de chequeo.**

