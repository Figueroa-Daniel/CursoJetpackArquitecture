# Exponer Dependencias con Hilt

Preparar las clases para ser inyectadas y para permitir que otros componentes se inyecten en ellas.

## Preparar clases para la inyección

Debemos añadir la anotación `@Inject constructor()` en los ViewModels, clases Repository y en `FilmsService`. 

Es importante exponer las dependencias que necesita cada módulo por constructor, excepto aquellas que no están bajo nuestro control (como `FilmDao` y `FilmApiClient`), las cuales se tratarán en módulos de Hilt más adelante.

---

## ViewModels

Utilizamos la anotación `@HiltViewModel` junto con `@Inject constructor` para permitir que Hilt gestione la creación de los ViewModels y sus dependencias.

```kotlin
@HiltViewModel  
class NewsViewModel @Inject constructor(  
    private val repository: NewFilmsRepository  
): ViewModel() {
    // ....
}

@HiltViewModel  
class FavsViewModel @Inject constructor(  
    private val favsRepository: FavoritesRepository  
): ViewModel() {
    // ....
}

@HiltViewModel
class DetailViewModel @Inject constructor(
    private val favoritesRepository: FavoritesRepository
): ViewModel() {
    // ....
}
```

---

## Repositories

Añadimos `@Inject constructor` para que Hilt sepa cómo instanciar los repositorios y proveer sus dependencias (como el servicio de API).

```kotlin
class FavoritesRepository @Inject constructor() {
    // ....
}

class NewFilmsRepository @Inject constructor(  
    private val api: FilmsService  
) {
    // ....
}
```

---

## Services

Incluso las clases de servicio que no tienen dependencias externas deben marcar su constructor con `@Inject` para ser "descubribles" por Hilt.

```kotlin
class FilmsService @Inject constructor() {  
    // ....
}
```
