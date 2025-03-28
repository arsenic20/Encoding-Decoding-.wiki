# 
### **    // Compose**
    implementation ("androidx.compose.material3:material3")
    implementation ("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")

### **    // Retrofit**
    implementation ("com.squareup.retrofit2:retrofit:2.11.0")
    implementation ("com.squareup.retrofit2:converter-gson:2.11.0")
    implementation ("com.squareup.okhttp3:logging-interceptor:4.12.0")

###     // Glide for Compose
    implementation ("com.github.bumptech.glide:compose:1.0.0-beta01")























**### //InterNet Permission**

    <uses-permission android:name="android.permission.INTERNET" />


**### //RetroFitInstance**

object RetrofitInstance{
   private const val  base_url = "https://api.jikan.moe"

        private  val retrofit by lazy {
               Retrofit.Builder()
                   .baseUrl(base_url)
                   .addConverterFactory(GsonConverterFactory.create())
                   .build()
            }
         val apiService by lazy {
            retrofit.create(ApiService::class.java)
        }
}

**### //ApiService**
interface ApiService {
    @GET("v4/top/anime") // Replace with your actual endpoint
    suspend fun getItems(
        @Query("page") page: Int // Add this for pagination
    ): Response<AnimeResponse>
}


**### //Activity**
class MainActivity : ComponentActivity() {
//show
    private val viewModel: ItemViewModel by viewModels()
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            ItemListScreen(viewModel)
        }
    }
}

**### //ViewModel**
class ItemViewModel : ViewModel() {

    private val _itemList = MutableStateFlow<List<Anime>>(emptyList())
    val itemList:StateFlow<List<Anime>> = _itemList.asStateFlow()

    private val _isLoading = MutableStateFlow<Boolean>(false)
    val isLoading :StateFlow<Boolean> = _isLoading.asStateFlow()

    private val _error = MutableStateFlow<String?>(null)
    var error: StateFlow<String?> = _error.asStateFlow()

    init {
        fetchItemList()
    }

    private fun fetchItemList() {
        viewModelScope.launch {
            _isLoading.value = true
            _error.value = null
            try {
                val response = withContext(Dispatchers.IO) {
                    RetrofitInstance.apiService.getItems(1).body()
                }
                response?.data?.let {
                    _itemList.value = it
                }
            } catch (e:Exception){
                _error.value = e.message
            } finally {
                _isLoading.value = false
            }
        }
    }
}


**### //ItemListScreen**
@Composable
fun ItemListScreen(
    viewModel: ItemViewModel
) {
//show
    val items by viewModel.itemList.collectAsState()
    val isLoading by viewModel.isLoading.collectAsState()
    val error by viewModel.error.collectAsState()


    // Show error message if there's an error

    Scaffold(
        topBar = {
            TopAppBar(
                title = { Text("Anime's", color = Color.Black) },
                colors = TopAppBarColors(Color.Gray, Color.Gray, Color.Gray, Color.Gray, Color.Gray)
            )

        }
    ) { paddingValues ->
        Box(
            modifier = Modifier
                .fillMaxSize()
                .padding(paddingValues)
        ) {
            if (isLoading) {
                CircularProgressIndicator(modifier = Modifier.align(Alignment.Center))
            }else if (error != null) {
                Text(
                    text = error.toString(),
                    color = MaterialTheme.colorScheme.error,
                    modifier = Modifier.align(Alignment.Center)
                )
            } else  if (items.isEmpty()) {
                Text(
                    text = "No items found",
                    modifier = Modifier.align(Alignment.Center)
                )
            } else {
                LazyColumn(
                    modifier = Modifier.fillMaxSize()
                ) {
                    items(items) { item ->
                        ItemCard(item = item)
                    }
                }
            }
        }
    }
}

`**### //ItemCard**`

@OptIn(ExperimentalGlideComposeApi::class)
@Composable
fun ItemCard(item: Anime, modifier: Modifier = Modifier) {
    Card(
        modifier = modifier
            .fillMaxWidth()
            .padding(8.dp)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            GlideImage(
                model = item.images.jpg.image_url,
                contentDescription = null,
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .size(200.dp)
            )
            Text(
                text = item.rating?: "NA",
                style = MaterialTheme.typography.headlineSmall,
                modifier = Modifier.padding(top = 8.dp)
            )
            Text(
                text = item.title,
                style = MaterialTheme.typography.bodyMedium,
                modifier = Modifier.padding(top = 4.dp)
            )
        }
    }
}

**### //ItemCard**


@OptIn(ExperimentalGlideComposeApi::class)
@Composable
fun ItemCard(item: Anime, modifier: Modifier = Modifier) {
//show
    Card(
        modifier = modifier
            .fillMaxWidth()
            .padding(8.dp)
    ) {
        Column(modifier = Modifier.padding(16.dp)) {
            GlideImage(
                model = item.images.jpg.image_url,
                contentDescription = null,
                contentScale = ContentScale.Crop,
                modifier = Modifier
                    .fillMaxWidth()
                    .size(200.dp)
            )
            Text(
                text = item.rating?: "NA",
                style = MaterialTheme.typography.headlineSmall,
                modifier = Modifier.padding(top = 8.dp)
            )
            Text(
                text = item.title,
                style = MaterialTheme.typography.bodyMedium,
                modifier = Modifier.padding(top = 4.dp)
            )
        }
    }
}



