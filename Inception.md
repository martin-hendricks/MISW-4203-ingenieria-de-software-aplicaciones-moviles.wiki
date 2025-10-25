## Backlog
### **Tareas Fundamentales (Configuración inicial)**
### **[Project Repository](https://github.com/users/martin-hendricks/projects/3)
Estas tareas deben completarse antes de iniciar el desarrollo de las historias de usuario individuales.

- [ ] **T-01 [Proyecto]:** Crear el proyecto en Android Studio con soporte para Jetpack Compose.
- [ ] **T-02 [Dependencias]:** Configurar `build.gradle` con las librerías a usar.
- [ ] **T-03 [Arquitectura]:** Establecer la estructura de paquetes para MVVM (`view`, `viewmodel`, `data`, etc.).
- [ ] **T-04 [Red]:** Realizar la configuración inicial de la capa de red para conectar con la API con la URL Base.
- [ ] **T-05 [UI - Navegación]:** Implementar un `MainScreen` como vista principal que contenga el Tab bar menu.
- [ ] **T-06 [Navegación]:** Configurar las rutas de navegación para las 4 secciones principales.
- [ ] **T-07 [UI - Componente]:** Crear el componente reutilizable `ReusableListView` para las vistas de listas.
- [ ] **T-08 [UI - Componente]:** Crear el componente `ReusableListItem` para las filas de la lista.
- [ ] **T-09 [Modelo]:** Definir la interfaz base para estandarizar los datos que se mostraran en las vistas de las listas.

---
### **HU01: Consultar catálogo de álbumes** [HU base]

| Asignado a | Estimación |
| :--- | :--- |
| `Juan Camilo Acevedo Ospina` | `3` |

> Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan.

**Tareas Técnicas:**
- [ ] **[Modelo]** Crear el modelo de datos para `Album`.
- [ ] **[Red]** Definir `getAlbums()` para la obtención de datos de red para el listado de álbumes.
- [ ] **[Repositorio]** Crear `AlbumRepository` para gestionar los datos de los álbumes.
- [ ] **[ViewModel]** Crear `AlbumListViewModel` para la lógica de la pantalla de álbumes.
- [ ] **[UI]** Implementar `AlbumListScreen` con la vista de lista reutilizable.

---
### **HU02: Consultar la información detallada de un álbum**

| Asignado a | Estimación |
| :--- | :--- |
| `Martin Ricardo Romero Ortiz` | `3` |

> Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él.

**Tareas Técnicas:**
- [ ] **[Modelo]** Crear el modelo de datos para el detalle del albúm `AlbumDetail`.
- [ ] **[Red]** Definir `getAlbumDetail(id)` para la obtención de datos de red para el detalle de un álbum.
- [ ] **[Repositorio]** Añadir método de detalle al `AlbumRepository` para gestionar el detalle del álbum.
- [ ] **[ViewModel]** Crear `AlbumDetailViewModel` para la lógica de la pantalla de detalle.
- [ ] **[UI]** Diseñar la pantalla `AlbumDetailScreen`.
- [ ] **[Navegación]** Implementar la navegación desde la lista al detalle.

---
### **HU03: Consultar el listado de artistas**

| Asignado a | Estimación |
| :--- | :--- |
| `Angel Tejedor` | `3` |

> Como usuario visitante quiero ver el listado de artistas para escoger lo que más me interesan.

**Tareas Técnicas:**
- [ ] **[Modelo]** Crear el modelo de datos para `Artist`.
- [ ] **[Red]** Definir `getArtists()` para la obtención de datos de red para el listado de artistas.
- [ ] **[Repositorio]** Crear `ArtistRepository` para gestionar los datos de los artistas.
- [ ] **[ViewModel]** Crear `ArtistListViewModel` para la lógica de la pantalla de artistas.
- [ ] **[UI]** Implementar `ArtistListScreen` con la lista reutilizable.

---
### **HU04: Consultar la información detallada de un artista**

| Asignado a | Estimación |
| :--- | :--- |
| `Alex Mauricio Rodriguez Sanchez` | `3` |

> Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él.

**Tareas Técnicas:**
- [ ] **[Modelo]** Crear el modelo de datos para el detalle de un artista `ArtistDetail`.
- [ ] **[Red]** Definir `getArtistDetail(id)` para la obtención de datos de red para el detalle de un artista.
- [ ] **[Repositorio]** Añadir método de detalle al `ArtistRepository` para gestionar el detalle del artista.
- [ ] **[ViewModel]** Crear `ArtistDetailViewModel` para la lógica de la pantalla de detalle.
- [ ] **[UI]** Diseñar la pantalla `ArtistDetailScreen`.
- [ ] **[Navegación]** Implementar la navegación al detalle del artista.

---
### **HU05: Consultar listado de coleccionistas**

| Asignado a | Estimación |
| :--- | :--- |
| `Juan Camilo Acevedo Ospina` | `2` |

> Como usuario visitante quiero ver el listado de coleccionistas para seleccionar el que más me interese.

**Tareas Técnicas:**
- [ ] **[Modelo]** Crear el modelo de datos para `Collector`.
- [ ] **[Red]** Definir `getCollectors()` la obtención de datos de red para el listado de coleccionistas.
- [ ] **[Repositorio]** Crear `CollectorRepository` para gestionar los datos de los coleccionistas.
- [ ] **[ViewModel]** Crear `CollectorListViewModel` para la lógica de la pantalla de coleccionistas.
- [ ] **[UI]** Implementar `CollectorListScreen` con la lista reutilizable.

---
### **HU06: Consultar la información detallada de coleccionista**

| Asignado a | Estimación |
| :--- | :--- |
| `Martin Ricardo Romero Ortiz` | `2` |

> Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales.

**Tareas Técnicas:**
- [ ] **[Modelo]** Crear el modelo de datos para el detalle de Coleccionistas `CollectorDetail`.
- [ ] **[Red]** Definir `getCollectorDetail(id)` para la obtención de datos de red para el detalle de un coleccionista.
- [ ] **[Repositorio]** Añadir método de detalle al `CollectorRepository`.
- [ ] **[ViewModel]** Crear `CollectorDetailViewModel` para la lógica de la pantalla de detalle.
- [ ] **[UI]** Diseñar la pantalla `CollectorDetailScreen`.
- [ ] **[Navegación]** Implementar la navegación al detalle del coleccionista.

---
### **HU07: Crear un álbum**

| Asignado a | Estimación |
| :--- | :--- |
| `Angel Tejedor` | `3` |

> Como coleccionista quiero agregar un álbum al listado.

**Tareas Técnicas:**
- [ ] **[Red]** Definir el `POST` para crear álbum con la llamada a la API.
- [ ] **[Repositorio]** Añadir método `createAlbum` al `AlbumRepository` para gestionar la creación del álbum.
- [ ] **[ViewModel]** Crear `CreateAlbumViewModel` para para la lógica del formulario de creación.
- [ ] **[UI]** Diseñar la pantalla de formulario `CreateAlbumScreen`.
- [ ] **[Navegación]** Añadir navegación del detalle de Album a la pantalla de creación de Album.

---
### **HU15: Agregar un álbum a un artista**

| Asignado a | Estimación |
| :--- | :--- |
| `Alex Mauricio Rodriguez Sanchez` | `3` |

> Como coleccionista quiero agregar un álbum a un artista para actualizar su información.

**Tareas Técnicas:**
- [ ] **[Red]** Definir el `POST` para asociar álbum a artista con la llamada a la API.
- [ ] **[Repositorio]** Añadir método `addAlbumToArtist` al `ArtistRepository`.
- [ ] **[ViewModel]** Añadir lógica de asociación en `ArtistDetailViewModel`.
- [ ] **[UI]** Añadir botón "Asociar Álbum" en la pantalla de detalle del artista.
- [ ] **[UI]** Mostrar `Snackbar` con el resultado de la operación.

## Diseño UX/UI

[Link UI](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Dise%C3%B1o-UI-UX)


## Retrospectiva

Link retrospectiva en miro (Estrella de mar): https://miro.com/app/board/uXjVJ0rEkzo=/
<img width="1800" height="494" alt="image" src="https://github.com/user-attachments/assets/b7bd424c-4633-4416-b11b-aed98921e2fb" />

En términos generales el equipo realizo un buen trabajo a lo largo del inception, sobre los puntos a mejorar se realizó una sesión en donde cada uno expuso los puntos relevantes desde su perspectiva y de acuerdo al formato de estrella de mar. Se mencionaron puntos como la planeación, la puntualidad y la distribución equitativa de las actividades, se hizo énfasis en los ítems que debemos mejorar como equipo proponiendo acciones que permitirán un mejor desempeño para las próximas entregas del proyecto, como: Mantener las sesiones de inicio de semana, tener comunicación activa en cuanto a los avances planeados en las entregas y mantener la puntualidad para respetar el tiempo de todos los integrantes de los equipos.

Se recalca la disposición y colaboración de todos los integrantes para ayudar cuando se encuentran dificultades en las actividades a realizar. 
