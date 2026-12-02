[[Normalização de Dados]]
[[Regras de Dependência Funcional (DFs)]]
[[Teoria das Dependências Funcionais]]
## O Requisito da Primeira Forma Normal (1FN)

A 1FN é a regra básica do Modelo Relacional, e ela exige duas coisas:

1. **Eliminação de Grupos de Repetição:** Não pode haver repetição de colunas ou linhas para o mesmo registro.
    
2. **Atomicidade dos Atributos:** Cada coluna de uma tabela deve conter apenas um **valor atômico**, ou seja, um valor que não pode ser subdividido em partes significativas dentro do contexto do sistema.
    

### Exemplo de Não Atomicidade (Viola 1FN):

|ID_Cliente|Endereço_Completo|
|---|---|
|101|"Rua A, 123, Centro, São Paulo"|

**Violação:** O atributo `Endereço_Completo` não é atômico, pois o sistema _precisa_ operar com as partes (`Rua`, `Número`, `Cidade`). Se o sistema precisar fazer uma busca por `Cidade`, ele terá dificuldade.

### Correção (Satisfaz 1FN):

|ID_Cliente|Rua|Número|Cidade|
|---|---|---|---|
|101|Rua A|123|São Paulo|

## 2. As Nuances e Exceções na Prática

Embora a teoria seja clara (sim, todos devem ser atômicos), a prática introduz flexibilidade:

### A. Atributos Compostos (No Design)

No **Modelo Conceitual (MER)**, é comum modelar atributos como `Nome_Completo` ou `Endereço` como **compostos**. Isso é semanticamente correto para a fase de design. Contudo, ao migrar para o **Modelo Lógico**, esses atributos **devem ser desmembrados** em seus componentes atômicos (como `Primeiro_Nome`, `Sobrenome`, `Rua`, `CEP`) para satisfazer a 1FN.

### B. Otimização (Desnormalização)

Em Engenharia de Dados, é comum a **desnormalização** para otimizar a velocidade de consulta (sacrificando um pouco a atomicidade ou a 3FN).

- **Exemplo:** Armazenar o `Nome_Completo` do `Cliente` em uma tabela de `Pedidos` (onde o nome é um atributo derivado e redundante, violando a 3FN), para que não seja necessário fazer um `JOIN` toda vez que o nome for consultado. **Nesse caso, a atomicidade do `Nome_Completo` é mantida, mas a normalização é violada.**
    

### C. Bancos de Dados NoSQL (Documento)

Em modelos de dados **NoSQL (Documento)**, a regra da atomicidade é frequentemente flexibilizada em favor da desnormalização e da representação natural dos dados:

- **Exemplo:** Um documento JSON no MongoDB pode incluir uma _lista_ de `telefones` ou um objeto aninhado `endereço`. **Isso viola a 1FN** (os telefones são multivalorados, o endereço não é atômico na raiz), mas é feito para **melhorar a performance de leitura** (o documento completo é recuperado em uma única operação) e simplificar o código da aplicação.
    

---

### Conclusão

|Contexto|Resposta|Implicação|
|---|---|---|
|**Modelo Relacional Puro (Teoria)**|**Sim, obrigatoriamente.**|A atomicidade é um requisito da 1ª Forma Normal, crucial para a integridade.|
|**Modelagem Conceitual (MER)**|**Não necessariamente no diagrama.**|Atributos podem ser compostos ou multivalorados, mas **devem ser resolvidos/desmembrados** antes da implementação.|
|**Modelos NoSQL (Prática)**|**Não, é flexível.**|A regra é frequentemente quebrada (sacrificando 1FN) para otimizar o acesso, mas o Engenheiro de Dados deve entender o _risco_ dessa decisão.|