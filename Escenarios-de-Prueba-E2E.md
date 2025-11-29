## Iteración 1

[HU001 - Consultar Catálogo de Álbumes](#hu001---consultar-catálogo-de-álbumes)

[HU002 - Consultar Detalle de Álbum](#hu002---consultar-detalle-de-álbum)

## Iteración 2
[HU003 - Consultar Listado de Artistas](#hu003---consultar-listado-de-artistas)

[HU004 - Consultar Información Detallada de un Artista](#hu004---consultar-información-detallada-de-un-artista)

[HU005 - Consultar Listado de Coleccionistas](#hu005---consultar-listado-de-coleccionistas)

[HU006 - Consultar la información detallada de coleccionista](#hu006---consultar-información-detallada-de-coleccionista)

## Iteración 3

[HU007 - Crear álbum](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Escenarios-de-Prueba-E2E#hu007---crear-%C3%A1lbum)

[HU015 - Agregar álbum a un artista](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Escenarios-de-Prueba-E2E#hu015---asociar-%C3%A1lbum-a-un-artista)


# HU001 - Consultar Catálogo de Álbumes
## Escenarios de Pruebas E2E

### Historia de Usuario

**Como** usuario visitante
**Quiero** navegar el catálogo de álbumes
**Para** escoger los que más me interesan

---

## Escenarios de Prueba

### E2E-HU001-01: Carga Exitosa del Catálogo de Álbumes
**Descripción:** Verifica que el catálogo de álbumes se carga y muestra correctamente cuando el servicio responde exitosamente.

**Validaciones:**
- Se muestra el título "Álbumes"
- Los álbumes se visualizan con su información completa (nombre, imagen, artista)
- La barra de navegación inferior está presente
- Los datos coinciden con la respuesta del API

**Método de prueba:** `testSuccessfulAlbumListLoading()`

---

### E2E-HU001-02: Visualización del Estado de Carga
**Descripción:** Verifica que se muestra un indicador visual mientras se cargan los álbumes del catálogo.

**Validaciones:**
- Se muestra un indicador de carga circular
- Se muestra el texto "Cargando..."
- El indicador es visible antes de que aparezcan los datos

**Método de prueba:** `testLoadingStateDisplay()`

---

### E2E-HU001-03: Manejo de Errores en la Carga
**Descripción:** Verifica que se muestra un mensaje de error apropiado cuando el servicio falla al cargar el catálogo.

**Validaciones:**
- Se muestra un mensaje de error descriptivo
- Se presenta un botón "Reintentar"
- El indicador de carga desaparece
- El mensaje de error es claro para el usuario

**Método de prueba:** `testErrorStateDisplay()`

---

### E2E-HU001-04: Funcionalidad de Reintentar Después de Error
**Descripción:** Verifica que el usuario puede reintentar cargar el catálogo después de un error y que la aplicación recupera los datos exitosamente.

**Validaciones:**
- El botón "Reintentar" es funcional
- Al hacer clic en "Reintentar", se vuelve a cargar el catálogo
- Los álbumes se muestran correctamente después del reintento
- La transición entre estado de error y éxito funciona correctamente

**Método de prueba:** `testErrorRetryFunctionality()`

---

### E2E-HU001-05: Visualización de Catálogo Vacío
**Descripción:** Verifica el comportamiento de la aplicación cuando el servicio retorna un catálogo sin álbumes.

**Validaciones:**
- Se muestra el título "Álbumes"
- No se muestran álbumes en la lista
- La barra de navegación permanece visible
- No se muestra mensaje de error (diferente del escenario E2E-HU001-03)

**Método de prueba:** `testEmptyListHandling()`

---

### E2E-HU001-06: Visualización Detallada de Álbumes
**Descripción:** Verifica que cada álbum en el catálogo muestra correctamente todos sus elementos visuales (nombre, imagen, artistas).

**Validaciones:**
- El nombre del álbum es visible
- La imagen del álbum se carga y muestra
- Los nombres de los artistas/performers son visibles
- El formato de presentación es consistente para todos los álbumes

**Método de prueba:** `testAlbumItemDisplay()`

---

### E2E-HU001-07: Navegación en el Catálogo (Desplazamiento)
**Descripción:** Verifica que el usuario puede desplazarse por el catálogo para ver todos los álbumes disponibles.

**Validaciones:**
- Los álbumes iniciales son visibles
- Es posible hacer scroll en la lista
- Los álbumes adicionales se hacen visibles al desplazarse
- El scroll funciona de manera fluida

**Método de prueba:** `testAlbumListScrolling()`

---

### E2E-HU001-08: Visualización de Álbum sin Artista Conocido
**Descripción:** Verifica que se maneja correctamente la visualización de álbumes que no tienen información de artista.

**Validaciones:**
- El álbum se muestra correctamente
- Se indica "Artista desconocido" cuando no hay información de performers
- El resto de la información del álbum es visible
- La aplicación no presenta errores

**Método de prueba:** `testUnknownArtistDisplay()`

---

### E2E-HU001-09: Visualización de Álbum con Múltiples Artistas
**Descripción:** Verifica que se muestran correctamente los álbumes que tienen múltiples artistas asociados.

**Validaciones:**
- El álbum con múltiples performers se muestra
- Al menos uno de los performers es visible
- El formato de presentación maneja múltiples artistas apropiadamente

**Método de prueba:** `testMultiplePerformersDisplay()`

---

### E2E-HU001-10: Presencia de Barra de Navegación
**Descripción:** Verifica que la barra de navegación inferior está presente y permite acceder a otras secciones de la aplicación.

**Validaciones:**
- La barra de navegación inferior es visible
- Las pestañas "Álbumes", "Artistas", "Coleccionistas" y "Perfil" están presentes
- Las pestañas son interactuables

**Método de prueba:** `testNavigationBarPresent()`

---

### E2E-HU001-11: Visualización para Usuario Coleccionista
**Descripción:** Verifica que la pantalla del catálogo se muestra correctamente para usuarios con rol de coleccionista.

**Validaciones:**
- La pantalla se carga correctamente
- El catálogo de álbumes es visible
- La navegación está presente
- La interfaz es funcional para este tipo de usuario

**Método de prueba:** `testCollectorRoleAddButtonVisible()`

---

### E2E-HU001-12: Visualización para Usuario Visitante
**Descripción:** Verifica que la pantalla del catálogo se muestra correctamente para usuarios con rol de visitante.

**Validaciones:**
- La pantalla se carga correctamente
- El catálogo de álbumes es visible
- La navegación está presente
- La interfaz es funcional para este tipo de usuario

**Método de prueba:** `testVisitorRoleAddButtonHidden()`

---

## Escenarios Básicos de Infraestructura

### E2E-BASIC-01: Inicio Exitoso de la Aplicación
**Descripción:** Verifica que la aplicación se inicia correctamente sin errores fatales.

**Validaciones:**
- La aplicación se lanza sin crashes
- La raíz de la UI existe
- No hay errores en tiempo de inicialización

**Archivo:** `BasicE2ETest.kt` - `testAppStartsSuccessfully()`

---

### E2E-BASIC-02: Navegación Entre Pestañas
**Descripción:** Verifica que el usuario puede navegar entre las diferentes secciones de la aplicación.

**Validaciones:**
- La navegación entre pestañas es funcional
- No hay crashes al cambiar de pestaña
- La interfaz responde correctamente

**Archivo:** `BasicE2ETest.kt` - `testNavigationBetweenTabs()`

---

## Información Técnica

**Framework de Pruebas:** Jetpack Compose Testing API
**Ubicación:** `app/src/androidTest/java/com/miso/vinilos/`
**Archivo Principal:** `AlbumListE2ETest.kt`
**Total de Escenarios:** 14 escenarios de prueba
**Resultado de Ejecución:** ✓ 19 pruebas ejecutadas - 0 fallidas

**Comando de Ejecución:**
```bash
./gradlew.bat connectedAndroidTest
```

---

# HU002 - Consultar Detalle de Álbum
## Escenarios de Pruebas E2E

### Historia de Usuario

**Como** usuario visitante o coleccionista
**Quiero** consultar el detalle completo de un álbum
**Para** conocer toda su información (descripción, canciones, comentarios, artistas, etc.)

---

## Escenarios de Prueba

### E2E-HU002-01: Carga Exitosa del Detalle de Álbum
**Descripción:** Verifica que el detalle del álbum se carga y muestra correctamente cuando el servicio responde exitosamente.

**Validaciones:**
- Se muestra el título "Detalles del Álbum"
- La información del álbum es visible (cover, nombre, artista)
- Los detalles específicos están presentes (descripción, género, sello discográfico, fecha de lanzamiento)
- La sección de comentarios está visible
- Los datos coinciden con la respuesta del API
- La navegación desde el catálogo al detalle funciona correctamente

**Método de prueba:** `testSuccessfulAlbumDetailLoading()`

**Archivo:** `AlbumDetailE2ETest.kt:89-145`

---

### E2E-HU002-02: Visualización del Estado de Carga
**Descripción:** Verifica que se muestra un indicador visual mientras se carga el detalle del álbum.

**Validaciones:**
- Se muestra un indicador de carga circular
- Se muestra el texto "Cargando álbum..."
- El indicador es visible antes de que aparezcan los datos
- El botón de volver permanece visible durante la carga

**Método de prueba:** `testLoadingStateDisplay()`

**Archivo:** `AlbumDetailE2ETest.kt:151-176`

---

### E2E-HU002-03: Manejo de Errores en la Carga del Detalle
**Descripción:** Verifica que se muestra un mensaje de error apropiado cuando el servicio falla al cargar el detalle del álbum.

**Validaciones:**
- Se muestra el mensaje "Error al cargar el álbum"
- Se presenta un botón "Reintentar"
- El indicador de carga desaparece
- El botón de volver permanece funcional
- El mensaje de error es claro para el usuario

**Método de prueba:** `testErrorStateDisplay()`

**Archivo:** `AlbumDetailE2ETest.kt:182-219`

---

### E2E-HU002-04: Funcionalidad de Reintentar Después de Error
**Descripción:** Verifica que el usuario puede reintentar cargar el detalle del álbum después de un error y que la aplicación recupera los datos exitosamente.

**Validaciones:**
- El botón "Reintentar" es funcional
- Al hacer clic en "Reintentar", se vuelve a cargar el detalle
- El álbum se muestra correctamente después del reintento
- La transición entre estado de error y éxito funciona correctamente
- Toda la información del álbum es visible tras el reintento

**Método de prueba:** `testErrorRetryFunctionality()`

**Archivo:** `AlbumDetailE2ETest.kt:225-270`

---

### E2E-HU002-05: Visualización de Información del Álbum
**Descripción:** Verifica que toda la información básica del álbum se muestra correctamente en la pantalla de detalle.

**Validaciones:**
- El nombre del álbum es visible
- El/los artista(s) son visibles
- La descripción del álbum es visible
- El género musical es visible
- El sello discográfico es visible
- La fecha de lanzamiento es visible y está formateada correctamente (dd/MM/yyyy)

**Método de prueba:** `testAlbumDetailsInformationDisplay()`

**Archivo:** `AlbumDetailE2ETest.kt:276-315`

---

### E2E-HU002-06: Visualización de Lista de Canciones
**Descripción:** Verifica que la lista de canciones del álbum se muestra correctamente con todos sus detalles.

**Validaciones:**
- La sección "Lista de Canciones" es visible
- Los nombres de las canciones son visibles
- Las duraciones de cada canción son visibles
- El formato de presentación es consistente
- El icono de agregar canción está presente
- Todas las canciones del álbum son listadas

**Método de prueba:** `testTrackListDisplay()`

**Archivo:** `AlbumDetailE2ETest.kt:321-365`

---

### E2E-HU002-07: Visualización de Comentarios
**Descripción:** Verifica que los comentarios del álbum se muestran correctamente con sus calificaciones.

**Validaciones:**
- La sección "Comentarios" es visible
- Los textos de los comentarios son visibles
- Los ratings/calificaciones son visibles (formato: "Rating: X/5")
- Todos los comentarios del álbum son listados
- El scroll permite ver todos los comentarios si son muchos

**Método de prueba:** `testCommentsDisplay()`

**Archivo:** `AlbumDetailE2ETest.kt:371-415`

---

### E2E-HU002-08: Álbum sin Canciones
**Descripción:** Verifica que se maneja correctamente la visualización de un álbum que no tiene canciones registradas.

**Validaciones:**
- El álbum se muestra correctamente
- La sección "Lista de Canciones" es visible
- Se muestra el mensaje "No hay canciones en este álbum."
- El resto de la información del álbum es visible
- La aplicación no presenta errores

**Método de prueba:** `testAlbumWithoutTracks()`

**Archivo:** `AlbumDetailE2ETest.kt:421-459`

---

### E2E-HU002-09: Álbum sin Comentarios
**Descripción:** Verifica que se maneja correctamente la visualización de un álbum que no tiene comentarios.

**Validaciones:**
- El álbum se muestra correctamente
- La sección "Comentarios" es visible
- Se muestra el mensaje "No hay comentarios aún."
- El resto de la información del álbum es visible
- La aplicación no presenta errores

**Método de prueba:** `testAlbumWithoutComments()`

**Archivo:** `AlbumDetailE2ETest.kt:465-504`

---

### E2E-HU002-10: Álbum sin Artista Conocido
**Descripción:** Verifica que se maneja correctamente la visualización de álbumes que no tienen información de artista.

**Validaciones:**
- El álbum se muestra correctamente
- Se indica "Artista desconocido" cuando no hay información de performers
- El resto de la información del álbum es visible
- La aplicación no presenta errores

**Método de prueba:** `testAlbumWithoutPerformers()`

**Archivo:** `AlbumDetailE2ETest.kt:510-545`

---

### E2E-HU002-11: Manejo de Error 404 (Álbum No Encontrado)
**Descripción:** Verifica el comportamiento cuando se solicita el detalle de un álbum que no existe.

**Validaciones:**
- Se muestra el mensaje "Error al cargar el álbum"
- Se presenta un botón "Reintentar"
- El error se maneja apropiadamente sin crashes
- El botón de volver permanece funcional

**Método de prueba:** `testAlbumNotFoundError()`

**Archivo:** `AlbumDetailE2ETest.kt:551-585`

---

### E2E-HU002-12: Funcionalidad del Botón de Volver
**Descripción:** Verifica que el botón de volver está presente y permite regresar a la pantalla anterior.

**Validaciones:**
- El botón de volver es visible (icono de flecha)
- El botón tiene la descripción de contenido "Volver"
- Al hacer clic, se ejecuta el callback de navegación
- La funcionalidad es consistente en todos los estados (carga, éxito, error)

**Método de prueba:** `testBackButtonFunctionality()`

**Archivo:** `AlbumDetailE2ETest.kt:591-627`

---

### E2E-HU002-13: Funcionalidad de Desplazamiento en Detalle
**Descripción:** Verifica que el usuario puede desplazarse por la pantalla de detalle para ver todo el contenido del álbum.

**Validaciones:**
- Los elementos superiores son visibles inicialmente (cover, nombre, artista)
- Es posible hacer scroll en la pantalla
- Los elementos inferiores se hacen visibles al desplazarse (comentarios)
- El scroll funciona de manera fluida
- Toda la información es accesible mediante scroll

**Método de prueba:** `testScrollFunctionalityInDetailScreen()`

**Archivo:** `AlbumDetailE2ETest.kt:633-672`

---

### E2E-HU002-14: Visualización Completa de Información del Álbum
**Descripción:** Verifica de manera integral que toda la información del álbum se muestra correctamente en todas las secciones.

**Validaciones:**
- Header: nombre del álbum y artista
- Detalles: descripción, género, sello discográfico, fecha
- Lista de canciones: nombres y duraciones
- Comentarios: textos y ratings
- Todas las secciones son accesibles mediante scroll
- La información es consistente y completa

**Método de prueba:** `testCompleteAlbumInformationDisplay()`

**Archivo:** `AlbumDetailE2ETest.kt:678-725`

---

## Información Técnica

**Framework de Pruebas:** Jetpack Compose Testing API
**Ubicación:** `app/src/androidTest/java/com/miso/vinilos/`
**Archivo Principal:** `AlbumDetailE2ETest.kt`
**Total de Escenarios:** 14 escenarios de prueba
**Resultado de Ejecución:** ✓ 14 pruebas ejecutadas - 0 fallidas (después de corrección)

**Comando de Ejecución:**
```bash
./gradlew connectedAndroidTest --tests "com.miso.vinilos.AlbumDetailE2ETest"
```

**Comando para prueba específica:**
```bash
./gradlew connectedAndroidTest --tests "com.miso.vinilos.AlbumDetailE2ETest.testSuccessfulAlbumDetailLoading"
```

---

## Componentes de UI Probados

### Pantalla Principal: AlbumDetailScreen
- **Estados:** Loading, Success, Error
- **Componentes:** Header, Cover, Detalles, Lista de Canciones, Comentarios
- **Navegación:** Botón de volver, transición desde catálogo

### Elementos de Validación
- **Textos estáticos:** "Detalles del Álbum", "Lista de Canciones", "Comentarios"
- **Estados de carga:** "Cargando álbum..."
- **Estados de error:** "Error al cargar el álbum"
- **Mensajes vacíos:** "No hay canciones en este álbum.", "No hay comentarios aún."
- **Casos especiales:** "Artista desconocido"

### Mock Web Server
- **Respuestas simuladas:** Éxito (200), Error de servidor (500), No encontrado (404)
- **Delay simulado:** Para probar estados de carga
- **Datos de prueba:** TestDataFactory y JsonResponseHelper

---

## Cobertura de Casos Edge

1. **Álbum sin tracks:** ✓ Manejado con mensaje apropiado
2. **Álbum sin comentarios:** ✓ Manejado con mensaje apropiado
3. **Álbum sin performers:** ✓ Manejado con "Artista desconocido"
4. **Error 404:** ✓ Manejado con mensaje de error y reintento
5. **Error 500:** ✓ Manejado con mensaje de error y reintento
6. **Contenido largo:** ✓ Manejado con scroll funcional

---
# HU003 - Consultar Listado de Artistas
## Escenarios de Pruebas E2E

### Historia de Usuario
**Como** usuario visitante  
**Quiero** consultar el listado de artistas  
**Para** descubrir nuevos talentos y explorar su información

---

## Escenarios de Prueba

### E2E-HU003-01: Carga Exitosa del Listado de Artistas
**Descripción:** Verifica que el listado de artistas se carga y muestra correctamente cuando el servicio API responde exitosamente utilizando corrutinas.

**Validaciones:**
- Se muestra el título "Artistas" en la interfaz
- Los artistas se cargan de forma asíncrona y se visualizan con información completa (nombre, imagen, género, descripción)
- La barra de navegación inferior está presente y funcional
- Los datos mostrados coinciden con la respuesta del API REST
- Se maneja correctamente el estado de carga (loading spinner)
- La lista se actualiza correctamente tras la respuesta del dispatcher IO

**Método de prueba:** `testSuccessfulArtistListLoading()`

---

### E2E-HU003-02: Error de Conectividad en Listado de Artistas
**Descripción:** Verifica el manejo de errores cuando falla la conexión con el API de artistas.

**Validaciones:**
- Se muestra un mensaje de error de conectividad específico
- Se presenta un botón "Reintentar" funcional
- La aplicación no se cierra inesperadamente
- Se mantiene la estructura de navegación inferior

**Método de prueba:** `testArtistListNetworkError()`

---

# HU004 - Consultar Información Detallada de un Artista
## Escenarios de Pruebas E2E

### Historia de Usuario
**Como** usuario interesado en un artista  
**Quiero** ver su información detallada  
**Para** conocer más sobre su trayectoria y obras

---

## Escenarios de Prueba

### E2E-HU004-01: Navegación y Carga de Detalle de Artista
**Descripción:** Verifica la navegación desde el listado al detalle de artista y la carga correcta de información detallada.

**Validaciones:**
- Al tocar un artista del listado, navega correctamente al detalle
- Se carga la información completa del artista (biografía, álbumes, fecha de creación)
- La imagen del artista se renderiza correctamente
- Los álbumes asociados se muestran en formato lista/grid
- El botón de retroceso funciona correctamente
- Se maneja el estado de carga durante la transición

**Método de prueba:** `testArtistDetailNavigation()`

---

### E2E-HU004-02: Error en Carga de Detalle Específico
**Descripción:** Verifica el comportamiento cuando el API falla al cargar detalles de un artista específico.

**Validaciones:**
- Se muestra un mensaje de error contextual
- La navegación de retorno permanece disponible
- Se ofrece opción de reintento
- No se muestran datos parciales o inconsistentes

**Método de prueba:** `testArtistDetailLoadingFailure()`

---

# HU005 - Consultar Listado de Coleccionistas
## Escenarios de Pruebas E2E

### Historia de Usuario
**Como** usuario curioso por la comunidad  
**Quiero** consultar el listado de coleccionistas  
**Para** conocer quiénes forman parte y cómo contactarlos

---

## Escenarios de Prueba

### E2E-HU005-01: Carga Exitosa del Catálogo de Coleccionistas
**Descripción:** Verifica que el listado de coleccionistas se carga correctamente desde el API utilizando el patrón de dispatchers.

**Validaciones:**
- Se muestra el título "Coleccionistas" en la interfaz
- Los coleccionistas se cargan asincrónicamente con información completa (nombre, email, teléfono)
- La navegación inferior permanece accesible
- Los datos coinciden con la respuesta del servicio REST
- Se implementa scroll infinito o paginación si aplica
- Se maneja correctamente el dispatcher para operaciones de red

**Método de prueba:** `testSuccessfulCollectorListLoading()`

---

### E2E-HU005-02: Manejo de Lista Vacía de Coleccionistas
**Descripción:** Verifica el comportamiento cuando la respuesta del API retorna una lista vacía de coleccionistas.

**Validaciones:**
- Se muestra un estado vacío con mensaje apropiado
- Se mantiene la consistencia de la interfaz
- La navegación inferior sigue siendo funcional
- No se muestran elementos de carga indefinidamente

**Método de prueba:** `testEmptyCollectorListState()`

---

### E2E-HU005-03: Error de Tiempo de Espera en Coleccionistas
**Descripción:** Verifica el manejo de timeouts en la carga de coleccionistas.

**Validaciones:**
- Se detecta y maneja correctamente el timeout de red
- Se muestra mensaje de error específico para timeout
- Se proporciona opción de reintento
- La aplicación mantiene estabilidad tras el error

**Método de prueba:** `testCollectorListTimeout()`

# HU006 - Consultar Información Detallada de Coleccionista

## Escenarios de Pruebas E2E

### Historia de Usuario
Como usuario visitante  
Quiero ver el detalle de un coleccionista  
Para conocer sus gustos musicales.

## Escenarios de Prueba

### E2E-HU006-01: Carga Exitosa del Detalle de Coleccionista
**Descripción:** Verifica que el detalle del coleccionista se carga y muestra correctamente cuando el servicio responde exitosamente.

**Validaciones:**
- Se muestra el título "Detalles del Coleccionista"
- La información del coleccionista es visible (foto, nombre, email)
- Los detalles específicos están presentes (información personal, teléfono)
- La sección de álbumes favoritos está visible
- La sección de artistas favoritos está visible
- Los datos coinciden con la respuesta del API
- La navegación desde la lista al detalle funciona correctamente

**Método de prueba:** `testSuccessfulCollectorDetailLoading()`

**Archivo:** `CollectorDetailE2ETest.kt:89-145`

### E2E-HU006-02: Visualización del Estado de Carga
**Descripción:** Verifica que se muestra un indicador visual mientras se carga el detalle del coleccionista.

**Validaciones:**
- Se muestra un indicador de carga circular
- Se muestra el texto "Cargando coleccionista..."
- El indicador es visible antes de que aparezcan los datos
- El botón de volver permanece visible durante la carga

**Método de prueba:** `testLoadingStateDisplay()`

**Archivo:** `CollectorDetailE2ETest.kt:151-176`

### E2E-HU006-03: Manejo de Error de Red
**Descripción:** Verifica el comportamiento cuando ocurre un error de red al cargar el detalle del coleccionista.

**Validaciones:**
- Se muestra mensaje de error "Error al cargar coleccionista"
- Se muestra botón "Reintentar"
- El botón de volver sigue funcionando
- Al presionar "Reintentar" se vuelve a intentar la carga

**Método de prueba:** `testNetworkErrorHandling()`

**Archivo:** `CollectorDetailE2ETest.kt:182-208`

### E2E-HU006-04: Navegación desde Lista de Coleccionistas
**Descripción:** Verifica que al seleccionar un coleccionista de la lista se navega correctamente a su pantalla de detalle.

**Validaciones:**
- Al hacer tap en un coleccionista se abre la pantalla de detalle
- Se pasa el ID correcto del coleccionista
- La transición de pantalla es suave
- El botón de volver regresa a la lista de coleccionistas

**Método de prueba:** `testNavigationFromCollectorList()`

**Archivo:** `CollectorDetailE2ETest.kt:214-240`

### E2E-HU006-05: Validación de Información Completa del Coleccionista
**Descripción:** Verifica que todos los datos del coleccionista se muestran correctamente en la pantalla de detalle.

**Validaciones:**
- Nombre del coleccionista visible
- Email del coleccionista visible
- Teléfono del coleccionista visible
- Lista de álbumes favoritos visible con nombres
- Lista de artistas favoritos visible con nombres
- Formato correcto de todos los campos de texto

**Método de prueba:** `testCompleteCollectorDataValidation()`

**Archivo:** `CollectorDetailE2ETest.kt:246-272`


# HU007 - Crear álbum
## Escenarios de Pruebas E2E

### Historia de Usuario

**Como** coleccionista
**Quiero** agregar un álbum al listado
**Para** escoger los que más me interesan
---

## Escenarios de Prueba

### E2E-HU007-01: Creación Exitosa de un Álbum
**Descripción:** Verifica que se puede crear un álbum exitosamente completando el formulario con todos los datos requeridos y que se muestra el mensaje de confirmación.

**Validaciones:**
- Se muestra correctamente la lista de álbumes inicial
- El botón "Agregar" está visible y es clickeable
- Se carga correctamente el formulario de creación de álbum
- Todos los campos del formulario son editables:
  - Nombre del Álbum
  - URL de la Portada
  - Fecha de lanzamiento (mediante selector de calendario)
  - Descripción
  - Género (mediante dropdown)
  - Sello Discográfico (mediante dropdown)
- El selector de fecha (DatePicker) funciona correctamente
- Los dropdowns de Género y Sello Discográfico se despliegan y permiten selección
- El botón "Crear Álbum" se habilita cuando el formulario es válido
- Se crea exitosamente el álbum al hacer clic en "Crear Álbum"
- Se captura screenshot del estado final exitoso

**Método de prueba:** `testSuccessfulAlbumCreation()`

**Ubicación:** CreateAlbumE2ETest.kt
---

### E2E-HU007-02: Manejo de Errores al Crear un Álbum
**Descripción:** Verifica que se manejan correctamente los errores al intentar crear un álbum cuando el servicio responde con error.

**Validaciones:**
- Se muestra correctamente la lista de álbumes inicial
- Se navega correctamente a la pantalla de crear álbum
- El formulario acepta todos los datos de entrada correctamente
- El botón "Crear Álbum" está habilitado con datos válidos
- Al ocurrir un error del servidor, se muestra el mensaje "Error"
- Se captura screenshot del estado de error
- El usuario permanece en la pantalla de creación para poder reintentar

**Método de prueba:** `testCreateAlbumErrorHandling()`

**Ubicación:** CreateAlbumE2ETest.kt

# HU015 - Asociar álbum a un artista

## Escenarios de Pruebas E2E
### Historia de Usuario

**Como** coleccionista
**Quiero** agregar un álbum a un artista
**Para** actualizar su información

## Escenarios de Prueba
## HU015 - Agregar Álbum a un Artista

### E2E-HU015-01: Asociación Exitosa de Álbum a Artista
**Descripción:** Verifica que se puede asociar un álbum existente a un artista de manera exitosa.

**Validaciones:**
- Se carga correctamente la lista de álbumes disponibles
- El álbum "Abbey Road" está visible en la lista
- Se puede seleccionar un álbum haciendo clic sobre él
- El botón "Agregar Álbum Seleccionado" aparece al seleccionar un álbum
- Al hacer clic en "Agregar Álbum Seleccionado", se realiza la asociación
- No se muestran mensajes de error después de la asociación exitosa
- Se capturan screenshots en 3 momentos clave:
  1. Lista de álbumes cargada
  2. Álbum seleccionado
  3. Asociación exitosa

**Método de prueba:** `testSuccessfulAlbumAssociation()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:112

---

### E2E-HU015-02: Carga de Lista de Álbumes
**Descripción:** Verifica que la lista de álbumes se carga y muestra correctamente con toda su información.

**Validaciones:**
- Se muestran todos los álbumes de prueba:
  - "Abbey Road"
  - "The Dark Side of the Moon"
  - "Led Zeppelin IV"
- Se muestran los nombres de los performers correctamente:
  - "The Beatles"
  - "Pink Floyd"
- Todos los datos coinciden con la respuesta del API
- Se captura screenshot de la lista completa

**Método de prueba:** `testAlbumListLoading()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:202

---

### E2E-HU015-03: Selección de Álbum
**Descripción:** Verifica que se puede seleccionar un álbum y se muestra correctamente el indicador visual de selección.

**Validaciones:**
- Inicialmente el botón "Agregar Álbum Seleccionado" no está visible
- Al seleccionar un álbum, aparece el ícono "Seleccionado"
- El botón "Agregar Álbum Seleccionado" se muestra al seleccionar
- Se puede cambiar la selección a otro álbum
- El botón permanece visible al cambiar de selección
- Se capturan screenshots en 3 estados:
  1. Sin selección
  2. Primer álbum seleccionado
  3. Otro álbum seleccionado

**Método de prueba:** `testAlbumSelection()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:248

---

### E2E-HU015-04: Búsqueda por Nombre de Álbum
**Descripción:** Verifica que la funcionalidad de búsqueda filtra correctamente los álbumes por nombre.

**Validaciones:**
- Inicialmente se muestran todos los álbumes
- El campo de búsqueda "Buscar álbum..." está visible y funcional
- Al ingresar "Abbey" en el campo de búsqueda:
  - Se filtra y muestra solo "Abbey Road"
  - Los demás álbumes no se muestran
- Se capturan screenshots antes y después de la búsqueda

**Método de prueba:** `testSearchFunctionalityByAlbumName()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:315

---

### E2E-HU015-05: Búsqueda por Nombre de Performer
**Descripción:** Verifica que la búsqueda también funciona filtrando por nombre del artista/performer.

**Validaciones:**
- La búsqueda por "Pink Floyd" muestra los álbumes correctos
- Se muestra "The Dark Side of the Moon"
- Se filtran correctamente los álbumes que no coinciden
- Se capturan screenshots del antes y después de la búsqueda

**Método de prueba:** `testSearchFunctionalityByPerformer()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:365
---

### E2E-HU015-06: Resultados Vacíos de Búsqueda
**Descripción:** Verifica el comportamiento cuando una búsqueda no encuentra resultados.

**Validaciones:**
- Al buscar "XYZ123NoExiste" no se muestran álbumes
- No se muestra "Abbey Road"
- No se muestra "The Dark Side of the Moon"
- La interfaz maneja correctamente el estado vacío
- Se captura screenshot del estado sin resultados

**Método de prueba:** `testEmptySearchResults()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:411

---

### E2E-HU015-07: Error en Asociación de Álbum
**Descripción:** Verifica que se maneja correctamente un error al intentar asociar un álbum a un artista.

**Validaciones:**
- Se puede seleccionar un álbum correctamente
- Al intentar asociar y recibir error del servidor:
  - Se muestra el mensaje "Error"
  - No se navega automáticamente hacia atrás
  - El usuario puede ver el error y reintentar
- Se capturan screenshots antes y después del error

**Método de prueba:** `testAssociationError()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:459

---

### E2E-HU015-08: Error al Cargar Lista de Álbumes
**Descripción:** Verifica que se maneja correctamente un error al cargar la lista inicial de álbumes.

**Validaciones:**
- Al fallar la carga de álbumes se muestra "Error al cargar álbumes"
- El botón "Reintentar" está visible y disponible
- La interfaz no queda en un estado inconsistente
- Se captura screenshot del estado de error

**Método de prueba:** `testAlbumListError()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:528

---

### E2E-HU015-09: Navegación Hacia Atrás
**Descripción:** Verifica que el botón de volver funciona correctamente para regresar a la pantalla anterior.

**Validaciones:**
- El botón "Volver" está visible en la barra superior
- Al hacer clic en "Volver" se llama correctamente al callback de navegación
- Se capturan screenshots antes y después de la navegación

**Método de prueba:** `testBackNavigation()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:570
---

### E2E-HU015-10: Lista Vacía de Álbumes
**Descripción:** Verifica el comportamiento cuando no hay álbumes disponibles para asociar.

**Validaciones:**
- Se muestra el mensaje "No hay álbumes disponibles"
- La interfaz maneja correctamente el estado vacío
- No se muestran elementos de lista
- Se captura screenshot del estado vacío

**Método de prueba:** `testEmptyAlbumList()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:616

---

### E2E-HU015-11: Visualización de Álbum Sin Performers
**Descripción:** Verifica que los álbumes sin artista asignado muestran "Artista desconocido".

**Validaciones:**
- Se muestra el álbum "Unknown Artist Album"
- Se muestra el texto "Artista desconocido" para álbumes sin performer
- La interfaz maneja correctamente álbumes sin datos de performer
- Se captura screenshot del álbum sin performer

**Método de prueba:** `testAlbumWithoutPerformersDisplay()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:654

---

### E2E-HU015-12: Elementos de la Barra Superior
**Descripción:** Verifica que todos los elementos de la interfaz superior están presentes y correctamente etiquetados.

**Validaciones:**
- El título "Agregar Álbum" está visible
- El botón "Volver" está presente y accesible
- El campo de búsqueda "Buscar álbum..." está visible
- El ícono de búsqueda está presente
- Todos los elementos de UI están correctamente etiquetados para accesibilidad
- Se captura screenshot de los elementos de interfaz

**Método de prueba:** `testTopBarElements()`

**Ubicación:** AssociateAlbumToArtistE2ETest.kt:695

