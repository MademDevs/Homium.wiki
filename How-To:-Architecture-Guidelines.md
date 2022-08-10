# App-Architecture-Components
This App uses MVVM together with Kotlin Coroutines. For Interaction between UI and Data-Layer, the following Components should exist:

### A Data-Repository
Let's say, we want to have Insert- and Get-Functionality for our Shopping-List. In this case we would create a `ShoppingListRepository` as an Interface like that:
```kotlin
interface ShoppingListRepository {
    fun getAllShoppingItems() : Flow<AppResult<List<ShoppingItem>>>
    suspend fun insertShoppingItem(shoppingItem: ShoppingItem) : AppResult<Unit>>
}
```
Note how we use a Flow for Read-Operations and Suspension-Functions for Write-Operations. Apart from that, we are using the `AppResult`-Sealed-Class to not only get the actual result of an operation but also the status of the operation like Loading, Success or Error.

### A Repository-Implementation
Once we have defined our functionality using an Interface, we can create a concreate Implementation of it based on a certain Technology, e.g. Room. For referencing the Technology we can use Hilt with Constructor Injection.

```kotlin
class RoomShoppingListRepository(val shoppingDao: ShoppingDao) {
    fun getAllShoppingItems() : Flow<AppResult<List<ShoppingItem>>> = itemDao
            .getAllShoppingItems()
            .map {
                //Map to an AppResult...
            }

    suspend fun insertShoppingItem(shoppingItem: ShoppingItem) : AppResult<Unit>> {
        //Delegate Deletion logic to Room and return an AppResult to reflect the operation Status
    }
}
```

### A Repository-Injection
After we've implemented the Repository-Interface, we need to provide it using Dagger-Hilt in the corresponding Hilt-Module:
```kotlin
@Module
@InstallIn(SingletonComponent::class)
object RepositoryModule {

    @Provides
    fun provideShoppingRepository(db: AppDatabase) : ShoppingRepository {
        return RoomShoppingRepository(db.shoppingDao())
    }
}
```

### A connection to the Presentation-Layer
Once the Repository is provided using Dagger-Hilt, we need to inject it into our ViewModel and use it there. Note that the Businesslogic can be either placed directly in the ViewModel or used via a Clerk-Class:

```kotlin
@HiltViewModel
class ShoppingViewModel @Inject constructor(repo: ShoppingRepository): ViewModel() {
    val items: StateFlow<AppResult<List<ShoppingItem>>> = repo
        .getAllShoppingItems()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(),
            initialValue = AppResult.Loading()
        )

    fun insertWithName(name: String) {
        viewModelScope.launch{
            //call insert function of repo
        }
    }
    //Define further presentation logic here...
}
```
Alternatively to directly calling `viewModelScope.launch`, we can also turn the Operation into a `Flow` directly in the `ViewModel`.

### A UI
Finally, in the UI we can get Data from the Presentation Layer.

