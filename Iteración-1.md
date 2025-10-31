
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

> **Nota:** Este documento puede ser adaptado como plantilla para futuras estrategias de pruebas en proyectos Android con arquitectura MVVM y enfoque en Espresso.
