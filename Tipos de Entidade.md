# 🧱 Tipos de Entidade na Modelagem de Dados

As entidades são classificadas primariamente pela sua **identificação** e **existência**.

## I. Classificação por Identificação (O Padrão Clássico)

Esta é a distinção mais fundamental no Modelo Entidade-Relacionamento (MER) tradicional.

### 1. Entidade Forte (Independent Entity)

- **Definição:** Uma entidade que pode ser identificada unicamente pelos seus **próprios atributos identificadores** (sua Chave Primária).
    
- **Existência:** Independente. Não requer a existência de outra entidade para ser identificada.
    
- **Notação Gráfica (Chen):** Retângulo Simples.
    
- **Exemplo:** `CLIENTE` (identificado por `ID_Cliente`), `PRODUTO` (identificado por `ID_Produto`).
    
- **Mapeamento:** Torna-se uma tabela independente com sua própria Chave Primária.
    

### 2. Entidade Fraca (Weak Entity)

- **Definição:** Uma entidade cuja **identificação única depende** da Chave Primária de uma entidade Proprietária (Entidade Forte).
    
- **Existência:** Dependente da existência da entidade proprietária (se o proprietário for excluído, a fraca também o será).
    
- **Identificação:** Sua chave é uma **Chave Composta** pela Chave Primária da Proprietária (como FK) mais seu **Diferenciador Parcial**.
    
- **Notação Gráfica (Chen):** Retângulo com Linha Dupla, ligado por um Losango de Linha Dupla (Relacionamento Identificador).
    
- **Exemplo:** `DEPENDENTE` (só é unicamente identificado pela chave do `FUNCIONÁRIO` + `Nome_Dependente`).
    

---

## II. Classificação por Função (Modelagem Lógica e Avançada)

Estes tipos descrevem o papel da entidade no esquema, especialmente na resolução de problemas de modelagem.

### 3. Entidade Associativa (Associative Entity / Tabela de Ligação)

- **Definição:** Uma entidade criada no **Modelo Lógico** para **resolver um relacionamento Muitos para Muitos (M:N)** entre duas ou mais entidades.
    
- **Função:** Transforma um relacionamento M:N em dois relacionamentos 1:N.
    
- **Identificação:** Sua Chave Primária é, por padrão, uma **Chave Composta** pelas Chaves Estrangeiras das entidades originais.
    
- **Exemplo:** `ITEM_PEDIDO` (liga `PEDIDO` e `PRODUTO`), `MATRICULA` (liga `ALUNO` e `DISCIPLINA`).
    
- **Observação:** Se a Entidade Associativa adquire atributos próprios ou regras de negócio complexas, ela é frequentemente tratada como uma Entidade Forte na prática.
    

### 4. Entidade Subtipo / Supertipo (Generalização/Especialização)

Estas entidades são usadas para modelar a herança (`"É UM TIPO DE"`) e as variações de atributos dentro de um conjunto.

- **Super-entidade (Supertype):** Representa o conceito genérico, com atributos comuns a todos os subtipos.
    
    - _Exemplo:_ `PESSOA` (possui `Nome`, `Data_Nascimento`).
        
- **Sub-entidade (Subtype):** Representa um subconjunto especializado do supertipo, herdando seus atributos e possuindo atributos próprios.
    
    - _Exemplo:_ `PESSOA_FISICA` (adiciona `CPF`), `PESSOA_JURIDICA` (adiciona `CNPJ`).
        

### 5. Entidade de Domínio (Lookup Table / Tabela de Referência)

- **Definição:** Uma entidade pequena e simples cuja função principal é armazenar valores de referência ou listas de códigos para serem usados em outras tabelas (para manter a consistência e evitar repetição de strings).
    
- **Função:** Controlar o domínio de valores de um atributo em outra tabela.
    
- **Exemplo:** `STATUS_PEDIDO` (Valores: 'Novo', 'Em Processamento', 'Enviado', 'Entregue').
    
- **Mapeamento:** Outras tabelas terão uma Chave Estrangeira que aponta para a PK desta entidade (ex: `ID_Status`).
    

---

## III. Classificação por Natureza (Teórica)

### 6. Entidade Abstrata

- **Definição:** Uma entidade que existe apenas como um conceito e que **não pode ter instâncias diretas** na vida real. Serve apenas para herdar atributos para outras entidades.
    
- **Exemplo:** Se você tem `PESSOA` como supertipo, e todas as instâncias devem ser **ou** `PESSOA_FISICA` **ou** `PESSOA_JURIDICA`, então a entidade `PESSOA` pode ser considerada abstrata (não se pode criar uma instância de "Pessoa" que não seja nem PF nem PJ).
    

---

A Entidade é a **Tabela** (no SQL) ou a **Coleção** (no MongoDB), e a compreensão de seus tipos é o que guia o mapeamento de um modelo conceitual para uma estrutura de dados eficiente.