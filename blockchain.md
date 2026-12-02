## **1. Definição técnica**

**Blockchain** é um **sistema de registro distribuído, seguro e imutável**, estruturado como uma **cadeia de blocos de informações**, onde cada bloco contém um conjunto de transações ou dados e está **ligado criptograficamente ao bloco anterior**.

Em outras palavras, é uma **base de dados distribuída** que:

1. Não depende de **autoridade central**.
    
2. Permite que múltiplos participantes verifiquem e validem transações.
    
3. Garante **integridade, transparência e rastreabilidade**.
    

---

## **2. Origem e etimologia**

- **Termo “blockchain”** = “cadeia de blocos” (inglês _block_ = bloco, _chain_ = cadeia).
    
- Conceito popularizado em **2008 por [[Satoshi Nakamoto]]** com a criação do **[[Bitcoin]]**.
    
- Baseia-se em princípios de **[[criptografia]], [[redes distribuídas]] e [[teoria de consenso]]**.
    

---

## **3. Estrutura de um bloco**

Cada bloco na blockchain geralmente contém:

1. **Cabeçalho (Header)**
    
    - **[[Hash]] do bloco anterior** → garante ligação e imutabilidade.
        
    - **Timestamp** → registro da data e hora.
        
    - **[[Nonce]]** (em blockchains com proof-of-work) → número usado para validação criptográfica.
        
2. **Transações / Dados**
    
    - Lista de operações ou informações armazenadas de forma verificada.
        
3. **Hash do bloco**
    
    - Código único que representa o conteúdo do bloco; qualquer alteração invalida o hash.
        

---

## **4. Funcionamento geral**

1. **Criação de uma transação**
    
    - Um usuário inicia uma operação (ex.: transferência de criptomoeda, registro de contrato).
        
2. **Validação**
    
    - A transação é verificada por **[[nós]] participantes** da rede (mineradores ou validadores).
        
    - Garantia de integridade por **criptografia e protocolos de consenso**.
        
3. **Agrupamento em bloco**
    
    - Transações validadas são agrupadas em um bloco.
        
4. **Ligação à cadeia**
    
    - Cada novo bloco inclui o **hash do bloco anterior**, formando a **cadeia cronológica**.
        
5. **Distribuição**
    
    - Todos os nós da rede recebem a atualização, garantindo **transparência e [[redundância]]**.
        

---

## **5. Tipos de blockchain**

|Tipo|Descrição|Exemplos|
|---|---|---|
|**Pública**|Qualquer pessoa pode participar e validar transações.|Bitcoin, Ethereum|
|**Privada**|Apenas entidades autorizadas podem participar e validar.|Hyperledger Fabric|
|**Permissionada / Híbrida**|Combina aspectos públicos e privados; acesso restrito, mas algumas transações são visíveis publicamente.|R3 Corda|

---

## **6. Princípios-chave**

1. **Descentralização**
    
    - Não depende de servidor ou autoridade central.
        
2. **Imutabilidade**
    
    - Uma vez registrado, um bloco **não pode ser alterado sem consenso da rede**.
        
3. **Transparência e rastreabilidade**
    
    - Qualquer nó pode verificar transações passadas, aumentando confiança.
        
4. **Segurança criptográfica**
    
    - Usa **hashes, criptografia de chave pública/privada e assinatura digital**.
        
5. **Consenso distribuído**
    
    - Protocolos como **Proof of Work (PoW)**, **Proof of Stake (PoS)**, **Practical Byzantine Fault Tolerance (PBFT)** garantem que todos os nós concordem com o estado da blockchain.
        

---

## **7. Vantagens**

- **Segurança:** difícil de fraudar devido à ligação criptográfica entre blocos.
    
- **Resiliência:** sistemas distribuídos suportam falhas e ataques.
    
- **Transparência:** histórico completo das transações é público ou auditável.
    
- **Redução de intermediários:** permite transações peer-to-peer.
    

---

## **8. Limitações e desafios**

- **Escalabilidade:** blockchains públicas podem ser lentas (ex.: Bitcoin processa ~7 tx/s).
    
- **Consumo de energia:** blockchains PoW requerem grande poder computacional.
    
- **Armazenamento:** crescimento contínuo da cadeia exige espaço.
    
- **Regulatório:** questões legais e fiscais em transações digitais.
    

---

## **9. Aplicações práticas**

1. **[[Criptomoedas]]:** Bitcoin, Ethereum.
    
2. **Contratos inteligentes ([[smart contracts]]):** Ethereum, Solana.
    
3. **Rastreamento de cadeias de suprimentos:** Walmart, Maersk.
    
4. **Votação digital:** sistemas seguros e auditáveis.
    
5. **Identidade digital:** validação e proteção de dados pessoais.
    

---

✅ **Resumo especialista:**  
**Blockchain** é uma **cadeia de blocos criptograficamente ligados**, distribuída entre múltiplos nós, garantindo **transparência, imutabilidade e resiliência** sem necessidade de intermediários. É a **base tecnológica de criptomoedas, contratos inteligentes e sistemas distribuídos**, aplicando conceitos de **criptografia, consenso distribuído e sistemas complexos** para criar registros confiáveis e resistentes a falhas.