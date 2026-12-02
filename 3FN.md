A 3FN é o **padrão ouro** da normalização. É onde a grande maioria dos bancos de dados transacionais finaliza o processo, pois ela resolve o último grande problema de redundância lógica: a **Dependência Transitiva**.

# 3️⃣ Terceira Forma Normal (3FN): Eliminar a Transitividade

A **Terceira Forma Normal (3FN)** foca em eliminar as dependências entre atributos que **não são a chave primária**.

## I. A Regra Fundamental

Uma tabela está na 3FN se, e somente se:

1. Estiver na **2FN**.
    
2. **Nenhum atributo não-chave** for **transitivamente dependente** da Chave Primária (PK).
    

### O Problema: Dependência Funcional Transitiva

A 3FN é violada quando existe uma **Dependência Funcional Transitiva**.

- Definição: A Chave Primária ($A$) determina um atributo não-chave ($B$), e este atributo não-chave ($B$) determina outro atributo não-chave ($C$).
    
    $$A \longrightarrow B \quad \text{e} \quad B \longrightarrow C$$
    
    Pela Regra de Transitividade de Armstrong, isso implica que $A \longrightarrow C$ (a PK determina $C$ indiretamente).
    
- **Consequência:** Os dados de $C$ (que dependem de $B$) são repetidos desnecessariamente para cada ocorrência de $A$ que tem o mesmo valor de $B$.
    

---

## II. Exemplo Prático de Violação e Resolução

Considere a tabela `FUNCIONARIO` que já está na 2FN, com a seguinte estrutura:

$$\text{FUNCIONARIO} (\underline{\text{ID\_Funcionario}}, \text{Nome\_Funcionario}, \text{ID\_Departamento}, \text{Nome\_Departamento})$$

- **Chave Primária (PK):** $\{\text{ID\_Funcionario}\}$
    
- **Atributos Não-Chave:** `Nome_Funcionario`, `ID_Departamento`, `Nome_Departamento`.
    

### Diagnóstico das Dependências Funcionais (DFs):

1. $\text{ID\_Funcionario} \longrightarrow \text{Nome\_Funcionario}$ (OK: PK $\rightarrow$ Não-Chave)
    
2. $\text{ID\_Funcionario} \longrightarrow \text{ID\_Departamento}$ (OK: PK $\rightarrow$ Não-Chave)
    
3. A Violação (Dependência Transitiva):
    
    $$\text{ID\_Departamento} \longrightarrow \text{Nome\_Departamento}$$
    
    O Nome_Departamento depende de ID_Departamento (um atributo não-chave), e não diretamente da PK (ID_Funcionario).
    

- **Cadeia Transitiva:** $\text{ID\_Funcionario} \longrightarrow \text{ID\_Departamento} \longrightarrow \text{Nome\_Departamento}$
    
- **Redundância:** O `Nome_Departamento` ("Vendas", por exemplo) é repetido em cada linha para todos os 50 funcionários que trabalham no departamento de Vendas.
    

### Resolução (Decomposição em 3FN)

A solução da 3FN é **decompor** a tabela, isolando a dependência transitiva em uma nova tabela.

1. Nova Tabela 1 (DEPARTAMENTO): Isola a DF transitiva ($ID\_Departamento \longrightarrow Nome\_Departamento$). O determinante não-chave se torna a PK da nova tabela.
    
    $$\text{DEPARTAMENTO} (\underline{\text{ID\_Departamento}}, \text{Nome\_Departamento})$$
    
2. Nova Tabela 2 (FUNCIONARIO_3FN): Remove o atributo transitivamente dependente (Nome_Departamento) e mantém a chave que o determina como uma FK.
    
    $$\text{FUNCIONARIO\_3FN} (\underline{\text{ID\_Funcionario}}, \text{Nome\_Funcionario}, \text{ID\_Departamento (FK)})$$
    

---

## III. Consequências da 3FN

|**Aspecto**|**Antes da 3FN**|**Depois da 3FN**|
|---|---|---|
|**Integridade**|Alto risco de **Anomalia de Atualização** (se o nome do departamento mudar, 50 linhas devem ser atualizadas).|O nome do departamento é armazenado **apenas uma vez** na tabela `DEPARTAMENTO`, garantindo a consistência.|
|**Anomalia de Inserção**|Impossível adicionar um novo departamento sem que ele tenha pelo menos um funcionário.|`DEPARTAMENTO` pode ser inserido na sua própria tabela de domínio.|
|**Redundância**|O nome do departamento é repetido para cada funcionário.|Redundância eliminada.|

A 3FN é o nível ideal para a maioria dos bancos de dados OLTP (transacionais), pois remove a redundância causada por dependências lógicas, garantindo alta integridade e eficiência nas operações de escrita.