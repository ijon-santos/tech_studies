As chaves são atributos (ou um conjunto deles) que garantem a **identidade** de uma tupla (linha) e o **relacionamento** entre tabelas, sendo fundamentais para a integridade referencial.

## I. Chaves com Foco na Identidade e Origem

### 1. Chave Natural (Natural Key)

- **Definição:** É um atributo ou conjunto de atributos que **já existe no mundo real** e possui a propriedade de ser único por sua natureza (unicidade semântica).
    
- **Exemplos Clássicos:**
    
    - **CPF/CNPJ** para uma pessoa ou empresa no Brasil.
        
    - **ISBN** para um livro.
        
    - **Número de Placa** para um veículo.
        
- **Vantagens:** Significativas para o usuário final e a lógica de negócio (o dado faz sentido).
    
- **Desvantagens (Implementação):**
    
    - **Mutabilidade:** Podem mudar (ex: um sobrenome, ou um país que altera o formato do passaporte).
        
    - **Tamanho:** Podem ser longas (ex: um código de 20 caracteres) e ineficientes para indexação e junções (`JOINs`).
        
    - **Domínio:** Podem ser nulas ou não universais (ex: um cliente estrangeiro sem CPF).
        
- **Classificação:** Foco no **Modelo Conceitual** e **Lógico**.
    

### 2. Chave Artificial (Artificial Key)

- **Definição:** É um atributo **criado intencionalmente** pelo designer do banco de dados para atuar como chave, sem ter qualquer significado inerente ao mundo real.
    
- **Sinônimos (Contextuais):** Chave Técnica, Chave Sintética.
    
- **Exemplos:**
    
    - `ID_Cliente` (Inteiro Sequencial, _Auto-increment_).
        
    - `UUID` (Identificador Universalmente Único).
        
- **Vantagens:**
    
    - **Estabilidade:** Nunca muda (imutável).
        
    - **Tamanho:** Geralmente compacto (`INT` ou `BIGINT`).
        
    - **Universalidade:** Nunca é nula.
        
- **Classificação:** Foco no **Modelo Lógico** e, principalmente, no **Físico** (é a chave ideal para o SGBD).
    

### 3. Chave Substituta (Surrogate Key)

- **Definição:** É um sinônimo de **Chave Artificial** quando esta é especificamente escolhida para ser a **Chave Primária** de uma tabela.
    
- **Aprofundamento:** A Chave Substituta é a **melhor prática moderna** para a Chave Primária, pois seu único objetivo é a **eficiência do banco de dados**, desvinculando-se de qualquer regra de negócio.
    
- **Exemplos:** O atributo `ID` auto-incrementado em toda tabela é uma chave substituta que funciona como a Chave Primária.
    
- **Classificação:** Foco no **Modelo Lógico** e **Físico**.
    

---

## II. Chaves com Foco na Estrutura e Funções

### 4. Chave Candidata (Candidate Key - CK)

- **Definição:** É qualquer atributo ou conjunto de atributos que **poderia ser a Chave Primária** de uma tabela. Para ser candidata, deve satisfazer duas propriedades essenciais:
    
    1. **Unicidade:** Nunca haverá dois registros com o mesmo valor.
        
    2. **Irredutibilidade (Minimalidade):** Nenhum atributo pode ser removido do conjunto sem perder a unicidade.
        
- **Aprofundamento:** Toda tabela deve ter pelo menos uma Chave Candidata. Se uma tabela tiver uma chave natural e uma chave artificial, ambas são Chaves Candidatas.
    
- **Classificação:** Essencial no **Modelo Lógico**.
    

### 5. Chave Primária (Primary Key - PK)

- **Definição:** É a **Chave Candidata escolhida** pelo designer para ser o **identificador único principal** da tabela. É a "chave-mestra" da entidade.
    
- **Regras Obrigatórias:**
    
    1. Deve ser **única** (propriedade herdada da CK).
        
    2. Não pode ter valores **nulos** (`NOT NULL`).
        
- **Importância:** É o principal mecanismo de indexação para acesso rápido e o alvo de todas as Chaves Estrangeiras.
    
- **Classificação:** Essencial no **Modelo Lógico** e **Físico**.
    

### 6. Chave Estrangeira (Foreign Key - FK)

- **Definição:** É um atributo em uma tabela que **referencia a Chave Primária (PK) ou uma Chave Candidata (CK) de outra tabela** (ou da mesma tabela, no caso de auto-relacionamento).
    
- **Função:** Implementa os **Relacionamentos (Associações)** do MER, garantindo a **Integridade Referencial** entre as tabelas.
    
- **Regras:**
    
    - O valor da FK **deve** existir na PK da tabela referenciada, ou ser nulo (se permitido).
        
    - Define o que acontece quando o registro pai é alterado ou excluído (`ON DELETE CASCADE`, `ON UPDATE RESTRICT`, etc.).
        
- **Classificação:** Essencial no **Modelo Lógico** e **Físico**.
    

### 7. Chave Secundária (Secondary Key)

- **Definição:** É um termo **genérico e impreciso** usado por alguns profissionais e ferramentas para se referir a **qualquer índice** ou conjunto de atributos que não seja a Chave Primária, mas que é usado para buscas ou consultas.
    
- **Terminologia Mais Correta:** Na maioria dos casos, o que se chama de Chave Secundária é um **Índice Secundário (Secondary Index)**.
    
- **Função:** Otimização de consultas (`SELECT`): permite que o SGBD localize dados rapidamente sem varrer a tabela inteira.
    
- **Classificação:** Foco primário no **Físico** (Otimização).
    

---

## III. Outros Tipos de Chaves

Existem outros termos importantes, especialmente no nível de implementação:

### 8. Chave Composta (Composite Key)

- **Definição:** É uma chave (Primária, Estrangeira ou Candidata) que consiste em **dois ou mais atributos**.
    
- **Exemplo:** Na tabela `ITEM_PEDIDO`, a chave primária é composta por (`ID_Pedido`, `ID_Produto`).
    
- **Classificação:** Usada no **Lógico** para modelar relacionamentos M:N.
    

### 9. Superchave (Superkey)

- **Definição:** É um atributo ou conjunto de atributos que **garante a unicidade**, mas **não a irredutibilidade**. Ou seja, um Superchave pode ter atributos que não são necessários para garantir a unicidade.
    
- **Relação com CK e PK:**
    
    - Toda Chave Candidata é uma Superchave (mas o contrário não é verdadeiro).
        
    - Uma Superchave com o menor número possível de atributos é uma Chave Candidata.
        
- **Exemplo:** Se a PK é `ID_Cliente`, o conjunto (`ID_Cliente`, `Nome`) é uma Superchave, pois a unicidade já é garantida apenas por `ID_Cliente`.
    
- **Classificação:** Foco **Teórico**.
    

### 10. Chave Alternativa (Alternate Key)

- **Definição:** É toda **Chave Candidata (CK)** que **não foi escolhida** como Chave Primária (PK).
    
- **Exemplo:** Se a tabela `CLIENTE` tem `ID_Cliente` (Chave Substituta) como PK, e `CPF` (Chave Natural) é único, o `CPF` é uma Chave Alternativa.
    
- **Classificação:** Foco no **Modelo Lógico**.
    

---

## Classificação Resumida e Hierárquica

|Tipo de Chave|Nível de Foco|Função Principal|Relacionamento|
|---|---|---|---|
|**Superchave**|Teórico|Garante Unicidade.|Contém Chave Candidata.|
|**Chave Candidata (CK)**|Lógico|Unicidade e Minimalidade.|Todas as PKs e AKs são CKs.|
|**Chave Primária (PK)**|Lógico/Físico|Identificador Principal (NOT NULL).|Escolhida entre as CKs.|
|**Chave Alternativa**|Lógico|Identificador Secundário Único.|CK que não foi escolhida como PK.|
|**Chave Estrangeira (FK)**|Lógico/Físico|Integridade Referencial (Relacionamentos).|Referencia a PK ou CK de outra tabela.|
|**Chave Substituta**|Físico|Identificação eficiente e imutável.|Chave Artificial escolhida como PK.|
|**Chave Natural**|Conceitual/Lógico|Identificação baseada no mundo real.|Muitas vezes, uma Chave Alternativa.|