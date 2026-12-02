# Notação Gráfica do Modelo Entidade-Relacionamento (MER)

## I. Notação Clássica de Peter Chen (Foco Conceitual)

Esta é a notação padrão usada para o modelo de alto nível, enfatizando os conceitos:

### A. Elementos Básicos

|Elemento|Grafia|Descrição|
|---|---|---|
|**Entidade**|Retângulo simples|Representa a classe de objetos (Ex: CLIENTE).|
|**Atributo**|Oval simples|Propriedade da Entidade (Ex: Nome).|
|**Chave (PK)**|Oval sublinhado|Identificador único (Ex: ID_Cliente).|
|**Relacionamento**|Losango simples|Associação entre entidades (Ex: realiza).|

### B. Elementos de Extensão (MER Estendido)

|Elemento|Grafia|Significado|
|---|---|---|
|**Entidade Fraca**|Retângulo com linha dupla|Depende da chave de outra entidade para sua identificação.|
|**Relacionamento Identificador**|Losango com linha dupla|O relacionamento que liga a Entidade Fraca à Forte.|
|**Atributo Multivalorado**|Oval com linha dupla|Atributo que pode ter vários valores (viola a 1FN).|
|**Atributo Derivado**|Oval tracejado|Valor calculado (não armazenado).|

### C. Cardinalidade e Participação (Notação Chen)

As regras são escritas ao lado do relacionamento:

- **1** (Um), **N** ou **M** (Muitos).
    
- **Participação Total (Obrigatória):** É indicada por uma **linha dupla** ligando o Losango à Entidade.
    

Exemplo 1: CLIENTE⟷1​realiza⟷N​PEDIDO

---

## II. Notação Pé-de-Galinha (Crow's Foot) (Foco Lógico)

Esta notação é amplamente preferida em diagramas lógicos e por ferramentas como o MySQL Workbench, pois é mais compacta e visualmente intuitiva. Ela combina Cardinalidade Máxima e Mínima na extremidade da linha.

### A. Símbolos de Cardinalidade Máxima (Máximo de Registros)

|Símbolo|Significado|Leitura|
|---|---|---|
|**Linha reta**|1 (Um)|A Entidade está associada a, no máximo, um registro.|
|**Pé-de-Galinha**|N (Muitos)|A Entidade está associada a muitos (vários) registros.|

### B. Símbolos de Participação (Cardinalidade Mínima)

Define a obrigatoriedade (mínimo de registros):

|Símbolo|Significado|Leitura|
|---|---|---|
|**Círculo (O)**|0 (Zero)|A participação é **opcional** (Parcial).|
|**Linha vertical**|1 (Um)|A participação é **obrigatória** (Total).|

### C. Combinação dos Símbolos

Os símbolos são sempre lidos juntos, no formato **(Mínimo | Máximo)**, na extremidade do lado da entidade sendo lida:

|Notação (Ex. Cliente → Pedido)|Nome da Regra|Significado|
|---|---|---|
|Linha vertical + Linha reta<br><br>**(1|1)**|Um e Apenas Um|
|Cıˊrculo + Linha reta<br><br>**(0|1)**|Zero ou Um|
|Linha vertical + Peˊ-de-Galinha<br><br>**(1|N)**|Um ou Muitos|
|Cıˊrculo + Peˊ-de-Galinha<br><br>**(0|N)**|Zero ou Muitos|

---

### Exemplo Completo (Pé-de-Galinha)

**CLIENTE realiza PEDIDO**

|Lado Cliente|Lado Pedido|Regra Completa|
|---|---|---|
|Cıˊrculo + Peˊ-de-Galinha|Linha vertical + Linha reta|**Um Cliente (0:N)** realiza **um Pedido (1:1)**.|
|**Leitura:** Um cliente pode não ter pedidos, ou pode ter muitos. Cada pedido deve pertencer a exatamente um cliente.|||