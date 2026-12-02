# 📧 O que é SMTP

**SMTP (Simple Mail Transfer Protocol)** é o **protocolo padrão da Internet para envio de [[e-mail]]s**.

- Ele define **como os servidores de e-mail se comunicam** para enviar mensagens de um remetente para um ou mais destinatários.
    
- Funciona na **[[camada de aplicação]]** do modelo [[TCP/IP]] e geralmente utiliza a **porta 25** (ou 587/465 para envio autenticado via TLS/SSL).
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação do SMTP**
    
    - Desenvolvido por **[[Jon Postel]]**, um dos pioneiros da Internet, na década de **1980**.
        
    - Padronizado pela primeira vez na **RFC 821 (1982)**.
        
2. **Evolução**
    
    - RFC 5321 (2008) → versão atual do SMTP, incorporando melhorias e suporte a **extensões modernas**.
        
    - Adaptações: SMTP-AUTH (autenticação de usuário), STARTTLS (criptografia) e extensões MIME para envio de anexos.
        
3. **Contexto**
    
    - Antes do SMTP, o envio de mensagens era feito por protocolos mais simples e locais.
        
    - Com o crescimento da Internet, era necessário um **protocolo padronizado, confiável e escalável**, capaz de rotear mensagens entre servidores globalmente.
        

---

# ⚙️ Como Funciona o SMTP

SMTP é baseado em **cliente-servidor** e funciona tipicamente assim:

1. **Cliente SMTP (remetente)** inicia a conexão com o servidor SMTP do remetente.
    
2. **Handshake SMTP**:
    
    - Cliente envia comando `HELO` ou `EHLO`.
        
    - Servidor responde confirmando a conexão.
        
3. **Envio de mensagem**:
    
    - Comandos como `MAIL FROM` (remetente) e `RCPT TO` (destinatário) definem os participantes da mensagem.
        
    - `DATA` envia o corpo do e-mail e cabeçalhos (assunto, formato, anexos).
        
4. **Encaminhamento**:
    
    - O servidor SMTP envia o e-mail para outro servidor SMTP até atingir o servidor do destinatário.
        
5. **Recepção**:
    
    - Servidor de destino entrega a mensagem ao cliente final via **POP3 ou IMAP**.
        

---

# 🔑 Componentes e Conceitos

- **Portas usadas**:
    
    - 25 → padrão para comunicação entre servidores
        
    - 587 → envio autenticado por clientes
        
    - 465 → SMTP sobre SSL/TLS (antigo, ainda usado)
        
- **Extensões importantes**:
    
    - **SMTP-AUTH** → autenticação de usuário para envio
        
    - **STARTTLS** → adiciona criptografia TLS
        
    - **MIME** → permite envio de arquivos, imagens e conteúdo HTML
        
- **Servidores SMTP populares**:
    
    - Microsoft Exchange, Postfix, Sendmail, Gmail SMTP, Amazon SES
        

---

# 🌍 Aplicações do SMTP

1. **Envio de e-mails** → padrão para qualquer serviço de e-mail na Internet.
    
2. **Notificações de sistemas** → alertas de servidores, backups, apps corporativos.
    
3. **Automação** → sistemas de marketing por e-mail, newsletters e envio programado de relatórios.
    
4. **Integração com APIs** → serviços de envio de e-mail usam SMTP para compatibilidade.
    

---

# 🏆 Importância do SMTP

- **Padronização global** → todos os servidores de e-mail podem se comunicar.
    
- **Escalabilidade** → roteia milhões de mensagens diariamente.
    
- **Flexibilidade** → suporta autenticação, criptografia, anexos e formatos variados.
    
- **Base para serviços de comunicação** → e-mail continua sendo uma das ferramentas mais importantes da Internet corporativa e pessoal.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|SMTP (Simple Mail Transfer Protocol)|
|Origem|Criado por Jon Postel, RFC 821 (1982)|
|Função|Envio de mensagens de e-mail entre clientes e servidores|
|Camada|Aplicação do modelo TCP/IP|
|Portas|25 (servidores), 587 (envio autenticado), 465 (SSL/TLS)|
|Extensões|SMTP-AUTH, STARTTLS, MIME|
|Aplicações|E-mail pessoal e corporativo, notificações, automação, marketing por e-mail|
|Importância|Padronização global, confiabilidade, escalabilidade e segurança da comunicação por e-mail|