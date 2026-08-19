# ¿Qué es Retrofit 2?

**Retrofit 2** es una librería desarrollada por la empresa Square y recomendada por Google en su arquitectura Android que se encarga de facilitar la integración de una aplicación con un **API REST**. Retrofit 2 usa **OkHttp** para interactuar con el API y enviar peticiones.

Retrofit 2 soporta los tipos de operaciones REST: `GET`, `POST`, `PUT`, `PATCH` y `DELETE`.

Esta librería hace que descargar datos en formato XML o JSON desde un API sea muy sencillo. Una vez descargados dichos datos, son parseados en una `data class` (Kotlin) o `POJO` (Java) que debe definirse previamente para modelar las respuestas. Para el parseo de datos, Retrofit 2 soporta multitud de adaptadores para JSON o XML:

*   **Gson**: `com.squareup.retrofit2:converter-gson:2.9.0`
*   **Jackson**: `com.squareup.retrofit2:converter-jackson:2.9.0`
*   **Moshi**: `com.squareup.retrofit2:converter-moshi:2.9.0`
*   **Protobuf**: `com.squareup.retrofit2:converter-protobuf:2.9.0`
*   **Wire**: `com.squareup.retrofit2:converter-wire:2.9.0`
*   **Simple XML**: `com.squareup.retrofit2:converter-simplexml:2.9.0`

---

## Herramientas de Retrofit 2

Retrofit 2 ofrece multitud de herramientas:

*   **Interceptors**: Posibilidad de definir interceptores para sacar logs de contenido de peticiones o para realizar acciones antes y después de realizar una petición, como añadir cabeceras, etc.
*   **URL encoding**: Codificar parámetros en una petición `POST` de forma sencilla usando anotaciones como `@FormUrlEncoded` y `@FieldMap`.
*   **Fácil integración** con Rx y Coroutines.

En la siguiente lección se verá cómo integrar Retrofit 2 con coroutines de forma sencilla.
