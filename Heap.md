Se a **Stack** é a organização e a velocidade, a **Heap** (Monte) é o grande depósito flexível da memória Java. Enquanto a Stack é focada na execução de métodos, a Heap é onde a "vida" dos seus objetos acontece.

Como você está estudando **ADS**, entender a Heap é fundamental para evitar o consumo excessivo de memória (o famoso _[[Memory Leak]]_).

### 1. O que é armazenado na Heap?

<span style="background:#fff88f">Tudo o que é criado com a palavra-chave **`new`** vai para a Heap.</span>

- **Objetos**: Instâncias de classes que você cria.
    
- **Strings**: Como a `String` é uma classe em Java, o texto real ("Olá") fica na Heap.
    
- **Arrays**: Mesmo que seja um array de tipos primitivos (como `int[]`), ele é tratado como um objeto e mora na Heap.
    

### 2. Características Principais

- **Compartilhamento**: Ao contrário da Stack (que é privada para cada Thread), a Heap é **compartilhada** por toda a aplicação. Qualquer parte do seu código que tenha a "referência" (o endereço) pode acessar um objeto na Heap.
    
- **Tamanho**: É geralmente muito maior que a Stack, mas o acesso aos dados é mais lento devido à sua estrutura complexa.
    
- **Gerenciamento Automático**: Você não precisa apagar objetos manualmente (como se faz em C++). O Java tem o **[[Garbage Collector]]** (Coletor de Lixo), que limpa a Heap periodicamente.
    

### 3. O Ciclo de Vida (O papel do Garbage Collector)

Um objeto nasce na Heap quando você faz `new Objeto()`. Ele permanece lá enquanto houver alguém na **Stack** segurando a referência dele.

- Quando a variável na Stack "morre" (o método acaba), o objeto na Heap fica órfão.
    
- O **Garbage Collector** percebe que ninguém mais consegue chegar até aquele objeto e o remove para liberar espaço.
    

### 4. O erro clássico: [[OutOfMemoryError]]

Se você criar objetos mais rápido do que o Garbage Collector consegue limpar, ou se você guardar referências de objetos que não precisa mais (esquecê-los em uma lista estática, por exemplo), a Heap lota.

- O programa trava e lança o erro `java.lang.OutOfMemoryError: Java heap space`.
    

---

### Analogia Definitiva: A Mesa de Trabalho

Imagine um escritório de advocacia:

- **A Stack** é a **mente do advogado**: Ele só consegue pensar em uma coisa por vez (LIFO), é muito rápido, mas assim que o caso termina, ele esquece os detalhes para focar no próximo.
    
- **A Heap** é o **arquivo de pastas**: É um lugar grande onde todos os documentos (objetos) ficam guardados. Se o advogado precisa de um dado, ele usa um "código de referência" (referência na Stack) para ir buscar a pasta física no arquivo (Heap).
    

|**Diferença**|**Stack**|**Heap**|
|---|---|---|
|**Ponto Principal**|Ordem e execução.|Armazenamento de dados.|
|**Limpeza**|Automática (imediata).|Via Garbage Collector (periódica).|
|**Falha comum**|`StackOverflow` (muita chamada de método).|`OutOfMemory` (muito objeto criado).|

Faz sentido essa separação entre onde o código "pensa" (Stack) e onde ele "guarda" (Heap)? Como você já trabalhou como _Controller_ no BTG, pense na Heap como o banco de dados principal e a Stack como a memória de trabalho da sua planilha Excel.