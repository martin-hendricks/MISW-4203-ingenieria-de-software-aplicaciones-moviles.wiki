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

## Coroutines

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