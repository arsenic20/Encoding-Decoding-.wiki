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



@HiltAndroidApp
class MyApplication : Application()

//NetworkModule
package com.example.news.hilt
@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
@Provides
fun provideRetrofit(): Retrofit {
return Retrofit.Builder()
.baseUrl("https://kibana.cherryworkproducts.com")
// Replace with your API's base URL
.addConverterFactory(GsonConverterFactory.create())
.build()
}
@Provides
fun provideApiService(retrofit: Retrofit): ApiService {
return retrofit.create(ApiService::class.java)

}
@Provides
fun provideDatabase(@ApplicationContext context: Context):
MyDatabase {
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
fun provideMyRepository(dao: MyDao,apiService:
ApiService): MyRepository {
return MyRepository(dao,apiService)
}
}
//RoomDb
package com.example.news.model
import com.example.news.roomDb.SavedArticles
data class NewsData(
val status: String,
val totalResults: Int,
val articles: List<SavedArticles>


@Composable
fun AppNavigation() {
val navController = rememberNavController()
var selectedTab by remember { mutableIntStateOf(0) }
val saved = stringResource(R.string.saved_blogs)
val home = stringResource(R.string.blogs)
var toolBarText by remember { mutableStateOf(home) }
NavHost(navController = navController, startDestination =
"home") {
composable("home") {
HomeScreen(
onNavigateToDetails = { article ->
val serializedArticle =
serializeArticleBase64(article)
navController.navigate("details?article=$serializedArticle")
},
selectedTab,
onSelectedTab = {
toolBarText = if(it==0) home
else saved
selectedTab = it
},
toolBarText
)
}
composable(
route = "details?article={article}",
arguments = listOf(navArgument("article") { type =
NavType.StringType })
) { backStackEntry ->
val serializedArticle =
backStackEntry.arguments?.getString("article") ?: 


ApiService
package com.example.news.networks
import com.example.news.model.NewsData
import retrofit2.Response
import retrofit2.http.GET
interface ApiService {
@GET("/api/getArticleList") // Replace with the actual
endpoint
suspend fun getNewsData(): Response<NewsData>
 @GET("cities")
 suspend fun getCities(@Query("query") query: String):


ass MyRepository @Inject constructor(private val dao:
MyDao, private val apiService: ApiService) {
private val _newsData = MutableStateFlow<NewsData?>(null)
val newsData:StateFlow<NewsData?> get() =
_newsData.asStateFlow()
private val _entities =
MutableStateFlow<List<SavedArticles>>(emptyList())
val entities: StateFlow<List<SavedArticles>> get() =
_entities.asStateFlow()
suspend fun insert(entity: SavedArticles) {
dao.insert(entity)
refreshData()
}
suspend fun delete(entity: SavedArticles) {
dao.delete(entity)
refreshData()
}
suspend fun refreshData() {
_entities.update { dao.getAll() }
}
suspend fun fetchNewsDataData() {
withContext(Dispatchers.IO){
try {
val response = apiService.getNewsData()
if (response.isSuccessful && response.body()
!= null) {
_newsData.update { response.bod



//MyDao
package com.example.news.roomDb
import androidx.room.Dao
import androidx.room.Delete
import androidx.room.Insert
import androidx.room.OnConflictStrategy
import androidx.room.Query
@Dao
interface MyDao {
@Insert(onConflict = OnConflictStrategy.REPLACE)
suspend fun insert(entity: SavedArticles)
@Delete
suspend fun delete(entity: SavedArticles)
@Query("SELECT * FROM my_table")
suspend fun getAll(): List<SavedArticles>
}
//MyDataBase
package com.example.news.roomDb
import androidx.room.Database




@Database(entities = [SavedArticles::class], version = 1,
exportSchema = false)
abstract class MyDatabase : RoomDatabase() {
abstract fun myDao(): MyDao
}
//Entity//
package com.example.news.roomDb
import androidx.room.Entity
import androidx.room.PrimaryKey
@Entity(tableName = "my_table")
data class SavedArticles(
@PrimaryKey val id: Int = 0,
val author: String,
val description: String,
val urlToImage: String,
val url: String
)
//ViewModel
package com.example.news.viewModel
@HiltViewModel
class HomeScreenViewModel @Inject constructor(private val
myRepository: MyRepository) :
ViewModel() {
val newsData: StateFlow<NewsData?> get() =
myRepository.newsData
private val _isLoading = MutableStateFlow(false)
val isLoading: StateFlow<Boolean> = _isLoading



@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun HomeScreen(
onNavigateToDetails: (SavedArticles) -> Unit,
selectedTab: Int,
onSelectedTab: (Int) -> Unit,
toolBarText: String
) {
Scaffold(
topBar = {
TopAppBar(
title = {
Text(
text = toolBarText,
color = Color.Black,
textAlign = TextAlign.Center
)
},
colors = TopAppBarColors(Color.Gray,
Color.Gray, Color.Gray, Color.Gray, Color.Gray)
)
},
bottomBar = {
BottomNavigation(backgroundColor = Color.Gray) {
BottomNavigationItem(
icon = {
Icon(
if (selectedTab == 0)
Icons.Filled.Home else Icons.Outlined.Home,
contentDescription = "Home"
)
},
label = { Text("Home") },
selected = selectedTab == 0,
onClick = { onSelectedTab(0) }
)
BottomNavigationItem(
icon = {
Icon(
if (selectedTab == 1)
Icons.Filled.Favorite else Icons.Filled.FavoriteBorder,
contentDescription = "Saved"