# 🌐 O que é uma API RPC

**RPC (Remote Procedure Call)** é um **mecanismo que permite a execução de procedimentos/funções em um servidor remoto**, como se fossem locais, escondendo a complexidade da comunicação pela rede.

- As APIs de RPC expõem métodos ou funções que podem ser **chamados por clientes remotos**, recebendo resultados de volta.
    
- Amplamente usado em **sistemas distribuídos e microsserviços**.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Conceito desenvolvido nos anos **1980**, junto ao crescimento de sistemas distribuídos.
        
    - Inspirado por **procedimentos locais em linguagens como C**, estendido para execução remota.
        
2. **Objetivo**
    
    - Simplificar a comunicação entre processos em máquinas diferentes, como se o código remoto fosse **chamado localmente**.
        
3. **Evolução**
    
    - Surgiram variações como **JSON-RPC e XML-RPC**, que usam formatos de dados padronizados e HTTP como transporte.
        

---

# ⚙️ Como Funciona uma API RPC

1. **Cliente chama um método remoto**
    
    - A chamada parece local, mas é serializada e enviada pela rede.
        
2. **Servidor recebe a chamada**
    
    - Deserializa os parâmetros, executa a função/método e retorna o resultado.
        
3. **Transporte**
    
    - RPC clássico → TCP/IP ou UDP
        
    - JSON-RPC / XML-RPC → HTTP ou HTTPS
        

Exemplo **JSON-RPC**:

**Requisição:**

`{   "jsonrpc": "2.0",   "method": "getUser",   "params": { "userId": 42 },   "id": 1 }`

**Resposta:**

`{   "jsonrpc": "2.0",   "result": { "name": "Ijon Santos", "age": 42 },   "id": 1 }`

---

# 🏷️ Tipos de RPC

1. **Síncrono**
    
    - Cliente espera resposta do servidor antes de continuar.
        
    - Exemplo: chamadas tradicionais JSON-RPC e XML-RPC.
        
2. **Assíncrono**
    
    - Cliente continua processamento e recebe resposta posteriormente.
        
    - Exemplo: gRPC com streaming ou callbacks.
        
3. **gRPC (Google RPC)**
    
    - Moderno framework de RPC que usa **Protobuf** para serialização eficiente.
        
    - Suporta **streaming bidirecional e multiplataforma**.
        

---

# 🌍 Aplicações do RPC

1. **Sistemas distribuídos corporativos**
    
    - Microsserviços comunicando-se de forma transparente.
        
2. **Integração entre serviços legados**
    
    - Sistemas antigos expõem métodos via XML-RPC ou JSON-RPC.
        
3. **APIs internas de empresas**
    
    - Serviços internos podem expor funções críticas como métodos remotos seguros.
        
4. **Streaming e comunicação em tempo real**
    
    - gRPC é usado em aplicações de vídeo, chat e IoT.
        

---

# 🏆 Vantagens do RPC

- **Transparência** → cliente chama função remota como se fosse local.
    
- **Simplicidade de uso** → abstrai complexidade de transporte e serialização.
    
- **Eficiência** → protocolos modernos (gRPC) são rápidos e leves.
    
- **Suporte a multiplataforma** → interoperabilidade entre diferentes linguagens.
    

---

# ⚠️ Limitações do RPC

- **Dependência de rede** → falhas de comunicação podem travar a aplicação.
    
- **Depuração mais difícil** → problemas remotos são menos visíveis que locais.
    
- **Segurança** → chamadas remotas exigem criptografia e autenticação.
    
- **Versionamento** → mudanças em métodos exigem atualização de clientes.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|RPC (Remote Procedure Call)|
|Origem|Anos 1980, sistemas distribuídos|
|Função|Executar funções/métodos em servidores remotos como se fossem locais|
|Protocolos|TCP, UDP, HTTP, HTTPS|
|Variações|JSON-RPC, XML-RPC, gRPC|
|Aplicações|Microsserviços, sistemas corporativos, integração de serviços legados, streaming em tempo real|
|Vantagens|Transparência, simplicidade, eficiência, multiplataforma|
|Limitações|Dependência de rede, depuração difícil, segurança, versionamento|