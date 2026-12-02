A **Programação Orientada a Objetos (POO)** não surgiu de um estalo único de genialidade, mas sim como uma resposta à crescente complexidade dos softwares nas décadas de 60 e 70. Antes dela, a programação era majoritariamente **procedural** (uma sequência de instruções e funções), o que tornava sistemas grandes muito difíceis de manter.

Para entender a origem da POO, precisamos olhar para três pilares históricos:

---
### 1. O Ponto de Partida: Simula 67

A semente da POO foi plantada na Noruega, no _[[Norwegian Computing Center]]_. Os pesquisadores **[[Ole-Johan Dahl]]** e **[[Kristen Nygaard]]** estavam trabalhando em simulações de sistemas complexos (como tráfego de navios).

Eles perceberam que era muito mais fácil programar se pudessem criar "modelos" digitais das coisas do mundo real.

- **A Inovação:** Eles introduziram os conceitos de **Classes** e **Objetos**.
- **A Lógica:** Se você está simulando um navio, em vez de ter variáveis soltas para peso, velocidade e rota, você cria um "Objeto Navio" que agrupa esses dados e os comportamentos (métodos) dele.

O **[[Simula]]** teve dois marcos principais de lançamento, mas o ano que definiu a Programação Orientada a Objetos como a conhecemos é **1967**.

Aqui está a linha do tempo exata:

- **1962 (Simula I):** Foi a primeira versão, desenvolvida por Ole-Johan Dahl e Kristen Nygaard. Nesta fase, ela era focada estritamente em **simulações de eventos discretos**.
    
- **1967 (Simula 67):** Foi a versão revolucionária. Foi neste ano que os pesquisadores introduziram formalmente os conceitos de **objetos, classes, herança e subclasses**.
    

### Por que 1967 é o "Ano Zero" da POO?

Embora o termo "Orientação a Objetos" só tenha sido cunhado por [[Alan Kay]] alguns anos depois (por volta de 1970), o Simula 67 já entregava a estrutura técnica para isso.

Antes dele, se você quisesse criar dois "clientes" em um programa, você teria que criar variáveis duplicadas para cada um. Com o Simula 67, você criava uma única `Class Cliente` e gerava quantas instâncias (objetos) precisasse.

---

### Curiosidade Histórica

O Simula 67 foi tão influente que:

1. **[[Bjarne Stroustrup]]** usou o Simula 67 para sua tese de doutorado e ficou tão impressionado com a organização das classes (mas frustrado com a lentidão da linguagem na época) que decidiu criar o **[[C++]]** para unir o poder das classes do Simula com a velocidade do C.
    
2. **[[James Gosling]]**, ao criar o **[[Java]]** nos anos 90, também bebeu diretamente da fonte das regras de herança estabelecidas lá em 1967.
---

### 2. O Batismo e a Maturidade: Smalltalk e Alan Kay

Embora o Simula tenha inventado os conceitos, foi **[[Alan Kay]]** e sua equipe na [[Xerox PARC]] (na década de 70) que deram o nome "Object-Oriented Programming" e criaram a linguagem **[[Smalltalk]]**.

Alan Kay tinha uma visão biológica da computação. Para ele, o software deveria funcionar como um organismo vivo, onde cada "célula" (objeto) é independente e se comunica com as outras através de **mensagens**.

- **O foco original:** Não era apenas organizar código, mas permitir que os objetos fossem caixas pretas protegidas (**Encapsulamento**), onde você não precisa saber como ela funciona por dentro, apenas qual mensagem enviar a ela.
---
### 3. A Explosão Comercial: C++ e Java

A [[Programação Orientada a Objetos]] só se tornou o padrão da indústria quando as linguagens começaram a unir a performance das linguagens antigas com a organização dos objetos.
- **[[C++]] (Anos 80):** [[Bjarne Stroustrup]] criou o "C com Classes". Isso permitiu que programadores C migrassem para objetos sem perder o controle de hardware.
- **[[Java]] (Anos 90):** O Java "evangelizou" a POO. Ao remover ponteiros e simplificar a sintaxe de C++, o Java forçou (quase tudo nele deve estar dentro de uma classe) os desenvolvedores a adotarem o pensamento orientado a objetos em escala global.
---
### Por que a POO venceu? (A motivação técnica)

A origem da POO resolveu o problema da **"Espaguetificação do Código"**. No modelo anterior, qualquer parte do programa podia alterar qualquer variável, gerando bugs imprevisíveis.

|**Antes (Procedural)**|**Depois (POO)**|
|---|---|
|O foco é o **Processo** (O que fazer).|O foco é o **Dado/Entidade** (Quem faz).|
|Variáveis globais perigosas.|Dados protegidos por Encapsulamento.|
|Difícil de reutilizar partes do código.|Reutilização massiva via Herança e Composição.|

---
### Resumo: Os 4 Pilares da Origem

Para que algo seja considerado "Orientado a Objetos" desde sua concepção, ele precisa respeitar o que chamamos de **A-H-E-P**:

1. **Abstração:** Isolar o que é essencial de um objeto.
2. **Herança:** Criar novas classes a partir de existentes.
3. **Encapsulamento:** Esconder os detalhes internos.
4. **Polimorfismo:** Um mesmo comando se comportar de formas diferentes dependendo do objeto.