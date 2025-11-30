## Análisis de Perfilamiento y Consumo de Recursos

Como parte del proceso de aseguramiento de calidad y optimización de la aplicación Vinilos, se llevó a cabo un análisis exhaustivo de perfilamiento para evaluar el comportamiento y rendimiento del sistema durante la ejecución de sus principales funcionalidades. Este estudio permitó identificar patrones de consumo de recursos computacionales, uso de memoria y rendimiento general de la aplicación en condiciones de operación real.

### Metodología de Perfilamiento

El perfilamiento se realizó mediante el uso de Android Profiler integrado en Android Studio, una herramienta especializada que permite monitorear en tiempo real el consumo de recursos del sistema. Durante las pruebas, se ejecutaron sistemáticamente cada una de las funcionalidades implementadas en la aplicación, registrando métricas clave como:

- **Consumo de CPU**: Porcentaje de uso del procesador durante la ejecución de operaciones
- **Uso de Memoria**: Asignación de memoria RAM (heap) y patrones de recolección de basura (garbage collection)
- **Actividad de Red**: Transferencia de datos durante las peticiones HTTP/API
- **Renderizado de UI**: Tiempo de dibujado de frames y fluidez de la interfaz
- **Gestión de Corutinas**: Análisis del uso de coroutines para operaciones asíncronas, evaluando la eficiencia en el manejo de hilos y la respuesta del sistema durante tareas en segundo plano

### Funcionalidades Evaluadas

El análisis se centró en las principales funcionalidades de la aplicación, incluyendo la navegación entre módulos, carga de datos desde servicios remotos, renderizado de listas, gestión de formularios y otras operaciones críticas para la experiencia del usuario. Cada funcionalidad fue ejecutada múltiples veces para obtener datos representativos y consistentes.

A continuación se presentan los resultados detallados del perfilamiento organizados en las siguientes secciones:

1. **Perfilamiento por Funcionalidad**: Análisis del consumo de recursos durante la interacción con cada módulo de la aplicación
2. [**Análisis de Corutinas**](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Perfilamiento#perfilamiento-de-coroutines): Evaluación del comportamiento y eficiencia de las operaciones asíncronas implementadas mediante Kotlin Coroutines[Coroutines](https://github.com/martin-hendricks/MISW-4203-ingenieria-de-software-aplicaciones-moviles/wiki/Perfilamiento#perfilamiento-de-coroutines)


## Perfilamiento de Consumo de Recursos 

### Carga inicial, listado álbumes

<img width="719" height="289" alt="image" src="https://github.com/user-attachments/assets/b9b17e0f-329b-4fea-866a-a258c70e7ab4" />

### Detalle álbum

<img width="720" height="372" alt="image" src="https://github.com/user-attachments/assets/a9cef0d2-0d92-48e3-97ae-3a0dc7a2f172" />

### Cargando artistas

<img width="720" height="325" alt="image" src="https://github.com/user-attachments/assets/903065d4-7e94-4eba-a60a-fee443bf4f79" />

### Detalle de artistas

<img width="720" height="336" alt="image" src="https://github.com/user-attachments/assets/f06dc854-bedb-4de4-92c7-f5ee5596f625" />

### Listado coleccionistas

<img width="720" height="362" alt="image" src="https://github.com/user-attachments/assets/35c5c445-045b-4e5d-b8c1-0d8a9e46bdbb" />

### Detalle coleccionistas

<img width="720" height="356" alt="image" src="https://github.com/user-attachments/assets/cadb11c7-98e8-49e5-8226-37d564ccfc28" />

### Crear álbum

<img width="719" height="340" alt="image" src="https://github.com/user-attachments/assets/8555ceaf-88d7-41f5-bfe4-937b15cd2206" />

### Get mostrar listado albumes para asociarlo a artista

<img width="720" height="336" alt="image" src="https://github.com/user-attachments/assets/cb63aacb-2511-4326-ae2e-ca2615786359" />

### Guardar asociación álbum artista

<img width="720" height="367" alt="image" src="https://github.com/user-attachments/assets/5e483e98-b4ca-4f1e-9c9a-2536b06aa632" />

## Perfilamiento de Coroutines

### Lista de álbumes para seleccionar pantalla principal

<img width="720" height="379" alt="image" src="https://github.com/user-attachments/assets/397cf7b5-1d5f-4607-9ae7-fedff32797fd" />

### Crear Álbum

Crear en dao corrutine guardando en la base de datos  la operación de inserción en la base de datos Room, que es una operación bloqueante que debe ejecutarse en un thread de IO.

Queries de lectura → Dispatchers.Default (más eficiente para operaciones CPU-bound como parsear resultados)
Queries de escritura → [Dispatchers.IO](http://dispatchers.io/) (mejor para operaciones I/O bloqueantes)

<img width="720" height="382" alt="image" src="https://github.com/user-attachments/assets/966ac3d1-456d-4667-84b0-c7a976e90783" />

### Asociar álbum al artista

<img width="720" height="366" alt="image" src="https://github.com/user-attachments/assets/0358f012-b3d8-47fc-bf26-84700ac5ceba" />

<img width="720" height="394" alt="image" src="https://github.com/user-attachments/assets/6e7ca751-9259-4f07-bdbe-f2d96e924163" />

# Conclusiones

Se identifico el siguiente uso de los hilos y cuál aplicar según la necesidad.

### `Dispatchers.Default`
- **Uso**: Operaciones **CPU-intensive** (cálculos, procesamiento)
- **Room lo usa para**: Queries de **lectura** (parseo de resultados)
- **Thread pool**: Tamaño = número de CPU cores

### `Dispatchers.IO`
- **Uso**: Operaciones **I/O bloqueantes** (archivos, base de datos, red)
- **Room lo usa para**: Queries de **escritura** (insert, update, delete)
- **Thread pool**: Tamaño = 64+ threads