# HU01: Consultar Catálogo de Álbumes

## 1. Carga Exitosa del Listado de Álbumes
**Objetivo:** Verificar que los álbumes se muestren correctamente cuando la API retorna datos exitosamente.

**Precondiciones:**
- La aplicación está instalada y abierta
- El usuario tiene conexión a internet
- La API está disponible y retorna una lista de álbumes

**Pasos:**
1. El usuario accede a la pantalla de catálogo de álbumes
2. El sistema realiza la solicitud a la API

**Resultado esperado:**
- Se visualiza un listado de álbumes
- Cada álbum muestra: nombre, imagen de portada y artistas
- No hay mensaje de error
- El listado es desplazable cuando hay múltiples álbumes

---

## 2. Visualización del Indicador de Carga
**Objetivo:** Verificar que se muestre un indicador de carga mientras se obtienen los datos de la API.

**Precondiciones:**
- La aplicación está abierta
- Existe conexión a internet
- La API está disponible pero con latencia simulada

**Pasos:**
1. El usuario accede a la pantalla de catálogo de álbumes
2. Se observa el comportamiento durante la solicitud a la API

**Resultado esperado:**
- Se muestra un indicador de carga (spinner, skeleton, o progreso)
- El indicador desaparece cuando los datos se cargan completamente
- El indicador es visible durante al menos 1 segundo

---

## 3. Visualización del Estado de Error
**Objetivo:** Verificar que se muestre un mensaje de error y un botón de reintentar cuando la API falla.

**Precondiciones:**
- La aplicación está abierta
- La API no está disponible o retorna un error (4xx, 5xx)
- El usuario tiene conexión a internet

**Pasos:**
1. El usuario accede a la pantalla de catálogo de álbumes
2. La API retorna un error

**Resultado esperado:**
- Se muestra un mensaje de error descriptivo
- Se visualiza un botón de "Reintentar"
- El listado de álbumes no se muestra
- El mensaje es claro y ayuda al usuario a entender el problema

---

## 4. Funcionalidad de Reintentar después de Error
**Objetivo:** Verificar que al presionar el botón de reintentar, se recarguen los álbumes después de un error.

**Precondiciones:**
- El usuario está en la pantalla de catálogo con mensaje de error
- El botón de reintentar es visible
- La API ahora está disponible

**Pasos:**
1. El usuario presiona el botón de "Reintentar"
2. El sistema realiza una nueva solicitud a la API

**Resultado esperado:**
- Se muestra nuevamente el indicador de carga
- Los álbumes se cargan correctamente
- El mensaje de error desaparece
- El listado se muestra sin errores

---

## 5. Manejo de Lista Vacía
**Objetivo:** Verificar el comportamiento cuando la API retorna una lista vacía de álbumes.

**Precondiciones:**
- La aplicación está abierta
- La API retorna una respuesta exitosa pero sin álbumes
- No hay errores de conectividad

**Pasos:**
1. El usuario accede a la pantalla de catálogo de álbumes
2. La API retorna una lista vacía

**Resultado esperado:**
- Se muestra un mensaje indicando que no hay álbumes disponibles
- No se visualiza un indicador de carga
- El listado no muestra ningún elemento
- Se puede mostrar un ícono o imagen sugerente

---

## 6. Visualización de Información del Álbum
**Objetivo:** Verificar que cada álbum muestre correctamente su nombre, imagen de portada y artistas.

**Precondiciones:**
- La aplicación muestra el listado de álbumes cargado correctamente
- Los datos retornados por la API contienen: nombre, portada y artistas

**Pasos:**
1. El usuario observa los álbumes en el listado

**Resultado esperado:**
- El nombre del álbum se muestra correctamente
- La imagen de portada se carga y se visualiza sin distorsiones
- Los artistas se muestran de forma legible
- El diseño es responsive y se adapta al tamaño de pantalla

---

## 7. Botón Agregar Visible para Rol Coleccionista
**Objetivo:** Verificar que el botón de agregar álbum sea visible para usuarios con rol de coleccionista.

**Precondiciones:**
- El usuario ha iniciado sesión con rol de "coleccionista"
- La aplicación muestra el listado de álbumes

**Pasos:**
1. El usuario con rol coleccionista accede al catálogo de álbumes
2. Se observa la interfaz en cada álbum

**Resultado esperado:**
- En cada álbum se visualiza un botón de "Agregar" o "+"
- El botón es claramente identificable
- El botón es interactivo y funcional
- El botón está presente en todos los álbumes

---

## 8. Botón Agregar Oculto para Rol Visitante
**Objetivo:** Verificar que el botón de agregar álbum no sea visible para usuarios visitantes.

**Precondiciones:**
- El usuario accede como "visitante" (sin autenticación o rol limitado)
- La aplicación muestra el listado de álbumes

**Pasos:**
1. El usuario visitante accede al catálogo de álbumes
2. Se observa la interfaz en cada álbum

**Resultado esperado:**
- El botón de "Agregar" no se muestra en ningún álbum
- Solo se visualiza la información del álbum (nombre, portada, artistas)
- No hay acceso a funcionalidades de edición o adición

---

## 9. Presencia de la Barra de Navegación
**Objetivo:** Verificar que la barra de navegación inferior esté presente en la pantalla de catálogo.

**Precondiciones:**
- La aplicación está abierta
- El usuario está en la pantalla de catálogo de álbumes

**Pasos:**
1. El usuario observa la estructura de la aplicación
2. Se verifica la presencia de los elementos de navegación

**Resultado esperado:**
- La barra de navegación es visible en la parte inferior
- Contiene los elementos de navegación esperados
- Permite navegar a otras secciones de la aplicación
- La barra permanece visible al desplazarse por la lista

---

## 10. Desplazamiento del Listado de Álbumes
**Objetivo:** Verificar que el listado se desplace correctamente cuando hay múltiples álbumes.

**Precondiciones:**
- La aplicación muestra más de 5 álbumes
- El listado está completamente cargado
- El dispositivo tiene un tamaño de pantalla estándar

**Pasos:**
1. El usuario accede al catálogo de álbumes
2. El usuario realiza scroll hacia abajo y hacia arriba

**Resultado esperado:**
- El listado se desplaza suavemente
- Se pueden visualizar todos los álbumes disponibles
- El scroll es fluido sin saltos ni congelaciones
- Los elementos no se superponen durante el desplazamiento
- El desplazamiento es natural según las gestos de Android

---

## Casos Adicionales Recomendados

### 11. Manejo de Pérdida de Conectividad
**Objetivo:** Verificar el comportamiento cuando se pierde la conexión a internet durante la carga.

**Resultado esperado:**
- Se muestra un mensaje indicando la falta de conectividad
- Se ofrece opción de reintentar cuando la conectividad se restaure

---

### 12. Validación de Imágenes Rotas
**Objetivo:** Verificar que se maneje correctamente cuando una imagen de portada no carga.

**Resultado esperado:**
- Se muestra una imagen por defecto o placeholder
- El nombre y artistas del álbum siguen siendo visibles
- No afecta al resto del listado

---

### 13. Rendimiento con Gran Cantidad de Álbumes
**Objetivo:** Verificar que el listado se carga y desplaza correctamente con 100+ álbumes.

**Resultado esperado:**
- La aplicación no se congela
- El desplazamiento es fluido
- El consumo de memoria es razonable
