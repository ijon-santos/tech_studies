# Relacionamentos na Modelagem de Dados

Um **Relacionamento** é uma associação significativa entre duas ou mais entidades que representa uma regra ou interação do mundo real.

## I. Grau do Relacionamento (Número de Entidades)

O Grau define quantas entidades estão envolvidas na associação.

### 1. Binário (Grau 2)

- **Definição:** O relacionamento mais comum, envolvendo exatamente **duas** entidades.
    
- **Exemplo:** `CLIENTE` **realiza** `PEDIDO`.
    

### 2. Ternário (Grau 3)

- **Definição:** Envolve **três** entidades simultaneamente. É importante que o relacionamento não possa ser decomposto em três relacionamentos binários (o que tornaria o ternário desnecessário).
    
- **Exemplo:** `FORNECEDOR` **entrega** `PEÇA` **para** `PROJETO`.
    
    - _Regra:_ A quantidade de peças entregues depende da combinação exata das três entidades.
        

### 3. Auto-Relacionamento (Recursivo)

- **Definição:** Uma entidade se relaciona consigo mesma (Grau 1).
    
- **Exemplo:** `FUNCIONÁRIO` **supervisiona** `FUNCIONÁRIO`.
    
- **Mapeamento:** No Modelo Lógico, isso é resolvido com uma única tabela que contém uma Chave Estrangeira que referencia sua própria Chave Primária.
    

---

## II. Cardinalidade (Grau Máximo)

A Cardinalidade define o **número máximo** de instâncias de uma entidade que podem estar associadas a uma única instância da outra entidade.

|**Tipo**|**Notação Comum**|**Leitura da Regra de Negócio**|
|---|---|---|
|**Um para Um (1:1)**|Uma linha em A se relaciona com, no máximo, uma linha em B.|Ex: Um `PAÍS` tem **uma** `CAPITAL`.|
|**Um para Muitos (1:N)**|Uma linha em A se relaciona com muitas linhas em B, mas cada linha em B se relaciona com, no máximo, uma linha em A.|Ex: Um `DEPARTAMENTO` tem **vários** `FUNCIONÁRIOS`. (Mapeia a Chave Primária de A para Chave Estrangeira em B).|
|**Muitos para Muitos (M:N)**|Uma linha em A se relaciona com muitas linhas em B, e vice-versa.|Ex: Um `ALUNO` cursa **várias** `DISCIPLINAS`. (Exige uma **Entidade Associativa**).|

---

## III. Participação (Grau Mínimo)

A Participação define a **obrigatoriedade** da entidade no relacionamento, sendo um critério de **Integridade de Entidade/Regra de Negócio**. É o que chamamos de Cardinalidade Mínima.

|**Tipo**|**Valor Mínimo**|**Descrição (Regra de Negócio)**|
|---|---|---|
|**Parcial (Opcional)**|**0**|Uma instância da entidade **pode** existir sem participar do relacionamento.|
|**Total (Obrigatória)**|**1**|Uma instância da entidade **DEVE** participar do relacionamento para existir no banco de dados.|

### Exemplo (Min-Max Notation)

No modelo MER estendido, o relacionamento é anotado com o par **(min, max)**:

- Um `CLIENTE` realiza um pedido? **(0, N)**
    
    - Mínimo 0 (Opcional): Um cliente pode estar cadastrado e ainda não ter feito pedido.
        
    - Máximo N (Muitos): Um cliente pode fazer muitos pedidos.
        
- Um `PEDIDO` é feito por um cliente? **(1, 1)**
    
    - Mínimo 1 (Obrigatório): Um pedido **deve** ter um cliente associado.
        
    - Máximo 1 (Um): Um pedido só pode pertencer a um cliente.