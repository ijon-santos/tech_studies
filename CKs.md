# 🔑 Unique Key (UK) e Alternate Key (AK)

Ambas são restrições que garantem a unicidade dos dados, mas a **Chave Alternativa (AK)** é um subconjunto da **Chave Candidata (CK)**.

## I. Chave Candidata (CK) - O Conceito Mãe

Primeiro, é essencial entender a **Chave Candidata (CK)**.

- **Definição:** Qualquer atributo ou conjunto mínimo de atributos que pode atuar como um identificador único para uma tabela.
    

## II. Unique Key (UK) - A Restrição de Unicidade

A **Unique Key (UK)**, ou **Chave Única**, é o termo de implementação que descreve a **restrição de unicidade**.

- **Definição:** Uma restrição aplicada a uma ou mais colunas que garante que os valores nessas colunas sejam **únicos** em toda a tabela.
    
- **Finalidade:** Impor o requisito de unicidade de uma **Chave Candidata** que não foi escolhida como Chave Primária (PK).
    

|**Característica**|**UK (Chave Única)**|**PK (Chave Primária)**|
|---|---|---|
|**Aceita NULL?**|**Sim** (geralmente uma única vez).|**Não** (NOT NULL obrigatório).|
|**Máximo por Tabela?**|Várias.|Apenas uma.|
|**Função:**|Garante unicidade e pode ser alvo de uma Chave Estrangeira (FK).|Garante unicidade, NOT NULL e é o identificador principal.|

**Exemplo:** Na tabela `FUNCIONARIO`, o `Email` deve ser único. Você aplicaria uma restrição `UNIQUE` a esta coluna.

## III. Alternate Key (AK) - O Nome Lógico

A **Alternate Key (AK)**, ou **Chave Alternativa**, é um termo do **Modelo Lógico** que descreve o papel da chave, e não a restrição de implementação.

- **Definição:** É qualquer **Chave Candidata (CK)** que **não foi escolhida** para ser a Chave Primária (PK).
    

Fórmula Simples:

$$\text{Alternate Keys (AKs)} = \text{Candidate Keys (CKs)} - \text{Primary Key (PK)}$$

### Exemplo de Classificação

Considere a tabela `CLIENTE` com as seguintes Chaves Candidatas:

1. `ID_Cliente` (Identificador Artificial, AUTO_INCREMENT)
    
2. `CPF` (Chave Natural, Única)
    
3. `Email` (Única)
    

|**Atributo(s)**|**É Chave Candidata?**|**Papel Escolhido**|**Termos Aplicáveis**|
|---|---|---|---|
|**`ID_Cliente`**|Sim|**Chave Primária (PK)**|PK, CK, Chave Substituta|
|**`CPF`**|Sim|Chave Alternativa (AK)|AK, CK, UK (Restrição de Implementação)|
|**`Email`**|Sim|Chave Alternativa (AK)|AK, CK, UK (Restrição de Implementação)|

## Conclusão: A Relação Causal

No contexto da implementação SQL:

1. A **Chave Alternativa (AK)** é o **nome lógico** para o identificador secundário.
    
2. A **Unique Key (UK)** é o **comando DDL (`UNIQUE`)** usado para impor essa regra de unicidade na Chave Alternativa.
    

O Analista/Modelador define a AK; o DBA/Engenheiro implementa a AK usando a restrição UK.