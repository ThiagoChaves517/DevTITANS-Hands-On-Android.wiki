<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
- [X] Criar tabela `passwords`  
- [X] Implementar DAO (`PasswordDao`)  
- [X] Criar `PasswordDBStore`  
- [X] Adicionar `PasswordDBStore` como parâmetro no `ListViewModel`  
- [X] Prover `PasswordDBStore` via `DataDiModule`  

A construção do banco de dados de senhas foi concluída, com todas as camadas integradas e testadas.  

### Componentes Implementados

* **`Password` (model)**  
  - Representa a tabela `passwords` no banco de dados Room.  
  - `PasswordInfo` é a versão serializável e Parcelable para transferir dados entre componentes.  
  - Função de extensão `toPassword()` converte `PasswordInfo` em `Password` para salvar no banco.  

### Código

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