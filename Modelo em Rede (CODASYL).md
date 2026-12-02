O Modelo de Dados em Rede (CODASYL) é um dos modelos de banco de dados mais antigos e influentes, surgindo após o Modelo Hierárquico e antes da ascensão do Modelo Relacional. Ele foi uma tentativa de padronização, sendo formalizado pelo CODASYL DBTG (Conference on Data Systems Languages Database Task Group) em 1971, sendo frequentemente chamado de Modelo DBTG.

1. Conceito Central: Registros e Sets (Conjuntos)

O modelo de rede é uma coleção de registros (análogos a entidades ou linhas em um banco relacional) conectados por links ou sets.

- Registros (Records): A unidade básica de armazenamento de dados, contendo campos (itens de dados).
- Set (Conjunto): A estrutura que define o relacionamento entre dois tipos de registro, consistindo em:

- Um tipo de registro Proprietário (Owner).
- Um ou mais tipos de registro Membro (Member).

Um set no modelo CODASYL impõe um relacionamento um-para-muitos (1:N). Cada ocorrência do set é definida por uma ocorrência do Proprietário e zero ou mais ocorrências dos Membros. Crucialmente, uma ocorrência de registro Membro só pode pertencer a uma única ocorrência de set (ou seja, ter um único Proprietário) para um determinado tipo de set.

2. Estrutura e Flexibilidade

A grande inovação do modelo de rede em relação ao modelo hierárquico (que impõe uma estrutura de árvore pura, onde cada registro só pode ter um único pai) foi:

- Múltiplos Pais: Um registro Membro pode pertencer a múltiplos sets, o que significa que ele pode ter vários Proprietários em sets diferentes.
- Relacionamentos N:M (Muitos para Muitos): Embora um único set seja 1:N, os relacionamentos M:N podem ser modelados de forma mais natural (em comparação com o hierárquico) usando um registro de Ligação (Dummy/Link Record) e dois sets 1:N que o conectam aos dois registros originais, de forma análoga às tabelas de ligação no modelo relacional.
- Estrutura de Grafo: A estrutura resultante se assemelha a um grafo, permitindo um design mais flexível para representar interconexões complexas do mundo real.

3. Manipulação de Dados: O Paradigma de Navegação

Uma das características mais definidoras do modelo CODASYL é a sua natureza procedimental de acesso aos dados, que contrasta com a natureza declarativa do SQL (Modelo Relacional).

- Acesso Orientado a Registros: As operações de manipulação de dados (consultas, inserções, atualizações) são realizadas um registro de cada vez.
- Navegação (Procedural Navigation): O usuário (ou o programa de aplicação) deve "navegar" explicitamente pela rede usando ponteiros lógicos (os sets). Comandos como FIND eram essenciais para localizar um registro específico.
- Baixa Independência de Dados: O conhecimento da estrutura física e das estratégias de acesso (os sets e a forma como os dados estão ligados) estava profundamente embutido na lógica do programa de aplicação. Se a estrutura do set mudasse, o programa precisava ser reescrito.

4. Legado e Declínio

O Modelo CODASYL foi implementado em sistemas de gerenciamento de banco de dados (SGBDs) muito populares, como o IDMS (Integrated Database Management System), sendo o primeiro modelo de dados a ter uma especificação amplamente aceita.

No entanto, sua complexidade de design e a dificuldade de programação (devido à navegação procedural) levaram ao seu declínio após a introdução do Modelo Relacional por E.F. Codd. O Modelo Relacional, com sua estrutura simples baseada em tabelas e sua linguagem declarativa (SQL), ofereceu uma independência de dados muito superior e facilidade de uso, o que o tornou o padrão dominante na indústria.