Em engenharia de software e em Object-Oriented Programming, **invariants** são **condições lógicas que devem permanecer verdadeiras durante toda a vida útil de um objeto ou sistema**.

Definição formal:

> **An invariant is a property that must always hold true for a system or object.**

Ou seja:

Um invariante nunca pode ser violado.

Se ele for violado, o objeto entra em **estado inválido**.

---

# 1️⃣ Conceito central

Um objeto possui **estado interno** (state).

Esse estado deve obedecer a **regras permanentes**.

Exemplo simples:

Conta bancária  
saldo ≥ 0

Essa condição é um **invariante**.

---

# 2️⃣ Exemplo clássico

Considere uma classe de conta bancária em Java.

class BankAccount {  
  
    private double balance;  
  
    public void deposit(double value) {  
        balance += value;  
    }  
  
}

Aqui existe um possível **invariante**:

balance ≥ 0

Se alguém fizer:

balance = -500

O sistema quebra sua lógica.

---

# 3️⃣ Papel do Encapsulation

O encapsulamento protege invariantes.

Sem encapsulamento:

account.balance = -1000

Com encapsulamento:

account.withdraw(100)

O método controla a regra.

---

# 4️⃣ Invariante vs regra de negócio

Nem toda regra é um invariante.

Diferença:

|Tipo|Característica|
|---|---|
|Invariante|sempre verdadeiro|
|Regra de negócio|pode depender de contexto|

Exemplo:

saldo ≥ 0

é sempre verdadeiro.

Já:

taxa aplicada se saldo < 100

é uma regra de negócio.

---

# 5️⃣ Tipos de invariantes

## 1. Class invariant

Condição que deve ser verdadeira **para todos os objetos da classe**.

Exemplo:

age ≥ 0

---

## 2. Object invariant

Relacionada ao estado específico do objeto.

currentPassengers ≤ maxPassengers

---

## 3. System invariant

Regras globais do sistema.

Exemplo em banco:

soma dos débitos = soma dos créditos

---

# 6️⃣ Onde invariantes são verificadas

Normalmente em três momentos:

1. Após o construtor  
2. Antes de métodos públicos terminarem  
3. Após modificações de estado

Isso é base do conceito de **Design by Contract**.

Esse conceito foi formalizado por:

Bertrand Meyer

criador da linguagem Eiffel.

---

# 7️⃣ Relação com Design by Contract

Design by Contract define três elementos:

|elemento|significado|
|---|---|
|Precondition|condição antes do método|
|Postcondition|condição após o método|
|Invariant|condição sempre verdadeira|

---

# 8️⃣ Exemplo completo

class Rectangle {  
  
    private int width;  
    private int height;  
  
}

Possível invariante:

width > 0  
height > 0

Se algum deles for:

width = -5

o objeto entra em estado inválido.

---

# 9️⃣ Representação matemática

Em termos formais:

∀ object ∈ Class  
  
Invariant(object) = true

Ou seja:

para todo objeto da classe, o invariante deve ser verdadeiro.

---

# 🔟 Importância arquitetural

Invariantes são fundamentais porque garantem:

- **consistência do sistema**
    
- **integridade dos dados**
    
- **previsibilidade do comportamento**
    
- **segurança lógica**
    

Sem invariantes, sistemas complexos ficam **imprevisíveis**.

---

# 11️⃣ Exemplo real de sistema

Sistema de elevador:

Possíveis invariantes:

0 ≤ andarAtual ≤ andarMáximo  
pesoAtual ≤ pesoMáximo

Se algum deles falhar, o sistema entra em erro.

---

# 12️⃣ Relação com estruturas de dados

Estruturas de dados clássicas possuem invariantes.

Exemplo:

Árvore binária de busca:

left < root < right

Esse é o invariante da estrutura.

Se quebrar, ela deixa de ser uma **Binary Search Tree**.

---

# 13️⃣ Resumo conceitual

Invariants são:

condições permanentes  
que mantêm o estado válido  
de um objeto ou sistema

Eles garantem:

consistência  
segurança  
correção

# 1️⃣ Representation Invariant

### Definição

Um **representation invariant** é uma condição que deve ser verdadeira **sobre a representação interna do objeto**.

Ou seja:

regras sobre COMO os dados são armazenados internamente

Ele protege a **estrutura interna da implementação**.

---

## Exemplo

Considere uma classe de intervalo numérico:

class Interval {  
    private int start;  
    private int end;  
}

Representation invariant:

start ≤ end

Se isso for quebrado:

start = 10  
end = 3

O objeto deixa de representar um intervalo válido.

---

## Outro exemplo (estrutura de dados)

Lista encadeada:

class Node {  
    Node next;  
}

Representation invariants possíveis:

1. a lista não pode ter ciclos  
2. o último nó aponta para null  
3. todos os nós são alcançáveis a partir do head

Essas regras mantêm a **estrutura interna consistente**.

---

# 2️⃣ Abstraction Invariant

### Definição

Um **abstraction invariant** define uma propriedade que deve ser verdadeira **no nível conceitual do objeto**.

Ou seja:

regras sobre O QUE o objeto representa

não necessariamente **como ele é implementado**.

---

## Exemplo

Conta bancária:

class BankAccount {  
    private double balance;  
}

Abstraction invariant:

balance ≥ 0

Essa regra pertence ao **conceito de conta bancária**, não à implementação.

---

# 3️⃣ Diferença fundamental

|Tipo|Foco|
|---|---|
|Representation invariant|implementação interna|
|Abstraction invariant|significado conceitual|

---

## Exemplo comparativo

Sistema de fração matemática:

class Fraction {  
    int numerator;  
    int denominator;  
}

### Representation invariant

denominator ≠ 0

### Abstraction invariant

a fração representa um número racional válido

---

# 4️⃣ Representation Invariant em estruturas de dados

Estruturas clássicas possuem invariantes internos muito rigorosos.

Exemplo:

### Binary Search Tree

Invariante:

left subtree < node < right subtree

Esse é um **representation invariant** da árvore.

---

# 5️⃣ Representation Invariant em Hash Tables

Em uma tabela hash:

cada chave deve mapear para exatamente um bucket

Outro exemplo:

não pode haver duplicação de chave

---

# 6️⃣ Representation Invariant em sistemas críticos

Sistemas críticos (aviação, bancos, sistemas médicos) dependem muito disso.

Exemplo:

sistema de voo:

fuel ≥ 0  
altitude ≥ 0  
velocity ≥ 0

Se um desses invariantes falhar:

o sistema entra em **estado inválido**.

---

# 7️⃣ Relação com Encapsulation

Encapsulation protege invariantes.

Se atributos forem públicos:

account.balance = -500

o **abstraction invariant** é violado.

Por isso usamos:

private

e métodos controlados.

---

# 8️⃣ Formalização matemática

Invariantes podem ser expressos como:

Invariant(object_state) = true

Após qualquer operação válida:

operation(state) → new_state

deve continuar:

Invariant(new_state) = true

---

# 9️⃣ Relação com contratos

Na metodologia **Design by Contract** temos:

|Elemento|Função|
|---|---|
|Precondition|requisito antes do método|
|Postcondition|condição após execução|
|Invariant|sempre verdadeiro|

Esse conceito foi desenvolvido por  
Bertrand Meyer ao criar a linguagem Eiffel.

---

# 🔟 Exemplo completo

class Rectangle {  
  
    private int width;  
    private int height;  
  
    public Rectangle(int width, int height) {  
        if(width <= 0 || height <= 0)  
            throw new IllegalArgumentException();  
        this.width = width;  
        this.height = height;  
    }  
  
}

Invariantes:

width > 0  
height > 0

---

# 11️⃣ Resumo final

|Conceito|Significado|
|---|---|
|Invariant|condição que sempre deve ser verdadeira|
|Representation Invariant|regra da estrutura interna|
|Abstraction Invariant|regra do conceito representado|

Eles garantem:

consistência  
integridade  
correção lógica

em sistemas complexos.