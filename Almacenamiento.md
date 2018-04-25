Las necesidades de almacenamiento de la aplicación que hemos previsto en la app son:

- Guardar los datos de perfil, eventos, estadísticas y datos de carrera actual de forma estructurada empleando `Room`.
- Almacenamiento en la red para los eventos cercanos y los eventos procesados por el servidor.
- Almacenamiento en la red para los datos de carreras del usuario.
- Objetos `SharedPreferences` para almacenar estados temporales dentro de las actividades.

En `TrackingActivity` (junto con la utilidad `LocationUtils`) ya empleamos `SharedPreferences` para almacenar el estado de la localización (datos simples), indicando si está activa o no para modificar la interfaz en consecuencia y hacer comprobaciones.
