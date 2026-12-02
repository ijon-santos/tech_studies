# 🧠 Definição rigorosa

Arquitetura de software é o **conjunto de estruturas, decisões e trade-offs** que determinam:

- Componentes e suas responsabilidades
- Relações e fluxos entre eles
- Princípios que guiam evolução e governança

Uma referência clássica é o livro Software Architecture in Practice, que formaliza isso com base em qualidade e cenários.

---

# 🏗️ CAMADAS CONCEITUAIS (do macro ao micro)

## 1. 🌍 Nível Sistêmico (Arquitetura de Software)

Define o “tipo de sistema”:

- [[Monólito]]
- [[Microserviços]]
- [[Event-driven]]
- [[Serverless]]

Aqui entram decisões como:

- **Consistência vs disponibilidade** (vide [[CAP Theorem]])
- Estratégia de integração
- [[Topologia de deploy]]

---

## 2. 🧩 [[Arquitetura de Aplicação]]

Organização interna:

- [[MVC]]
- [[Clean Architecture]]
- [[Hexagonal (Ports & Adapters)]]

---

## 3. 🧱 Design (nível de código)

- [[Padrões de projeto]] (DAO, Factory, Strategy)
- Boas práticas (SOLID)

---

# ⚙️ ELEMENTOS FUNDAMENTAIS

## 🔹 Componentes

Unidades com responsabilidade clara:

- [[Serviços]]
- [[Módulos]]
- [[APIs]]

## 🔹 Conectores

Como os componentes se comunicam:

- [[HTTP / REST]]
- [[gRPC]]
- [[Mensageria]] (Kafka, RabbitMQ)

## 🔹 Dados

- Modelagem (relacional vs NoSQL)
- Consistência
- Governança

## 🔹 Infraestrutura

- [[Cloud]] (AWS, Azure, GCP)
- [[Containers]] (Docker, Kubernetes)

---

# 🎯 ATRIBUTOS DE QUALIDADE (o coração da arquitetura)

Você não projeta sistemas — você projeta **trade-offs entre qualidades**:

- [[Performance]]
- [[Escalabilidade]]
- [[Segurança]]
- [[Disponibilidade]]
- [[Manutenibilidade]]
- [[Testabilidade]]

Framework teórico clássico: SEI Software Engineering Institute

---

# 🧠 ESTILOS ARQUITETURAIS IMPORTANTES

## 🏢 Monólito

- Simples
- Forte acoplamento

## 🔗 Microserviços

- Independência
- Complexidade operacional

## ⚡ Event-Driven

- Alta escalabilidade
- Complexidade de consistência

## ☁️ Serverless

- Escala automática
- Dependência de fornecedor

---

# 📐 MODELOS E VISÕES

Arquitetura não é um diagrama só. Você usa múltiplas visões:

### Modelo 4+1 (Philippe Kruchten)

- Lógica
- Desenvolvimento
- Processo
- Física
- Cenários

---

# 🧬 PRINCÍPIOS E FUNDAMENTOS

## 🔑 Baixo acoplamento / Alta coesão

## 🔑 Separação de responsabilidades

## 🔑 Inversão de dependência

## 🔑 Idempotência (em sistemas distribuídos)

## 🔑 Observabilidade

---

# 🧠 CONHECIMENTOS CORRELATOS (obrigatórios)

Para dominar arquitetura, você precisa integrar várias áreas:

## 💻 Engenharia de Software

- Testes
- CI/CD
- Versionamento

## 🌐 Sistemas Distribuídos

- Consenso
- Latência
- Particionamento

Referência: Designing Data-Intensive Applications

## 🔐 Segurança

- OAuth
- Zero Trust

## 📊 Dados

- Data modeling
- Data pipelines

## ⚙️ DevOps

- Infraestrutura como código
- Observabilidade

---

# 👤 PERSONAGENS IMPORTANTES

- [[Martin Fowler]] → padrões e refatoração
- [[Robert C. Martin]] → Clean Architecture / SOLID
- [[Sam Newman]] → microserviços
- [[Gregor Hohpe]] → integração

---

# 🏛️ INSTITUIÇÕES E MOVIMENTOS

- [[IEEE]]
- [[ACM]]
- [[CNCF]]

---

# 📜 HISTÓRICO (visão evolutiva)

1. **Anos 70–90**
    - Sistemas monolíticos
    - Surgimento de padrões
2. **Anos 2000**
    - SOA (Service-Oriented Architecture)
3. **2010+**
    - [[Microserviços]]
    - [[Cloud computing]]
4. **Atual**
    - Arquiteturas distribuídas complexas
    - IA integrada
    - [[Edge computing]]

---

# 🔮 PREPARAÇÃO PARA O FUTURO

## 🔹 Tendências fortes

- [[Arquiteturas orientadas a eventos]]
- [[Data-centric systems]]
- [[AI-first systems]]
- [[Plataformas low-code/no-code]]
- [[Edge]] + [[IoT]]

## 🔹 Habilidades críticas

- Pensamento sistêmico
- Trade-off thinking
- Comunicação técnica (decisões arquiteturais)
- Domínio de cloud

---

# 🧩 COMO PENSAR COMO ARQUITETO

Você não escolhe tecnologia — você responde perguntas como:

- Qual o custo da falha?
- Qual o volume esperado?
- Qual a velocidade de mudança?
- Onde está o maior risco?

---

# 📌 RESUMO ESTRUTURAL

Arquitetura de software é:

👉 Organização + decisões + trade-offs  
👉 Guiada por atributos de qualidade  
👉 Executada em múltiplos níveis  
👉 Dependente de contexto