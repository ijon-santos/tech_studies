# 📌 Definição Formal

No contexto de programação, **plataforma é o conjunto integrado de [[hardware]], [[sistema operacional]], [[runtime]] e [[API]]s que fornece o ambiente para execução e desenvolvimento de aplicações**.

Em termos arquiteturais:

> Plataforma = Infraestrutura de execução + Serviços + Interfaces de desenvolvimento

---

# 🧱 Camadas Envolvidas

Uma plataforma normalmente envolve:

1️⃣ **Hardware**  
CPU (x86, ARM), memória, disco.

2️⃣ **Sistema Operacional**  
Ex: Linux, Windows, macOS.

3️⃣ **Runtime / Máquina Virtual**  
Ex: JVM do Java, CLR do C#.

4️⃣ **Bibliotecas e APIs**  
Funções que o desenvolvedor utiliza.

5️⃣ **[[Ferramentas de Desenvolvimento]]**  
SDKs, compiladores, depuradores.

---

# 🎯 Exemplos Concretos de Plataforma

---

## ☕ Plataforma [[Java]]

A plataforma Java inclui:

- [[JVM]]
    
- APIs padrão
    
- [[JDK]]
    
- Modelo de execução “[[Write Once, Run Anywhere]]”
    

Ela abstrai o sistema operacional.

---

## 🟣 Plataforma [[.NET]]

Baseada no CLR, fornece:

- [[Runtime]]
    
- Bibliotecas extensas
    
- Integração forte com [[Windows]] e cloud
    

---

## 🐧 Plataforma [[Linux]]

Inclui:

- [[Kernel]]
    
- [[Syscalls]]
    
- [[Bibliotecas C]]
    
- Ambiente [[POSIX]]
    

Programar em C para Linux significa usar essa plataforma.

---

## 📱 Plataforma [[Android]]

Inclui:

- Kernel Linux modificado
    
- Runtime ART
    
- SDK Android
    
- APIs específicas de mobile
    

🟣 Plataforma [[macOS]], [[iOS]] , [[watchOS]] , [[tvOS]] , [[visionOS]]

- Todas baseadas no núcleo **Darwin (Unix/BSD)**
    
- Runtime [[Objective-C]] / [[Swift]]
    
- SDK via [[Xcode]]
    
- APIs [[Cocoa]]
---

# 🧠 Diferença Entre Linguagem e Plataforma

Linguagem ≠ Plataforma.

Exemplo:

- Java é linguagem.
    
- Plataforma Java é JVM + APIs + ferramentas.
    

Python:

- Linguagem.
    
- Plataforma Python = CPython + bibliotecas + pip + runtime.
    

---

# 🏗️ Plataforma como Abstração

Plataformas fornecem:

- Padronização
    
- Portabilidade
    
- Segurança
    
- Gerenciamento de recursos
    
- Redução de complexidade
    

Elas criam um **ambiente previsível de execução**.

---

# 🔄 Plataforma vs [[Framework]]

Não são a mesma coisa.

- **Plataforma** → Ambiente completo.
    
- **Framework** → Estrutura dentro da plataforma.
    

Exemplo:

- Spring Boot é framework.
    
- Java é plataforma.
    

---

# 📊 Classificações de Plataforma

### 1️⃣ [[Plataforma de Sistema]]

Ex: Linux, Windows.

### 2️⃣ [[Plataforma de Execução]]

Ex: JVM, CLR.

### 3️⃣ [[Plataforma Cloud]]

Ex: [[AWS]]- Amazon Web Services
    
- Microsoft Azure
    
- Google Cloud Platform

### 4️⃣ [[Plataforma Mobile]]

Ex: [[Android]].

---

# 🎯 Por que isso é importante para você em ADS

Entender plataforma permite:

- Escolher tecnologia correta
    
- Entender portabilidade
    
- Compreender dependências
    
- Projetar sistemas multiplataforma
    
- Avaliar custo de migração
    

Arquitetura moderna é sobre escolher a plataforma correta.

---

# 📌 Definição Final Sintetizada

Plataforma é:

> Um ecossistema tecnológico completo que provê ambiente, serviços e abstrações para desenvolver e executar software de forma padronizada.