# Conceito

A **Internet** é uma **infraestrutura global de redes interconectadas**, baseada em protocolos abertos (principalmente o **TCP/IP**), que permite que dispositivos de todo o mundo troquem dados.  
Ela não é um único computador ou empresa, mas sim um **sistema distribuído** que conecta **milhões de redes públicas e privadas**, desde servidores de gigantes da tecnologia até o roteador da sua casa.

---

# Histórico

# 🕰️ 1. Origem Histórica

1. **Anos 1960**
    
    - A [[ARPA]] (Agência de Projetos de Pesquisa Avançada do Departamento de Defesa dos EUA) queria uma rede **resiliente a falhas**, capaz de sobreviver até a ataques nucleares.
        
    - Ideia principal: redes **descentralizadas** → se um nó cair, os outros continuam funcionando.
        
2. **1969 – [[ARPANET]]
    
    - Primeira rede de computadores em comutação de pacotes.
        
    - Conectava 4 universidades nos EUA.
        
    - Usava protocolos experimentais antes do TCP/IP.
        
3. **1970–1980 – [[TCP/IP]]**
    
    - Criado por **Vinton Cerf** e **Robert Kahn**.
        
    - Padronizado em 1983 → todas as máquinas da ARPANET migraram para TCP/IP.
        
    - Este é o **nascimento oficial da Internet** como a conhecemos.
        
4. **1990 – WWW**
    
    - Tim Berners-Lee inventa a **World Wide Web** (HTTP, HTML, URL).
        
    - Agora a Internet tem uma interface amigável de hipertexto, acessível via browsers.
        
5. **Anos 2000 até hoje**
    
    - Explosão de **banda larga, Wi-Fi, redes móveis, nuvem, IoT**.
        
    - A Internet passa a conectar **bilhões de dispositivos**.
        

---

# Arquitetura

# 🏗️ 2. Arquitetura da Internet (em camadas)

A Internet segue o **modelo TCP/IP** (4 camadas).

### 📶 Camada de Acesso à Rede (Física + Enlace)

- Responsável por **conectar dispositivos fisicamente**.
    
- Exemplos: cabos de cobre, fibra óptica, Wi-Fi, 4G/5G, satélites.
    
- Dispositivos: **roteadores domésticos, switches, repetidores, antenas, modems**.
    

### 📡 Camada de Internet

- Define **endereçamento e roteamento**.
    
- Protocolo principal: **IP (IPv4 e IPv6)**.
    
- Cada dispositivo tem um **endereço IP único**.
    
- Elementos: **roteadores, gateways, NAT, firewalls**.
    

### 📤 Camada de Transporte

- Garante a **entrega confiável** (ou rápida) dos dados.
    
- Protocolos:
    
    - **TCP** (confiável, orientado a conexão, usado em HTTP, e-mail).
        
    - **UDP** (rápido, sem garantias, usado em streaming, jogos online).
        

### 🌍 Camada de Aplicação

- Onde vivem os **serviços que usamos**.
    
- Exemplos:
    
    - **HTTP/HTTPS** → Web
        
    - **SMTP, POP3, IMAP** → e-mail
        
    - **DNS** → resolução de nomes de domínio
        
    - **FTP, SSH, VoIP, MQTT, etc.**
        

---

# 🔑 3. Componentes essenciais da Internet

1. **Endereço IP**
    
    - Identifica dispositivos na rede.
        
    - IPv4 (32 bits) → 4,3 bilhões de endereços.
        
    - IPv6 (128 bits) → praticamente ilimitado.
        
2. **DNS (Domain Name System)**
    
    - Tradução de nomes (www.google.com) para IPs (142.250.190.78).
        
    - Criado por **Paul Mockapetris em 1983**.
        
3. **Servidores**
    
    - Armazenam e fornecem dados (sites, e-mails, vídeos, jogos).
        
    - Tipos: servidores web, de e-mail, de banco de dados, de arquivos, de autenticação.
        
4. **Roteadores**
    
    - “Guardiões do tráfego” que escolhem a melhor rota para os pacotes.
        
    - Utilizam protocolos de roteamento como BGP (entre operadoras) e OSPF (interno).
        
5. **Provedores de Internet (ISPs)**
    
    - Empresas que fornecem acesso (Oi, Vivo, Claro, Comcast, etc.).
        
    - Interligam usuários domésticos e empresas à **espinha dorsal da Internet (backbone)**.
        
6. **Backbone**
    
    - Estrutura principal da Internet, feita por cabos de fibra óptica submarinos, satélites e data centers interconectados.
        
    - Operado por grandes empresas de telecomunicações globais.
        
7. **Navegadores e aplicativos**
    
    - Interface final para o usuário interagir com serviços.
        
    - Ex.: Chrome, Edge, WhatsApp, YouTube.
        

---

# 📦 4. Como funciona a transmissão de dados (passo a passo)

1. Você digita `www.openai.com` no navegador.
    
2. O **DNS** traduz esse nome para um endereço IP.
    
3. O navegador abre uma conexão TCP com o servidor.
    
4. O pedido (request) é enviado em pacotes IP → roteadores definem a rota até o servidor.
    
5. O servidor responde com pacotes contendo o site.
    
6. O navegador monta as informações recebidas e exibe a página.
    
7. Tudo isso acontece em **milissegundos**.
    

---

# 🔐 5. Segurança e evolução

- **HTTPS** → criptografia (TLS/SSL).
    
- **DNSSEC, DoH (DNS over HTTPS)** → segurança contra ataques de DNS.
    
- **Firewalls e VPNs** → proteção de dados e privacidade.
    
- **IoT, 5G, Edge Computing** → próximos passos da Internet.
    

---

# ✅ Conclusão

A **Internet** é uma rede global de redes, baseada em **protocolos abertos** e em uma infraestrutura distribuída de **servidores, roteadores, cabos, satélites e data centers**.  
Ela nasceu da ARPANET (1969), ganhou forma com o TCP/IP (1983), se popularizou com a WWW (1990) e hoje conecta **bilhões de dispositivos**.