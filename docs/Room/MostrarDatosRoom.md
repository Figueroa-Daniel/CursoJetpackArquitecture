# Aplicando Room (Parte 3 - Mostrar datos)

## Crear `DetailViewModel`

Crear `DetailViewModel` para mediar entre el fragment de detalle `DetailFragment` y los datos del repository `FavoritesRepository`.

Este View Model va a servir a la vista un **LiveData** que le dirá el estado que tiene la película, en este caso si ha sido marcada o no como favorita. Además, permitirá a la vista mandar eventos si ha sido creada o se ha hecho click en el botón de añadir a favorita.

```kotlin
class DetailViewModel : ViewModel() {

    val isFavorite = MutableLiveData<Boolean>()
    private val favoritesRepository: FavoritesRepository = FavoritesRepository()

    fun onViewCreated(film: Film?) {
        film?.let {
            viewModelScope.launch {
                val exist = favoritesRepository.exist(it)
                isFavorite.postValue(exist)
            }
        }
    }

    fun onClickFavorite(film: Film) {
        viewModelScope.launch {
            if (favoritesRepository.exist(film)) {
                favoritesRepository.remove(film)
                isFavorite.postValue(false)
            } else {
                favoritesRepository.save(film)
                isFavorite.postValue(true)
            }
        }
    }
}
```

## Modificar `DetailFragment`

Modificar `DetailFragment` para integrarse con `DetailViewModel` y observar su correspondiente **LiveData**.

### 1. Instanciar `DetailViewModel`

```kotlin
private val detailViewModel: DetailViewModel by activityViewModels()
```

### 2. Mandar evento `onViewCreated` a `DetailViewModel`

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
      super.onViewCreated(view, savedInstanceState)
      val film = getFilmFromArguments()
      showContent(film)
      detailViewModel.onViewCreated(film)
}
```

### 3. Mandar evento `onClickFavorite` y observar cambios

Mandar el evento `onClickFavorite` a `DetailViewModel` al hacer click sobre `ivFav`. Observar valores a través del LiveData `isFavorite` y pintar de color amarillo `ivFav` si se observa un valor `true` (negro en caso contrario).

```kotlin
private fun showContent(film: Film?) {
    film?.let {
        binding.tvTitle.text = it.name
        binding.tvDirector.text = it.director
        binding.tvSynopsis.text = it.synopsis
        showIsFavorite(it)
        binding.ivFav.setOnClickListener {
            binding.ivFav.setColorFilter(Color.parseColor("#FFDAA95E"))
            detailViewModel.onClickFavorite(film)
        }
    }
}

private fun showIsFavorite(film: Film) {
    binding.ivFilm.setImageDrawable(getImageSrc(film.image, context))
    detailViewModel.isFavorite.observe(viewLifecycleOwner, { isFavorite ->
        if (isFavorite) {
            binding.ivFav.setColorFilter(Color.parseColor("#FFDAA95E"))
        } else {
            binding.ivFav.setColorFilter(Color.parseColor("#000000"))
        }
    })
}
```
