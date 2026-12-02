## 🌐 O que é o HTTP?

O **HTTP** é um protocolo de comunicação da camada de aplicação que permite a transferência de documentos e recursos na World Wide Web. Ele define como os navegadores (clientes) e servidores web trocam informações, possibilitando ações como:

- Carregamento de páginas [[HTML]]
    
- Envio e recebimento de formulários
    
- Consumo de [[API]]s
    
- Transferência de arquivos (imagens, vídeos, etc.)
    

---

## 🧬 Histórico e Evolução

- **1989**: [[Tim Berners-Lee]] propõe a World Wide Web no [[CERN]], incluindo o HTTP.
    
- **1991**: Primeira versão do HTTP (0.9) é lançada.
    
- **1996**: HTTP/1.0 é formalizado.
    
- **1999**: HTTP/1.1 introduz melhorias como conexões persistentes.
    
- **2015**: HTTP/2 é padronizado, trazendo [[multiplexação]] e compressão de cabeçalhos.
    
- **2022**: HTTP/3 é lançado, baseado no protocolo [[QUIC]], visando maior desempenho e segurança.
    

---

## ⚙️ Como o HTTP Funciona

O HTTP segue o modelo **cliente-servidor**:

1. O cliente (geralmente um navegador) envia uma **requisição HTTP** ao servidor.
    
2. O servidor processa a requisição e envia uma **resposta HTTP** de volta ao cliente.
    

### Estrutura de uma requisição HTTP:

`Método URL Protocolo Cabeçalhos Corpo (opcional)`

Exemplo:

`GET /index.html HTTP/1.1 Host: www.exemplo.com User-Agent: Mozilla/5.0`

### Estrutura de uma resposta HTTP:

`Protocolo Código-de-Status Status Cabeçalhos Corpo (opcional)`

Exemplo:

`HTTP/1.1 200 OK Content-Type: text/html`

---

## 🔐 HTTP vs HTTPS

- **HTTP**: Comunicação sem criptografia.
    
- **[[HTTPS]]**: Comunicação segura, utilizando SSL/TLS para criptografar os dados transmitidos, garantindo confidencialidade e integridade.
    

---

## 🧪 Métodos HTTP Comuns

- **GET**: Solicita a recuperação de um recurso.
    
- **POST**: Envia dados ao servidor.
    
- **PUT / PATCH**: Substitui um recurso existente.
    
- **DELETE**: Remove um recurso.
    
- **HEAD**: Recupera cabeçalhos de um recurso.
    
- **OPTIONS**: Informa os métodos suportados por um recurso.
    

---

## 🛠️ HTTP/2 e HTTP/3

- **HTTP/2**: Introduz multiplexação, permitindo múltiplas requisições/respostas em uma única conexão TCP, e compressão de cabeçalhos.
    
- **HTTP/3**: Baseado no protocolo QUIC, utiliza UDP para reduzir latência e melhorar desempenho em redes móveis e de alta latência.
    

---

## 🔐 Segurança no HTTP

- **HTTPS**: Utiliza [[SSL/TLS]] para criptografar a comunicação.
    
- **Cabeçalhos de segurança**: Como `Strict-Transport-Security` e `Content-Security-Policy`, ajudam a proteger contra ataques como XSS e man-in-the-middle.
---
## 🌐 Principais servidores HTTP

### 🔹 [[Apache HTTP Server]]
- Um dos mais tradicionais da internet
- Open source
- Altamente configurável (módulos)
- Muito usado com PHP (LAMP stack)
📌 Forte em:
- compatibilidade
- legado corporativo
### 🔹 [[Nginx]]
- Extremamente popular hoje
- Alta performance e baixo consumo de recursos
- Também atua como:
    - proxy reverso
    - load balancer
📌 Forte em:
- alta concorrência
- aplicações modernas (APIs, microservices)
### 🔹 [[Microsoft IIS]]
- Servidor da Microsoft
- Integrado ao Windows Server
- Muito usado com .NET
📌 Forte em:
- ambientes corporativos Microsoft
### 🔹 [[LiteSpeed Web Server]]
- Alternativa ao Apache
- Alta performance
- Compatível com configuração do Apache
📌 Forte em:
- hospedagens web comerciais
- WordPress de alta performance
### 🔹 [[Caddy]]
- Moderno e simples
- HTTPS automático por padrão
- Configuração fácil
📌 Forte em:
- simplicidade
- devs que querem menos configuração
### 🔹 [[Apache Tomcat]]
- Focado em aplicações Java
- Implementa Servlet/JSP
- Mais “application server” do que web server puro
📌 Forte em:
- sistemas Java corporativos
### 🔹 [[Node.js]] (com frameworks como Express)
- Não é um servidor HTTP “tradicional”
- Mas pode atuar como servidor web diretamente
📌 Forte em:
- APIs
- aplicações em tempo real
### 🔹 [[Gunicorn]]
- Servidor para aplicações Python (WSGI)
- Muito usado com Django/Flask
📌 Forte em:
- backend Python
### 🔹 [[uWSGI]]
- Similar ao Gunicorn
- Mais complexo e poderoso
📌 Forte em:
- setups robustos em Python