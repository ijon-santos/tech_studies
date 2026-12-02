## Instanciar um [[Objeto]] objeto

Em [[Programação Orientada a Objetos]], **instanciar um objeto** significa:

> **criar uma ocorrência concreta de uma classe na memória do programa.**
> **colocar um objeto na memória RAM e deixá-lo pronto para uso.**

Formalmente:

Classe → modelo (template)  
Objeto → instância concreta criada a partir da classe

Ou seja, a **classe é o projeto** e o **objeto é a execução real desse projeto na memória**.

---

# 1️⃣ Conceito fundamental

Uma classe define:

- [[Atributos (POO)]] (estado)
- [[Métodos]] (comportamento)

Mas **nada existe na memória até que um objeto seja criado**.

Exemplo em Java:

class Car {  
    String model;  
}

Essa classe **apenas define um tipo**.

Para existir um objeto:

Car myCar = new Car();

Agora temos uma **instância real**.

---

# 2️⃣ Estrutura conceitual

Podemos representar assim:

Classe (Blueprint)  
      ↓  
Instanciação  
      ↓  
Objeto na memória

---

# 3️⃣ O que acontece na memória

Quando um objeto é instanciado:

1. a memória é alocada
    
2. os atributos recebem valores iniciais
    
3. o construtor é executado
    
4. uma referência ao objeto é retornada
    

Em termos simplificados:

Heap Memory  
   ↓  
novo objeto criado

Em Java Virtual Machine, objetos normalmente são criados no **heap**.

---

# 4️⃣ Exemplo completo

class Person {  
  
    String name;  
    int age;  
  
}

Instanciação:

Person p = new Person();

Agora existe um objeto:

Objeto Person  
name = null  
age = 0

---

# 5️⃣ Construtor

Durante a instanciação, o **construtor da classe** é executado.

class Person {  
  
    String name;  
  
    Person(String name) {  
        this.name = name;  
    }  
  
}

Instanciação:

Person p = new Person("Ana");

Resultado:

name = "Ana"

---

# 6️⃣ Várias instâncias

Uma classe pode gerar **muitos objetos**.

Person p1 = new Person("Ana");  
Person p2 = new Person("Carlos");  
Person p3 = new Person("Maria");

Todos são **instâncias da mesma classe**.

---

# 7️⃣ Analogia clássica

Classe:

Planta de casa (projeto arquitetônico)

Objeto:

Casa construída a partir do projeto

Várias casas podem existir com o mesmo projeto.

---

# 8️⃣ Referência vs objeto

Em linguagens como Java, a variável guarda **uma referência ao objeto**.

Person p = new Person();

Representação:

p  →  objeto Person na memória

Ou seja:

variável ≠ objeto

A variável apenas **aponta para o objeto**.

---

# 9️⃣ Instanciação em diferentes linguagens

### Java

Car car = new Car();

### Python

car = Car()

### C++

Car car;

ou

Car* car = new Car();

---

# 🔟 Ciclo de vida de um objeto

O ciclo de vida normalmente segue:

1. declaração da classe  
2. instanciação  
3. uso do objeto  
4. destruição (garbage collection ou manual)

Em Java:

destruição automática via Garbage Collector

---

# 11️⃣ Resumo

Instanciar um objeto significa:

criar um objeto real a partir de uma classe

Etapas principais:

classe → instanciação → objeto na memória

Ou de forma ainda mais curta:

Classe = molde  
Objeto = instância do molde