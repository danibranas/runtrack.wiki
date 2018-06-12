La geolocalizacion es una parte importante de la aplicación, pues ésta tiene que almacenar durante el _tracking_ del evento las distintas posiciones del atleta.

La funcionalidad de geolocalización en la aplicación es:

- `ACCESS_FINE_LOCATION`: se precisa geolocalización precisa durante el evento, actualizándose a intervalos en la actividad `TrackingActivity`. Esto se realiza en un servicio que se ejecute en un hilo independiente.

El cálculo de distancias a partir de posiciones de geolocalización se ha realizado mediante la [ley de los cosenos](https://en.wikipedia.org/wiki/Spherical_law_of_cosines) en la utilidad `TrackingUtils`.

### Acceso a Google Play Services

La geolocalización está disponible como parte de los servicios de Google Play. Para la comprobación de éstos se creó una clase auxiliar `utils.GooglePlayServices` que comprueba la disponibilidad de los servicios:

```kotlin
    fun isAvailable(): Boolean {
        return when (getGooglePlayServicesAvailability()) {
            ConnectionResult.SUCCESS -> true
            ConnectionResult.SERVICE_MISSING -> true
            ConnectionResult.SERVICE_VERSION_UPDATE_REQUIRED -> true
            ConnectionResult.SERVICE_DISABLED -> false
            else -> false
        }
    }
```

### APK

Hemos generado un archivo APK en el que implementamos las comprobaciones de geolocalización y los servicios de Google Play:

https://github.com/danibranas/runtrack/blob/master/wiki/apk/runtrack-app-0.4-location-debug.apk?raw=true

Además, se añadió el **inicio de sesión** con Google en la actividad `LoginActivity`.