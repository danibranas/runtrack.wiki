La app finalmente no hace uso de los sensores durante el _tracking_, sino que las realiza en la actividad de diagnóstico. Esto es así porque se planteó que, para los eventos, no tenían sentido estos casos de uso, pues se hacen en el transcurso de una carrera, no un entrenamiento (aunque se pare durante la prueba, el tiempo total es el de llegada a meta).

Las funcionalidades de sensorizado empleadas en la aplicación son:

- `TYPE_HEART_RATE` para el recuento de pulsaciones cardíacas.
- `TYPE_STEP_DETECTOR` para la detección de pasos.
- `TYPE_STEP_COUNTER` para el recuento de pasos.

Hemos encapsulado su comprobación en la clase `utils/Sensors` en el proyecto.

La actividad de _Tracking_ de la app hace uso de la geolocalización.

## APK

Hemos generado un archivo APK con una _Activity_ en la que implementamos la comprobación de los sensores y hacemos uso del detector de pasos (`TYPE_STEP_DETECTOR`):

https://github.com/danibranas/runtrack/blob/master/wiki/apk/runtrack-app-0.3-sensors-debug.apk?raw=true