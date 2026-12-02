
[[História da Programação Orientada a Objetos]]
[[Instanciação]]
[[Objeto]]
[[Classes]]
[[Atributos (POO)]]
[[Construtor]]
[[Métodos]]
[[Encapsulamento]]

# 📌 1️⃣ O que é POO 

**POO é um [[Paradigmas de Programação]] baseado na modelagem de sistemas como composições de objetos que encapsulam estado e comportamento.**

Um objeto é:
- Uma **entidade com identidade**
- Que possui **estado (dados)**
- E **comportamento (métodos)**
- Interage por meio de **mensagens (chamadas de método)**

POO não é “usar classe”.  
POO é uma **forma de organizar complexidade**.

---
Benefícios da POO
- traz os conceitos do mundo real para a programação
- criar objetos com responsabilidades específicas
- modularização (dividido em peças independentes, é muito mais fácil isolar erros)
- reutilização (pode criar moldes "classes")
- manutenção e escalabilidade (encapsulamento protege os dados internos do objeto)
- abstração (Foca apenas nos detalhes relevantes para o problema atual)
- padrões
- agilidade e flexibilidade (O polimorfismo permite que diferentes objetos respondam à mesma mensagem de formas diferentes.)


---

# Entidade diferente de Objeto
## 1. Entidade (Modelo Relacional)

A entidade é um conceito do <span style="background:#fff88f">Modelo Entidade-Relacionamento (MER)</span>. Ela foca puramente na **persistência dos dados**.
- **Foco:** O que precisa ser guardado.
- **Estado:** É definida por atributos (colunas em uma tabela).
- **Identificação:** Depende de uma **Chave Primária** (ID) para ser única.
- **Onde vive:** No Banco de Dados.
- **Exemplo:** Uma entidade `CLIENTE` com os campos `id`, `nome` e `email`. **<span style="background:#fff88f">Ela não "faz" nada, apenas "é" um registro.</span>**
## 2. Objeto (Programação Orientada a Objetos)

<span style="background:#fff88f">O objeto é uma instância</span> de uma classe. Ele combina **dados e comportamento**.
- **Foco:** O que a coisa faz e o que ela sabe.
- **Estado e Comportamento:** Possui atributos (campos) e **métodos** (funções).
- **Identificação:** Possui identidade própria na memória do computador, independentemente dos valores que carrega.
- **Onde vive:** Na memória RAM durante a execução do sistema.
- **Exemplo:** Um objeto `Cliente` que, além de ter `nome` e `email`, possui um método `enviarEmail()` ou `validarCPF()`.
---

### Tabela Comparativa

|**Característica**|**Entidade**|**Objeto**|
|---|---|---|
|**Contexto**|Banco de Dados (SQL/Modelagem)|Desenvolvimento (Java, Python, C#)|
|**Composição**|Apenas Atributos|Atributos + Métodos (Lógica)|
|**Objetivo**|Armazenamento persistente|Execução de lógica de negócio|
|**Relacionamento**|Chaves Estrangeiras (FK)|Associações, Herança e Polimorfismo|

Se o objeto é o "carro" que está na rua, a classe é a **planta técnica** (o projeto) na fábrica.

Pense na classe como um **molde** ou uma **abstração** que define o que os objetos daquela categoria terão e farão.

---

## Anatomia de uma Classe

Uma classe é composta basicamente por três partes principais (muito visíveis no **Diagrama de Classes da UML**):

1. **Nome:** A identificação da classe (ex: `Produto`, `ContaBancaria`).
    
2. **Atributos (Dados):** As características ou estados (ex: `preco`, `saldo`, `titular`).
    
3. **Métodos (Comportamento):** O que ela faz (ex: `aplicarDesconto()`, `sacar()`).
    

---

## Classe vs. Objeto: A Diferença Prática

É comum confundir os dois no início, mas a regra é simples:

- **Classe:** É única e estática. É o código que você escreve (`public class Aluno { ... }`).
    
- **Objeto:** É a **instância**. Você pode criar 1.000 objetos (alunos diferentes) a partir de uma única classe.
    

### Exemplo em Java:

[[Java]]

```
// Isso é a CLASSE (o molde)
public class Carro {
    String modelo;
    int ano;

    void acelerar() {
        System.out.println("O carro está acelerando...");
    }
}

// Isso é a criação do OBJETO (a instância)
Carro meuCarro = new Carro(); 
meuCarro.modelo = "Alienware Mobile"; // Atribuindo valor ao objeto
```
--

---

## Por que usamos Classes? (Vantagens)

- **Reutilização:** Você escreve a lógica uma vez e cria quantos objetos precisar.
    
- **Encapsulamento:** Você pode "esconder" detalhes internos da classe (usando `private`) e mostrar apenas o necessário.
    
- **Padronização:** Garante que todo "Cliente" no seu sistema tenha obrigatoriamente um CPF e um Nome, por exemplo.

---
# 🧠 2️⃣ Fundamentos Teóricos

POO surge como resposta a problemas da programação procedural:

Problemas do modelo procedural:

- Acoplamento excessivo
- Funções manipulando estruturas globais
- Dificuldade de manutenção
- Baixa escalabilidade conceitual

A POO introduz:

- Encapsulamento
- Modularidade
- Abstração
- Extensibilidade
---
# 🧱 3️⃣ Os 4 Pilares Clássicos

## 1️⃣ [[Encapsulamento]]

**Esconder detalhes internos e expor apenas uma interface controlada.**

Exemplo conceitual:

class Conta {  
    private double saldo;  
  
    public void depositar(double valor) {  
        if (valor > 0) saldo += valor;  
    }  
}

O saldo não pode ser alterado diretamente.  
Isso protege invariantes.

📌 Encapsulamento é proteção de integridade.

Muitos desenvolvedores acreditam que encapsular é apenas colocar `private` nos atributos e gerar `getters` e `setters`. No entanto, o verdadeiro encapsulamento protege a **integridade do estado** do objeto.

---
## 2️⃣ [[Abstração]]

É a representação de um objeto do mundo real em forma de código.
Representar apenas o que é relevante para o domínio.

Exemplo:

- Um objeto “Carro” não precisa modelar cada parafuso.
- Ele precisa modelar comportamento relevante: acelerar, frear.

Abstração reduz ruído cognitivo.

---
## 3️⃣ [[Herança]]

Permite reutilização e especialização.
Permite crair uma classe baseada em outra classe existente, herdando seus atributos e métodos
Isso promove a reutilização de código e a criação de hierarquias de classes.

class Animal {  
    void emitirSom() {}  
}  
  
class Cachorro extends Animal {  
    void emitirSom() { System.out.println("Latido"); }  
}

Mas atenção:

👉 Herança excessiva causa rigidez arquitetural.  
Hoje prefere-se **composição sobre herança**.

---
## 4️⃣ [[Polimorfismo]]

Capacidade de tratar objetos diferentes por uma interface comum.
Permite que objetos de diferentes classes sejam tratados de maneira uniforme através de uma classe base comum. 

Animal a = new Cachorro();  
a.emitirSom();

O comportamento real depende da implementação concreta.

📌 Polimorfismo reduz acoplamento.

---
# 🧬 4️⃣ Conceitos Avançados


## 🔹 4.1 Acoplamento e Coesão

- **Baixo acoplamento** → módulos independentes
- **Alta coesão** → responsabilidades bem definidas
POO bem feita maximiza ambos.
---
## 🔹 4.2 Princípio da Responsabilidade Única (SRP)

Uma classe deve ter apenas um motivo para mudar.
Isso não é sintaxe — é arquitetura.

---
## 🔹 4.3 Inversão de Dependência

Dependa de abstrações, não de implementações.

Errado:

Pagamento p = new PagamentoCartao();

Correto:

Pagamento p = new PagamentoCartao(); // via interface

Isso permite substituição futura.

---
## 🔹 4.4 Composição

Preferir:

class Carro {  
    private Motor motor;  
}

em vez de:

class Carro extends Motor

Composição gera flexibilidade.

---
# 🏗️ 5️⃣ POO no Mundo Real (Mercado 2026)

Linguagens fortemente OO:

- [[Java]]
- [[C#]]

Multiparadigma (OO + funcional):

- [[Python]]
- [[JavaScript]]

POO continua dominante em:

- Backend corporativo
- Sistemas complexos
- Arquitetura de microsserviços
- Frameworks como **[[Spring Boot]]**

---
# ⚙️ 6️⃣ Relação com Runtime

POO depende fortemente de:

- Heap (objetos vivem no heap)
- Stack (chamadas de método)
- Garbage Collection
- Dispatch dinâmico (resolução de método em runtime)

Polimorfismo é resolvido via:

- Virtual method tables
- Dynamic dispatch

Isso conecta diretamente POO com arquitetura de runtime.

---
# 🧩 7️⃣ Erros Comuns em POO

1. Criar classes demais.
2. Herança profunda.
3. Violação de encapsulamento.
4. “God Object” (classe que faz tudo).
5. Confundir modelagem de banco com modelagem de domínio.

---
# 🎯 8️⃣ POO Moderna vs POO Clássica

Hoje a engenharia moderna combina:

- POO
- Programação funcional
- Imutabilidade
- Clean Architecture
- DDD (Domain Driven Design)

POO isolada não resolve arquitetura.  
Ela é ferramenta.

---
# 📐 9️⃣ Modelo Mental Correto

POO não é:

> “Classe com atributos e métodos.”

POO é:

> Modelar responsabilidades, contratos e interações de forma controlada.

---
# 🏁 10️⃣ O Nível Que Diferencia Profissionais

Se você quer dominar POO de verdade:

1. Entenda modelagem de domínio.
2. Estude SOLID profundamente.
3. Aprenda padrões de projeto (GoF).
4. Entenda como o runtime executa objetos.
5. Estude DDD.

Quem entende isso:

- Escreve código escalável.
- Reduz dívida técnica.
- Constrói sistemas duráveis.

[[Programação Orientada a Objetos]]
[[Programação Orientada a Objetos]]


[[Programação Orientada a Objetos]]
[[Programação Orientada a Objetos]]
Object-Oriented Programming