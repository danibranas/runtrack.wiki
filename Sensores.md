Las funcionalidades de sensorizado estimadas para la aplicación son:

- `TYPE_HEART_RATE` para el recuento de pulsaciones cardíacas durante el _tracking_ de un evento.
- `TYPE_STEP_DETECTOR` para la detección de pasos durante el _tracking_ de un evento y pausa del mismo ante la ausencia de pasos.
- `TYPE_STEP_COUNTER` para el posible recuento de pasos durante un evento. También en el _tracking_.

Hemos encapsulado su comprobación en la clase `utils/Sensors` en el proyecto.

Los sensores se comprobarán en la actividad de _Tracking_ de la app, que también hará uso de la geolocalización. Antes de su implementación final, hemos creado una actividad para probarlo (Accesible mediante `Menu > Check sensors`) con el código necesario.

## APK

Hemos generado un archivo APK con una _Activity_ en la que implementamos la comprobación de los sensores y hacemos uso del detector de pasos (`TYPE_STEP_DETECTOR`):

https://github.com/danibranas/runtrack/blob/master/wiki/apk/runtrack-app-0.3-sensors-debug.apk?raw=true