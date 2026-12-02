**Access Modifiers** são mecanismos usados em linguagens orientadas a objetos para **controlar a visibilidade e o acesso a [[Classes]], [[Atributos (POO)]] e [[Métodos]]**. Eles são fundamentais para implementar **[[Encapsulamento]]**, um dos pilares da [[Programação Orientada a Objetos]].

Em termos formais:

> Access modifiers definem **quem pode acessar determinado membro de uma classe**.

Os modificadores de acesso são a espinha dorsal do **[[Encapsulamento]]**, um dos quatro pilares fundamentais da [[Programação Orientada a Objetos]] (POO). Em [[Java]], eles funcionam como "guardiões" que definem a visibilidade e o nível de exposição de [[classes]], [[Atributos (POO)]], [[Métodos]] e [[Construtor]].

Observe, do mais restrito ao mais aberto.

---
# 1️⃣ Objetivo dos Access Modifiers

Eles existem para:

- proteger o estado interno dos objetos
    
- evitar acesso indevido a dados
    
- controlar a interface pública de uma classe
    
- reduzir acoplamento entre componentes
    
- garantir encapsulamento
    

---

# 2️⃣ Principais Access Modifiers

Na maioria das linguagens orientadas a objetos (como Java, C# e C++), existem quatro níveis principais.

| Modificador               | Acesso                                    |
| ------------------------- | ----------------------------------------- |
| public                    | acessível de qualquer lugar               |
| private                   | acessível apenas dentro da própria classe |
| protected                 | acessível na classe e nas subclasses      |
| default / package-private | acessível dentro do mesmo pacote          |


| **Modificador** | **Classe** | **Pacote** | **Subclasse (mesmo pacote)** | **Subclasse (outro pacote)** | **Global** |
| --------------- | ---------- | ---------- | ---------------------------- | ---------------------------- | ---------- |
| **`public`**    | Sim        | Sim        | Sim                          | Sim                          | Sim        |
| **`protected`** | Sim        | Sim        | Sim                          | Sim                          | Não        |
| **`default`**   | Sim        | Sim        | Sim                          | Não                          | Não        |
| **`private`**   | Sim        | Não        | Não                          | Não                          | Não        |

---

# 3️⃣ public

O modificador **public** permite acesso **de qualquer lugar do programa**.

O nível de acesso mais amplo. O membro é visível para <span style="background:#fff88f">**qualquer classe em qualquer pacote**</span> que tenha acesso à classe proprietária.

- **Objetivo em POO:** Definir a **Interface Pública** do objeto. É o contrato que o objeto firma com o mundo exterior, dizendo: "Estes são os serviços que eu ofereço".
    
- **Aplicação Prática:** Métodos que executam ações de negócio e a própria declaração da classe principal costumam ser `public`.

Exemplo em Java:

public class User {  
  
    public String name;  
  
    public void login() {  
        System.out.println("User logged in");  
    }  
  
}

Qualquer classe pode acessar:

user.name  
user.login()

---

# 4️⃣ private

O modificador **private** restringe o acesso **apenas à própria classe**.

Isso protege o estado interno do objeto.

O nível mais restrito de acesso. Membros marcados como `private` são acessíveis<span style="background:#fff88f"> **apenas dentro da própria classe**.</span>

- **Objetivo em POO:** Proteção total do estado interno do objeto. Impede que agentes externos corrompam os dados ou criem estados inconsistentes.
    
- **Aplicação Prática:** Quase todos os atributos de uma classe devem ser `private`. O acesso a eles deve ser mediado por métodos públicos ([[Getters]]/[[Setters]]) que podem incluir lógicas de validação.
    
- **Herança:** Filhos (subclasses) **não herdam** nem acessam membros privados diretamente, embora eles existam na memória da instância da subclasse.


class BankAccount {  
  
    private double balance;  
  
}

Aqui:

account.balance   // erro

Somente métodos internos podem acessar.

---

# 5️⃣ protected

**protected** permite acesso:

- dentro da classe
    
- dentro das subclasses
    
- dentro do mesmo pacote (em Java)
    

Este é o modificador mais intrínseco à **[[Herança]]**. Ele<span style="background:#fff88f"> permite o acesso a classes no mesmo pacote</span> **E** <span style="background:#fff88f">a subclasses, mesmo que estas estejam em pacotes diferentes</span>.

- **Objetivo em POO:** Permitir que as subclasses "especializem" o comportamento da superclasse, acessando membros internos que o público geral não pode ver.
    
- **Nuance de Especialista:** Se uma subclasse em um pacote diferente acessar um membro `protected`, ela só pode fazê-lo através da herança (usando `this` ou `super`). Ela não pode acessar o membro de uma instância da classe pai criada via `new`.
    
- **Risco:** O uso excessivo de `protected` pode violar o encapsulamento, criando um acoplamento forte entre a hierarquia de classes.

#### ⚠️ Protected é mais perigoso do que parece

##### Problema estrutural:

`protected` cria **acoplamento vertical forte**

- Subclasses passam a depender de detalhes internos
- Dificulta refatoração da superclasse

##### Alternativa moderna:

👉 Prefira **composição ao invés de herança**

// ❌ Herança forte  
class RelatorioAvancado extends RelatorioBase  
  
// ✅ Composição  
class RelatorioAvancado {  
    private RelatorioBase relatorio;  
}

👉 Princípio: _"Favor composition over inheritance"_ (Effective Java - Effective Java)


Exemplo:

protected int id;

Uma classe filha pode acessar diretamente.

---

# 6️⃣ default (package-private)

Quando nenhum modificador é especificado.

int value;

Acesso permitido **apenas dentro do mesmo pacote**.

Esse modificador existe especificamente em Java.

Ocorre quando nenhum modificador é declarado. Ele permite o<span style="background:#fff88f"> acesso a qualquer classe que esteja **dentro do mesmo pacote (package)**.</span>

- **Objetivo em POO:** Facilitar a colaboração entre classes que pertencem a um mesmo módulo ou componente lógico, sem expor esses membros para o resto do sistema.
    
- **Aplicação Prática:** Útil para "classes utilitárias" ou lógicas internas de um framework que não devem ser visíveis para o desenvolvedor que utiliza a biblioteca.
    
- **Limitação:** Se uma classe em um pacote `com.empresa.financeiro` tentar acessar um membro _default_ de uma classe em `com.empresa.rh`, ocorrerá um erro de compilação.

---

# 7️⃣ Tabela de Visibilidade (Java)

|Modificador|Mesma classe|Mesmo pacote|Subclasse|Qualquer lugar|
|---|---|---|---|---|
|public|✔|✔|✔|✔|
|protected|✔|✔|✔|✖|
|default|✔|✔|✖|✖|
|private|✔|✖|✖|✖|

---

# 8️⃣ Access Modifiers e Encapsulation

Encapsulation geralmente segue este padrão:

class Person {  
  
    private String name;  
  
    public String getName() {  
        return name;  
    }  
  
}

Aqui:

- atributo é **private**
    
- acesso ocorre via **método público**
    

Esse padrão é chamado:

Getter / Setter Pattern

---

# 9️⃣ Níveis de aplicação

Access modifiers podem ser aplicados a:

|Elemento|Possível?|
|---|---|
|classes|✔|
|atributos|✔|
|métodos|✔|
|construtores|✔|

---

# 🔟 Diferenças entre linguagens

Nem todas as linguagens têm os mesmos modificadores.

### Java

- public
    
- private
    
- protected
    
- default
    

### C#

Possui mais níveis:

- public
    
- private
    
- protected
    
- internal
    
- protected internal
    
- private protected
    

---

# 11️⃣ Importância arquitetural

Access modifiers ajudam a criar uma separação clara entre:

Interface pública  
↓  
Implementação interna

Isso permite que:

- bibliotecas evoluam
    
- APIs sejam estáveis
    
- sistemas sejam mais seguros
    

---

# 12️⃣ Regra prática usada por arquitetos

Uma regra muito comum em engenharia de software:

Everything should be private by default.  
Expose only what is necessary.

Ou seja:

> **tudo deve ser privado por padrão e apenas o necessário deve ser público.**


## Considerações Avançadas e Boas Práticas

### O Princípio do Menor Privilégio

Em arquitetura de software, sempre comece com `private`. Só aumente a visibilidade conforme a necessidade real de design. Isso minimiza a superfície de ataque e facilita refatorações, já que você sabe exatamente quem pode estar usando aquele membro.

### Visibilidade de Classes vs. Membros

- **Classes de nível superior** só podem ser `public` ou `default`. Você não pode ter uma classe `private` ou `protected` (a menos que seja uma _Inner Class_ — classe dentro de outra).
    
- Se uma classe é `default`, seus métodos `public` ainda serão limitados ao pacote, pois a classe em si não pode ser instanciada ou referenciada fora dali.
    

### Encapsulamento e Manutenibilidade

O uso correto dos modificadores permite que você mude a implementação interna de uma classe (ex: mudar o tipo de uma lista de `ArrayList` para `LinkedList`) sem quebrar nenhuma outra parte do sistema, desde que a interface `public` permaneça a mesma.