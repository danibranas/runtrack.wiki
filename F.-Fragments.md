## _Fragments_ en la app

- `AddEventActivityFragment`: pantalla para añadir un evento por diversos métodos.
- `EventsActivityFragment`: pantalla con el listado de eventos.
- `TrackEventIdActivityFragment`: pantalla para añadir un evento por id.

Para ello, se crearon los correspondientes archivos `layout/fragment_{...}.xml`. El primer _fragment_ se añade al contenedor principal de forma dinámica (no en el _layout_) para permitir su reemplazo posterior:

```kotlin
fragmentManager.beginTransaction().add(R.id.main_container, firstFragment).commit()
// ...
fragmentManager.beginTransaction().replace(R.id.main_container, anotherFragment).commit()
```

## Mockups para pantallas grandes

Se han incorporado los _mockups_ para pantallas grandes de las actividades que hemos considerados en la página [UI de esta Wiki](https://github.com/danibranas/runtrack/wiki/UI#mockups-pantallas-grandes).

## APK

El primer archivo APK subido ya cuenta con _Fragments_ para las pantallas de actividades y settings, que comparten vista con el menú. El enlace es:

https://github.com/danibranas/runtrack/blob/master/wiki/apk/runtrack-app-debug.apk?raw=true