# Laboratorio 16: pruebas en Android

Proyecto base oficial del codelab **Advanced Android in Kotlin 05.1: Testing Basics**, con los ejercicios de pruebas unitarias completados. La aplicación de ejemplo es **To-do Notes** y usa Fragments, ViewModel, LiveData, Room y vistas XML/Data Binding.

> **Nota sobre el documento del laboratorio:** el título menciona pruebas en Jetpack Compose, pero el enlace proporcionado por el docente abre un codelab antiguo de pruebas básicas que no usa Jetpack Compose. Se siguió el contenido del enlace oficial, sin convertir ni reemplazar el proyecto. Conviene confirmar con el docente si esperaba además otro codelab de Compose.

## Ejercicios implementados

- Pruebas de `getActiveAndCompletedStats` para tareas activas, completadas, combinadas, lista vacía y resultado nulo.
- Corrección del cálculo para que los casos vacío y nulo devuelvan 0 % sin dividir entre cero ni lanzar una excepción.
- Pruebas de `TasksViewModel` para el evento de crear una tarea y la visibilidad de la acción de agregar cuando se muestran todas las tareas.
- Utilidad `getOrAwaitValue` para observar LiveData con tiempo límite en pruebas JVM.

## Requisitos de compilación

- JDK 11. El wrapper del proyecto es Gradle 7.0.2 y no funciona con el JDK 21 disponible por defecto en algunas instalaciones recientes de Android Studio.
- Android SDK Platform 31 (compileSdk 31) y Android SDK Build-Tools.
- Android Studio con soporte para proyectos Android/Gradle.

En Android Studio, abre esta carpeta como proyecto y selecciona JDK 11 en **Settings → Build, Execution, Deployment → Build Tools → Gradle → Gradle JDK**. No guardes `local.properties` en Git; contiene la ruta local al SDK y ya está excluido por `.gitignore`.

## Ejecutar verificaciones

Desde la raíz del proyecto:

```powershell
./gradlew.bat :app:testDebugUnitTest
./gradlew.bat :app:connectedDebugAndroidTest
./gradlew.bat :app:assembleDebug
```

La prueba instrumentada requiere un emulador iniciado o un dispositivo Android conectado con depuración USB habilitada. Para esta entrega, las pruebas unitarias y la prueba instrumentada se ejecutaron correctamente; el detalle y la guía de evidencia están en [`docs/ENTREGA_LAB16.md`](docs/ENTREGA_LAB16.md).

## Codelab y proyecto base

- [Codelab oficial: Testing Basics](https://developer.android.com/codelabs/advanced-android-kotlin-training-testing-basics)
- [Repositorio oficial del proyecto](https://github.com/google-developer-training/advanced-android-testing)

El codelab está marcado como obsoleto por Android Developers. El código de partida se conserva bajo la licencia Apache 2.0 incluida en este repositorio.
