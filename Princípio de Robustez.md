# 🔑 O que é o Princípio de Robustez

O **Princípio de Robustez** é um **guia de design para protocolos de comunicação** na Internet, formulado por **[[Jon Postel]]**.

Ele diz:

> "**Seja conservador no que você envia e liberal no que você recebe.**"  
> _(“Be conservative in what you send, be liberal in what you accept.”)_

---

# 🏛️ Origem e Contexto Histórico

- Criado durante a **era inicial da Internet** (décadas de 1970–1980), quando protocolos como TCP, IP e SMTP estavam sendo padronizados.
    
- Postel percebeu que a Internet estava se tornando **uma rede global heterogênea**, com sistemas diferentes implementando protocolos de formas ligeiramente diferentes.
    
- Objetivo: **garantir [[interoperabilidade]]** e **resiliência**, mesmo quando alguns sistemas não seguiam rigorosamente os padrões.
    

---

# ⚙️ Interpretação Técnica

1. **Conservador no que você envia**
    
    - Um sistema deve **enviar mensagens precisas e estritamente compatíveis com o protocolo**.
        
    - Evita criar ambiguidades que poderiam quebrar a comunicação com outros sistemas.
        
2. **Liberal no que você recebe**
    
    - Um sistema deve **tentar interpretar corretamente mensagens recebidas, mesmo que contenham pequenas variações ou erros**.
        
    - Isso aumenta a **resiliência**, permitindo que diferentes implementações interoperem sem falhas.
        

---

# 🌍 Aplicações Práticas

1. **Protocolo TCP/IP**
    
    - Receber pacotes com campos inesperados ou ligeiramente fora do padrão sem falhar.
        
2. **SMTP e envio de e-mails**
    
    - Servidores aceitam pequenos erros de formatação em mensagens sem rejeitar o e-mail.
        
3. **APIs e Web Services**
    
    - Serviços interpretam dados recebidos de forma flexível, desde que contenham a informação essencial.
        
4. **Redes e comunicação distribuída**
    
    - Sistemas tolerantes a falhas podem continuar funcionando mesmo quando outros componentes têm comportamentos inesperados.
        

---

# ⚠️ Limitações e Críticas

- Ser **demasiadamente liberal** pode permitir **comportamentos inesperados ou exploits de segurança**.
    
- Atualmente, protocolos modernos balanceiam **robustez** com **validação estrita de entradas**, prevenindo ataques como **injeção de código** ou **buffer overflow**.
    

---

# ✅ Importância

- Tornou a Internet **tolerante a diferentes implementações**, essencial no crescimento global da rede.
    
- Inspirou **boas práticas de design de protocolos**: interoperabilidade, resiliência e tolerância a erros.
    
- Continua influenciando **desenvolvimento de APIs, protocolos e sistemas distribuídos**.