[[DDL]]

**Definição dos Dados** é a função inaugural e mais crítica do Sistema Gerenciador de Banco de Dados (SGBD), pois é ela que estabelece a "planta baixa" e as "regras de construção" de todo o seu repositório de informações.

Esta função é executada através da **Linguagem de Definição de Dados (DDL)**.

### 1. O Conceito Central: DDL (Data Definition Language)

A DDL é o subconjunto de comandos [[SQL]] (ou linguagens equivalentes em [[NoSQL]]) responsável pela criação, modificação e remoção da **estrutura** (o _schema_), e não dos dados em si.

Os principais comandos DDL em um SGBD Relacional são:

|**Comando DDL**|**Função**|**Exemplo (Simplificado)**|
|---|---|---|
|**`CREATE`**|Cria novos objetos no banco de dados (tabelas, índices, visões, etc.).|`CREATE TABLE Clientes (...)`|
|**`ALTER`**|Modifica a estrutura de um objeto existente (adiciona colunas, altera tipos, etc.).|`ALTER TABLE Clientes ADD COLUMN Email VARCHAR(100)`|
|**`DROP`**|Remove um objeto inteiro (tabela, índice, visão) e todos os seus dados.|`DROP TABLE Clientes`|
|**`TRUNCATE`**|Remove todos os dados de uma tabela, mas mantém a estrutura. (Tecnicamente, DDL ou DML dependendo do BD, mas atua na estrutura lógica).|`TRUNCATE TABLE Clientes`|
[[DROP vs. TRUNCATE]]

### 2. Criação da Estrutura (_Schema_)

Esta é a fase onde o SGBD é instruído sobre como organizar a informação.

#### a. Definição de Tabelas (Entidades)

O SGBD define:

- **Nome da Tabela:** O nome lógico da coleção de dados (ex: `Pedidos`, `Produtos`).
    
- **Colunas (Atributos):** Cada coluna recebe um nome e, crucialmente, um **Tipo de Dado**.
    
    - _Exemplos de Tipos:_ `INTEGER` (números inteiros), `VARCHAR` (texto de tamanho variável), `DATE` (data), `BOOLEAN` (verdadeiro/falso).
        
    - **Importância:** O tipo de dado define o espaço de armazenamento alocado e as operações matemáticas/lógicas permitidas.
        

#### b. Definição de Relacionamentos

A função de Definição dos Dados estabelece como as tabelas se conectam, garantindo a **Integridade Referencial**.

- **Chave Primária (`PRIMARY KEY` - PK):** Define qual coluna ou conjunto de colunas identifica **única e exclusivamente** cada linha da tabela. O SGBD garante que não haverá duplicatas e que o valor não será nulo (`NOT NULL`).
    
- **Chave Estrangeira (`FOREIGN KEY` - FK):** Define uma coluna que referencia a Chave Primária de outra tabela. O SGBD aplica as **regras de cascata** (o que acontece se você tentar excluir um registro pai, como um cliente com pedidos associados).
    

### 3. O Metadados e o Catálogo do SGBD

O resultado mais importante da Definição dos Dados é a criação do **Metadados**.

- **Metadados:** São "dados sobre os dados". Em vez de armazenar o registro do cliente ("João Silva"), o metadados armazena a informação de que a coluna "Nome" deve ser do tipo texto e ter no máximo 100 caracteres.
    
- **Catálogo do Sistema (ou Dicionário de Dados):** É onde o SGBD armazena todos os metadados. O Catálogo é um conjunto de tabelas internas que descrevem a estrutura de todas as tabelas, índices, usuários, permissões e restrições do banco de dados.
    
    - **Função:** Toda vez que um usuário executa uma consulta (`SELECT`), o SGBD consulta primeiro seu Catálogo para saber quais colunas existem, seus tipos, e como os dados estão fisicamente armazenados, antes de executar a recuperação.
        

### 4. Definição de Restrições (Constraints)

As restrições são regras de integridade que a Definição dos Dados impõe para garantir a qualidade e a validade da informação:

- **`NOT NULL`:** Garante que um campo deve ter um valor (não pode ser deixado em branco).
    
- **`UNIQUE`:** Garante que todos os valores em uma coluna sejam diferentes (ex: um número de CPF).
    
- **`CHECK`:** Permite especificar uma condição que todos os dados na coluna devem satisfazer (ex: `CHECK (Preco > 0)`).
    

### 5. O Papel no Mundo NoSQL (Documentos e Big Data)

Mesmo no mundo _Schema-less_ do NoSQL, o conceito de definição de dados evoluiu:

- **Bancos de Documentos (ex: MongoDB):** Embora não haja um DDL rígido, o desenvolvedor usa a definição de dados para criar **Índices** (o equivalente a criar um atalho para busca rápida), que são essenciais para a performance, mesmo que o _schema_ dos documentos seja flexível.
    
- **Data Lakehouse (ex: Databricks, BigQuery):** A definição de dados é fundamental para impor estrutura (esquema) sobre arquivos de dados brutos (que antes eram "sem esquema"), tornando-os otimizados para consultas analíticas massivas. Isso é chamado de **"Schema-on-Read"** (esquema na leitura).
    

Em resumo, a **Definição dos Dados** é o estágio onde a abstração do mundo real é traduzida em uma estrutura lógica e física dentro do SGBD, definindo não só onde e como os dados serão armazenados, mas **sob quais regras** eles devem ser regidos para manter sua integridade ao longo do tempo.