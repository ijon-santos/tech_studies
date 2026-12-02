# 2️⃣ Segunda Forma Normal (2FN): Dependência Total

A **Segunda Forma Normal (2FN)** foca em tabelas que possuem **Chave Primária Composta**, ou seja, uma chave primária feita pela união de dois ou mais atributos.

Se a Chave Primária é simples (apenas um atributo), a tabela **automaticamente satisfaz a 2FN** (desde que já esteja na 1FN).

## I. A Regra Fundamental

Uma tabela está na 2FN se, e somente se, estiver na **1FN** e **todos os seus atributos não-chave forem funcionalmente dependentes da Chave Primária COMPLETA**, e não apenas de parte dela.

### O Problema: Dependência Funcional Parcial

A 2FN é violada quando existe uma **Dependência Funcional Parcial**.

- **Definição:** Acontece quando um atributo não-chave ($Z$) é determinado por apenas um **subconjunto próprio** da Chave Primária Composta ($\{X, Y\}$).
    

$$\text{Violação: } \{X, Y\} \longrightarrow Z \quad \text{e, de forma parcial,} \quad X \longrightarrow Z$$

- **Consequência:** A redundância ocorre porque o atributo $Z$ (que depende apenas de $X$) é repetido toda vez que $X$ aparece na tabela, independentemente do valor de $Y$.
    

---

## II. Exemplo Prático de Violação e Resolução

Considere a tabela `ITEM_PEDIDO` (Entidade Associativa) com a seguinte estrutura:

$$\text{ITEM\_PEDIDO} (\underline{\text{ID\_Pedido}}, \underline{\text{ID\_Produto}}, \text{Quantidade}, \text{Nome\_Produto})$$

- **Chave Primária Composta (PK):** $\{\text{ID\_Pedido}, \text{ID\_Produto}\}$
    
- **Atributos Não-Chave:** `Quantidade`, `Nome_Produto`
    

### Diagnóstico das Dependências Funcionais (DFs):

1. $\{\text{ID\_Pedido}, \text{ID\_Produto}\} \longrightarrow \text{Quantidade}$ (OK: `Quantidade` depende de qual produto está em qual pedido.)
    
2. $\{\text{ID\_Pedido}, \text{ID\_Produto}\} \longrightarrow \text{Nome\_Produto}$ (Parcialmente OK, mas...)
    

### A Violação (Dependência Parcial):

$$\text{ID\_Produto} \longrightarrow \text{Nome\_Produto}$$

O atributo `Nome_Produto` depende **apenas** do `ID_Produto` (parte da chave), e **não** do `ID_Pedido`.

- **Redundância:** O `Nome_Produto` é repetido em todos os registros que contêm o mesmo `ID_Produto`, mesmo que sejam pedidos diferentes.
    
    - Ex: Se o `ID_Produto = 5` for "Smartphone X", essa string será repetida em 1000 linhas se o produto for vendido em 1000 pedidos diferentes.
        

### Resolução (Decomposição em 2FN)

A solução da 2FN é **decompor** a tabela, movendo a dependência parcial para uma nova tabela.

1. Nova Tabela 1 (PRODUTO): Isola a DF parcial ($ID\_Produto \longrightarrow Nome\_Produto$).
    
    $$\text{PRODUTO} (\underline{\text{ID\_Produto}}, \text{Nome\_Produto})$$
    
2. Nova Tabela 2 (ITEM_PEDIDO_2FN): Mantém a DF total na tabela original, mas remove o atributo redundante.
    
    $$\text{ITEM\_PEDIDO\_2FN} (\underline{\text{ID\_Pedido}}, \underline{\text{ID\_Produto}}, \text{Quantidade})$$
    

---

## III. Consequências da 2FN

|**Aspecto**|**Antes da 2FN**|**Depois da 2FN**|
|---|---|---|
|**Integridade**|Alto risco de **Anomalia de Atualização** (se o nome do produto mudar, deve-se atualizar em todas as linhas).|O dado `Nome_Produto` é armazenado **apenas uma vez** e a atualização é atômica.|
|**Anomalia de Inserção**|Impossível inserir um novo `Produto` na tabela sem que ele esteja associado a um `Pedido`.|`Produto` pode ser inserido na sua própria tabela, corrigindo a anomalia.|
|**Redundância**|O `Nome_Produto` é repetido.|Redundância eliminada.|

A 2FN garante que a informação que descreve uma entidade (como o nome de um produto) não seja repetida junto com a informação sobre a interação (como a quantidade no pedido).