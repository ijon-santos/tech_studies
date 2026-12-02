**SQL** significa **Structured Query Language** (Linguagem de Consulta Estruturada).

É a linguagem padrão e mais utilizada para **comunicação** e **interação** com bancos de dados relacionais (SGBDs como MySQL, PostgreSQL, Oracle, etc.).

O SQL é uma linguagem declarativa, o que significa que você diz ao [[Sistema Gerenciador de Banco de Dados]]SGBD **o que você quer** que ele faça (ex: "Quero todos os clientes de São Paulo"), e não **como** ele deve fazer isso (o SGBD se encarrega de descobrir a maneira mais eficiente de encontrar os dados).

O SQL é classificado principalmente em três eixos: **Paradigma**, **Propósito** e **Estrutura**.

## 1. Classificação por Paradigma: [[Linguagem Declarativa]]

Esta é a classificação mais importante e define a natureza fundamental do SQL.

|**Conceito**|**Descrição**|
|---|---|
|**Linguagem Declarativa**|O usuário especifica **O QUE** ele quer que seja feito, sem se preocupar em **COMO** a tarefa será executada.|
|**Exemplo em SQL**|Ao escrever `SELECT Nome FROM Clientes WHERE Cidade = 'Recife'`, você _declara_ o conjunto de resultados desejado. Você não diz ao SGBD para varrer o disco, usar um índice específico ou criar um _hash join_.|
|**Contraste**|Linguagens **Imperativas** (como Python, Java, C) exigem que o programador especifique explicitamente o fluxo de controle, passo a passo, e a manipulação de estados (como usar _loops_, `if/else`, etc.).|

---

## 2. Classificação por Propósito: Linguagem de Domínio Específico ([[DSL]])

O SQL não é uma linguagem de programação de uso geral.

|**Conceito**|**Descrição**|
|---|---|
|**Linguagem de Domínio Específico (DSL)**|O SQL foi projetado com um objetivo muito específico: interagir com sistemas de gerenciamento de banco de dados relacional.|
|**Contraste**|Linguagens de **Propósito Geral** (GPL) como Python podem ser usadas para desenvolvimento web, análise de dados, inteligência artificial, etc. O SQL, em sua forma pura, não pode criar uma interface gráfica ou um sistema operacional.|

---

## 3. Classificação por Estrutura: Linguagem Modular

O SQL é uma coleção de subconjuntos de comandos, cada um com uma função bem definida. É o oposto de uma linguagem monolítica.

O SQL é um conjunto de linguagens, tradicionalmente dividido em 4 ou 5 subconjuntos (a diferença está na separação ou não do `SELECT`):

|**Categoria**|**Sigla**|**Propósito**|**Comandos Chave**|
|---|---|---|---|
|**Definição de Dados**|**DDL**|Define e modifica a **estrutura** dos objetos do BD.|`CREATE`, `ALTER`, `DROP`|
|**Manipulação de Dados**|**DML**|Manipula o **conteúdo** dos dados.|`INSERT`, `UPDATE`, `DELETE`|
|**Consulta de Dados**|**DQL**|Consulta e recupera dados.|`SELECT`|
|**Controle de Dados**|**DCL**|Controla as **permissões** e segurança.|`GRANT`, `REVOKE`|
|**Controle de Transação**|**TCL**|Gerencia a confiabilidade das **transações** (ACID).|`COMMIT`, `ROLLBACK`|

### A Hibridização (PL/SQL, T-SQL)

Embora o SQL padrão seja declarativo, muitos fornecedores o estenderam para incluir recursos de programação imperativa.

- **Linguagens Procedurais:** Extensões como **PL/SQL** (Oracle) e **T-SQL** (Microsoft SQL Server) adicionam elementos de linguagens de propósito geral, como variáveis, _loops_ e lógica _if/else_ dentro de procedimentos armazenados.
    
- Isso torna a linguagem **híbrida**: a consulta (`SELECT`) permanece declarativa, mas o fluxo de execução dentro de um procedimento armazenado é **procedural/imperativo**.
    

---

**Em resumo:** O SQL é primariamente uma **Linguagem Declarativa** e uma **DSL Modular** para o gerenciamento de dados.
---

### Os Quatro Pilares do SQL (Os Subconjuntos)

O SQL <span style="background:#fff88f">não</span> é uma [[linguagem monolítica]]; ele é dividido em subconjuntos que cobrem diferentes responsabilidades no [[Sistema Gerenciador de Banco de Dados]]SGBD:

| **Sigla**   | **Nome Completo**            | **Função Principal**                                      | **Comandos Chave**                     |
| ----------- | ---------------------------- | --------------------------------------------------------- | -------------------------------------- |
| **[[DML]]** | Data Manipulation Language   | Manipular os **dados** dentro das tabelas.                | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **[[DDL]]** | Data Definition Language     | Definir e modificar as **estruturas** do banco (objetos). | `CREATE`, `ALTER`, `DROP`              |
| **[[DCL]]** | Data Control Language        | Controlar **permissões** e segurança de acesso.           | `GRANT`, `REVOKE`                      |
| **[[TCL]]** | Transaction Control Language | Controlar a **confiabilidade** das transações (ACID).     | `COMMIT`, `ROLLBACK`, `SAVEPOINT`      |

### A Importância do SQL

Para um profissional de dados, o SQL é essencial porque:

1. **Extração ([[ETL]]):** É a principal ferramenta para a fase de **Extração** de dados de sistemas transacionais.
    
2. **Transformação:** Grande parte da limpeza, agregação e enriquecimento de dados (_Data Transformation_) é realizada diretamente com `SELECT` complexos.
    
3. **Análise:** Cientistas e Analistas de Dados usam SQL para preparar os _datasets_ antes de carregar em Python (Pandas) ou R.