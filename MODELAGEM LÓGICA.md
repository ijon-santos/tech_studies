é uma das  [[Formas de Modelagem de Dados]]

A **Modelagem Lógica** é a ponte crítica que transforma a abstração do negócio ([[MER]]) em um _[[blueprint]]_ técnico implementável. Para um Engenheiro de Dados, esse é o seu mapa de navegação.

# Modelagem Lógica de Dados

A **Modelagem Lógica de Dados** é a segunda fase do projeto de banco de dados. Ela pega o **Modelo Conceitual ([[MER]])** e o traduz em um formato que é estruturado, lógico e passível de ser implementado em um SGBD, mas ==ainda **independente do SGBD físico**== (PostgreSQL vs. Oracle vs. MySQL).

## I. Origem, Evolução e Conceitos Fundamentais

### 1. Origem e Inventor

- **Modelo Relacional (SQL):** A base da modelagem lógica é o **Modelo Relacional**, inventado por **Edgar F. Codd** em 1970.
    
- **Motivação:** Codd queria uma estrutura de dados baseada na Teoria dos Conjuntos e na [[Álgebra Relacional]], que fosse logicamente simples e rigorosa.
    

### 2. Conceitos Fundamentais (Os Três Pilares Lógicos)

A Modelagem Lógica (Relacional) introduz os termos que se tornam a linguagem do SGBD:

|**Conceito (MER)**|**Conceito (Lógico)**|**Definição Lógica**|**Base Matemática**|
|---|---|---|---|
|Entidade|**Tabela (ou Relação)**|Estrutura bidimensional de linhas e colunas.|Teoria dos Conjuntos|
|Atributo|**Coluna**|Propriedade da tabela, com um **Tipo de Dado Lógico** (ex: `INTEGER`, `VARCHAR`).|Teoria dos Conjuntos|
|Instância|**Tupla (ou Linha)**|Um elemento específico da relação.|Teoria dos Conjuntos|

### 3. A Linguagem Lógica

O principal artefato da fase lógica é o **Esquema Relacional**, que é a descrição formal da estrutura, usando notações como:

$$\text{Nome\_Tabela} (\underline{\text{Chave\_Primária}}, \text{Atributo}_1, \text{Atributo}_2, \text{FK}_1)$$

---

## II. Hard Topics: Integridade e Normalização

A Modelagem Lógica é onde as restrições de integridade se tornam comandos [[DDL]] e a teoria da Normalização é aplicada.

### A. Restrições de Integridade (A Implementação do [[DCL]])

O Modelo Lógico define as regras que o SGBD deve impor:

1. **Integridade da Entidade:** Garantida pela **Chave Primária (PK)**, que deve ser **Única** e **Não Nula** (`NOT NULL`).
    
2. **Integridade Referencial:** Garantida pela **Chave Estrangeira (FK)**, que estabelece que todo valor em uma FK deve corresponder a um valor existente na PK da tabela referenciada.
    
    - **Ações Referenciais (Hard Topic):** O Modelo Lógico especifica as regras de propagação de eventos: `ON DELETE CASCADE`, `ON UPDATE RESTRICT`, `ON DELETE SET NULL`, etc.
        

### B. O Processo de Normalização (Hard Topic Central)

A fase lógica deve, idealmente, alcançar a **BCNF** ou, pelo menos, a **3FN**, eliminando as anomalias detectadas pelas Dependências Funcionais (DFs).

|**Forma Normal**|**Problema Resolvido**|**Regra Aplicada**|
|---|---|---|
|**1FN**|Grupos de repetição/Multivaloração.|Atributos desmembrados e tabelas associativas criadas.|
|**2FN**|Dependência Parcial (em Chave Composta).|Dependência movida para uma nova tabela.|
|**3FN**|Dependência Transitiva.|Determinantes não-chave isolados em novas tabelas de referência.|
|**BCNF**|Determinantes sobrepostos (casos raros).|Garante que **todo determinante** seja uma chave candidata.|

---

## III. Modelos e Técnicas de Mapeamento

### A. Mapeamento MER $\rightarrow$ Lógico (A Técnica Principal)

A modelagem lógica é a aplicação sistemática de regras de mapeamento do MER:

|**Objeto MER**|**Objeto Lógico (Tabela)**|**Regra de Mapeamento**|
|---|---|---|
|**Entidade Forte**|**Tabela**|Chave da Entidade $\rightarrow$ **PK** da Tabela.|
|**Relacionamento 1:N**|Coluna FK|PK do lado **1** $\rightarrow$ **FK** no lado **N**.|
|**Relacionamento M:N**|**Tabela Associativa**|Cria-se uma nova tabela cuja PK é a **Chave Composta** das FKs.|
|**Entidade Fraca**|**Tabela**|PK da Tabela = **PK do Forte (FK)** + Diferenciador Parcial.|
|**Atributo Multivalorado**|**Tabela Auxiliar**|Remove-se o atributo e cria-se uma nova tabela com a PK original (FK) + o valor do atributo.|

### B. Tipos de Modelagem Lógica (Modelos)

Embora o Relacional seja dominante, a modelagem lógica pode seguir outros modelos baseados em sua tecnologia de destino:

|**Modelo Lógico**|**Tipo de SGBD**|**Característica de Design**|
|---|---|---|
|**Relacional**|SGBDs SQL|Normalizado, focado na **Integridade** (Chaves Primárias/Estrangeiras).|
|**Dimensional**|Data Warehouses (OLAP)|Desnormalizado, usa tabelas Fato (métricas) e tabelas Dimensão (contexto). Focado na **Consulta e Performance**.|
|**Documento**|MongoDB, Couchbase|**Agrupamento de Entidades**. Relacionamentos 1:N são frequentemente aninhados (_embedded_) em um único documento, sacrificando 3FN por performance de leitura.|
|**Grafo**|Neo4j|**Nós e Arestas**. O design foca na semântica da conexão (`(:Cliente)-[:REALIZOU]->(:Pedido)`).|

---

## IV. Exceções, Mercados e Perspectivas Futuras

### A. Exceções e Desnormalização (O Trade-off)

A maior "exceção" à modelagem lógica ideal é a **Desnormalização**.

- **Regra:** A modelagem lógica deve ser normalizada (3FN/BCNF).
    
- **Prática:** Em sistemas OLAP (Data Warehouses) ou sistemas OLTP de alta concorrência, o modelo lógico é **intencionalmente desnormalizado** (ex: mantendo atributos derivados ou transitivos) para:
    
    1. Reduzir o número de `JOINs` caros (otimização de leitura).
        
    2. Melhorar o desempenho de _pipelines_ ETL.
        

### B. Ferramentas e Softwares

|**Categoria**|**Ferramenta**|**Uso no Nível Lógico**|
|---|---|---|
|**Multi-SGBD**|**erwin Data Modeler, SAP PowerDesigner**|Padrões corporativos para engenharia reversa e direta, modelagem multi-nível e governança.|
|**Específicas**|**MySQL Workbench, Oracle SQL Developer DM**|Excelentes para a modelagem lógica/física e geração direta de scripts DDL.|
|**Gerais**|**Lucidchart, Draw.io**|Usadas para documentar o modelo lógico, mas o rigor dos tipos de dados é menor.|

### C. Perspectivas Futuras (O Papel do Engenheiro)

1. **NoSQL Design Patterns:** O Engenheiro de Dados precisa dominar o **design orientado a padrões de acesso**. O modelo lógico não é mais universal, mas ditado por **quais consultas** a aplicação fará (ex: otimizando um documento MongoDB para uma query específica).
    
2. **Modelagem Híbrida (Multi-Modelos):** A fase lógica futura envolverá desenhar um modelo que se dividirá em diferentes _stores_ (ex: dados transacionais no PostgreSQL, dados de perfil no MongoDB e relacionamentos no Neo4j), exigindo um domínio de múltiplos modelos lógicos simultaneamente.