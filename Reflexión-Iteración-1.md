# Reflexión Iteración 1

La primera iteración en un proyecto como este nunca se trata solo de entregar funcionalidad. Se trata de construir la plataforma sobre la cual se desarrollará el resto de la aplicación.

Aunque por motivos desconocidos tuvimos perdida de un miembro del equipo y tuvimos que reasignar tareas, nuestro equipo conformado por tres integrantes logró tres cosas fundamentales:

## 1. La Arquitectura MVVM.

Levantar el proyecto y organizar la arquitectura con MVVM (Model-View-ViewModel) fue la tarea más importante. Es el patrón recomendado por Google y se integra perfectamente con los componentes de Jetpack (como ViewModel, LiveData, Room y Retrofit).

Por qué fue clave: Aunque configurar MVVM al inicio requiere más trabajo (crear ViewModels, Repositorios, DAOs, etc.), establece una separación de conceptos limpia desde el día uno.

El beneficio: Ahora, cuando comience la Iteración 2 con 4 HUs nuevas, el equipo no tendrá que "adivinar" dónde poner la lógica de negocio, cómo manejar el estado de la UI o cómo acceder a la API REST. La estructura ya está lista. Evitamos de esta forma el caos de las "Massive Activities/Fragments".

## 2. HUs Estratégicas (Lectura Primero)

Desarrollamos 2 HUs. HU01 (Consultar catálogo de álbumes) y HU02 (Consultar la información detallada de un álbum).

Por qué fue clave: Estas dos historias de "consulta" (solo lectura) son perfectas para empezar. Nos obligaron como equipo a configurar toda el servicio de acceso y consulta de datos.

El beneficio que obtuvimos fue tener el flujo de datos más común de la aplicación ya construido y validado.

## 3. Pruebas de Espresso desde el Inicio

El hecho de que hayamos realizado pruebas de Espresso para estas 2 HUs es un indicador de madurez dentro del equipo.

Por qué fue clave: Las pruebas de UI validan toda la arquitectura MVVM de extremo a extremo. Demostramos que cuando un usuario hace clic en un ítem del catálogo (HU01), la navegación a HU02 funciona y que el ViewModel correcto se conectó al Repositorio y la UI se actualizó con los datos correctos.

## Conclusión

Esta Iteración 1 fue un éxito. El equipo no solo entregó 2 HUs, sino que construyó una base mantenible, escalable y, sobre todo, testeable siguiendo las mejores prácticas de Android (MVVM y Jetpack).

El trabajo pesado de arquitectura ya está hecho. Las próximas iteraciones serán más rápidas y limpias gracias a este esfuerzo inicial.