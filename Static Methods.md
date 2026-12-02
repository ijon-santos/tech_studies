## Static Methods

Em  [[Programação Orientada a Objetos]] , um **static method** é:

> **um método que pertence à classe e não a uma instância (objeto).**

Isso significa:

ele pode ser chamado sem criar um objeto

---

# 1️⃣ Definição formal

Um **static method**:

1 pertence à classe  
2 não depende de um objeto  
3 pode ser chamado diretamente pela classe

---

# 2️⃣ Exemplo em Java

class Calculator {  
  
    static int sum(int a, int b) {  
        return a + b;  
    }  
  
}

Chamando o método:

int result = Calculator.sum(3, 4);

Saída:

7

Perceba:

não foi criado objeto

---

# 3️⃣ Comparação com Instance Methods

|Característica|Instance Method|Static Method|
|---|---|---|
|Pertence|objeto|classe|
|Precisa de objeto|sim|não|
|Acessa atributos da instância|sim|não diretamente|

Exemplo:

Instance method:

car.start();

Static method:

Calculator.sum(3,4);

---

# 4️⃣ Exemplo famoso da biblioteca padrão

Classe:

java.lang.Math

Método:

double x = Math.sqrt(25);

Outro exemplo:

int max = Math.max(10,20);

Todos são **static methods**.

---

# 5️⃣ Quando usar Static Methods

Eles são usados quando o método:

não depende do estado de um objeto

Exemplos típicos:

- funções matemáticas
    
- utilidades
    
- conversões
    
- validações
    

---

# 6️⃣ Exemplo prático

class Temperature {  
  
    static double celsiusToFahrenheit(double c) {  
        return (c * 9/5) + 32;  
    }  
  
}

Uso:

double f = Temperature.celsiusToFahrenheit(30);

Resultado:

86

---

# 7️⃣ Onde os Static Methods ficam na memória

Quando a aplicação roda na  
Java Virtual Machine:

classe carregada  
↓  
métodos static ficam associados à classe  
↓  
não precisam de objeto

Já **instance methods** precisam de objetos no **heap**.

---

# 8️⃣ Limitações dos Static Methods

Static methods **não podem acessar diretamente**:

instance variables  
instance methods

Exemplo inválido:

class Person {  
  
    String name;  
  
    static void printName() {  
        System.out.println(name); // erro  
    }  
  
}

Porque `name` pertence ao **objeto**, não à classe.

---

# 9️⃣ Exemplo correto

class Person {  
  
    String name;  
  
    static void printPerson(Person p) {  
        System.out.println(p.name);  
    }  
  
}

Uso:

Person p = new Person();  
p.name = "Ana";  
  
Person.printPerson(p);

---

# 🔟 Casos muito comuns

Static methods aparecem muito em:

- utility classes
    
- helper classes
    
- factory methods
    
- bibliotecas padrão
    

Exemplo famoso:

Integer.parseInt("123");

Classe:

java.lang.Integer

---

# 11️⃣ Resumo

**Static method** é:

um método que pertence à classe

Características:

não precisa de objeto  
é chamado pela classe  
não acessa estado de instância diretamente

Estrutura:

Classe.metodo()

---

💡 Existe um conceito muito importante ligado a static methods chamado **static context**, que explica **por que `this` não pode ser usado dentro de métodos static** em Java. Isso é algo que aparece bastante em entrevistas e certificações Java.