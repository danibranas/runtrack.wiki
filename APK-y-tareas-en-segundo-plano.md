## APK con las primeras pantallas

Se generó un archivo APK con las primeras pantallas enlazadas mediante _Intents_ y _Toasts_. Se puede descargar desde el código del repositorio:

https://github.com/danibranas/runtrack/blob/master/wiki/apk/runtrack-app-debug.apk?raw=true

El código del proyecto (WIP) se encuentra actualmente subido en la rama `master`.

## Tareas en segundo plano

- `RunTrackActivity`: se prevé crear esta actividad que inicie en segundo plano el proceso de seguimiento a su cierre. Además, se prevé que tenga varios hilos de ejecución para varias tareas (localización, estados, etc.).
- `EventsActivityFragment`: se prevé que compruebe, en segundo plano, eventos cercanos y a lo largo del tiempo.