"atributo determinante" **não é uma classificação primária** como "simples" ou "multivalorado". Em vez disso, o **Determinante** é um conceito técnico fundamental que se refere ao papel do atributo dentro das **[[Regras de Dependência Funcional (DFs)]]** e da **[[Normalização de Dados]]**.

O termo "determinante" está intrinsecamente ligado à **propriedade de Chave**, mas é um conceito mais amplo.

Aqui está o detalhamento técnico de onde ele se encaixa:

---

## 🔑 Atributo Determinante: Um Conceito da Normalização

O termo "Determinante" pertence à [[Teoria das Dependências Funcionais]] (DF), que é a base da **Normalização de Dados** (2ª FN e 3ª FN).

### 1. Definição Formal

Um **Atributo Determinante** (ou conjunto de atributos) é aquele que **determina** unicamente o valor de outro atributo (ou conjunto de atributos) na mesma relação (tabela).

Se temos uma dependência funcional $A \rightarrow B$ (A determina B):

- $A$ é o **Determinante**.
    
- $B$ é o **Dependente**.
    

### 2. Onde Ele se Encaixa nos Tipos de Atributos

O atributo determinante pode ser qualquer tipo de atributo, mas geralmente nos preocupamos com dois casos principais:

#### A. A Chave Primária como Determinante

- **Regra:** A **Chave Primária (PK)** da tabela deve ser o **Determinante** de **todos** os outros atributos não-chave.
    
- **Significado:** Se $PK \rightarrow \text{Todos os Outros Atributos}$, a tabela já satisfaz a **1ª Forma Normal (1FN)**.
    

#### B. Determinantes Não-Chave (Violação da 3ª FN)

- O foco da **Terceira Forma Normal (3FN)** é eliminar a **Dependência Transitiva**, que é causada por um Determinante não-chave.
    
- **Definição (3FN):** Um atributo **não-chave** determina outro atributo **não-chave**.
    
    - Exemplo: Numa tabela de `Pedido`, temos: `ID_Pedido` $\rightarrow$ `ID_Cliente` e `ID_Cliente` $\rightarrow$ `Nome_Cliente`.
        
    - Neste caso, `ID_Cliente` é um **Determinante não-chave** que determina `Nome_Cliente`, mas ele próprio é determinado pela PK (`ID_Pedido`). Isso é uma Dependência Transitiva e viola a 3FN.
        

|**Tipo de Atributo**|**Papel como Determinante**|**Impacto na Normalização**|
|---|---|---|
|**Chave Primária (PK)**|Determinante ideal e obrigatório.|Define a base da tabela (1FN).|
|**Atributo Não-Chave**|Determinante indesejado.|Causa **Dependência Transitiva**, violando a 3FN.|
|**Parte da Chave Composta**|Determinante Parcial.|Causa **Dependência Parcial**, violando a 2FN.|

### 3. Resposta Direta ao Contexto de Perguntas

Se você encontrou a opção **"Relacionamento determinante"** ou **"Atributo determinante"** em uma lista de opções (como na sua primeira pergunta sobre o relacionamento), geralmente o termo está sendo usado de forma **simplificada** ou em um contexto específico:

- **Em um relacionamento identificador (Entidade Fraca):** O relacionamento é chamado de "determinante" porque a chave da Entidade Forte (o Determinante) é usada para determinar a chave da Entidade Fraca.
    

Em resumo, **Determinante** é o **lado esquerdo** de uma regra de Dependência Funcional e é a **função** que o atributo exerce na Normalização.