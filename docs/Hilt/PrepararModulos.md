# Preparar Módulos de Hilt

## Crear directorio `di` y clase `AppModule` con `@Provides`

Para aquellas dependencias que no podemos anotar con `@Inject constructor` (porque pertenecen a librerías externas como Retrofit o Room), debemos crear un módulo de Hilt.

*   **`@Module`**: Indica que la clase es un módulo de Hilt.
*   **`@InstallIn`**: Indica el alcance (scope) de las instancias provistas en el módulo. Por ejemplo, `SingletonComponent::class` para un alcance a nivel de toda la aplicación.

```kotlin
@Module
@InstallIn(SingletonComponent::class)
class AppModule {

    @Singleton
    @Provides
    fun provideApiServiceClient(): FilmApiClient =
        RetrofitBuilder.build()
            .create(FilmApiClient::class.java)

    @Singleton
    @Provides
    fun provideDbClient(application: Application): FilmDao =
        Room.databaseBuilder(application, FilmDb::class.java, "films")
            .build()
            .filmDao()
}
```

---

## Eliminar instancia de Room en `Application`

Gracias a que ahora Hilt provee el `FilmDao` a través del `AppModule`, ya no es necesario instanciar Room manualmente en la clase `Application`. La clase queda limpia:

```kotlin
@HiltAndroidApp
class FilmApp : Application()
```

---

## Exponer dependencias en `FavoritesRepository` y `FilmsService`

Ahora podemos inyectar las dependencias externas (producidas por el `AppModule`) directamente en los constructores de nuestros servicios y repositorios.

```kotlin
class FilmsService @Inject constructor(  
    private val api: FilmApiClient  
) {
    // ....
}

class FavoritesRepository @Inject constructor(  
    private val database: FilmDao  
) {
    // ....
}    
```
