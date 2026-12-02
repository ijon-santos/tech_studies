
[[Default Constructor]]
[[Parameterized Constructor]]
[[Copy Constructor]]
[[Private Constructor]]

## Construtor (Constructor)

Em [[Programação Orientada a Objetos]] , um **construtor** é:

responsável por inicializar objetos

> **um método especial de uma classe que é executado automaticamente quando um objeto é criado.**

Ele serve para **inicializar os [[Atributos (POO)]] do objeto** no momento da sua criação.

---
Embora o chamemos comumente de "método especial", existem diferenças fundamentais que o separam de um método comum.

---

### Por que ele NÃO é um método?

Para a ciência da computação e para compiladores (como o do Java ou C#), existem regras que o construtor segue e os métodos não:

1. **Valor de Retorno:** Um método **deve** declarar um tipo de retorno (ou `void`). O construtor não possui tipo de retorno, nem mesmo `void`. O "retorno" dele é sempre a própria instância do objeto.
    
2. **Propósito:** O objetivo de um método é realizar uma ação em um objeto que **já existe**. O objetivo do construtor é **criar** o objeto e garantir que ele comece com um estado válido.
    
3. **Nomeclatura:** O construtor deve obrigatoriamente ter o mesmo nome da classe. Métodos podem ter qualquer nome.
    
4. **Invocação:** Você não chama um construtor em um objeto existente (ex: `objeto.Construtor()`). Ele é invocado apenas pelo operador `new` no momento do nascimento do objeto.
    

### Por que as pessoas o chamam de "Método Especial"?

A confusão é justa porque ele compartilha características com os métodos:

- Pode receber **parâmetros**.
    
- Pode ser **sobrecarregado** (ter vários construtores com parâmetros diferentes na mesma classe).
    
- Contém um **bloco de código** que é executado sequencialmente.
    
- Possui modificadores de acesso (como `public` ou `private`).
    

---

### Comparação Visual

|**Característica**|**Construtor**|**Método Comum**|
|---|---|---|
|**Nome**|Igual ao da classe|Qualquer nome|
|**Retorno**|Não possui|`void` ou tipo de dado|
|**Palavra-chave**|Usado com `new`|Chamado pelo nome|
|**Herança**|Não é herdado|É herdado pelas subclasses|

### Resumo para o seu dia a dia

Se você estiver em uma prova técnica ou entrevista: **"O construtor é um bloco de código especial destinado à inicialização de um objeto, e não um método propriamente dito."**

Se estiver conversando com colegas de trabalho: Chamar de **"método construtor"** é amplamente aceito e todo mundo vai entender o que você quer dizer.

---
Em Java, **uma classe pode ter quantos construtores forem necessários**.

Não existe um limite fixo imposto pela linguagem. O único requisito é que **cada construtor tenha uma assinatura diferente**.

Uma classe pode ter **vários construtores** graças a um conceito chamado **Sobrecarga (Overloading)**. Isso permite que você crie objetos de formas diferentes, dependendo da necessidade.

- **Construtor Padrão:** Se você não escrever nenhum, o Java cria um vazio automaticamente.
    
- **Construtores Personalizados:** Você pode criar um que peça apenas o nome, outro que peça nome e CPF, e assim por diante.

<span style="background:#fff88f">O Java **para** de fornecer o construtor padrão automaticamente no momento em que você escreve **qualquer** construtor personalizado</span>. Se você criou um construtor que recebe `String nome`, o `new Classe()` sem parâmetros para de funcionar, a menos que você o escreva explicitamente.

---
**O construtor inicializa os atributos para que o objeto possa existir de forma válida.**

Para ser mais preciso, podemos dizer que:

1. O **operador `new`** é quem aloca o espaço na memória e "cria" o objeto.
    
2. O **Construtor** é chamado imediatamente depois para **inicializar os atributos** desse objeto recém-criado.
    
---
> **Regra de Ouro:** Você não consegue ter um objeto "pronto" sem que seus atributos passem pelo processo de inicialização do construtor.

### Resumo:

- **Quem cria o objeto?** O `new`.
    
- **Quem define o estado inicial (atributos)?** O Construtor.
    

O IntelliJ oferece um atalho para gerar esses construtores automaticamente.
Se você apertar `Alt + Insert`, ele cria toda essa lógica de inicialização.

---
## Por que dizemos que ele inicializa atributos?

Imagine que você está criando um Mago no seu código. Se o objeto fosse criado sem um construtor, o nome dele seria `null` e a energia seria `0`. O construtor garante que, assim que o objeto "nascer", ele já tenha valores que façam sentido.

---

# 1️⃣ Função do construtor

O construtor é responsável por:

1 inicializar atributos  
2 preparar o estado inicial do objeto  
3 garantir invariantes da classe

Ou seja, ele garante que o objeto **nasça em um estado válido**.

---

# 2️⃣ Características de um construtor

Em linguagens como Java, o construtor possui algumas propriedades específicas:

| Característica             | Descrição                |
| -------------------------- | ------------------------ |
| Mesmo nome da [[Classes]]   | obrigatório              |
| Não possui tipo de retorno | nem `void`               |
| Executado automaticamente  | quando o objeto é criado |

---

# 3️⃣ Exemplo simples

class Person {  
  
    String name;  
  
    Person() {  
        name = "Unknown";  
    }  
  
}

Criação do objeto:

Person p = new Person();

Quando o objeto é criado, o construtor é executado.

Resultado:

name = "Unknown"

---

# 4️⃣ Construtor com parâmetros

Podemos passar valores durante a criação do objeto.

class Person {  
  
    String name;  
  
    Person(String name) {  
        this.name = name;  
    }  
  
}

Instanciando:

Person p = new Person("Ana");

Resultado:

name = Ana

---

# 5️⃣ Palavra-chave `this`

`this` refere-se **ao próprio objeto atual**.

Exemplo:

this.name = name;

Significa:

atributo do objeto = parâmetro recebido

---

# 6️⃣ Construtor padrão (default constructor)

Se nenhum construtor for declarado, o compilador cria automaticamente um.

Exemplo:

class Car {  
  
    String model;  
  
}

O compilador cria implicitamente:

Car() { }

---

# 7️⃣ Sobrecarga de construtores

Uma classe pode possuir **vários construtores**.

Isso é chamado de **constructor overloading**.

class Car {  
  
    String model;  
    int year;  
  
    Car() { }  
  
    Car(String model) {  
        this.model = model;  
    }  
  
    Car(String model, int year) {  
        this.model = model;  
        this.year = year;  
    }  
  
}

|Situação|O que acontece|
|---|---|
|Construtor padrão + sobrecarga|✅ Tudo funciona normalmente|
|Chamar construtor inexistente|❌ Erro de compilação|
|Definir só construtor com parâmetros e tentar usar `new Classe()`|❌ Erro (não há construtor padrão)|

---

# 8️⃣ Fluxo de criação de objeto

Quando executamos:

Car car = new Car("Toyota", 2022);

O processo ocorre assim:

1 memória é alocada  
2 construtor é chamado  
3 atributos são inicializados  
4 referência do objeto é retornada

---

# 9️⃣ Representação conceitual

Classe Car  
-----------------  
model  
year  
-----------------  
Car()              ← construtor  
Car(model)  
Car(model, year)

Objeto criado:

model = Toyota  
year = 2022

---

# 🔟 Importância arquitetural

Construtores ajudam a:

- garantir **[[Invariantes]]**
    
- evitar objetos em estado inválido
    
- organizar inicialização de dados
    

Por isso são essenciais na programação orientada a objetos.

---

# 11️⃣ Resumo

Construtor é:

um método especial usado para criar e inicializar objetos

Propriedades principais:

mesmo nome da classe  
sem tipo de retorno  
executado automaticamente na instanciação

Fluxo completo da POO:

Classe  
 ↓  
Construtor  
 ↓  
Objeto criado