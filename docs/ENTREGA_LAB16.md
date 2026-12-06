# Guía de informe y demostración — Laboratorio 16

## Alcance verificado

El documento del laboratorio titula la práctica como pruebas de Jetpack Compose, pero el enlace proporcionado lleva al codelab oficial **Testing Basics**, un proyecto de tareas basado en Fragments, LiveData, ViewModel, Room y layouts XML. El proyecto oficial no contiene pantallas Compose; este trabajo completa el codelab enlazado y no afirma haber realizado pruebas Compose.

El repositorio local conserva el proyecto de inicio oficial. Se añadieron cinco casos para las estadísticas y dos para `TasksViewModel`. La prueba instrumentada que ya trae la plantilla verifica que la aplicación de prueba se ejecuta y que el `packageName` coincide; no es una prueba de flujo de interfaz. Los resultados registrados en esta ejecución fueron **7/7 pruebas unitarias aprobadas**, **1/1 instrumentada aprobada en Pixel_7 con Android 15** y `:app:assembleDebug` exitoso.

La captura [`lab16-home.png`](../lab16-home.png) se obtuvo del emulador Pixel_7 tras instalar e iniciar el proyecto. Las dos tareas visibles son datos de demostración precargados por la app oficial, no registros de una persona.

## Guion sugerido para el video

1. Presenta brevemente el objetivo: probar lógica y estado de una app Android de tareas.
2. Abre la app y muestra la lista de tareas; crea una tarea, abre su detalle y márcala completada. Muestra el filtro y la pantalla de estadísticas.
3. Enseña `StatisticsUtilsTest`: tareas activas, completadas, combinadas, lista vacía y entrada nula.
4. Enseña `TasksViewModelTest`: evento de crear una tarea y visibilidad del botón según el filtro.
5. Ejecuta `:app:testDebugUnitTest` y muestra el resultado verde y el total de 7 pruebas.
6. Ejecuta `:app:connectedDebugAndroidTest` o muestra su resultado exitoso con el dispositivo/emulador conectado; aclara que la prueba de plantilla comprueba el contexto de la app.
7. Cierra mostrando el README y el historial de commits descriptivos.

No presentes datos de ejemplo de la app como registros de una persona real. Si el video exige una duración concreta, sigue la indicada por el docente.

## Capturas para el informe

| Nombre | Pantalla y pasos | Qué debe verse | Criterio que evidencia | Prioridad |
|---|---|---|---|---|
| `01_lista_tareas.png` | Ejecuta la app y deja abierta la lista principal. | Interfaz To-do Notes cargada. | Proyecto base operativo. | Imprescindible |
| `02_crear_tarea.png` | Pulsa agregar, completa título y descripción y guarda. | La tarea nueva en la lista. | Uso funcional de la app base. | Recomendable |
| `03_detalle_y_estado.png` | Abre la tarea y cambia su estado a completada. | Detalle y control de completado. | Demostración guiada del proyecto. | Recomendable |
| `04_estadisticas.png` | Abre Statistics desde el menú lateral. | Porcentajes de activas/completadas tras cambiar estados. | Contexto de la lógica probada. | Recomendable |
| `05_pruebas_unitarias.png` | Ejecuta `:app:testDebugUnitTest` en Android Studio o terminal. | `BUILD SUCCESSFUL` y resumen de 7 pruebas sin fallos. | Ejercicios y pruebas unitarias. | Imprescindible |
| `06_prueba_instrumentada.png` | Con Pixel_7 iniciado, ejecuta `:app:connectedDebugAndroidTest`. | Resultado exitoso y el dispositivo seleccionado. | Ejecución en Android. | Imprescindible |
| `07_commits.png` | Abre el historial de Git o `git log --oneline`. | Commits reales con mensajes descriptivos. | Organización del trabajo con Git. | Recomendable |

Guarda las capturas del emulador con los datos de ejemplo claramente identificados como datos de demostración, y evita que aparezcan notificaciones o información personal.

## Borradores editables para las preguntas de observación

Personaliza estas respuestas para que reflejen tu experiencia y el uso real que hiciste de herramientas de IA. No las presentes como una vivencia propia sin revisarlas.

### 1. Parte más desafiante

> La parte más desafiante fue comprobar correctamente los casos límite de las estadísticas. La función recibía una lista de tareas y debía calcular porcentajes, pero también había que decidir qué resultado devolver cuando la lista estaba vacía o no se había podido obtener. Añadí pruebas para una lista nula y una lista vacía, además de los casos de tareas activas, completadas y combinadas. Luego ajusté la función para devolver 0 % en ambas categorías cuando no hay datos. Así las pruebas documentan el comportamiento esperado y evitan una división inválida.

### 2. Uso de inteligencia artificial

> Utilicé una herramienta de IA como apoyo para revisar las instrucciones del laboratorio, contrastar el enlace con el proyecto de inicio y organizar la implementación y las verificaciones. Revisé el código y ejecuté las pruebas localmente; la IA no sustituyó la ejecución ni inventó sus resultados. Antes de entregar, añadiré qué sugerencias concretas utilicé y qué cambios realicé personalmente.

## Consideraciones para GitHub

- El proyecto tiene `.gitignore` que excluye `.idea`, `*.iml`, `local.properties`, `build/` y `.gradle/`.
- Revisa `git status` y el contenido staged antes de publicar; no subas rutas locales, cachés ni credenciales.
- El proyecto base pertenece al repositorio oficial y conserva el archivo `LICENSE` Apache 2.0.
- El repositorio local apunta al remoto oficial de Google. Para entregar en GitHub, publica una copia o repositorio bajo la cuenta indicada por el docente; no hagas push a un remoto que no sea tuyo.
