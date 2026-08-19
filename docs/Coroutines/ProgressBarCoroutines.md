# Añadir Progress Bar con Coroutines

## 1. Añadir Progress Bar a `fragment_new_films.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>  
<androidx.constraintlayout.widget.ConstraintLayout 
    xmlns:android="http://schemas.android.com/apk/res/android"  
    xmlns:tools="http://schemas.android.com/tools"  
    android:layout_width="match_parent"  
    android:layout_height="match_parent"  
    xmlns:app="http://schemas.android.com/apk/res-auto"  
    android:background="@color/yellow"  
    tools:context=".view.NewFilmsFragment">

     <androidx.recyclerview.widget.RecyclerView  
          android:id="@+id/recyclerNews"  
          android:layout_width="match_parent"  
          android:layout_height="wrap_content"  
          tools:visibility="visible"  
          android:visibility="gone"  
          app:layout_constraintStart_toStartOf="parent"  
          app:layout_constraintTop_toTopOf="parent"/>  

     <ProgressBar  
          android:id="@+id/pbLoading"  
          android:layout_width="wrap_content"  
          android:layout_height="wrap_content"  
          tools:visibility="visible"  
          android:visibility="gone"  
          app:layout_constraintStart_toStartOf="parent"  
          app:layout_constraintTop_toTopOf="parent"  
          app:layout_constraintEnd_toEndOf="parent"  
          app:layout_constraintBottom_toBottomOf="parent" />  

</androidx.constraintlayout.widget.ConstraintLayout>
```

---

## 2. Añadir LiveData `isLoadingLiveData` en `NewsViewModel`

```kotlin
class NewsViewModel: ViewModel() {

    val newsLiveData = MutableLiveData<List<Film>>()
    val isLoadingLiveData = MutableLiveData<Boolean>()

    private val newFilmsRepository: NewFilmsRepository = NewFilmsRepository()

    fun getNews() {
        viewModelScope.launch {
            // Mostramos el loader
            isLoadingLiveData.postValue(true)
            
            val news = newFilmsRepository.get()
            newsLiveData.postValue(news)
            
            // Ocultamos el loader
            isLoadingLiveData.postValue(false)
        }
    }
}
```

---

## 3. Observar `isLoadingLiveData` en `NewFilmsFragment`

```kotlin
newsViewModel.isLoadingLiveData.observe(viewLifecycleOwner, { isLoading ->
    binding.recyclerNews.isVisible = !isLoading
    binding.pbLoading.isVisible = isLoading
})
```
