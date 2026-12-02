
**SGBD** (DBMS - Database Management System) é o software responsável por gerenciar a coleção de dados inter-relacionados (o [[Banco de Dados]] ) e por fornecer um conjunto de ferramentas para acesso, manipulação, segurança e manutenção desses dados.


O **SGBD** é o **software**. É o programa que você instala no servidor e que permite criar, gerenciar, manipular e garantir a segurança dos dados.

- **O que é?** O **software** intermediário.
    
- **Função:** Atua como um _bibliotecário_ ou _porteiro_. Ele é responsável por controlar o acesso, garantir a integridade, gerenciar transações, otimizar consultas, fazer backups, etc.
    
- **Exemplos:** MySQL, PostgreSQL, Oracle Database, Microsoft SQL Server, MongoDB, SQLite.
    

> **Em resumo:** O SGBD é o **COMO** os dados são gerenciados.

O Papel do SGBD

O gerenciamento do banco de dados não é feito diretamente pelo usuário, mas sim por um software crucial: o **Sistema Gerenciador de Banco de Dados (SGBD)**.

## I. Funções e Responsabilidades Primárias do SGBD

O SGBD não é apenas um sistema de armazenamento; ele atua como um complexo intermediário entre o usuário/aplicação e os dados armazenados.

|**Função**|**Descrição**|**Importância**|
|---|---|---|
|**Gerenciamento de Dados**|Permite definir, armazenar e recuperar os dados usando linguagens como DDL, DML e DCL.|É o coração da funcionalidade; permite o CRUD (Create, Read, Update, Delete).|
|**Garantia de Integridade**|Aplica restrições (Chave Primária, Chave Estrangeira, _Not Null_) para garantir que os dados sejam válidos e consistentes.|Impede que dados inválidos ou inconsistentes sejam armazenados.|
|**Controle de Concorrência**|Gerencia o acesso simultâneo de múltiplos usuários/aplicações aos mesmos dados, sem interferência mútua.|Essencial em ambientes multiusuário; garante a correta execução das transações.|
|**Segurança e Autorização**|Controla quem pode acessar o quê e quais operações podem ser executadas (comandos `GRANT`/`REVOKE`).|Protege os dados contra acesso e manipulação não autorizados.|
|**Recuperação de Falhas**|Restaura o banco de dados para um estado consistente após falhas (energia, hardware ou software), usando _logs_ de transações e _checkpoints_.|Garante a durabilidade dos dados (propriedade D do ACID).|
|**Catálogo de Metadados**|Armazena o Dicionário de Dados (dados sobre a estrutura e regras do BD).|Torna o SGBD auto-descritivo, facilitando a manutenção e a consulta.|

## II. Arquitetura de Três Esquemas (ANSI/SPARC)

Esta arquitetura, definida pelo comitê ANSI/SPARC, é a base teórica de como os SGBDs relacionais separam a visão do usuário da visão do armazenamento físico.

Para promover a independência de dados, a maioria dos SGBDs modernos utiliza uma arquitetura com três níveis de abstração (ou esquemas):

| **Nível/Esquema**                  | **Descrição**                                                                                                              | **Objetivo**                                                                                                                 |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **1. Esquema Externo (Visão)**     | É a visão que cada usuário ou aplicação tem do banco de dados. Pode ser um subconjunto do esquema conceitual.              | **Independência Lógica de Dados:** Alterações no BD principal (se irrelevantes para a visão) não afetam o usuário/aplicação. |
| **2. Esquema Conceitual (Lógico)** | Define a estrutura lógica global de todo o banco de dados (tabelas, colunas, tipos de dados, relacionamentos, restrições). | É a representação do **MER mapeado**; é o nível de abstração que os DBAs e Designers mais utilizam.                          |
| **3. Esquema Interno (Físico)**    | Define como os dados estão **fisicamente** armazenados (estrutura de arquivos, índices, caminhos de disco).                | **Independência Física de Dados:** Alterações na alocação física de dados não afetam os esquemas lógico ou externo.          |
<font color="#ffffff"><span style="background:#fff88f">a arquitetura de três esquemas não representa as _formas de modelagem_ em si, mas sim os _níveis de abstração e visão_ de um único modelo de dados.</span></font>

### 1. Nível Externo (Visão)

- **O que é:** A visão que **cada usuário ou aplicação específica** tem do banco de dados.
    
- **Propósito:** Oferecer segurança e simplicidade. Um usuário pode ver apenas uma ou duas tabelas com algumas colunas, mesmo que o banco tenha centenas de tabelas.
    
- **Exemplo:** O Cientista de Dados pode ter uma _view_ que combina várias tabelas e exclui colunas sensíveis (como CPF). Ele só interage com essa _view_.
    

### 2. Nível Conceitual / Lógico (Global)

- **O que é:** A descrição da **estrutura lógica global** de **todo** o banco de dados.
    
- **Propósito:** Definir todas as tabelas, colunas, tipos de dados e os relacionamentos (Chaves Primárias e Estrangeiras). É aqui que o **Modelo Relacional** (derivado do MER) reside.
    
- **Exemplo:** O esquema completo com 50 tabelas, 300 colunas e todas as regras de integridade.
    

### 3. Nível Interno / Físico

- **O que é:** A descrição de como os dados estão **fisicamente armazenados** em disco.
    
- **Propósito:** Otimização de desempenho e recuperação. Inclui detalhes como índices, estruturas de arquivos, caminhos de disco, particionamento e técnicas de compressão.
    
- **Exemplo:** O SGBD cria um índice B-tree na coluna `CPF` e armazena a tabela `Clientes` em três arquivos diferentes em discos SSD.
-
### 💡 Diferença Chave:

- **[[Formas de Modelagem de Dados]] (Modelos):** São os _paradigmas_ de representação (Ex: Modelo Entidade-Relacionamento, Modelo Relacional, Modelo de Grafos, etc.).
    
- **Arquitetura de Três Esquemas:** É uma _estrutura_ conceitual que define **três diferentes visões** de um único modelo de dados relacional (ou outro) para promover a independência de dados.




## III. O Conceito Mais Importante: Transações e ACID

A capacidade mais crítica de um SGBD é o gerenciamento de **Transações**. Uma transação é uma unidade lógica e atômica de trabalho que acessa e/ou modifica o conteúdo de um banco de dados.

O SGBD deve garantir que toda transação satisfaça as propriedades **[[ACID]]**:

|**Propriedade**|**Significado**|**O que Garante**|
|---|---|---|
|**A**tomicity (Atomicidade)|Tudo ou Nada.|Uma transação deve ser executada completamente, ou não ser executada. Se falhar, todas as alterações são desfeitas (`ROLLBACK`).|
|**C**onsistency (Consistência)|Preservação de Regras.|A transação deve levar o banco de dados de um estado válido para outro estado válido, obedecendo a todas as restrições (PK, FK, _checks_).|
|**I**solation (Isolamento)|Invisibilidade de Interferência.|Múltiplas transações concorrentes devem ser executadas como se estivessem isoladas. O resultado final deve ser o mesmo que se tivessem sido executadas em série.|
|**D**urability (Durabilidade)|Permanência.|Uma vez que a transação é confirmada (`COMMIT`), as mudanças são permanentes e sobrevivem a falhas subsequentes do sistema.|

## IV. Linguagens do SGBD (SQL)

O SGBD utiliza o [[SQL]] (Structured Query Language) para comunicação. O SQL é dividido em subgrupos funcionais:

| **Subgrupo**              | **Sigla**   | **Comando-Chave**                      | **Função**                                                        |
| ------------------------- | ----------- | -------------------------------------- | ----------------------------------------------------------------- |
| **Definição de Dados**    | **[[DDL]]** | `CREATE`, `DROP`, `ALTER`,TRUNCATE     | Define e modifica as **estruturas** do banco (tabelas, esquemas). |
| **Manipulação de Dados**  | **[[DML]]** | `INSERT`, `SELECT`, `UPDATE`, `DELETE` | Manipula o **conteúdo** (dados) das tabelas.                      |
| **Controle de Dados**     | **[[DCL]]** | `GRANT`, `REVOKE`                      | Gerencia permissões e **segurança** de acesso.                    |
| **Controle de Transação** | **[[TCL]]** | `COMMIT`, `ROLLBACK`, `SAVEPOINT`      | Gerencia o status e o ciclo de vida das **transações** (ACID).    |

## V. Tipos Comuns de SGBDs

Os SGBDs são classificados principalmente pelo modelo de dados que utilizam:

1. **SGBDs Relacionais ([[SQL]]):** Os mais comuns. Armazenam dados em tabelas (relações).
    
    - _Exemplos:_ MySQL, PostgreSQL, Oracle, SQL Server.
        
2. **SGBDs Não Relacionais ([[NoSQL]]):** Projetados para escalabilidade horizontal e flexibilidade, não seguindo o modelo de tabela rígido.
    
    - _Exemplos:_ MongoDB (Documento), Cassandra (Coluna), Redis (Chave-Valor), Neo4j (Grafo).
        

---

O SGBD é o software que transforma um modelo conceitual em um sistema de dados funcional, robusto e seguro.

- **Funções do SGBD:**
    
    - **[[Definição dos Dados (DDL)]]:** Criação (e modificação) da estrutura e do _schema_ (esquema) do BD.
        
    - **Manipulação:** Inserção, atualização e exclusão de dados.
        
    - **Recuperação:** Execução de consultas complexas para obter dados.
        
    - **Segurança:** Controle de acesso (quem pode ver ou modificar o quê).
        
    - **Integridade:** Garantia de que os dados são corretos e consistentes.
        
    - **Concorrência:** Gerenciamento de múltiplos usuários acessando os mesmos dados simultaneamente sem causar erros.

|                                                                    |                                          |                                             |
| ------------------------------------------------------------------ | ---------------------------------------- | ------------------------------------------- |
| Termo                                                              | Conceito                                 | Analogia                                    |
| [[Banco de Dados]]Banco de Dados (BD)                              | A coleção de dados (as informações).     | Os livros e documentos em uma biblioteca.   |
| SGBD                                                               | O software para gerenciar os dados.      | O bibliotecário e o sistema de catalogação. |
| [[Sistema de Banco de Dados (SBD)]]Sistema de Banco de Dados (SBD) | O ambiente total (BD + SGBD + Usuários). | A biblioteca completa e seu funcionamento.  |