
# Conceito


Um **packet** (em inglês) ou **pacote** (em português) é a **unidade básica de dados transmitida em uma rede de computadores** que usa **comutação de pacotes** (como a Internet).

---

## 📌 Estrutura de um pacote

Um pacote não é apenas "o dado", ele contém **informações extras para garantir que chegue corretamente**:

1. **Cabeçalho (header):** informações de controle
    
    - Endereço de origem (quem envia)
        
    - Endereço de destino (quem recebe)
        
    - Número de sequência (para remontar pacotes na ordem)
        
    - Protocolos usados (ex.: TCP, UDP, IP)
        
2. **Payload (carga útil):** os dados de fato (ex.: parte de uma página web, um pedaço de vídeo, um arquivo).
    
3. **Trailer (rodapé, opcional):** usado para checagem de erros (ex.: CRC).
    

---

## 🔑 Como funciona

- Quando você envia uma mensagem grande (um vídeo, e-mail, etc.), ela é **quebrada em vários pacotes**.
    
- Cada pacote pode seguir **caminhos diferentes pela rede**.
    
- No destino, eles são **reorganizados na ordem correta** e reconstituem a mensagem original.
    

---

## 📊 Exemplo prático

Imagine que você manda a frase:  
**"HELLO"**

Ela pode ser quebrada em pacotes:

- Pacote 1: **H**
    
- Pacote 2: **E**
    
- Pacote 3: **L**
    
- Pacote 4: **L**
    
- Pacote 5: **O**
    

Cada um viaja pela rede com um “envelope” (cabeçalho + carga útil). No final, o receptor junta tudo e lê “HELLO”.

---

✅ **Resumo:**  
Um **pacote** é um “envelope digital” que carrega dados + informações de controle para que a comunicação funcione de forma eficiente, mesmo em redes caóticas como a Internet.

# Histórico

O conceito de **packet** (pacote de dados em redes) foi inventado no **final dos anos 1960**, quase ao mesmo tempo, por pesquisadores que trabalhavam em projetos diferentes.

---

## 📌 Principais nomes ligados à invenção do _packet switching_:

1. **Paul Baran (EUA)**
    
    - Pesquisador da **RAND Corporation**.
        
    - Em 1960–1962 propôs redes de comunicação militares **resistentes a ataques nucleares**.
        
    - Ele chamou os blocos de dados de **“message blocks”**, que depois evoluíram para o conceito de pacotes.
        
2. **Donald Davies (Reino Unido)**
    
    - Pesquisador do **National Physical Laboratory (NPL)**.
        
    - Em 1965 usou pela primeira vez o termo **“packet”** para descrever essas unidades de dados.
        
    - Implementou uma das primeiras redes de comutação de pacotes no NPL.
        
3. **Leonard Kleinrock (EUA)**
    
    - Professor da UCLA.
        
    - Desenvolveu a **teoria matemática da comutação de pacotes** e aplicou-a no projeto da **ARPANET** (a precursora da Internet).
        

---

## 📊 Resumindo:

- **Paul Baran** → ideias iniciais (anos 60).
    
- **Donald Davies** → inventou o nome _packet_ e aplicou em rede prática.
    
- **Kleinrock e equipe da [[ARPANET]] → implementaram em grande escala (1969).
    

✅ Então, podemos dizer que **Donald Davies “batizou” o packet**, mas ele nasceu da **convergência das pesquisas de Baran, Davies e Kleinrock**.