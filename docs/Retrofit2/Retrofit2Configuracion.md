# Configuración de Retrofit 2

## Añadir dependencias en build.gradle

```groovy
implementation 'com.squareup.retrofit2:retrofit:2.9.0'
implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
```

---

## Añadir permiso INTERNET a AndroidManifest.xml

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

---

## Crear clase RetrofitBuilder con la configuración de Retrofit

```kotlin
object RetrofitBuilder {

    fun build(): Retrofit =
        Retrofit.Builder()
            .baseUrl("https://jetpack-course-default-rtdb.firebaseio.com/")
            .addConverterFactory(GsonConverterFactory.create())
            .build()

}
```
