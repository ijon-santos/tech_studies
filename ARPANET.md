Primeira rede de computadores em [[comutação]]de [[Pacotes]]

## **1. Contexto histórico e motivação**

Nos anos 1960, o Departamento de Defesa dos EUA, via [[ARPA]] (Advanced Research Projects Agency, hoje DARPA)**, enfrentava dois desafios principais:

1. **Resiliência de comunicações militares:**
    
    - Como criar uma rede que continuasse operante mesmo se parte dela fosse destruída (por exemplo, em um ataque nuclear)?
        
2. **Compartilhamento de recursos de computação:**
    
    - Supercomputadores eram caros e centralizados em algumas universidades e laboratórios de pesquisa.
        
    - A ideia era permitir que cientistas em locais diferentes compartilhassem recursos computacionais.
        

---

## **2. Conceito central: comutação de pacotes**

Antes da ARPANET, redes eram **baseadas em [[comutação de circuitos]] , como a telefonia tradicional:

- Um caminho exclusivo era estabelecido entre dois pontos antes da comunicação.
    
- Ineficiente para uso de recursos e vulnerável a falhas no caminho.
    

A ARPANET adotou **[[comutação de pacotes]]**, seguindo os conceitos de **Paul Baran (RAND)** e **Donald Davies (NPL)**:

- Cada mensagem era dividida em **pacotes independentes**.
    
- Cada pacote carregava informações de **endereço, ordem e verificação de erros**.
    
- Os pacotes podiam seguir **rotas diferentes**, permitindo redundância e maior eficiência.
    

---

## **3. Arquitetura da ARPANET**

### **Nó da rede: Interface Message Processor ([[IMP]])**

- O **IMP** era um computador especializado que funcionava como **roteador primitivo**.
    
- Funções do IMP:
    
    - Receber pacotes de computadores host.
        
    - Determinar a rota mais eficiente até o destino.
        
    - Encaminhar pacotes para outro IMP ou host final.
        

### **Hosts**

- Computadores conectados à ARPANET, geralmente supercomputadores universitários ou de laboratórios.
    
- Rodavam o software que enviava e recebia pacotes, delegando a entrega ao IMP.
    

### **Topologia inicial**

- Primeiros quatro nós (1969):
    
    1. [[UCLA]]
        
    2. [[Stanford Research Institute (SRI)]]
        
    3. [[UCSB]] (Universidade da Califórnia, Santa Bárbara)
        
    4. [[University of Utah]]
        
- Expansão gradual para mais universidades e centros de pesquisa.
    

---

## **4. [[Protocolos]]**

### **[[NCP]] – Network Control Protocol**

- Antes do [[TCP/IP]], a ARPANET usava o **NCP** (1970s).
    
- Responsável por:
    
    - Estabelecer conexões entre hosts
        
    - Dividir mensagens em pacotes
        
    - Entregar pacotes confiavelmente
        

### **Transição para [[TCP/IP]]**

- Em 1983, todos os nós da ARPANET migraram para **TCP/IP**, tornando a ARPANET a **primeira rede baseada em protocolos da Internet moderna**.
    

---

## **5. Impactos e legado**

1. **Validação da comutação de pacotes:**
    
    - Mostrou que redes descentralizadas eram eficientes e resilientes.
        
2. **Base tecnológica da Internet:**
    
    - TCP/IP desenvolvido sobre a ARPANET é o núcleo da Internet atual.
        
3. **Modelos de comunicação distribuída:**
    
    - Conceitos como **[[roteamento dinâmico]], [[retransmissão de pacotes]] e [[redundância]]** vêm da ARPANET.
        

---

## **6. Curiosidades técnicas**

- A primeira mensagem enviada foi **“LO”**, em vez de “LOGIN”, porque o sistema travou no segundo caractere (1969).
    
- Cada IMP inicial usava **processadores Honeywell DDP-516**.
    
- A ARPANET cresceu para mais de **100 nós nos anos 1970** antes de migrar para redes universitárias e corporativas.
    

---

✅ **Resumo como especialista:**

A **ARPANET** foi uma rede pioneira que implementou **comutação de pacotes com redundância e roteamento dinâmico**, conectando computadores de pesquisa nos EUA. Seu design inovador levou à criação do **TCP/IP**, base da Internet moderna. Os IMPs funcionavam como **roteadores primitivos**, e protocolos como NCP permitiam comunicação confiável entre hosts. Em termos conceituais, a ARPANET provou que **redes distribuídas e tolerantes a falhas eram viáveis**, mudando para sempre a forma como computação e comunicação digital evoluíram.