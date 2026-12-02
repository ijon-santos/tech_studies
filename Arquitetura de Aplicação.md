**Arquitetura de Aplicação** é a disciplina que define **como uma aplicação específica é estruturada internamente** — seus módulos, camadas, responsabilidades, dependências e fluxos — para atender aos requisitos funcionais e, principalmente, aos **atributos de qualidade** (manutenibilidade, testabilidade, desempenho, segurança).

---

# 🧠 Definição operacional

É o **conjunto de decisões estruturais internas** de uma aplicação:

- Como o código é organizado (camadas/módulos)
- Como as dependências fluem
- Onde ficam regras de negócio
- Como a aplicação interage com dados e interfaces

👉 Se a _arquitetura de software_ decide “**que tipo de sistema eu tenho**”,  
👉 a _arquitetura de aplicação_ decide “**como esse sistema é construído por dentro**”.

---

# 🏗️ ESTRUTURA TÍPICA (camadas clássicas)

Uma decomposição comum (não única):

```
Interface (Controller / View)        ↓Aplicação (Use Cases / Services)        ↓Domínio (Regras de Negócio)        ↓Infraestrutura (Banco, APIs externas)
```

### 🔹 Interface

- Recebe entrada (HTTP, UI, CLI)
- Valida superficialmente
- Encaminha para casos de uso

### 🔹 Aplicação

- Orquestra fluxos
- Implementa _use cases_ (ex: “criar pedido”)
- Não contém regra de negócio profunda

### 🔹 Domínio

- Entidades
- Regras de negócio
- Invariantes

### 🔹 Infraestrutura

- Banco de dados
- APIs externas
- Mensageria

---

# 🧩 ESTILOS DE ARQUITETURA DE APLICAÇÃO

## 1. [[MVC]] (clássico)

- Separa interface, controle e dados
- Ex: Spring MVC

## 2. [[Arquitetura em Camadas (Layered)]]

- Controller → Service → Repository
- Muito usada em sistemas corporativos

## 3. [[Clean Architecture]]

Referência: Clean Architecture

Princípio central:

- **Dependências sempre apontam para dentro (domínio)**

## 4. [[Hexagonal (Ports & Adapters)]]

- Isola domínio de tecnologias externas
- Permite trocar banco/API sem impacto

## 5. [[Onion Architecture]]

- Variante da Clean, com foco em camadas concêntricas

---

# ⚙️ ELEMENTOS FUNDAMENTAIS

## 🔹 [[Módulos]]

Divisão lógica do sistema (ex: usuários, pagamentos)

## 🔹 [[Camadas]]

Separação por responsabilidade

## 🔹 [[Interfaces/Contratos]]

Definem comunicação entre partes

## 🔹 [[DTOs (Data Transfer Objects)]]

Objetos para transporte de dados entre camadas

## 🔹 [[Repositórios/DAO]]

Acesso a dados

---

# 🎯 ATRIBUTOS DE QUALIDADE (impacto direto)

Arquitetura de aplicação é principalmente sobre:

- **Manutenibilidade** → código fácil de alterar
- **Testabilidade** → facilidade de testar isoladamente
- **Evolutividade** → adaptação a mudanças
- **Desacoplamento** → baixo impacto entre partes

---

# 🔁 FLUXO REAL (exemplo típico)

```
HTTP Request   ↓Controller   ↓Use Case (Service)   ↓Domain (regras)   ↓Repository (DAO)   ↓Banco de Dados
```

---

# 🧠 PRINCÍPIOS ESTRUTURANTES

## 🔑 [[SOLID]] (base obrigatória)

- SRP (responsabilidade única)
- DIP (inversão de dependência)

## 🔑 Separação de responsabilidades

## 🔑 Baixo acoplamento

## 🔑 Alta coesão

---

# 🧬 CONHECIMENTOS CORRELATOS

Para dominar arquitetura de aplicação:

- [[Modelagem de domínio (DDD)]]
- [[Testes (unitários, integração)]]
- [[Design de APIs]]
- [[Persistência (ORMs como Hibernate)]]
- [[Frameworks]] (ex: Spring Boot)

---

# ⚠️ ERROS COMUNS (nível profissional)

- “Service gordo” (lógica espalhada)
- Domínio anêmico (sem regras reais)
- Dependência direta de framework
- Misturar infraestrutura com regra de negócio

---

# 🧭 COMO TOMAR DECISÕES

Você escolhe a arquitetura com base em:

- Complexidade do domínio
- Tamanho da equipe
- Expectativa de mudança
- Requisitos de performance

Exemplo:

- Sistema simples → Layered/MVC resolve
- Sistema complexo → Clean/Hexagonal

---

# 📜 EVOLUÇÃO NATURAL

A maioria dos sistemas segue esse caminho:

1. MVC simples
2. Camadas (Service/Repository)
3. Problemas de acoplamento
4. Migração para Clean/Hexagonal

---

# 🔮 VISÃO FUTURA

Arquitetura de aplicação está evoluindo para:

- **[[Domain-centric design (DDD profundo)]]**
- Integração com IA
- [[Sistemas Orientados a Eventos]]
- Backend desacoplado de frontend (headless)

---

# 📌 RESUMO

Arquitetura de aplicação é:

👉 A **estrutura interna** da aplicação  
👉 Baseada em **camadas, módulos e regras claras**  
👉 Guiada por **qualidade e evolução**  
👉 Implementada via estilos como MVC, Clean, Hexagonal