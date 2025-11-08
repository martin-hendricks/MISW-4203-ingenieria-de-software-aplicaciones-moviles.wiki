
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


# Retrospectiva
<img width="1453" height="546" alt="image" src="https://github.com/user-attachments/assets/b9b8b2dd-7e31-4f40-b785-786d37b017ea" />

[Miro](https://miro.com/app/board/uXjVJudRZSk=/?share_link_id=708638862383)

Una vez concluida la iteración número 1 y con base a los aspectos de mejorar y compromisos realizados por el equipo en la fase de inception se lograron cumplir los hitos propuestos durante esta fase del proyecto. Las reuniones planificadas al inicio de la semana han sido un gran acierto para la organización y delegación de las actividades así mismo la revisión de los cambios que se van a integrar a la aplicación que suelen hacerse a lo largo de la semana en los puntos de control que se tienen programados. Por otro lado, en esta iteración el equipo tuvo la ausencia de un integrante del equipo que por causas desconocidas no se volvió a sumar en las actividades habituales de planificación y desarrollo.


> **Nota:** Este documento puede ser adaptado como plantilla para futuras estrategias de pruebas en proyectos Android con arquitectura MVVM y enfoque en Espresso.