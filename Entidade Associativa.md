Uma **Entidade Associativa** (também conhecida como **Tabela de Ligação**, **Tabela Intermediária**, ou **Tabela de Junção**) é uma entidade artificial criada no **Modelo Lógico (Relacional)** para representar o relacionamento M:N existente no **Modelo Conceitual ([[MER]])**.

## I. Contexto: Por Que Ela é Necessária?

O problema é que o Modelo Relacional (SQL) não permite que uma Chave Estrangeira (FK) aponte para múltiplos registros, nem que múltiplos registros apontem para uma única FK.

- **Regra:** Um relacionamento M:N é semanticamente correto no MER, mas **não pode ser implementado diretamente** no SGBD relacional.
    

A Entidade Associativa resolve isso ao converter o relacionamento M:N em **dois relacionamentos 1:N**.

## II. Estrutura e Mapeamento

Considere o relacionamento M:N entre `ALUNO` e `DISCIPLINA`: "Um aluno cursa várias disciplinas, e uma disciplina é cursada por vários alunos."

### 1. No Modelo Conceitual (MER)

Temos três componentes:

$$\text{ALUNO} \longleftrightarrow \text{cursa} \longleftrightarrow \text{DISCIPLINA}$$

### 2. No Modelo Lógico (Relacional), a Conversão

O SGBD cria uma nova tabela, a Entidade Associativa (`ALUNO_DISCIPLINA`), que passa a mediar a relação:

$$\text{ALUNO} \xrightarrow{\text{1:N}} \text{ALUNO\_DISCIPLINA} \xleftarrow{\text{N:1}} \text{DISCIPLINA}$$

|**Tabela**|**Colunas Chave**|**Papel**|
|---|---|---|
|**`ALUNO`**|**`ID_Aluno` (PK)**|Entidade Original (Lado 1)|
|**`DISCIPLINA`**|**`ID_Disciplina` (PK)**|Entidade Original (Lado 1)|
|**`ALUNO_DISCIPLINA`**|**`ID_Aluno` (FK)**, **`ID_Disciplina` (FK)**|**Entidade Associativa (Lado N)**|

## III. O Ponto Crucial: A Chave Primária da Associativa

A principal característica técnica de uma Entidade Associativa é a sua chave primária:

- **Chave Primária Composta:** A Chave Primária da Entidade Associativa é, por padrão, uma **Chave Composta** formada pela combinação das Chaves Estrangeiras de todas as entidades fortes envolvidas.
    
    - $PK(\text{ALUNO\_DISCIPLINA}) = (\text{ID\_Aluno}, \text{ID\_Disciplina})$
        

Essa chave composta garante a unicidade do par. Por exemplo, o par `(101, CÁLCULO)` só pode aparecer uma vez, mas o `ID_Aluno = 101` pode aparecer várias vezes (para outras disciplinas), e o `ID_Disciplina = CÁLCULO` também pode aparecer várias vezes (para outros alunos).

## IV. Atributos Próprios da Associativa

A Entidade Associativa é o lugar ideal para armazenar **atributos que dependem da ocorrência específica do relacionamento**.

- **Exemplo M:N (`ALUNO` - `DISCIPLINA`):**
    
    - Um atributo como **`NOTA`** só faz sentido no contexto de _um aluno_ em _uma disciplina específica_.
        
    - Um atributo como **`DATA_MATRICULA`** é o momento exato em que _aquele aluno_ se matriculou _naquela disciplina_.
        

Se a Entidade Associativa adquire atributos próprios significativos, ela é frequentemente elevada de um simples _relacionamento_ para uma **Entidade Forte**.

---

### Resumo para o Profissional de Dados

A Entidade Associativa é sua ferramenta para:

1. **Resolver M:N:** Transformar um problema de design em uma solução de implementação.
    
2. **Armazenar Propriedades de Relacionamento:** Localizar atributos que não pertencem a nenhuma das entidades isoladamente, mas sim à sua interação.