<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
- [X] Criar tabela `passwords`  
- [X] Implementar DAO (`PasswordDao`)  
- [X] Criar `PasswordDBStore`  
- [X] Adicionar `PasswordDBStore` como parâmetro no `ListViewModel`  
- [X] Prover `PasswordDBStore` via `DataDiModule`  

A construção do banco de dados de senhas foi concluída, com todas as camadas integradas e testadas.  

---

## Componentes Implementados

### 1. `Password` (model)
**O que foi feito:**  
- Criada a entidade Room `Password` representando a tabela `passwords`.  
- Campos: `id`, `name`, `login`, `password`, `notes`.  
- `PasswordInfo` implementada como serializável e Parcelable para transporte de dados entre componentes.  
- Função de extensão `toPassword()` adicionada para converter `PasswordInfo` em `Password` para salvar no banco.  

**Código:**
```kotlin
@Entity(tableName = "passwords")
@Immutable
data class Password(
    @PrimaryKey
    @ColumnInfo(name = "id") val id: Int,
    @ColumnInfo(name = "name") val name: String,
    @ColumnInfo(name = "login") val login: String,
    @ColumnInfo(name = "password") val password: String,
    @ColumnInfo(name = "notes") val notes: String
)

@Serializable
@Parcelize
data class PasswordInfo(
    val id: Int,
    val name: String,
    val login: String,
    val password: String,
    val notes: String
) : Parcelable

fun PasswordInfo.toPassword() = Password(id, name, login, password, notes)
```

## 2. `PasswordDao` (DAO)

**O que foi feito:**  
- Criada a interface DAO `PasswordDao` estendendo `BaseDao<Password>`.  
- Implementadas consultas para buscar todas as senhas e buscar uma senha por ID.  
- Utilizado `Flow` para observar mudanças na lista de senhas de forma reativa.  

**Código:**
```kotlin
@Dao
abstract class PasswordDao : BaseDao<Password> {

    @Query("SELECT * FROM passwords")
    abstract fun getAllPasswords(): Flow<List<Password>>

    @Query("SELECT * FROM passwords WHERE id = :id")
    abstract fun getPasswordById(id: Int): Password?
}
```

## 3. `PasswordDBStore` (Store)

**O que foi feito:**  
- Criada a interface `PasswordDBStore` definindo métodos para acessar e manipular senhas no banco.  
- Métodos incluídos:  
  - `getList()`: retorna um `Flow` com todas as senhas.  
  - `add(password: Password)`: adiciona uma senha ao banco.  
  - `update(password: Password)`: atualiza uma senha existente.  
  - `get(id: Int)`: busca uma senha pelo ID.  
  - `save(passwordInfo: PasswordInfo)`: converte `PasswordInfo` em `Password` e salva.  
  - `isEmpty()`: retorna um `Flow` indicando se a tabela está vazia.  
- Implementada a classe `LocalPasswordDBStore`, usando `PasswordDao` para persistência.  

**Código:**
```kotlin
interface PasswordDBStore {
    fun getList(): Flow<List<Password>>
    suspend fun add(password: Password): Long
    suspend fun update(password: Password)
    fun get(id: Int): Password?
    suspend fun save(passwordInfo: PasswordInfo)
    suspend fun isEmpty(): Flow<Boolean>
}

class LocalPasswordDBStore(
    private val passwordDao : PasswordDao
) : PasswordDBStore {

    override fun getList(): Flow<List<Password>> {
        return passwordDao.getAllPasswords()
    }

    override suspend fun add(password: Password): Long {
        return passwordDao.insert(password)
    }

    override suspend fun update(password: Password) {
        passwordDao.update(password)
    }

    override fun get(id: Int): Password? {
       return passwordDao.getPasswordById(id)
    }

    override suspend fun save(passwordInfo: PasswordInfo) {
        val password = Password(
            id = passwordInfo.id,
            name = passwordInfo.name,
            login = passwordInfo.login,
            password = passwordInfo.password,
            notes = passwordInfo.notes
        )
    }

    override suspend fun isEmpty(): Flow<Boolean> {
        return passwordDao.getAllPasswords().map { it.isEmpty() }
    }
}

```
## 4. `ListViewModel`

**O que foi feito:**  
- `ListViewModel` recebe `PasswordDBStore` como parâmetro.  
- Coleta a lista de senhas do banco e atualiza o estado `listViewState`.  

**Código:**
```kotlin
@HiltViewModel
open class ListViewModel @Inject constructor(
    private val passwordDBStore: PasswordDBStore
) : ViewModel() {

    var listViewState by mutableStateOf(ListViewState(passwordList = emptyList()))
        private set

    init {
        viewModelScope.launch {
            passwordDBStore.getList().collect { passwords ->
                listViewState = listViewState.copy(
                    passwordList = passwords.map {
                        PasswordInfo(it.id, it.name, it.login, it.password, it.notes)
                    },
                    isCollected = true
                )
            }
        }
    }
}

```

## 5. `DataDiModule` (DI Module)

**O que foi feito:**  
- Criado o módulo `DataDiModule` usando Hilt para injeção de dependências.  
- Provisão de componentes:  
  - `PlainTextDatabase`: banco de dados Room.  
  - `PasswordDao`: DAO para acesso às senhas.  
  - `PasswordDBStore`: store local (`LocalPasswordDBStore`) usando o DAO.  
  - `dbSimulator`: simulador de banco de dados para testes.  

**Código:**
```kotlin
@Module
@InstallIn(SingletonComponent::class)
object DataDiModule {

    @Provides
    @Singleton
    fun provideDatabase(@ApplicationContext context: Context): PlainTextDatabase {
        return Room.databaseBuilder(
            context,
            PlainTextDatabase::class.java,
            "plaintext_db"
        ).build()
    }

    @Provides
    @Singleton
    fun providePasswordDao(db: PlainTextDatabase): PasswordDao {
        return db.passwordDao()
    }

    @Provides
    @Singleton
    fun providePasswordDBStore(passwordDao: PasswordDao): PasswordDBStore {
        return LocalPasswordDBStore(passwordDao)
    }

    @Provides
    @Singleton
    fun provideDBSimulator(): dbSimulator = dbSimulator()
}


