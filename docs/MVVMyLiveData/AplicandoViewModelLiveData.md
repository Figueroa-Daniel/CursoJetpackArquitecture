# Aplicando ViewModel y LiveData

## Creación de directorios

*   **data**: Modelo de datos y clases para obtener datos.
*   **view**: Vistas, Activities, Fragments y Adapters.
*   **viewmodel**: ViewModels.

---

## Configuración

Incluir las siguientes librerías en el fichero `build.gradle`:

```groovy
implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.3.1'
implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.3.1'
implementation 'androidx.activity:activity-ktx:1.3.1'
implementation 'androidx.fragment:fragment-ktx:1.3.6'
```

---

## Crear NewsViewModel y newsLiveData

```kotlin
class NewsViewModel : ViewModel() {

    val newsLiveData = MutableLiveData<List<Film>>()
    private val newFilmsRepository: NewFilmsRepository = NewFilmsRepository()

    fun onViewCreated() {
        val news = newFilmsRepository.get()
        newsLiveData.postValue(news)
    }
}
```

---

## Iniciar NewsViewModel y observar newsLiveData

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
    super.onViewCreated(view, savedInstanceState)
    
    newsViewModel.onViewCreated()
    
    newsViewModel.newsLiveData.observe(viewLifecycleOwner) { films ->
        with(binding.recyclerNews) {
            layoutManager = LinearLayoutManager(context, LinearLayoutManager.VERTICAL, false)
            adapter = FilmsAdapter(films) { film ->
                val intentDetail = Intent(context, DetailActivity::class.java)
                intentDetail.putExtra(EXTRA, film)
                startActivity(intentDetail)
            }
        }
    }
}
```
