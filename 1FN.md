# 1️⃣ Primeira Forma Normal (1FN): O Pilar do Modelo Relacional

A **Primeira Forma Normal (1FN)** é a regra de normalização mais fundamental. Ela transforma qualquer estrutura de dados em uma **Relação** válida no sentido matemático da Teoria dos Conjuntos.

## I. A Regra Fundamental

Uma tabela está na 1FN se, e somente se, **não contiver grupos de repetição nem atributos multivalorados, e todos os atributos forem atômicos.**

A 1FN impõe as seguintes restrições em uma relação (tabela):

### 1. [[Atomicidade dos Atributos]] (A Regra de Ouro)

- **Técnico:** Cada célula na tabela deve conter **exatamente um valor atômico** (indivisível).
    
- **Significado:** O valor não pode ser decomposto em partes que tenham significado independente para o sistema.
    
- **Violação:** Ocorre quando um atributo armazena múltiplas informações que o sistema precisa tratar separadamente.
    
    - _Exemplo de Violação:_ Um atributo `Endereço_Completo` que armazena "Rua A, 123, São Paulo". Se o sistema precisa buscar por "São Paulo", o atributo não é atômico.
        
    - _Solução:_ Desmembrar em atributos atômicos: `Rua`, `Numero`, `Cidade`.
        

### 2. Eliminação de Grupos de Repetição (Repetitive Groups)

- **Técnico:** Uma tabela **não pode** conter tuplas (linhas) nas quais um atributo ou grupo de atributos se repita.
    
- **Violação 1 (Colunas Repetidas):** Ocorre quando há múltiplas colunas para dados do mesmo tipo.
    
    - _Exemplo de Violação:_ Tabela `Cliente` com colunas: `Telefone1`, `Telefone2`, `Telefone3`.
        
- **Violação 2 (Valores Múltiplos):** Ocorre quando uma única célula armazena múltiplos valores.
    
    - _Exemplo de Violação:_ Um atributo `Habilidades` armazena "SQL, Python, ETL" em uma única string.
        

---

## II. O Mapeamento Técnico e as Consequências

O trabalho de um Engenheiro de Dados é garantir que a 1FN seja atendida, pois ela afeta a forma como a estrutura de dados é manipulada.

### A. Resolução de Atributos Multivalorados (Obrigatório)

Este é o desafio mais comum na 1FN. Se um cliente pode ter vários telefones (`Telefone` é multivalorado), a solução é:

1. **Remover** o atributo `Telefone` da tabela `Cliente`.
    
2. **Criar uma nova tabela** (`CLIENTE_TELEFONE`) para armazenar os valores repetidos.
    
3. Essa nova tabela terá uma **Chave Composta** que inclui a Chave Primária da tabela original (`ID_Cliente`) e o atributo `Telefone`.
    

$$\text{CLIENTE} \longleftrightarrow \text{1:N} \longleftrightarrow \text{CLIENTE\_TELEFONE}$$

### B. Consequências da 1FN (Para um RDBMS)

|**Característica**|**Implicação da 1FN**|
|---|---|
|**Teoria dos Conjuntos**|A tabela é, de fato, uma **Relação** matemática, permitindo o uso de Álgebra Relacional (base do SQL).|
|**Integridade**|Os dados podem ser acessados e modificados por **todos** os comandos DML, pois cada valor tem seu próprio endereço único.|
|**Identificação**|A tabela possui um **Identificador Único** (PK) que garante que cada linha seja distinta das demais (não há tuplas duplicadas).|
|**Próximas FNs**|Sem 1FN, **é impossível** aplicar a 2FN ou 3FN, pois as regras de dependência funcional (DFs) só se aplicam a relações válidas.|

## III. O Paradoxo Conceitual vs. Lógico

Embora a 1FN seja rigorosa no [[MODELAGEM LÓGICA]] / [[MODELAGEM FÍSICA]] (a estrutura SQL), o **[[MODELAGEM LÓGICA]] (MER)** frequentemente usa atributos que _parecem_ violar a 1FN para manter a clareza semântica:

- **Exemplo:** No MER, podemos desenhar um atributo `Telefones` como multivalorado e `Endereço` como composto.
    
- **Regra:** O Engenheiro de Dados sabe que, ao migrar para a fase lógica, essas estruturas conceituais **DEVEM SER DECOMPOSTAS** (resolvendo a multivaloração em uma nova tabela e desmembrando o composto em novas colunas atômicas) para satisfazer a 1FN.
    

**Em resumo, a 1FN é o filtro que garante que o esquema que você está projetando é realmente um Banco de Dados Relacional. É a transição da abstração para a estrutura rígida de tabelas.**