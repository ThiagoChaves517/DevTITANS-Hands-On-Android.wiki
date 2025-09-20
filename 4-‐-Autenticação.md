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

#### Código: `MyCustomComposable.kt`
```kotlin
  ...

@Composable
fun CustomSnackbarHost(snackbarHostState: SnackbarHostState) {
    SnackbarHost(snackbarHostState) { data ->
        Snackbar(
            containerColor = MaterialTheme.colorScheme.errorContainer,
            contentColor = MaterialTheme.colorScheme.onErrorContainer,
            modifier = Modifier
                .padding(vertical = 16.dp)
                .alpha(0.9f)
        ) {
            Row(
                modifier = Modifier
                    .fillMaxWidth(),
                horizontalArrangement = Arrangement.Center,
                verticalAlignment = Alignment.CenterVertically
            ) {
                AndroidIconWithRoundedImageBackground()
                Text(
                    text = data.visuals.message,
                    modifier = Modifier
                        .padding(start = 8.dp)
                )
            }
        }
    }
}

@Composable
fun AndroidIconWithRoundedImageBackground() {
    Box(
        contentAlignment = Alignment.Center,
        modifier = Modifier
            .size(52.dp)
    ) {
        Image(
            painter = painterResource(id = R.drawable.ic_launcher_background),
            contentDescription = "Imagem de fundo",
            modifier = Modifier
                .size(52.dp)
                .clip(shape = RoundedCornerShape(6.dp))
        )
        Icon(
            imageVector = Icons.Default.Android,
            contentDescription = "Ícone do Android",
            tint = MaterialTheme.colorScheme.onErrorContainer,
            modifier = Modifier.size(36.dp)
        )
    }
}   
```

#### Código: `PlainTextApp.kt`
```kotlin
  ...
        // Construtor de rotas para a tela de Lista de senhas
        // Screen.List: Objeto serializável que associa uma rota a um Composable.
        composable<Screen.List> {
            ListView()
        }
  ...
```

### ScreenShoot: Medium Phone API 36.0 - Mensagem de erro de autenticação (Modo Retrato e Paisagem)
<img width="256" alt="image" src="https://github.com/user-attachments/assets/ec4faf53-81ce-4534-9753-761a7d9c9340" />
<img width="512" alt="image" src="https://github.com/user-attachments/assets/c41c1baa-0c75-4c97-a305-06296ab391e6" />



 