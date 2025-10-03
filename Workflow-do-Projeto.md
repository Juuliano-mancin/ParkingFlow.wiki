# 🛠️ Guia de Workflow e Git

Este guia visa orientar a equipe sobre como organizar e gerenciar o fluxo de trabalho usando o Git, garantindo uma estrutura clara e eficiente para o desenvolvimento do projeto.

## 🧑‍💻 Organização das Branches

Para garantir a qualidade do repositório e facilitar a comunicação e resolução de problemas, é essencial seguir uma estrutura padronizada de branches. Isso ajuda a manter o código bem organizado e facilita a colaboração entre os membros da equipe.

### 📂 Estrutura das Branches

| **Branch**                       | **Descrição**                                                                 | **Exemplo de Nome**                       |
|-----------------------------------|-------------------------------------------------------------------------------|-------------------------------------------|
| **`main`**                        | A versão **funcional** e estável do código. Deve ser atualizada antes das apresentações e entregas. | `main`                                    |
| **`develop`**                     | Branch principal de desenvolvimento. Sempre deve conter **código funcional**. | `develop`                                 |
| **`featureBackend-[funçãoDesenvolvida]`** | Branches para **funções no backend** como lógica de negócios e banco de dados. | `featureBackend-login`, `featureBackend-authentication` |
| **`featureFrontend-[funçãoDesenvolvida]`** | Branches para **funções no frontend**, como CSS, JS, e melhorias visuais. | `featureFrontend-layout`, `featureFrontend-signup` |
| **`fix-[nomeCorreção]`**          | Branches para corrigir **bugs** ou **erros** específicos. Pode ser no backend ou frontend. | `fix-bug-login`, `fix-header`             |

## ⚙️ Fluxo de Trabalho

A seguir, descrevemos o fluxo de trabalho para garantir que as branches e o código sejam bem organizados e fáceis de gerenciar.

### Passos para o Fluxo de Trabalho:

1. **Atualizar o repositório local**  
   Sempre comece atualizando seu repositório local com as últimas mudanças do repositório remoto:
   ```bash
   git pull origin develop

2. **Mudar para a branch develop**  
   Antes de iniciar qualquer nova tarefa, mude para a branch develop:
   ```bash
   git checkout develop

3. **Criar uma nova branch de feature**  
   Crie uma nova branch para a funcionalidade que você vai desenvolver, seguindo o formato de nomeação:
   ```bash
   git checkout -b feature[NomeFuncionalidade]

4. **Fazer o commit**<br>
   Após realizar as modificações e testa-las, faça o commit com uma mensagem padronizada. A mensagem deve ter um título e, se necessário, um corpo explicativo.
   Exemplo de mensagem de commit:
   ```bash
   git commit -m "Adicionar validação de login no backend" 
   -m "Foi adicionada a validação de login com e-mail e senha, verificando se o usuário existe no banco de dados."

5. **Fazer push na branch remota**
   Após o commit, envie as mudanças para o repositório remoto:
   ```bash
   git push origin feature[NomeFuncionalidade]

# 📝 Exemplo de Mensagem de Commit

| **Título** | **Corpo** |
|------------|-----------|
| **Adicionar funcionalidade de login** | Foi implementada a funcionalidade de login no backend, onde o sistema verifica a existência do usuário no banco de dados e retorna um token de autenticação. |
| **Corrigir erro no layout da homepage** | O layout da homepage foi ajustado, corrigindo o problema de centralização do cabeçalho. |

---

# 🧹 Exclusão de Branches

É importante manter o repositório limpo e organizado, excluindo branches que não são mais necessárias. Veja como e quando excluir branches:

## 💡 Como Excluir Branches:

| Ação                       | Comando                                                                                          |
|----------------------------|--------------------------------------------------------------------------------------------------|
| **Excluir branch local**    | Após a mesclagem da feature ou correção, exclua a branch local com: `git branch -d feature[NomeFuncionalidade]` |
| **Excluir branch remota**   | Para excluir uma branch no repositório remoto, use: `git push origin --delete feature[NomeFuncionalidade]`  |

---

# 🚫 Exceções:

## Nunca exclua a branch develop:
A branch **develop** é essencial para o fluxo de trabalho e nunca deve ser excluída.

---

# 💬 Dicas para Mensagens de Commit

- **Seja claro e objetivo**: Mensagens curtas e descritivas ajudam a entender rapidamente o que foi alterado.
- **Use o tempo verbal correto**: Sempre escreva o título do commit no imperativo (exemplo: "Adicionar", "Corrigir", "Remover").
- **Inclua detalhes quando necessário**: O corpo da mensagem pode ser usado para explicar por que a mudança foi feita e como ela impacta o sistema.
