# Configurar Hilt en build.gradle

## 1. Añadir `classpath` en `build.gradle` (proyecto/raíz)

Añadir `hilt-android-gradle-plugin` en el bloque de dependencias:

```groovy
dependencies {
    // ....
    classpath 'com.google.dagger:hilt-android-gradle-plugin:2.35.1'
}
```

## 2. Añadir plugin en `build.gradle` (módulo app)

Añadir `dagger.hilt.android.plugin`:

```groovy
plugins {
    // ....
    id 'dagger.hilt.android.plugin'
}
```

## 3. Añadir dependencias en `build.gradle` (módulo app)

```groovy
implementation 'com.google.dagger:hilt-android:2.35.1'
kapt 'com.google.dagger:hilt-compiler:2.35.1'
```

---

## Inicializar Hilt en la clase Application

Anotar la clase `Application` con `@HiltAndroidApp` para activar la generación de código de Hilt:

```kotlin
@HiltAndroidApp
class FilmApp : Application() {
    // ....
}
```

---

## Habilitar inyección en Activity y Fragment

Anotar las clases `Activity` y `Fragment` con `@AndroidEntryPoint` para permitir que Hilt inyecte dependencias en ellas:

```kotlin
@AndroidEntryPoint
class MainActivity : AppCompatActivity() {
    // ....
}

@AndroidEntryPoint
class NewFilmsFragment : Fragment() {
    // ....
}
```
