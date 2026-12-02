[[DCL & DDL]]

Serve para controle dos Dados no [[Sistema Gerenciador de Banco de Dados]]

A **DCL (Linguagem de Controle de Dados)** é o subconjunto da linguagem [[SQL]] responsável por **controlar as permissões, direitos e acessos** que os usuários, grupos e aplicações têm sobre os objetos (tabelas, _views_, procedimentos) e as operações (consultar, inserir, atualizar, etc.) em um SGBD.

Em essência, a DCL é o mecanismo de segurança do banco de dados.

## I. Os Dois Comandos Principais da DCL

A DCL é composta por dois comandos básicos, mas extremamente poderosos:

### 1. `GRANT` (Conceder)

O comando `GRANT` é usado para **conceder** privilégios (permissões) a um usuário ou grupo de usuários (chamado de _role_).

#### Sintaxe Básica:

SQL

```
GRANT <privilégio> ON <objeto> TO <usuário_ou_role> [WITH GRANT OPTION];
```

|**Componente**|**O que é**|**Exemplo**|
|---|---|---|
|**Privilégio**|A ação que o usuário poderá executar.|`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALL PRIVILEGES`|
|**Objeto**|O alvo da permissão.|`TABELA Clientes`, `VIEW Vendas_Abertas`, `DATABASE Producao`|
|**Usuário/Role**|Quem receberá a permissão.|`user_cientista_dados`, `role_analistas`|
|**`WITH GRANT OPTION`**|Opcional. Permite que o usuário que recebeu o privilégio **repasse** essa mesma permissão a outros.|Usado por DBAs ou líderes de equipe que precisam delegar controle.|

#### Exemplos Práticos:

- **Para Cientista de Dados (apenas leitura):**
    
    SQL
    
    ```
    GRANT SELECT ON TABELA dados_brutos TO user_cientista_dados;
    ```
    
- **Para Aplicação (leitura e inserção):**
    
    SQL
    
    ```
    GRANT SELECT, INSERT ON TABELA log_acessos TO app_servidor;
    ```
    
- **Para Engenheiro de Dados (controle total na tabela):**
    
    SQL
    
    ```
    GRANT ALL PRIVILEGES ON TABELA clientes TO user_eng_dados;
    ```
    

### 2. `REVOKE` (Revogar)

O comando `REVOKE` é usado para **remover** privilégios (permissões) que foram concedidos anteriormente a um usuário ou grupo.

#### Sintaxe Básica:

SQL

```
REVOKE <privilégio> ON <objeto> FROM <usuário_ou_role> [CASCADE | RESTRICT];
```

|**Componente**|**O que é**|**Comportamento de Revogação**|
|---|---|---|
|**`CASCADE`**|Se o privilégio revogado foi repassado usando o `WITH GRANT OPTION`, o `CASCADE` revoga o privilégio **em cadeia** de todos que o receberam indiretamente.|Ação agressiva.|
|**`RESTRICT`**|Se o privilégio revogado foi repassado, o `RESTRICT` **bloqueia** a revogação (impede a operação) para evitar quebrar a hierarquia de permissões.|Ação segura (padrão em muitos SGBDs).|

#### Exemplos Práticos:

- **Remover a capacidade de exclusão de dados de um usuário:**
    
    SQL
    
    ```
    REVOKE DELETE ON TABELA transacoes FROM user_temp;
    ```
    
- **Remover todas as permissões de leitura de um _role_:**
    
    SQL
    
    ```
    REVOKE SELECT ON ALL TABLES IN SCHEMA public FROM role_analistas;
    ```
    

## II. A Importância da DCL no Mundo de Dados

Para Engenheiros e Cientistas de Dados, a DCL é crítica em dois aspectos:

### 1. Segurança e Conformidade (Engenharia de Dados)

- **Princípio do Mínimo Privilégio:** Um bom Engenheiro de Dados sempre garante que as aplicações e usuários tenham **apenas as permissões estritamente necessárias** para executar sua função. Isso minimiza o risco de vazamento ou corrupção de dados.
    
    - _Exemplo:_ A aplicação de leitura do _dashboard_ só deve ter `SELECT` na _view_ agregada, nunca `UPDATE` ou `DELETE` na tabela de produção.
        
- **Governança de Dados (LGPD/GDPR):** A DCL é usada para implementar a segurança no nível da coluna (ou linha) (Row-Level Security - RLS).
    
    - _Exemplo:_ Um Analista da Filial A só pode ter `SELECT` sobre as linhas da tabela `Clientes` onde `Filial = 'A'`.
        

### 2. Isolamento de Ambientes

- A DCL é usada para garantir que scripts de ETL rodem com permissões adequadas em ambientes de _staging_ ou desenvolvimento, mas tenham acesso estritamente limitado no ambiente de produção.
    
- Isso isola o trabalho de desenvolvimento de bugs que poderiam afetar os dados em tempo real.