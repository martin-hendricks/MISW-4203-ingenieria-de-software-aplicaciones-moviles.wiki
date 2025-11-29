# Informe de Uso de Corrutinas en la Aplicación Vinilos

## Corrutinas Iteración 3

Este documento analiza el uso de corrutinas de Kotlin en las diferentes funcionalidades de la aplicación Vinilos, verificando que todas las operaciones asíncronas se implementen correctamente siguiendo las mejores prácticas de Android.

---

## 1. Creación de Álbumes (Create Album)

### 1.1. AlbumViewModel - Método `createAlbum`

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/AlbumViewModel.kt:284-323`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 285:** Lanza corrutina con `viewModelScope.launch(dispatcher)`
- **Línea 289:** Aplica timeout de 30 segundos con `withTimeout(NETWORK_TIMEOUT_MS)`
- **Línea 290:** Llama al repositorio (función `suspend`)
- **Línea 294:** Llama a `refreshAlbumsSync()` para actualizar la lista
- **Línea 317:** Captura `TimeoutCancellationException` para manejo de timeouts

**Características destacadas:**
```kotlin
fun createAlbum(album: AlbumCreateDTO) {
    viewModelScope.launch(dispatcher) {
        _createAlbumUiState.value = CreateAlbumUiState.Loading

        try {
            withTimeout(NETWORK_TIMEOUT_MS) {
                repository.createAlbum(album)
                    .onSuccess { createdAlbum ->
                        refreshAlbumsSync()
                        _createAlbumUiState.value = CreateAlbumUiState.Success(createdAlbum)
                    }
                    .onFailure { exception ->
                        // Manejo de errores con mensajes personalizados
                    }
            }
        } catch (e: TimeoutCancellationException) {
            _createAlbumUiState.value = CreateAlbumUiState.Error("Tiempo de espera agotado")
        }
    }
}
```

### 1.2. AlbumRepository - Método `createAlbum`

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/AlbumRepository.kt:144-160`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 144:** Función declarada como `suspend`
- **Línea 146:** Realiza llamada de red al API service
- **Línea 150:** Usa `withContext(Dispatchers.IO)` para inserción en base de datos
- **Línea 151:** Operación de caché con `albumsDao.insert(createdAlbum)`

**Características destacadas:**
```kotlin
suspend fun createAlbum(album: AlbumCreateDTO): Result<Album> {
    return try {
        val response = apiService.createAlbum(album)
        if (response.isSuccessful && response.body() != null) {
            val createdAlbum = response.body()!!
            // Insertar en caché usando IO dispatcher
            withContext(Dispatchers.IO) {
                albumsDao.insert(createdAlbum)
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

---

## 2. Asociación de Álbum a Artista (Associate Album to Artist)

### 2.1. MusicianViewModel - Método `addAlbumToMusician`

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/MusicianViewModel.kt:324-354`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 325:** Lanza corrutina con `viewModelScope.launch(dispatcher)`
- **Línea 329:** Aplica timeout de 30 segundos con `withTimeout(NETWORK_TIMEOUT_MS)`
- **Línea 330:** Llama al repositorio (función `suspend`)
- **Línea 334:** Llama a `refreshMusicianDetail()` para actualizar datos del músico
- **Línea 350:** Captura `TimeoutCancellationException`

**Características destacadas:**
```kotlin
fun addAlbumToMusician(musicianId: Int, albumId: Int) {
    viewModelScope.launch(dispatcher) {
        _addAlbumToMusicianState.value = AddAlbumToMusicianUiState.Loading

        try {
            withTimeout(NETWORK_TIMEOUT_MS) {
                repository.addAlbumToMusician(musicianId, albumId)
                    .onSuccess {
                        _addAlbumToMusicianState.value = AddAlbumToMusicianUiState.Success(musicianId)
                        // Refrescar músico para mostrar el nuevo álbum
                        refreshMusicianDetail(musicianId)
                    }
                    .onFailure { exception ->
                        // Manejo de errores específicos
                    }
            }
        } catch (e: TimeoutCancellationException) {
            _addAlbumToMusicianState.value = AddAlbumToMusicianUiState.Error("Tiempo de espera agotado")
        }
    }
}
```

### 2.2. MusicianRepository - Método `addAlbumToMusician`

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/MusicianRepository.kt:211-222`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 211:** Función declarada como `suspend`
- **Línea 213:** Realiza llamada de red al API service

**Características destacadas:**
```kotlin
suspend fun addAlbumToMusician(musicianId: Int, albumId: Int): Result<Unit> {
    return try {
        val response = apiService.addAlbumToMusician(musicianId, albumId)
        if (response.isSuccessful) {
            Result.success(Unit)
        } else {
            Result.failure(Exception("Error al agregar álbum al músico: ${response.code()}"))
        }
    } catch (e: Exception) {
        Result.failure(e)
    }
}
```

---

## 3. Lista de Coleccionistas (Collector List)

### 3.1. CollectorViewModel - Método `loadCollectors`

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/CollectorViewModel.kt:84-102`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 85:** Lanza corrutina con `viewModelScope.launch(dispatcher)`
- **Línea 88:** Llama al repositorio (función `suspend`)
- **Línea 89-95:** Manejo de estados Success/Error

**Características destacadas:**
```kotlin
fun loadCollectors() {
    viewModelScope.launch(dispatcher) {
        _uiState.value = CollectorUiState.Loading
        try {
            val result = repository.getCollectors()
            result.onSuccess { collectors ->
                _uiState.value = CollectorUiState.Success(collectors)
            }.onFailure { exception ->
                _uiState.value = CollectorUiState.Error(
                    exception.message ?: "Error desconocido al cargar coleccionistas"
                )
            }
        } catch (e: Exception) {
            _uiState.value = CollectorUiState.Error(e.message ?: "Error desconocido")
        }
    }
}
```

### 3.2. CollectorRepository - Método `getCollectors`

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/CollectorRepository.kt:35-77`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 35:** Función declarada como `suspend`
- **Línea 37:** Usa `withContext(Dispatchers.IO)` para acceso a base de datos
- **Línea 52:** Realiza llamada de red al API service
- **Línea 61:** Usa acceso a base de datos con `collectorsDao.insertAll(collectors)`

---

## 4. Detalle de Coleccionista (Collector Detail)

### 4.1. CollectorViewModel - Método `loadCollectorDetail`

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/CollectorViewModel.kt:118-146`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 119:** Lanza corrutina con `viewModelScope.launch(dispatcher)`
- **Línea 122:** Llama al repositorio (función `suspend`)
- **Línea 123-139:** Manejo de estados y errores personalizados

### 4.2. CollectorViewModel - Método `loadAlbums`

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/CollectorViewModel.kt:163-246`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 164:** Lanza corrutina con `viewModelScope.launch`
- **Línea 211:** Usa `withContext(Dispatchers.IO)` para cargar álbumes
- **Línea 179:** Carga secuencial de álbumes (se podría optimizar con carga paralela)

**Características destacadas:**
```kotlin
fun loadAlbums(collectorAlbums: List<CollectorAlbum>) {
    viewModelScope.launch {
        collectorAlbums.forEach { collectorAlbum ->
            val albumId = collectorAlbum.album?.id ?: collectorAlbum.albumId ?: return@forEach

            // Cargar el álbum desde el API
            val result = withContext(Dispatchers.IO) {
                albumRepository.getAlbum(albumId)
            }

            result.onSuccess { album ->
                // Actualizar estado
            }.onFailure { exception ->
                // Manejo de errores
            }
        }
    }
}
```

### 4.3. CollectorRepository - Método `getCollector`

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/CollectorRepository.kt:84-119`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 84:** Función declarada como `suspend`
- **Línea 86:** Usa `withContext(Dispatchers.IO)` para acceso a caché
- **Línea 97:** Realiza llamada de red al API service
- **Línea 108:** Operación de caché con `collectorsDao.insert(collector)`

---

## 5. Lista de Artistas (Artist List)

### 5.1. MusicianViewModel - Método `loadMusicians`

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/MusicianViewModel.kt:113-143`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 114:** Lanza corrutina con `viewModelScope.launch(dispatcher)`
- **Línea 118:** Aplica timeout de 30 segundos con `withTimeout(NETWORK_TIMEOUT_MS)`
- **Línea 119:** Llama al repositorio (función `suspend`)
- **Línea 132-134:** Implementa retry automático con `delay(RETRY_DELAY_MS)`
- **Línea 128:** Delega manejo de errores a `handleLoadError()`

**Características destacadas:**
```kotlin
fun loadMusicians(retryCount: Int = 0) {
    viewModelScope.launch(dispatcher) {
        _uiState.value = MusicianUiState.Loading

        try {
            withTimeout(NETWORK_TIMEOUT_MS) {
                repository.getMusicians()
                    .onSuccess { musicians ->
                        if (musicians.isEmpty()) {
                            _uiState.value = MusicianUiState.Empty
                        } else {
                            _uiState.value = MusicianUiState.Success(musicians)
                        }
                    }
                    .onFailure { exception ->
                        handleLoadError(exception, retryCount)
                    }
            }
        } catch (e: TimeoutCancellationException) {
            if (retryCount < MAX_RETRY_ATTEMPTS) {
                delay(RETRY_DELAY_MS)
                loadMusicians(retryCount + 1)
            } else {
                _uiState.value = MusicianUiState.Error(
                    "Tiempo de espera agotado después de $MAX_RETRY_ATTEMPTS intentos",
                    canRetry = true
                )
            }
        }
    }
}
```

### 5.2. MusicianRepository - Método `getMusicians`

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/MusicianRepository.kt:36-83`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 36:** Función declarada como `suspend`
- **Línea 52:** Usa `withContext(Dispatchers.IO)` para acceso a base de datos
- **Línea 66:** Realiza llamada de red al API service
- **Línea 70:** Operación de caché con `musiciansDao.insertAll(musicians)`

---

## 6. Detalle de Artista (Artist Detail)

### 6.1. MusicianViewModel - Método `loadMusicianDetail`

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/MusicianViewModel.kt:194-218`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 195:** Lanza corrutina con `viewModelScope.launch(dispatcher)`
- **Línea 198:** Llama al repositorio (función `suspend`)
- **Línea 199-216:** Manejo de estados Success/Error con mensajes personalizados

### 6.2. MusicianViewModel - Método `loadPrizes` (Carga Paralela)

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/MusicianViewModel.kt:227-309`

**Uso de Corrutinas:** SÍ (con carga paralela optimizada)

**Detalles de implementación:**
- **Línea 228:** Lanza corrutina con `viewModelScope.launch(dispatcher)`
- **Línea 238:** Aplica timeout global con `withTimeout(NETWORK_TIMEOUT_MS)`
- **Línea 262:** Usa `async(Dispatchers.IO)` para carga paralela de premios
- **Línea 272:** Usa `awaitAll()` para esperar todas las cargas en paralelo
- **Línea 296:** Captura `TimeoutCancellationException`

**Características destacadas (Carga Paralela):**
```kotlin
fun loadPrizes(performerPrizes: List<PerformerPrize>) {
    viewModelScope.launch(dispatcher) {
        try {
            withTimeout(NETWORK_TIMEOUT_MS) {
                val prizeJobs = performerPrizes.mapNotNull { performerPrize ->
                    val prizeId = performerPrize.prize?.id ?: return@mapNotNull null

                    // Crear tarea asíncrona para cada premio
                    async(Dispatchers.IO) {
                        val result = prizeRepository.getPrize(prizeId)
                        prizeId to result
                    }
                }

                // Esperar a que se completen TODAS las cargas en paralelo
                val results = prizeJobs.awaitAll()

                // Procesar resultados
                results.forEach { (prizeId, result) ->
                    // Actualizar estado
                }
            }
        } catch (e: TimeoutCancellationException) {
            // Manejo de timeout
        }
    }
}
```

### 6.3. MusicianRepository - Métodos

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/MusicianRepository.kt`

**Uso de Corrutinas:** SÍ

**Métodos implementados:**
- **`getMusician`** (líneas 90-115): `suspend` con `withContext(Dispatchers.IO)` para caché
- **`refreshMusician`** (líneas 123-148): `suspend` con forzado de actualización desde red

---

## 7. Perfil de Usuario (Profile)

### 7.1. ProfileViewModel - Método `selectRole`

**Ubicación:** `app/src/main/java/com/miso/vinilos/viewmodels/ProfileViewModel.kt:34-38`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 35:** Lanza corrutina con `viewModelScope.launch`
- **Línea 36:** Llama al repositorio (función `suspend`)

**Características destacadas:**
```kotlin
fun selectRole(role: UserRole) {
    viewModelScope.launch {
        repository.saveUserRole(role)
    }
}
```

### 7.2. UserPreferencesRepository - Método `saveUserRole`

**Ubicación:** `app/src/main/java/com/miso/vinilos/model/repository/UserPreferencesRepository.kt:49-53`

**Uso de Corrutinas:** SÍ

**Detalles de implementación:**
- **Línea 49:** Función declarada como `suspend`
- **Línea 50:** Usa `dataStore.edit` que es una función `suspend` de DataStore

**Características destacadas:**
```kotlin
suspend fun saveUserRole(role: UserRole) {
    context.dataStore.edit { preferences ->
        preferences[USER_ROLE_KEY] = role.name
    }
}
```

### 7.3. Conclusión sobre Profile

**❌ NO requiere conexión al backend**

El módulo de perfil (Profile) NO realiza llamadas al backend. Su única función es:
- **Almacenar localmente** el rol seleccionado por el usuario (Visitante o Coleccionista)
- **Persistir datos** usando DataStore (almacenamiento local de Android)
- **No requiere** operaciones de red

**Por lo tanto:** Aunque usa corrutinas correctamente para operaciones asíncronas (escritura en DataStore), NO necesita implementar llamadas al backend ya que es un módulo puramente local.



