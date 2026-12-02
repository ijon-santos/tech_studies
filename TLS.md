# 🔐 O que é TLS

**TLS (Transport Layer Security)** é um **protocolo criptográfico** que garante **segurança, confidencialidade e integridade** na comunicação entre sistemas de computadores, especialmente em redes como a Internet.

- Ele protege dados em **transmissão**, evitando que sejam interceptados ou alterados.
    
- É o <span style="background:#fff88f">sucessor do</span> [[SSL]](Secure Sockets Layer)** e é usado em protocolos como **[[HTTPS]], [[SMTP]], [[FTP]], [[IMAP]] e [[VPN]]s**.
    

---

# 🏛️ Origem e Contexto Histórico

1. **SSL – Antecessor do TLS**
    
    - Criado pela **Netscape Communications** em meados da década de 1990.
        
    - SSL 2.0 e SSL 3.0 foram usados inicialmente para **proteger transações financeiras na web**.
        
2. **Evolução para TLS**
    
    - Em **1999**, o **IETF (Internet Engineering Task Force)** padronizou o TLS 1.0, baseado no SSL 3.0, corrigindo vulnerabilidades e melhorando a segurança.
        
    - Subsequentemente, surgiram:
        
        - **TLS 1.1 (2006)** → proteção aprimorada contra ataques de injeção
            
        - **TLS 1.2 (2008)** → algoritmos de hash mais seguros, suporte a criptografia avançada
            
        - **TLS 1.3 (2018)** → handshake simplificado, mais rápido e seguro, redução de latência
            
3. **Objetivo**
    
    - Criar **uma camada de segurança confiável sobre protocolos de aplicação** (HTTP, SMTP, FTP, etc.) sem depender da segurança da rede subjacente.
        

---

# ⚙️ Como TLS Funciona

TLS adiciona **criptografia, autenticação e integridade** sobre protocolos de comunicação, funcionando em três fases principais:

1. **Handshake (negociação)**
    
    - Cliente e servidor concordam sobre algoritmos de criptografia.
        
    - Servidor envia **certificado digital** (emitido por Autoridade Certificadora) para autenticação.
        
2. **Estabelecimento de chaves**
    
    - Cliente e servidor geram **chaves simétricas de sessão**, usadas para criptografar a comunicação subsequente.
        
3. **Transmissão segura**
    
    - Dados transmitidos entre cliente e servidor são criptografados.
        
    - TLS garante:
        
        - **Confidencialidade:** dados ilegíveis para terceiros
            
        - **Integridade:** alterações detectadas
            
        - **Autenticação:** garante que o servidor (e opcionalmente o cliente) é legítimo
            

---

# 🔑 Componentes e Conceitos Técnicos

- **Certificados digitais:** emitidos por **CAs (Certifying Authorities)**, garantem autenticidade.
    
- **Criptografia assimétrica:** usada durante o handshake (RSA, ECDHE).
    
- **Criptografia simétrica:** usada para transmitir dados após handshake (AES, ChaCha20).
    
- **Funções hash e MACs:** asseguram integridade dos dados (SHA-256, HMAC).
    

---

# 🌍 Aplicações do TLS

1. **HTTPS** → comunicação segura em websites e APIs.
    
2. **E-mails** → SMTP, IMAP e POP3 podem usar TLS para segurança de mensagens.
    
3. **VPNs** → TLS pode proteger redes privadas virtuais.
    
4. **Transferência de arquivos** → FTPS (FTP sobre TLS).
    
5. **Serviços corporativos e nuvem** → proteger dados sensíveis em trânsito.
    

---

# 🏆 Importância do TLS

- **Segurança global da Internet:** sem TLS, sites modernos, bancos e serviços de nuvem seriam vulneráveis a ataques.
    
- **Privacidade:** protege dados pessoais, financeiros e corporativos.
    
- **Autenticidade:** garante que o usuário está se comunicando com o servidor legítimo.
    
- **Confiança do usuário:** ícones de cadeado e HTTPS aumentam credibilidade.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|TLS (Transport Layer Security)|
|Origem|Evolução do SSL, padronizado pelo IETF em 1999|
|Função|Criptografia, autenticação e integridade na comunicação de dados|
|Componentes|Handshake, certificados digitais, criptografia simétrica/assimétrica, funções hash|
|Aplicações|HTTPS, e-mail seguro, VPNs, FTPS, APIs, serviços corporativos e nuvem|
|Importância|Segurança, privacidade, autenticidade e confiança na Internet|