## **1. Definição técnica**

**TCP/IP** é um **conjunto de protocolos de comunicação** usados para **interconectar dispositivos em redes digitais**, incluindo a Internet. O nome vem de dois protocolos centrais:

- **TCP (Transmission Control Protocol):** garante **transmissão confiável de dados**, controle de erros e entrega em ordem.
    
- **IP (Internet Protocol):** cuida do **endereçamento e roteamento de pacotes** entre dispositivos na rede.
    

Portanto, TCP/IP é **a base da Internet moderna**, permitindo que computadores “conversem” de forma padronizada.

---

## **2. Histórico**

- Desenvolvido nos **anos 1970** por **Vinton Cerf e Robert Kahn**.
    
- Criado para a **[[ARPANET]]**, a primeira rede de computadores distribuída.
    
- Objetivo: permitir que **redes heterogêneas se comunicassem** usando um padrão comum.
    

---

## **3. Arquitetura TCP/IP**

O modelo TCP/IP é **em camadas**, similar ao modelo OSI, com quatro níveis principais:

| Camada                   | Função                                                                        | Protocolos comuns                    |
| ------------------------ | ----------------------------------------------------------------------------- | ------------------------------------ |
| **Aplicação**            | Interfaces para softwares e usuários, define formatos e regras de comunicação | [[HTTP]], [[FTP]], [[SMTP]], [[DNS]] |
| **Transporte**           | Garante entrega confiável ou rápida dos dados                                 | TCP (confiável), UDP (rápido)        |
| **Internet**             | Endereçamento e roteamento de pacotes entre redes                             | IP, ICMP                             |
| **Acesso à rede / Link** | Controle físico e lógico de transmissão na rede local (LAN/WAN)               | Ethernet, Wi-Fi, PPP                 |

---

## **4. Funcionamento resumido**

1. **Fragmentação dos dados:**
    
    - Aplicação envia dados → TCP divide em segmentos.
        
2. **Encapsulamento e endereçamento:**
    
    - IP adiciona endereços de origem e destino → transforma segmentos em pacotes.
        
3. **Roteamento e transmissão:**
    
    - Pacotes viajam pelos roteadores, seguindo o melhor caminho até o destino.
        
4. **Reordenação e verificação:**
    
    - TCP no destino reorganiza pacotes e verifica integridade → entrega os dados completos à aplicação.
        

---

## **5. Características do TCP/IP**

- **Escalável:** suporta redes pequenas e globais (Internet).
    
- **Padronizado:** permite interoperabilidade entre diferentes sistemas.
    
- **Robusto e resiliente:** roteamento dinâmico permite desviar pacotes de falhas.
    
- **Flexível:** suporta múltiplos tipos de aplicações (web, email, streaming).
    

---

## **6. Diferença entre TCP e UDP**

|Protocolo|Característica principal|Uso típico|
|---|---|---|
|TCP|Confiável, entrega garantida, ordenada|Web (HTTP/HTTPS), email|
|UDP|Não confiável, rápido, sem verificação|Streaming, jogos online, VoIP|

---

✅ **Resumo especialista:**  
**TCP/IP** é o **pilar da Internet e das redes modernas**, combinando **endereçamento e roteamento via IP** com **transmissão confiável via TCP**, permitindo que diferentes dispositivos e redes se comuniquem de forma padronizada, escalável e resiliente.