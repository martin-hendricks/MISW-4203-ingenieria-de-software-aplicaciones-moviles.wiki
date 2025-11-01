## Lista de escenarios de pruebas

Durante esta semana se ejecutaron pruebas de extremo a extremo (E2E) sobre las funcionalidades escogidas en la estrategia de pruebas. Estas pruebas automatizadas fueron implementadas con Espresso.

**Nota**: Para la visualización de las evidencias es necesario que se descargue el archivo ZIP adjunto y se extraiga su contenido en la carpeta de su preferencia, una vez realizado esto puede navegar hasta el archivo index.html para la visualización. 

| ID Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|--------------|---------------|-------------|---------------------|
| E2E-HU001-01 | Carga Exitosa del Catálogo de Álbumes | Verifica que el catálogo de álbumes se carga y muestra correctamente cuando el servicio responde exitosamente. Validaciones: título "Álbumes", información completa de álbumes, barra de navegación, coincidencia con API. |  |
| E2E-HU001-02 | Visualización del Estado de Carga | Verifica que se muestra un indicador visual (circular con texto "Cargando...") mientras se cargan los álbumes del catálogo. |  |
| E2E-HU001-03 | Manejo de Errores en la Carga | Verifica que se muestra mensaje de error descriptivo con botón "Reintentar" cuando el servicio falla al cargar el catálogo. |  |
| E2E-HU001-04 | Funcionalidad de Reintentar Después de Error | Verifica que el botón "Reintentar" permite recargar el catálogo exitosamente después de un error, con transición correcta entre estados. |  |
| E2E-HU001-05 | Visualización de Catálogo Vacío | Verifica el comportamiento cuando el servicio retorna un catálogo sin álbumes. Muestra título sin mensaje de error, mantiene navegación visible. |  |
| E2E-HU001-06 | Visualización Detallada de Álbumes | Verifica que cada álbum muestra correctamente nombre, imagen y artistas con formato consistente en todo el catálogo. |  |
| E2E-HU001-07 | Navegación en el Catálogo (Desplazamiento) | Verifica que el usuario puede desplazarse fluidamente por el catálogo para ver todos los álbumes disponibles mediante scroll. |  |
| E2E-HU001-08 | Visualización de Álbum sin Artista Conocido | Verifica el manejo correcto de álbumes sin información de artista, mostrando "Artista desconocido" sin presentar errores. |  |
| E2E-HU001-09 | Visualización de Álbum con Múltiples Artistas | Verifica que se muestran correctamente álbumes con múltiples artistas asociados, con formato apropiado para múltiples performers. |  |
| E2E-HU001-10 | Presencia de Barra de Navegación | Verifica que la barra de navegación inferior es visible e interactuable con pestañas: "Álbumes", "Artistas", "Coleccionistas" y "Perfil". |  |
| E2E-HU001-11 | Visualización para Usuario Coleccionista | Verifica que la pantalla del catálogo se carga y funciona correctamente para usuarios con rol de coleccionista, incluyendo navegación. |  |
| E2E-HU001-12 | Visualización para Usuario Visitante | Verifica que la pantalla del catálogo se carga y funciona correctamente para usuarios con rol de visitante, incluyendo navegación. |  |
| E2E-BASIC-01 | Inicio Exitoso de la Aplicación | Verifica que la aplicación se inicia correctamente sin crashes, con raíz de UI existente y sin errores en tiempo de inicialización. |  |
| E2E-BASIC-02 | Navegación Entre Pestañas | Verifica que el usuario puede navegar entre diferentes secciones sin crashes y con interfaz respondiendo correctamente. |  |
| E2E-HU002-01 | Carga Exitosa del Detalle de Álbum | Verifica que el detalle del álbum se carga completamente con título, cover, información específica (descripción, género, sello, fecha), comentarios y navegación funcional desde catálogo. |  |
| E2E-HU002-02 | Visualización del Estado de Carga en Detalle | Verifica indicador de carga circular con texto "Cargando álbum..." visible antes de mostrar datos, manteniendo botón de volver visible. |  |
| E2E-HU002-03 | Manejo de Errores en Carga del Detalle | Verifica mensaje "Error al cargar el álbum" con botón "Reintentar", desaparición de indicador de carga y botón de volver funcional. |  |
| E2E-HU002-04 | Reintentar Carga de Detalle Después de Error | Verifica funcionalidad del botón "Reintentar" para recargar detalle exitosamente con transición correcta entre estados error-éxito y toda la información visible. |  |
| E2E-HU002-05 | Visualización de Información del Álbum | Verifica que toda la información básica es visible: nombre, artistas, descripción, género, sello discográfico y fecha formateada (dd/MM/yyyy). |  |
| E2E-HU002-06 | Visualización de Lista de Canciones | Verifica sección "Lista de Canciones" con nombres, duraciones, formato consistente, icono de agregar y todas las canciones listadas. |  |
| E2E-HU002-07 | Visualización de Comentarios | Verifica sección "Comentarios" con textos, ratings (formato "Rating: X/5"), todos los comentarios listados y scroll funcional para múltiples comentarios. |  |
| E2E-HU002-08 | Álbum sin Canciones | Verifica manejo correcto de álbum sin canciones: sección visible con mensaje "No hay canciones en este álbum." sin errores. |  |
| E2E-HU002-09 | Álbum sin Comentarios | Verifica manejo correcto de álbum sin comentarios: sección visible con mensaje "No hay comentarios aún." sin errores. |  |
| E2E-HU002-10 | Álbum sin Artista en Detalle | Verifica manejo de álbumes sin artista en detalle, mostrando "Artista desconocido" con resto de información visible sin errores. |  |
| E2E-HU002-11 | Manejo de Error 404 (Álbum No Encontrado) | Verifica comportamiento ante álbum inexistente: mensaje de error, botón "Reintentar", manejo sin crashes y botón volver funcional. |  |
| E2E-HU002-12 | Funcionalidad del Botón de Volver | Verifica que el botón de volver (icono flecha) es visible con descripción "Volver", ejecuta callback de navegación y es consistente en todos los estados. |  |
| E2E-HU002-13 | Desplazamiento en Pantalla de Detalle | Verifica scroll fluido en detalle: elementos superiores visibles inicialmente, scroll funcional, elementos inferiores accesibles, toda información disponible. |  |
| E2E-HU002-14 | Visualización Completa de Información | Verifica integralmente todas las secciones: header (nombre, artista), detalles (descripción, género, sello, fecha), canciones, comentarios, accesibilidad por scroll e información consistente. |  |

## Incidencias detectadas

Durante la revisión de los resultados se identificaron dos incidencias relacionadas con problemas visuales, se pueden encontrar en la sección de issues del repositorio con la etiqueta de **bug**