[[BCNF]]
[[Raymond F. Boyce]]
[[Edgar F. Codd]]
[[Normalização de Dados]]

# 👑 Forma Normal de Boyce-Codd (BCNF ou FNBC)

A **Forma Normal de Boyce-Codd (BCNF)** foi introduzida em 1974 por Raymond F. Boyce e E. F. Codd. Ela é considerada uma forma normal "mais forte" ou mais estrita que a 3FN.

## I. A Regra Fundamental

Uma tabela está na **BCNF** se, e somente se, estiver na **3FN** e **toda determinante for uma Chave Candidata**.

$$\text{BCNF: } \text{Para toda dependência funcional } A \longrightarrow B, \text{o determinante } A \text{ deve ser uma Chave Candidata.}$$

### O Problema: O que a BCNF resolve que a 3FN não resolve?

A 3FN lida com dependências transitivas causadas por atributos **não-chave**. A BCNF lida com um caso especial e raro onde a redundância é causada por dependências entre atributos em que:

1. A tabela tem **duas ou mais Chaves Candidatas sobrepostas** (elas compartilham pelo menos um atributo).
    
2. Existe uma dependência funcional entre **atributos da chave** e **atributos não-chave** ou entre **atributos da chave** e **outros atributos da chave**.
    

Em outras palavras, a 3FN pode ser satisfeita, mas ainda existir um determinante que não é a PK e nem um atributo não-chave, mas sim uma **Chave Candidata Alternativa ou sobreposta**.

---

## II. Exemplo Prático de Violação e Resolução

Considere a tabela `INSTRUTOR_CURSO_ALUNO` que registra qual instrutor está qualificado para ensinar qual curso, e qual aluno está matriculado.

$$\text{Tabela R} (\underline{\text{Aluno}}, \underline{\text{Curso}}, \text{Instrutor})$$

- **Chaves Candidatas (CKs):**
    
    1. $CK_1 = \{\text{Aluno, Curso}\}$ (Um aluno é ensinado em um curso por um instrutor).
        
    2. $CK_2 = \{\text{Instrutor, Curso}\}$ (Cada instrutor ensina um curso para um aluno).
        

### Regras de Negócio e Dependências Funcionais (DFs):

1. $\text{Aluno}, \text{Curso} \longrightarrow \text{Instrutor}$ (DF1: Cada par Aluno-Curso determina o Instrutor, garantindo que o curso tenha apenas um instrutor por aluno).
    
2. $\text{Instrutor}, \text{Curso} \longrightarrow \text{Aluno}$ (DF2: Cada par Instrutor-Curso determina quem é o Aluno).
    

Agora, adicione uma **Regra de Negócio Crítica (DF de um Determinante Não-Chave):**

3. **$\text{Instrutor} \longrightarrow \text{Curso}$** (DF3: Cada instrutor ensina apenas **um** curso. Se o instrutor mudar, o curso muda.)
    

### Diagnóstico da Violação:

- **Viola 3FN?** Não. Não há dependências transitivas nem parciais (todos os atributos dependem das chaves candidatas). **A tabela está na 3FN.**
    
- **Viola BCNF?** **Sim.**
    
    - Observe a DF3: $\text{Instrutor} \longrightarrow \text{Curso}$.
        
    - O **Determinante** é `Instrutor`.
        
    - O `Instrutor` **não é uma Chave Candidata** da tabela (a CK mais próxima que o inclui é $\text{Instrutor, Curso}$).
        
    - O atributo `Curso` é redundante, pois se o `Instrutor` aparecer em várias linhas, o `Curso` também será repetido.
        

### Resolução (Decomposição em BCNF)

A solução da BCNF é **isolar o Determinante problemático** (aquele que não é CK) e a coluna que ele determina.

1. Nova Tabela 1 (INSTRUTOR_CURSO): Isola a DF problemática ($\text{Instrutor} \longrightarrow \text{Curso}$).
    
    $$\text{INSTRUTOR\_CURSO} (\underline{\text{Instrutor}}, \text{Curso})$$
    
2. Nova Tabela 2 (ALUNO_INSTRUTOR): Remove o atributo determinado (Curso) da tabela original.
    
    $$\text{ALUNO\_INSTRUTOR} (\underline{\text{Aluno}}, \underline{\text{Instrutor}})$$
    

## III. Implicações da BCNF

|**Aspecto**|**Antes da BCNF (na 3FN)**|**Depois da BCNF**|
|---|---|---|
|**Redundância**|O nome do `Curso` é repetido para cada `Aluno` que aquele `Instrutor` ensina.|O `Curso` é armazenado **apenas uma vez** para o `Instrutor`.|
|**Anomalia de Atualização**|Se o `Instrutor` começar a dar um novo `Curso`, você precisa atualizar o `Curso` em todas as linhas do `Aluno` que ele ensina.|A atualização ocorre em apenas **uma linha** na tabela `INSTRUTOR_CURSO`.|

A BCNF garante que **toda dependência funcional** no banco de dados esteja referenciando uma **chave completa e única**, eliminando os tipos mais sutis de redundância.

**Para a maioria dos projetos, BCNF é o objetivo final da normalização.**