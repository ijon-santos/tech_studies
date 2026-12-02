Codd era um cientista da computação britânico que trabalhava na [[IBM]]. Suas contribuições mais significativas vieram de sua insatisfação com os modelos de dados predominantes na época (hierárquico e de rede), que eram complexos e difíceis de consultar.

### 1. O [[Modelo Relacional]](A Invenção)

Em 1970, Codd publicou seu artigo seminal, **"A Relational Model of Data for Large Shared Data Banks"**. Neste trabalho, ele propôs:

- **Tabelas (Relações):** Organizar dados em estruturas simples e bidimensionais de linhas e colunas.
    
- **Teoria Matemática:** Utilizar a teoria dos conjuntos e a lógica de predicados para garantir a consistência e a coerência do modelo. Isso possibilitou a criação de linguagens de consulta poderosas e matematicamente sólidas, como o SQL.
    
- **Independência de Dados:** Separar a visão lógica dos dados (o que o usuário vê) da visão física (como os dados são armazenados).
    

### 2. [[Normalização de Dados]] (A Integridade)

Codd também foi o inventor das regras de **Normalização de Dados**, um processo sistemático para reduzir a redundância e eliminar anomalias de manipulação.

- **Formas Normais Iniciais:** Ele definiu as três primeiras formas normais (**1FN, 2FN e 3FN**).
    
- **Forma Normal de Boyce-Codd (BCNF):** Em 1974, Codd e Raymond F. Boyce definiram esta forma normal mais rigorosa, que é o padrão ouro para a modelagem de bancos de dados livres de redundância.
    

### 3. As 12 Regras de Codd (O Padrão)

Para definir o que constitui um verdadeiro sistema de gerenciamento de banco de dados relacional (RDBMS), Codd estabeleceu um conjunto de **12 regras** (embora frequentemente citadas como 12, há 13 ao incluir a regra zero). Estas regras definem os requisitos para a integridade, manipulação e uso de catálogos de metadados de um sistema relacional.

## 🏆 Legado

O Modelo Relacional de Codd transformou a indústria, provando que era possível ter um sistema de dados que fosse ao mesmo tempo **eficiente** (para o computador) e **intuitivo** (para o usuário e o programador). O sucesso da linguagem **SQL**, derivada diretamente da sua teoria (Álgebra Relacional), é a prova mais duradoura do impacto de seu trabalho.