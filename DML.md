Serve para manipulação dos dados no [[Sistema Gerenciador de Banco de Dados]]

A **DML (Linguagem de Manipulação de Dados)** é o subconjunto da Linguagem [[SQL]] que permite aos usuários e programas **inserir, consultar, atualizar e excluir dados** _dentro_ das estruturas (tabelas) criadas pela [[DDL]] (Linguagem de Definição de Dados).

No mundo da Engenharia e Ciência de Dados, a DML é a base do **[[ETL]] (Extract, Transform, Load)** e de toda a fase de exploração de dados.

## I. Os Quatro Comandos DML Essenciais ([[CRUD]])

Os quatro comandos principais da DML correspondem às operações básicas de manipulação de dados, conhecidas pelo acrônimo **CRUD** (Create, Read, Update, Delete).

|**Comando SQL**|**Operação CRUD**|**Propósito para o Profissional de Dados**|
|---|---|---|
|**`SELECT`**|**Read** (Ler)|**Extração (E)** e **Exploração** de dados. É o comando mais usado.|
|**`INSERT`**|**Create** (Criar)|**Carregamento (L)** de novos dados ou logs de sistema.|
|**`UPDATE`**|**Update** (Atualizar)|**Transformação (T)** de dados, correção e padronização.|
|**`DELETE`**|**Delete** (Deletar)|Remoção de dados antigos, irrelevantes ou incorretos (limpeza).|

---

## II. 📖 O Pilar da DML: `SELECT` (Extração e Exploração)

O comando `SELECT` é, de longe, o mais importante para você. Ele é usado para extrair o dado bruto e para realizar a maior parte da **Transformação** de dados.

### A. Sintaxe Básica e Cláusulas Chave

SQL

```
SELECT
    [DISTINCT] <colunas>
FROM
    <tabela>
WHERE
    <condições de filtro>
GROUP BY
    <colunas de agrupamento>
HAVING
    <condições em grupos>
ORDER BY
    <colunas de ordenação>
LIMIT
    <limite de registros>
```

### B. Técnicas Essenciais para Profissionais de Dados

1. **Agregação e Agrupamento (`GROUP BY`):**
    
    - Usado para resumir dados, calculando métricas (KPIs).
        
    - _Exemplo:_ Calcular o valor total de vendas por mês.
        
    - SQL
        
        ```
          SELECT MONTH(data_venda), SUM(valor)
          FROM vendas
          GROUP BY MONTH(data_venda);
        ```
        
2. **Junções (`JOIN`):**
    
    - Combina dados de duas ou mais tabelas com base em colunas relacionadas (Chaves Estrangeiras).
        
    - _Tipos:_ `INNER JOIN` (apenas registros correspondentes), `LEFT JOIN` (inclui todos da tabela da esquerda), `RIGHT JOIN`, `FULL JOIN`.
        
    - _Importância:_ Essencial para enriquecer dados, como juntar dados de `CLIENTE` com dados de `PEDIDO`.
        
3. **Funções de Janela (`Window Functions`):**
    
    - Permitem realizar cálculos em um conjunto de linhas relacionadas a uma linha atual (`PARTITION BY`), sem colapsar as linhas como o `GROUP BY`.
        
    - _Exemplos:_ `ROW_NUMBER()`, `LAG()`, `LEAD()`, `RANK()`, médias móveis (`AVG() OVER(...)`).
        
    - _Importância:_ Essencial em Engenharia de Dados para séries temporais, ranking e cálculos de comparação.
        
4. **Consulta de Subconjuntos (`Subqueries` e CTEs - Common Table Expressions):**
    
    - Usado para quebrar consultas complexas em partes gerenciáveis ou para usar o resultado de uma consulta como entrada para outra.
        
    - _Exemplo CTE:_
        
        SQL
        
        ```
        WITH Vendas_Mensais AS (
            SELECT MONTH(data) AS Mes, SUM(valor) AS Total
            FROM vendas GROUP BY 1
        )
        SELECT Mes, Total FROM Vendas_Mensais WHERE Total > 10000;
        ```
        

---

## III. 📥 `INSERT` (Carregamento de Dados)

O comando `INSERT` é o principal mecanismo para injetar dados em tabelas (fase **Load** do ETL).

### A. Inserção Simples (Registro por Registro)

Usado tipicamente para inserir dados de controle ou pequenos volumes:

SQL

```
INSERT INTO Cliente (ID_Cliente, Nome, Data_Nascimento)
VALUES (101, 'Alice Silva', '1990-01-15');
```

### B. Inserção Massiva (`INSERT INTO ... SELECT`)

É a forma mais comum de carregamento em Engenharia de Dados. Permite pegar o resultado de uma consulta e carregá-lo em outra tabela (ex: carregando dados de _staging_ para _produção_ após transformações):

SQL

```
INSERT INTO Tabela_Producao (col1, col2, col3)
SELECT
    col_origem_A,
    col_origem_B * 1.10,  -- Aplica uma transformação (aumento de 10%)
    col_origem_C
FROM
    Tabela_Staging
WHERE
    status = 'VALIDADO';
```

---

## IV. 🔄 `UPDATE` (Transformação e Correção)

O `UPDATE` é vital na fase de **Transformação** de dados e para a limpeza (_data cleansing_).

### A. Sintaxe Básica

SQL

```
UPDATE
    <tabela>
SET
    <coluna1> = <novo_valor1>,
    <coluna2> = <novo_valor2>
WHERE
    <condições para especificar quais registros atualizar>;
```

### B. Correção e Padronização

- **Preenchimento de Missings:** Preencher valores nulos (NULL) com um valor padrão.
    
    SQL
    
    ```
    UPDATE Clientes
    SET Idade = 0
    WHERE Idade IS NULL;
    ```
    
- **Correção de Valores:** Atualizar o formato de dados.
    
    SQL
    
    ```
    UPDATE Produtos
    SET Nome_Categoria = UPPER(Nome_Categoria) -- Padroniza para caixa alta
    WHERE Nome_Categoria = 'roupas';
    ```
    

---

## V. 🗑️ `DELETE` (Limpeza de Dados)

O `DELETE` remove linhas inteiras de uma tabela. É crucial na Engenharia de Dados para a manutenção e conformidade de dados (ex: GDPR, LGPD).

### A. Sintaxe e Cuidado Essencial

SQL

```
DELETE FROM
    <tabela>
WHERE
    <condições para especificar quais registros remover>;
```

### B. Dicas Críticas:

- **Sempre use `WHERE`:** Um `DELETE` sem a cláusula `WHERE` apagará **TODOS** os dados da tabela.
    
- **Limpeza de Logs:** Remoção de logs e dados temporários após um certo período.
    
    SQL
    
    ```
    DELETE FROM Logs_Sistema
    WHERE Data_Criacao < DATE_SUB(CURRENT_DATE(), INTERVAL 365 DAY);
    ```
    

---

### Resumo para o Profissional de Dados

Para você, a DML é a linguagem universal de manipulação:

|**Contexto**|**Comando DML**|**Uso Principal**|
|---|---|---|
|**Análise/Modelagem**|`SELECT`|Exploração de dados (EDA), seleção de _features_, criação de datasets.|
|**Engenharia de Dados (ETL)**|`INSERT INTO ... SELECT`|Carregamento (Load) de dados transformados em _data marts_ ou _data warehouses_.|
|**Limpeza de Dados**|`UPDATE`, `DELETE`|Padronização, correção de erros e remoção de redundância/dados desatualizados.|