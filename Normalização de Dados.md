[[Edgar F. Codd]]
A Normalização é o processo formal, sistemático e rigoroso, baseado na [[Teoria das Dependências Funcionais]]**, usado para organizar e estruturar bancos de dados relacionais.

---
![[Pasted image 20251105135157.png]]
# 📈 Normalização dos Dados

## I. O Objetivo Central da Normalização

O objetivo principal da normalização é garantir a **integridade** e a **eficiência** do banco de dados, combatendo três problemas inerentes a tabelas mal estruturadas:

1. **Redundância de Dados:** Evitar que a mesma informação seja armazenada em múltiplos lugares (desperdício de espaço e risco de inconsistência).
    
2. **Anomalias de Manipulação:** Eliminar problemas que surgem ao tentar inserir, atualizar ou excluir dados:
    
    - **Anomalia de Inserção:** Não conseguir inserir um registro sem ter todos os dados necessários.
        
    - **Anomalia de Atualização:** Ter que atualizar o mesmo dado em vários lugares, correndo o risco de esquecer um deles (inconsistência).
        
    - **Anomalia de Exclusão:** Perder dados importantes (como o nome de um fornecedor) ao deletar o último pedido que ele forneceu.
        
3. **Melhoria da Integridade:** Garantir que as regras de dependência funcional sejam aplicadas corretamente.
    

## II. O Processo Sequencial: As Formas Normais (FNs)

A normalização é um processo **cumulativo** e sequencial. Para atingir uma Forma Normal, a tabela deve satisfazer todos os requisitos das Formas Normais anteriores.

As três formas normais principais (1FN, 2FN, 3FN) resolvem a grande maioria dos problemas de design.

---
### [[0FN]] O Caos Total - Zero Forma Normal
### 1. Primeira Forma Normal ([[1FN]]) - Atomicidade

A 1FN é a regra mais fundamental e transforma qualquer estrutura de dados em uma tabela relacional válida.

| **Regra**                  | **Problema Resolvido**                                                             | **Ação Necessária**                                                                                                                                       |
| -------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Atomicidade**         | Atributos não atômicos (compostos ou multivalorados).                              | **Desmembrar** atributos compostos (ex: `Endereço` em `Rua`, `CEP`). **Remover** e **criar nova tabela** para atributos multivalorados (ex: `Telefones`). |
| **2. Eliminar Repetição**  | Não pode haver grupos repetitivos de colunas ou linhas duplicadas.                 | Remover grupos repetitivos para a nova tabela.                                                                                                            |
| **3. Identificador Único** | Toda tabela deve ter uma **Chave Primária** que identifique unicamente cada linha. | Identificar a PK ou criar uma chave artificial.                                                                                                           |

> **Condição:** A tabela deve estar no formato de tabela (relação) e possuir apenas atributos atômicos e um identificador único.

---

### 2. Segunda Forma Normal ([[2FN]]) - Sem Dependência Parcial

A 2FN foca em tabelas que possuem **Chave Primária Composta** (feita por dois ou mais atributos).

|**Regra**|**Problema Resolvido**|**Ação Necessária**|
|---|---|---|
|**Dependência Total**|**Dependência Parcial:** Um atributo não-chave depende **apenas de parte** da Chave Primária Composta.|**Remover** o atributo não-chave e a parte da chave da qual ele depende. **Criar uma nova tabela** com esses dois atributos (transformando a parte da chave em PK da nova tabela).|

> **Condição:** A tabela deve estar na **1FN** e **todos os atributos não-chave** devem ser funcionalmente dependentes de **toda a Chave Primária Composta**, e não apenas de parte dela.

---

### 3. Terceira Forma Normal ([[3FN]]) - Sem Dependência Transitiva

A 3FN foca em eliminar dependências internas entre atributos que não são a chave primária.

| **Regra**                   | **Problema Resolvido**                                                                                                                   | **Ação Necessária**                                                                                                                                 |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Eliminar Transitividade** | **Dependência Transitiva:** Um atributo não-chave determina outro atributo não-chave. ( $PK \longrightarrow A$ e $A \longrightarrow B$ ) | **Remover** o atributo dependente ($B$) e o determinante não-chave ($A$). **Criar uma nova tabela** com $A$ como PK e $B$ como atributo descritivo. |

> **Condição:** A tabela deve estar na **2FN** e **nenhum atributo não-chave** pode depender de outro atributo **não-chave**.

---

## III. Formas Normais Avançadas

Embora a 3FN seja o padrão ouro na maioria dos projetos, existem formas superiores para resolver casos complexos:

| **Forma Normal**                          | **Foco**                     | **Problema Resolvido**                                                                                                                        |
| ----------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **[[FNBC]]**  ou [[BCNF]] (Boyce-Codd FN) | Chaves sobrepostas.          | Lida com casos raros onde a 3FN é violada por determinantes não-chaves que são também Chaves Candidatas. É uma versão mais rigorosa da 3FN.   |
| **[[4FN]]**                               | Dependências Multivaloradas. | Lida com casos onde existe dependência de mais de um atributo multivalorado independente na mesma tabela.                                     |
| **[[5FN]]**                               | Dependências de Junção.      | Lida com redundâncias complexas que podem ser removidas ao decompor a tabela em três ou mais tabelas menores e, em seguida, unindo-as (join). |

## IV. Normalização vs. [[Desnormalização]]

Para você, como futuro profissional de dados, a normalização é o ponto de partida. No entanto, o mundo real exige um **trade-off**:

- **Normalização (3FN/BCNF):** **Melhor para gravação (INSERT/UPDATE/DELETE)**. Garante integridade e mínima redundância.
    
- **Desnormalização:** **Melhor para leitura (`SELECT`)** e performance analítica (Data Warehousing/BI). Envolve reintroduzir redundância (como duplicar o nome do cliente em várias tabelas) para evitar JOINS complexos e lentos.
    

A regra é: **Projete seu modelo transacional sempre até a 3FN (ou BCNF) e só desnormalize intencionalmente se houver uma necessidade comprovada de performance.**



### Normalização vs [[Regras de Dependência Funcional (DFs)]]

**regras de Normalização de Dados e regras de Dependência Funcional (DFs) não são a mesma coisa, mas são inseparáveis.**

Uma é o **Mecanismo Teórico** e a outra é o **Procedimento Prático**.

---

## 🧠 Distinção entre os Conceitos

|**Conceito**|**Regras de Dependência Funcional (DFs)**|**Regras de Normalização (FNs)**|
|---|---|---|
|**O que são?**|**Mecanismo Teórico/Matemático.**|**Procedimento Prático/Algorítmico.**|
|**Foco**|Identificar as **restrições** e as relações de causa e efeito ($A \rightarrow B$) entre os atributos.|Seguir **passos definidos** (1FN, 2FN, 3FN) para remover redundância com base nas DFs.|
|**Pergunta-Chave**|_Quais são as regras lógicas que governam os dados?_|_Onde está a redundância e como podemos isolá-la?_|
|**Resultado**|Um conjunto de regras que definem o estado ideal do esquema (ex: $\text{CPF} \rightarrow \text{Nome}$).|Um esquema decomposto em tabelas menores, livres de anomalias.|

### Analogia:

Pense em construir um prédio:

- **Dependências Funcionais (DFs):** São as **Leis da Física** e os **Cálculos Estruturais** (ex: o tamanho da viga determina o peso que ela suporta).
    
- **Regras de Normalização (FNs):** São as **Etapas de Construção** e os **Códigos de Edificação** (ex: deve-se usar concreto, deve-se construir uma fundação).
    

A equipe de construção (Normalização) deve seguir o código de edificação (FNs), mas esse código é baseado e validado nas leis da física (DFs).

---

## 🛠️ Como as DFs se tornam FNs

Cada Forma Normal é definida por uma regra que **proíbe um tipo específico de DF indesejada**:

|**Forma Normal**|**Regra da FN**|**DF Indesejada Proibida**|
|---|---|---|
|**1ª FN**|Atributos devem ser atômicos.|Proíbe **Grupos de Repetição** e **Atributos Multivalorados** (não diretamente uma DF, mas uma restrição fundamental).|
|**2ª FN**|Atributos não-chave devem depender da Chave Primária **COMPLETA**.|Proíbe **Dependência Funcional Parcial** (Um atributo não-chave depende de _parte_ da chave composta).|
|**3ª FN**|Atributos não-chave não podem depender de outros atributos não-chave.|Proíbe **Dependência Funcional Transitiva** ($\text{A} \rightarrow \text{B} \rightarrow \text{C}$).|

**Conclusão:**

O processo de **Normalização** é a **prática** de pegar as **Dependências Funcionais** (a teoria) e usá-las para decompor (dividir) uma tabela até que todas as anomalias de redundância sejam eliminadas.