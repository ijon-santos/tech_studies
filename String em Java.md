
Enquanto a `String` é uma **Classe**, o `int` é um **Tipo Primitivo**.

Aqui estão as três grandes diferenças entre eles:

### 1. Onde moram na memória

- **`int` (Primitivo):** O valor (como o número `10`) é guardado diretamente em uma área da memória chamada **[[Stack]]** (Pilha). É muito rápido de acessar porque o computador já sabe exatamente quanto espaço ele ocupa (32 bits).
    
- **`String` (Classe):** A variável guarda apenas um "endereço" (uma referência). O texto real fica em outra área chamada **Heap**. É como se o `int` fosse o dinheiro no seu bolso e a `String` fosse um mapa para um tesouro.
    

### 2. O que conseguem fazer

- **`int`:** Só guarda o número. Você não consegue digitar `int x = 10; x.algumaCoisa()`. Ele não tem métodos.
    
- **`String`:** Como é uma classe, ela vem "recheada" de funções. Você pode fazer `texto.length()`, `texto.toUpperCase()` ou `texto.contains("A")`.
    

### 3. Valor Padrão

- **`int`:** Se você não der um valor, o padrão é `0`.
    
- **`String`:** Se você não der um valor (e ela for um atributo de classe), o padrão é `null` (ou seja, ela aponta para lugar nenhum).
    

---

### E se eu precisar que o `int` se comporte como uma Classe?

O Java criou os **Wrappers** (Envelopes). Para cada tipo primitivo, existe uma classe correspondente:

|**Tipo Primitivo**|**Classe Wrapper**|
|---|---|
|`int`|`Integer`|
|`double`|`Double`|
|`boolean`|`Boolean`|
|`char`|`Character`|

**Por que isso existe?** Porque algumas ferramentas do Java (como as `Lists`) só aceitam objetos. Você não pode criar uma lista de `int`, mas pode criar uma `List<Integer>`.

> **Curiosidade de ADS:** O Java faz o **[[Autoboxing]]**, que é transformar um `int` em `Integer` automaticamente quando você precisa, para facilitar sua vida.