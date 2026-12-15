# 📒 e-Agenda

Sistema web para organização pessoal, desenvolvido para centralizar o gerenciamento de contatos, compromissos, categorias, despesas e tarefas em uma única aplicação.

A aplicação reúne funcionalidades de organização e controle, permitindo administrar informações pessoais, acompanhar atividades e gerenciar compromissos e despesas.

<p align="center">
  <img src="https://img.shields.io/badge/C%23-.NET%2010-512BD4?logo=dotnet&logoColor=white" alt="C# e .NET 10">
  <img src="https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?logo=dotnet&logoColor=white" alt="ASP.NET Core MVC">
  <img src="https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white" alt="SQL Server">
  <img src="https://img.shields.io/badge/Dapper-ORM-512BD4?logo=dotnet&logoColor=white" alt="Dapper">
  <img src="https://img.shields.io/badge/Bootstrap-5.3.8-7952B3?logo=bootstrap&logoColor=white" alt="Bootstrap">
  <img src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Microsoft%20Azure-Cloud-0078D4?logo=microsoftazure&logoColor=white" alt="Microsoft Azure">
</p>

<p align="center">
  <a href="https://e-agenda-gmbfawbqaghrbkaa.chilecentral-01.azurewebsites.net/">
    <img src="https://img.shields.io/badge/🌐_ACESSAR_APLICAÇÃO_PUBLICADA-4169A1?style=for-the-badge" alt="Acessar aplicação publicada">
  </a>
</p>

<p align="center">
  <img src="./.docs/home.gif" alt="Demonstração da aplicação e-Agenda" width="850">
</p>

---

## 📌 Sobre o projeto

O **e-Agenda** é uma aplicação web desenvolvida com ASP.NET Core MVC, organizada em camadas e voltada à organização pessoal.

O sistema permite administrar contatos, compromissos, categorias, despesas e tarefas, oferecendo recursos para acompanhar atividades, organizar informações e controlar compromissos e gastos.

## ⚙️ Funcionalidades

| Módulo | O que oferece |
|---|---|
| 👥 **Contatos** | Cadastro, edição, exclusão e consulta de contatos. |
| 📅 **Compromissos** | Cadastro, edição, exclusão e consulta de compromissos, com informações de data, horário e modalidade. |
| 🏷️ **Categorias** | Gerenciamento de categorias e consulta das despesas vinculadas. |
| 💰 **Despesas** | Cadastro, edição, exclusão e consulta de despesas, com valores, datas e formas de pagamento. |
| 📝 **Tarefas** | Gerenciamento de tarefas, prioridades, situações e acompanhamento do progresso por meio de itens. |

---

## 📋 Requisitos funcionais e regras de negócio

### 👥 1. Módulo de Contatos

**Requisitos funcionais**

- Cadastrar novos contatos.
- Editar contatos cadastrados.
- Excluir contatos cadastrados.
- Visualizar os contatos cadastrados.

**Regras de negócio**

Campos obrigatórios:

- Nome (entre 2 e 100 caracteres).
- E-mail (formato válido).
- Telefone (com DDD).

Campos opcionais:

- Cargo (até 100 caracteres).
- Empresa (até 100 caracteres).

Validações:

- Não permitir contatos com o mesmo e-mail ou telefone.
- Não permitir excluir um contato que possua compromissos vinculados.

---

### 📅 2. Módulo de Compromissos

**Requisitos funcionais**

- Cadastrar novos compromissos.
- Editar compromissos cadastrados.
- Excluir compromissos cadastrados.
- Visualizar os compromissos cadastrados.

**Regras de negócio**

Campos obrigatórios:

- Assunto (entre 2 e 100 caracteres).
- Data do compromisso.
- Horário de início.
- Horário de término.
- Modalidade (Remoto ou Presencial).

Campos condicionais:

- Local (para compromissos presenciais).
- Link (para compromissos remotos).

Campo opcional:

- Contato vinculado.

Validações:

- A data do compromisso deve ser hoje ou futura.
- O horário de término deve ser posterior ao horário de início.
- Os compromissos possuem informações de data e horário para organização da agenda.

---

### 🏷️ 3. Módulo de Categorias

**Requisitos funcionais**

- Cadastrar novas categorias.
- Editar categorias existentes.
- Excluir categorias.
- Visualizar todas as categorias.
- Consultar as despesas pertencentes a uma categoria específica.
- Visualizar o total de despesas por categoria.

**Regras de negócio**

Campo obrigatório:

- Título (entre 2 e 100 caracteres).

Validações:

- Não permitir categorias com títulos duplicados, desconsiderando diferenças entre maiúsculas e minúsculas e espaços nas extremidades.
- Não permitir excluir categorias que possuam despesas vinculadas.
- Uma categoria pode ser cadastrada sem despesas associadas.

---

### 💰 4. Módulo de Despesas

**Requisitos funcionais**

- Cadastrar novas despesas.
- Editar despesas existentes.
- Excluir despesas.
- Visualizar todas as despesas.

**Regras de negócio**

Campos obrigatórios:

- Descrição (entre 2 e 100 caracteres).
- Valor (em reais).
- Forma de pagamento (À Vista, Crédito ou Débito).
- Uma ou mais categorias.

Campo opcional:

- Data de ocorrência.

Validações:

- O valor da despesa deve ser positivo.
- A data de ocorrência pode ser informada pelo usuário.
- Quando a data não é informada, o sistema utiliza a data atual.
- Toda despesa deve estar associada a pelo menos uma categoria existente.

---

### 📝 5. Módulo de Tarefas

**Requisitos funcionais**

- Cadastrar novas tarefas.
- Editar tarefas existentes.
- Excluir tarefas.
- Visualizar todas as tarefas.
- Consultar tarefas pendentes e concluídas.
- Filtrar tarefas por prioridade.

**Regras de negócio**

Campos:

- Título (entre 2 e 100 caracteres).
- Prioridade (Baixa, Normal ou Alta).
- Data de criação.
- Data de conclusão.
- Status de conclusão.
- Percentual de conclusão.
- Itens da tarefa (opcionais).

Validações e comportamentos:

- Uma nova tarefa é criada com status Pendente.
- A data de criação é registrada automaticamente.
- O progresso inicial é de 0%.
- O progresso é atualizado conforme os itens da tarefa são concluídos.
- Ao concluir todos os itens, a tarefa registra sua conclusão.

#### 📋 5.1 Módulo de Itens de Tarefas

**Requisitos funcionais**

- Adicionar itens a uma tarefa.
- Remover itens de uma tarefa.
- Visualizar os itens vinculados.
- Concluir itens.
- Reabrir itens concluídos.
- Acompanhar o percentual de conclusão da tarefa.

**Regras de negócio**

Campos obrigatórios:

- Título (entre 2 e 100 caracteres).
- Status de conclusão.
- Tarefa vinculada.

Validações e comportamentos:

- Cada item deve pertencer a uma tarefa.
- Os itens são iniciados como pendentes.
- O progresso da tarefa é recalculado conforme a situação dos itens.
- Quando todos os itens são concluídos, a tarefa registra a data de conclusão.
- Ao reabrir um item, o progresso é atualizado novamente.

---

## 🛠️ Tecnologias utilizadas

| Categoria | Tecnologias |
|---|---|
| Linguagem | C# |
| Framework | .NET 10, ASP.NET Core MVC |
| Interface | Razor Views, Bootstrap 5.3.8, Bootstrap Icons, CSS e JavaScript |
| Banco de dados | SQL Server |
| Persistência | Dapper e Microsoft.Data.SqlClient |
| Mapeamento | AutoMapper |
| Resultados e tratamento | FluentResults |
| Logs e monitoramento | Serilog e New Relic |
| Projeto de banco de dados | Microsoft.Build.Sql |
| Integração contínua | GitHub Actions |
| Hospedagem | Microsoft Azure |

---

## 🏗️ Arquitetura e organização do projeto

O projeto utiliza ASP.NET Core MVC e uma arquitetura organizada em camadas, separando as responsabilidades da aplicação.

A solução é composta pela aplicação web e pelo projeto responsável pelo esquema do banco de dados.

| Projeto / Diretório | Responsabilidade |
|---|---|
| `EAgenda.WebApp` | Aplicação web ASP.NET Core MVC. |
| `Apresentacao` | Camada de apresentação, controllers e views. |
| `Aplicacao` | Serviços e casos de uso. |
| `Dominio` | Entidades e regras de negócio. |
| `Infra` | Persistência e acesso aos dados. |
| `Compartilhado` | Componentes e recursos compartilhados. |
| `EAgenda.Database` | Projeto de banco de dados SQL Server. |

A persistência utiliza Dapper e Microsoft.Data.SqlClient para comunicação com o SQL Server.

---

## 🚀 Como utilizar

### Requisitos

- .NET 10.0 SDK.
- SQL Server.
- New Relic License Key.

### 1. Clone o repositório

```bash
git clone https://github.com/JuliaaHartmann/e-agenda.git
```

### 2. Acesse a pasta do projeto

```bash
cd e-agenda
```

### 3. Restaure as dependências

```bash
dotnet restore
```

### 4. Configure o ambiente

Configure a conexão com o SQL Server por meio de `ConnectionStrings:EAgenda`.

O banco de dados deve estar acessível e com o esquema previamente provisionado.

Configure também a chave de licença do New Relic por meio de `NewRelic:LicenseKey`, utilizando o User Secrets do projeto `EAgenda.WebApp`.

Não inclua credenciais ou chaves privadas no repositório.

### 5. Execute a aplicação

```bash
dotnet run --project EAgenda.WebApp
```

A aplicação estará disponível em:

**http://localhost:5135**

---

## ☁️ Publicação

O projeto possui integração contínua com GitHub Actions e publicação na Microsoft Azure.

O processo de publicação contempla a compilação da aplicação web e a preparação do banco de dados SQL Server por meio do projeto `EAgenda.Database`.

Os workflows de publicação estão disponíveis no diretório:

`.github/workflows/`

---

## 👩‍💻 Colaboradores

- Júlia Hartmann — [@JuliaaHartmann](https://github.com/JuliaaHartmann)
- Natália Bortoli Vieira — [@nataliavieirab](https://github.com/nataliavieirab)

**Projeto revisado pela [Academia do Programador](https://www.academiadoprogramador.net).**
