Bienvenidos al SwiftCodes wiki!
Este es es un pequeño wiki con algunos detalles y punteros de este ejercicio desarrollado para el iOS Development Lab.

Primero que nada algunos famosos disclaimers:
- se está utilizando la API del EvernoteSDK, no soy propietario de la misma ni responsable de los cambios realizados al API
- no se incluyen los archivos en esta versión de código, necesitan ir a www.evernote.com y obtener el SDK para ligarlo a su proyecto. Las instrucciones se encuentran en el propio sitio de desarrollo de evernote y para evitar confusión o temas de versionamiento no colocaré ligas a la misma.
- el código se distribuye "as is" y con fines de práctica y uso académico, no se pretende su uso en versiones comerciales de productos ni en sistemas de misión crítica. (El código no está afinado ni generado con funcionamiento óptimo en mente sino con fines ilustrativos de funcionalidad)

Habiendo pasado eso... vamos con algunas indicaciones
- El proyecto fue desarrollado con XCode 8.2.X, no deberían tener problemas en utilizarlo en versiones superiores, sin embargo no se garantiza que funcione en versiones inferiores (puede ser un experimento interesante)
- Para poder utilizar la conexión con Evernote es necesario contar con una cuenta en evernote.com. Puede ser gratuíta, no necesita ser pro.
- Es necesario registrar la cuenta para el uso de las APIs en Evernote (como developer) para poder obtener una llave (key) y una clave secreta (secret) así como una url de sandbox/acceso(urlHost) a su cuenta para reemplazar los placeholders en el código con sus propios datos.