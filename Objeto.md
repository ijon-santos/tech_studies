## Objeto (Object)

Em [[Programação Orientada a Objetos]], um **objeto** é:

> **uma entidade em execução que possui estado (dados) e comportamento (métodos).**

Ele é **uma instância concreta de uma classe**.

Em termos simples:

[[Classes]] = molde  
Objeto = instância criada a partir do molde

---

# 1️⃣ Definição técnica

Um objeto possui três características fundamentais:

|Elemento|Significado|
|---|---|
|Estado (State)|valores armazenados nos atributos|
|Comportamento (Behavior)|ações realizadas pelos métodos|
|Identidade (Identity)|referência única do objeto na memória|

---

# 2️⃣ Estrutura de um objeto

Conceitualmente:

Objeto  
 ├── [[Atributos (POO)]] (dados)  
 ├── [[Métodos]](comportamentos)  
 └── identidade (referência)

---

# 3️⃣ Exemplo em código

Exemplo em Java.

### Classe

class Car {  
  
    String model;  
    int year;  
  
    void start() {  
        System.out.println("Car started");  
    }  
  
}

### Objeto

Car car1 = new Car();

Agora existe um **objeto real na memória**.

---

# 4️⃣ Estado do objeto

O **estado** é composto pelos valores dos atributos.

Exemplo:

Objeto: Car  
  
model = "Toyota"  
year = 2022

Cada objeto pode ter estados diferentes.

---

# 5️⃣ Comportamento do objeto

O comportamento são os **métodos que o objeto executa**.

Exemplo:

car1.start();

Métodos permitem que o objeto **interaja com o sistema**.

---

# 6️⃣ Identidade do objeto

Mesmo que dois objetos tenham os mesmos valores, eles ainda são diferentes.

Car c1 = new Car();  
Car c2 = new Car();

Mesmo que:

c1.model = "BMW"  
c2.model = "BMW"

Eles continuam sendo **objetos diferentes na memória**.

---

# 7️⃣ Representação na memória

Em linguagens como Java:

Stack                Heap  
-----                -----  
car1   ───────────►  Car Object  
                     model  
                     year

A variável guarda **uma referência**, não o objeto diretamente.

---

# 8️⃣ Múltiplos objetos da mesma classe

Uma classe pode gerar várias instâncias:

Car car1 = new Car();  
Car car2 = new Car();  
Car car3 = new Car();

Todos pertencem ao mesmo **tipo**, mas são objetos distintos.

---

# 9️⃣ Analogia clássica

Classe:

Projeto de carro

Objeto:

Carro construído a partir do projeto

Um mesmo projeto pode gerar muitos carros.

---

# 🔟 Interação entre objetos

Em sistemas orientados a objetos:

objetos se comunicam enviando mensagens

Exemplo:

order.processPayment();

Aqui um objeto chama um método de outro.

---

# 11️⃣ Importância dos objetos

Objetos permitem modelar o mundo real em software.

Exemplos de objetos em um sistema:

User  
Order  
Product  
Payment  
Invoice

Cada um possui:

- estado
    
- comportamento
    
- identidade
    

---

# 12️⃣ Resumo

Objeto é:

uma instância de uma classe

Com três propriedades fundamentais:

Estado  
Comportamento  
Identidade

Ou resumindo ainda mais:

Classe → definição  
Objeto → entidade real criada da classe