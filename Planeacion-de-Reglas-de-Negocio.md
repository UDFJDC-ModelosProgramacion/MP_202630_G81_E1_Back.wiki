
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