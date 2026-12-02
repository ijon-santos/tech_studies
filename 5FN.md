A **Quinta Forma Normal (5FN)**, também conhecida como **Forma Normal de Projeção-Junção**, é o ponto mais alto da normalização.

Ela lida com os tipos de redundância mais sutis e complexos que nem mesmo a 4FN consegue resolver, geralmente envolvendo o relacionamento de **três ou mais entidades**.

# 5️⃣ Quinta Forma Normal (5FN): Dependências de Junção

A **Quinta Forma Normal (5FN)**, também chamada de **Forma Normal de Projeção-Junção (PJ/NF)**, é a forma normal mais avançada na prática. Ela lida com a redundância que não pode ser eliminada pela decomposição em duas tabelas, mas que requer a decomposição em **três ou mais tabelas menores**.

## I. A Regra Fundamental

Uma tabela está na 5FN se, e somente se, estiver na **4FN** e **não contiver nenhuma Dependência de Junção não-trivial que não seja implicada pelas Chaves Candidatas da tabela**.

### O Problema: Dependência de Junção (JD)

A 5FN é violada por uma **Dependência de Junção (JD)** que não é coberta pelas DFs (Dependências Funcionais) ou DMs (Dependências Multivaloradas).

- **Definição:** Uma tabela ($R$) tem uma Dependência de Junção se for possível decompor $R$ em múltiplas tabelas menores ($R_1, R_2, R_3, \dots$) e, em seguida, **unir todas essas tabelas usando o `NATURAL JOIN` para reconstruir $R$ sem perda de informações ou criação de tuplas espúrias (falsas)**.
    
- **Consequência:** Se uma decomposição em múltiplas tabelas é possível, mas não é feita, a tabela original contém uma redundância implícita de regras de negócio.
    

## II. Exemplo Prático de Violação e Resolução

O cenário mais comum para a 5FN é o das **Regras Mútuas de Negócio**, onde a validade de uma combinação de três fatores não pode ser inferida a partir da validade dos pares.

Considere a tabela `FORNECEDOR_PECA_PROJETO` com a seguinte estrutura:

$$\text{FPP} (\underline{\text{Fornecedor}}, \underline{\text{Peca}}, \underline{\text{Projeto}})$$

- **Chave Primária Composta (PK):** $\{\text{Fornecedor}, \text{Peca}, \text{Projeto}\}$
    
- **Regras de Negócio (Relações:**
    
    1. Um Fornecedor fornece uma Peça.
        
    2. Uma Peça é usada em um Projeto.
        
    3. Um Fornecedor fornece Peças para um Projeto.
        

### Regra de Negócio Específica (Dependência de Junção):

Assuma que o negócio tem as seguintes regras de restrição:

- **R1:** Se um **Fornecedor** fornece uma certa **Peça**,
    
- **R2:** E essa **Peça** é usada em um certo **Projeto**,
    
- **R3:** E esse **Fornecedor** está qualificado a trabalhar no **Projeto**,
    
- **ENTÃO:** O **Fornecedor** deve fornecer **aquela Peça** para **aquele Projeto**.
    

Se a tabela original satisfaz estas três regras de decomposição, mas o seu esquema não as isola, ele viola a 5FN.

### A Violação e a Redundância (Informação Implícita):

Se a tabela **FPP** for decomposta em:

1. **FORNECEDOR_PECA** ($\underline{\text{Fornecedor}}, \underline{\text{Peca}}$)
    
2. **PECA_PROJETO** ($\underline{\text{Peca}}, \underline{\text{Projeto}}$)
    
3. **FORNECEDOR_PROJETO** ($\underline{\text{Fornecedor}}, \underline{\text{Projeto}}$)
    

E se o `NATURAL JOIN` dessas três tabelas for **equivalente** à tabela `FPP` original (sem tuplas espúrias), então a tabela original **viola a 5FN**. A redundância ocorre porque os fatos que definem a regra tripla (R1, R2, R3) estão misturados.

### Resolução (Decomposição em 5FN)

A solução da 5FN é **decompor** a tabela em suas três projeções (as três regras de negócio de pares) e usar as três tabelas em conjunto:

1. $$\text{Forn_Peca} (\underline{\text{Fornecedor}}, \underline{\text{Peca}})$$
2. $$\text{Peca_Proj} (\underline{\text{Peca}}, \underline{\text{Projeto}})$$
3. $$\text{Forn_Proj} (\underline{\text{Fornecedor}}, \underline{\text{Projeto}})$$

Ao invés de ter redundância, a regra é inferida quando o usuário faz um `JOIN` das três tabelas.

## III. Implicações da 5FN

A 5FN é raramente aplicada em projetos práticos por dois motivos:

1. **Raridade da Anomalia:** A maioria das tabelas que violam a 5FN já foram resolvidas pela 4FN, ou a dependência de junção é triviais.
    
2. **Complexidade:** A decomposição em 5FN frequentemente leva a muitas tabelas pequenas e a consultas de junção extremamente complexas (muitos `JOINs`), o que prejudica a performance de leitura.
    

Para um profissional de dados, a 5FN é mais um **conceito teórico** para garantir a **perfeita integridade estrutural** de um modelo, mas a maioria dos sistemas transacionais atinge a **3FN** ou **BCNF** e para por aí.