## Default Constructor

Em [[Programação Orientada a Objetos]], o **default constructor** é:

> **um construtor sem parâmetros que inicializa um objeto com valores padrão.**

Ele é usado quando criamos um objeto **sem passar argumentos**.

---

# 1️⃣ Definição

Um **default constructor** possui duas características principais:

1 não possui parâmetros  
2 inicializa o objeto com valores padrão

---

# 2️⃣ Exemplo em Java

class Person {  
  
    String name;  
    int age;  
  
    Person() {  
        name = "Unknown";  
        age = 0;  
    }  
  
}

Criando o objeto:

Person p = new Person();

Resultado:

name = Unknown  
age = 0

---

# 3️⃣ Construtor padrão automático

Se nenhuma classe declarar construtor, o compilador cria um automaticamente.

Exemplo:

class Car {  
  
    String model;  
  
}

O compilador cria implicitamente:

Car() { }

Isso é chamado de **implicit default constructor**.

---

# 4️⃣ Diferença entre dois conceitos importantes

Muita gente confunde estes dois termos:

|Tipo|Significado|
|---|---|
|Default constructor|construtor sem parâmetros|
|Implicit constructor|construtor criado automaticamente pelo compilador|

Nem todo default constructor é automático — você pode defini-lo manualmente.

---

# 5️⃣ Valores padrão dos atributos

Quando o construtor não inicializa explicitamente os atributos, a linguagem atribui **valores padrão**.

Em Java:

|Tipo|Valor padrão|
|---|---|
|int|0|
|double|0.0|
|boolean|false|
|String|null|
|objetos|null|

---

# 6️⃣ Exemplo prático

class Student {  
  
    String name;  
    int age;  
  
    Student() {  
        System.out.println("Student created");  
    }  
  
}

Criação do objeto:

Student s = new Student();

Saída:

Student created

---

# 7️⃣ Fluxo de execução

Quando executamos:

new Student();

O processo é:

1 memória alocada no heap  
2 atributos recebem valores padrão  
3 construtor é executado  
4 objeto é retornado

Esse processo ocorre dentro da Java Virtual Machine.

---

# 8️⃣ Quando usar default constructor

Ele é útil quando:

- queremos criar objetos vazios
    
- valores serão definidos depois
    
- frameworks precisam instanciar classes automaticamente
    

Exemplo comum em frameworks como:

- Spring
    
- Hibernate
    

---

# 9️⃣ Exemplo real de uso

class User {  
  
    String username;  
    String email;  
  
    User() {  
    }  
  
}

Depois:

User u = new User();  
u.username = "john";  
u.email = "john@email.com";

---

# 🔟 Resumo

**Default constructor** é:

um construtor sem parâmetros

Ele:

cria o objeto  
inicializa atributos  
prepara o estado inicial

---

✔ Estrutura típica de uma classe:

Classe  
 ├── Attributes  
 ├── Constructor  
 └── Methods