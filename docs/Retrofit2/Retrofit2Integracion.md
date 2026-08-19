# Integración de Retrofit 2

## Ejemplo de respuesta JSON

La API devuelve una estructura similar a la siguiente:

```json
[
  {
    "director": "Francis Ford Coppola",
    "id": 0,
    "image": "godfather",
    "name": "El Padrino",
    "rate": "10/10",
    "synopsis": "América, años 40. Don Vito Corleone..."
  },
  ...
]
```

---

## 1. Crear nuevo modelo de datos `FilmRemote` con `@SerializedName`

Es una buena práctica separar el modelo de dominio del modelo de datos remoto. Usamos `@SerializedName` para mapear los campos del JSON con las propiedades de nuestra clase.

```kotlin
data class FilmRemote(
    @SerializedName("id")
    val id: Int,
    @SerializedName("name")
    val name: String,
    @SerializedName("director")
    val director: String,
    @SerializedName("rate")
    val rate: String,
    @SerializedName("image")
    val image: String,
    @SerializedName("synopsis")
    val synopsis: String
)
```

---

## 2. Crear `FilmApiClient` y operación `getNewFilms`

Definimos la interfaz que Retrofit utilizará para generar las peticiones HTTP. Usamos la anotación `@GET` y marcamos la función como `suspend` para usar coroutines.

```kotlin
interface FilmApiClient {

    @GET("films/-Mk8-Ge1Bs8EgrWMM4uV.json")
    suspend fun getNewFilms(): Response<List<FilmRemote>>

}
```

---

## 3. Consumir Retrofit desde `FilmsService`

El servicio se encarga de realizar la llamada utilizando el cliente generado por Retrofit y manejar la respuesta en un hilo de IO.

```kotlin
class FilmsService {

    private val retrofit = RetrofitBuilder.build()

    suspend fun get(): List<FilmRemote> {
        return withContext(Dispatchers.IO) {
            val response = retrofit.create(FilmApiClient::class.java).getNewFilms()
            response.body() ?: emptyList()
        }
    }
}
```
