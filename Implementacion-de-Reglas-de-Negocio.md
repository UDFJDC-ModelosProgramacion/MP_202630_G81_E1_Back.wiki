<html>
<body>
<!--StartFragment--><html><head></head><body><div _ngcontent-ng-c39848500="" inline-copy-host="" class="markdown markdown-main-panel md-content enable-luminous-fast-follows enable-updated-hr-color stronger" id="model-response-message-contentr_7f195194b4f82602" aria-busy="false" aria-live="polite" dir="ltr" style="--animation-duration: 400ms; --fade-animation-function: ease-out; animation: auto ease 0s 1 normal none running none; appearance: none; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0); border: 0px rgb(31, 31, 31); inset: auto; clear: none; clip: auto; color: rgb(31, 31, 31); columns: auto; contain: none; container: none; content: normal; cursor: auto; cx: 0px; cy: 0px; d: none; direction: ltr; display: block; fill: rgb(0, 0, 0); filter: none; flex: 0 1 auto; flex-direction: row; float: none; gap: normal; hyphens: manual; interactivity: auto; isolation: auto; margin-top: 0px !important; margin-right: 0px; margin-bottom: 0px; margin-left: 0px; marker: none; mask: none; offset: normal; opacity: 1; order: 0; orphans: 2; outline: rgb(31, 31, 31) none 2.5px; overlay: none; padding: 0px; page: auto; perspective: none; position: static; quotes: auto; r: 0px; resize: none; rotate: none; rule: 3.75px rgb(31, 31, 31); rx: auto; ry: auto; scale: none; speak: normal; stroke: none; transform: none; transition: all; translate: none; visibility: visible; widows: 2; x: 0px; y: 0px; zoom: 1; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important;"><div style="animation: auto ease 0s 1 normal none running none; appearance: none; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0); border: 0px rgb(31, 31, 31); inset: auto; clear: none; clip: auto; color: rgb(31, 31, 31); columns: auto; contain: none; container: none; content: normal; cursor: auto; cx: 0px; cy: 0px; d: none; direction: ltr; display: block; fill: rgb(0, 0, 0); filter: none; flex: 0 1 auto; flex-direction: row; float: none; gap: normal; hyphens: manual; interactivity: auto; isolation: auto; margin-right: 396.387px; margin-bottom: 0px; margin-left: 396.387px; marker: none; mask: none; offset: normal; opacity: 1; order: 0; orphans: 2; outline: rgb(31, 31, 31) none 2.5px; overlay: none; padding: 0px; page: auto; perspective: none; position: static; quotes: auto; r: 0px; resize: none; rotate: none; rule: 3.75px rgb(31, 31, 31); rx: auto; ry: auto; scale: none; speak: normal; stroke: none; transform: none; transition: all; translate: none; visibility: visible; widows: 2; x: 0px; y: 0px; zoom: 1; margin-top: 0px !important; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important;">Aquí tienes la tabla en formato Markdown organizada según las reglas de negocio, entidades, operaciones (CRUD) y el responsable asignado:</div>
Entidad | Operación | Regla de Negocio / Criterio de Aceptación | Responsable
-- | -- | -- | --
FotografiaEntity | Create | La URL de la fotografía no puede estar vacía. | Samuel Leonardo Acosta Cruz
  |   | El valor del campo debe ser de tipo String. | Samuel Leonardo Acosta Cruz
  |   | El campo principal por defecto debe ser True. | Samuel Leonardo Acosta Cruz
  |   | La descripción es opcionalmente nula. | Samuel Leonardo Acosta Cruz
  |   | La fotografía debe estar asociada a una mascota. | Samuel Leonardo Acosta Cruz
  | Edit | La fotografía a modificar debe existir previamente. | Samuel Leonardo Acosta Cruz
  |   | La fotografía modificada debe pertenecer a la misma mascota. | Samuel Leonardo Acosta Cruz
  | Remove | La fotografía a eliminar debe existir. | Samuel Leonardo Acosta Cruz
EventoVidaEntity | Create | El evento debe estar clasificado dentro de un tipo. | Samuel Leonardo Acosta Cruz
  |   | Los campos fecha, descripción, mascota y evento no pueden ser nulos. | Samuel Leonardo Acosta Cruz
  |   | La fecha no puede ser anterior ni posterior a la fecha de creación del evento. | Samuel Leonardo Acosta Cruz
  |   | El evento debe estar ligado a una mascota y esta debe estar activa. | Samuel Leonardo Acosta Cruz
  | Edit | La descripción no se puede actualizar a un valor nulo. | Samuel Leonardo Acosta Cruz
  |   | El evento solo se puede asignar a una mascota que esté actualmente activa. | Samuel Leonardo Acosta Cruz
  | Remove | No se puede eliminar un evento asociado a una mascota inactiva. | Samuel Leonardo Acosta Cruz
HistoriaExitoEntity | Create | El elemento del historial debe estar ligado a una mascota. | Samuel Leonardo Acosta Cruz
  |   | Los campos fecha, descripción, título y mascota no pueden ser nulos. | Samuel Leonardo Acosta Cruz
  |   | La fecha no puede ser posterior a la fecha de creación del elemento del historial. | Samuel Leonardo Acosta Cruz
  |   | Debe aplicarse a una mascota que se encuentre activa. | Samuel Leonardo Acosta Cruz
  | Edit | La fecha modificada no puede ser posterior a la fecha actual. | Samuel Leonardo Acosta Cruz
  | Remove | No se puede eliminar un elemento del historial de una mascota inactiva. | Samuel Leonardo Acosta Cruz
MensajeEntity | Create | Los campos asunto, contenido y fecha no pueden ser nulos. | Samuel Leonardo Acosta Cruz
  |   | No puede crearse/eliminarse un mensaje si el estado leído está en True. | Samuel Leonardo Acosta Cruz
  |   | El mensaje debe ser enviado por un usuario activo. | Samuel Leonardo Acosta Cruz
  | Edit | Solo se pueden editar mensajes con estado leído establecido en False. | Samuel Leonardo Acosta Cruz
  |   | El asunto y el contenido no pueden actualizarse a valores nulos. | Samuel Leonardo Acosta Cruz
  | Remove | Solo se pueden eliminar mensajes con estado leído establecido en False. | Samuel Leonardo Acosta Cruz
  |   | No se pueden eliminar mensajes pertenecientes a usuarios inactivos. | Samuel Leonardo Acosta Cruz

</div></body></html><!--EndFragment-->
</body>
</html>