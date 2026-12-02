[[Regras de Dependência Funcional (DFs)]]

A **Teoria das Dependências Funcionais (DFs)** é a espinha dorsal matemática que sustenta todo o processo de [[Normalização de Dados]]

Aqui está uma aula profunda e detalhada sobre a teoria, focada em como ela é usada para diagnosticar e resolver problemas de redundância e inconsistência.

---

# 📐 Teoria das Dependências Funcionais: A Lógica por Trás da Normalização

A Teoria das Dependências Funcionais foi introduzida por [[Edgar F. Codd]] (o criador do [[Modelo Relacional]]) e formalizada por [[William Kent]] e [[Ronald Fagin]]. Ela é o **ponto de partida** para a validação da qualidade de um esquema relacional.

## I. Definição e Notação

Uma **Dependência Funcional (DF)** é uma restrição de integridade que define uma relação de causa e efeito entre os atributos de uma tabela (relação).

- **Notação:** $A \longrightarrow B$
    
- **Significado:** Se, em qualquer momento, dois registros (tuplas) em uma tabela tiverem o mesmo valor para o conjunto de atributos $A$, eles _devem_ ter o mesmo valor para o conjunto de atributos $B$.
    

|**Componente**|**Papel**|
|---|---|
|**A** (Lado Esquerdo)|**Determinante** (O que determina)|
|**B** (Lado Direito)|**Dependente** (O que é determinado)|

### Tipos de DFs para a Normalização:

1. **Dependência Funcional Total:** O dependente $B$ é determinado por todo o conjunto $A$, e não apenas por uma parte dele. (Requisito da 2ª FN)
    
2. **Dependência Funcional Parcial:** O dependente $B$ é determinado por apenas um **subconjunto próprio** do determinante $A$. (Viola a 2ª FN)
    
3. **Dependência Funcional Transitiva:** O dependente $C$ é determinado pelo determinante $A$ indiretamente, através de um atributo intermediário $B$. (Viola a 3ª FN)
    

---

## II. O Uso das DFs nas Formas Normais (FNs)

As FNs utilizam a teoria das DFs para identificar e isolar anomalias.

### A. Diagnóstico da 2ª Forma Normal (2FN)

A 2FN se aplica **apenas** a tabelas com **Chave Primária Composta** ($PK = \{X, Y\}$).

- Violação (Dependência Parcial): Ocorre quando um atributo não-chave depende de apenas parte da Chave Primária.
    
    $$\{X, Y\} \longrightarrow Z \quad \text{e} \quad X \longrightarrow Z$$
    
- **Problema:** O atributo $Z$ (ex: Nome do Produto) é repetido toda vez que a chave $X$ (ex: ID do Produto) é repetida, independentemente da chave $Y$ (ex: ID do Pedido).
    

**Solução:** Decompor a relação, movendo a DF parcial ($X \longrightarrow Z$) para uma nova tabela.

### B. Diagnóstico da 3ª Forma Normal (3FN)

A 3FN elimina a dependência que é a principal fonte de redundância lógica: a **Dependência Transitiva**.

- Violação (Dependência Transitiva): Ocorre quando um atributo não-chave ($C$) é determinado por outro atributo não-chave ($B$), que por sua vez é determinado pela Chave Primária ($A$).
    
    $$\text{Tabela R: } A \longrightarrow B \quad \text{e} \quad B \longrightarrow C$$
    
    $$\text{Portanto (Regra de Transitividade): } A \longrightarrow C$$
    
    (O $C$ é transitivamente dependente de $A$)
    
- **Problema:** Os dados determinados por $B$ ($B \longrightarrow C$) são repetidos para cada valor diferente de $A$. (Ex: O nome do Gerente é repetido para cada Empregado do mesmo Departamento).
    

**Solução:** Decompor a relação, movendo a DF não-chave ($B \longrightarrow C$) para uma nova tabela, onde $B$ se torna a nova Chave Primária.

---

## III. Axiomas de Armstrong (Regras de Inferência)

Para validar e derivar todas as DFs implícitas em um esquema, usamos os Axiomas de Armstrong (A, B e C são subconjuntos de atributos):

| **Regra**             | **Formalização**                                                                                   | **Propósito**                                                 |
| --------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| **1. Reflexividade**  | $\text{Se } B \subseteq A, \text{então } A \longrightarrow B$                                      | Qualquer conjunto de atributos determina seus subconjuntos.   |
| **2. Aumento**        | $\text{Se } A \longrightarrow B, \text{então } AC \longrightarrow BC$                              | Adicionar atributos ao determinante não quebra a dependência. |
| **3. Transitividade** | $\text{Se } A \longrightarrow B \text{ e } B \longrightarrow C, \text{então } A \longrightarrow C$ | Permite deduzir DFs indiretas (a base da 3FN).                |

### Regras Derivadas Úteis:

- **Decomposição:** Se $A \longrightarrow BC$, então $A \longrightarrow B$ e $A \longrightarrow C$.
    
- **União:** Se $A \longrightarrow B$ e $A \longrightarrow C$, então $A \longrightarrow BC$.
    

---

## IV. Exemplo Prático: Resolução de 3FN

Considere a tabela `PROJETO` que viola a 3FN:

$$\text{PROJETO} (\underline{\text{ID\_Projeto}}, \text{Nome\_Projeto}, \text{ID\_Gerente}, \text{Nome\_Gerente})$$

**Dependências Funcionais (DFs):**

1. $\text{ID\_Projeto} \longrightarrow \text{Nome\_Projeto}$ (OK: PK $\rightarrow$ Não-Chave)
    
2. $\text{ID\_Projeto} \longrightarrow \text{ID\_Gerente}$ (OK: PK $\rightarrow$ Não-Chave)
    
3. $\text{ID\_Gerente} \longrightarrow \text{Nome\_Gerente}$ (**Problema: DF Não-Chave**)
    

**Ocorrência da Dependência Transitiva:**

- $\text{ID\_Projeto} \longrightarrow \text{ID\_Gerente}$
    
- $\text{ID\_Gerente} \longrightarrow \text{Nome\_Gerente}$
    
- Pela Regra de Transitividade: $\text{ID\_Projeto} \longrightarrow \text{Nome\_Gerente}$
    

A tabela viola a 3FN porque `Nome_Gerente` é transitivamente dependente da PK através do `ID_Gerente`.

**Resolução (Decomposição em 3FN):**

1. Tabela 1 (Projeto): Deixa na tabela original apenas a DF que não envolve o determinante não-chave.
    
    $$\text{PROJETO\_3FN} (\underline{\text{ID\_Projeto}}, \text{Nome\_Projeto}, \text{ID\_Gerente (FK)})$$
    
2. Tabela 2 (Gerente): Cria uma nova tabela para a DF problemática ($\text{ID\_Gerente} \longrightarrow \text{Nome\_Gerente}$).
    
    $$\text{GERENTE} (\underline{\text{ID\_Gerente}}, \text{Nome\_Gerente})$$
    

A Teoria das DFs é o mecanismo que transforma uma tabela redundante em um esquema limpo e eficiente.