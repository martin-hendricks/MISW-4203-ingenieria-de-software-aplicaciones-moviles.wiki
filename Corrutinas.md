# Implementación Coroutines

##  Archivos Creados

### 1. **Utilidades de Corrutinas**
-  `utils/DispatcherProvider.kt` - Proveedor de dispatchers para testing
-  `utils/CoroutineUtils.kt` - Funciones utilitarias para retry y manejo de errores

### 2. **ViewModels Mejorados**
-  `viewmodels/AlbumViewModel.kt` - Mejorado con retry, timeout y estados avanzados
-  `viewmodels/MusicianViewModel.kt` - Mejorado con carga paralela de premios

### 3. **Documentación y Ejemplos**
-  `COROUTINES_IMPROVEMENTS.md` - Documentación completa de mejoras
-  `examples/CoroutineExamples.kt` - Ejemplos de uso en la UI

##  Mejoras Implementadas

### AlbumViewModel
```kotlin
*  Retry automático (hasta 3 intentos)
*  Backoff exponencial (1s, 2s, 4s)
*  Timeout de 30 segundos
*  Estado Empty para listas vacías
*  Indicador isRefreshing para pull-to-refresh
*  Métodos retryLoadAlbums() y retryLoadAlbumDetail()
*  Manejo de errores específico y detallado
```

### MusicianViewModel
```kotlin
*  Carga paralela de premios con async/await
*  Retry automático con backoff exponencial
*  Timeout de 30 segundos
*  Estado Empty para listas vacías
*  Optimización: Todos los premios se cargan simultáneamente
*  Actualización de estado única (evita múltiples renders)
```

## Uso en la UI

### Ejemplo de Screen con Estados Mejorados
```kotlin
@Composable
fun AlbumListScreen(viewModel: AlbumViewModel = viewModel()) {
    val uiState by viewModel.uiState.collectAsState()
    val isRefreshing by viewModel.isRefreshing.collectAsState()
    
    when (val state = uiState) {
        is AlbumUiState.Loading -> LoadingIndicator()
        is AlbumUiState.Success -> AlbumList(state.albums)
        is AlbumUiState.Error -> ErrorView(
            message = state.message,
            onRetry = { viewModel.retryLoadAlbums() }
        )
        is AlbumUiState.Empty -> EmptyState()
    }
}
```

## Testing

### Dispatcher para Tests
```kotlin
class TestDispatcherProvider : DispatcherProvider {
    private val testDispatcher = UnconfinedTestDispatcher()
    override val main = testDispatcher
    override val io = testDispatcher
    override val default = testDispatcher
    override val unconfined = testDispatcher
}
```

## Constantes Configurables

```kotlin
companion object {
    private const val NETWORK_TIMEOUT_MS = 30_000L      // 30 segundos
    private const val MAX_RETRY_ATTEMPTS = 3            // 3 intentos
    private const val RETRY_DELAY_MS = 1000L            // 1 segundo base
}
```

## Conceptos Aplicados

### 1. Retry con Backoff Exponencial
- Primera falla: espera 1s
- Segunda falla: espera 2s
- Tercera falla: espera 4s
- Mejora la confiabilidad sin sobrecargar el servidor

### 2. Carga Paralela
- Múltiples operaciones independientes se ejecutan simultáneamente
- Usa `async` para iniciar y `awaitAll()` para esperar resultados
- Reduce drásticamente el tiempo de carga

### 3. Timeout
- Previene que operaciones se cuelguen indefinidamente
- Proporciona feedback al usuario
- Permite reintentar operaciones que toman demasiado tiempo

### 4. Estados Granulares
- Loading: Cargando datos
- Success: Datos disponibles
- Error: Algo falló (con opción de retry)
- Empty: Sin datos (diferente de error)


