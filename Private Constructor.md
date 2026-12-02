## Private Constructor

Em [[Programação Orientada a Objetos]], um **private constructor** é:

> **um construtor declarado com o modificador `private`, impedindo que objetos da classe sejam criados diretamente fora dela.**

Ou seja:

a classe controla quem pode criar suas instâncias

## 🔒 Sim! O **construtor private** trava (impede) a criação de objetos **por classes externas**.

Quando você declara um construtor como `private`, apenas a **própria classe** pode instanciar objetos. Nenhuma outra classe pode usar `new` para criar instâncias.

---

# 1️⃣ Estrutura básica

Exemplo em Java:

class Database {  
  
    private Database() {  
        System.out.println("Constructor executed");  
    }  
  
}

Se alguém tentar:

Database db = new Database();

Erro de compilação:

Database() has private access

---

# 2️⃣ Para que isso serve

O **private constructor** é usado para:

controlar a criação de objetos  
evitar instanciação externa  
forçar uso de métodos específicos

Isso aparece muito em **arquitetura de software**.

---

# 3️⃣ Uso clássico: Singleton

O padrão **Singleton Pattern** garante que exista **apenas uma instância da classe**.

Exemplo:

class Logger {  
  
    private static Logger instance;  
  
    private Logger() { }  
  
    public static Logger getInstance() {  
  
        if(instance == null){  
            instance = new Logger();  
        }  
  
        return instance;  
    }  
  
}

Uso:

Logger log = Logger.getInstance();

Aqui:

não podemos usar new Logger()

Somente o método da própria classe cria o objeto.

---

# 4️⃣ Uso comum: Utility /Helper classes** (classes com apenas métodos estáticos)

<span style="background:#fff88f">Classes utilitárias não devem ser instanciadas.</span>

Exemplo famoso:

java.lang.Math

Você nunca faz:

new Math();

Porque ela possui:

private Math() { }

Ela contém apenas **métodos estáticos**.

Exemplo de uso:

double x = Math.sqrt(25);

---
### **Factory methods** (métodos fábrica)

java

public class Pessoa {
    private String nome;
    
    private Pessoa(String nome) {
        this.nome = nome;
    }
    
    public static Pessoa criarPessoaComNome(String nome) {
        // validações complexas...
        return new Pessoa(nome);
    }
}

---
### **Builder Pattern**

java

public class Carro {
    private Carro(Builder builder) { ... }  // privado
    
    public static class Builder {
        public Carro build() {
            return new Carro(this);  // Builder chama construtor privado
        }
    }
}

---

# 5️⃣ Outro exemplo prático

class Utils {  
  
    private Utils() {  
        throw new UnsupportedOperationException("Utility class");  
    }  
  
    public static int sum(int a, int b) {  
        return a + b;  
    }  
  
}

Uso:

int result = Utils.sum(3,4);

---

# 6️⃣ Fluxo conceitual

Classe comum:

Classe  
 ↓  
new Classe()  
 ↓  
Objeto criado

Classe com private constructor:

Classe  
 ↓  
new Classe() ❌  
 ↓  
criação controlada internamente

---

# 7️⃣ Benefícios arquiteturais

O private constructor permite:

controle de instâncias  
implementação de padrões de projeto  
segurança de API  
evitar uso indevido da classe

---

# 8️⃣ Onde aparece muito

Em sistemas reais, ele aparece em:

- Singletons
    
- Utility classes
    
- Factory patterns
    
- Classes imutáveis
    

Muito comum em frameworks como:

- Spring Framework
    
- Spring Boot
    

---

# 9️⃣ Resumo

**Private constructor**:

construtor que só pode ser acessado dentro da própria classe

Função:

impedir criação externa de objetos

Uso típico:

Singleton  
Utility classes  
Factory methods

---

💡 Existe um detalhe muito interessante:

em Java **toda classe utilitária da biblioteca padrão usa private constructor**, incluindo:

- java.lang.Math
    
- java.util.Collections
    

Isso é considerado **boa prática oficial de engenharia de software**.

---
## 🔍 O que acontece internamente?

|Quem tenta instanciar|Construtor private|Construtor public|
|---|---|---|
|Mesma classe|✅ Permite|✅ Permite|
|Subclasse|❌ NÃO pode|✅ Permite|
|Classe no mesmo pacote|❌ NÃO pode|✅ Permite|
|Classe em outro pacote|❌ NÃO pode|✅ Permite|
|Reflection|⚠️ Pode (com setAccessible true)|✅ Permite|

---

## ⚠️ Exceção: Reflection pode quebrar a regra

Com **reflection**, é possível contornar a privacidade:

java

Constructor<Configuracao> construtor = Configuracao.class.getDeclaredConstructor();
construtor.setAccessible(true);  // ignora o private!
Configuracao obj = construtor.newInstance();  // 😱 criou mesmo com construtor privado

Por isso, singletons "puros" podem ser vulneráveis. Soluções mais robustas usam `enum`:

java

public enum Configuracao {
    INSTANCIA;
    // seguro contra reflection
}

---

## 📊 Comparação

|Tipo de construtor|Pode instanciar fora da classe?|Uso típico|
|---|---|---|
|`public`|✅ Sim|Classes normais|
|`protected`|⚠️ Só subclasses e mesmo pacote|Herança controlada|
|package-private (padrão)|⚠️ Só mesmo pacote|Pacote coeso|
|`private`|❌ Não|Singleton, Utility, Factory|

---

## 🧠 Resumo

- **Construtor private** impede criação de objetos por **código externo**
    
- A própria classe ainda pode criar instâncias internamente
    
- Útil para:
    
    - Singleton
        
    - Classes utilitárias
        
    - Factory methods
        
    - Builder Pattern
        
- Reflection pode burlar, mas em código normal é uma barreira forte