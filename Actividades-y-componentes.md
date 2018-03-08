# Actividades (Activities)

## Tareas clave

### Welcome

Actividad inicial. Permite al usuario iniciar sesión con su cuenta de Google. Si inicia sesión o ya está iniciado, inicia la actividad `Events`:

- Si usuario logueado, inicia actividad `Events`.
- Mediante acción de usuario, lanza servicio autenticación de Google. Si correcto, inicia actividad `Events`.

### Events

Actividad de eventos cercanos. Emplea el servicio de localización y consulta el servidor para mostrar eventos cercanos en un ratio establecido. Si se hace clic en uno, inicia la actividad `StartEvent`.

- Recuperación de memoria de últimos eventos registrados.
- Usa servicio de localización del terminal.

### SideMenu

_Wrapper_ de `Events` que permite acceder a ciertas secciones e información, mostrando la info actual. Dependiendo del elemento seleccionado, permite navedar e iniciar otras actividades.

### StartEvent

Actividad de información de un evento e inicio. Consulta el servidor para obtener más detalles del evento y, si se está dentro del tiempo establecido, permite iniciar la actividad de `Running`.

### Running

Actividad de _tracking_ de un evento. Hace uso del posicionamiento y de los sensores del dispositivo para registrar estadísticas de la carrera (ruta, velocidad, tiempo), así como consulta al servidor para registrar y consultar datos (posición). Se puede pausar o terminar, en cuyo caso se dirige a la pantalla de `ActivityDetails`.

### ActivityDetails

Actividad de detalles de un evento guardado. Muestra los detalles del evento y permite modificar ciertos aspectos, así como compartir en redes sociales, para lo cual conecta con los servicios correspondientes. Permite volver a la actividad de `Events`.

### Settings

Actividad que permite cambiar la configuración y los parámetros internos de la app.

## Estados de las Activities

| _Activity_ | Created | Started | Resumed | Paused | Stopped |Destroyed |
|--------|:-------:|:-------:|:-------:|:------:|:-------:|:--------:|
| Welcome | Inicializar datos | - | Comprobar que usuario está logueado. Si es así, dirigir a `Events` ||||
| Events |||||||
| SideMenu |||||||
| StartEvent |||||||
| Running |||||||
| ActivityDetails |||||||
| Settings |||||||


## Componentes

