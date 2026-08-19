# Aplicando Room (Parte 1 - Configuración e Integración)

## Añadir configuración de Room a build.gradle

1. **Añadir plugin kotlin-kapt**:

```groovy
plugins {
    id 'com.android.application'
    id 'kotlin-android'
    id 'kotlin-parcelize'
    id 'kotlin-kapt'
}
```

2. **Añadir dependencias**:

```groovy
implementation "androidx.room:room-ktx:2.3.0"
kapt "androidx.room:room-compiler:2.3.0"
```

## Organización de paquetes `data/database`

Crear nuevo directorio **database** dentro de **data** que albergará todas las clases relativas al manejo de bases de datos.

## Crear y anotar la Entidad `FilmEntity`

```kotlin
@Entity(tableName = "FAVORITES")
data class FilmEntity(

    @PrimaryKey
    @ColumnInfo(name = "id")
    val id: Int,

    @ColumnInfo(name = "name")
    val name: String,

    @ColumnInfo(name = "director")
    val director: String,

    @ColumnInfo(name = "rate")
    val rate: String,

    @ColumnInfo(name = "image")
    val image: String,

    @ColumnInfo(name = "synopsis")
    val synopsis: String

)
```

## Crear el DAO `FilmDao` con las operaciones necesarias para consultar datos

```kotlin
@Dao
interface FilmDao {

    @Query("SELECT * FROM FAVORITES")
    suspend fun get(): List<FilmEntity>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(film: FilmEntity)

    @Query("SELECT * FROM FAVORITES WHERE id = :filmId")
    suspend fun getById(filmId: Int): FilmEntity?

    @Query("DELETE FROM FAVORITES WHERE id = :filmId")
    suspend fun removeById(filmId: Int)
}
```

## Crear la Database Class `FilmDb` con la configuración de la base de datos

```kotlin
@Database(
    entities = [FilmEntity::class],
    version = 1
)
abstract class FilmDb : RoomDatabase() {
    abstract fun filmDao(): FilmDao
}
```
