Um **monólito modular** é uma evolução do [[Monólito]] tradicional:  
continua sendo **uma única aplicação (um único deploy)**, mas internamente é **organizada em módulos bem definidos, isolados e com baixo acoplamento**.

---
## 🧠 Ideia central

> “Separar bem por dentro, mesmo estando tudo junto por fora.”
---
## 🔧 Estrutura conceitual

Em vez de ter um código “misturado”, o sistema é dividido em **módulos de domínio**, por exemplo:
- Usuários
- Pagamentos
- Pedidos
- Estoque

Cada módulo:
- tem sua própria lógica
- controla seus dados
- expõe interfaces bem definidas
- evita acessar diretamente o interior de outros módulos
---
## 📦 Como ele funciona na prática
- ✔️ **1 único projeto**
- ✔️ **1 único banco (geralmente)**
- ✔️ **1 deploy**
- ❗ Mas com **fronteiras internas claras**
---
## 🆚 Comparação direta

### Monólito tradicional
- Código acoplado
- Difícil manutenção
- “Tudo chama tudo”
### Monólito modular
- Separação por domínio
- Baixo acoplamento
- Organização escalável
### [[Microserviços]]
- Serviços independentes
- Deploy separado
- Comunicação via rede (API, fila, etc.)
---
## 🏗️ Princípios fundamentais
Um monólito modular bem feito segue conceitos fortes de arquitetura:
### 1. Separação por domínio
Baseado em ideias como [[Domain-Driven Design (DDD)]]
### 2. Baixo acoplamento
Módulos não dependem diretamente da implementação interna uns dos outros
### 3. Alta coesão
Tudo que pertence ao módulo fica dentro dele
### 4. Comunicação controlada
Via interfaces, serviços ou eventos internos

---
## 📁 Exemplo de estrutura (simplificada)

```
/app  /usuarios    - controller    - service    - repository  /pedidos    - controller    - service    - repository  /pagamentos    - service    - gateway
```

---
## 🚀 Vantagens

- Escala organizacional sem complexidade de microservices
- Mais fácil de manter que monólito “bagunçado”
- Menor custo operacional (infra simples)
- Serve como base para futura migração para microservices
---
## ⚠️ Limitações
- Ainda é **deploy único**
- Escala ainda é **global**, não por módulo
- Pode virar um “monólito ruim” se não houver disciplina
---
## 📌 Insight estratégico (importante)
Hoje, muitas empresas grandes **não começam com microservices**.  
Elas começam com **monólito modular bem projetado**.

Por quê?

Porque:

- reduz complexidade inicial
- acelera desenvolvimento
- evita overengineering

E depois, se necessário:  
➡️ **quebram módulos específicos em microservices**

---
## 🧠 Regra de ouro

> Se você não consegue organizar bem um monólito,  
> você não vai conseguir organizar microservices.