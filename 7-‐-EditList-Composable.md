# Relatório de Atividades
* Crie a tela que recebe os dados para editar uma senha ou inserir uma nova
<img width="235,5" height="443,5" alt="383314841-716df274-3d54-4bf0-88c8-0c072d699144" src="https://github.com/user-attachments/assets/92fd69ce-1e76-496a-b222-3ba62356f397" />
<img width="235,5" height="443,5" alt="383314909-1e51eb20-d4f9-49ab-aec9-ad83cfa6ad7f" src="https://github.com/user-attachments/assets/72ca1ec2-d6a9-45e8-beee-7fb5794eedc7" />

A seleção das Telas de Edição da Lista de Senhas é definida pela função router `EditList`, a qual redireciona para uma das seguintes telas: 
* Tela de Edição de Senha: Modifica as informações já existentes de uma certa senha (construida através dos composables EditPasswordScreen e EditPasswordContainer)
* Tela de Adição de Senha: Adiciona uma nova senha à lista de senhas do gerenciador (construida através dos composables AddNewPasswordScreen e AddNewPasswordContainer)

Cada tela é constituída dos seguintes componentes:
* _**`CustomImageTextRow`**_: Composable que representa uma linha com uma imagem e um texto.
  * Um componente gerador de Logo com um backgorund, logo e imagem.
* _**`EditInput`**_: Entradas de texto para nome, usuário, senha e notas.
* _**`CustomButton`**_: Botão customizável, aqui usar para salvar as entradas do usuário para a lista de senhas.

### Código: `fun EditList`
```kotlin
@Composable
fun EditList(
    args: Screen.EditList, // Argumento recebido pela navegação
    navigateBack: () -> Unit,
    viewModel: EditListViewModel = hiltViewModel()
) {
    // Verificamos se o ID é 0. Se for, consideramos que é uma nova senha.
    // Esta é uma convenção comum.
    val isNewPassword = args.password.id == 0

    if (isNewPassword) {
        // Se for uma nova senha, exibe a tela de adição de senha.
        AddNewPasswordScreen(
            onSaveClick = { passwordInfo ->
                viewModel.savePassword(passwordInfo)
                navigateBack()
            },
            navigateBack = navigateBack,
            navigateToSettings = {}
        )
    } else {
        // Se a senha já existir, mostramos a tela de edição, passando os dados.
        EditPasswordScreen(
            passwordInfo = args.password,
            onSaveClick = { passwordInfo ->
                viewModel.savePassword(passwordInfo)
                navigateBack()
            },
            navigateBack = navigateBack,
            navigateToSettings = {}
        )
    }
}
```
### Código: `fun EditPasswordScreen`
```kotlin
@Composable
fun EditPasswordScreen(
    modifier: Modifier = Modifier,
    passwordInfo: PasswordInfo,
    onSaveClick: (PasswordInfo) -> Unit,
    navigateBack: () -> Unit,
    navigateToSettings: () -> Unit,
) {
    // Um estado para cada campo, inicializado com os valores da senha
    var name by rememberSaveable { mutableStateOf(passwordInfo.name) }
    var login by rememberSaveable { mutableStateOf(passwordInfo.login) }
    var password by rememberSaveable { mutableStateOf(passwordInfo.password) }
    var notes by rememberSaveable { mutableStateOf(passwordInfo.notes) }

    Scaffold(
        topBar = {
            TopBarComponent(
                navigateToSettings = navigateToSettings,
                showAboutDialog = {},
                isOnPreferencesScreen = false
            )
        },
        containerColor = colorResource(id = R.color.background_container),
        contentColor = colorResource(id = R.color.font_screen)
    ) {
        EditPasswordContainer(
            modifier = modifier.padding(it),
            passwordInfo = passwordInfo,
            onSaveClick = onSaveClick,
            name = name,
            onNameChange = { name = it },
            login = login,
            onLoginChange = { login = it },
            password = password,
            onPasswordChange = { password = it },
            notes = notes,
            onNotesChange = { notes = it }
        )
    }
}
```
### Código: `fun AddNewPasswordScreen`
```kotlin
@Composable
fun AddNewPasswordScreen(
    modifier: Modifier = Modifier,
    onSaveClick: (PasswordInfo) -> Unit,
    navigateBack: () -> Unit,
    navigateToSettings: () -> Unit,
) {
    // Um estado para cada campo, inicializado com os valores da senha
    var name by rememberSaveable { mutableStateOf("") }
    var login by rememberSaveable { mutableStateOf("") }
    var password by rememberSaveable { mutableStateOf("") }
    var notes by rememberSaveable { mutableStateOf("") }

    Scaffold(
        topBar = {
            TopBarComponent(
                navigateToSettings = navigateToSettings,
                showAboutDialog = {},
                isOnPreferencesScreen = false
            )
        },
        containerColor = colorResource(id = R.color.background_container),
        contentColor = colorResource(id = R.color.font_screen)
    ) {
        AddNewPasswordContainer(
            modifier = modifier.padding(it),
            onSaveClick = onSaveClick,
            name = name,
            onNameChange = { name = it },
            login = login,
            onLoginChange = { login = it },
            password = password,
            onPasswordChange = { password = it },
            notes = notes,
            onNotesChange = { notes = it }
        )
    }
}
```

### Código: `EditPasswordPreview: PreviewUI (Modo Retrato e Paisagem)`
<img width="235,5" height="443,5" alt="image" src="https://github.com/user-attachments/assets/e0039fa6-cf2d-45ff-908b-d2591951c1f8" />
<img width="1003" height="1334" alt="image" src="https://github.com/user-attachments/assets/e828878e-8405-4d50-9745-d01f9090f811" />

### Código: `AddNewPasswordPreview: PreviewUI (Modo Retrato e Paisagem)`
<img width="235,5" height="443,5" alt="image" src="https://github.com/user-attachments/assets/36c199bb-091e-4fa2-a7b4-98f327ae2d4f" />
<img width="1003" height="1334" alt="image" src="https://github.com/user-attachments/assets/430f0f2f-700a-4f1d-9e46-aa17fac96d04" />



