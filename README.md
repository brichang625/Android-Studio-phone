# ConexionBD

Proyecto Java con vistas XML y SQLite. Abre esta carpeta desde Android Studio con **Open**.

## Uso

- Escribe Nombre y Apellido y pulsa Guardar. El ID se genera automáticamente; Guardar siempre crea una persona nueva.
- Escribe un ID y pulsa Consultar para recuperar una persona.
- Con el ID y los datos completados, pulsa Modificar.
- Para borrar, escribe el ID y pulsa Eliminar. La eliminación es inmediata.
- Listado muestra todas las personas. Regresar vuelve al formulario.
- Limpiar vacía el formulario sin borrar registros.


## Ejecución

1. Clona el repositorio con `git clone https://github.com/brichang625/Android-Studio-phone.git`.
2. Abre la carpeta Android-Studio-phone en Android Studio y selecciona JDK 17 como Gradle JDK.
3. Instala Android SDK 36 y sincroniza Gradle.
4. Ejecuta la aplicación en un teléfono o emulador con Android 6.0 (API 23) o superior.

Para compilar desde la terminal usa `./gradlew assembleDebug` en macOS o Linux y `gradlew.bat assembleDebug` en Windows.

## Prueba rápida

Guarda un nombre y un apellido de prueba. Anota el ID que aparece, cierra la aplicación y vuelve a consultar ese ID. El registro debe conservarse en SQLite. Abre Listado para comprobar el orden por apellido.
