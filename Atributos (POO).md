## Attributes 

Em [[Programação Orientada a Objetos]] , **attributes** são:

> **variáveis definidas dentro de uma classe que armazenam o estado de um objeto.**

Eles representam **as características ou propriedades do objeto**.

---

# 1️⃣ Definição técnica

Um **atributo** é um **campo de dados pertencente a uma classe**.

Quando um objeto é criado, cada atributo recebe um **valor específico**, formando o **estado do objeto**.

Estrutura conceitual:

Objeto  
 ├── atributos (estado)  
 └── métodos (comportamento)

---

# 2️⃣ Exemplo simples

Exemplo em Java:

class Car {  
  
    String model;  
    int year;  
    String color;  
  
}

Aqui temos três **atributos**:

|Atributo|Tipo|Significado|
|---|---|---|
|model|String|modelo do carro|
|year|int|ano|
|color|String|cor|

---

# 3️⃣ Atributos formam o estado do objeto

Quando criamos um objeto:

Car car = new Car();

Podemos atribuir valores:

car.model = "Toyota";  
car.year = 2022;  
car.color = "Red";

Estado do objeto:

model = Toyota  
year = 2022  
color = Red

---

# 4️⃣ Cada objeto tem seus próprios atributos

Se criarmos vários objetos:

Car car1 = new Car();  
Car car2 = new Car();

Eles possuem **atributos independentes**.

car1.model = BMW  
car2.model = Toyota

Mesmo sendo da mesma classe.

---

# 5️⃣ Atributos vs variáveis

Atributos são **variáveis pertencentes à classe**.

Comparação:

|Tipo|Onde existe|
|---|---|
|Variável local|dentro de um método|
|Atributo|dentro da classe|

Exemplo:

class Person {  
  
    String name;   // atributo  
  
    void greet() {  
        String message = "Hello"; // variável local  
    }  
  
}

---

# 6️⃣ Modificadores de acesso

Atributos geralmente usam **modificadores de acesso**.

Exemplo:

class Person {  
  
    private String name;  
    private int age;  
  
}

Aqui usamos `private` para proteger os dados.

Depois acessamos via métodos:

public String getName() {  
    return name;  
}

---

# 7️⃣ Tipos de atributos

Existem dois tipos principais.

### 1️⃣ Instance attributes

Pertencem ao **objeto**.

String name;

Cada objeto tem sua própria cópia.

---

### 2️⃣ Class attributes (static)

Pertencem à **classe**, não ao objeto.

static int numberOfUsers;

Todos os objetos compartilham o mesmo valor.

---

# 8️⃣ Exemplo completo

class Student {  
  
    String name;  
    int age;  
    double grade;  
  
    void study() {  
        System.out.println("Studying...");  
    }  
  
}

Atributos:

name  
age  
grade

Método:

study()

---

# 9️⃣ Representação visual

Classe Student  
----------------  
name  
age  
grade  
----------------  
study()

Objeto criado:

Student object  
name = Ana  
age = 20  
grade = 8.5

---

# 🔟 Resumo

**Attributes** são:

variáveis dentro de uma classe  
que armazenam o estado do objeto

Eles representam:

características  
propriedades  
dados

---

✔ Estrutura básica da POO:

Classe  
 ├── Attributes  
 └── Methods