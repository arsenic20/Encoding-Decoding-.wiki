Welcome to the Encoding-Decoding- wiki!


<//dependency 

//coil 
implementation "io.coil-kt:coil-compose:2.4.0"

 //material
 implementation "androidx.compose.material:material:1.5.1" 

// Retrofit
 implementation "com.squareup.retrofit2:retrofit:2.9.0"
 implementation "com.squareup.retrofit2:converter-gson:2.9.0" 

// Room Database
 implementation "androidx.room:room-runtime:2.5.0" kapt "androidx.room:room-compiler:2.5.0" implementation "androidx.room:room-ktx:2.5.0"

 //Navigation 
implementation "androidx.navigation:navigation-compose:2.6.0" 
implementation "androidx.hilt:hilt-navigation-compose:1.0.0" 

//ViewModel 
implementation "androidx.lifecycle:lifecycle-viewmodel-compose:2.6.1"

 // Dagger Hilt core library
 implementation "com.google.dagger:hilt-android:2.44" kapt "com.google.dagger:hilt-android-compiler:2.44" 

// Hilt for Jetpack Compose (optional, if you're using Compose) 
implementation "androidx.hilt:hilt-navigation-compose:1.0.0" 

Plugin in libs.version 
dagger-hilt-android = { id = "com.google.dagger.hilt.android", version = "2.54" }

 //inApp project level add alias(libs.plugins.dagger.hilt.android) apply false
 also need to add in Mainfest as name 

//MainFest ?xml version="1.0" encoding="utf-8"?> <manifest xmlns:android="http://schemas.android.com/apk/res/android" xmlns:tools="http://schemas.android.com/tools"> <uses-permission android:name="android.permission.INTERNET"/> <application android:name=".hilt.MyApplication" android:allowBackup="true" android:dataExtractionRules="@xml/data_extr


package com.example.testretro

import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import com.example.testretro.screen.ItemListScreen


class HomeActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            //ItemListScreen()
        }
    }
}

























/*
    //coil
    implementation "io.coil-kt:coil-compose:2.4.0"

   // Compose
    implementation ("androidx.compose.material3:material3")
    implementation ("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")

    // Retrofit
    implementation ("com.squareup.retrofit2:retrofit:2.11.0")
    implementation ("com.squareup.retrofit2:converter-gson:2.11.0")
    implementation ("com.squareup.okhttp3:logging-interceptor:4.12.0")

    // Glide for Compose
    implementation ("com.github.bumptech.glide:compose:1.0.0-beta01")


    // Dagger Hilt core library
    implementation ("com.google.dagger:hilt-android:2.54")
    kapt("com.google.dagger:hilt-android-compiler:2.54")
    implementation ("androidx.hilt:hilt-navigation-compose:1.2.0")

    Plugin in libs.version
   dagger-hilt-android = { id = "com.google.dagger.hilt.android", version = "2.54" }

   //inApp project level and app level add plugin
   project
   alias(libs.plugins.dagger.hilt.android) apply false

   App
    alias(libs.plugins.dagger.hilt.android)
    kotlin("kapt")

  // Room Database
  implementation "androidx.room:room-runtime:2.5.0"
  kapt "androidx.room:room-compiler:2.5.0"
  implementation "androidx.room:room-ktx:2.5.0"

 //Navigation
 implementation "androidx.navigation:navigation-compose:2.6.0"
  implementation "androidx.hilt:hilt-navigation-compose:1.0.0"

*/
























/*
//WithoutDagger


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

 */





















/*
//WithDagger

@HiltAndroidApp
class MyApplication: Application()



@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {

    @Provides
    fun provideRetrofit(): Retrofit {
        return Retrofit.Builder()
            .baseUrl("https://api.jikan.moe")
            .addConverterFactory(GsonConverterFactory.create())
            .build()
    }

    @Provides
    fun provideApiService(retrofit: Retrofit): ApiService {
        return retrofit.create(ApiService::class.java)
    }

    @Provides
    fun provideDatabase(@ApplicationContext context: Context): MyDatabase {
        return Room.databaseBuilder(
            context.applicationContext,
            MyDatabase::class.java,
            "my_database"
        ).build()
    }

    @Provides
    fun provideDao(database: MyDatabase): MyDao {
        return database.myDao()
    }

    @Provides
    fun provideMyRepository(apiService: ApiService): AnimeRepository {
        return AnimeRepository(apiService)
    }
}

interface ApiService {
    @GET("v4/top/anime")
    suspend fun getAnimeData(
        @Query("page") page: Int // Add this for pagination
    ): Response<AnimeResponse>

    @GET("v4/anime/{anime_id}")
    suspend fun getAnimeDetails(
        @Path("anime_id") animeId: String,
    ): Response<AnimeDetailResponse>
}

class AnimeRepository @Inject constructor(private val apiService: ApiService) {

    suspend fun getAnimeDetails(page: Int): AnimeResponse? {
        return apiService.getItems(page).body()
    }
}


@HiltViewModel
class ItemViewModel  @Inject constructor(
    private val repository: AnimeRepository
) : ViewModel() {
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
                    repository.getAnimeDetails(1)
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



@OptIn(ExperimentalMaterial3Api::class)
@SuppressLint("StateFlowValueCalledInComposition")
@Composable
fun ItemListScreen() {
    val viewModel = hiltViewModel<ItemViewModel>()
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


@Composable
fun AppNavigation() {
    val navController = rememberNavController()


    NavHost(navController = navController, startDestination = "home") {
        composable("home") {
            PopularAnimeScreen(
                onNavigateDetail = { animeId ->
                    navController.navigate("anime_detail/animeId=$animeId")
                }
            )
        }
        composable(
            route = "anime_detail/animeId={animeId}",
            arguments = listOf(navArgument("animeId") { type = NavType.IntType })
            ) { backStackEntry ->
                val animeId = backStackEntry.arguments?.getInt("animeId") ?: return@composable
                AnimeDetailScreen(
                    animeId = animeId,
                    onBackPressed = { navController.popBackStack() }
                )
            }
    }
}


@Dao
interface MyDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(entity: SavedArticles)

    @Delete
    suspend fun delete(entity: SavedArticles)

    @Query("SELECT * FROM my_table")
    suspend fun getAll(): List<SavedArticles>
}


@Database(entities = [SavedArticles::class], version = 1, exportSchema = false)
abstract class MyDatabase : RoomDatabase() {
    abstract fun myDao(): MyDao
}

@Entity(tableName = "my_table")
data class SavedArticles(
    @PrimaryKey val id: Int = 0,
     val author: String,
     val description: String,
     val urlToImage: String,
     val url: String
)




 */
