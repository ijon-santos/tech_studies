Se a 3FN é o padrão ouro para a maioria dos bancos transacionais, a **Quarta Forma Normal (4FN)** lida com um tipo de dependência mais sutil e perigosa que não é resolvida apenas pela Dependência Funcional: a **Dependência Multivalorada**.

# 4️⃣ Quarta Forma Normal (4FN): Dependências Multivaloradas

A **Quarta Forma Normal (4FN)** é projetada para eliminar a redundância que surge quando existem duas ou mais **dependências multivaloradas independentes** em uma única tabela. A 4FN garante que o esquema esteja livre da anomalia conhecida como "Dependência de Mais de Um Fato".

## I. A Regra Fundamental

Uma tabela está na 4FN se, e somente se, estiver na **Forma Normal de Boyce-Codd (BCNF)** e **não contiver dependências multivaloradas não triviais e não funcionais**.

### O Problema: Dependência Multivalorada (MVD)

A MVD é uma restrição que generaliza a Dependência Funcional (DF) e lida com conjuntos de valores em vez de valores únicos.

- **Notação:**
    
    $$A \longrightarrow \longrightarrow B$$
    
- **Leitura:** O valor do atributo $A$ determina um **conjunto** de valores de $B$, e esse conjunto de valores é independente de outros atributos na tabela.
    

### O Cenário de Violação da 4FN

A violação ocorre quando uma tabela tem **três atributos ($A, B, C$)** onde:

1. **A** é o determinante (PK).
    
2. **B** é um conjunto de valores determinado por $A$.
    
3. **C** é **outro** conjunto de valores determinado por $A$.
    
4. **B e C são independentes entre si.**
    

Para que a tabela represente corretamente as duas DMs, ela é forçada a criar redundância de dados, repetindo os valores para todas as combinações.

---

## II. Exemplo Prático de Violação e Resolução

Considere a tabela `FUNCIONARIO_HABILIDADES_PROJETOS` com a seguinte estrutura:

$$\text{FUNCIONARIO\_H\_P} (\underline{\text{ID\_Funcionario}}, \text{Habilidade}, \text{Projeto})$$

- **Chave Primária (PK):** $\{\text{ID\_Funcionario}, \text{Habilidade}, \text{Projeto}\}$ (Chave Composta)
    

### Regras de Negócio:

1. Um funcionário (`ID_Funcionario`) pode ter **várias** `Habilidades`.
    
2. Um funcionário (`ID_Funcionario`) pode trabalhar em **vários** `Projetos`.
    
3. As `Habilidades` de um funcionário **são independentes** dos `Projetos` em que ele trabalha.
    

### Diagnóstico das Dependências Multivaloradas (MVDs):

1. $$\text{ID\_Funcionario} \longrightarrow \longrightarrow \text{Habilidade} \quad \text{(MVD 1)}$$
    
2. $$\text{ID\_Funcionario} \longrightarrow \longrightarrow \text{Projeto} \quad \text{(MVD 2)}$$
    

### A Violação e a Redundância:

Como a `Habilidade` (MVD 1) e o `Projeto` (MVD 2) são independentes, para armazenar a informação de forma completa, o SGBD é forçado a armazenar todas as combinações possíveis:

|**ID_Funcionario**|**Habilidade**|**Projeto**|
|---|---|---|
|**101**|SQL|ALPHA|
|**101**|**SQL**|BETA|
|**101**|PYTHON|ALPHA|
|**101**|PYTHON|**BETA**|

Se o Funcionário 101 tem 2 Habilidades (SQL, Python) e 2 Projetos (ALPHA, BETA), o registro de suas habilidades tem que ser repetido para cada projeto, e vice-versa. A informação de que "101 sabe SQL" é repetida 2 vezes (1 para ALPHA, 1 para BETA). **Esta é a anomalia da 4FN.**

### Resolução (Decomposição em 4FN)

A solução da 4FN é **decompor** a tabela, isolando cada MVD independente em sua própria tabela binária.

1. Nova Tabela 1 (FUNCIONARIO_HABILIDADE): Isola MVD 1.
    
    $$\text{FUNCIONARIO\_HABILIDADE} (\underline{\text{ID\_Funcionario}}, \underline{\text{Habilidade}})$$
    
    | ID_Funcionario | Habilidade |
    
    | :---: | :--- |
    
    | 101 | SQL |
    
    | 101 | PYTHON |
    
2. Nova Tabela 2 (FUNCIONARIO_PROJETO): Isola MVD 2.
    
    $$\text{FUNCIONARIO\_PROJETO} (\underline{\text{ID\_Funcionario}}, \underline{\text{Projeto}})$$
    
    | ID_Funcionario | Projeto |
    
    | :---: | :--- |
    
    | 101 | ALPHA |
    
    | 101 | BETA |
    

## III. Consequências da 4FN

- **Integridade:** A tabela original (`FUNCIONARIO_H_P`) tinha 4 linhas de redundância. As novas tabelas têm apenas 4 linhas no total (2 em cada), **eliminando a redundância de combinação**.
    
- **Anomalia de Inserção/Exclusão:** Antes, se o Projeto BETA fosse cancelado, você teria que deletar as linhas onde `Projeto = BETA`, o que erroneamente deletaria a informação de que o funcionário sabe SQL (Anomalia de Exclusão). Com a 4FN, a exclusão é isolada na tabela `FUNCIONARIO_PROJETO`.
    

A 4FN é usada em design de bancos de dados que lidam com muitas características independentes para uma única entidade (como habilidades, certificações, idiomas, etc.), garantindo que essas listas não criem redundância de combinação desnecessária.# 4️⃣ Quarta Forma Normal (4FN): Dependências Multivaloradas

A **Quarta Forma Normal (4FN)** é projetada para eliminar a redundância que surge quando existem duas ou mais **dependências multivaloradas independentes** em uma única tabela. A 4FN garante que o esquema esteja livre da anomalia conhecida como "Dependência de Mais de Um Fato".

## I. A Regra Fundamental

Uma tabela está na 4FN se, e somente se, estiver na **Forma Normal de Boyce-Codd (BCNF)** e **não contiver dependências multivaloradas não triviais e não funcionais**.

### O Problema: Dependência Multivalorada (MVD)

A MVD é uma restrição que generaliza a Dependência Funcional (DF) e lida com conjuntos de valores em vez de valores únicos.

- **Notação:**
    
    $$A \longrightarrow \longrightarrow B$$
    
- **Leitura:** O valor do atributo $A$ determina um **conjunto** de valores de $B$, e esse conjunto de valores é independente de outros atributos na tabela.
    

### O Cenário de Violação da 4FN

A violação ocorre quando uma tabela tem **três atributos ($A, B, C$)** onde:

1. **A** é o determinante (PK).
    
2. **B** é um conjunto de valores determinado por $A$.
    
3. **C** é **outro** conjunto de valores determinado por $A$.
    
4. **B e C são independentes entre si.**
    

Para que a tabela represente corretamente as duas DMs, ela é forçada a criar redundância de dados, repetindo os valores para todas as combinações.

---

## II. Exemplo Prático de Violação e Resolução

Considere a tabela `FUNCIONARIO_HABILIDADES_PROJETOS` com a seguinte estrutura:

$$\text{FUNCIONARIO\_H\_P} (\underline{\text{ID\_Funcionario}}, \text{Habilidade}, \text{Projeto})$$

- **Chave Primária (PK):** $\{\text{ID\_Funcionario}, \text{Habilidade}, \text{Projeto}\}$ (Chave Composta)
    

### Regras de Negócio:

1. Um funcionário (`ID_Funcionario`) pode ter **várias** `Habilidades`.
    
2. Um funcionário (`ID_Funcionario`) pode trabalhar em **vários** `Projetos`.
    
3. As `Habilidades` de um funcionário **são independentes** dos `Projetos` em que ele trabalha.
    

### Diagnóstico das Dependências Multivaloradas (MVDs):

1. $$\text{ID\_Funcionario} \longrightarrow \longrightarrow \text{Habilidade} \quad \text{(MVD 1)}$$
    
2. $$\text{ID\_Funcionario} \longrightarrow \longrightarrow \text{Projeto} \quad \text{(MVD 2)}$$
    

### A Violação e a Redundância:

Como a `Habilidade` (MVD 1) e o `Projeto` (MVD 2) são independentes, para armazenar a informação de forma completa, o SGBD é forçado a armazenar todas as combinações possíveis:

|**ID_Funcionario**|**Habilidade**|**Projeto**|
|---|---|---|
|**101**|SQL|ALPHA|
|**101**|**SQL**|BETA|
|**101**|PYTHON|ALPHA|
|**101**|PYTHON|**BETA**|

Se o Funcionário 101 tem 2 Habilidades (SQL, Python) e 2 Projetos (ALPHA, BETA), o registro de suas habilidades tem que ser repetido para cada projeto, e vice-versa. A informação de que "101 sabe SQL" é repetida 2 vezes (1 para ALPHA, 1 para BETA). **Esta é a anomalia da 4FN.**

### Resolução (Decomposição em 4FN)

A solução da 4FN é **decompor** a tabela, isolando cada MVD independente em sua própria tabela binária.

1. Nova Tabela 1 (FUNCIONARIO_HABILIDADE): Isola MVD 1.
    
    $$\text{FUNCIONARIO\_HABILIDADE} (\underline{\text{ID\_Funcionario}}, \underline{\text{Habilidade}})$$
    
    | ID_Funcionario | Habilidade |
    
    | :---: | :--- |
    
    | 101 | SQL |
    
    | 101 | PYTHON |
    
2. Nova Tabela 2 (FUNCIONARIO_PROJETO): Isola MVD 2.
    
    $$\text{FUNCIONARIO\_PROJETO} (\underline{\text{ID\_Funcionario}}, \underline{\text{Projeto}})$$
    
    | ID_Funcionario | Projeto |
    
    | :---: | :--- |
    
    | 101 | ALPHA |
    
    | 101 | BETA |
    

## III. Consequências da 4FN

- **Integridade:** A tabela original (`FUNCIONARIO_H_P`) tinha 4 linhas de redundância. As novas tabelas têm apenas 4 linhas no total (2 em cada), **eliminando a redundância de combinação**.
    
- **Anomalia de Inserção/Exclusão:** Antes, se o Projeto BETA fosse cancelado, você teria que deletar as linhas onde `Projeto = BETA`, o que erroneamente deletaria a informação de que o funcionário sabe SQL (Anomalia de Exclusão). Com a 4FN, a exclusão é isolada na tabela `FUNCIONARIO_PROJETO`.
    

A 4FN é usada em design de bancos de dados que lidam com muitas características independentes para uma única entidade (como habilidades, certificações, idiomas, etc.), garantindo que essas listas não criem redundância de combinação desnecessária.