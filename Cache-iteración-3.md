# Análisis de Implementación de Caché: Create Album y Associate Album to Musician

## Cache iteración 3

Este documento analiza en detalle la implementación de estrategias de caché en las funcionalidades de **Creación de Álbumes** (Create Album) y **Asociación de Álbum a Músico** (Associate Album to Musician), evaluando su correcta implementación, consistencia y oportunidades de mejora.

---

## 1. Creación de Álbumes (Create Album)

### 1.1. Flujo de Operación Completo

#### Paso 1: ViewModel - Llamada Inicial

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/AlbumViewModel.kt:284-323`

```kotlin
fun createAlbum(album: AlbumCreateDTO) {
    viewModelScope.launch(dispatcher) {
        _createAlbumUiState.value = CreateAlbumUiState.Loading

        try {
            withTimeout(NETWORK_TIMEOUT_MS) {
                repository.createAlbum(album)                    // 1. Crear álbum en backend
                    .onSuccess { createdAlbum ->
                        refreshAlbumsSync()                       // 2. Refrescar lista completa
                        _createAlbumUiState.value = CreateAlbumUiState.Success(createdAlbum)
                    }
                    .onFailure { exception ->
                        // Manejo de errores
                    }
            }
        } catch (e: TimeoutCancellationException) {
            _createAlbumUiState.value = CreateAlbumUiState.Error("Tiempo de espera agotado")
        }
    }
}
```

**Análisis:**
-  **Actualización de caché:** Se refresca la lista completa después de crear el álbum
-  **Sincronización:** Usa `refreshAlbumsSync()` para esperar a que termine el refresh antes de continuar
-  **Estado de éxito:** Solo se marca como exitoso después de actualizar el caché

#### Paso 2: Repository - Creación del Álbum

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/AlbumRepository.kt:144-160`

```kotlin
suspend fun createAlbum(album: AlbumCreateDTO): Result<Album> {
    return try {
        val response = apiService.createAlbum(album)              // 1. Llamada al backend
        if (response.isSuccessful && response.body() != null) {
            val createdAlbum = response.body()!!
            // Insertar el nuevo álbum en el caché inmediatamente
            withContext(Dispatchers.IO) {
                albumsDao.insert(createdAlbum)                    // 2. Inserción en caché local
            }
            Result.success(createdAlbum)
        } else {
            Result.failure(Exception("Error al crear álbum: ${response.code()}"))
        }
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

**Análisis:**
-  **Inserción inmediata:** El álbum se inserta en caché inmediatamente después de crearlo
-  **Dispatcher correcto:** Usa `Dispatchers.IO` para operación de base de datos
-  **Sincronización:** La inserción es parte del flujo principal (no se pierde)

#### Paso 3: ViewModel - Refresh Sincronizado

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/AlbumViewModel.kt:329-366`

```kotlin
private suspend fun refreshAlbumsSync() {
    _isRefreshing.value = true
    try {
        withTimeout(NETWORK_TIMEOUT_MS) {
            repository.refreshAlbums()                            // 1. Refrescar desde backend
                .onSuccess { albums ->
                    if (albums.isEmpty()) {
                        _uiState.value = AlbumUiState.Empty
                    } else {
                        _uiState.value = AlbumUiState.Success(albums)
                    }
                }
                .onFailure { exception ->
                    // Manejo de errores
                }
        }
    } catch (e: TimeoutCancellationException) {
        _uiState.value = AlbumUiState.Error("Tiempo de espera agotado al refrescar")
    } finally {
        _isRefreshing.value = false
    }
}
```

#### Paso 4: Repository - Refresh de Lista

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/AlbumRepository.kt:79-105`

```kotlin
suspend fun refreshAlbums(): Result<List<Album>> {
    return try {
        // Verificar conectividad
        val cm = application.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
        if (cm.activeNetworkInfo?.type != ConnectivityManager.TYPE_WIFI &&
            cm.activeNetworkInfo?.type != ConnectivityManager.TYPE_MOBILE) {
            Result.failure(Exception("No hay conexión a internet"))
        } else {
            // Siempre obtener de la red
            val response = apiService.getAlbums()
            if (response.isSuccessful && response.body() != null) {
                val albums = response.body()!!
                // Limpiar caché anterior y guardar nuevos datos
                withContext(Dispatchers.IO) {
                    albumsDao.deleteAll()                         // 1. Limpiar caché viejo
                    albumsDao.insertAll(albums)                   // 2. Insertar datos frescos
                }
                Result.success(albums)
            } else {
                Result.failure(Exception("Error al obtener álbumes: ${response.code()}"))
            }
        }
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

**Análisis:**
-  **Limpieza completa:** Borra todos los álbumes antes de insertar los nuevos
-  **Datos frescos:** Garantiza que el caché tenga los datos más recientes del backend
-  **Sincronización:** Operaciones de DB en `Dispatchers.IO`

### 1.2. Estrategia de Caché en Create Album

#### Estrategia Implementada: **"Write-Through + Full Refresh"**

**Flujo:**
```
Usuario crea álbum
    ↓
[Backend] POST /albums → Álbum creado
    ↓
[Caché Local] INSERT nuevo álbum → Inserción inmediata
    ↓
[Backend] GET /albums → Lista completa actualizada
    ↓
[Caché Local] DELETE all + INSERT all → Reemplazo completo
    ↓
[UI] Muestra lista actualizada
```

#### Ventajas de esta Estrategia:

1. **Consistencia Garantizada:**
   - El refresh completo asegura que el caché coincida exactamente con el backend
   - No hay riesgo de datos desincronizados

2. **Doble Seguridad:**
   - Primera inserción: Disponibilidad inmediata del álbum
   - Refresh completo: Sincronización total con backend

3. **Manejo de Datos Relacionados:**
   - Si el backend añade campos calculados (ej: performerIds), el refresh los captura

4. **Simplicidad:**
   - No requiere lógica compleja de merge o actualización selectiva

---

## 2. Asociación de Álbum a Músico (Associate Album to Musician)

### 2.1. Flujo de Operación Completo

#### Paso 1: ViewModel - Llamada Inicial

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/MusicianViewModel.kt:324-354`

```kotlin
fun addAlbumToMusician(musicianId: Int, albumId: Int) {
    viewModelScope.launch(dispatcher) {
        _addAlbumToMusicianState.value = AddAlbumToMusicianUiState.Loading

        try {
            withTimeout(NETWORK_TIMEOUT_MS) {
                repository.addAlbumToMusician(musicianId, albumId)   // 1. Asociar en backend
                    .onSuccess {
                        _addAlbumToMusicianState.value = AddAlbumToMusicianUiState.Success(musicianId)
                        // Refrescar el detalle del músico desde la red
                        refreshMusicianDetail(musicianId)            // 2. Refrescar solo el músico
                    }
                    .onFailure { exception ->
                        // Manejo de errores
                    }
            }
        } catch (e: TimeoutCancellationException) {
            _addAlbumToMusicianState.value = AddAlbumToMusicianUiState.Error("Tiempo de espera agotado")
        }
    }
}
```

**Análisis:**
- **Actualización selectiva:** Solo refresca el músico afectado (no toda la lista)
- **Optimización:** No hace refresh innecesario de todos los músicos
- **Sin inserción directa:** No inserta directamente en caché como `createAlbum`

#### Paso 2: Repository - Asociación

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/MusicianRepository.kt:211-222`

```kotlin
suspend fun addAlbumToMusician(musicianId: Int, albumId: Int): Result<Unit> {
    return try {
        val response = apiService.addAlbumToMusician(musicianId, albumId)
        if (response.isSuccessful) {
            Result.success(Unit)                                  // Solo retorna éxito
        } else {
            Result.failure(Exception("Error al agregar álbum al músico: ${response.code()}"))
        }
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

**Análisis:**
- **Simplicidad:** Operación limpia enfocada solo en la asociación

#### Paso 3: ViewModel - Refresh del Músico

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/MusicianViewModel.kt:361-391`

```kotlin
fun refreshMusicianDetail(musicianId: Int) {
    viewModelScope.launch(dispatcher) {
        _musicianDetailState.value = MusicianDetailUiState.Loading

        try {
            withTimeout(NETWORK_TIMEOUT_MS) {
                repository.refreshMusician(musicianId)            // Refrescar desde red
                    .onSuccess { musician ->
                        _musicianDetailState.value = MusicianDetailUiState.Success(musician)
                    }
                    .onFailure { exception ->
                        // Manejo de errores
                    }
            }
        } catch (e: TimeoutCancellationException) {
            _musicianDetailState.value = MusicianDetailUiState.Error("Tiempo de espera agotado")
        }
    }
}
```

#### Paso 4: Repository - Refresh del Músico

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/MusicianRepository.kt:123-148`

```kotlin
suspend fun refreshMusician(id: Int): Result<Musician> {
    return try {
        // Verificar conectividad
        val cm = application.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
        if (cm.activeNetworkInfo?.type != ConnectivityManager.TYPE_WIFI &&
            cm.activeNetworkInfo?.type != ConnectivityManager.TYPE_MOBILE) {
            Result.failure(Exception("No hay conexión a internet"))
        } else {
            // Siempre obtener de la red
            val response = apiService.getMusician(id)
            if (response.isSuccessful && response.body() != null) {
                val musician = response.body()!!
                // Actualizar caché con los datos más recientes
                withContext(Dispatchers.IO) {
                    musiciansDao.insert(musician)                 // Actualizar en caché
                }
                Result.success(musician)
            } else {
                Result.failure(Exception("Error al obtener músico: ${response.code()}"))
            }
        }
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

**Análisis:**
- **Actualización de caché:** Actualiza el músico en caché después del refresh
- **Insert/Update:** Room maneja automáticamente insert o update según la clave primaria
- **Datos frescos:** Garantiza que el caché tenga el músico actualizado con el nuevo álbum

### 2.2. Estrategia de Caché en Associate Album to Musician

#### Estrategia Implementada: **"Lazy Write + Selective Refresh"**

#### Ventajas de esta Estrategia:

1. **✅ Optimización de Tráfico:**
   - Solo refresca el músico afectado
   - No recarga toda la lista de músicos

2. **✅ Optimización de Base de Datos:**
   - Solo actualiza un registro (el músico)
   - No borra ni reinserta toda la tabla

3. **✅ Precisión:**
   - El refresh asegura que los datos del músico estén actualizados
   - Captura cualquier cambio adicional que el backend haya hecho

4. **✅ Menor Latencia:**
   - GET de un solo músico es más rápido que GET de todos

---