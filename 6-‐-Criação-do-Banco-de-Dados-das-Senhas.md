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
    val notes: String,
) : Parcelable

fun PasswordInfo.toPassword() = Password(id, name, login, password, notes)

### 2. `PasswordDao` (DAO)
**O que foi feito:**  
- Criada a interface `PasswordDao` estendendo `BaseDao<Password>`.  
- Métodos implementados:  
  - `getAllPasswords()` retorna um `Flow<List<Password>>` para observar mudanças no banco.  
  - `getPasswordById(id: Int)` retorna uma senha específica pelo `id`.  
- Anotada com `@Dao` para integração com Room e permite operações reativas e seguras no banco.  

**Código:**
```kotlin
@Dao
abstract class PasswordDao : BaseDao<Password> {
    @Query("SELECT * FROM passwords")
    abstract fun getAllPasswords(): Flow<List<Password>>

    @Query("SELECT * FROM passwords WHERE id = :id")
    abstract fun getPasswordById(id: Int): Password?
}



