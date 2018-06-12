En la app empleamos la cámara para capturar imágenes y hacer la lectura del código QR.

A mayores, en la app hacemos tratamiento de imágenes (por ejemplo, para mostrar la imagen de perfil del usuario en el menú o para mostrar los mapas). No planeamos incluir más elementos multimedia de la cámara en la app, ya que los casos de uso definidos no lo contemplan.

Como **trabajo futuro**, podría ser interesante implementar funcionalidades de elementos multimedia para la app:

- Tomar imágenes de la cámara y asociarlas a un evento en el que se haya participado
- Incluir imagen de la cámara como imagen de perfil (en caso de ampliar los sistemas de _login_)

### Verificación de elementos multimedia

Hemos implementado una verificación de elementos multimedia en la app. Para ello, hemos renombrado en el menú la sección _Check Google Play Services_ a _Check features_. El código de comprobación se ha creado bajo la clase `utils/MediaUtils`.

### Versión beta

Hemos implementado una verificación de elementos multimedia en la app para este apartado y añadido condiciones de uso en la misma (_EULA_). La app está subida como versión beta en Google Play.