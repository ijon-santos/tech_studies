# 🌐 O que é QUIC

 (Quick UDP Internet Connections)

**QUIC** é um **protocolo de transporte de rede**, desenvolvido pelo [[Google]], que visa **substituir ou complementar o [[TCP]]** para conexões de Internet, combinando **baixa latência, segurança e confiabilidade**.

- Funciona sobre **[[UDP]] (User Datagram Protocol)** em vez de TCP.
    
- Integra **[[TLS]] 1.3** nativamente, garantindo **[[criptografia]] e [[autenticação]]** por padrão.
    
- Otimizado para **reduzir o tempo de estabelecimento de conexão e melhorar a performance em redes modernas**, especialmente móveis.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Desenvolvido pelo **Google** a partir de **2012**.
        
    - Motivação: melhorar **HTTP/2 sobre TCP**, que sofria com latência e “[[head-of-line blocking]]” (quando perda de um pacote bloqueia outros pacotes na mesma conexão).
        
2. **Padronização**
    
    - Em **2018**, começou a ser padronizado pelo **[[IETF]] (Internet Engineering Task Force)**.
        
    - [[RFC]] oficial publicada em **2021 (RFC 9000 e RFC 9001)**.
        
3. **Objetivo**
    
    - Criar um protocolo que permita **HTTP/3** funcionar de forma mais eficiente, com **menor latência, mais confiabilidade e segurança integrada**.
        

---

# ⚙️ Como o QUIC Funciona

1. **Base em UDP**
    
    - UDP é **leve e rápido**, mas não garante entrega ou ordem de pacotes.
        
    - QUIC implementa **controle de congestionamento, retransmissão e ordenação** sobre UDP.
        
2. **Handshake rápido**
    
    - QUIC combina **estabelecimento de conexão** e **TLS 1.3 handshake**, reduzindo múltiplas trocas de pacotes necessárias no TCP+TLS tradicional.
        
    - Isso diminui significativamente o **tempo de conexão inicial**.
        
3. **Multiplexação sem bloqueio**
    
    - Cada **fluxo de dados** é independente.
        
    - Evita o problema do **head-of-line blocking** do TCP, onde perda de um pacote bloqueia todos os outros na mesma conexão.
        
4. **Criptografia integrada**
    
    - Todas as conexões QUIC são criptografadas com **TLS 1.3**, sem necessidade de camadas externas como HTTPS separado do TCP.
        

---

# 🌍 Aplicações do QUIC

1. **HTTP/3**
    
    - QUIC é a base do **[[HTTP/3]]**, o novo padrão da Web.
        
    - Sites como **Google, [[YouTube]] e [[Facebook]]** já usam QUIC para melhorar performance e experiência do usuário.
        
2. **Streaming de Vídeo**
    
    - Reduz **latência e buffering**, melhorando transmissões em redes móveis ou instáveis.
        
3. **Jogos Online**
    
    - Conexões mais rápidas e resilientes a perda de pacotes são ideais para **jogos em tempo real**.
        
4. **[[VPN]]s e Aplicações de Baixa Latência**
    
    - QUIC é usado em VPNs modernas e serviços que demandam **alta velocidade e confiabilidade**.
        

---

# 🏆 Importância do QUIC

- **Redução de latência** → conexões iniciais mais rápidas que TCP+TLS.
    
- **Maior confiabilidade** → evita bloqueio de dados por perda de pacotes.
    
- **Segurança nativa** → criptografia integrada via TLS 1.3.
    
- **Eficiência em redes móveis** → mantém conexões mesmo em mudanças de IP ou rede.
    
- **Base do HTTP/3** → futuro da Web mais rápida e segura.
    

---

# ✅ Resumo

| Aspecto     | Detalhes                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------ |
| Nome        | QUIC (Quick UDP Internet Connections)                                                      |
| Origem      | Desenvolvido pelo Google, RFC padronizado pelo IETF em 2021                                |
| Função      | Protocolo de transporte rápido, seguro e confiável sobre UDP                               |
| Tecnologias | UDP, TLS 1.3, multiplexação de fluxos, controle de congestionamento                        |
| Aplicações  | HTTP/3, streaming de vídeo, jogos online, VPNs, aplicações de baixa latência               |
| Importância | Redução de latência, confiabilidade, segurança, eficiência em redes móveis, base do HTTP/3 |