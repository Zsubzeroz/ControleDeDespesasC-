# 💸 Controle de Despesas

Um aplicativo desktop desenvolvido em **C# (Windows Forms)** para o gerenciamento e controle eficiente de contas e despesas pessoais ou empresariais.

---

## 📋 Funcionalidades

- **Gerenciamento de Contas:** Cadastro, edição e exclusão de registros de contas.
- **Visualização em Tabela:** Grid interativo para visualização rápida e ordenada de todas as despesas registradas.
- **Campos Detalhados:**
  - `Código` (ID Único)
  - `Descrição` (Detalhamento do gasto)
  - `Data` (Data da despesa)
  - `Categoria` (Classificação da conta)
  - `Valor` (Custo monetário da despesa)
- **Persistência em Banco de Dados:** Integração completa com o **SQL Server** via `DataSet` e `TableAdapters`.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** [C#](https://learn.microsoft.com/en-us/dotnet/csharp/)
- **Framework:** [.NET Framework 4.5](https://learn.microsoft.com/en-us/dotnet/framework/)
- **Interface Gráfica:** Windows Forms
- **Banco de Dados:** [SQL Server / SQLEXPRESS](https://www.microsoft.com/pt-br/sql-server)
- **Design de Dados:** `Typed DataSets` (`.xsd`) para mapeamento e manipulação de dados em memória.

---

## 📂 Estrutura do Projeto

```text
├── ControleDeDespesas
│   └── ControleDeDespesas  -
│       ├── ControleDeDespesas.sln
│       └── ControleDeDespesas
│           ├── App.config
│           ├── ControleDeDespesas.csproj
│           ├── DespesasDataSet.xsd
│           ├── frmPrincipal.cs
│           └── Program.cs
└── Imagens
    └── ícone_formulário.ico
```

---

## 🚀 Como Executar o Projeto

### Pré-requisitos
Antes de começar, certifique-se de ter os seguintes componentes instalados:
1. [Visual Studio](https://visualstudio.microsoft.com/) (com suporte para Desenvolvimento para Desktop com .NET)
2. [Microsoft SQL Server Express](https://www.microsoft.com/pt-br/sql-server/sql-server-downloads)

### 1. Configuração do Banco de Dados
O projeto utiliza uma conexão com o SQL Server local. Você deve criar o banco de dados `Despesas` e a tabela `Contas` conforme a estrutura abaixo:

```sql
CREATE DATABASE Despesas;
GO

USE Despesas;
GO

CREATE TABLE Contas (
    ID_CONTA INT IDENTITY(1,1) PRIMARY KEY,
    DESCRICAO VARCHAR(255) NOT NULL,
    DATA DATE NOT NULL,
    CATEGORIA VARCHAR(100) NOT NULL,
    VALOR DECIMAL(10, 2) NOT NULL
);
GO
```

### 2. Configurando a String de Conexão
Caso seu servidor do SQL Server Express utilize uma instância ou credenciais diferentes, ajuste a string de conexão no arquivo `App.config`:

```xml
<connectionStrings>
    <add name="ControleDeDespesas.Properties.Settings.DespesasConnectionString"
        connectionString="Data Source=localhost\SQLEXPRESS;Initial Catalog=Despesas;Integrated Security=True;Pooling=False"
        providerName="System.Data.SqlClient" />
</connectionStrings>
```

### 3. Abrindo e Executando
1. Abra o arquivo `ControleDeDespesas.sln` no Visual Studio.
2. Certifique-se de restaurar os pacotes (se houver).
3. Pressione `F5` ou clique em **Iniciar** para rodar o aplicativo.

---

## 🎨 Design e Interface

O aplicativo oferece uma interface clara e intuitiva, com botões de navegação no topo (BindingNavigator) que facilitam a inserção de novos registros, navegação entre dados já cadastrados, exclusão e salvamento direto no banco de dados.
