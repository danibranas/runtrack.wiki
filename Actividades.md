# Actividades (Activities)

## Tareas clave

### Welcome

Actividad inicial. Permite al usuario iniciar sesión con su cuenta de Google. Si inicia sesión o ya está iniciado, inicia la actividad `Events`:

- En *Created*: si usuario logueado, inicia actividad `Events`.
- Mediante acción de usuario, lanza servicio autenticación de Google. Guarda en BD info de sesión. Si correcto, inicia actividad `Events`.

### Events

Actividad de eventos cercanos. Emplea el servicio de localización y consulta el servidor para mostrar eventos cercanos en un ratio establecido. Si se hace clic en uno, inicia la actividad `StartEvent`.

- En *Resumed*, recupera de BD los últimos eventos registrados.
- En *Resumed*, usa servicio de localización del terminal y consulta al servidor.

### SideMenu

_Wrapper_ de `Events` que permite acceder a ciertas secciones e información, mostrando la info actual. Dependiendo del elemento seleccionado, permite navegar e iniciar otras actividades.

- En *Created*, comprueba el servicio de BD.
- Mediante acción de usuario, abre la _cámara_ para lectura de QR.
- Mediante acción de usuario, abre actividad `NewEvent`.
- Mediante acción de usuario, abre actividad `Settings`.
- Mediante acción de usuario, abre la app en la Play Store.

### StartEvent

Actividad de información de un evento e inicio. Consulta el servidor para obtener más detalles del evento y, si se está dentro del tiempo establecido, permite iniciar la actividad de `Running`.

- En *created*, consulta BD para info del evento (_fetch_, _save_).
- En *resumed*, consulta info serializada.
- En *resumed*, consulta de servidor para obtener detalles del evento.
- Mediante acción de usuario, abre actividad `Running`.
- En *stopped*, guarda info serializada.

### Running

Actividad de _tracking_ de un evento. Hace uso del posicionamiento y de los sensores del dispositivo para registrar estadísticas de la carrera (ruta, velocidad, tiempo), así como consulta al servidor para registrar y consultar datos (posición). Se puede pausar o terminar, en cuyo caso se dirige a la pantalla de `ActivityDetails`.

- En *resumed*, consulta continua de posicionamiento de usuario.
- En *resumed*, consulta de sensores de podómetro y uso de la BD.
- En *resumed*, para servicio `RunningService`.
- En *stopped*, inicia el servicio `RunningService` para _tracking_ en segundo plano.
- Mediante acción de usuario, abre actividad `ActivityDetails`.

### ActivityDetails

Actividad de detalles de un evento guardado. Muestra los detalles del evento y permite modificar ciertos aspectos, así como compartir en redes sociales, para lo cual conecta con los servicios correspondientes. Permite volver a la actividad de `Events`.

- En *created*, accede a BD y registra en servidor.
- En *resumed*, obtiene los datos serializados.
- Mediante acción de usuario, abre actividad `Events`.
- En *stopped*, serializa datos para su recuperación.

### Settings

Actividad que permite cambiar la configuración y los parámetros internos de la app.

- En *resumed*, acceso a BD para consulta de info guardada.
- Mediante acción de usuario, abre `Events`.
- Mediante acción de usuario, acceso a BD.
- Mediante acción de usuario, consulta a servidor.

## Servicios

### - Servicio _RunningService_

Servicio que se encarga de la monitorización de la carrera en segundo plano en caso de que se oculte la pantalla de _tracking_.

- Acceso a servicio de notificaciones.
- En *resumed*, consulta continua de posicionamiento de usuario.
- En *resumed*, consulta de sensores de podómetro y uso de la BD.
