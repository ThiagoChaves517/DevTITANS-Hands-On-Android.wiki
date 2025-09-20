<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades
- [X] Criar uma função no ViewModel que verifica as credenciais no momento que o botão "Enviar" é apertado.
- [X] Exibir um Toast com a mensagem "Login/Senha invalidos" caso as credenciais não estejam certas.
- [X] Chamar a função de navegação para a tela "List" caso as credenciais estejam certas

Foi adicionado o recurso de autenticação por login e senha na view. As regras de négocio de autenticação foram utilizadas para lógica, ou seja, quando as credenciais são validadas, é executado uma chamada de função de navegação para a Tela Lista de senhas. Para o caso contrário, em que as credenciais são inválidas, um snackBar é exibido na Tela com informações de falha de autenticação. Não foi utilizado uma Toast porque que uma snackBar é mais compativel com Jetpack Compose.

#### Código: `Login.kt`
```kotlin
  ...
    val snackbarHostState = remember { SnackbarHostState() }
    val scope = rememberCoroutineScope()

    LaunchedEffect(key1 = Unit) {
        ...
    }

    val snackBar_message = stringResource(id = R.string.login_snackBar_message)

    LaunchedEffect(isLoginFailed) {
        if (isLoginFailed) {
            scope.launch {
                snackbarHostState.showSnackbar(
                    message = snackBar_message,
                    duration = SnackbarDuration.Short
                )
                isLoginFailed = false
            }
        }
    }

    ...

    Scaffold(
        topBar = {
            TopBarComponent(
                navigateToSettings = navigateToSettings,
                showAboutDialog = { showAboutDialog = true },
                isOnPreferencesScreen = false
            )
        },
        snackbarHost = { CustomSnackbarHost(snackbarHostState) },
        ...
    ) {
        LoginContainer(
            ...
            onLoginClick = {
                // A LÓGICA DE VERIFICAÇÃO DE LOGIN E SENHA
                if (
                    preferencesViewModel.checkCredentials(
                        loginUiState.login,
                        loginUiState.password
                    )
                ) {
                    navigateToList()
                    isLoginFailed = false // Reseta o estado em caso de sucesso
                } else {
                    isLoginFailed = true // Atualiza o estado da tela em caso de falha
                }
            },
        )
    }
}
```
 

 