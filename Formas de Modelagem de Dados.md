A modelagem de dados permite que as informações existentes em um contexto de negócio no mundo real sejam estudadas, representadas e analisadas em algum banco de dados.

A modelagem de dados é um método de análise que, a partir de fatos relevantes a um contexto de negócio, determina a perspectiva dos dados, permitindo organizá-los em estruturas bem definidas e estabelecer regras de dependência entre eles, além de produzir um modelo expresso por uma representação descritiva e gráfica.

[[MODELAGEM CONCEITUAL]]

-  visa entendimento de todos (pessoas de negócio e corpo técnico)
- uma abstração da realidade com o objetivo de conter os dados necessários dentro do contexto de negócio observado que serão persistidos em um banco de dados.
- uma macrodefinição ou descrição de alto nível
- informações que existem no contexto do negócio, com maior foco nos processos.

Técnica:

- Modelo Entidade-Relacionamento ([[MER]]) ou Diagrama Entidade-Relacionamento ([[DER]])


[[MODELAGEM LÓGICA]]

- representa a versão do modelo conceitual de dados, que pode ser apresentada ao SGBD, que também pode ser hierárquico, em rede, relacional ou orientado a objeto.
- reflete as propriedades necessárias para a tradução do modelo conceitual, de maneira que seja possível a descrição dos elementos capazes de serem interpretados por SGBD, tais como o detalhamento dos atributos, as chaves de acesso, a integridade referencial e a normalização.

[[MODELAGEM FÍSICA]] derivado do modelo lógico

- se encontram detalhados os componentes de estrutura física do banco de dados, como tabelas, campos, tipos de valores e índices.
- representa a estrutura para armazenamento físico dos dados, expressando a forma como as informações serão armazenadas fisicamente, em termos computacionais.
- Pode-se ainda representar o modelo externo, isto é, as aplicações ou os sistemas que utilizam o banco dados
- formalismos aplicados ao tipo de banco de dados escolhido são considerados, tais como definição do tipo de dado, do tamanho do campo, regras para manutenção de integridade dos dados, normalização das tabelas, etc.