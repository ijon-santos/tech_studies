# 🧬 1. SUPERCLASSE (SUPERCLASS)

## 🎯 Definição

A **superclasse** é a classe base da qual outras classes herdam.

class Animal { // superclasse  
    void comer() {}  
}  
  
class Cachorro extends Animal { }

👉 `Animal` = superclasse  
👉 `Cachorro` = subclasse

---

## 🧠 Papel real na arquitetura

- Centralizar **comportamento comum**
- Definir **base de uma hierarquia**
- Servir como ponto de **polimorfismo**

---

## ⚠️ Risco

Se a superclasse:

- for muito genérica → vira inútil
- for muito específica → quebra subclasses

👉 equilíbrio é crítico

---

# 🧱 2. CLASSE (CONCRETA)

## 🎯 Definição

Classe concreta é aquela que pode ser **instanciada diretamente**.

class Cachorro {  
    void latir() {}  
}

Cachorro c = new Cachorro();

---

## 🧠 Papel real

- Representa **objeto real do sistema**
- Contém **comportamento executável**
- Pode ou não participar de herança

---

## 📌 Tipos na prática

### ✔ Classe independente

class Logger { }

### ✔ Classe que herda

class Gerente extends Funcionario { }

---

# 🧩 3. CLASSE ABSTRATA (ABSTRACT CLASS)

## 🎯 Definição

Classe que **não pode ser instanciada** e serve como base para outras classes.

abstract class Animal {  
    abstract void som();  
}

class Cachorro extends Animal {  
    void som() {  
        System.out.println("Latido");  
    }  
}

---

## 🧠 PAPEL PROFISSIONAL (O MAIS IMPORTANTE)

Classe abstrata serve para:

### ✔ Definir um **contrato parcial**

- parte implementada
- parte obrigatória

---

### ✔ Forçar consistência na hierarquia

Todas subclasses devem seguir certas regras:

abstract void som();

---

### ✔ Controlar fluxo (Template Method)

abstract class Relatorio {  
  
    final void gerar() {  
        coletarDados();  
        processar();  
        exportar();  
    }  
  
    abstract void coletarDados();  
}

👉 estrutura fixa  
👉 pontos de extensão controlados

---

# 🔬 DIFERENÇA CRÍTICA

|Tipo|Instancia?|Implementação|Uso principal|
|---|---|---|---|
|Superclasse|Depende|Pode ter|Base de herança|
|Classe concreta|Sim|Completa|Uso direto|
|Classe abstrata|Não|Parcial|Modelo + contrato|

---

# 🧠 RELAÇÃO ENTRE OS 3

abstract class Funcionario { // superclasse abstrata  
    abstract double salario();  
}  
  
class Gerente extends Funcionario { // classe concreta  
    double salario() { return 10000; }  
}

👉 `Funcionario`:

- é superclasse
- é abstrata

👉 `Gerente`:

- é subclasse
- é concreta

---

# ⚠️ ERROS COMUNS

## ❌ 1. Classe abstrata sem necessidade

Se pode instanciar → não precisa ser abstrata

---

## ❌ 2. Superclasse genérica demais

class Base { } // ❌ inútil

---

## ❌ 3. Herança só por reaproveitamento

👉 deveria ser composição

---

## ❌ 4. Misturar responsabilidade

Superclasse fazendo tudo → subclasses frágeis

---

# 🔥 TÓPICOS AVANÇADOS

## 1. 🧠 Abstract vs Interface

### Interface (mais moderna)

interface Pagamento {  
    void pagar();  
}

### Abstract

abstract class PagamentoBase {  
    void log() {}  
}

👉 regra prática:

- comportamento compartilhado → abstract
- contrato → interface

---

## 2. ⚙️ Abstract + Protected

protected void validar() {}

👉 permite extensão controlada  
⚠️ mas aumenta acoplamento

---

## 3. 🧬 Herança parcial (design avançado)

- abstrata define o “esqueleto”
- subclasses completam

👉 padrão comum em frameworks

---

## 4. 🧪 Testabilidade

- classes abstratas → podem ser difíceis de testar diretamente
- exige subclasses fake/mock

---

# 🚀 QUANDO USAR CADA UM

## ✔ Classe concreta

- comportamento completo
- uso direto

---

## ✔ Classe abstrata

- há padrão comum
- há variação controlada
- não faz sentido instanciar

---

## ✔ Superclasse (geral)

- existe hierarquia real (IS-A)
- comportamento compartilhado

---

# 🧠 RESUMO SÊNIOR

- **Superclasse** = base da hierarquia
- **Classe concreta** = objeto utilizável
- **Classe abstrata** = modelo incompleto + contrato

---

# 💡 REGRA DE OURO

> Se você não consegue explicar claramente o que todas as subclasses têm em comum, você não deveria ter uma superclasse.