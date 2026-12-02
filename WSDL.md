# 🌐 O que é WSDL

**WSDL (Web Services Description Language)** é uma **[[linguagem]] baseada em [[XML]]** usada para **descrever serviços web SOAP**, especificando:

- Quais **métodos/funções** o serviço oferece
    
- Como **acessar** esses métodos
    
- Quais **tipos de dados** são usados
    
- Quais **protocolos de transporte** são compatíveis
    

> Em outras palavras, o WSDL funciona como um **contrato formal** entre o serviço web e os clientes que vão consumi-lo.

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Desenvolvido no **final dos anos 1990** pelo **[[W3C]]** para padronizar a descrição de serviços SOAP.
        
2. **Objetivo**
    
    - Garantir que diferentes sistemas e linguagens pudessem **entender e consumir serviços web de forma automática**, sem intervenção manual.
        
3. **Padronização**
    
    - É um **padrão XML recomendado pelo W3C**, amplamente usado em **web services corporativos e governamentais**.
        

---

# ⚙️ Estrutura do WSDL

Um documento WSDL é baseado em XML e contém quatro elementos principais:

1. **Types**
    
    - Define os **tipos de dados** usados pelo serviço, geralmente via **XML Schema ([[XSD]])**.
        
2. **Message**
    
    - Define **mensagens** (inputs/outputs) que representam dados trocados pelo serviço.
        
3. **PortType (Interface)**
    
    - Agrupa operações do serviço (funções/métodos) e define os **tipos de mensagens para cada operação**.
        
4. **Binding**
    
    - Especifica **como o serviço será acessado**: protocolos (HTTP, SMTP) e formatos de dados (SOAP).
        
5. **Service**
    
    - Define o **endpoint** (URL) onde o serviço está disponível.
        

Exemplo simplificado de WSDL:

`<definitions name="UserService" targetNamespace="http://example.com/users">     <types>         <!-- definição de tipos de dados XML Schema -->     </types>     <message name="GetUserRequest">         <part name="UserId" type="xsd:int"/>     </message>     <portType name="UserServicePortType">         <operation name="GetUser">             <input message="tns:GetUserRequest"/>             <output message="tns:GetUserResponse"/>         </operation>     </portType>     <binding name="UserServiceBinding" type="tns:UserServicePortType">         <soap:binding transport="http://schemas.xmlsoap.org/soap/http"/>     </binding>     <service name="UserService">         <port binding="tns:UserServiceBinding" address="http://example.com/UserService"/>     </service> </definitions>`

---

# 🌍 Aplicações do WSDL

1. **Integração de sistemas corporativos**
    
    - ERPs, sistemas financeiros e governamentais usam WSDL para consumir serviços SOAP.
        
2. **Geração automática de código cliente**
    
    - Ferramentas podem **gerar classes ou métodos automaticamente** para consumir o serviço, baseadas no WSDL.
        
3. **Documentação formal de serviços web**
    
    - Serve como **contrato oficial** entre desenvolvedores e clientes do serviço.
        
4. **Validação e interoperabilidade**
    
    - Permite **verificar compatibilidade** de dados, operações e protocolos entre diferentes plataformas.
        

---

# 🏆 Vantagens do WSDL

- **Padronização** → clientes sabem exatamente como consumir o serviço.
    
- **Automação** → gera código cliente automaticamente.
    
- **Interoperabilidade** → suporta múltiplas linguagens e plataformas.
    
- **Contratos claros** → reduz erros de integração e inconsistência de dados.
    

---

# ⚠️ Limitações do WSDL

- **Complexidade** → difícil de escrever e manter manualmente.
    
- **Verboso** → arquivos grandes para serviços complexos.
    
- **Focado em SOAP** → não é usado em APIs REST modernas.
    
- **Curva de aprendizado** → exige conhecimento de XML, XSD e padrões SOAP.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|WSDL (Web Services Description Language)|
|Origem|Criado pelo W3C no final dos anos 1990|
|Função|Descrever formalmente serviços web SOAP|
|Estrutura|Types, Message, PortType, Binding, Service|
|Aplicações|Integração corporativa, geração automática de código, documentação de serviços|
|Vantagens|Padronização, automação, interoperabilidade, contratos claros|
|Limitações|Verbosidade, complexidade, foco em SOAP, curva de aprendizado|