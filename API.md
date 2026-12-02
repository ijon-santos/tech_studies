# 🌐 O que é uma API

**API (Application Programming Interface)** é um **conjunto de regras, protocolos e ferramentas** que permite que **diferentes sistemas, aplicativos ou componentes de software se comuniquem entre si**.

- Funciona como uma <span style="background:#fff88f">**ponte entre sistemas**</span>, permitindo que um software “peça” dados ou funcionalidades a outro sem precisar conhecer sua implementação interna.
    
- Pode ser usada para **web, sistemas operacionais, bibliotecas, [[Banco de Dados]], dispositivos e serviços em nuvem**.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Primeiros conceitos de API**
    
    - Surgiram com **bibliotecas de programação** e **interfaces de sistemas operacionais** na década de 1960–1970.
        
    - Objetivo: **padronizar o acesso a funcionalidades de software**, evitando que cada programador tivesse que reinventar códigos comuns.
        
2. **Evolução para APIs modernas**
    
    - Com a popularização da **Internet e da Web** (1990s), surgiram as **APIs web**, permitindo integração de serviços online.
        
    - Hoje, APIs são essenciais em **aplicações móveis, serviços em nuvem, e-commerce, redes sociais e IoT**.
        
3. **Contexto**
    
    - APIs tornaram possível criar **ecossistemas de software interconectados**, como Google Maps integrado em aplicativos, pagamentos via Stripe ou login via OAuth.
        

---

# ⚙️ Como uma API Funciona

1. **Definição de [[endpoint]]s**
    
    - Um endpoint é um **ponto de acesso**, geralmente uma [[URL]], onde um cliente pode **fazer requisições à API**.
        
2. **Requisições e respostas**
    
    - O cliente envia uma **requisição** ([[request]]) contendo parâmetros ou dados.
        
    - A API processa a requisição e retorna uma **resposta** ([[response]]), normalmente em **[[JSON]] ou [[XML]]**.
        
3. **Protocolo**
    
    - APIs web modernas geralmente usam **[[HTTP]]/[[HTTPS]]** como protocolo de transporte.
        
    - Métodos comuns incluem:
        
        - `[[GET]]` → buscar dados
            
        - `[[POST]]` → criar dados
            
        - `[[PUT]]` → atualizar dados
            
        - `[[DELETE]]` → remover dados
            

---

# 🔑 Componentes de uma API

1. **Endpoints** → URLs que representam recursos ou ações.
    
2. **Métodos/Verbos HTTP** → definem tipo de operação (GET, POST, PUT, DELETE).
    
3. **Headers** → informações adicionais sobre autenticação, tipo de dado, etc.
    
4. **[[Payload]]/[[Body]]** → dados enviados em requisições POST ou PUT.
    
5. **Response** → dados retornados pela API, status da operação e mensagens de erro.
    

---

# 🌍 Aplicações de APIs

- **Web e Mobile** → integração de serviços (ex.: mapas, pagamentos, redes sociais).
    
- **Serviços em nuvem** → [[AWS]], [[Azure]], [[Google Cloud]] oferecem APIs para gerenciar recursos.
    
- **[[Automação]]** → integração entre sistemas corporativos ([[ERP]], [[CRM]], [[BI]]).
    
- **[[IoT]]** → dispositivos inteligentes trocam dados com servidores via APIs.
    
- **Inteligência Artificial** → APIs permitem usar modelos de [[Inteligência Artificial]] sem precisar implementá-los localmente.
    

---

# 🏆 Importância das APIs

1. **Integração** → conecta diferentes sistemas e plataformas.
    
2. **Reutilização** → desenvolvedores podem usar funcionalidades existentes.
    
3. **[[Escalabilidade]]** → sistemas podem evoluir separadamente mantendo compatibilidade.
    
4. **Segurança** → permite acesso controlado a dados e serviços.
    
5. **Inovação** → empresas podem criar novos produtos rapidamente usando APIs externas.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|API (Application Programming Interface)|
|Função|Permitir comunicação e integração entre softwares|
|Origem|Bibliotecas e interfaces de sistemas operacionais (décadas de 1960–1970)|
|Evolução|APIs Web modernas permitem serviços em nuvem, mobile e IoT|
|Componentes|Endpoints, métodos HTTP, headers, payload, response|
|Aplicações|Web, mobile, cloud, IoT, automação, IA|
|Importância|Integração, reutilização, escalabilidade, segurança e inovação|
# 🏷️ Tipos de APIs

As APIs podem ser classificadas de diferentes formas, dependendo do **acesso, arquitetura e finalidade**.

---

## 1️⃣ Quanto ao Acesso

1. **APIs Públicas (Open APIs)**
    
    - Disponíveis para qualquer desenvolvedor ou empresa.
        
    - Facilitam integração com terceiros e inovação externa.
        
    - **Exemplo:** API do Twitter, API do Google Maps.
        
2. **APIs Privadas (Internal APIs)**
    
    - Restritas ao uso interno de uma empresa.
        
    - Usadas para conectar diferentes sistemas internos ou microsserviços.
        
    - **Exemplo:** APIs internas de um ERP corporativo.
        
3. **APIs Parceiras (Partner APIs)**
    
    - Disponíveis apenas para parceiros estratégicos mediante contrato.
        
    - Controla acesso e monetiza integrações externas.
        
    - **Exemplo:** APIs de pagamentos de bancos ou gateways de e-commerce.
        

---

## 2️⃣ Quanto à Arquitetura

1. **[[APIs REST]] (Representational State Transfer)**
    
    - Baseadas em **HTTP** e conceitos de **recursos** (GET, POST, PUT, DELETE) para operações [[CRUD]]
        
    - Popular por ser **simples, escalável e leve**.
        
    - **Exemplo:** REST API do GitHub.
        
2. **[[APIs SOAP]] (Simple Object Access Protocol)**
    
    - Baseadas em XML e protocolos padrões como HTTP, SMTP.
        
    - Mais **formal e seguro**, com suporte a transações e padrões empresariais.
        
    - **Exemplo:** Web services de bancos ou governo (NF-e no Brasil).
        
3. **[[APIs GraphQL]]**
    
    - Permite que o cliente **especifique exatamente os dados que quer receber**.
        
    - Reduz sobrecarga de dados e melhora performance.
        
    - **Exemplo:** APIs do Facebook e GitHub GraphQL.
        
4. **[[APIs RPC]] (Remote Procedure Call)**
    
    - Executam **funções remotas** em outro servidor, retornando resultados.
        
    - Pode usar JSON-RPC ou XML-RPC como protocolos de transporte.
        
    - **Exemplo:** APIs internas de sistemas legados.
        

---

## 3️⃣ Quanto à Finalidade

1. **APIs de Dados (Data APIs)**
    
    - Exposições de dados estruturados para consulta e análise.
        
    - **Exemplo:** APIs de meteorologia, APIs financeiras, APIs de COVID-19.
        
2. **APIs de Serviços (Service APIs)**
    
    - Exposição de funcionalidades de software para execução remota.
        
    - **Exemplo:** APIs de pagamento (Stripe, PayPal), APIs de envio de mensagens (Twilio).
        
3. **APIs de Hardware (Hardware APIs)**
    
    - Permitem acesso a dispositivos físicos, sensores ou periféricos.
        
    - **Exemplo:** APIs de câmeras, GPS ou impressoras.
        
4. **APIs de Biblioteca (Library APIs)**
    
    - Conjunto de funções e métodos fornecidos por **bibliotecas ou frameworks**.
        
    - **Exemplo:** APIs de manipulação de arquivos, gráficos ou banco de dados.
        

---

# 🔑 Resumo Visual

|Classificação|Tipos|Características|Exemplos|
|---|---|---|---|
|Acesso|Pública|Qualquer desenvolvedor|Twitter, Google Maps|
||Privada|Uso interno|Microsserviços internos|
||Parceira|Uso restrito a parceiros|APIs de bancos|
|Arquitetura|REST|HTTP, leve, recursos|GitHub REST API|
||SOAP|XML, formal, seguro|Web services de governo|
||GraphQL|Consulta flexível|Facebook, GitHub GraphQL|
||RPC|Chamada de funções remotas|JSON-RPC, XML-RPC|
|Finalidade|Dados|Exposição de dados|Meteorologia, Financeiro|
||Serviços|Funcionalidades remotas|Stripe, Twilio|
||Hardware|Acesso a dispositivos|GPS, câmeras|
||Biblioteca|Funções de software|Frameworks Java, Python|