# Aplicando View Binding

## Configuración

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