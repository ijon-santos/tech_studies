## 💳 Java Card

**Java Card** é uma plataforma que permite executar aplicações Java em dispositivos com recursos extremamente limitados, como:

- Smart cards (cartões com chip)
    
- SIM cards de operadoras
    
- Cartões bancários
    
- Passaportes eletrônicos
    
- Tokens de autenticação
    

---

# 🔎 O que é tecnicamente?

É uma versão reduzida da plataforma Java, projetada para microcontroladores com:

- Pouca memória (KB)
    
- Processador muito simples
    
- Sem sistema operacional completo
    

Ela roda dentro de um **ambiente de execução embarcado (Java Card Runtime Environment – JCRE)**.

---

# 🧠 Arquitetura simplificada

Cartão com chip contém:

1. Microcontrolador
    
2. Sistema operacional do cartão
    
3. Java Card VM (máquina virtual extremamente reduzida)
    
4. Applets Java (programas instalados no cartão)
    

Esses programas são chamados de **applets**, não “applications”.

---

# 📦 Características técnicas

- Baseada em Java, mas não suporta Java completo
    
- Sem suporte a:
    
    - Threads
        
    - Garbage collection tradicional
        
    - Tipos complexos da JVM padrão
        
- Segurança forte (isolamento entre applets)
    
- Comunicação via protocolo APDU
    

---

# 🏦 Exemplos de uso

- Cartões de crédito
    
- Cartões bancários com chip EMV
    
- SIM cards
    
- Cartões corporativos de acesso físico
    
- Assinatura digital
    

---

# ⚙️ Diferença para Java tradicional

|Java SE|Java Card|
|---|---|
|Desktop / servidor|Dispositivo embarcado|
|JVM completa|VM extremamente reduzida|
|MB/GB de memória|KB de memória|
|Threads|Não suporta|

---

# 🎯 Resumo técnico

Java Card é uma **plataforma embarcada de execução [[Java]] para dispositivos seguros de baixo recurso**, usada principalmente em sistemas financeiros e telecomunicações.