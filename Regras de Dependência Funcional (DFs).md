As **Regras de Dependência Funcional (DFs)** são o pilar matemático da **[[Normalização de Dados]]** e a base teórica para o design correto e sem redundâncias em bancos de dados relacionais.

Aqui está uma aula profunda e detalhada sobre as Regras de Dependência Funcional, como um especialista as utiliza para alcançar a normalização:

---

# 📜 Regras de Dependência Funcional (DFs)

## I. O que são Dependências Funcionais?

Uma **Dependência Funcional (DF)** é uma restrição que descreve a relação entre os atributos de uma relação (tabela). Ela estabelece que o valor de um conjunto de atributos determina unicamente o valor de outro conjunto de atributos.

### 1. Notação Formal

A notação é representada por uma flecha:

$$\text{A} \longrightarrow \text{B}$$

- **A é o Determinante:** O conjunto de atributos no lado esquerdo.
    
- **B é o Dependente:** O conjunto de atributos no lado direito.
    

**Significado:** Se dois registros (linhas) em uma tabela tiverem o mesmo valor para **A**, eles obrigatoriamente terão o mesmo valor para **B**.

### 2. Exemplos de DFs

- **Chave Primária:**
    
    $$\text{ID\_Cliente} \longrightarrow \text{Nome\_Cliente}$$
    
    - _Leitura:_ O valor de `ID_Cliente` determina unicamente o valor de `Nome_Cliente`.
        
- **Regra de Negócio:**
    
    $$\text{CEP} \longrightarrow \text{Cidade}$$
    
    - _Leitura:_ O valor de `CEP` determina unicamente o valor da `Cidade` correspondente.
        

## II. Axiomas de Armstrong (As Regras de Inferência)

Para provar a correção de um esquema de banco de dados, utilizamos um conjunto de regras de inferência conhecidas como **Axiomas de Armstrong**. Estes axiomas permitem deduzir DFs implícitas a partir de um conjunto de DFs conhecidas.

Seja $R$ uma relação e $A, B, C$ subconjuntos de seus atributos.

### 1. Regra de Reflexividade (Reflexivity)

- **Regra:** Se $B$ é um subconjunto de $A$, então $A$ determina $B$.
    
- **Formal:** $\text{Se } B \subseteq A, \text{então } A \longrightarrow B$.
    
- **Significado:** Um conjunto de atributos sempre determina seus próprios subconjuntos. (Ex: Se eu sei o `Nome` e a `Idade`, eu sei a `Idade`).
    

### 2. Regra de Aumento (Augmentation)

- **Regra:** Adicionar atributos ao lado determinante não invalida a dependência.
    
- **Formal:** $\text{Se } A \longrightarrow B, \text{então } AC \longrightarrow B$.
    
- **Significado:** Se o `ID_Cliente` determina o `Nome_Cliente`, então (`ID_Cliente`, `Telefone`) também determina o `Nome_Cliente`.
    

### 3. Regra de Transitividade (Transitivity)

- **Regra:** Se uma dependência leva a uma segunda dependência, a primeira dependência transitivamente leva ao dependente final.
    
- **Formal:** $\text{Se } A \longrightarrow B \text{ e } B \longrightarrow C, \text{então } A \longrightarrow C$.
    
- **Significado:** Se (`ID_Produto` $\rightarrow$ `ID_Fornecedor`) e (`ID_Fornecedor` $\rightarrow$ `Nome_Fornecedor`), então (`ID_Produto` $\rightarrow$ `Nome_Fornecedor`).
    

---

## III. Regras Secundárias (Derivadas)

Estes são axiomas que podem ser deduzidos dos três axiomas primários, mas são muito úteis na prática:

### 4. Regra de Decomposição/Projetiva (Decomposition/Projection)

- **Regra:** Se um conjunto de atributos determina um conjunto maior, ele também determina qualquer subconjunto desse conjunto maior.
    
- **Formal:** $\text{Se } A \longrightarrow BC, \text{então } A \longrightarrow B \text{ e } A \longrightarrow C$.
    
- **Significado:** Se `ID_Cliente` determina (`Nome`, `CPF`), então `ID_Cliente` determina `Nome` e `ID_Cliente` determina `CPF`.
    

### 5. Regra de União/Aditiva (Union/Additive)

- **Regra:** Se um conjunto de atributos determina dois conjuntos separados, ele também determina a união desses dois conjuntos.
    
- **Formal:** $\text{Se } A \longrightarrow B \text{ e } A \longrightarrow C, \text{então } A \longrightarrow BC$.
    
- **Significado:** Se `ID_Cliente` determina `Nome` e `ID_Cliente` determina `CPF`, então `ID_Cliente` determina (`Nome`, `CPF`).
    

### 6. Regra de Pseudotransitividade

- **Regra:** Combinação de aumento e transitividade.
    
- **Formal:** $\text{Se } A \longrightarrow B \text{ e } CB \longrightarrow D, \text{então } CA \longrightarrow D$.
    

## IV. Impacto na Normalização

As DFs e as Regras de Armstrong são as ferramentas que definem e resolvem as violações de Normalização:

|**Forma Normal**|**Anomalia a ser Evitada**|**DF Envolvida**|
|---|---|---|
|**2ª FN**|Dependência Parcial|$A \longrightarrow B$, onde $A$ é apenas **parte** da Chave Primária Composta.|
|**3ª FN**|Dependência Transitiva|$A \longrightarrow B$ e $B \longrightarrow C$, onde nem $B$ nem $C$ são a Chave Primária.|

Dominar essas regras permite identificar um esquema imperfeito (redundante) e decompor a tabela de forma matematicamente correta.