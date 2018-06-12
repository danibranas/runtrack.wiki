## Actividades y tareas clave

### Login

Actividad inicial. Permite al usuario iniciar sesión con su cuenta de Google. Si inicia sesión o ya está iniciado, inicia la actividad `Events`:

- En *Created*: si usuario logueado, inicia actividad `Events`.
- Mediante acción de usuario, lanza servicio autenticación de Google. Guarda en BD info de sesión. Si correcto, inicia actividad `Events`.

### Events

Actividad de eventos. Muestra mediante un adaptador los eventos disponibles, los eventos próximos a los que nos apuntamos y los eventos pasados. Si se hace clic en un evento, inicia la actividad `EventDetails`.

- En *Resumed*, recupera de BD los últimos eventos registrados.
- En *Resumed*, usa servicio de localización del terminal y consulta al servidor.

### SideMenu

_Wrapper_ de `Events` que permite acceder a ciertas secciones e información, mostrando la info actual. Dependiendo del elemento seleccionado, permite navegar e iniciar otras actividades.

- En *Created*, comprueba el servicio de BD.
- Mediante acción de usuario, abre la _cámara_ para lectura de QR.
- Mediante acción de usuario, abre actividad `NewEvent`.
- Mediante acción de usuario, abre actividad `Settings`.
- Mediante acción de usuario, abre la app en la Play Store.

### BarcodeCapture

Inicializa la cámara y permite leer códigos QR. Consulta con el servidor si existe un evento cuyo ID coincida e inicializa la actividad `EventDetails` con detalles sobre el evento.

- En *Created* se inicializa la cámara con el lector de códigos y se establecen las acciones de_callback_,

### EventDetails

Actividad de información de un evento e inicio. Consulta el servidor para obtener más detalles del evento y permite apuntarse a un evento. Si ya se está apuntado, permite iniciar la actividad de `Running` y si ya se participó, muestra las estadísticas individuales del evento.

- En *created*, consulta BD para info del evento (_fetch_, _save_).
- En *resumed*, consulta info serializada.
- En *resumed*, consulta de servidor para obtener detalles del evento.
- Mediante acción de usuario, abre actividad `Running`.
- En *stopped*, guarda info serializada.

Haciendo clic en el mapa, permite abrir la actividad `EventMap`, que muestra la ruta del evento en el mapa.

### EventMap

Muestra la ruta del evento en el mapa. Si ya se ha participado, muestra además la ruta del participante.

- En *created*, consulta BD para info del evento (_fetch_, _save_) e inicializa el mapa.

### Tracking

Actividad de _tracking_ de un evento. Hace uso del posicionamiento y de los sensores del dispositivo para registrar estadísticas de la carrera (ruta, velocidad, tiempo), así como consulta al servidor para registrar y consultar datos (posición). Se puede pausar o terminar, en cuyo caso se dirige a la pantalla de `ActivityDetails`.

- En *resumed*, consulta continua de posicionamiento de usuario.
- En *resumed*, consulta de sensores de podómetro y uso de la BD.
- En *resumed*, para servicio `RunningService`.
- En *stopped*, inicia el servicio `RunningService` para _tracking_ en segundo plano.
- Mediante acción de usuario, abre actividad `ActivityDetails`.

### Settings

Actividad que permite acceder a configuraciones avanzadas de la aplicación, como borrar la base de datos o ver información adicional. Permite abrir la actividad `Diagnostics`.

- En *created*, inicialización de la interfaz.

### Diagnostics

Permite obtener información de sensores y diagnósticos, así como pruebas sobre sensóricas de la práctica.

## Servicios

### Servicio _LocationUpdates_

Servicio que se encarga de la monitorización de la carrera en segundo plano y comunicarse con la actividad de _tracking_, siguiendo activo en segundo plano.

- Acceso a servicio de notificaciones.
- En *resumed*, consulta continua de posicionamiento de usuario y uso de la BD.
