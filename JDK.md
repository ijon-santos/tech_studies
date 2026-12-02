# ☕ Java Development Kit (JDK)

## 📌 Definição Formal

O **Java Development Kit (JDK)** é o **conjunto completo de ferramentas para desenvolver, compilar, testar e executar aplicações Java**.

Ele é a distribuição oficial da plataforma **Java** para desenvolvedores.

---

# 🧠 Estrutura Arquitetural

O JDK é composto por:

JDK  
 ├── JRE  
 │    ├── JVM  
 │    └── Bibliotecas padrão  
 ├── Compilador (javac)  
 ├── Ferramentas de build e debug  
 └── Utilitários

Ou seja:

> **JDK = JRE + Ferramentas de Desenvolvimento**

---

# 🔎 Componentes Principais

## 1️⃣ JVM (Java Virtual Machine)

Motor de execução do bytecode:

- Gerenciamento de memória
    
- Garbage Collector
    
- JIT Compiler
    
- ClassLoader
    

---
## 2️⃣ Compilador (javac)

<span style="background:#fff88f">Transforma:</span>

<span style="background:#fff88f">Arquivo .java → Bytecode (.class)</span>

<span style="background:#fff88f">Esse bytecode será executado pela JVM.</span>

<span style="background:#fff88f">O bytecode não é entendido pelo seu processador (Intel, AMD, M1), mas sim pela JVM. Ela interpreta ou traduz esse bytecode para a linguagem específica da máquina em tempo de execução.</span>


Observações importantes

- a JVM nunca "vê" o seu código-fonte (o texto que você escreve), apenas o bytecode compilado.
- O sistema operacional nem sabe o que é bytecode; ele só entende o que a JVM entrega para ele.


---

## 3️⃣ Ferramentas Inclusas

Algumas ferramentas importantes:

- `javac` → compilador
    
- `java` → executa aplicação
    
- `javadoc` → gera documentação
    
- `jdb` → debugger
    
- `jar` → empacotamento
    
- `jshell` → REPL interativo
    

---

# 📦 Distribuições do JDK

Hoje não existe apenas “um” JDK.

Principais distribuições:

- Oracle JDK
    
- OpenJDK
    
- Amazon Corretto
    
- Eclipse Adoptium
    

Todas são baseadas no OpenJDK.

---

# 🔄 Modelo Moderno de Versões

Desde 2017, o Java segue:

- Releases a cada 6 meses
    
- Versões LTS (Long Term Support)
    

Exemplos importantes:

- Java 8 (LTS histórica)
    
- Java 11 (LTS)
    
- Java 17 (LTS)
    
- Java 21 (LTS)
    

Empresas geralmente usam LTS.

---

# 🏗️ O Papel do JDK na Engenharia

O JDK permite:

- Construção de sistemas enterprise
    
- APIs REST
    
- Microsserviços
    
- Aplicações desktop
    
- Sistemas financeiros
    
- Aplicações cloud-native
    

Frameworks como:

- Spring Boot
    

dependem do JDK para compilar e executar.

---

# 📊 Comparação Conceitual

|Item|Função|
|---|---|
|JVM|Executar bytecode|
|JRE|Executar aplicações|
|JDK|Desenvolver aplicações|