[[Superclasse/Classe Concreta/Classe Abstrata]]
# 🧬 O QUE É HERANÇA

Herança é o mecanismo pelo qual uma classe (**subclasse**) reutiliza e especializa outra (**superclasse**).

class Animal {  
    void comer() {}  
}  
  
class Cachorro extends Animal {  
    void latir() {}  
}

👉 `Cachorro` **herda** comportamento de `Animal`

---

# 🎯 OBJETIVO REAL EM POO

> Promover **reuso + especialização + [[Polimorfismo]]**

Mas aqui entra o ponto profissional:

👉 **Herança não é sobre reutilizar código — é sobre modelar relação de tipo**

Herança deve servir para:

✔ 1. **Especialização de comportamento**
A subclasse **refina**, não contradiz, a superclasse.
👉 comportamento coerente  
👉 extensão natura
✔ 2. **Polimorfismo real (substituição segura)**
👉 qualquer lugar que espera `Funcionario` aceita `Gerente`  
👉 sem if/else  
👉 sem quebra de lógica
✔ 3. **Definir contratos abstratos (Template + base comum)**
👉 estrutura fixa  
👉 pontos de extensão controlados
✔ 4. **Compartilhar comportamento estável**
Somente quando:
- o comportamento **não muda frequentemente**
- é comum a todas as subclasses

###### ❌ O QUE NÃO É OBJETIVO DE HERANÇA

###### 🚫 1. Reutilizar código
👉 isso é abuso  
👉 use composição
###### 🚫 2. “Aproveitar método pronto”
👉 isso cria acoplamento invisível  
👉 quebra fácil no futuro
###### 🚫 3. Modelar algo que “parece parecido”
👉 semanticamente errado  
👉 quebra o modelo

#### 🔬 TESTE PRÁTICO (REGRA SÊNIOR)

Antes de usar herança, pergunte:
### ✔ 1. Existe relação **“é um” real**?
- Gerente é um Funcionário? ✔
- Carro é um Motor? ❌
### ✔ 2. A subclasse pode substituir a base sem quebrar nada?
👉 (LSP)
### ✔ 3. O comportamento base é estável?
👉 Se muda muito → não use herança
### ✔ 4. Preciso de polimorfismo?
👉 Se não → provavelmente não precisa de herança

# ⚙️ COMPARAÇÃO PRÁTICA

|Objetivo|Ferramenta correta|
|---|---|
|Reutilizar código|Composição|
|Variar comportamento|Strategy|
|Modelar tipo|Herança|
|Contrato|Interface|

# 🔥 VISÃO DE MERCADO (IMPORTANTE)

Frameworks modernos como Spring Framework:

- evitam herança direta
- priorizam:
    - interfaces
    - composição
    - injeção de dependência

👉 herança virou **uso pontual, não padrão**

# 🧠 RESUMO SÊNIOR

O objetivo correto da herança é:

✔ representar **hierarquia de tipos real**  
✔ permitir **polimorfismo seguro**  
✔ compartilhar comportamento **estável**  
✔ definir **estrutura base extensível**

# 💡 REGRA DE OURO (PRÁTICA)

> Se remover a herança não muda o significado do modelo, ela provavelmente está errada.
---

# 🧠 REGRA DE OURO (SÊNIOR)

> Use herança apenas quando houver relação **"é um" (IS-A)**

✔ Cachorro **é um** Animal  
❌ Carro **não é um** Motor

---

# 🔬 MECÂNICA AVANÇADA

## 1. 🔄 Override (sobrescrita)

class Animal {  
    void som() {}  
}  
  
class Cachorro extends Animal {  
    @Override  
    void som() {  
        System.out.println("Latido");  
    }  
}

👉 Polimorfismo em ação

---

## 2. 🧷 `super`

Acessa comportamento da classe pai:

super.som();

---

## 3. 🚫 `final`

Impede herança ou sobrescrita:

final class Conta { } // não pode ser herdada

---

## 4. 🧱 Construtores

Não são herdados:

class Filho extends Pai {  
    Filho() {  
        super(); // obrigatório (implícito ou explícito)  
    }  
}

---

# ⚠️ PROBLEMA CENTRAL DA HERANÇA

Herança cria **acoplamento forte e rígido**

👉 Subclasse depende da implementação da superclasse

---

# 💥 EXEMPLO CLÁSSICO DE ERRO

class Ave {  
    void voar() {}  
}  
  
class Pinguim extends Ave { } // ❌ problema conceitual

👉 Pinguim não voa → quebra o modelo

---

# 🧠 SOLUÇÃO MODERNA

👉 Prefira **composição ao invés de herança**

---

# 🧩 COMPOSIÇÃO (ALTERNATIVA PROFISSIONAL)

class Motor {  
    void ligar() {}  
}  
  
class Carro {  
    private Motor motor;  
}

👉 relação **"tem um" (HAS-A)**

---
# 📚 FUNDAMENTO IMPORTANTE

Princípio de design do livro Effective Java:

> <span style="background:#fff88f">“Favor composition over inheritance”</span>

A frase **“Favor composition over inheritance”** (popularizada no livro Effective Java) é uma diretriz de design que resolve um problema real: **herança cria acoplamento rígido; composição cria flexibilidade**.

Vou direto ao que importa na prática.

#### 🧠 DEFINIÇÃO PRECISA

> Prefira **compor objetos com outros objetos (HAS-A)** ao invés de **herdar comportamento (IS-A)** quando o objetivo for reutilização ou variação de comportamento.

#### 🔬 DIFERENÇA ESTRUTURAL

#### ❌ Herança (IS-A)
class RelatorioPDF extends RelatorioBase

👉 vínculo rígido  
👉 dependência da implementação interna

#### ✅ Composição (HAS-A)
class Relatorio {  
    private GeradorPDF gerador;  
}

👉 objetos independentes  
👉 troca de comportamento em runtime

##### ⚠️ PROBLEMA REAL DA HERANÇA
Herança:

- acopla fortemente classes
- expõe detalhes internos (`protected`)
- quebra fácil com mudanças na superclasse
- dificulta testes e evolução

##### 💥 EXEMPLO CLÁSSICO (ERRO)
class ArrayListSeguro extends ArrayList {  
    @Override  
    public boolean add(Object o) {  
        // validação  
        return super.add(o);  
    }  
}

👉 Parece bom… mas:

- outros métodos podem ignorar sua lógica
- comportamento inconsistente
- difícil de manter

👉 Esse é um caso clássico citado em Effective Java

##### ✅ SOLUÇÃO COM COMPOSIÇÃO

class ListaSegura {  
    private List lista = new ArrayList();  
  
    public boolean add(Object o) {  
        // validação  
        return lista.add(o);  
    }  
}

👉 controle total  
👉 comportamento consistente
##### 🔁 BENEFÍCIO PRINCIPAL: FLEXIBILIDADE
Composição permite trocar comportamento facilmente:

class Pagamento {  
    private MetodoPagamento metodo;  
}

pagamento.setMetodo(new Pix());  
pagamento.setMetodo(new Cartao());

👉 sem herança  
👉 sem reescrever classe

##### 🧩 CONEXÃO COM PADRÕES DE PROJETO

A maioria dos padrões modernos usa composição:
- Strategy
- Decorator
- Adapter
👉 todos evitam herança direta

##### 🔥 EXEMPLO REAL (NÍVEL PROFISSIONAL)

##### ❌ Herança

class DescontoNatal extends Desconto  
class DescontoBlackFriday extends Desconto

👉 explosão de classes

##### ✅ Composição + Strategy

interface Desconto {  
    double aplicar(double valor);  
}

class Pedido {  
    private Desconto desconto;  
}

👉 escalável  
👉 plugável

###### 🧠 QUANDO HERANÇA AINDA FAZ SENTIDO
✔ Relação clara de tipo (“é um”)  
✔ Comportamento estável  
✔ Classes abstratas bem definidas  
✔ Framework exige
##### 🚫 QUANDO EVITAR HERANÇA
❌ Reuso de código  
❌ Variação de comportamento  
❌ Lógica que muda com frequência  
❌ Hierarquias profundas

##### ⚙️ IMPACTO ARQUITETURAL

#### Herança
- design fechado
- difícil evoluir
- risco alto em refatoração

#### Composição
- design aberto
- fácil extensão
- baixo acoplamento

##### 🧪 TESTABILIDADE
Composição:

pedido.setDesconto(mockDesconto);

👉 fácil de testar

Herança:  
👉 difícil mockar comportamento interno


###### 🧠 RESUMO SÊNIOR
- Herança = acoplamento forte
- Composição = flexibilidade e desacoplamento
- Use herança para **modelar tipo**
- Use composição para **variar comportamento**

##### 💡 REGRA DE OURO

> Se você quer reutilizar comportamento → use composição  
> Se você quer representar uma relação de tipo real → use herança

---

# 🔥 TÓPICOS AVANÇADOS

## 1. ⚖️ LSP (Liskov Substitution Principle)

👉 Uma subclasse deve poder substituir a superclasse sem quebrar o sistema

void fazerAnimalVoar(Animal a) {  
    a.voar();  
}

Se quebrar → herança está errada

---

## 2. 🧬 Herança vs Interface

### Interface (preferido hoje)

interface Pagavel {  
    void pagar();  
}

👉 mais flexível  
👉 menos acoplamento

---

## 3. 🧱 Herança profunda (anti-pattern)

A → B → C → D → E

💥 difícil de manter  
💥 difícil de entender

👉 limite recomendado: **2 níveis**

---

## 4. 🔐 `protected` + herança (perigo)

- expõe internals para subclasses
- aumenta acoplamento

👉 use com muito critério

---

## 5. 🧠 Template Method Pattern

Herança usada corretamente:

abstract class Relatorio {  
    final void gerar() {  
        coletarDados();  
        processar();  
        exportar();  
    }  
  
    abstract void coletarDados();  
}

👉 controla fluxo  
👉 permite customização

---

## 6. ⚙️ Frameworks usam herança com cautela

Exemplo: Spring Framework

- prefere **interfaces + composição**
- herança só em casos específicos

---

## 7. 🧪 Herança e testes

- difícil mockar
- difícil isolar comportamento

👉 composição facilita testes

---

# 🚀 QUANDO USAR HERANÇA (CASOS CORRETOS)

✔ Relação clara “é um”  
✔ Comportamento compartilhado estável  
✔ Hierarquia simples  
✔ Uso de classes abstratas

---

# 🚫 QUANDO EVITAR

❌ Reuso de código apenas  
❌ Quando pode usar interface  
❌ Quando há variação de comportamento  
❌ Quando modelo não é natural

---

# 🧠 RESUMO SÊNIOR

- Herança = relação de tipo, não reaproveitamento
- Cria acoplamento forte
- Use com parcimônia
- Prefira composição e interfaces
- Sempre valide com LSP

---

# 💡 REGRA DE OURO

> Se você está usando herança para “economizar código”, provavelmente está usando errado.