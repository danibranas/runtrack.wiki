La geolocalizacion es una parte importante de la aplicación, pues ésta tiene que almacenar durante el _tracking_ las distintas posiciones del atleta.

La funcionalidad de geolocalización estimada para la aplicación es:

- `ACCESS_FINE_LOCATION`: se precisa geolocalización precisa durante el _tracking_ de un evento, actualizándose a intervalos en la actividad `TrackingActivity`.

**Inicio de sesión:** Se añadió en la app inicio de sesión con Google en la actividad `LoginActivity`.

### Acceso a Google Play Services

Para la comprobación de los Google Play Services se creó una clase auxiliar `utils.GooglePlayServices` que comprueba la disponibilidad de los servicios:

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
