
| Entidad | Operación | Regla de Negocio / Criterio de Aceptación | Responsable |
| :--- | :---: | :--- | :--- |
| **`FotografiaEntity`** | `<kbd>CREATE</kbd>` | La URL de la fotografía no puede estar vacía. | `Samuel Leonardo Acosta Cruz` |
| | | El valor del campo debe ser de tipo `String`. | `Samuel Leonardo Acosta Cruz` |
| | | El campo principal por defecto debe ser `True`. | `Samuel Leonardo Acosta Cruz` |
| | | La descripción es opcionalmente nula. | `Samuel Leonardo Acosta Cruz` |
| | | La fotografía debe estar asociada a una mascota. | `Samuel Leonardo Acosta Cruz` |
| | `<kbd>EDIT</kbd>` | La fotografía cambiada debe de ya existir. | `Samuel Leonardo Acosta Cruz` |
| | | La fotografía cambiada debe de ser propia de la misma mascota. | `Samuel Leonardo Acosta Cruz` |
| | `<kbd>DELETE</kbd>` | Debe ser una fotografía existente. | `Samuel Leonardo Acosta Cruz` |
| **`EventoVidaEntity`** | `<kbd>CREATE</kbd>` | El evento debe estar clasificado en un tipo. | `Samuel Leonardo Acosta Cruz` |
| | | La fecha, descripción, mascota y evento no pueden ser nulos. | `Samuel Leonardo Acosta Cruz` |
| | | La fecha no puede ser anterior o posterior a la creación del evento. | `Samuel Leonardo Acosta Cruz` |
| | | El evento debe estar ligado a una mascota y esta debe estar activa. | `Samuel Leonardo Acosta Cruz` |
| | `<kbd>EDIT</kbd>` | La descripción no puede ser cambiada por nula. | `Samuel Leonardo Acosta Cruz` |
| | | La asignación del evento debe ser a una mascota actualmente activa. | `Samuel Leonardo Acosta Cruz` |
| | `<kbd>DELETE</kbd>` | No se puede eliminar un evento de una mascota inactiva. | `Samuel Leonardo Acosta Cruz` |
| **`HistoriaExitoEntity`** | `<kbd>CREATE</kbd>` | El ítem del historial debe estar ligado a una mascota. | `Samuel Leonardo Acosta Cruz` |
| | | La fecha, descripción, título y mascota no pueden ser nulos. | `Samuel Leonardo Acosta Cruz` |
| | | La fecha no puede ser posterior a la creación del ítem del historial. | `Samuel Leonardo Acosta Cruz` |
| | | Debe estar aplicado a una mascota activa. | `Samuel Leonardo Acosta Cruz` |
| | `<kbd>EDIT</kbd>` | La fecha cambiada no puede ser posterior a la fecha actual. | `Samuel Leonardo Acosta Cruz` |
| | `<kbd>DELETE</kbd>` | No se puede eliminar un ítem de una mascota inactiva. | `Samuel Leonardo Acosta Cruz` |
| **`MensajeEntity`** | `<kbd>CREATE</kbd>` | El asunto, contenido y fecha no pueden ser nulos. | `Samuel Leonardo Acosta Cruz` |
| | | No puede eliminarse un mensaje con leído establecido en `True`. | `Samuel Leonardo Acosta Cruz` |
| | | El mensaje debe ser enviado por un usuario activo. | `Samuel Leonardo Acosta Cruz` |
| | `<kbd>EDIT</kbd>` | Solo se pueden editar mensajes de leído establecido en `False`. | `Samuel Leonardo Acosta Cruz` |
| | | El asunto y contenido no se pueden establecer en nulo. | `Samuel Leonardo Acosta Cruz` |
| | `<kbd>DELETE</kbd>` | Solo se pueden eliminar mensajes con leído establecido en `False`. | `Samuel Leonardo Acosta Cruz` |
| | | No se pueden eliminar mensajes de usuarios inactivos. | `Samuel Leonardo Acosta Cruz` |

> Responsable de las 4 entidades: **David Santiago Cruz Aroca**
> Estas reglas están implementadas y validadas en `RefugioService`, `MascotaService`, `VeterinarioService` y `SeguimientoService` (paquete `services`), lanzando `IllegalOperationException` o `EntityNotFoundException` según el caso.

| Entidad/asociación | Método | Regla | Responsable |
|---|---|---|---|
| RefugioEntity | Create | El nombre del refugio no puede ser nulo ni vacío | Cruz |
| RefugioEntity | Create | No pueden existir dos refugios con el mismo nombre | Cruz |
| RefugioEntity | Update | El refugio a actualizar debe existir | Cruz |
| RefugioEntity | Update | El nombre no puede quedar vacío ni duplicar el de otro refugio | Cruz |
| RefugioEntity | Delete | El refugio a eliminar debe existir | Cruz |
| RefugioEntity | Delete | No se puede eliminar un refugio que tenga mascotas registradas | Cruz |
| MascotaEntity | Create | El nombre y la especie no pueden ser nulos ni vacíos | Cruz |
| MascotaEntity | Create | La edad no puede ser negativa | Cruz |
| MascotaEntity | Create | El estado, si se especifica, debe ser uno de: Disponible, En proceso de adopcion, Adoptado | Cruz |
| MascotaEntity | Create | Si se asocia un refugio, este debe existir | Cruz |
| MascotaEntity | Update | La mascota a actualizar debe existir | Cruz |
| MascotaEntity | Update | Se validan las mismas reglas que en la creación (nombre, especie, edad, estado, refugio) | Cruz |
| MascotaEntity | Delete | La mascota a eliminar debe existir | Cruz |
| MascotaEntity | Delete | No se puede eliminar una mascota que tenga seguimientos veterinarios registrados (se conserva su historial médico) | Cruz |
| VeterinarioEntity | Create | El nombre y la especialidad no pueden ser nulos ni vacíos | Cruz |
| VeterinarioEntity | Create | Si se asocia un refugio, este debe existir | Cruz |
| VeterinarioEntity | Update | El veterinario a actualizar debe existir | Cruz |
| VeterinarioEntity | Update | Se validan las mismas reglas que en la creación (nombre, especialidad, refugio) | Cruz |
| VeterinarioEntity | Delete | El veterinario a eliminar debe existir | Cruz |
| VeterinarioEntity | Delete | No se puede eliminar un veterinario que tenga seguimientos asignados (se conserva el historial de atenciones) | Cruz |
| SeguimientoEntity | Create | La fecha de asignación no puede ser nula | Cruz |
| SeguimientoEntity | Create | Si hay próxima cita, no puede ser anterior a la fecha de asignación | Cruz |
| SeguimientoEntity | Create | La mascota asociada debe existir | Cruz |
| SeguimientoEntity | Create | El veterinario asociado debe existir | Cruz |
| SeguimientoEntity | Create | El seguimiento debe estar asociado a una mascota (no puede ser nulo) | Cruz |
| SeguimientoEntity | Create | El seguimiento debe estar asociado a un veterinario (no puede ser nulo) | Cruz |
| SeguimientoEntity | Update | El seguimiento a actualizar debe existir | Cruz |
| SeguimientoEntity | Update | No se puede modificar un seguimiento que ya está en estado "Completado" | Cruz |
| SeguimientoEntity | Update | Se validan las mismas reglas de fechas, de asociación y de existencia de mascota/veterinario que en la creación | Cruz |
| SeguimientoEntity | Delete | El seguimiento a eliminar debe existir | Cruz |
| SeguimientoEntity | Delete | No se puede eliminar un seguimiento que ya esté en estado "Completado" (se conserva el historial médico) | Cruz |
> Responsable de las 4 entidades: **David Santiago Cruz Aroca**
> Estas reglas están implementadas y validadas en `RefugioService`, `MascotaService`, `VeterinarioService` y `SeguimientoService` (paquete `services`), lanzando `IllegalOperationException` o `EntityNotFoundException` según el caso.

| Entidad/asociación | Método | Regla | Responsable |
|---|---|---|---|
| RefugioEntity | Create | El nombre del refugio no puede ser nulo ni vacío | Cruz |
| RefugioEntity | Create | No pueden existir dos refugios con el mismo nombre | Cruz |
| RefugioEntity | Update | El refugio a actualizar debe existir | Cruz |
| RefugioEntity | Update | El nombre no puede quedar vacío ni duplicar el de otro refugio | Cruz |
| RefugioEntity | Delete | El refugio a eliminar debe existir | Cruz |
| RefugioEntity | Delete | No se puede eliminar un refugio que tenga mascotas registradas | Cruz |
| MascotaEntity | Create | El nombre y la especie no pueden ser nulos ni vacíos | Cruz |
| MascotaEntity | Create | La edad no puede ser negativa | Cruz |
| MascotaEntity | Create | El estado, si se especifica, debe ser uno de: Disponible, En proceso de adopcion, Adoptado | Cruz |
| MascotaEntity | Create | Si se asocia un refugio, este debe existir | Cruz |
| MascotaEntity | Update | La mascota a actualizar debe existir | Cruz |
| MascotaEntity | Update | Se validan las mismas reglas que en la creación (nombre, especie, edad, estado, refugio) | Cruz |
| MascotaEntity | Delete | La mascota a eliminar debe existir | Cruz |
| MascotaEntity | Delete | No se puede eliminar una mascota que tenga seguimientos veterinarios registrados (se conserva su historial médico) | Cruz |
| VeterinarioEntity | Create | El nombre y la especialidad no pueden ser nulos ni vacíos | Cruz |
| VeterinarioEntity | Create | Si se asocia un refugio, este debe existir | Cruz |
| VeterinarioEntity | Update | El veterinario a actualizar debe existir | Cruz |
| VeterinarioEntity | Update | Se validan las mismas reglas que en la creación (nombre, especialidad, refugio) | Cruz |
| VeterinarioEntity | Delete | El veterinario a eliminar debe existir | Cruz |
| VeterinarioEntity | Delete | No se puede eliminar un veterinario que tenga seguimientos asignados (se conserva el historial de atenciones) | Cruz |
| SeguimientoEntity | Create | La fecha de asignación no puede ser nula | Cruz |
| SeguimientoEntity | Create | Si hay próxima cita, no puede ser anterior a la fecha de asignación | Cruz |
| SeguimientoEntity | Create | La mascota asociada debe existir | Cruz |
| SeguimientoEntity | Create | El veterinario asociado debe existir | Cruz |
| SeguimientoEntity | Create | El seguimiento debe estar asociado a una mascota (no puede ser nulo) | Cruz |
| SeguimientoEntity | Create | El seguimiento debe estar asociado a un veterinario (no puede ser nulo) | Cruz |
| SeguimientoEntity | Update | El seguimiento a actualizar debe existir | Cruz |
| SeguimientoEntity | Update | No se puede modificar un seguimiento que ya está en estado "Completado" | Cruz |
| SeguimientoEntity | Update | Se validan las mismas reglas de fechas, de asociación y de existencia de mascota/veterinario que en la creación | Cruz |
| SeguimientoEntity | Delete | El seguimiento a eliminar debe existir | Cruz |
| SeguimientoEntity | Delete | No se puede eliminar un seguimiento que ya esté en estado "Completado" (se conserva el historial médico) | Cruz |
