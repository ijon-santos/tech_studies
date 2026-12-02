## Final Methods

Em [[Programação Orientada a Objetos]] , um **final method** é:

> **um método que não pode ser sobrescrito (override) por subclasses.**

Ou seja:

a implementação do método é definitiva

---

# 1️⃣ Definição formal

Um **final method** possui estas propriedades:

1 não pode ser sobrescrito  
2 pode ser herdado  
3 mantém comportamento fixo

---

# 2️⃣ Exemplo em Java

class Vehicle {  
  
    final void start() {  
        System.out.println("Vehicle starting");  
    }  
  
}

Subclasse:

class Car extends Vehicle {  
  
    void drive() {  
        System.out.println("Driving");  
    }  
  
}

Uso:

Car c = new Car();  
c.start();

Saída:

Vehicle starting

---

# 3️⃣ Tentativa de sobrescrever

Se tentarmos fazer:

class Car extends Vehicle {  
  
    void start() {  
        System.out.println("Car starting");  
    }  
  
}

Erro de compilação:

cannot override final method

---

# 4️⃣ Relação com herança

Estrutura:

Vehicle  
  |  
  |--- start()  ← final  
  |  
Car

Subclasses:

podem usar o método  
mas não podem alterá-lo

---

# 5️⃣ Para que serve

Final methods são usados para:

proteger comportamento crítico  
evitar alteração indevida  
garantir consistência

Exemplo comum:

- métodos de segurança
    
- métodos de validação
    
- partes essenciais de frameworks
    

---

# 6️⃣ Exemplo prático

class BankAccount {  
  
    final void printAccountType() {  
        System.out.println("Bank Account");  
    }  
  
}

Subclasse:

class SavingsAccount extends BankAccount {  
  
    void calculateInterest() {  
        System.out.println("Interest calculated");  
    }  
  
}

`printAccountType()` nunca pode ser modificado.

---

# 7️⃣ Diferença entre final em métodos, classes e variáveis

|Uso de `final`|Significado|
|---|---|
|final variable|valor não pode mudar|
|final method|não pode ser sobrescrito|
|final class|não pode ser herdada|

Exemplo de classe final:

final class SecurityManager {  
}

---

# 8️⃣ Exemplo famoso da biblioteca padrão

Classe:

java.lang.String

Ela é **final**.

Isso significa:

ninguém pode criar subclasses de String

Isso garante segurança e imutabilidade.

---

# 9️⃣ Fluxo conceitual

Classe base:

Class  
 |  
 |-- final method  
 |  
Subclass

A subclasse:

usa o método  
mas não pode alterá-lo

---

# 🔟 Resumo

**Final method** é:

um método que não pode ser sobrescrito

Ele serve para:

garantir comportamento fixo  
proteger lógica importante  
evitar modificações em subclasses

Sintaxe:

final returnType methodName() {  
    código  
}

---

💡 Existe um conceito muito importante ligado a `final` em Java chamado **immutability**, que é usado para criar objetos completamente imutáveis (como `String`).

Esse conceito é extremamente importante em **concorrência, segurança e arquitetura moderna**.