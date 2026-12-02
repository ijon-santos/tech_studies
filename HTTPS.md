# 🌐 O que é HTTPS

**HTTPS (Hypertext Transfer Protocol Secure)** é a versão segura do **[[HTTP]]**, criada para permitir a **comunicação segura entre clientes (navegadores) e servidores web**.

- Ele utiliza **camadas de criptografia** via **[[TLS]] (Transport Layer Security)**, e anteriormente via **[[SSL]] (Secure Sockets Layer)**.
    
- Permite **confidencialidade, integridade e autenticação** da comunicação na Web.
    
- Fundamental para **e-commerce, bancos online, serviços de e-mail, redes sociais e qualquer aplicação que manipule dados sensíveis**.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação do SSL**
    
    - Desenvolvido por **Netscape Communications** no início da década de 1990 (SSL 1.0, 2.0, 3.0).
        
    - Objetivo: **proteger transações financeiras e dados sensíveis online** em um contexto de expansão da Web (início do comércio eletrônico).
        
    - SSL tornou possível o **primeiro comércio seguro via web**, como pagamentos online e login de usuários.
        
2. **Transição para TLS**
    
    - Em **1999**, o SSL evoluiu para **TLS 1.0** (Transport Layer Security), padronizado pelo **IETF (Internet Engineering Task Force)**.
        
    - TLS corrigiu vulnerabilidades do SSL e tornou-se o **padrão moderno de segurança na Web**.
        
    - As versões mais recentes incluem TLS 1.2 e TLS 1.3, usadas atualmente.
        
3. **HTTPS**
    
    - Surge como a **combinação de HTTP + SSL/TLS**, permitindo **HTTP seguro**.
        
    - Primeiros usos comerciais ocorreram em **1994–1995**, em sites de bancos e lojas online, quando a Web começou a se popularizar.
        

---

# ⚙️ Como Funciona o HTTPS

O HTTPS adiciona **uma camada de criptografia sobre o HTTP**, funcionando em cinco etapas principais:

1. **Conexão inicial**
    
    - O cliente (navegador) solicita ao servidor uma conexão HTTPS segura.
        
2. **Handshake TLS/SSL**
    
    - Cliente e servidor negociam algoritmos de criptografia e métodos de autenticação.
        
3. **Autenticação do servidor**
    
    - O servidor envia um **certificado digital** emitido por uma **Autoridade Certificadora (CA)** confiável.
        
    - O navegador valida a autenticidade do servidor.
        
4. **Troca de chaves**
    
    - Cliente e servidor geram uma **[[chave de sessão simétrica]]** para criptografar a comunicação subsequente.
        
5. **Transmissão segura**
    
    - Todos os dados entre cliente e servidor são criptografados, garantindo **confidencialidade e integridade**.
        

---

# 🔑 Diferenças entre HTTP e HTTPS

| Característica         | HTTP                                       | HTTPS                                                                               |
| ---------------------- | ------------------------------------------ | ----------------------------------------------------------------------------------- |
| Porta padrão           | <span style="background:#fff88f">80</span> | <span style="background:#fff88f">443                                        </span> |
| Criptografia           | Não                                        | Sim (TLS/SSL)                                                                       |
| Segurança              | Vulnerável a ataques                       | Protege contra interceptação e alteração de dados                                   |
| Indicação no navegador | Nenhuma                                    | Cadeado verde ou ícone de segurança                                                 |
| Uso recomendado        | Conteúdo público                           | Informações sensíveis, login, pagamentos                                            |

---

# 🛡️ Importância e Impacto

1. **Segurança**
    
    - Protege informações de login, senhas, cartões de crédito e dados pessoais.
        
    - Previne ataques do tipo **man-in-the-middle ([[MITM]])**.
        
2. **Confiança do usuário**
    
    - Navegadores modernos alertam quando sites não usam HTTPS.
        
    - Sites com HTTPS aumentam credibilidade e confiança.
        
3. **[[SEO]]**
    
    - Google e outros buscadores priorizam sites com HTTPS nos resultados de pesquisa.
        
4. **Padrão global**
    
    - Hoje, praticamente todos os sites modernos utilizam HTTPS.
        
    - Sem HTTPS, a Web moderna não poderia suportar **comércio eletrônico, bancos online, serviços de nuvem e redes sociais com segurança**.
        

---

# 🏆 Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|HTTPS (Hypertext Transfer Protocol Secure)|
|Origem|Evolução do HTTP com SSL/TLS nos anos 1990|
|Criadores|Netscape (SSL) e IETF (TLS)|
|Função|Comunicação segura entre cliente e servidor web|
|Importância|Proteção de dados, integridade, autenticação, confiança do usuário, SEO|
|Componentes|HTTP + SSL/TLS + certificados digitais + criptografia de chave simétrica|