## Instance Methods

Em [[Programação Orientada a Objetos]] , um **instance method** é:

> **um método que pertence a uma instância (objeto) específica de uma classe.**

Ou seja:

ele só pode ser executado através de um objeto

---

# 1️⃣ Definição formal

Um **instance method**:

1 pertence ao objeto  
2 pode acessar atributos da instância  
3 pode modificar o estado do objeto

---

# 2️⃣ Exemplo simples em Java

class Person {  
  
    String name;  
  
    void sayHello() {  
        System.out.println("Hello " + name);  
    }  
  
}

Criando objeto:

Person p = new Person();  
p.name = "Ana";  
  
p.sayHello();

Saída:

Hello Ana

---

# 3️⃣ Por que se chama "instance method"

Porque ele pertence à **instância da classe**.

Representação:

Classe Person  
     ↓  
Objeto p  
     ↓  
p.sayHello()

Cada objeto pode executar o método **com seus próprios dados**.

---

# 4️⃣ Exemplo com múltiplos objetos

class Dog {  
  
    String name;  
  
    void bark() {  
        System.out.println(name + " is barking");  
    }  
  
}

Uso:

Dog d1 = new Dog();  
d1.name = "Rex";  
  
Dog d2 = new Dog();  
d2.name = "Bolt";  
  
d1.bark();  
d2.bark();

Saída:

Rex is barking  
Bolt is barking

Mesmo método, **objetos diferentes**.

---

# 5️⃣ Como funciona internamente

Quando executamos:

p.sayHello();

Fluxo interno na  
Java Virtual Machine:

1 referência do objeto é passada  
2 método é localizado na classe  
3 o objeto atual é associado ao "this"  
4 código executa usando dados da instância

---

# 6️⃣ O papel do `this`

Dentro de um instance method existe implicitamente:

this

`this` significa:

referência ao objeto atual

Exemplo:

void setName(String name) {  
    this.name = name;  
}

---

# 7️⃣ Comparação com Static Methods

|Característica|Instance Method|Static Method|
|---|---|---|
|Pertence|objeto|classe|
|Precisa de objeto|sim|não|
|Acessa atributos da instância|sim|não diretamente|

Exemplo:

Instance method:

car.start();

Static method:

Math.sqrt(25);

Classe usada:

java.lang.Math

---

# 8️⃣ Representação conceitual

Classe:

Car  
-------  
speed  
fuel  
-------  
start()  
accelerate()  
brake()

Objeto:

Car myCar

Chamando métodos:

myCar.start()  
myCar.accelerate()

---

# 9️⃣ Uso típico em sistemas

Instance methods são usados para:

manipular dados do objeto  
executar comportamentos específicos  
alterar estado interno

Exemplo real:

class BankAccount {  
  
    double balance;  
  
    void deposit(double value) {  
        balance += value;  
    }  
  
    void withdraw(double value) {  
        balance -= value;  
    }  
  
}

---

# 🔟 Resumo

**Instance method** é:

um método que pertence a um objeto específico

Ele:

usa atributos da instância  
modifica o estado do objeto  
é chamado através do objeto

Estrutura de chamada:

objeto.metodo()

---

💡 Existe um conceito muito importante ligado a instance methods chamado **method dispatch**, que explica **como a JVM decide qual método executar em herança e polimorfismo**. Esse é um dos mecanismos mais fundamentais da Java.