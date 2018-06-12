Las funcionalidades de almacenamiento que emplea la aplicación son:

- Guardar los datos de perfil, eventos, estadísticas y datos de carrera actual de forma estructurada empleando `Room`.
- Almacenamiento en la red para los eventos cercanos y los eventos procesados por el servidor (empleando `Volley`).
- Objetos `SharedPreferences` para almacenar estados temporales dentro de las actividades.

En concreto, en `TrackingActivity` (junto con la utilidad `LocationUtils`) empleamos `SharedPreferences` para almacenar el estado de la localización (datos simples), indicando si está activa o no para modificar la interfaz en consecuencia y hacer comprobaciones.

### APK

Hemos generado un archivo APK en el que implementamos algunas funcionalidades de almacenamiento, actualizado la pantalla _Check Location_ con almacenamiento y mapas de Google:

https://github.com/danibranas/runtrack/blob/master/wiki/apk/runtrack-app-0.5-storage-debug.apk?raw=true