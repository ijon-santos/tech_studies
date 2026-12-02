# 🌐 O que é JSON

**JSON (JavaScript Object Notation)** é um **formato leve de troca de dados** baseado em texto, que permite **representar estruturas de dados de forma legível tanto por humanos quanto por máquinas**.

- <span style="background:#fff88f">É independente de linguagem</span>, embora tenha origem no **[[JavaScript]]**.
    
- Serve para **troca de informações entre sistemas e aplicações**, especialmente em APIs web.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Criado por **[[Douglas Crockford]]** no início dos anos 2000.
        
    - Inicialmente usado para simplificar o **intercâmbio de dados entre servidores e navegadores** via JavaScript.
        
2. **Objetivo**
    
    - Substituir formatos mais complexos como **[[XML]]**, oferecendo <span style="background:#fff88f">**menor sobrecarga, mais simplicidade e legibilidade**.</span>
        
3. **Padronização**
    
    - Em **2013**, o JSON foi padronizado pela **[[ECMA]] (ECMA-404)** e também pela **[[IETF]] (RFC 7159 e RFC 8259)**.
        

---

# ⚙️ Como JSON Funciona

- JSON representa dados usando **pares chave-valor**, listas e objetos aninhados.
    
- Estrutura básica:
    
    `{   "nome": "Ijon Santos",   "idade": 42,   "habilidades": ["Python", "Java", "SQL"],   "endereco": {     "cidade": "Recife",     "pais": "Brasil"   } }`
    
- Tipos de dados suportados:
    
    - **Strings:** `"texto"`
        
    - **Números:** `42`, `3.14`
        
    - **Booleanos:** `true`, `false`
        
    - **Null:** `null`
        
    - **Objetos:** `{ "chave": "valor" }`
        
    - **Arrays:** `[1, 2, 3]`
        
- **Leitura e escrita simples**: a maioria das linguagens de programação modernas possui bibliotecas nativas para manipular JSON.
    

---

# 🌍 Aplicações do JSON

1. **[[API]]s Web**
    
    - Formato padrão para comunicação entre front-end e back-end, especialmente em **[[REST]]ful APIs**.
        
2. **Configurações de software**
    
    - Arquivos `.json` usados para armazenar configurações de aplicações, como `package.json` no [[Node.js]].
        
3. **Banco de dados [[NoSQL]]**
    
    - [[MongoDB]], [[CouchDB]] e [[Firebase]] usam JSON para armazenar dados de forma estruturada.
        
4. **Troca de dados em [[IoT]] e serviços web**
    
    - Sensores, dispositivos conectados e serviços em nuvem trocam informações usando JSON.
        

---

# 🏆 Vantagens do JSON

- **Leve e eficiente** → menor tamanho de dados transmitidos que XML.
    
- **Legível por humanos** → fácil de escrever e depurar.
    
- **Independente de linguagem** → suportado por praticamente todas as linguagens de programação.
    
- **Facilita integração** → padrão universal para APIs, web services e sistemas distribuídos.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|JSON (JavaScript Object Notation)|
|Origem|Criado por Douglas Crockford, padronizado pela ECMA e IETF|
|Função|Formato leve de troca de dados entre sistemas|
|Estrutura|Pares chave-valor, arrays e objetos aninhados|
|Tipos de dados|Strings, números, booleanos, null, objetos, arrays|
|Aplicações|APIs REST, arquivos de configuração, bancos NoSQL, IoT|
|Vantagens|Leve, legível, independente de linguagem, integração fácil|
# 📊 Comparativo: [[CSV]] vs [[JSON]] vs [[XML]]

| Aspecto                      | CSV                                                          | JSON                                                            | XML                                                                               |
| ---------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| **Estrutura**                | Tabela simples: linhas = registros, colunas = campos         | Estrutura de **objetos e arrays** (chave-valor)                 | Estrutura **hierárquica** de elementos e atributos                                |
| **Hierarquia / Aninhamento** | ❌ Não suporta                                                | ✅ Suporta objetos e arrays aninhados                            | ✅ Suporta elementos aninhados e atributos                                         |
| **Legibilidade por humanos** | ✅ Muito legível para tabelas simples                         | ✅ Legível, formato claro e conciso                              | ⚠️ Menos legível, mais verboso                                                    |
| **Facilidade de parsing**    | ✅ Muito simples, qualquer linguagem                          | ✅ Simples, muitas bibliotecas disponíveis                       | ⚠️ Mais complexo, parsing exige bibliotecas específicas                           |
| **Tamanho / Leveza**         | ✅ Muito leve                                                 | ✅ Leve, menos verboso que XML                                   | ⚠️ Verboso, arquivos grandes para dados complexos                                 |
| **Validação**                | ❌ Não possui padrão forte                                    | ✅ Pode ser validado via JSON Schema                             | ✅ Pode ser validado via XSD (XML Schema)                                          |
| **Aplicações ideais**        | Planilhas, exportação/importação simples, análises tabulares | APIs Web, sistemas distribuídos, armazenamento flexível (NoSQL) | Web Services SOAP, interoperabilidade corporativa, dados complexos e padronizados |
| **Suporte a tipos de dados** | ❌ Tudo como texto; interpretação externa necessária          | ✅ Suporta strings, números, booleanos, nulos, arrays, objetos   | ⚠️ Tudo como texto; atributos ou schemas definem tipos                            |
