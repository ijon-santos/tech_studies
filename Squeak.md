O **Squeak** é um descendente direto e ultra-fiel da visão original de [[Alan Kay]]. Ele é uma implementação moderna, de código aberto e altamente portátil do **Smalltalk-80**.

Se você quer entender o que Alan Kay queria dizer com "computação biológica" ou "objetos vivos", o Squeak é o laboratório perfeito para isso.

---

### 1. O que define o Squeak?

Diferente do Java, onde você escreve código em um arquivo, compila e roda, o Squeak é uma **Imagem Viva**.

- **O Sistema é o Objeto:** No Squeak, não há distinção entre o "sistema operacional", a "IDE" e o seu "programa". Tudo o que você vê na tela — botões, janelas, cores, sons — são objetos Smalltalk que podem ser inspecionados e modificados em tempo real enquanto o sistema está rodando.
    
- **Persistência Total:** Quando você salva sua imagem no Squeak, você está salvando o estado exato de todos os objetos na memória. Ao reabrir, tudo volta exatamente como estava, inclusive janelas abertas e variáveis no meio de um cálculo.
    

### 2. A Origem: O Resgate do Espírito Xerox PARC

O Squeak foi criado em 1996 na Apple, por uma equipe que incluía o próprio **Alan Kay**, junto com **Dan Ingalls** e **Ted Kaehler** (membros originais do time do Smalltalk na Xerox).

- **O Objetivo:** Criar uma versão do Smalltalk que fosse livre de licenças comerciais caras e que pudesse rodar em qualquer máquina (Windows, Mac, Linux, e até microcontroladores).
    
- **A Escrita em Si mesmo:** Um detalhe técnico fascinante é que a máquina virtual (VM) do Squeak é escrita em Smalltalk, permitindo que o sistema se auto-compile e evolua dentro de si mesmo.
    

---

### 3. Morphic: A Interface "Maleável"

O Squeak utiliza uma arquitetura de interface gráfica chamada **Morphic**.

- No Morphic, cada elemento visual (um círculo, um texto, um gráfico) é um "Morph".
    
- Você pode clicar com o botão direito em qualquer coisa da interface e abrir um "Menu de Halo" para mudar o tamanho, a rotação ou até abrir o código-fonte daquele componente específico para alterá-lo na hora.
    

### 4. O Legado Pedagógico: De Squeak para o Scratch

Alan Kay sempre focou na educação. O Squeak serviu de base para projetos revolucionários:

- **Etoys:** Um ambiente dentro do Squeak para crianças aprenderem ciência e matemática através da criação de scripts para objetos visuais.
    
- **Scratch:** A primeira versão do Scratch (a linguagem de blocos mais famosa do mundo) foi desenvolvida dentro do Squeak antes de ser migrada para o Flash e depois para o JavaScript.
    

---

### Comparativo: Squeak (Smalltalk) vs. Java

|**Recurso**|**Squeak**|**Java**|
|---|---|---|
|**Estado**|Imagem Viva (Objetos sempre ativos).|Arquivos Estáticos (Compilados e rodados).|
|**Pureza de Objetos**|100% (Até o `if` é uma mensagem enviada a um objeto).|Híbrido (Existem tipos primitivos como `int`).|
|**Modificabilidade**|Você pode mudar o código da VM enquanto ela roda.|O core da JVM é protegido e imutável pelo dev.|
|**Uso Principal**|Pesquisa, Educação, Simulações Complexas.|Sistemas Corporativos, Web e Android.|

### Conclusão

O Squeak não é apenas uma ferramenta de programação; é uma **experiência filosófica**. Ele ensina ao desenvolvedor que o computador não precisa ser uma máquina de "executar arquivos", mas sim um ambiente de experimentação criativa onde as barreiras entre o programador e a máquina desaparecem.