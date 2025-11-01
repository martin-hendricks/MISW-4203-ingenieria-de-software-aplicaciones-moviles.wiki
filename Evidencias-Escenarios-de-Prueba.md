# Evidencias Escenarios de Prueba

Este documento muestra los resultados de las pruebas de UI (Compose) y la implementación visual en el dispositivo para cada escenario funcional.

---

## 🚀 Pruebas Catálogo de Álbumes (HU001)

### E2E-HU001-01: Carga Exitosa del Catálogo de Álbumes

**Funcionalidad:**
* Verifica que el catálogo de álbumes se carga y muestra correctamente cuando el servicio responde exitosamente. Validaciones: título "Álbumes", información completa de álbumes, barra de navegación, coincidencia con API.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-01](ruta/a/E2E-HU001-01_test.png) | ![Device E
<img width="1440" height="2560" alt="AlbumListE2ETest-testAlbumItemDisplay-01-lista-cargada" src="https://github.com/user-attachments/assets/0cf7edb0-3ebc-4b7b-91e7-41893cc743f1" />
2E-HU001-01](ruta/a/E2E-HU001-01_device.png) |

---

### E2E-HU001-02: Visualización del Estado de Carga

**Funcionalidad:**
* Verifica que se muestra un indicador visual (circular con texto "Cargando...") mientras se cargan los álbumes del catálogo.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-02](ruta/a/E2E-HU001-02_test.png) | ![Device E2E-HU001-02](ruta/a/E2E-HU001-02_device.png) |

---

### E2E-HU001-03: Manejo de Errores en la Carga

**Funcionalidad:**
* Verifica que se muestra mensaje de error descriptivo con botón "Reintentar" cuando el servicio falla al cargar el catálogo.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-03](ruta/a/E2E-HU001-03_test.png) | ![Device E2E-HU001-03](ruta/a/E2E-HU001-03_device.png) |

---

### E2E-HU001-04: Funcionalidad de Reintentar Después de Error

**Funcionalidad:**
* Verifica que el botón "Reintentar" permite recargar el catálogo exitosamente después de un error, con transición correcta entre estados.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-04](ruta/a/E2E-HU001-04_test.png) | ![Device E2E-HU001-04](ruta/a/E2E-HU001-04_device.png) |

---

### E2E-HU001-05: Visualización de Catálogo Vacío

**Funcionalidad:**
* Verifica el comportamiento cuando el servicio retorna un catálogo sin álbumes. Muestra título sin mensaje de error, mantiene navegación visible.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-05](ruta/a/E2E-HU001-05_test.png) | ![Device E2E-HU001-05](ruta/a/E2E-HU001-05_device.png) |

---

### E2E-HU001-06: Visualización Detallada de Álbumes

**Funcionalidad:**
* Verifica que cada álbum muestra correctamente nombre, imagen y artistas con formato consistente en todo el catálogo.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-06](ruta/a/E2E-HU001-06_test.png) | ![Device E2E-HU001-06](ruta/a/E2E-HU001-06_device.png) |

---

### E2E-HU001-07: Navegación en el Catálogo (Desplazamiento)

**Funcionalidad:**
* Verifica que el usuario puede desplazarse fluidamente por el catálogo para ver todos los álbumes disponibles mediante scroll.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-07](ruta/a/E2E-HU001-07_test.png) | ![Device E2E-HU001-07](ruta/a/E2E-HU001-07_device.png) |

---

### E2E-HU001-08: Visualización de Álbum sin Artista Conocido

**Funcionalidad:**
* Verifica el manejo correcto de álbumes sin información de artista, mostrando "Artista desconocido" sin presentar errores.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-08](ruta/a/E2E-HU001-08_test.png) | ![Device E2E-HU001-08](ruta/a/E2E-HU001-08_device.png) |

---

### E2E-HU001-09: Visualización de Álbum con Múltiples Artistas

**Funcionalidad:**
* Verifica que se muestran correctamente álbumes con múltiples artistas asociados, con formato apropiado para múltiples performers.

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---: |
| ![Test E2E-HU001-09](ruta/a/E2E-HU001-09_test.png) | ![Device E2E-HU001-09](ruta/a/E2E-HU001-09_device.png) |

---

### E2E-HU001-10: Presencia de Barra de Navegación

**Funcionalidad:**
* Verifica que la barra de navegación inferior es visible e interactuable con pestañas: "Álbumes", "Artistas", "Coleccionistas" y "Perfil".

| Resultado Test (Compose) | Vista en Dispositivo |
| :---: | :---