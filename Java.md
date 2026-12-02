
# Origem 

## 📍 Contexto Histórico (Início dos anos 1990)

O Java surgiu na primeira metade da década de 1990, dentro da empresa **[[Sun Microsystems]]**, com o objetivo inicial de criar uma linguagem para dispositivos eletrônicos embarcados (set-top boxes, TVs interativas, eletrodomésticos inteligentes).

Na época, o mercado era dominado por linguagens como **C e C++**, que exigiam gerenciamento manual de memória e eram fortemente dependentes do sistema operacional.

A proposta era ambiciosa: criar uma linguagem:

- **Orientada a objetos** ([[Programação Orientada a Objetos]])
- **Segura**
- **Portável .**
	- exemplo: O Oracle SQL Developer é distribuído como um arquivo `.zip` que você descompacta e executa diretamente — sem instalador. Isso é possível porque é construído em Java (e usa a JVM). Você pode andar com um pendrive se vc quiser.
- **Independente de plataforma**
---
## 👨‍💻 O Criador

O principal responsável pelo projeto foi **[[James Gosling]]**, engenheiro da Sun, conhecido como o "pai do Java".
Ele iniciou o desenvolvimento em 1991, junto com uma equipe chamada **Green Team**, composta também por:
- [[Patrick Naughton]]
- [[Mike Sheridan]]
---
## 🧪 O Projeto Green

O projeto interno recebeu o nome de **Green Project**.

A primeira versão da linguagem foi chamada de **Oak**, nome inspirado em um carvalho visível da janela do escritório de Gosling.

Porém, o nome já estava registrado por outra empresa. Em 1995, o nome foi alterado para **Java**, supostamente inspirado no café Java (Indonésia), uma referência ao hábito da equipe de consumir café.

---
## 🌍 A Grande Virada: A Web

Inicialmente, o foco não era a internet.

Mas em 1994–1995, com a explosão da [[World Wide Web]], a equipe percebeu que Java tinha o encaixe perfeito para aplicações web, especialmente com os chamados **[[applets]]** (pequenos programas executados no navegador).
Em 1995, o Java foi oficialmente lançado ao público.

---
# Edições clássicas do Java

## 1️⃣ Java SE ([[JSE]])
**Java Standard Edition** é a **base de todo o ecossistema Java**.

É usada para:
- aplicações desktop    
- aplicações backend básicas    
- ferramentas de desenvolvimento    
- base para outras edições    

Inclui:
- **Java Virtual Machine**
- **Java Runtime Environment**
- **Java Development Kit**
- bibliotecas padrão (coleções, IO, rede, etc.)

👉 Tudo em Java começa com **Java SE**.

---
## 2️⃣ Java EE ([[JEE]])
**Java Enterprise Edition** é a edição voltada para **sistemas corporativos de grande escala**.

Usada para:
- aplicações web
- APIs REST
- sistemas bancários
- sistemas distribuídos

Principais tecnologias:
- Servlets
- JSP
- JPA
- EJB
- Web Services

Hoje ela evoluiu para:
➡️ **Jakarta EE**

---
## 3️⃣ Java ME ([[JME]])

**Java Micro Edition** foi criada para **dispositivos com poucos recursos**.

Usada historicamente em:
- celulares antigos
- set-top boxes
- dispositivos embarcados
- eletrônicos pequenos

Hoje perdeu importância porque:
- smartphones usam **Android**
- IoT usa outras plataformas.    
---
# Resumo definitivo

| Edição                   | Uso                                   |
| ------------------------ | ------------------------------------- |
| **Java SE**              | Base da linguagem e aplicações gerais |
| **Java EE / Jakarta EE** | Sistemas corporativos e web           |
| **Java ME**              | Dispositivos pequenos e embarcados    |

---
✅ **Regra mental simples**

- **SE** → padrão    
- **EE** → empresarial
- **ME** → micro dispositivos
---
💡 Como você está estudando **ADS e Java**, o caminho natural é:
1️⃣ dominar **Java SE**  
2️⃣ aprender **Spring (substituiu muito do Java EE)**  
3️⃣ entender **Jakarta EE** conceitualmente

---
# 📊 Comparação Direta

|Edição|Foco|Complexidade|Uso Atual|
|---|---|---|---|
|Java SE|Base|Baixa/Média|Muito usada|
|Jakarta EE|Enterprise|Alta|Muito usada|
|Java ME|Embarcados|Baixa|Nicho|
Outras edições

[[Java Card]]
[[JavaFX]]

---
# 🎯 O que importa para você em ADS

Em 2026, concentre-se em:

- **Java SE** (fundamentos)
- Conceitos de **Jakarta EE**
- Frameworks modernos como Spring

Java ME é mais específico para IoT.

--------
# ☕ Java Runtime Environment (JRE)

## 📌 Definição Técnica

O **Java Runtime Environment (JRE)** é o **ambiente necessário para executar aplicações Java**, mas **não para desenvolvê-las**.

Ele contém:
- **JVM (Java Virtual Machine)**
- Bibliotecas padrão (Java API)
- Arquivos de suporte necessários para rodar aplicações

Ele **não contém compilador**.

---
# 🧠 Estrutura Interna

A arquitetura do JRE pode ser entendida assim:

Aplicação (.class / .jar)  
        ↓  
      JVM  
        ↓  
Bibliotecas padrão (Java API)  
        ↓  
Sistema Operacional

---
# 🔎 Componentes Principais

## 1️⃣ [[JVM]] (Java Virtual Machine)

É o motor de execução.

Responsável por:
- Carregar classes (ClassLoader)
- Verificar bytecode
- Gerenciar memória (Heap, Stack)
- Executar código
- Garbage Collection
- JIT Compilation

**A JVM é onde realmente ocorre a execução.**

---
## 2️⃣ Bibliotecas Padrão (Java API)

Pacotes como:
- `java.lang`
- `java.util`
- `java.io`
- `java.net`

Sem essas APIs, a JVM sozinha não seria útil.

---
# 📦 Relação entre [[JDK]], JRE e JVM

## 🔹 [[JVM]]
Motor de execução.
## 🔹 [[JRE]]
JVM + Bibliotecas padrão.
## 🔹 Java Development Kit (JDK)
JRE + ferramentas de desenvolvimento:

- `javac` (compilador)
- `javadoc`
- `jdb`
- Ferramentas de build

📌 Desenvolvedor instala JDK.  
📌 Usuário final precisa apenas do JRE (em versões antigas).

### O Fluxo Corrigido (Passo a Passo)

1. **Instalação**: Você instala o **JDK** porque ele é o kit completo que contém o compilador e a **JRE**.
2. **Escrita**: Você escreve o seu **código-fonte** (arquivo `.java`).
3. **Compilação**: O compilador `javac` (que vem no JDK) converte seu texto em **bytecode** (arquivo `.class`).
4. **Distribuição**: Você envia esse **bytecode** para qualquer máquina.
5. **Execução (Onde a JRE entra)**: A máquina que recebe o programa precisa ter a **JRE** instalada.
6. **Tradução Final**: Dentro da JRE, a **JVM** lê o bytecode e o traduz instantaneamente para a linguagem de máquina específica daquele processador (Intel, AMD, ARM).

---
### Resumo das responsabilidades

- **JDK**: Ferramenta do **Desenvolvedor** (contém o `javac`).
- **JRE**: Ferramenta do **Usuário/Sistema** (ambiente necessário para o programa "existir" enquanto roda).
- **JVM**: O **Tradutor** interno que garante que o código rode em qualquer lugar.    
- **Bytecode**: A **Linguagem Universal** do Java que só a JVM entende.

---
# ⚠️ Situação Atual (Importante para 2026)

Desde o Java 9:
- A [[Oracle]] não distribui mais JRE separado.
- O JDK já inclui tudo.
- Hoje normalmente se instala apenas o JDK.
Ou seja:

👉 Conceitualmente o JRE existe.  
👉 Comercialmente ele não é mais distribuído separadamente.

---
# 🏗️ Papel do JRE na Arquitetura

Ele garante:

- Portabilidade (Write Once, Run Anywhere)
- Segurança (sandboxing, verificação de bytecode)
- Gerenciamento automático de memória
- Independência do sistema operacional
Sem o JRE, Java seria apenas uma linguagem compilada comum.
---
## 🧠 A Inovação Técnica
A grande revolução do Java foi o conceito:

> **"[[Write Once, Run Anywhere]]" ([[WORA]])**

Isso foi possível graças à **Java Virtual Machine ([[JVM]])**:

1. O código Java é compilado para **[[bytecode]]**
2. O bytecode roda na JVM
3. A JVM existe para múltiplos sistemas operacionais
Ou seja, o mesmo programa pode rodar em:
- Windows
- Linux
- macOS
- Mainframes
Sem recompilação.
---
## 📈 Crescimento e Consolidação

Nos anos 2000, Java tornou-se dominante em:
- Sistemas corporativos (Enterprise)
- Servidores de aplicação
- Bancos
- Telecom
- Android (posteriormente)

Em 2010, a **[[Oracle Corporation]]** adquiriu a Sun Microsystems e passou a controlar oficialmente o desenvolvimento da linguagem.

---
## 🏗 Marcos Importantes

| Ano   | Evento                                        |
| ----- | --------------------------------------------- |
| 1991  | Início do projeto (Oak)                       |
| 1995  | Lançamento oficial do Java                    |
| 1998  | Java 2 (expansão enterprise)                  |
| 2006  | Java torna-se parcialmente open source        |
| 2010  | Oracle adquire a Sun                          |
| 2014  | Java 8 (Lambdas – grande revolução funcional) |
| 2017+ | Novo ciclo de releases a cada 6 meses         |

---
## 🎯 Impacto Histórico
Java moldou:
- O modelo moderno de [[máquinas virtuais]]    
- A padronização de aplicações corporativas
- O conceito de [[sandbox de segurança]]
- A cultura de linguagens portáveis
Além disso, inspirou o surgimento de linguagens que rodam na JVM, como:
- [[Kotlin]]
- [[Scala]]
- [[Groovy]]
# 📌 1. Tipo de linguagem
- **Compilada e interpretada** → o código Java é compilado para **bytecode** (`.class`) que roda na **Java Virtual Machine (JVM)**.
- **Alto nível** → abstrai detalhes de hardware, mas mantém controle sobre memória e objetos.
- **Multiparadigma, mas principalmente OO** → suporta:
    - **Orientação a objetos** (classes, herança, polimorfismo, [[Encapsulamento]]).
    - **Programação funcional** (desde Java 8: lambdas, streams).
    - **Imperativa / procedural** (em métodos e blocos de código).
---
# 📌 2. Tipagem
- **Tipagem estática** → o tipo das variáveis deve ser declarado no momento da criação (`int x = 10`).
- **Tipagem forte** → coerção automática limitada, erros de tipo detectados em **tempo de compilação**.
- **Generics** → permitem criar classes e métodos genéricos (`List<String>`).
---
# 📌 3. Sintaxe e legibilidade
- Sintaxe **estrita e estruturada**, derivada de [[C]]/[[C++]] (usa chaves `{}` para blocos de código).
- Regras claras de **declaração de variáveis, métodos e classes**.
- Código mais verboso que [[Python]], mas extremamente legível e consistente para grandes sistemas.
Exemplo de lambda (Java 8+):

`List<Integer> squares = numbers.stream()                                .map(n -> n * n)                                .collect(Collectors.toList());`

---
# 📌 4. Estruturas de dados nativas

- **[[Tipos Primitivos em Java]]**: `int`, `long`, `float`, `double`, `char`, `boolean`, `byte`, `short`.
- [[String em Java]]
- **Classes wrapper**: `Integer`, `Double`, `Boolean` (permitem uso em coleções).
- **Coleções ([[Java Collections Framework]])**:
    - `List` → [[ArrayList]], LinkedList
    - `Set` → HashSet, TreeSet
    - `Map` → HashMap, TreeMap
    - `Queue` → PriorityQueue, LinkedList
- **[[Arrays em Java]]** → estruturas de tamanho fixo, tipo homogêneo.
---
[[Operadores Aritméticos em Java]]
[[Operadores Relacionais e Lógicos em Java]]
[[Estruturas Condicionais em Java]]
[[Laços de Repetição em Java]]
[[Casting em Java]]
[[Compilando em Java]]

---
# 📌 5. [[Programação Orientada a Objetos]]
- **Classes e objetos** → base do Java.    
- **[[Herança]]** → `extends`.
- **[[Polimorfismo]]** → métodos sobrecarregados (`overload`) e sobrescritos (`override`).
- **[[Encapsulamento]]** → `private`, `protected`, `public`.
- **Interfaces e [[Classe Abstrata]]** → contratos e design flexível.
- **[[Pacotes]]** → organização modular (`java.util`, `java.io`).
---
# 📌 6. Funções / Métodos e programação funcional
- **[[Métodos]]** → blocos de código dentro de classes.
- **[[Lambdas]]** → funções anônimas ([[Java 8+]]).
- **[[Streams API]]** → manipulação funcional de coleções (`filter`, `map`, `reduce`).
- **[[Optional]]** → tratamento de valores nulos de forma segura.
---
# 📌 7. Gerenciamento de memória
- **[[Garbage Collection]] (GC)** → coleta automática de memória não usada.
- [[JVM]] gerencia [[Heap]] e [[Stack]], liberando o programador do controle manual.
- Tipos primitivos alocados na **stack**, objetos na **heap**.
---
# 📌 8. Bibliotecas e modularidade
- **[[Java Standard Library]]** → extensa, incluindo:
    - `java.lang` → classes básicas (String, Math, Object)
    - `java.util` → coleções, data/hora, utilitário
    - `java.io` → leitura/escrita de arquivos
    - `java.net` → rede e sockets
    - `java.sql` → bancos de dados
- **Modularidade** → pacotes e módulos ([[Java 9+]] com `module-info.java`)
---
# 📌 9. Tipos de execução
- **Bytecode JVM** → independente da plataforma: “write once, run anywhere”.
- **Portabilidade total** → qualquer máquina com JVM roda o mesmo código.
- **JIT Compiler (Just-In-Time)** → otimização dinâmica de performance
---
# 📌 10. Tratamento de erros
- **Exceções** → hierarquia: `Throwable`, `Exception`, `RuntimeException`, `Error`.    
- **Checked Exceptions** → exigem tratamento obrigatório (`IOException`).
- **Unchecked Exceptions** → não obrigatórias (`NullPointerException`)
- Estrutura de controle: `try/catch/finally/throw/throws`.
---
# 📌 11. Concorrência e paralelismo
- **Threads nativas** → `Thread` e `Runnable`.
- **Executors framework** → gerenciamento de pools de threads.
- **Fork/Join framework** → paralelismo eficiente ([[Java 7+]]).
- **Streams paralelos** → processamentos funcionais paralelos (`parallelStream()`).
- **Concorrência avançada** → `java.util.concurrent` (locks, semáforos, queues thread-safe).
---
# 📌 12. Integração com outros sistemas
- **Banco de dados** → [[JDBC]], [[JPA]], [[Hibernate]].
- **Serviços web** → [[SOAP]], [[REST]], [[Spring Framework]].
- **Chamada de código nativo** → [[JNI]] (Java Native Interface).
- **Integração com outros idiomas** → [[Jython]] (Python), [[Groovy]], [[Kotlin]].
---
# 📌 13. Ferramentas de desenvolvimento
- **IDEs** → [[Eclipse]], [[IntelliJ IDEA]], [[NetBeans]], [[VS Code]] (com extensão), [[JDeveloper]] , [[MyEclipse]]
- **Depuração e profiling** → [[JVisualVM]], [[JConsole]], IDE integrada.
- **Testes** → [[JUnit]], [[TestNG]].
- **Build e dependências** → [[Maven]], [[Gradle]], [[Ant]].
---
# 📌 14. Características avançadas
- **Reflexão (Reflection)** → inspeciona classes, métodos e objetos em runtime.
- **Serialização / Deserialização** → salvar e carregar objetos (`Serializable`).
- **Annotations** → metadados para classes, métodos e atributos
- **Generics avançados** → parametrização de tipos
- **Programação funcional** → lambdas, streams, Optional, Predicate, Function.
- **Modularização avançada** → `module-info` e encapsulamento de pacotes (Java 9+).
---
# 📌 Resumo como especialista
O **Java** é uma **linguagem de alto nível, compilada para bytecode, orientada a objetos, multiparadigma e portátil**, projetada para **construção de sistemas grandes, escaláveis e seguros**.  
Para **ADS**, Java é essencial para:
- Desenvolvimento corporativo (sistemas financeiros, ERP, APIs).
- Aplicações web e mobile (via frameworks e Android).
- Multithreading e sistemas concorrentes.
- Preparação para padrões de arquitetura e boas práticas de engenharia de software.