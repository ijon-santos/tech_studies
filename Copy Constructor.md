## Copy Constructor

No contexto de [[Programação Orientada a Objetos]] , um **copy constructor** é:

> **um construtor que cria um novo objeto copiando os dados de outro objeto da mesma classe.**

Ou seja:

objeto novo = cópia de objeto existente

---

# 1️⃣ Definição formal

Um **copy constructor**:

recebe um objeto da mesma classe  
copia seus atributos  
cria uma nova instância independente

---

# 2️⃣ Exemplo clássico em Java

class Person {  
  
    String name;  
    int age;  
  
    Person(String name, int age) {  
        this.name = name;  
        this.age = age;  
    }  
  
    Person(Person other) {  
        this.name = other.name;  
        this.age = other.age;  
    }  
  
}

Criando objetos:

Person p1 = new Person("Ana", 30);  
  
Person p2 = new Person(p1);

Resultado:

p1 → name = Ana, age = 30  
p2 → name = Ana, age = 30

Mas:

p1 ≠ p2

São **objetos diferentes na memória**.

---

# 3️⃣ Representação na memória

p1 → [name=Ana, age=30]  
  
p2 → [name=Ana, age=30]

Endereços de memória:

p1 → 0xA1F2  
p2 → 0xB7C9

Valores iguais, **instâncias diferentes**.

---

# 4️⃣ Por que isso é importante

Sem copy constructor, podemos cair em **[[Aliasing]]**:

Person p1 = new Person("Ana", 30);  
Person p2 = p1;

Aqui:

p1 e p2 apontam para o mesmo objeto

Memória:

p1 ─┐  
    ├→ [name=Ana, age=30]  
p2 ─┘

Qualquer mudança afeta os dois.

---

# 5️⃣ Com copy constructor

Person p2 = new Person(p1);

Memória:

p1 → [name=Ana, age=30]  
p2 → [name=Ana, age=30]

Agora são **objetos independentes**.

---

# 6️⃣ Copy constructor em outras linguagens

Em C++ ele é um recurso **nativo da linguagem**.

Exemplo:

class Person {  
public:  
    string name;  
  
    Person(string name) {  
        this->name = name;  
    }  
  
    Person(const Person& other) {  
        name = other.name;  
    }  
};

Em Java ele não é automático — o programador precisa implementá-lo.

---

# 7️⃣ Shallow Copy vs Deep Copy

Um ponto avançado importante.

### Shallow Copy

Copia **referências**.

objetos internos continuam compartilhados

### Deep Copy

Copia **todos os objetos internos**.

Exemplo:

class Address {  
    String city;  
}  
  
class Person {  
  
    String name;  
    Address address;  
  
    Person(Person other) {  
        this.name = other.name;  
        this.address = new Address();  
        this.address.city = other.address.city;  
    }  
  
}

Agora a cópia é **profunda**.

---

# 8️⃣ Quando usar Copy Constructor

Ele é usado quando queremos:

duplicar objetos  
evitar compartilhamento de referência  
criar cópias seguras

Muito comum em:

- estruturas de dados
    
- bibliotecas
    
- objetos imutáveis
    
- APIs
    

---

# 9️⃣ Comparação dos tipos de construtor

|Tipo|Função|
|---|---|
|Default Constructor|cria objeto vazio|
|Parameterized Constructor|cria objeto com valores|
|Copy Constructor|cria objeto copiando outro|

---

# 🔟 Resumo

**Copy constructor**:

construtor que recebe um objeto da mesma classe  
e cria uma cópia dele

Estrutura geral:

ClassName(ClassName other) {  
    copiar atributos  
}

---

💡 Existe um detalhe extremamente importante em engenharia de software:

em Java muitas bibliotecas preferem usar **métodos `clone()` ou padrões como Builder em vez de copy constructors**.

Isso tem relação com **imutabilidade e design de APIs modernas**.