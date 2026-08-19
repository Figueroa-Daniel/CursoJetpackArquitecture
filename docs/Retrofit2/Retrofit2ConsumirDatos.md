# Consumir datos de Retrofit

## Consumir operación de FilmsService desde NewFilmsRepository + mappers con funciones de extensión

En el repositorio, llamamos al servicio y transformamos el modelo remoto (`FilmRemote`) al modelo de dominio (`Film`) utilizando funciones de extensión como mappers.

```kotlin
class NewFilmsRepository {

    private val api = FilmsService()

    suspend fun get(): List<Film> = api.get().toFilms()

    private fun FilmRemote.toFilm(): Film =
        Film(
            id = this.id,
            name = this.name,
            director = this.director,
            rate = this.rate,
            image = this.image,
            synopsis = this.synopsis
        )

    private fun List<FilmRemote>.toFilms(): List<Film> =
        this.map { it.toFilm() }
}
```

---

## Reorganizar paquetes en `data/api`

Para mantener el proyecto ordenado, creamos un nuevo paquete `data/api` y movemos las siguientes clases relacionadas con la red a él:

*   `FilmApiClient`
*   `FilmRemote`
*   `RetrofitBuilder`

![img.png](img.png)
