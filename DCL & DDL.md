# 🤝 DCL e DDL: Organizando Permissões

A melhor prática em segurança de banco de dados é usar **Roles** (Papéis/Grupos) em vez de atribuir permissões diretamente a usuários individuais.

1. A **[[DDL]] define os **Objetos** (Tabelas, _Views_, etc.) e as **Roles**.
    
2. A **[[DCL]]DCL** define as **Permissões** sobre esses Objetos e atribui essas Roles aos **Usuários**.
    

## Passo 1: Definição (DDL) de Objetos e Roles

Primeiro, o DBA ou Engenheiro de Dados usa comandos DDL para criar a estrutura e os grupos de segurança.

### 1. DDL: Criação da Tabela

Criamos um objeto (`TABELA`) ao qual as permissões serão aplicadas:

SQL

```
-- DDL: Cria a tabela de vendas
CREATE TABLE Vendas (
    id_venda INT PRIMARY KEY,
    id_cliente INT,
    valor_total DECIMAL(10, 2),
    data_venda DATE
);
```

### 2. DDL: Criação de Roles (Grupos de Permissão)

Em vez de criar permissões para cada pessoa (João, Maria, Pedro), criamos grupos que refletem as responsabilidades no time:

SQL

```
-- DDL: Cria a Role para Analistas (só podem ler)
CREATE ROLE role_analistas;

-- DDL: Cria a Role para Engenheiros (podem manipular dados)
CREATE ROLE role_engenheiros;
```

## Passo 2: Controle (DCL) das Permissões

Em seguida, usamos a DCL (`GRANT`/`REVOKE`) para definir o que cada grupo de permissão pode fazer.

### 1. DCL: Concedendo Permissões às Roles

Atribuímos as ações aos grupos que criamos.

SQL

```
-- DCL: Analistas só podem CONSULTAR a tabela Vendas
GRANT SELECT ON Vendas TO role_analistas;

-- DCL: Engenheiros podem CONSULTAR, INSERIR e ATUALIZAR
GRANT SELECT, INSERT, UPDATE ON Vendas TO role_engenheiros;
```

_Note que Analistas não podem inserir ou atualizar, e Engenheiros não podem deletar (DELETE) – aplicando o Princípio do Mínimo Privilégio._

## Passo 3: Atribuição de Usuários (DCL/Comando de Controle de Usuários)

Finalmente, atribuímos as _roles_ aos usuários reais:

SQL

```
-- DCL: Atribui a Role de Analista ao usuário Maria
GRANT role_analistas TO usuario_maria;

-- DCL: Atribui a Role de Engenheiro ao usuário João
GRANT role_engenheiros TO usuario_joao;
```

### 🎯 O Resultado:

|**Usuário**|**Permissões Efetivas**|**Acesso à Tabela Vendas**|
|---|---|---|
|**`usuario_maria`**|`SELECT`|Pode ver os dados, mas não pode alterar ou inserir.|
|**`usuario_joao`**|`SELECT`, `INSERT`, `UPDATE`|Pode manipular e corrigir dados, mas não pode apagar (DELETE).|

Este modelo, onde a segurança é baseada em _Roles_, torna a administração muito mais simples. Para dar a Pedro as mesmas permissões que Maria, basta executar: `GRANT role_analistas TO usuario_pedro;`.

# 🕵️ DCL e Views: Segurança no Nível da Coluna

O objetivo aqui é garantir que a tabela principal de dados permaneça segura (restrita a DBAs e Engenheiros), enquanto os usuários de análise (Cientistas de Dados/Analistas) recebem apenas uma **visão parcial** dos dados, que exclui informações sensíveis.

## Cenário: Tabela de Funcionários

A tabela principal (`FUNCIONARIOS_PROD`) contém dados sensíveis:

|**Coluna**|**Conteúdo**|**Sensibilidade**|
|---|---|---|
|`ID_Funcionario`|Chave Primária|Baixa|
|`Nome`|Nome Completo|Média|
|`CPF`|Documento de Identidade|**Alta**|
|`Salario`|Remuneração|**Alta**|
|`Departamento`|Departamento|Baixa|

## Passo 1: Definição da Tabela (DDL) e do Usuário

SQL

```
-- DDL: Cria a tabela com dados sensíveis
CREATE TABLE FUNCIONARIOS_PROD (
    ID_Funcionario INT PRIMARY KEY,
    Nome VARCHAR(100),
    CPF VARCHAR(11),          -- DADO SENSÍVEL
    Salario DECIMAL(10, 2),    -- DADO SENSÍVEL
    Departamento VARCHAR(50)
);

-- DDL: Cria a role para os Analistas
CREATE ROLE role_analistas;

-- DCL: Usuário João é um Analista
GRANT role_analistas TO usuario_joao;
```

## Passo 2: Criação da View Segura (DDL)

Criamos uma **View** que seleciona apenas as colunas que **não são sensíveis**. A View se comporta como uma tabela virtual, mas os dados vêm da tabela `FUNCIONARIOS_PROD`.

SQL

```
-- DDL: Cria a View 'Visao_Analise' que EXCLUI CPF e Salario
CREATE VIEW Visao_Analise AS
SELECT
    ID_Funcionario,
    Nome,
    Departamento
FROM
    FUNCIONARIOS_PROD;
```

## Passo 3: Implementação da Segurança (DCL)

Aqui está o ponto-chave da segurança. As permissões são dadas à **View**, e não à tabela de produção.

### 1. Negar Acesso Direto à Tabela (Segurança Máxima)

Primeiro, garantimos que ninguém, exceto o DBA e o Engenheiro de Dados, tenha acesso à tabela de produção:

SQL

```
-- DCL: Garante que a role_analistas não possa ler a tabela original
REVOKE SELECT ON FUNCIONARIOS_PROD FROM PUBLIC; 
-- OU: Não conceder o SELECT em primeiro lugar.
```

### 2. Conceder Acesso Apenas à View (Visão Limitada)

Concedemos o privilégio `SELECT` à `role_analistas`, mas **somente** sobre a View que criamos:

SQL

```
-- DCL: Analistas podem ler a View, mas não a tabela original
GRANT SELECT ON Visao_Analise TO role_analistas;
```

### 🎯 Resultado Prático

Quando o `usuario_joao` (que pertence à `role_analistas`) tenta acessar os dados:

|**Ação do Usuário João**|**Resultado**|**Motivo (DCL)**|
|---|---|---|
|`SELECT * FROM Visao_Analise;`|**Sucesso.** Vê `ID_Funcionario`, `Nome` e `Departamento`.|Tem `SELECT` concedido na `Visao_Analise`.|
|`SELECT Salario, CPF FROM Visao_Analise;`|**Erro.** Colunas `Salario` e `CPF` não existem na `View`.|A DDL da View as excluiu.|
|`SELECT * FROM FUNCIONARIOS_PROD;`|**Erro.** Permissão negada.|A DCL não concedeu o `SELECT` na tabela original.|

Dessa forma, a **DDL** (criando a View) define o que o usuário **pode ver**, e a **DCL** (concedendo `SELECT` apenas na View) define o **como** e o **onde** o usuário acessa, garantindo a privacidade dos dados sensíveis.