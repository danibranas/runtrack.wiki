Se han detectado en la app varios problemas conocidos, cuya solución (_workaround_) para mitigarlos se expone:

- Tras reiniciar varias veces la app, algunos eventos de la lista salen duplicados.
- Lentitud excesiva en las imágenes con la API según las condiciones de red. Para mitigarlo, se usa actualmente el adaptador `MockApi`, un clon del _backend_ para un uso fluido. Una futura solución es implementar una caché, tal como indican en la web de desarrolladores de Android.
- Tras aceptar la primera vez los permisos de geoposicionamiento, se inicia automáticamente el _tracking_.
- La posición a veces es imprecisa (evento normal en sensores). Conociendo la ruta, un trabajo futuro es tratar de mejorar este posicionamiento.