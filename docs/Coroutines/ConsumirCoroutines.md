# Consumir Coroutines (Parte 2 - Consumo)

## NewFilmsRepository con método suspend

Para poder llamar a una función de suspensión desde el repositorio, esta también debe ser marcada como `suspend`.

```kotlin
class NewFilmsRepository {

    private val api = FilmsService()

    suspend fun get(): List<Film> = api.get()
}
```

---

## Consumir coroutine a través del ViewModel con lifecycle-aware scopes

Para consumir la coroutine en el `ViewModel`, utilizaremos `viewModelScope`. Como mencionamos anteriormente, este scope usa por defecto `Dispatchers.Main`, por lo que podemos actualizar el `LiveData` directamente después de recibir el resultado de la función de suspensión.

```kotlin
class NewsViewModel : ViewModel() {

    val newsLiveData = MutableLiveData<List<Film>>()
    private val newFilmsRepository: NewFilmsRepository = NewFilmsRepository()

    fun getNews() {
        viewModelScope.launch {
            // La ejecución se suspende aquí hasta que el repositorio devuelva los datos
            val news = newFilmsRepository.get()
            
            // Una vez obtenidos los datos, actualizamos el LiveData
            newsLiveData.postValue(news)
        }
    }
}
```
