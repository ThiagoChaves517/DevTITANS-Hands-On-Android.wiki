# Relatório de Atividades: Componente `ListCompose`

Este relatório detalha a função `@Composable fun ListCompose`, que é o **coração da tela de listagem de senhas**.  
Ela é responsável por montar a estrutura completa da tela e conectar os diferentes componentes de UI.

---

## 📌 O que o `ListCompose` faz

### 🔹 Estrutura da Tela
- Utiliza o **`Scaffold`** para criar a estrutura básica da tela.
- Essa estrutura inclui:
  - Uma **barra superior (TopBar)**.
  - Um **botão de ação flutuante (FloatingActionButton)**.

### 🔹 Exibição da Lista
- Usa o **`LazyColumn`** para exibir a lista de senhas de forma eficiente.
- O `LazyColumn` é ideal para listas grandes, pois:
  - Só compõe e exibe os itens que estão visíveis na tela.
  - Economiza recursos e melhora a performance.

---

## ⚙️ Componentes Filhos

### ➕ `AddButton`
- Botão com o ícone de **+**.
- É posicionado no `floatingActionButton` do `Scaffold`.
- Recebe a função **`onAddPassword`** como parâmetro.
- Permite chamar a **navegação para a tela de edição**.

### 📌 `ListItem`
- Representa cada item da lista de senhas.
- Para cada item no `LazyColumn`, o `ListCompose` chama a função `ListItem`.
- Essa função desenha a **interface visual de uma única senha**.

---

## 🔗 Integração de Dados e Ações

- O `ListCompose` **lida com as ações de adicionar e editar senhas**.
- Ele recebe duas funções como parâmetros:
  - **`onAddPassword`** → passada para o `AddButton`.
  - **`onEditPassword`** → passada para o `ListItem`.
- Isso garante que a **lógica de navegação** fique separada da **UI**.

---

## ✅ Conclusão

O componente `ListCompose` estabelece uma estrutura clara para a tela de listagem de senhas, integrando:
- **UI (Scaffold, LazyColumn, componentes filhos)**  
- **Ações de navegação (adicionar e editar)**  

👉 Dessa forma, ele promove uma **separação de responsabilidades** entre **UI** e **lógica de navegação**, seguindo as boas práticas do **Jetpack Compose**.
