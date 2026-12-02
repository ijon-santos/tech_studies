Se [[Ole-Johan Dahl]] e [[Kristen Nygaard]] inventaram as ferramentas da Orientação a Objetos ([[Programação Orientada a Objetos]]), **Alan Kay** foi o filósofo e o arquiteto que deu a ela um propósito, um nome e uma visão de futuro que moldou a computação pessoal moderna.

Ele é famoso por dizer: _"A melhor maneira de prever o futuro é inventá-lo."_ — e ele fez exatamente isso no **[[Xerox PARC]]** nos anos 70.

---

### 1. O Pai do Termo "Object-Oriented"

Alan Kay foi quem cunhou o termo **"[[Programação Orientada a Objetos]]"**. Para ele, a inspiração não vinha da matemática pura, mas da **Biologia**.

- **A Célula como Modelo:** Kay imaginava cada objeto como uma célula biológica. Elas são independentes, possuem seu próprio "DNA" (dados) e se comunicam com outras células enviando sinais (mensagens).
    
- **O Foco na Mensagem:** No Java, dizemos que "chamamos um método". Para Alan Kay, o correto é dizer que **"enviamos uma mensagem"** a um objeto. O objeto decide como responder a essa mensagem, garantindo o **Encapsulamento** total.

### 2. [[Smalltalk]]: A Pureza da [[Programação Orientada a Objetos]]

No Xerox PARC, Kay liderou a criação da linguagem **Smalltalk**. Diferente do Java (que mistura tipos primitivos como `int` com objetos), no Smalltalk **tudo é um objeto**.

- Até mesmo o número `5` é um objeto que pode receber mensagens.
- O Smalltalk introduziu o conceito de **Ambiente de Desenvolvimento Integrado ([[IDE]])** gráfico, onde você podia alterar o código enquanto o programa estava rodando.
---

### 3. O Dynabook: O "Avô" do iPad

O impacto de Alan Kay vai além do código. Em 1968, ele projetou o **[[Dynabook]]**, um conceito de um computador portátil, fino, com tela sensível ao toque e teclado, voltado para a educação de crianças.

- **Visão:** Ele acreditava que o computador deveria ser um "metameio" — uma ferramenta que permitisse às pessoas criar suas próprias ferramentas.
- **Legado:** O Dynabook inspirou diretamente a criação do **Star** (da Xerox), do **Lisa** e do **Macintosh** (da Apple) e, décadas depois, os tablets modernos.

### 4. A Interface Gráfica ([[GUI]])

Alan Kay e sua equipe no Learning Research Group foram os pioneiros da interface que você usa hoje:

- **Janelas Sobrepostas:** A ideia de ter várias tarefas em "quadrados" na tela.
- **Ícones e Menus:** Transformar comandos complexos em metáforas visuais.
- **O Mouse:** Popularizado como a ferramenta principal de interação.

---

### Comparativo: A POO de Alan Kay vs. A POO de Mercado (Java/C++)

|**Conceito**|**Visão de Alan Kay (Smalltalk)**|**Visão de Mercado (Java/C++)**|
|---|---|---|
|**Foco Principal**|Troca de Mensagens e Comunicação.|Estruturas de Dados e Classes.|
|**Tipagem**|Dinâmica e Flexível (Late Binding).|Estática e Rígida (Early Binding).|
|**Ambiente**|O sistema é o código (Live Coding).|Compilação e Execução separadas.|
|**Objetivo**|Simular sistemas orgânicos vivos.|Organizar código e ganhar performance.|



## Obras posteriores

Dês do começo da década de 1990, Kay tem trabalhado na linguagem de programação [[Squeak]], um ambiente opensource  baseado em Smalltalk que pode ser visto como uma continuação lógica do conceito do Dynabook.

Ele também esteve envolvido no projeto One Laptop Per Child, que usa [Smalltalk], Squeak, e o conceito de computador para aprendizado.

---

### Conclusão

Alan Kay recebeu o **[[Prêmio Turing]] em 2003** por suas contribuições fundamentais à POO e à computação pessoal. Ele costuma criticar as linguagens modernas (como Java e C++), dizendo que elas focaram demais na "[[taxonomia]]" (hierarquia de classes) e esqueceram a parte mais importante: a **comunicação elegante entre objetos independentes**.