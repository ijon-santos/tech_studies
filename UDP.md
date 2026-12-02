# 🌐 O que é UDP

**UDP (User Datagram Protocol)** é um **protocolo de transporte da [[camada de rede]]** que permite **envio de [[datagrama]]s sem estabelecer conexão prévia**.

- É considerado um protocolo **não confiável e sem conexão**, diferente do **TCP**, que garante entrega e ordem dos pacotes.
    
- Fornece **velocidade e baixa latência**, ideal para aplicações que <span style="background:#fff88f">**não podem esperar pela confirmação de entrega**.</span>
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Desenvolvido em **1980**, por **[[David P. Reed]]** como parte do **[[ARPANET]]**, antecessora da Internet moderna.
        
    - Padronizado na **[[RFC]] 768**, publicado em 1980.
        
2. **Objetivo**
    
    - Criar um protocolo **simples e rápido**, permitindo **transmissão de dados em tempo real** sem o overhead de controle de conexão do TCP.
        
    - Atende necessidades de **aplicações sensíveis a latência**, onde a velocidade é mais importante que a confiabilidade.
        

---

# ⚙️ Como o UDP Funciona

1. **Sem conexão**
    
    - Não há handshake ou estabelecimento de sessão.
        
    - Cada pacote (datagrama) é enviado de forma independente.
        
2. **Transmissão de datagramas**
    
    - Pacotes contêm **endereço de destino, porta, dados e checksum**.
        
    - O protocolo **não garante entrega, ordem ou integridade**, apenas verifica erros básicos com checksum.
        
3. **Baixo overhead**
    
    - Sem retransmissão, controle de congestionamento ou confirmação de recebimento, o que **reduz latência e consumo de recursos**.
        

---

# 🔑 Características do UDP

- **Sem conexão** → envio direto, sem handshake.
    
- **Não confiável** → pacotes podem se perder, duplicar ou chegar fora de ordem.
    
- **Baixa latência** → ideal para transmissões rápidas.
    
- **Multiponto** → suporta envio de dados para múltiplos destinatários via **broadcast ou multicast**.
    
- **Cabeçalho simples** → apenas 8 bytes, contendo:
    
    - Porta de origem
        
    - Porta de destino
        
    - Comprimento do pacote
        
    - Checksum
        

---

# 🌍 Aplicações do UDP

1. **[[Streaming]] de vídeo e áudio**
    
    - [[Netflix]], [[YouTube]], [[Spotify]] usam UDP para reduzir buffering e atraso.
        
2. **Jogos Online**
    
    - Jogos em tempo real priorizam **[[latência]] baixa** em vez de confiabilidade absoluta.
        
3. **[[VoIP]] (Voice over IP)**
    
    - Chamadas de voz e vídeo usam UDP para transmissão rápida de pacotes de áudio.
        
4. **[[DNS]] (Domain Name System)**
    
    - Consultas DNS utilizam UDP para respostas rápidas e simples.
        
5. **Protocolos modernos**
    
    - [[QUIC]] (usado no HTTP/3) é construído sobre UDP para aproveitar **baixa latência e multiplexação de fluxos**.
        

---

# ⚠️ Limitações do UDP

- **Sem confiabilidade** → dados podem se perder ou chegar fora de ordem.
    
- **Sem controle de congestionamento** → pode gerar sobrecarga na rede.
    
- **Sem autenticação ou criptografia** → normalmente precisa ser combinado com TLS/DTLS para segurança.
    

---

# 🏆 Importância do UDP

- **Velocidade** → essencial para aplicações em tempo real.
    
- **Eficiência** → menor overhead comparado ao TCP.
    
- **Flexibilidade** → permite protocolos superiores implementarem suas próprias regras de confiabilidade.
    
- **Base para inovação** → protocolos modernos como **QUIC e streaming de mídia** dependem de UDP.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|UDP (User Datagram Protocol)|
|Origem|Criado por David P. Reed, RFC 768, 1980|
|Função|Transporte de datagramas sem conexão e sem confiabilidade|
|Características|Sem conexão, não confiável, baixa latência, cabeçalho simples|
|Aplicações|DNS, VoIP, streaming de vídeo/áudio, jogos online, QUIC|
|Limitações|Sem entrega garantida, sem ordem, sem controle de congestionamento|
|Importância|Velocidade, eficiência, flexibilidade para aplicações em tempo real|