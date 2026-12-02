# 🌐 O que é GraphQL

**GraphQL** é uma **[[linguagem]] de consulta para APIs** e um **runtime de execução** criado para permitir que clientes solicitem **exatamente os dados de que precisam**, evitando **[[overfetching]] (dados em excesso) e [[underfetching]] (dados insuficientes)**.

- Desenvolvido pelo **[[Facebook]]** em **2012** e liberado como **open-source em 2015**.
    
- Funciona como **uma alternativa mais flexível e eficiente ao REST**.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Desenvolvido internamente pelo **Facebook** para resolver problemas de APIs REST em seus aplicativos móveis.
        
2. **Problema que resolvia**
    
    - Aplicações móveis e web recebiam **muito mais dados do que precisavam**, causando lentidão e consumo desnecessário de rede.
        
    - REST exigia **múltiplas requisições** para obter dados relacionados, aumentando complexidade.
        
3. **Lançamento público**
    
    - Em 2015, GraphQL foi **liberado como projeto open-source**, permitindo que qualquer desenvolvedor criasse APIs com consultas precisas.
        

---

# ⚙️ Como GraphQL Funciona

1. **Consulta única e precisa**
    
    - O cliente define exatamente **quais campos deseja**.
        
    - Exemplo:
        
    
    `query {   user(id: 42) {     name     age     posts {       title       createdAt     }   } }`
    
2. **Resposta estruturada**
    
    - O servidor retorna apenas os dados solicitados:
        
    
    `{   "data": {     "user": {       "name": "Ijon Santos",       "age": 42,       "posts": [         { "title": "Aprendendo GraphQL", "createdAt": "2025-09-20" },         { "title": "APIs Avançadas", "createdAt": "2025-09-19" }       ]     }   } }`
    
3. **Tipos e Schema**
    
    - GraphQL define **um schema fortemente tipado**, descrevendo **objetos, tipos e relações**.
        
    - Permite validação automática e documentação da API.
        
4. **Operações principais**
    
    - **Query:** leitura de dados (equivalente a GET).
        
    - **Mutation:** criação, atualização ou remoção de dados (equivalente a POST/PUT/DELETE).
        
    - **Subscription:** escuta em tempo real de eventos ou mudanças de dados (ex.: WebSockets).
        

---

# 🌍 Aplicações do GraphQL

1. **APIs modernas para web e mobile**
    
    - Facebook, GitHub e Shopify usam GraphQL para **otimizar consumo de dados e performance**.
        
2. **Redução de requisições**
    
    - Em vez de várias chamadas REST, uma única consulta GraphQL pode retornar dados complexos.
        
3. **Integração de múltiplos serviços**
    
    - Permite **unificar dados de diferentes microserviços** em uma API consistente.
        
4. **Painéis e dashboards**
    
    - Ideal para aplicações que precisam **carregar dados sob demanda**.
        

---

# 🏆 Vantagens do GraphQL

- **Precisão de dados** → cliente recebe exatamente o que pediu.
    
- **Eficiência** → reduz número de requisições e volume de dados.
    
- **Schema fortemente tipado** → facilita validação e documentação automática.
    
- **Flexibilidade** → adiciona ou remove campos sem quebrar clientes existentes.
    
- **Suporte a tempo real** → subscriptions permitem atualização instantânea de dados.
    

---

# ⚠️ Limitações do GraphQL

- **Complexidade de implementação** → servidor exige mais lógica e configuração.
    
- **Caching mais difícil** → respostas variáveis tornam cache tradicional menos eficiente.
    
- **Sobrecarga em consultas complexas** → consultas mal planejadas podem sobrecarregar servidor.
    
- **Menos maduro que REST** → algumas ferramentas e integrações ainda focam em REST.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|GraphQL|
|Origem|Desenvolvido pelo Facebook em 2012, open-source em 2015|
|Função|Linguagem de consulta e runtime para APIs, retornando exatamente os dados solicitados|
|Operações|Query (leitura), Mutation (modificação), Subscription (tempo real)|
|Estrutura|Schema fortemente tipado, objetos e relações|
|Aplicações|APIs web/mobile modernas, integração de microserviços, dashboards, apps móveis|
|Vantagens|Precisão, eficiência, schema tipado, flexibilidade, suporte a tempo real|
|Limitações|Complexidade de implementação, caching difícil, consultas complexas podem sobrecarregar, menor maturidade que REST|
# 📊 Comparativo: GraphQL vs REST

|Aspecto|REST|GraphQL|
|---|---|---|
|**Estrutura de requisição**|Cada endpoint retorna dados fixos|Único endpoint, cliente define campos desejados|
|**Número de requisições**|Pode exigir múltiplas requisições para dados relacionados|Normalmente uma única requisição retorna todos os dados necessários|
|**Precisão de dados**|Pode retornar dados em excesso (overfetching) ou insuficientes (underfetching)|Cliente recebe exatamente os campos solicitados|
|**Formato de resposta**|JSON, XML ou outros|JSON padronizado|
|**Schema e validação**|Não há contrato formal de campos; documentação externa|Schema fortemente tipado e validado|
|**Flexibilidade**|Mudanças no endpoint podem quebrar clientes|Adição de novos campos não quebra clientes existentes|
|**Tempo real**|Requer WebSockets ou polling adicional|Suporta subscriptions nativas para tempo real|
|**Complexidade de implementação**|Simples de implementar|Mais complexa; servidor precisa interpretar queries e resolver dados|

---

# 🔑 Observações Visuais

### REST

`GET /users/42 Resposta: {   "id": 42,   "name": "Ijon Santos",   "age": 42,   "posts": [ ... ]  <-- Pode precisar de outra requisição /users/42/posts }`

### GraphQL

`Query: {   user(id: 42) {     name     age     posts {       title     }   } }  Resposta: {   "data": {     "user": {       "name": "Ijon Santos",       "age": 42,       "posts": [         { "title": "Aprendendo GraphQL" },         { "title": "APIs Avançadas" }       ]     }   } }`

**Diferencial Visual**:

- REST → múltiplos endpoints e respostas fixas → risco de overfetching/underfetching.
    
- GraphQL → query única, resposta personalizada → dados precisos e sob demanda.