## Parameterized Constructor

No contexto de [[Programação Orientada a Objetos]]  , um **parameterized constructor** é:

> **um construtor que recebe parâmetros para inicializar os atributos do objeto no momento da criação.**

Diferente do **default constructor**, ele permite criar objetos **já configurados com valores específicos**.

---

# 1️⃣ Definição formal

Um **parameterized constructor**:

1 recebe argumentos  
2 inicializa atributos da classe  
3 cria objetos com estados específicos

---

# 2️⃣ Exemplo em Java

class Person {  
  
    String name;  
    int age;  
  
    Person(String name, int age) {  
        this.name = name;  
        this.age = age;  
    }  
  
}

Criando objetos:

Person p1 = new Person("Ana", 30);  
Person p2 = new Person("Carlos", 40);

Resultado:

p1 → name = Ana, age = 30  
p2 → name = Carlos, age = 40

Cada objeto nasce **com valores diferentes**.

---

# 3️⃣ Papel do `this`

No construtor:

this.name = name;

Significa:

atributo da classe ← valor recebido no parâmetro

Sem `this`, haveria ambiguidade entre **atributo** e **parâmetro**.

---

# 4️⃣ Comparação com Default Constructor

|Característica|Default Constructor|Parameterized Constructor|
|---|---|---|
|Parâmetros|não possui|possui|
|Inicialização|valores padrão|valores fornecidos|
|Flexibilidade|baixa|alta|

Exemplo:

Person p = new Person();

vs

Person p = new Person("Ana", 30);

---

# 5️⃣ Vantagem arquitetural

O **parameterized constructor** permite:

garantir que o objeto seja criado em estado válido

Exemplo:

class BankAccount {  
  
    double balance;  
  
    BankAccount(double initialBalance) {  
        balance = initialBalance;  
    }  
  
}

Assim o objeto **sempre começa com saldo definido**.

---

# 6️⃣ Fluxo de execução

Quando executamos:

new Person("Ana", 30);

Processo interno:

1 memória é alocada  
2 parâmetros são recebidos  
3 construtor executa  
4 atributos são inicializados  
5 objeto é retornado

Esse processo é gerenciado pela Java Virtual Machine.

---

# 7️⃣ Múltiplos construtores (Overloading)

Uma classe pode ter vários construtores.

class Car {  
  
    String model;  
    int year;  
  
    Car() {  
    }  
  
    Car(String model) {  
        this.model = model;  
    }  
  
    Car(String model, int year) {  
        this.model = model;  
        this.year = year;  
    }  
  
}

Isso é chamado de **constructor overloading**.

---

# 8️⃣ Exemplo prático real

class Product {  
  
    String name;  
    double price;  
  
    Product(String name, double price) {  
        this.name = name;  
        this.price = price;  
    }  
  
}

Criando produtos:

Product p = new Product("Notebook", 3500.00);

Objeto criado:

name = Notebook  
price = 3500

---

# 9️⃣ Benefício principal

O parameterized constructor permite:

objetos já nascerem completos

Evita cenários ruins como:

Product p = new Product();  
p.name = "Notebook";  
p.price = 3500;

Esse padrão pode gerar **objetos inconsistentes**.

---

# 🔟 Resumo

**Parameterized constructor** é:

um construtor que recebe argumentos para inicializar atributos

Ele permite:

criar objetos já configurados  
garantir estado inicial válido  
aumentar segurança do código

---

💡 Um detalhe avançado importante: em sistemas grandes escritos em Java e frameworks como Spring Boot, construtores parametrizados são muito usados para **[[Dependency Injection]] via constructor**, que é considerada a **forma mais segura de injeção de dependência**.