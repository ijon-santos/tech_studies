
[[Modificadores de Acesso]]
[[Invariants]]
[[Coupling]]

**Encapsulation** é um dos quatro pilares da [[Programação Orientada a Objetos]].
Ele descreve o **princípio de agrupar dados (estado) e comportamentos ([[Métodos]]) dentro de uma unidade chamada [[Classes]]**, ao mesmo tempo em que **restringe o acesso direto ao estado interno** dessa unidade.

Em termos mais formais:

> Encapsulation é o mecanismo pelo qual **o estado interno de um objeto é protegido e acessado apenas através de interfaces controladas**.

Para ser direto: **o encapsulamento é definido na Classe, mas ele protege o [[Objeto]].**

---
# 1️⃣ Origem do conceito

Encapsulation nasce diretamente das ideias de **modularização e ocultação de informação ([[Information Hiding]])**.

O conceito foi formalizado pelo cientista da computação **[[David Parnas]]** em 1972 com o princípio:

> _Modules should hide design decisions._

Ou seja:

**módulos devem esconder suas decisões internas de implementação**.

Quando a programação orientada a objetos evoluiu a partir de linguagens como:

- [[Simula]]
- [[Smalltalk]]

esse conceito passou a ser aplicado diretamente aos **objetos**.

---
# 2️⃣ Definição técnica

Encapsulation possui **dois componentes fundamentais**:

### 1. Agrupamento ([[Bundling]])

Dados e funções que operam nesses dados ficam juntos.

Objeto  
 ├── Dados (state)  
 └── Métodos (behavior)

---
### 2. Ocultação de dados

O acesso ao estado interno é **controlado**.

Isso significa:

objeto.estado   ❌ acesso direto proibido  
objeto.metodo() ✅ acesso controlado

---
# 3️⃣ Estrutura conceitual

Podemos representar encapsulamento assim:

Classe  
 ├── Estado ([[Atributos (POO)]])  
 ├── Comportamento ([[Métodos]])  
 └── [[Interface pública]]

Somente a **interface pública** pode ser usada externamente.

---
# 4️⃣ Analogia clássica

A analogia mais usada é **uma cápsula médica**.

Dentro da cápsula:

- substâncias químicas
- processos complexos

Mas o usuário só precisa saber:

tomar 1 cápsula

Ou seja:

**complexidade interna escondida.**

---
# 5️⃣ Encapsulation em termos de engenharia de software

Encapsulation fornece três propriedades importantes:
### 1. Proteção de estado
Evita que código externo modifique dados de forma incorreta.
### 2. Controle de acesso
A classe decide:
- quem pode ler
- quem pode alterar
### 3. Independência de implementação
A implementação interna pode mudar sem afetar quem usa a classe.

---
# 6️⃣ Encapsulation em código

Exemplo em Java:

class BankAccount {  
  
    private double balance;  
  
    public double getBalance() {  
        return balance;  
    }  
  
    public void deposit(double value) {  
        if (value > 0) {  
            balance += value;  
        }  
    }  
  
}

Aqui temos:

private balance → estado protegido  
public deposit → acesso controlado

---

# 7️⃣ Modificadores de acesso

Encapsulation é implementado usando **modificadores de acesso**.

Exemplo em Java:

| Modificador                | Visibilidade               |
| -------------------------- | -------------------------- |
| private                    | somente na classe          |
| protected                  | classe + subclasses        |
| public                     | qualquer código            |
| default (sem  modificador) | mesmo pacote ([[Package]]) |

---

# 8️⃣ Encapsulation não é apenas “private”

Muitos iniciantes confundem:

Encapsulation = private

Isso é **errado**.

Encapsulation é um **princípio arquitetural**.

`private` é apenas **uma ferramenta de implementação**.

---
### A Dica: Proteção de Referências Mutáveis (Cópia Defensiva)

Um erro comum de encapsulamento em Java ocorre quando você tem um atributo que é um objeto mutável (como um `java.util.Date` ou uma `List`). Mesmo com o atributo privado e sem um `setter`, se o seu `getter` retornar a referência direta do objeto, quem chamou o método pode alterar o conteúdo interno da sua classe.

#### A Solução Avançada:

Sempre retorne uma **visão imutável** ou uma **cópia defensiva**. Isso garante que o estado da sua classe só mude através dos métodos que _você_ definiu (ex: `adicionarTransacao()`), mantendo as regras de negócio (como validações de saldo) intactas.

---

# 9️⃣ Encapsulation e invariantes

Um dos papéis mais importantes é **garantir invariantes**.

Invariante = condição que **sempre deve ser verdadeira**.

Exemplo:

saldo nunca pode ser negativo

Se o atributo fosse público:

account.balance = -1000

Isso quebraria a lógica do sistema.

Encapsulation evita isso.

---

# 🔟 Encapsulation e acoplamento

Encapsulation reduz **acoplamento ([[Coupling]])** entre componentes.

Sem encapsulamento:

classe A depende da estrutura interna de B

Com encapsulamento:

classe A depende apenas da interface de B

Isso aumenta:

- manutenção
    
- escalabilidade
    
- estabilidade do sistema
    

---

# 11️⃣ Encapsulation vs Information Hiding

Esses conceitos são relacionados mas diferentes.

|Conceito|Significado|
|---|---|
|Encapsulation|agrupar dados + métodos|
|Information Hiding|esconder implementação|

Na prática moderna, eles são usados quase como sinônimos.

---

# 12️⃣ Níveis de encapsulamento

Podemos observar encapsulamento em vários níveis:

### nível de objeto

dados protegidos dentro da classe.

---

### nível de módulo

bibliotecas escondem implementação.

---

### nível de sistema

APIs escondem lógica interna.

---

# 13️⃣ Exemplo real: banco

Considere um sistema bancário.

Sem encapsulamento:

conta.saldo = 1_000_000

Com encapsulamento:

conta.depositar(100)  
conta.sacar(50)

O saldo só muda **por regras definidas**.

---

# 14️⃣ Encapsulation na arquitetura moderna

Ele aparece em várias estruturas modernas:

- Domain Driven Design
    
- Microservices
    
- APIs
    
- módulos
    
- bibliotecas
    

Sempre com o mesmo princípio:

Interface pública


# 🔬 CAMADAS MAIS PROFUNDAS E TÓPICOS AVANÇADOS

## 1. 🔐 Encapsulamento NÃO é sinônimo de Getter/Setter

Essa é uma confusão comum até entre desenvolvedores intermediários.

**Ponto avançado:**

- Expor getters/setters indiscriminadamente **quebra encapsulamento**
- Você está apenas trocando acesso direto por indireto

### ✔ Abordagem profissional:

- Exponha **comportamento**, não estado

// ❌ Ruim (anêmico)  
public void setSaldo(double saldo)  
  
// ✅ Melhor (orientado a domínio)  
public void depositar(double valor)  
public void sacar(double valor)

👉 Isso conecta com **DDD (Domain-Driven Design)**

---

## 2. 🧠 Imutabilidade (Immutability) como nível máximo de encapsulamento

**Tópico moderno e extremamente valorizado**

- Classes imutáveis eliminam a necessidade de controle de acesso complexo
- Muito usadas em:
    - Sistemas concorrentes
    - Streams API
    - Programação funcional

public final class Usuario {  
    private final String nome;  
  
    public Usuario(String nome) {  
        this.nome = nome;  
    }  
  
    public String getNome() {  
        return nome;  
    }  
}

### Benefícios:

- Thread-safe por padrão
- Evita estados inconsistentes
- Facilita debugging

👉 Empresas grandes priorizam isso (Google, Netflix)

---

## 3. ⚠️ Protected é mais perigoso do que parece

Você já tocou nisso — vou aprofundar.

### Problema estrutural:

`protected` cria **acoplamento vertical forte**

- Subclasses passam a depender de detalhes internos
- Dificulta refatoração da superclasse

### Alternativa moderna:

👉 Prefira **composição ao invés de herança**

// ❌ Herança forte  
class RelatorioAvancado extends RelatorioBase  
  
// ✅ Composição  
class RelatorioAvancado {  
    private RelatorioBase relatorio;  
}

👉 Princípio: _"Favor composition over inheritance"_ (Effective Java - Effective Java)

---

## 4. 🧩 Package como Unidade de Arquitetura (MUITO IMPORTANTE)

Esse é um nível que diferencia júnior de sênior.

### Insight avançado:

- `default` (package-private) não é "esquecido"
- Ele é uma **ferramenta de arquitetura modular**

### Uso profissional:

- Criar **módulos fechados**
- Expor apenas o necessário via `public`

com.empresa.financeiro  
 ├── ServicoPagamento (public)  
 ├── CalculadoraTaxa (default)  
 ├── ValidadorInterno (default)

👉 Isso cria um **"mini-ecossistema isolado"**

---

## 5. 📦 Java 9+ Modules (JPMS) — encapsulamento em nível de sistema

🔥 TÓPICO MODERNO E QUENTE

Com o sistema de módulos:

module com.empresa.financeiro {  
    exports com.empresa.api;  
}

### Impacto:

- Mesmo `public` pode ficar inacessível se não for exportado
- Encapsulamento agora é:
    - Classe
    - Pacote
    - **Módulo**

👉 Isso é usado em:

- Sistemas grandes
- Microserviços bem estruturados
- SDKs

---

## 6. 🧪 Testabilidade vs Encapsulamento (trade-off real)

### Dilema profissional:

- Código muito fechado (`private`) dificulta testes
- Código muito aberto quebra encapsulamento

### Soluções modernas:

1. Usar `package-private` para testes no mesmo pacote
2. Usar frameworks como:
    - JUnit
    - Mockito
3. Evitar testar métodos privados diretamente  
    👉 Teste comportamento público

---

## 7. ⚙️ Reflection quebra encapsulamento (e isso importa)

Com Reflection:

Field field = obj.getClass().getDeclaredField("saldo");  
field.setAccessible(true);

### Consequência:

- `private` pode ser acessado
- Muito usado por:
    - Frameworks (Spring, Hibernate)
    - Serialização

👉 Isso mostra que:  
**Encapsulamento em Java é uma convenção forte, não uma barreira absoluta**

---

## 8. 🚀 API Design: pense como quem constrói biblioteca

Se você estivesse criando algo como Spring Framework:

### Estratégia:

- `public` → API estável
- `protected` → extensão controlada
- `default` → implementação interna
- `private` → detalhe oculto

👉 Mudanças em `public` = risco de quebrar clientes  
👉 Mudanças em `private` = livres

---

## 9. 🔄 Binary Compatibility (nível enterprise)

🔥 Tema de entrevistas avançadas

Alterar modificadores pode quebrar sistemas em runtime:

### Exemplos:

- `public → private` → quebra consumidores
- `protected → private` → quebra subclasses
- remover método público → quebra API

👉 Isso é crítico em:

- SDKs
- APIs públicas
- Bibliotecas open source

---

## 10. 🧱 Encapsulamento + SOLID

Conexão direta com princípios avançados:

- **S (Single Responsibility)** → menos necessidade de exposição
- **O (Open/Closed)** → `protected` e interfaces bem planejadas
- **L (Liskov)** → cuidado com herança e visibilidade
- **D (Dependency Inversion)** → depender de interfaces públicas

---

# 🧠 RESUMO DE NÍVEL SÊNIOR

Se eu tivesse que condensar tudo em mentalidade profissional:

- Comece com **private**
- Evite expor estado
- Prefira **imutabilidade**
- Use **package-private como arquitetura**
- Desconfie de `protected`
- Pense em **API pública como contrato imutável**
- Encapsulamento não é só linguagem — é **design**