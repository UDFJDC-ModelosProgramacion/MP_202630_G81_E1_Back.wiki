# Cambios aplicados: patrón Strategy
## 1. Estrategia de compatibilidad (EstrategiaCompatibilidad)

Se añade una interfaz EstrategiaCompatibilidad con el método evaluar(mascota, adoptante) : double, implementada por tres estrategias concretas:

CompatibilidadPorEspecie
CompatibilidadPorTemperamento
CompatibilidadPorNivelActividad

SolicitudAdopcion y PruebaConvivencia no heredan la lógica de compatibilidad, sino que la usan por composición (o--): cada una guarda una referencia a EstrategiaCompatibilidad en el atributo -estrategia y delega en ella el cálculo mediante evaluarCompatibilidad() / finalizarPrueba().

Esto encaja ya que el enunciado dice que el refugio puede "dar prioridad" a distintos criterios al aceptar una adopción, y que ese criterio puede cambiar de forma independiente. Con Strategy, el refugio puede intercambiar el algoritmo de compatibilidad (por especie, por temperamento, por nivel de actividad, o uno nuevo que se añada mañana) sin tocar el código de SolicitudAdopcion ni de PruebaConvivencia, y ambas clases comparten la misma estrategia asignada, evitando duplicar la lógica.

## 2. Canal de notificación (CanalNotificacion)

Se añade una interfaz CanalNotificacion con enviar(destinatario, mensaje) : boolean, implementada por:

NotificacionEmail
NotificacionSMS
NotificacionPush

Notificacion deja de tener un solo mecanismo fijo de envío: ahora guarda una referencia a -canal : CanalNotificacion (composición) y delega el envío real en enviar().

Esto cumple con el requisito de "si no se puede enviar un SMS, se envía un email o WhatsApp" es exactamente el caso de uso típico de Strategy con fallback: la clase Notificacion no sabe cómo se envía el mensaje, solo que debe enviarse; quien orquesta la notificación puede intentar NotificacionSMS, y si falla, cambiar dinámicamente a NotificacionEmail o NotificacionPush sin modificar la clase Notificacion.

## Beneficio común de ambos cambios

En los dos casos se aplica el mismo principio: separar el qué se hace (SolicitudAdopcion, Notificacion) de cómo se hace (la estrategia/canal concreto). Esto cumple el principio abierto/cerrado — se pueden agregar nuevas estrategias de compatibilidad o nuevos canales de notificación (por ejemplo, CompatibilidadPorEdad o NotificacionWhatsApp) sin modificar las clases existentes, solo creando una nueva implementación de la interfaz correspondiente.

## Modelo actualizado:

<img width="1600" height="885" alt="WhatsApp Image 2026-08-16 at 11 12 43 AM" src="https://github.com/user-attachments/assets/3216d2e4-a0b8-4c99-ab1b-c6679f69eefc" />
