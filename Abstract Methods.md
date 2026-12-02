## Abstract Methods

Em [[Programação Orientada a Objetos]] , um **abstract method** é:

> **um método declarado sem implementação, que deve obrigatoriamente ser implementado por subclasses.**

Ou seja:

a classe define "o que deve ser feito"  
a subclasse define "como será feito"

---

# 1️⃣ Definição formal

Um **abstract method** possui as seguintes características:

não possui corpo  
define apenas a assinatura  
deve ser implementado por subclasses

---

# 2️⃣ Exemplo em Java

abstract class Animal {  
  
    abstract void makeSound();  
  
}

Observe:

não existe implementação

---

# 3️⃣ Implementação na subclasse

class Dog extends Animal {  
  
    void makeSound() {  
        System.out.println("Bark");  
    }  
  
}

Outra subclasse:

class Cat extends Animal {  
  
    void makeSound() {  
        System.out.println("Meow");  
    }  
  
}

---

# 4️⃣ Uso

Animal a1 = new Dog();  
Animal a2 = new Cat();  
  
a1.makeSound();  
a2.makeSound();

Saída:

Bark  
Meow

Isso é um exemplo clássico de **polimorfismo**.

---

# 5️⃣ Estrutura conceitual

Classe abstrata:

Animal  
------  
makeSound() ← abstract

Subclasses:

Dog  
------  
makeSound() → "Bark"  
  
Cat  
------  
makeSound() → "Meow"

---

# 6️⃣ Regras importantes

Em Java:

### 1️⃣ Abstract methods só podem existir em:

abstract classes

---

### 2️⃣ Classes abstratas não podem ser instanciadas

Isso gera erro:

Animal a = new Animal();

---

### 3️⃣ Subclasses devem implementar os métodos abstratos

Se não implementarem, também devem ser declaradas **abstract**.

---

# 7️⃣ Sintaxe geral

abstract class ClassName {  
  
    abstract returnType methodName(parameters);  
  
}

Exemplo:

abstract double calculateArea();

---

# 8️⃣ Diferença entre método abstrato e método normal

|Característica|Método normal|Método abstrato|
|---|---|---|
|Tem implementação|sim|não|
|Pode ser executado diretamente|sim|não|
|Precisa de subclasse|não|sim|

---

# 9️⃣ Uso na arquitetura de software

Abstract methods são usados para:

definir contratos  
forçar implementação específica  
permitir polimorfismo

Eles são muito comuns em:

- frameworks
    
- APIs
    
- bibliotecas
    

Exemplo: vários componentes do  
Spring Framework usam esse conceito.

---

# 🔟 Resumo

**Abstract method** é:

um método sem implementação

Ele:

define um comportamento obrigatório  
que subclasses precisam implementar

Fluxo:

Classe Abstrata  
       ↓  
Método abstrato  
       ↓  
Subclasse implementa

---

💡 Existe um conceito extremamente importante relacionado a métodos abstratos: **interfaces**.

Interfaces são um dos pilares da arquitetura moderna em Java e são usadas massivamente em frameworks como Spring Boot.