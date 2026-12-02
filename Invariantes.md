## 📐 O que são Invariantes?

**Invariantes** são propriedades ou condições que **permanecem verdadeiras** durante toda a execução de um programa, em determinado contexto, independentemente das operações realizadas.

Em outras palavras: é algo que **não muda** e **deve sempre ser verdade** para que o sistema funcione corretamente.

---

## 🧠 Analogia do mundo real

Imagine uma **porta**:

- Invariante: "A porta só pode estar **aberta** ou **fechada**"
    
- Isso **nunca muda** — a porta não pode estar "meio aberta" ou "transparente"
    
- É uma regra que **sempre** se mantém
    

Se alguém disser "a porta está entreaberta", na verdade ela continua sendo uma porta (invariante se mantém), apenas descrevemos um estado.

---

## 💻 Invariantes em programação

Em [[Java]] e outras linguagens, invariantes aparecem em vários níveis:

### 1. **Invariantes de classe** (mais comum)

São regras que os objetos de uma classe devem sempre respeitar.

java

public class ContaBancaria {
    private double saldo;
    // INVARIANTE: saldo NUNCA pode ser negativo
    public void depositar(double valor) {
        if (valor > 0) {
            saldo += valor;
        }
    }
    public void sacar(double valor) {
        if (valor > 0 && valor <= saldo) {
            saldo -= valor;
        }
        // Se tentasse sacar mais que o saldo, quebraria a invariante
    }
}

A invariante aqui é: `saldo >= 0` **sempre**.

---

### 2. **Invariantes de loop**

Condições que se mantêm verdadeiras antes, durante e depois de cada iteração.

java

int soma = 0;
int i = 0;
// INVARIANTE: soma = soma dos primeiros i elementos
while (i < 10) {
    soma += i;
    i++;
}
// Ao final, soma = 0+1+2+...+9

Isso ajuda a provar que o loop está correto.

---

### 3. **Invariantes de estrutura de dados**

Estruturas como árvores binárias de busca têm invariantes:

- "Para qualquer nó, todos os valores à esquerda são menores, à direita são maiores"
    
- Isso **nunca pode ser violado**
    

java

class No {
    int valor;
    No esquerda;
    No direita;
    // INVARIANTE: esquerda.valor < valor < direita.valor (para todos os nós)
}

---

## 🔍 Por que invariantes são importantes?

### ✅ **Correção do programa**

Se você garante que as invariantes se mantêm, o programa se comporta de forma previsível.

### ✅ **Debugging mais fácil**

Se uma invariante é violada, algo está errado — você detecta bugs mais cedo.

### ✅ **Documentação viva**

Elas comunicam regras importantes para quem lê o código.

---

## 🛡️ Como garantir invariantes em Java?

### 1. **Encapsulamento** (private + getters/setters)

java

private int idade;
public void setIdade(int idade) {
    if (idade >= 0) {  // mantém invariante
        this.idade = idade;
    }
}

### 2. **Validação em construtores**

java

public Pessoa(int idade) {
    if (idade < 0) throw new IllegalArgumentException("Idade não pode ser negativa");
    this.idade = idade;
}

### 3. **Asserções** (para testes/debug)

java

double sacar(double valor) {
    assert saldo >= valor : "Invariante violada: saldo insuficiente";
    saldo -= valor;
    assert saldo >= 0 : "Invariante violada: saldo ficou negativo";
    return saldo;
}

### 4. **Programação por Contrato** (Design by Contract)

Bibliotecas como **Java Modeling Language (JML)** permitem especificar invariantes formalmente.

---

## ⚠️ Exemplo de violação de invariante

java

public class Data {
    private int dia, mes, ano;
    public void setDia(int dia) {
        this.dia = dia;  // ❌ Que invariante? E se dia = 35?
    }
}

A classe `Data` deveria garantir que `dia` está entre 1 e 31, dependendo do mês. Sem validação, a invariante é violada.

---

## 📌 Resumo para especialistas

|Tipo|Definição|Exemplo|
|---|---|---|
|**Invariante de classe**|Condição verdadeira para todas as instâncias|`saldo >= 0`|
|**Invariante de loop**|Verdade antes/durante/depois do loop|`soma = soma dos i primeiros`|
|**Invariante estrutural**|Propriedade da estrutura de dados|Árvore binária ordenada|
|**Pré-condição**|O que deve ser verdade antes do método|`valor > 0` no depósito|
|**Pós-condição**|O que deve ser verdade depois|`saldo = saldoAnterior + valor`|

---

