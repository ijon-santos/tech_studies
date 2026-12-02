Um **Atributo** é uma propriedade ou característica que descreve uma Entidade ou, ocasionalmente, um Relacionamento. A classificação dos atributos é fundamental na fase de [[MODELAGEM CONCEITUAL]]  e [[MODELAGEM LÓGICA]]

[[Atributo Determinante]]
## I. Classificação por Estrutura (Composição)

Esta classificação define se o atributo pode ou não ser decomposto em partes menores.

### 1. Atributo Simples (Atômico)

- **Definição:** Não pode ser decomposto em partes menores com significado próprio no contexto do sistema. guarda em si um único valor indivisível. Representa o próprio dado. É a menor unidade de armazenamento.
    
- **Impacto (1ª FN):** Atributos simples são o requisito principal da **[[Primeira Forma Normal (1FN)]]**.
    
- **Exemplos:**
    
    - `CPF`
        
    - `Preço_Unitario`
        
    - `Data_Nascimento`
        

### 2. Atributo Composto

- **Definição:** Pode ser dividido em vários atributos simples, cada um com um significado independente.
    
- **Modelagem:** No MER, ele é representado como um único oval conectado a vários sub-ovais. No Modelo Lógico, ele é **desmembrado** em suas partes componentes (ex: uma coluna para cada parte).
    
- **Exemplos:**
    
    - `Endereço` $\rightarrow$ (`Rua`, `Numero`, `CEP`, `Cidade`)
        
    - `Nome_Completo` $\rightarrow$ (`Primeiro_Nome`, `Sobrenome`)
        

### 3. Atributo Multivalorado

- **Definição:** Um atributo que pode ter **múltiplos valores** para uma única ocorrência da entidade.
    
- **Impacto (1ª FN):** Este tipo de atributo **viola diretamente a 1ª Forma Normal** (1FN) e, portanto, é proibido em modelos relacionais puros.
    
- **Mapeamento:**
    
    1. O atributo multivalorado é **removido** da entidade original.
        
    2. É criada uma **Nova Tabela** (Entidade Associativa) para armazenar os valores.
        
    3. A chave primária dessa nova tabela é composta pela **chave estrangeira** da entidade original + o próprio **atributo multivalorado**.
        
- **Exemplos:**
    
    - `Telefone` (Um cliente tem vários telefones)
        
    - `Habilidade` (Um funcionário tem várias habilidades)
        

---

## II. Classificação por Origem (Valor)

Esta classificação define como o valor do atributo é obtido ou armazenado.

### 1. Atributo Armazenado (Strored)

- **Definição:** O valor é fornecido pelo usuário/sistema e **armazenado fisicamente** no banco de dados.
    
- **Exemplo:** O `Nome` de um cliente, o `Valor` de um pedido.
    

### 2. Atributo Derivado

- **Definição:** O valor **não é armazenado**; ele é **calculado** em tempo real (em _runtime_) a partir do valor de outros atributos armazenados.
    
- **Vantagens:** Reduz a redundância e elimina o risco de inconsistência (se a fonte mudar, o derivado se atualiza automaticamente).
    
- **Desvantagens:** Pode impactar o desempenho se o cálculo for muito complexo e precisar ser feito em muitas linhas.
    
- **Exemplos:**
    
    - `Idade` (Derivada de `Data_Nascimento` e `Data_Atual`).
        
    - `Valor_Total_Pedido` (Derivado da soma dos `Preços` dos itens do pedido).
        

---

## III. Classificação por Identificação (Chaves)

Esta é a classificação mais importante para a integridade de dados.

### 1. Atributo Chave (Identificador)

- **Definição:** Atributo (ou conjunto de atributos) que identifica **unicamente** cada ocorrência da entidade.
    
- **Tipos:**
    
    - **Chave Natural:** Um identificador do mundo real que já existe e é estável (ex: `CPF`, `CNPJ`).
        
    - **Chave Artificial/Substituta (Surrogate Key):** Um identificador gerado pelo sistema (geralmente um inteiro sequencial), sem significado de negócio (ex: `ID_Cliente`).
        
- **Notação (MER):** Sublinhado.
    

### 2. Atributo Não Chave (Descritivo)

- **Definição:** Atributos que apenas fornecem informações sobre a entidade e **não são usados para identificá-la**.
    
- **Impacto (Normalização):** O foco da **Terceira Forma Normal (3FN)** é garantir que todos os atributos não chave sejam dependentes **somente** da chave primária (e não uns dos outros).
    

---

## IV. Classificação por Opcionalidade

Define a regra de preenchimento (Integridade da Entidade).

### 1. Atributo Obrigatório

- **Definição:** O atributo **deve** ter um valor em todas as ocorrências. Não pode ser nulo.
    
- **Mapeamento:** Corresponde à restrição **`NOT NULL`** no Modelo Lógico (SQL).
    
- **Exemplo:** `CPF`, `ID_Cliente`.
    

### 2. Atributo Opcional

- **Definição:** O atributo **pode** ter um valor nulo (`NULL`) em algumas ocorrências.
    
- **Mapeamento:** Não possui a restrição `NOT NULL` no Modelo Lógico.
    
- **Exemplo:** `Telefone_Celular` (se a empresa não exigir), `Email_Alternativo`.
    

---

### Tabela de Resumo de Impacto

|**Tipo de Atributo**|**Exemplo**|**Impacto na Modelagem Lógica**|
|---|---|---|
|**Multivalorado**|Telefones|**Gera uma nova Tabela** (Entidade Associativa).|
|**Composto**|Endereço|É **desmembrado** em várias colunas simples.|
|**Chave (PK)**|ID_Pedido|Torna-se a **Chave Primária** da tabela.|
|**Obrigatório**|Nome|Restrição **`NOT NULL`** na coluna.|
|**Derivado**|Idade|Não é persistido; é implementado como uma **View** ou **Função**.|

Dominar esta classificação permite criar modelos que são semanticamente corretos, eficientes e que seguem as regras de normalização desde o início.