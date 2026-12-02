# 🌐 O que é API SOAP

**[[SOAP]] (Simple Object Access Protocol)** é um **protocolo de comunicação baseado em [[XML]]** utilizado para **troca estruturada de informações entre sistemas distribuídos**.

- SOAP define **como as mensagens devem ser formatadas e transmitidas**, garantindo **interoperabilidade e confiabilidade**.
    
- Muito usado em **web services corporativos, governamentais e financeiros**.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Desenvolvido no final dos anos **1990** pela **Microsoft, IBM e outros parceiros do W3C**.
        
    - Padronizado como **recomendação [[W3C]] em 2000**.
        
2. **Objetivo**
    
    - Facilitar **interoperabilidade entre diferentes plataformas, linguagens de programação e sistemas operacionais**.
        
    - Garantir que sistemas complexos pudessem **comunicar-se de forma segura e padronizada**.
        
3. **Padronização**
    
    - SOAP utiliza padrões complementares como:
        
        - **[[WSDL]] (Web Services Description Language)** → descreve o serviço, métodos e tipos de dados.
            
        - **[[XSD]] (XML Schema Definition)** → define estrutura e tipos de dados.
            
        - **[[WS-Security]]** → padrões de segurança em mensagens SOAP.
            

---

# ⚙️ Como API SOAP Funciona

1. **Base em XML**
    
    - Todas as mensagens SOAP são **documentos XML bem-formados**, incluindo cabeçalho (header) e corpo (body).
        
2. **Transporte**
    
    - Pode ser transmitido via **[[HTTP]], [[HTTPS]], [[SMTP]], [[TCP]]**, mas HTTP/HTTPS é o mais comum.
        
3. **Estrutura de Mensagem**
    
    `<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">     <soap:Header>         <!-- informações opcionais -->     </soap:Header>     <soap:Body>         <GetUserDetails>             <UserId>42</UserId>         </GetUserDetails>     </soap:Body> </soap:Envelope>`
    
4. **Descrição e Contrato**
    
    - O **WSDL** define quais métodos estão disponíveis, tipos de dados e como acessar o serviço.
        
    - Permite que diferentes sistemas **consumam a API de forma automática**.
        

---

# 🌍 Aplicações do SOAP

1. **Web Services Corporativos**
    
    - Integração entre ERPs, sistemas financeiros, bancos, seguros e governos.
        
2. **Pagamentos e transações financeiras**
    
    - SOAP garante **transações seguras e confiáveis**, com logs e validações robustas.
        
3. **Setores regulados**
    
    - Saúde, telecom e governo usam SOAP para **conformidade com padrões** (ex: NF-e no Brasil, HL7 em saúde).
        
4. **Sistemas legados**
    
    - Muitos sistemas antigos ainda dependem de SOAP para **interoperabilidade confiável**.
        

---

# 🏆 Vantagens do SOAP

- **Interoperabilidade** → funciona em diferentes plataformas e linguagens.
    
- **Segurança integrada** → padrões WS-Security permitem criptografia, autenticação e assinatura digital.
    
- **Transações confiáveis** → suporta **ACID e controle de mensagens**.
    
- **Padronização** → WSDL e XSD definem contrato claro entre cliente e servidor.
    

---

# ⚠️ Limitações do SOAP

- **Mais verboso** → mensagens XML são grandes e complexas.
    
- **Mais lento** → parsing e transporte consomem mais recursos que REST ou JSON.
    
- **Menos flexível** → alterações exigem atualização de WSDL e contratos.
    
- **Complexidade de implementação** → requer bibliotecas específicas e aprendizado de padrões WS-*.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|SOAP (Simple Object Access Protocol)|
|Origem|Criado por Microsoft, IBM e W3C, padronizado em 2000|
|Função|Protocolo de comunicação entre sistemas distribuídos via XML|
|Estrutura|Envelope (header + body), baseado em XML, contrato via WSDL|
|Transporte|HTTP, HTTPS, SMTP, TCP|
|Aplicações|Web services corporativos, transações financeiras, setores regulados, sistemas legados|
|Vantagens|Interoperabilidade, segurança, confiabilidade, padronização|
|Limitações|Verbosidade, lentidão, complexidade, menos flexível|