
## Classe (Class)

Em [[Programação Orientada a Objetos]] , uma **classe** é:

> **um modelo (template ou blueprint) usado para criar objetos.**

Ela define:

- **atributos** (dados)
- **métodos** (comportamentos)

Mas **a classe por si só não executa nada** — ela apenas **define a estrutura dos objetos**.

---
# 1️⃣ Definição formal

Uma classe é uma **estrutura que encapsula estado e comportamento**.

Podemos representar assim:

Classe  
 ├── atributos (estado)  
 ├── métodos (comportamento)  
 └── construtores

Quando instanciamos uma classe, criamos um **objeto**.

---
# 2️⃣ Relação entre classe e objeto

A relação é:

Classe → molde  
Objeto → instância do molde

Exemplo:

Classe: Car  
Objetos:  
car1  
car2  
car3

---
# 3️⃣ Exemplo em código

Exemplo em Java:

class Car {  
  
    String model;  
    int year;  
  
    void start() {  
        System.out.println("Car started");  
    }  
  
}

Essa classe define:

|Elemento|Tipo|
|---|---|
|model|atributo|
|year|atributo|
|start()|método|

---
# 4️⃣ Criando objetos da classe

Para usar a classe, precisamos **instanciar objetos**.

Car car1 = new Car();  
Car car2 = new Car();

Agora temos dois objetos.

---
# 5️⃣ Estado dos objetos

Cada objeto pode possuir **valores diferentes**.

car1.model = "Toyota";  
car2.model = "BMW";

Mesmo sendo da mesma classe, os objetos têm **estados diferentes**.

---
# 6️⃣ Construtor

Classes podem possuir **construtores**, que são métodos especiais usados na criação do objeto.

class Car {  
  
    String model;  
  
    Car(String model) {  
        this.model = model;  
    }  
  
}

Instanciando:

Car car = new Car("Toyota");

---
# 7️⃣ Componentes principais de uma classe

Uma classe normalmente possui:

| Elemento                | Função                 |
| ----------------------- | ---------------------- |
| atributos               | armazenar dados        |
| métodos                 | executar ações         |
| construtores            | criar objetos          |
| modificadores de acesso | controlar visibilidade |

---
# 8️⃣ Encapsulation dentro da classe

Classes normalmente usam **encapsulamento**.

Exemplo:

class Person {  
  
    private String name;  
  
    public String getName() {  
        return name;  
    }  
  
}

Aqui usamos:

- `private` para proteger dados
- métodos `public` para acesso controlado

---
# 9️⃣ Representação conceitual

Podemos visualizar assim:

Classe Person  
-----------------  
name  
age  
-----------------  
getName()  
setName()

Objetos:

Person1  
Person2  
Person3

---
# 🔟 Analogia simples

Classe:

planta de uma casa

Objeto:

casa construída usando a planta

Uma mesma planta pode gerar muitas casas.

---
# 11️⃣ Papel da classe na arquitetura

Classes permitem:

- modularidade
- reutilização
- organização do código
- abstração do mundo real

Por isso são fundamentais na programação orientada a objetos.

---
# 12️⃣ Resumo

Classe é:

uma estrutura que define atributos e métodos

Ela funciona como:

molde para criação de objetos

Fluxo básico da POO:

Classe → Instanciação → Objeto