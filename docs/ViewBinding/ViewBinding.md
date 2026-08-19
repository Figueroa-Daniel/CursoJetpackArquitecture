# Contenido de la lección

## ¿Qué es ViewBinding?

View Binding introduce una nueva manera de reemplazar la forma en la que se accede a las vistas XML desde el código evitando usar `findViewById`.

`findViewById` es la fuente de muchos errores. Es muy fácil intentar acceder a un id que no existe en la vista XML dando lugar a un `NullPointerException` posteriormente. View Binding ofrece las siguientes ventajas:

*   **Seguridad de tipos:** Los tipos de las propiedades que expone siempre corresponden con los tipos definidos en el layout. Si se define un `TextView` en el layout, View Binding expondrá una propiedad `TextView`.
*   **Seguridad ante valores null:** Para layouts definidos en múltiples configuraciones, View Binding puede detectar si la vista está presente solo en determinadas configuraciones y crear propiedades `@Nullable`.

View Binding auto-genera clases Java que reemplazan la necesidad de usar `findViewById`. En concreto, genera una clase Java por cada layout XML mapeando los nombres de los ficheros de la siguiente forma: `activity_home.xml` -> `ActivityHomeBinding.java`.

Como ventaja adicional, el código de generación también ha sido optimizado para solo actualizar los objetos relacionados con el XML que cambia, ya no es necesario esperar a un build completo para acceder a la vista.

---

## Configurar View Binding

No es necesario incluir ninguna librería adicional para habilitar View Binding en un proyecto. Esta feature está disponible dentro del plugin de Android Gradle desde la versión de Android Studio 3.6. Para empezar a trabajar con View Binding solo hay que habilitarlo de la siguiente forma:

### Para versiones de Android Studio menores a 4.0:

```groovy
android {  
    viewBinding {  
        enabled = true  
    }  
}
```

### Para versiones de Android Studio igual o mayores a 4.0:

```groovy
android {  
    buildFeatures {  
        viewBinding = true  
    }  
}
```

---

## View Binding en Activity

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {  
    super.onCreate(savedInstanceState)

    binding = ActivityMainBinding.inflate(layoutInflater)  
    setContentView(binding.root) 

    binding.title.text = "Text Title"
    binding.button.setOnClickListener { /*....*/ }
}
```

---

## View Binding en Fragment

```kotlin
private var _binding: FragmentMainBinding? = null  
private val binding get() = _binding!!

override fun onCreateView(  
    inflater: LayoutInflater,
    container: ViewGroup?,  
    savedInstanceState: Bundle?  
): View? {  
    _binding = FragmentMainBinding.inflate(inflater, container, false)  
    return binding.root  
}

override fun onViewCreated(view: View, savedInstanceState: Bundle?) {  
    super.onViewCreated(view, savedInstanceState)

    binding.title.text = "Text Title"
    binding.button.setOnClickListener { /*....*/ }
}

override fun onDestroyView() {
    super.onDestroyView()
    _binding = null
}
```

---

## View Binding en Adapter

```kotlin
class ItemsAdapter(  
    private val items: List<Item>
) : RecyclerView.Adapter<ItemsAdapter.ItemsViewHolder>() {

    override fun onBindViewHolder(holder: ItemsViewHolder, position: Int) {  
        val item = items[position]  
        holder.bind(item)  
    }  

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): ItemsViewHolder {  
        val layoutInflater = LayoutInflater.from(parent.context)  
        return ItemsViewHolder(layoutInflater.inflate(R.layout.item_layout, parent, false))  
    }  

    override fun getItemCount() = items.size  

    class ItemsViewHolder(view: View) : RecyclerView.ViewHolder(view) {

        private val binding = ItemLayoutBinding.bind(view)  

        fun bind(item: Item) {  
            binding.title.text = item.title  
            binding.button.setOnClickListener { /*....*/ }
        }  
    }  
}
```
