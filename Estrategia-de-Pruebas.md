## [Diseño arquitectónico Final - Iteración 3](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Dise%C3%B1o-Arquitect%C3%B3nico-iteraci%C3%B3n-2-W5)


# Estrategia de Pruebas - Aplicación Vinilos (Android)

## 1. Aplicación Bajo Pruebas (ABP)

### 1.1 Nombre de la Aplicación
**Vinilos** (Aplicación Móvil Nativa Android)

### 1.2 Versiones
- **Versión MVP (Objetivo):** 1.0.0  
- **Versión API Base:** BackVynils (API REST)

### 1.3 Descripción
La empresa **TSDC** desarrollará la versión Android de la aplicación "Vinilos", replicando la funcionalidad web existente mediante consumo de una API REST.  
Las pruebas se enfocarán en validar los flujos de usuario (HU), estabilidad, funcionalidad y adherencia al diseño UX/UI.  
Compatibilidad mínima: Android Lollipop (API 21).

### 1.4 Funcionalidades Core (MVP)
El MVP incluye 8 historias de usuario:

- HU01: Consultar catálogo de álbumes  
- HU02: Consultar información detallada de un álbum  
- HU03: Consultar listado de artistas  
- HU04: Consultar información detallada de un artista  
- HU05: Consultar listado de coleccionistas  
- HU06: Consultar información detallada de coleccionista  
- HU07: Crear un álbum  
- HU15: Agregar un álbum a un artista

### 1.7 Modelo de Datos
La app Android opera como cliente de la API REST **BackVynils**, validando la correcta serialización y presentación de datos (álbumes, artistas, coleccionistas, tracks).

### 1.8 Modelo de GUI
La interfaz se basa en el prototipo de Figma: [https://daily-bulb-34795725.figma.site](https://daily-bulb-34795725.figma.site)  
Las pruebas de UI verificarán adherencia al diseño y principios de **Material Design**.

## 1.9 Diseño arquitectónico

[Link al diseño arquitectónico](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Dise%C3%B1o-arquitectonico)

---

## 2. Estrategia de Pruebas

### 2.1 Objetivos

1. Automatizar pruebas UI End-to-End (E2E) con Espresso para las 8 HUs  
2. Validar caminos exitosos y alternativos (errores de red, campos vacíos)  
3. Verificar arquitectura MVVM y reactividad de LiveData  
4. Crear pruebas unitarias (JUnit + Mockito) para ViewModels y Repositories  
5. Asegurar estabilidad funcional y visual desde API 21  
6. Documentar resultados de pruebas en reportes de Android Studio

### 2.2 Duración de Iteración
- **Duración total:** 8 semanas  
- **Esfuerzo total:** 4 desarrolladores × 12 h/semana × 8 semanas = **384 horas**  
- Las pruebas se desarrollan en paralelo al desarrollo funcional

### 2.3 Presupuesto de Pruebas

#### 2.3.1 Recursos Humanos
- 4 desarrolladores Android responsables de desarrollo y pruebas automatizadas

#### 2.3.2 Recursos Computacionales
- **PCs:** 4 equipos asignados  
- **Entornos de prueba:**
  - Emuladores Android Studio (AVDs): API 21, API 30, API 34  
  - Dispositivos físicos disponibles para validación manual

---

### 2.4 TNT: Técnicas, Niveles y Tipos de Pruebas

| Nivel            | Tipo                                     | Técnica                                                                 | Objetivos |
|------------------|------------------------------------------|-------------------------------------------------------------------------|-----------|
| UI (Sistema)     | Funcional, Caja Negra, Regresión         | Pruebas E2E con Espresso para validar flujos completos de HUs          | 1, 2, 5, 6 |
| UI (Componente)  | Funcional, Aislamiento                   | Pruebas de FragmentScenario para validar UI de fragmentos aislados     | 3, 5       |
| Unidad           | Lógica, Caja Blanca                      | Pruebas unitarias con JUnit + Mockito para ViewModels y Repositories   | 3, 4       |

---

### 2.5 Distribución de Esfuerzo

Se sigue la pirámide de pruebas (no el cono de helado):

1. **Base (Unitarias):** Mayor cantidad, rápidas, ejecutadas en JVM local  
2. **Medio (Integración/UI Aislada):** FragmentScenario para validar reactividad  
3. **Cima (E2E con Espresso):** Menor cantidad, más críticas, validan flujos completos

---

## 3. Cronograma de Actividades

| Semana(s)     | Iteración     | Actividades de Prueba                                                                 | HUs Cubiertas       |
|---------------|---------------|----------------------------------------------------------------------------------------|---------------------|
| Semana 1      | Inception     | Definición de estrategia, configuración de build.gradle, creación de AVDs             | N/A                 |
| Semanas 2-3   | Iteración 1   | Pruebas unitarias para HUs 1 y 3, pruebas E2E de navegación a listas                  | HU01, HU02          |
| Semanas 4-6   | Iteración 2   | Pruebas unitarias para HUs 2, 4, 5, pruebas E2E de navegación a detalles, regresión   | HU03, HU04, HU05    |
| Semanas 7-8   | Iteración 3   | Pruebas unitarias para HUs 6, 7, 15, pruebas E2E de formularios, regresión completa  | HU06, HU07, HU15    |

---
## 4. Casos de prueba detallados
[Casos de prueba](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Escenarios-de-Prueba-E2E) 
---

## 5. Resultados estrategia de pruebas - Iteración I

### Lista de escenarios de pruebas

Durante esta semana se ejecutaron pruebas de extremo a extremo (E2E) sobre las funcionalidades escogidas en la estrategia de pruebas. Estas pruebas automatizadas fueron implementadas con Espresso.

**Nota**: Para la visualización de las evidencias es necesario que se descargue el archivo ZIP adjunto y se extraiga su contenido en la carpeta de su preferencia, una vez realizado esto puede navegar hasta el archivo **index.html** para la visualización. 

#### Resultados Lista Albumes
| ID Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|--------------|---------------|-------------|---------------------|
| E2E-HU001-01 | Carga Exitosa del Catálogo de Álbumes | Verifica que el catálogo de álbumes se carga y muestra correctamente cuando el servicio responde exitosamente. Validaciones: título "Álbumes", información completa de álbumes, barra de navegación, coincidencia con API. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/ESwVzKK6SNhPrSMakFd5KZ4BYWoSmU4jw2LiIW8QMQzO2g?e=7WAOti) |
| E2E-HU001-02 | Visualización del Estado de Carga | Verifica que se muestra un indicador visual (circular con texto "Cargando...") mientras se cargan los álbumes del catálogo. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EWMi0ypMixtEiuOWTLYXomEBHa3_TfRH_yJWWgTu18Ahuw?e=9KvaVJ) |
| E2E-HU001-03 | Manejo de Errores en la Carga | Verifica que se muestra mensaje de error descriptivo con botón "Reintentar" cuando el servicio falla al cargar el catálogo. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/ERfDn6q5LWlPn5C9v32YNb8BGi4ml2NtbWuTPMko2wpL1g?e=li1AXd) |
| E2E-HU001-04 | Funcionalidad de Reintentar Después de Error | Verifica que el botón "Reintentar" permite recargar el catálogo exitosamente después de un error, con transición correcta entre estados. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EUqIMtAYwutEpJUGBUka3RkBIdvh58dE52Xfck446YFEug?e=kctjuR) |
| E2E-HU001-05 | Visualización de Catálogo Vacío | Verifica el comportamiento cuando el servicio retorna un catálogo sin álbumes. Muestra título sin mensaje de error, mantiene navegación visible. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/ETkjCejeBoNCnrEKCL7APokBu7BZlsf9Hza6zHqwjYA5Ug?e=jebkq2) |
| E2E-HU001-06 | Visualización Detallada de Álbumes | Verifica que cada álbum muestra correctamente nombre, imagen y artistas con formato consistente en todo el catálogo. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/Eb5qhfy0we1LlkUAIAWRfiIBCoOhZuAoPEaMqWgThH8Fcw?e=g6yMFm) |
| E2E-HU001-07 | Navegación en el Catálogo (Desplazamiento) | Verifica que el usuario puede desplazarse fluidamente por el catálogo para ver todos los álbumes disponibles mediante scroll. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EUTCEk7N9wtOr1xsDr_3ee0Bc25JV8rGJaQgvUL--lglAA?e=8KbAZL) |
| E2E-HU001-08 | Visualización de Álbum sin Artista Conocido | Verifica el manejo correcto de álbumes sin información de artista, mostrando "Artista desconocido" sin presentar errores. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EfT9eRPYyBpEkOxanAuteAQB4GqGl1YANuEYRrMls3h04g?e=UC5uen) |
| E2E-HU001-09 | Visualización de Álbum con Múltiples Artistas | Verifica que se muestran correctamente álbumes con múltiples artistas asociados, con formato apropiado para múltiples performers. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/Edc7Co8mOcNFvZxElaEQlYMBr1CSDnhQONN066iRsU-oZA?e=Nz8JQv) |
| E2E-HU001-10 | Presencia de Barra de Navegación | Verifica que la barra de navegación inferior es visible e interactuable con pestañas: "Álbumes", "Artistas", "Coleccionistas" y "Perfil". | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EXLRKwHstmpEu2wYXC2-LGIBBF1D7sUxIflhmJXGZVJqUw?e=Zkcf5c) |
| E2E-HU001-11 | Visualización para Usuario Coleccionista | Verifica que la pantalla del catálogo se carga y funciona correctamente para usuarios con rol de coleccionista, incluyendo navegación. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EfV38Amfh8pNqnN8BEq2hX4BoaDmlHEPkS-hw7dC087SIQ?e=BqKCWh) |
| E2E-HU001-12 | Visualización para Usuario Visitante | Verifica que la pantalla del catálogo se carga y funciona correctamente para usuarios con rol de visitante, incluyendo navegación. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EZ8jtWHJtapDjmlfPyB5KhMB9SHg3AM_TPS1akU7HaCJDA?e=TekueV) |

#### Resultados escenarios básicos
| ID Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|--------------|---------------|-------------|---------------------|
| E2E-BASIC-01 | Inicio Exitoso de la Aplicación | Verifica que la aplicación se inicia correctamente sin crashes, con raíz de UI existente y sin errores en tiempo de inicialización. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EYNB5ixawKxGoIOCVMUW9vYBfiQJtcrAoxHwhbTBt7ig1w?e=SOhq3P) |
| E2E-BASIC-02 | Navegación Entre Pestañas | Verifica que el usuario puede navegar entre diferentes secciones sin crashes y con interfaz respondiendo correctamente. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EUmEmyK6AzdDuy7eJofL46IBNmRDTFePExGzPEbJuQ2z9g?e=QzjBZH) |


#### Resultados detalle de Album
| ID Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|--------------|---------------|-------------|---------------------|
| E2E-HU002-01 | Carga Exitosa del Detalle de Álbum | Verifica que el detalle del álbum se carga completamente con título, cover, información específica (descripción, género, sello, fecha), comentarios y navegación funcional desde catálogo. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EfXoXyDsYJlLnj-qVegeABwB9pRgIiphMDzbQvt25KdJDQ?e=loJliN) |
| E2E-HU002-02 | Visualización del Estado de Carga en Detalle | Verifica indicador de carga circular con texto "Cargando álbum..." visible antes de mostrar datos, manteniendo botón de volver visible. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EVNd2qaXEXBGp6QxmxMuMiUBSrjEcsXnda4WuZxcYmpWHw?e=gVmFMn) |
| E2E-HU002-03 | Manejo de Errores en Carga del Detalle | Verifica mensaje "Error al cargar el álbum" con botón "Reintentar", desaparición de indicador de carga y botón de volver funcional. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/Ef6P-tOXc9NGo2tgu6JNPc0BNwNOVNToHCJx2J7h4p2fCQ?e=v6YJzZ) |
| E2E-HU002-04 | Reintentar Carga de Detalle Después de Error | Verifica funcionalidad del botón "Reintentar" para recargar detalle exitosamente con transición correcta entre estados error-éxito y toda la información visible. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EVGAzXwMJ3dChtFF3Gmc0TMBM3hyykpbiwSrr47ogUgPKw?e=IxBf7V) |
| E2E-HU002-05 | Visualización de Información del Álbum | Verifica que toda la información básica es visible: nombre, artistas, descripción, género, sello discográfico y fecha formateada (dd/MM/yyyy). | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EUmz6yF0A5ZBrkpeNjtzEg4BoQ5KPUghGZxin59-ToLTtA?e=4dxcC8) |
| E2E-HU002-06 | Visualización de Lista de Canciones | Verifica sección "Lista de Canciones" con nombres, duraciones, formato consistente, icono de agregar y todas las canciones listadas. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/ERwVcAlTf_dJp91Bw5uBhwsBkjpFcAOAr8WCx3zMo7Ykpw?e=POkMyY) |
| E2E-HU002-07 | Visualización de Comentarios | Verifica sección "Comentarios" con textos, ratings (formato "Rating: X/5"), todos los comentarios listados y scroll funcional para múltiples comentarios. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EfDpt1pXh2lKhSrtYm3Bmx0BCAhPqAdyeHPR_Ua7IiJ6-g?e=xekQCX) |
| E2E-HU002-08 | Álbum sin Canciones | Verifica manejo correcto de álbum sin canciones: sección visible con mensaje "No hay canciones en este álbum." sin errores. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EbRuRMxhU-1Po20x-U785rUBOo-ULUWq5RW0cShlBNmZrA?e=I357Gm) |
| E2E-HU002-09 | Álbum sin Comentarios | Verifica manejo correcto de álbum sin comentarios: sección visible con mensaje "No hay comentarios aún." sin errores. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EYevfiRNir1Bti01Cmtz4OABbmzRv7S9n04lQzfSGae9EA?e=Cu7Y8T) |
| E2E-HU002-10 | Álbum sin Artista en Detalle | Verifica manejo de álbumes sin artista en detalle, mostrando "Artista desconocido" con resto de información visible sin errores. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/ER9Nk_6oHIJFnrnX94SZ3C0BAqlrF9qtRkJ-ahxdWJ9cEw?e=F97HhH) |
| E2E-HU002-11 | Manejo de Error 404 (Álbum No Encontrado) | Verifica comportamiento ante álbum inexistente: mensaje de error, botón "Reintentar", manejo sin crashes y botón volver funcional. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:i:/g/personal/am_rodriguezs1_uniandes_edu_co1/EYZH8lRvK91IjfwRNeaZ8hEB0FJladWZ8Oc8sfNkhazX4w?e=fWj4f2) |
| E2E-HU002-12 | Funcionalidad del Botón de Volver | Verifica que el botón de volver (icono flecha) es visible con descripción "Volver", ejecuta callback de navegación y es consistente en todos los estados. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EU-6I7x-vwJOsJ6-qzjcMqwBLTLUp2PRYZiW-qsbGjQMbg?e=RRLx2N) |
| E2E-HU002-13 | Desplazamiento en Pantalla de Detalle | Verifica scroll fluido en detalle: elementos superiores visibles inicialmente, scroll funcional, elementos inferiores accesibles, toda información disponible. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EYMU9wb9yblOiv88zFRWDUABCyF2LcZZNuQY93rbzP7Fdg?e=qjbH2h) |
| E2E-HU002-14 | Visualización Completa de Información | Verifica integralmente todas las secciones: header (nombre, artista), detalles (descripción, género, sello, fecha), canciones, comentarios, accesibilidad por scroll e información consistente. | 📦 [Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/EdGludjbtgVDoRKBkyRHWh4BvR-k4Y-k7VzmWJXWut90JA?e=nh4KXr) |

## Incidencias detectadas

Durante la revisión de los resultados se identificaron dos incidencias relacionadas con problemas visuales, se pueden encontrar en la sección de issues del repositorio con la etiqueta de **[bug](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/issues?q=is%3Aissue%20%20label%3Abug)**


## 6. Resultados estrategia de pruebas - Iteración II
### Resultados Consultar el listado de artistas
| Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|-----------|---------------|-------------|---------------------|
| E2E-HU003-01   | Carga Exitosa del Listado de Artistas         | Verifica que el listado de artistas se carga y muestra correctamente cuando el servicio API responde exitosamente. Validaciones: título "Artistas", información completa de artistas (nombre, imagen, descripción), barra de navegación, coincidencia con API, manejo de corrutinas. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-02   | Visualización del Estado de Carga de Artistas | Verifica que se muestra un indicador visual mientras se cargan los artistas del catálogo. Validaciones: indicador de carga circular, texto "Cargando artistas...", barra de navegación visible.                             | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-03   | Manejo de Errores en la Carga de Artistas     | Verifica que se muestra un mensaje de error apropiado cuando el servicio falla al cargar el listado de artistas. Validaciones: mensaje de error descriptivo, botón "Reintentar", indicador de carga desaparece, mensaje claro para el usuario. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-04   | Funcionalidad de Reintentar Después de Error  | Verifica que el usuario puede reintentar cargar el listado después de un error y que la aplicación recupera los datos exitosamente. Validaciones: botón "Reintentar" funcional, recarga del listado, artistas mostrados correctamente después del reintento, transición error-éxito. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-05   | Visualización de Lista Vacía de Artistas      | Verifica el comportamiento cuando no hay artistas disponibles o el servicio retorna lista vacía. Validaciones: título "Artistas" visible, no artistas en lista, barra de navegación visible, no mensaje de error.            | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-06   | Visualización Detallada de Artistas           | Verifica que cada artista en el listado muestra correctamente todos sus elementos visuales (nombre, imagen, descripción). Validaciones: nombre del artista visible, imagen cargada, descripción visible, formato consistente para todos los artistas. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-07   | Navegación desde Listado de Artistas          | Verifica que el usuario puede navegar desde el listado hacia el detalle de un artista específico. Validaciones: navegación al tap, información correcta del artista, transición fluida, estado de navegación.               | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-08   | Visualización de Artista sin Imagen           | Verifica que se maneja correctamente la visualización de artistas que no tienen imagen de perfil. Validaciones: artista se muestra correctamente, imagen placeholder o icono por defecto, resto de información visible, aplicación sin errores. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-09   | Desplazamiento en Lista de Artistas           | Verifica que el usuario puede desplazarse por la lista para ver todos los artistas disponibles. Validaciones: artistas iniciales visibles, scroll funcional, artistas adicionales visibles al desplazarse, fluidez del scroll. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-10   | Presencia de Barra de Navegación en Artistas  | Verifica que la barra de navegación inferior está presente y permite acceder a otras secciones. Validaciones: barra navegación visible, pestañas presentes, pestañas interactuables, navegación funcional.                   | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-11   | Error de Conectividad en Listado de Artistas  | Verifica el manejo de errores cuando falla la conexión con el API de artistas. Validaciones: mensaje de error específico de conectividad, botón "Reintentar" funcional, aplicación estable, navegación mantenida.             | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |
| E2E-HU003-12   | Error de Timeout en Listado de Artistas       | Verifica el manejo de timeouts en la carga de artistas. Validaciones: detección de timeout, mensaje específico para timeout, opción de reintento, estabilidad de aplicación tras error.                                     | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCevMt-NmVfSZABvOr0H51xAXCQHddo6Cd3WFjLNTJoo4w?e=AXjkKK) |

### Resultados Consultar la información detallada de un artista
| Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|-----------|---------------|-------------|---------------------|
| E2E-HU004-01   | Navegación y Carga de Detalle de Artista         | Verifica la navegación desde el listado al detalle de artista y la carga correcta de información detallada. Validaciones: navegación correcta, información completa (biografía, álbumes, fecha), imagen renderizada, botón de retroceso, manejo de estados de carga. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-02   | Visualización del Estado de Carga del Detalle    | Verifica que se muestra un indicador visual mientras se carga el detalle del artista. Validaciones: indicador de carga circular, texto "Cargando artista...", botón volver visible durante carga.                          | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-03   | Manejo de Errores en Carga del Detalle           | Verifica que se muestra un mensaje de error apropiado cuando el servicio falla al cargar el detalle del artista. Validaciones: mensaje "Error al cargar el artista", botón "Reintentar", indicador de carga desaparece, botón volver funcional. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-04   | Funcionalidad de Reintentar Después de Error     | Verifica que el usuario puede reintentar cargar el detalle después de un error y recuperar los datos exitosamente. Validaciones: botón "Reintentar" funcional, recarga del detalle, información mostrada tras reintento, transición error-éxito. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-05   | Visualización de Información Completa del Artista| Verifica que toda la información del artista se muestra correctamente en la pantalla de detalle. Validaciones: nombre visible, imagen cargada, biografía/descripción visible, fecha de nacimiento formateada, información completa y consistente. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-06   | Visualización de Álbumes del Artista             | Verifica que los álbumes asociados al artista se muestran correctamente en el detalle. Validaciones: sección "Álbumes" visible, nombres de álbumes visibles, formato consistente, todos los álbumes listados.               | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-07   | Artista sin Álbumes Asociados                    | Verifica el manejo de artistas que no tienen álbumes registrados. Validaciones: información del artista mostrada, mensaje "No hay álbumes registrados", no errores en sección álbumes, resto de interfaz funcional.         | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-08   | Artista sin Información Biográfica               | Verifica que se maneja correctamente cuando un artista no tiene descripción o biografía. Validaciones: artista se muestra correctamente, mensaje apropiado para biografía faltante, resto de información visible, aplicación sin errores. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-09   | Manejo de Error 404 (Artista No Encontrado)      | Verifica el comportamiento cuando se solicita el detalle de un artista que no existe. Validaciones: mensaje "Error al cargar el artista", botón "Reintentar", error manejado sin crashes, botón volver funcional.             | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-10   | Funcionalidad del Botón de Volver                | Verifica que el botón de volver está presente y permite regresar al listado de artistas. Validaciones: botón visible (icono flecha), descripción "Volver", ejecuta callback navegación, consistente en todos los estados.     | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-11   | Funcionalidad de Desplazamiento en Detalle       | Verifica que el usuario puede desplazarse por la pantalla de detalle para ver todo el contenido del artista. Validaciones: elementos superiores visibles inicialmente, scroll funcional, elementos inferiores visibles al desplazarse, scroll fluido. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |
| E2E-HU004-12   | Visualización Completa de Información del Artista| Verifica de manera integral que toda la información del artista se muestra correctamente en todas las secciones. Validaciones: header con nombre, detalles biográficos, lista de álbumes, todas las secciones accesibles via scroll, información consistente y completa. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBE3RPZVPQISrLJvG9IMvCYATxcOiDVjrQ8M6Lv8smrdbE?e=EOsq2g) |

### Consultar listado de coleccionistas
| Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|-----------|---------------|-------------|---------------------|
| E2E-HU005-01   | Carga Exitosa del Catálogo de Coleccionistas     | Verifica que el listado de coleccionistas se carga correctamente desde el API utilizando dispatchers. Validaciones: título "Coleccionistas", información completa (nombre, email, teléfono), navegación accesible, coincidencia con API, manejo de dispatchers. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-02   | Visualización del Estado de Carga de Coleccionistas | Verifica que se muestra un indicador visual mientras se cargan los coleccionistas. Validaciones: indicador de carga circular, texto "Cargando coleccionistas...", barra de navegación visible durante carga. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-03   | Manejo de Errores en la Carga de Coleccionistas  | Verifica que se muestra un mensaje de error apropiado cuando el servicio falla al cargar los coleccionistas. Validaciones: mensaje de error descriptivo, botón "Reintentar", indicador de carga desaparece, mensaje claro para usuario. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-04   | Funcionalidad de Reintentar Después de Error     | Verifica que el usuario puede reintentar cargar la lista después de un error y recuperar los datos exitosamente. Validaciones: botón "Reintentar" funcional, recarga de lista, coleccionistas mostrados tras reintento, transición error-éxito correcta. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-05   | Manejo de Lista Vacía de Coleccionistas          | Verifica el comportamiento cuando la respuesta del API retorna una lista vacía de coleccionistas. Validaciones: título "Coleccionistas" visible, no coleccionistas en lista, barra navegación visible, no mensaje de error. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-06   | Visualización de Información de Coleccionistas   | Verifica que la información de cada coleccionista se muestra correctamente. Validaciones: nombre visible, email mostrado, teléfono visible cuando disponible, formato consistente para todos los coleccionistas. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-07   | Desplazamiento en Lista de Coleccionistas        | Verifica que el usuario puede desplazarse por la lista para ver todos los coleccionistas disponibles. Validaciones: coleccionistas iniciales visibles, scroll funcional, coleccionistas adicionales visibles al desplazarse, scroll fluido. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-08   | Coleccionista sin Información de Contacto        | Verifica que se maneja correctamente cuando un coleccionista no tiene email o teléfono registrado. Validaciones: coleccionista se muestra correctamente, campos faltantes manejados apropiadamente, resto de información visible, aplicación sin errores. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-09   | Presencia de Barra de Navegación en Coleccionistas | Verifica que la barra de navegación inferior está presente y permite acceder a otras secciones. Validaciones: barra navegación visible, pestañas presentes y interactuables, navegación entre secciones funcional. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-10   | Error de Tiempo de Espera en Coleccionistas      | Verifica el manejo de timeouts en la carga de coleccionistas. Validaciones: detección de timeout correcta, mensaje específico para timeout, opción de reintento disponible, aplicación estable tras error. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-11   | Error de Conectividad en Coleccionistas          | Verifica el manejo de errores cuando falla la conexión con el API de coleccionistas. Validaciones: mensaje de error de conectividad específico, botón "Reintentar" funcional, aplicación no se cierra, estructura navegación mantenida. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |
| E2E-HU005-12   | Manejo de Error 404 en Servicio de Coleccionistas | Verifica el comportamiento cuando el servicio de coleccionistas no está disponible. Validaciones: mensaje "Error al cargar coleccionistas", botón "Reintentar", error manejado apropiadamente sin crashes, navegación disponible. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCEIHGNP8qHR6SDyJ9DSfAEAZvunxdAy76yGmUu5p_2abg?e=Sz5ACE) |

### Resultados Consultar la información detallada de coleccionista
| Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|-----------|---------------|-------------|---------------------|
| E2E-HU006-01   | Carga Exitosa del Detalle de Coleccionista    | Verifica que el detalle del coleccionista se carga y muestra correctamente cuando el servicio responde exitosamente. Validaciones: título "Detalles del Coleccionista", información visible (foto, nombre, email), detalles específicos (información personal, teléfono), sección de álbumes favoritos, sección de artistas favoritos, datos coinciden con API, navegación desde lista funciona correctamente. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQB4DzcrE0o5RaMmm8nR8iW9AYXh9KEtUjNOTdch0JykvQs?e=hqJdC2) |
| E2E-HU006-02   | Visualización del Estado de Carga             | Verifica que se muestra un indicador visual mientras se carga el detalle del coleccionista. Validaciones: indicador de carga circular, texto "Cargando coleccionista...", indicador visible antes de datos, botón volver permanece visible durante carga.                                                                                                                        | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQB4DzcrE0o5RaMmm8nR8iW9AYXh9KEtUjNOTdch0JykvQs?e=hqJdC2) |
| E2E-HU006-03   | Manejo de Error de Red                        | Verifica el comportamiento cuando ocurre un error de red al cargar el detalle del coleccionista. Validaciones: mensaje "Error al cargar coleccionista", botón "Reintentar", botón volver funciona, reintentar recarga datos.                                                                                                               | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQB4DzcrE0o5RaMmm8nR8iW9AYXh9KEtUjNOTdch0JykvQs?e=hqJdC2) |
| E2E-HU006-04   | Navegación desde Lista de Coleccionistas      | Verifica que al seleccionar un coleccionista de la lista se navega correctamente a su pantalla de detalle. Validaciones: tap abre detalle, ID correcto pasado, transición suave, botón volver regresa a lista.                                                                                                                             | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQB4DzcrE0o5RaMmm8nR8iW9AYXh9KEtUjNOTdch0JykvQs?e=hqJdC2) |
| E2E-HU006-05   | Validación de Información Completa del Coleccionista | Verifica que todos los datos del coleccionista se muestran correctamente en la pantalla de detalle. Validaciones: nombre visible, email visible, teléfono visible, lista álbumes favoritos con nombres, lista artistas favoritos con nombres, formato correcto de campos.                                                                  | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQB4DzcrE0o5RaMmm8nR8iW9AYXh9KEtUjNOTdch0JykvQs?e=hqJdC2) |

## 7. Resultados estrategia de pruebas - Iteración III
### Resultados Crear álbum
| Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|-----------|---------------|-------------|---------------------|
| E2E-HU007-01 | Creación Exitosa de un Álbum | Verifica que se puede crear un álbum exitosamente completando el formulario con todos los datos requeridos. Validaciones: lista inicial de álbumes, botón agregar visible, formulario completo (nombre, portada, fecha, descripción, género, sello), selectores funcionando correctamente, creación exitosa. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCFVOAPjJewSJJI4tK7en9DAc31J3wy3Y07moxgL3IRZhw?e=cjUc4Z) |
| E2E-HU007-02 | Manejo de Errores al Crear un Álbum | Verifica que se manejan correctamente los errores al intentar crear un álbum cuando el servicio responde con error. Validaciones: navegación correcta, formulario acepta datos, botón habilitado, mensaje de error visible, usuario puede reintentar. |[📦 Evidencia](https://uniandes-my.sharepoint.com/:i:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQDOI6Oz50CcSpdk_JVyePBVAXPbCJzQoAwAJAwWhkVHj5M?e=8Xw8Bc) |


### Resultados Asociar álbum a un artista

| Escenario | Funcionalidad | Descripción | Enlace a evidencias |
|-----------|---------------|-------------|---------------------|
| E2E-HU015-01 | Asociación Exitosa de Álbum a Artista | Verifica que se puede asociar un álbum existente a un artista de manera exitosa. Validaciones: carga de lista de álbumes, selección de álbum, botón agregar visible, asociación exitosa sin errores, capturas en momentos clave. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQDh0gsTLQo2T6FDtx7MJKlvAdm45rXHILKaMJvFlKOTOEk?e=XmDmGa) |
| E2E-HU015-02 | Carga de Lista de Álbumes | Verifica que la lista de álbumes se carga y muestra correctamente con toda su información. Validaciones: álbumes mostrados con nombres completos, performers visibles, coincidencia con API. |[📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBmxzLFdotFSZ6z0CHv0hR8ARLKeBnEWsstlmIgZNNMGF4?e=fn9cV9)  |
| E2E-HU015-03 | Selección de Álbum | Verifica que se puede seleccionar un álbum y se muestra correctamente el indicador visual de selección. Validaciones: botón oculto inicialmente, ícono de selección visible, cambio de selección funcional. |[📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCvSgI2qKkzTYbR4G-x8yl9ASr5_SukPbEAViBLBefT9oo?e=8HHLlt)  |
| E2E-HU015-04 | Búsqueda por Nombre de Álbum | Verifica que la funcionalidad de búsqueda filtra correctamente los álbumes por nombre. Validaciones: campo de búsqueda funcional, filtrado correcto, resultados coherentes. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQD9j99Qn2GkQJeXY_1g2w2PAZEtOHJdAk5faHg3YcAfgYo?e=BS2uIF) |
| E2E-HU015-05 | Búsqueda por Nombre de Performer | Verifica que la búsqueda también funciona filtrando por nombre del artista/performer. Validaciones: filtrado por performer funcional, resultados correctos. |[📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQA4r4X0Ve7RTp9I0RG6IkLqAelEBf3v8U7ftKxCkr0cRnM?e=sqCZ58)  |
| E2E-HU015-06 | Resultados Vacíos de Búsqueda | Verifica el comportamiento cuando una búsqueda no encuentra resultados. Validaciones: sin resultados mostrados, interfaz maneja estado vacío correctamente. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQA3zNRSUUR7TqfckRciyu0pATmQ_XEC5WO5sHQN4TV3A2I?e=Qg8iP1) |
| E2E-HU015-07 | Error en Asociación de Álbum | Verifica que se maneja correctamente un error al intentar asociar un álbum a un artista. Validaciones: mensaje de error visible, sin navegación automática, usuario puede reintentar. |[📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQATPyDMEZiiT4W0wftNYvJwAdfG4WYIZod-tAFSjiFbcHo?e=QFuGRb)  |
| E2E-HU015-08 | Error al Cargar Lista de Álbumes | Verifica que se maneja correctamente un error al cargar la lista inicial de álbumes. Validaciones: mensaje de error mostrado, botón reintentar visible, interfaz consistente. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:i:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQAhg7DNi-YSSYZ-NhTu4HI7AQ-yg8pC7jdIOUuEk9SN2ag?e=wF8wft) |
| E2E-HU015-09 | Navegación Hacia Atrás | Verifica que el botón de volver funciona correctamente para regresar a la pantalla anterior. Validaciones: botón volver visible, callback de navegación ejecutado correctamente. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQBH24v1yX8WT6cW6t0tWuDwAaHcz50o3-GV2ZGQpmDW_MU?e=XF6f9S) |
| E2E-HU015-10 | Lista Vacía de Álbumes | Verifica el comportamiento cuando no hay álbumes disponibles para asociar. Validaciones: mensaje de lista vacía mostrado, interfaz maneja estado vacío. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQDZM7PkN4OST7nq_jLUb9ECAfnL_3edzW-c3wglUB7zHjc?e=bxQQ1O) |
| E2E-HU015-11 | Visualización de Álbum Sin Performers | Verifica que los álbumes sin artista asignado muestran "Artista desconocido". Validaciones: texto "Artista desconocido" visible, manejo correcto de datos faltantes. |[📦 Evidencia](https://uniandes-my.sharepoint.com/:i:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQD8Q19ey8l6TJNq5FeJKGjXAXbdvTADr4bHGeC5Okgo6NQ?e=PAiBs5)  |
| E2E-HU015-12 | Elementos de la Barra Superior | Verifica que todos los elementos de la interfaz superior están presentes y correctamente etiquetados. Validaciones: título visible, botón volver accesible, campo de búsqueda funcional, ícono de búsqueda presente, etiquetado para accesibilidad. | [📦 Evidencia](https://uniandes-my.sharepoint.com/:b:/g/personal/am_rodriguezs1_uniandes_edu_co1/IQCNvhEFAJgMQKmrW4ohxgM1AcBnZfsuxqsSq5cFcjMDKMM?e=5NZYGw) |


### Resultados  Perfilamiento de la APP
Se realizo análisis de desempeño con el perfilamiento de la app, se tuvieron en cuenta ítems de **cpu** , **memoria** y el llamado de solicitudes http fuera del hilo principal de la aplicación, se hizo uso de cache mediante el uso de SQLite. 
* [Perfilamiento](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Perfilamiento-de-la-App)

## Pruebas Exploratorias

[Documento de pruebas exploratorias.](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Pruebas-de-reconocimiento-aleatorias-y-de-exploraci%C3%B3n-sistem%C3%A1tica)

## Reporte Pruebas Accesibilidad

[Documento Pruebas Accesibilidad](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Reporte-de-accesibilidad)

## Incidencias detectadas

Durante la ejecución de las pruebas y la revisión de los resultados no se identificaron incidencias para esta iteración, por otro lado, se corrigieron las incidencias reportadas en la iteración anterior. 
Link a los [Issues](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/issues)

## Retrospectiva iteración 2
<img width="1063" height="757" alt="image" src="https://github.com/user-attachments/assets/468a7875-5737-47db-bd40-254ba15444a0" />
<img width="1038" height="588" alt="image" src="https://github.com/user-attachments/assets/6b79faae-382f-4089-8919-5959074b2c1d" />

En la iteración numero 2 tuvimos mejoras considerables con relación a la iteración anterior, en esta fase del proyecto se logro incluir una HU adicional a la planificada dentro del sprint gracias a el esfuerzo y dedicación del equipo. En cuanto a los aspectos de mejora acordamos el refinamiento de los diagramas de arquitectura para que el diseño quede mas detallado y acorde a lo solicitado en el proyecto, también ahondar en el uso de las herramientas de profiling que nos permitirán tener una aplicación con mejor desempeño.

Se recalca la dedicación y colaboración del equipo que siempre esta dispuesto apoyarse mutuamente cuando se presenta algún tipo de inconveniente que pueda impedir el éxito de las actividades.

