# ¿Qué son las coroutines?

Las coroutines son una utilidad de Android que simplifican muchísimo la ejecución de tareas en segundo plano. El principal objetivo de esta utilidad es evitar que el hilo principal de la aplicación quede bloqueado al realizar tareas asíncronas como accesos a bases de datos, llamadas a web services, etc.

Una de las ventajas de las coroutines es que permiten escribir el código asíncrono de forma secuencial, facilitando mucho la legibilidad del mismo y reduciendo su complejidad.

Para conseguir todo esto, las coroutines se basan en **funciones de suspensión**.

---

## Funciones de suspensión

Estas funciones tienen la capacidad de detener la ejecución de una coroutine en cualquier punto y devolver el resultado al hilo original.

Pueden ejecutarse en el hilo principal o en un hilo diferente dependiendo de cómo se configuren.

Es importante resaltar que estas funciones solo pueden ejecutarse dentro de una coroutine o dentro de otra función de suspensión. Para declarar una función de suspensión, solo es necesario usar la palabra reservada `suspend`.

```kotlin
suspend fun suspendFunction() : Int {
    // Async task
    return 0
}
```

Dentro de estas funciones se definirá la tarea que se quiera ejecutar en un hilo distinto. Para definir cómo se ejecutará es imprescindible definir el contexto de la coroutine.

---

## Contexto de la coroutine

El contexto de la coroutine es la configuración que indica cómo se ejecutará. Para ello, se usan los **Dispatchers** que se establecen a través del método `withContext`. Con esto, se puede hacer que las funciones de suspensión usen un hilo diferente:

```kotlin
suspend fun suspendFunction() = withContext(Dispatchers.IO) {
    return api.doOperation()
}
```

Utilizando `Dispatchers.IO`, se está usando un hilo en background para hacer la operación.

A continuación, se detalla el uso de los dispatchers principales:

*   **Main**: Este dispatcher indica que se use el hilo de la UI para ejecutar la coroutine.
*   **Default**: Este es el dispatcher que se utilizará para ejecutar la coroutine cuando no se defina uno previamente. Se utiliza para ejecutar tareas que hacen un uso intensivo de la CPU, como cálculos o algoritmos pesados.
*   **IO**: Ideal para ejecutar operaciones que bloquean el hilo principal mientras esperan la respuesta de otro sistema: accesos a bases de datos, peticiones a un API, consulta de sensores, etc. Estas operaciones no usan la CPU, por lo que se pueden tener muchas en ejecución al mismo tiempo (el tamaño de este grupo de hilos es de 64).

---

## Builders de Coroutines y Scope

Una vez especificada la configuración de las coroutines es momento de utilizar los **builders** para iniciarlas.

El builder más usado es `launch` y es la forma más sencilla de utilizar las coroutines. Esta operación demanda un **Scope**. A continuación se muestra un ejemplo usando el `GlobalScope`:

```kotlin
GlobalScope.launch(Dispatchers.Main) {
    // ...
}
```

`GlobalScope` es un scope general que se puede usar para cualquier coroutine que deba continuar con la ejecución mientras la aplicación se está ejecutando. Por lo tanto, no deben estar vinculados a ningún componente específico que pueda ser destruido.

Hay multitud de scopes e incluso existe la posibilidad de implementar scopes personalizados. En este curso nos centraremos en los *lifecycle-aware scopes*, en concreto en `viewModelScope`:

*   **ViewModelScope**: Cualquier coroutine que se lance dentro de este scope será cancelada automáticamente si la ejecución del `ViewModel` termina. Este scope es útil cuando la tarea se quiere ejecutar solo cuando el `ViewModel` está activo. Este scope usa por defecto `Dispatchers.Main`, por lo que no es necesario indicarlo dentro del método `launch`.

```kotlin
class MyViewModel: ViewModel() {
    init {
        viewModelScope.launch {
            // Coroutine that will be canceled when the ViewModel is cleared.                        
        }
    }
}
```

![img.png](img.png)

![img_1.png](img_1.png)

![img_2.png](img_2.png)





