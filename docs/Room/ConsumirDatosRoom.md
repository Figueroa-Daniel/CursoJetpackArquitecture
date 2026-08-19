# Aplicando Room (Parte 2 - Consumir datos)

## Crear instancia de Room en Application

Al no tener inyección de dependencias, no podemos acceder al **Context** desde una clase Repository. Para instanciar Room necesitamos tener el Context. Como solución temporal, antes de implementar inyección de dependencias, se propone instanciar Room desde la clase `FilmApp` que sí contiene Context para poder acceder a ella desde cualquier lugar de la aplicación. Esta solución no es una buena práctica pero nos va a permitir avanzar en nuestro proyecto sin romper la arquitectura.

```kotlin
class FilmApp : Application() {

    companion object {
        lateinit var instance: FilmApp
            private set
    }

    lateinit var room : FilmDb

    override fun onCreate() {
        super.onCreate()
        room = Room
            .databaseBuilder(this, FilmDb::class.java, "films")
            .build()
        instance = this
    }
}
```

## Crear `FavoritesRepository` con operaciones de consulta a DAOs

```kotlin
class FavoritesRepository {

    private val database: FilmDao = FilmApp.instance.room.filmDao()

    suspend fun get(): List<Film> = database.get().toFilms()

    suspend fun save(film: Film) {
        database.insert(film.toEntity())
    }

    suspend fun exist(film: Film): Boolean =
        database.getById(film.id) != null

    suspend fun remove(film: Film) {
        database.removeById(film.id)
    }
}
```

## Crear mappers de `FilmEntity` a `Film` y viceversa

```kotlin
private fun Film.toEntity(): FilmEntity =
    FilmEntity(
        id = this.id,
        name = this.name,
        director = this.director,
        rate = this.rate,
        image = this.image,
        synopsis = this.synopsis
    )

private fun FilmEntity.toFilm(): Film =
    Film(
        id = this.id,
        name = this.name,
        director = this.director,
        rate = this.rate,
        image = this.image,
        synopsis = this.synopsis
    )

private fun List<FilmEntity>.toFilms(): List<Film> =
    this.map { it.toFilm() }
```
