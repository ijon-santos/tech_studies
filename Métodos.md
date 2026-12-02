## Método (Method)

Em [[Programação Orientada a Objetos]] , um **método** é:

> **uma função definida dentro de uma classe que descreve o comportamento dos objetos dessa classe.**

Em termos conceituais:

Classe → define dados e comportamentos  
Objeto → executa esses comportamentos

O **método é o comportamento**.

---

# 1️⃣ Estrutura de um método

Exemplo em Java:

class Calculator {  
  
    int sum(int a, int b) {  
        return a + b;  
    }  
  
}

Estrutura:

tipoRetorno nomeMetodo(parâmetros) {  
    código  
}

Componentes:

|Parte|Função|
|---|---|
|tipo de retorno|valor que o método retorna|
|nome do método|identificador do método|
|parâmetros|dados de entrada|
|corpo|lógica executada|

---

# 2️⃣ Exemplo completo

class Person {  
  
    String name;  
  
    void sayHello() {  
        System.out.println("Hello " + name);  
    }  
  
}

Uso:

Person p = new Person();  
p.name = "Ana";  
  
p.sayHello();

Saída:

Hello Ana

---

# 3️⃣ Métodos representam comportamentos

Exemplo conceitual:

Classe **Car**

Attributes  
---------  
speed  
fuel  
engine  
  
Methods  
-------  
start()  
accelerate()  
brake()  
stop()

Ou seja:

atributos → estado  
métodos → comportamento

---

# 4️⃣ Tipos de métodos

Existem vários tipos importantes.

### 1️⃣ Instance Methods

Pertencem ao objeto.

void drive() {  
    speed += 10;  
}

Chamado assim:

car.drive();

---

### 2️⃣ Static Methods

Pertencem à classe.

Exemplo:

static int sum(int a, int b) {  
    return a + b;  
}

Chamado assim:

Calculator.sum(3,4);

---

### 3️⃣ Getter Methods

Usados para acessar atributos.

String getName() {  
    return name;  
}

---

### 4️⃣ Setter Methods

Usados para modificar atributos.

void setName(String name) {  
    this.name = name;  
}

---

# 5️⃣ Fluxo de execução

Quando um método é chamado:

p.sayHello();

Fluxo interno:

1 objeto recebe a chamada  
2 método é localizado na classe  
3 parâmetros são passados  
4 código do método executa  
5 valor é retornado (se houver)

Esse processo ocorre dentro da  
Java Virtual Machine.

---

# 6️⃣ Diferença entre método e função

|Conceito|Explicação|
|---|---|
|Função|código independente|
|Método|função dentro de uma classe|

Em Java **todas as funções são métodos**.

---

# 7️⃣ Exemplo mais realista

class BankAccount {  
  
    double balance;  
  
    void deposit(double value) {  
        balance += value;  
    }  
  
    void withdraw(double value) {  
        balance -= value;  
    }  
  
}

Uso:

BankAccount acc = new BankAccount();  
  
acc.deposit(100);  
acc.withdraw(40);

Resultado:

balance = 60

---

# 8️⃣ Representação conceitual

Classe  
  
Attributes  
---------  
name  
age  
  
Methods  
-------  
getName()  
setName()  
sayHello()

Objeto:

Person p

Chamando métodos:

p.getName()  
p.sayHello()

---

# 9️⃣ Papel dos métodos na arquitetura

Métodos são responsáveis por:

manipular dados  
executar lógica  
interagir com outros objetos

Sem métodos, objetos seriam apenas **estruturas de dados passivas**.

---

# 🔟 Resumo

**Método** é:

uma função definida dentro de uma classe

Ele representa:

comportamento do objeto

Estrutura:

retorno nomeMetodo(parâmetros)

---

💡 Existe um conceito avançado que diferencia **4 tipos fundamentais de métodos em engenharia de software**:

- [[Instance Methods]]
    
- [[Static Methods]]
    
- [[Abstract Methods]]
    
- [[Final Methods]]
    

Esses quatro são muito importantes para entender **herança e polimorfismo em POO**.