# ConexionBD

Materia: Lenguajes de Programación | Periodo: 2026-2 | Estado: Completado

## Capturas / Demo

Las dos capturas del emulador corresponden a pruebas de registro y consulta. La interfaz de esas pruebas tiene etiquetas distintas de la versión del repositorio. El fragmento de código muestra el método `Guardar` de [MainActivity.java](app/src/main/java/com/example/conexionbd/MainActivity.java#L65-L83).

<img src="docs/screenshots/main.png" alt="Formulario de registro" width="255">

<img src="docs/screenshots/listado.png" alt="Listado de personas" width="255">

![Código de guardado en SQLite](docs/screenshots/codigo.png)

Guarda un nombre y un apellido de prueba. Anota el ID que aparece, cierra la aplicación y vuelve a consultar ese ID. El registro debe conservarse en SQLite. Abre Listado para comprobar el orden por apellido.

- Escribe Nombre y Apellido y pulsa Guardar. El ID se genera automáticamente; Guardar siempre crea una persona nueva.
- Escribe un ID y pulsa Consultar para recuperar una persona.
- Con el ID y los datos completados, pulsa Modificar.
- Para borrar, escribe el ID y pulsa Eliminar. La eliminación es inmediata.
- Listado muestra todas las personas. Regresar vuelve al formulario.
- Limpiar vacía el formulario sin borrar registros.

## Funcionalidad

- [x] Guardar y consultar una persona por ID. [Commit](https://github.com/brichang625/Android-Studio-phone/commit/7b21329c8bdbe1c12e80617f4227573e83c8cadc)
- [x] Modificar o eliminar el registro seleccionado. [Commit](https://github.com/brichang625/Android-Studio-phone/commit/7b21329c8bdbe1c12e80617f4227573e83c8cadc)
- [x] Listar las personas por apellido. [Commit](https://github.com/brichang625/Android-Studio-phone/commit/7b21329c8bdbe1c12e80617f4227573e83c8cadc)

## Tecnologías

`Java 17` | `Android SDK 36` | `XML` | `SQLite` | `Gradle`

## Ejecución

1. Clona el repositorio con `git clone https://github.com/brichang625/Android-Studio-phone.git`.
2. Abre la carpeta Android-Studio-phone en Android Studio y selecciona JDK 17 como Gradle JDK.
3. Instala Android SDK 36 y sincroniza Gradle.
4. Ejecuta la aplicación en un teléfono o emulador con Android 6.0 (API 23) o superior.

Para compilar desde la terminal usa `./gradlew assembleDebug` en macOS o Linux y `gradlew.bat assembleDebug` en Windows.

## Métricas de Progreso

| Indicador | Valor |
|---|---:|
| [Commits totales](https://github.com/brichang625/Android-Studio-phone/commits/main/) | 3 |
| [Issues](https://github.com/brichang625/Android-Studio-phone/issues?q=is%3Aissue) / [PRs fusionados](https://github.com/brichang625/Android-Studio-phone/pulls?q=is%3Apr+is%3Amerged) | 0 / 2 |
| Cobertura de pruebas | Sin medir |
| Última actualización | 2026-12-17 |

Rama `main`. Incluye la integración de esta documentación.

## Reflexión y Aprendizajes

- **Habilidades desarrolladas.** Aprendí a mantener los datos fuera de la pantalla para recuperarlos incluso después de cerrar la aplicación.

- **Qué funcionó bien.** Usar el ID como referencia distingue a personas con el mismo nombre. El listado por apellido facilita comprobar las modificaciones.

- **Qué se podría mejorar.** Añadiría una confirmación antes de eliminar y validaría las entradas vacías y los identificadores inexistentes en todas las operaciones.

- **Conceptos clave aplicados.** Persistencia local, claves primarias, ciclo de vida de actividades, eventos y operaciones CRUD.
