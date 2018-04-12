Las funcionalidades de sensorizado estimadas para la aplicación son:

- `TYPE_HEART_RATE` para el recuento de pulsaciones cardíacas.
- `TYPE_STEP_DETECTOR` para la detección de pasos durante el _tracking_ de un evento.
- `TYPE_STEP_COUNTER` para el recuento de pasos.

Hemos encapsulado su comprobación en la clase `utils/Sensors` en el proyecto.

## APK

Hemos generado un archivo APK con una _Activity_ en la que implementamos la comprobación de los sensores y hacemos uso del detector de pasos (`TYPE_STEP_DETECTOR`):

https://github.com/danibranas/runtrack/blob/master/wiki/apk/runtrack-app-0.3-sensors-debug.apk?raw=true