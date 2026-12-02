[[Edgar F. Codd]]

A Abordagem Relacional é o paradigma de modelagem de dados dominante atualmente, que fundamenta a maioria dos Sistemas Gerenciadores de Banco de Dados (SGBD) comerciais e de código aberto (como [[Oracle]], [[PostgreSQL]], [[MySQL]] e [[SQL Server]]).

Ela foi introduzida por Edgar F. Codd, um cientista da computação da IBM, em seu artigo de 1970, "A Relational Model of Data for Large Shared Data Banks" (Um Modelo Relacional de Dados para Grandes Bancos de Dados Compartilhados). A abordagem se distingue por sua base matemática sólida e sua ênfase na independência de dados.

1. Fundamentos Teóricos

O modelo relacional é construído sobre dois pilares da matemática:

1. [[Teoria dos Conjuntos]]: Os dados são tratados como conjuntos.
2. [[Lógica de Predicados]] (Álgebra Relacional e Cálculo Relacional): Oferecem uma base formal para a manipulação e recuperação dos dados.

3. Conceitos Estruturais Chave

Na abordagem relacional, os termos teóricos se traduzem em estruturas práticas:


| **Conceito Teórico** | **Termo Prático** (SQL) | **Descrição**                                             |
| -------------------- | ----------------------- | --------------------------------------------------------- |
| Relação              | Tabela                  | A estrutura bidimensional onde os dados são armazenados.  |
| Tupla                | Linha / Registro        | Uma única ocorrência de dados dentro da tabela.           |
| Atributo             | Coluna / Campo          | As propriedades ou características que descrevem a tupla. |
| Domínio              | Tipo de Dado            | O conjunto de valores permitidos para um atributo.        |
| Esquema Relacional   | Esquema do BD           | A definição de todas as tabelas e suas restrições.        |

3. Mecanismos de Integridade e Relacionamento

O poder da abordagem relacional reside em como ela gerencia as interconexões e a qualidade dos dados:

- Chave Primária (Primary Key - PK): Um atributo ou conjunto de atributos que identifica unicamente cada tupla (linha) na relação.
- Chave Estrangeira (Foreign Key - FK): Um atributo em uma tabela que referencia a Chave Primária de outra tabela, estabelecendo um relacionamento lógico entre elas.
- Normalização: Um processo sistemático (1FN, 2FN, 3FN, etc.) que otimiza a estrutura do banco de dados, eliminando a redundância e melhorando a integridade.
- Integridade Referencial: A garantia de que, para cada valor de FK em uma tabela, deve existir um valor de PK correspondente na tabela referenciada, mantendo a consistência dos links.

4. Acesso aos Dados e Independência

A maior vantagem do modelo relacional sobre os modelos anteriores (Hierárquico e de Rede) é a forma como os dados são acessados:

- [[Linguagem Declarativa]] ([[SQL]]): A linguagem padrão (Structured Query Language) é declarativa. O usuário especifica "o quê" ele quer, e não "como" o SGBD deve navegar (procedimentos) para obtê-lo.
- [[Álgebra Relacional]]: A base matemática do SQL permite que o SGBD otimize as consultas, escolhendo o melhor caminho de acesso sem a intervenção do usuário ou do programa.

- Independência de Dados: O modelo relacional separa:

	- Independência Lógica: A aplicação não é afetada quando a estrutura lógica (tabelas e colunas) é alterada de maneiras que não afetam a visão de dados da aplicação.
	- Independência Física: A aplicação não é afetada quando o SGBD altera a forma como os dados são armazenados fisicamente (índices, alocação de disco, etc.).

5. Propriedades de Transação ([[ACID]])

Os [[Sistema Gerenciador de Banco de Dados]]relacionais são projetados para garantir o cumprimento das propriedades ACID (Atomicidade, Consistência, Isolamento, Durabilidade), tornando-os a escolha ideal para sistemas onde a confiabilidade e a precisão das transações são vitais (como em sistemas financeiros e de gestão de inventário).