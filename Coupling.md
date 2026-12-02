## Coupling (Acoplamento)

**Coupling** é um conceito central em engenharia de software e arquitetura de sistemas dentro da Software Engineering e da Object-Oriented Programming.

Definição formal:

> **Coupling é o grau de dependência entre módulos, classes ou componentes de um sistema.**

Ou seja:

quanto um componente depende do outro

Quanto maior a dependência, **maior o acoplamento**.

---

# 1️⃣ Conceito central

Imagine duas classes:

Classe A  
Classe B

Se **A depende fortemente de B**, então dizemos que existe **alto acoplamento**.

A → B

Isso significa que **qualquer mudança em B pode quebrar A**.

---

# 2️⃣ Objetivo da engenharia de software

A arquitetura moderna busca:

baixo acoplamento (low coupling)

Porque isso traz:

- maior manutenção
    
- maior reutilização
    
- menor risco de erro
    
- sistemas mais flexíveis
    

---

# 3️⃣ Exemplo de alto acoplamento

Exemplo em Java:

class OrderService {  
  
    PaymentProcessor payment = new PaymentProcessor();  
  
}

Problema:

OrderService depende diretamente da implementação de PaymentProcessor

Se `PaymentProcessor` mudar, `OrderService` pode quebrar.

---

# 4️⃣ Exemplo de baixo acoplamento

Usando abstração:

interface PaymentProcessor {  
    void pay();  
}

class OrderService {  
  
    PaymentProcessor payment;  
  
}

Agora:

OrderService depende da interface  
não da implementação

Isso reduz o acoplamento.

---

# 5️⃣ Coupling vs Cohesion

Esses dois conceitos aparecem juntos na arquitetura.

|Conceito|Significado|
|---|---|
|Coupling|dependência entre módulos|
|Cohesion|quão relacionados são os elementos dentro do módulo|

Regra clássica:

High cohesion  
Low coupling

Alta coesão e baixo acoplamento.

---

# 6️⃣ Tipos de Coupling

A literatura de engenharia de software identifica vários tipos.

---

## 1. Content Coupling (pior tipo)

Um módulo acessa **dados internos de outro módulo**.

Exemplo:

object.internalVariable

Isso viola encapsulamento.

---

## 2. Common Coupling

Módulos compartilham **dados globais**.

Exemplo:

globalConfig

Mudanças afetam todo o sistema.

---

## 3. Control Coupling

Um módulo controla o comportamento de outro passando **flags ou comandos**.

Exemplo:

process(order, MODE_FAST)

---

## 4. Stamp Coupling

Um módulo passa **estruturas de dados completas** mesmo usando apenas parte delas.

Exemplo:

processCustomer(Customer customer)

mas usa apenas `customer.name`.

---

## 5. Data Coupling (bom)

Módulos trocam **apenas os dados necessários**.

Exemplo:

calculateTax(price)

Esse é um acoplamento saudável.

---

# 7️⃣ Coupling em arquitetura moderna

Arquiteturas modernas tentam reduzir coupling usando:

- interfaces
    
- dependency injection
    
- APIs
    
- microservices
    
- eventos
    

---

# 8️⃣ Dependency Injection

Um padrão muito usado em frameworks como Spring.

Exemplo com Spring Boot:

@Service  
class OrderService {  
  
    private PaymentProcessor payment;  
  
}

O framework injeta a dependência.

Isso reduz acoplamento.

---

# 9️⃣ Coupling em microservices

Em arquitetura de microserviços:

Service A → API → Service B

A comunicação ocorre por **contratos (APIs)**.

Não por dependência direta.

---

# 🔟 Exemplo real

Sistema de e-commerce:

Componentes:

OrderService  
PaymentService  
InventoryService  
ShippingService

Se todos dependem diretamente uns dos outros:

alto acoplamento

Arquitetura moderna usa:

eventos  
APIs  
interfaces

para reduzir isso.

---

# 11️⃣ Fórmula conceitual

Podemos pensar em coupling assim:

Coupling ∝ Dependência entre módulos

Quanto mais dependência:

mais frágil é o sistema

---

# 12️⃣ Relação com Encapsulation

Encapsulation ajuda a reduzir coupling.

Porque:

implementação interna fica escondida

Outros módulos usam apenas **interfaces públicas**.

---

# 13️⃣ Resumo

Coupling é:

o grau de dependência entre componentes

Arquitetura de software busca:

LOW COUPLING  
HIGH COHESION

porque isso cria sistemas:

- mais escaláveis
    
- mais testáveis
    
- mais fáceis de manter