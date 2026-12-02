A **Stack** (Pilha) é uma das áreas fundamentais da memória RAM que a **[[JVM]]** gerencia durante a execução de um programa [[Java]]. Para quem estuda **ADS**, entender a Stack é entender como o computador organiza a "ordem de execução" das tarefas.

Aqui está um detalhamento técnico de como ela funciona:

### 1. A Estrutura LIFO

A Stack opera sob o princípio **LIFO** (_Last In, First Out_ — o último a entrar é o primeiro a sair).

- Imagine uma pilha de pratos: para pegar o prato que está no fundo, você precisa primeiro remover todos os que foram colocados por cima.
    
- Cada vez que um método é chamado, um novo "bloco" (chamado de **Stack Frame**) é empilhado no topo.
    
- Quando o método termina, esse bloco é descartado imediatamente, liberando espaço.
    

### 2. O que é armazenado na Stack?

A Stack é focada em dados temporários e de acesso ultra-rápido:

- **Variáveis Primitivas**: Valores como `int`, `double` e `boolean` são guardados diretamente aqui.
    
- **Referências de Objetos**: No caso de uma `String` ou qualquer objeto, a Stack guarda apenas o "ponteiro" (o endereço de memória) que indica onde o objeto real está na **[[Heap]]**.
    
- **Controle de Execução**: Ela armazena o estado do método (quais variáveis estão ativas e em qual linha o código parou para esperar a execução de outro método).
    

### 3. Características Principais

- **Velocidade**: É muito <span style="background:#fff88f">mais rápida</span> que a Heap porque a alocação de memória é automática e segue uma ordem rígida.
    
- **Escopo**: Os dados na Stack <span style="background:#fff88f">só existem enquanto o método está sendo executado</span>. Assim que o método chega ao fim, tudo o que estava naquele frame desaparece.
    
- **Isolamento por Thread**: Em Java, cada **[[Thread]]** (fluxo de execução) possui sua própria Stack exclusiva. Isso garante que as variáveis locais de um usuário não se misturem com as de outro em um servidor, por exemplo.
    

### 4. O erro clássico: [[StackOverflowError]]

Você já deve ter ouvido o nome do famoso site de dúvidas, mas o erro real ocorre quando a Stack fica cheia.

- **Causa comum**: Uma **recursividade infinita** (um método que chama a si mesmo sem parar).
    
- **O que acontece**: A JVM continua empilhando blocos (frames) até que a memória reservada para a Stack acaba, travando o programa.
    

---

### Stack vs. Heap: O resumo para ADS

|**Característica**|**Stack (Pilha)**|**Heap (Monte)**|
|---|---|---|
|**O que guarda**|Primitivos e referências.|Objetos reais (ex: Strings, instâncias).|
|**Acesso**|Muito rápido e organizado.|Mais lento e desorganizado.|
|**Ciclo de vida**|Curto (morre com o método).|Longo (depende do Garbage Collector).|
|**Visibilidade**|Privada para cada Thread.|Compartilhada por toda a aplicação.|

Entender isso ajuda a explicar por que o resultado daquela divisão inteira foi guardado de forma tão efêmera na execução do seu teste.