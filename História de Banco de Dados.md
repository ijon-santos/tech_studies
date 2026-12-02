## 💾 A Evolução Histórica dos Bancos de Dados

A evolução é marcada pela busca por maior **eficiência, flexibilidade, integridade e independência de dados**.

### I. Pré-História dos Dados: Anos 40 a 50

- **Armazenamento em Arquivos:** Dados armazenados diretamente em **sistemas de arquivos** do sistema operacional (fitas, cartões perfurados).
    
    - **Problemas:**
        
        - **Redundância e Inconsistência:** O mesmo dado podia ser repetido em vários arquivos.
            
        - **Dificuldade de Compartilhamento:** Dados acoplados à aplicação.
            
        - **Baixa Integridade:** Sem regras centrais para garantir a validade dos dados.
            
        - **Dependência de Dados:** Qualquer alteração na estrutura física do arquivo exigia mudança na aplicação.
            

---

### II. A Era dos Primeiros Modelos de SGBD: Anos 60

A necessidade de gerenciar grandes volumes de dados de forma mais eficiente levou ao surgimento dos Sistemas Gerenciadores de Banco de Dados (SGBD).

- **[[Modelo Hierárquico]] (Ex: IBM IMS - Information Management System):**
    
    - **Modelo:** Dados estruturados em uma **árvore**. Cada "filho" tem apenas um "pai".
        
    - **Vantagem:** Bom para dados com estrutura naturalmente hierárquica (ex: organogramas).
        
    - **Desvantagem:** Muita dificuldade em representar relacionamentos **muitos-para-muitos** e falta de flexibilidade.
- **1964: Charles Bachman e o [[Modelo em Rede (CODASYL)]]**
    
    - **Modelo:** Dados representados como uma coleção de registros com relacionamentos definidos por **links (ponteiros)**. É um **grafo**, com nós (registros) e arestas (links).
        
    - **Vantagem:** Maior desempenho para navegação entre dados relacionados.
        
    - **Desvantagem:**
        
        - **Complexidade:** A estrutura era rígida e o usuário/programador precisava conhecer o caminho físico para acessar os dados.
            
        - **Dificuldade de Alteração:** Mudar o esquema era muito difícil.

---

### III. A Revolução Relacional: Anos 70

O trabalho de **Edgar F. Codd** (IBM) mudou o paradigma.

- **1970: [[Modelo Relacional]] (Edgar F. Codd):**
    
    - **Ideia Central:** Desacoplar a **estrutura lógica** do banco de dados do seu **método de armazenamento físico**. Os dados são vistos como **tabelas (relações)**.
        
    - **Conceito-Chave:** Baseado na **Álgebra Relacional** e na **Teoria dos Conjuntos**.
        
    - **Vantagens:**
        
        - **Simplicidade Lógica:** Os dados são fáceis de entender (linhas e colunas).
            
        - **Independência de Dados:** O usuário só se preocupa com a estrutura lógica.
            
        - **Integridade:** Aplicação de **Restrições de Integridade** (Chaves Primárias/Estrangeiras).
            
    - **Linguagem:** Surgimento da **SEQUEL (Structured English Query Language)**, que evoluiu para **SQL**.
        
    - **Protótipos:** **System R (IBM)** e **Ingres (UCB)**, que deram origem aos SGBDRs comerciais.
        
- **Meados/Fim dos Anos 70:** Definição do termo **Sistema de Gerenciamento de Banco de Dados Relacional (SGBDR)**.
    

---

### IV. A Ascensão Comercial e Novos Modelos: Anos 80 e 90

- **Anos 80: O Domínio do SGBDR:**
    
    - Lançamento e consolidação de produtos comerciais: **Oracle (Oracle 2)**, **IBM DB2**, **SQL Server** e **MySQL**.
        
    - **Padronização:** SQL é padronizada pela ANSI e ISO.
        
- **Anos 90: Orientação a Objetos e a Web:**
    
    - **SGBDs Orientados a Objetos (OODBMS):** Tentativa de integrar a complexidade da programação Orientada a Objetos com o armazenamento de dados. Útil para dados complexos (CAD, multimídia). Não substituiu o relacional, mas influenciou a evolução do SQL (ex: SQL:1999 com recursos OO).
        
    - **Explosão da Internet/WWW:** Criação de sistemas com necessidade de acesso remoto a dados legados. A tecnologia **Web/BD** cresce exponencialmente.
        

---

### V. A Era do Big Data e NoSQL: Anos 2000 em Diante

A demanda por **escalabilidade massiva, alta disponibilidade** e o gerenciamento de **dados não estruturados/semiestruturados** (redes sociais, sensores, logs) quebrou as limitações do modelo relacional tradicional.

- **Surgimento do Big Data:** Volume, Velocidade e Variedade de dados excedem as capacidades dos SGBDRs convencionais.
    
- **Bancos de Dados NoSQL (Not Only SQL):** Uma família diversificada de SGBDs construídos para atender aos requisitos de Big Data. Priorizam a **Escalabilidade Horizontal** (distribuição em _clusters_) e a **Disponibilidade** em detrimento da Consistência Forte (_Eventual Consistency_ - Teorema CAP).
    

|**Tipo de NoSQL**|**Uso Comum**|**Exemplo**|
|---|---|---|
|**Chave-Valor**|Caching, Sessões|Redis, DynamoDB|
|**Documento**|Catálogos, Perfis de Usuário|MongoDB, Couchbase|
|**Colunar (Wide-Column)**|Séries temporais, Big Data Analytics|Cassandra, HBase|
|**Grafo**|Redes sociais, Mecanismos de Recomendação|Neo4j, Amazon Neptune|

- **SGBDs NewSQL:** Tentam combinar a escalabilidade do NoSQL com a conformidade ACID e a estrutura do SQL (ex: CockroachDB, VoltDB).
    

---

### VI. O Contexto Atual (Seu Foco Profissional)

O cenário atual para um Engenheiro de Dados/Big Data é de **poliglotismo de dados**:

- **Lakehouses e Data Mesh:** Arquiteturas modernas que utilizam o melhor de cada tipo de banco de dados (relacional, NoSQL, _data lake_) para processamento e análise.
    
- **Armazenamento em Nuvem:** A adoção maciça de serviços como AWS, Google Cloud e Azure, que oferecem SGBDs gerenciados e escaláveis (**Snowflake, BigQuery, Redshift, etc.**).
    
- **Ferramentas de _Streaming_:** Necessidade de processar dados em **tempo real** (ex: Kafka), levando a novos tipos de armazenamento otimizados para fluxo.