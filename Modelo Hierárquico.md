O Modelo Hierárquico é um dos primeiros modelos de dados concebidos (desenvolvido pela IBM na década de 1960 para o seu sistema IMS - Information Management System) e representa a forma mais simples e rígida de organizar os dados.

1. Conceito Central: Estrutura em Árvore

O modelo hierárquico organiza os dados em uma estrutura que se assemelha a uma árvore invertida (ou um conjunto de árvores, formando uma "floresta"), baseada em relacionamentos Pai-Filho.

- Registros (Records): A unidade básica de dados (equivalente a uma entidade).
- Nós (Nodes): Cada registro representa um nó na árvore.
- Relacionamento Rígido Pai-Filho: O princípio central é a regra "um-para-muitos (1:N)":

- Cada registro filho pode ter apenas um único Pai.
- Um registro Pai pode ter zero ou mais registros filhos.

- Nó Raiz (Root Node): É o nó no nível mais alto da hierarquia, que não possui pai. O acesso aos dados deve sempre começar pela raiz.

2. Características e Implicações

Rigidez Estrutural

A principal característica do modelo é sua rigidez. A estrutura de dados deve ser predefinida e segue estritamente a regra 1:N.

- Dificuldade com M:N: Relacionamentos Muitos-para-Muitos (M:N) não podem ser representados diretamente. Para simular M:N, é necessária a duplicação de dados ou a criação de registros virtuais/ponteiros, o que aumenta a redundância e a complexidade.
- Integridade de Dados Inerente: A integridade referencial é naturalmente imposta: um registro filho só pode existir se estiver ligado ao seu pai. Se o pai for excluído, todos os filhos são excluídos em cascata.

Navegação Procedural

Assim como no modelo de rede (que é uma extensão dele), o acesso e a manipulação dos dados são procedurais.

- Caminhamento da Árvore: Para acessar um registro específico, o sistema deve "navegar" (atravessar) a árvore, começando pela raiz e seguindo a hierarquia Pai-Filho até encontrar o nó desejado.
- Linguagens de Manipulação de Dados (DML) Complexas: O programador precisa saber o caminho exato dentro da estrutura da árvore para escrever consultas eficientes.

3. Vantagens e Desvantagens

|   |   |
|---|---|
|Vantagem|Desvantagem|
|Simplicidade Conceitual|Inflexibilidade Estrutural: A regra de um único pai limita a representação de relacionamentos complexos ou arbitrários (M:N).|
|Recuperação Eficiente|Redundância: Para representar M:N ou quando um nó precisa de mais de um caminho de acesso, o registro deve ser duplicado, gerando inconsistências potenciais.|
|Integridade de Dados Forte|Dificuldade de Consulta (DML): Acesso procedural torna as consultas mais complexas e demoradas de escrever (em contraste com o SQL declarativo).|
|Aplicações Naturais|Independência de Dados Fraca: A estrutura da aplicação fica fortemente acoplada à estrutura da hierarquia do banco de dados.|
|||

4. Uso Atual

Embora o Modelo Hierárquico tenha perdido a dominância para o Modelo Relacional, ele ainda é adequado para domínios de dados que, por natureza, são hierárquicos, como:

- Sistemas de Arquivos de Computador (Diretórios/Pastas $\rightarrow$ Subdiretórios/Arquivos).
- Estruturas Organizacionais (Chefes $\rightarrow$ Subordinados).
- Listas de Materiais (BOM - Bill of Materials) em manufatura, onde um produto principal é composto por subcomponentes.

O SGBD histórico mais famoso que implementou este modelo é o IMS (Information Management System) da IBM, que ainda é usado em grandes corporações por sua estabilidade e performance em cargas de trabalho específicas.