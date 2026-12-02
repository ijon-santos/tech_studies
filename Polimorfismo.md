# 🧬 O QUE É POLIMORFISMO

> Polimorfismo = **um mesmo contrato, múltiplas implementações**

👉 A mesma chamada de método pode ter **comportamentos diferentes**, dependendo do objeto real.

---

# 🔧 EXEMPLO BASE

interface Pagamento {  
    void pagar(double valor);  
}  
  
class Cartao implements Pagamento {  
    public void pagar(double valor) {  
        System.out.println("Pago com cartão");  
    }  
}  
  
class Pix implements Pagamento {  
    public void pagar(double valor) {  
        System.out.println("Pago com PIX");  
    }  
}

Pagamento p = new Pix();  
p.pagar(100);

👉 A chamada é a mesma  
👉 O comportamento muda

---

# 🧠 TIPOS DE POLIMORFISMO EM JAVA

## 1. 🔄 Polimorfismo de Sobrescrita (Runtime / Dinâmico)

Baseado em **herança ou interface**

@Override  
public void pagar(double valor)

👉 Resolvido em tempo de execução (JVM)

---

## 2. ⚙️ Polimorfismo de Sobrecarga (Compile-time)

Mesmo método, assinaturas diferentes:

void pagar(double valor)  
void pagar(double valor, String moeda)

👉 Resolvido em tempo de compilação

⚠️ Menos relevante arquiteturalmente

---

# 🎯 OBJETIVO REAL (VISÃO PROFISSIONAL)

Polimorfismo serve para:

- eliminar `if/else` e `switch`
- desacoplar código
- permitir extensibilidade sem modificar código existente

👉 Conecta diretamente com **Open/Closed Principle (O do SOLID)**

---

# ❌ ANTI-PADRÃO (SEM POLIMORFISMO)

if (tipoPagamento == "PIX") { ... }  
else if (tipoPagamento == "CARTAO") { ... }

💥 difícil de manter  
💥 cresce sem controle

---

# ✅ COM POLIMORFISMO

Pagamento pagamento = factory.criar(tipo);  
pagamento.pagar(valor);

👉 código limpo  
👉 extensível  
👉 desacoplado

---

# 🔥 TÓPICOS AVANÇADOS

## 1. 🧠 Polimorfismo + Injeção de Dependência

Muito usado em Spring Framework

@Autowired  
Pagamento pagamento;

👉 O framework decide qual implementação usar

---

## 2. 🧩 Strategy Pattern

Polimorfismo puro:

interface Desconto {  
    double aplicar(double valor);  
}

👉 cada classe = uma estratégia

---

## 3. 🔐 LSP (fundamental)

Polimorfismo só funciona se respeitar:

👉 **Liskov Substitution Principle**

Se quebrar → bugs sutis

---

## 4. ⚙️ Polimorfismo vs instanceof (cheiro ruim)

if (obj instanceof Pix) { ... }

👉 geralmente indica:

- falta de polimorfismo
- design ruim

---

## 5. 🧬 Polimorfismo paramétrico (Generics)

List<String>  
List<Integer>

👉 mesmo código → múltiplos tipos

---

## 6. 🚀 Polimorfismo em APIs modernas

Muito usado em:

- sistemas de pagamento
- plugins
- engines
- microserviços

---

# 🧪 EXEMPLO REAL (NÍVEL EMPRESA)

Sistema de frete:

interface Frete {  
    double calcular(double peso);  
}

class Sedex implements Frete { }  
class Pac implements Frete { }  
class Transportadora implements Frete { }

👉 adicionar novo tipo = nova classe  
👉 sem alterar código existente

---

# ⚠️ ERROS COMUNS

## ❌ 1. Interface sem sentido

Criar abstração sem necessidade

---

## ❌ 2. Excesso de polimorfismo

Overengineering

---

## ❌ 3. Quebrar LSP

Subclasse com comportamento incompatível

---

## ❌ 4. Misturar com lógica condicional

Anula o benefício

---

# 🧠 COMPARAÇÃO ESTRATÉGICA

|Conceito|Papel|
|---|---|
|Herança|estrutura|
|Interface|contrato|
|Polimorfismo|comportamento variável|

---

# 🚀 QUANDO USAR

✔ Quando há múltiplos comportamentos  
✔ Quando sistema tende a crescer  
✔ Quando quer evitar condicionais  
✔ Quando precisa de extensibilidade

---

# 🚫 QUANDO NÃO USAR

❌ Caso simples  
❌ Uma única implementação  
❌ Código temporário

---

# 🧠 RESUMO SÊNIOR

- Polimorfismo é o coração da flexibilidade em POO
- Elimina condicionais complexas
- Permite evolução sem quebrar código
- Depende fortemente de boas abstrações

---

# 💡 REGRA DE OURO

> Se você está usando muitos `if/else` baseados em tipo, você provavelmente precisa de polimorfismo.