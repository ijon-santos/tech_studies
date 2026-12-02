# 🌐 O que é XML

**XML (eXtensible Markup Language)** é uma **linguagem de marcação baseada em texto** utilizada para **descrever, armazenar e transportar dados de forma estruturada e legível por humanos e máquinas**.

- <font color="#2DC26B">Diferente do HTML, que foca em apresentação</font>, <span style="background:#fff88f">o **XML foca na estrutura e semântica dos dados**.</span>
    
- É <span style="background:#fff88f">**extensível**,</span> ou seja, você <span style="background:#fff88f">pode definir suas próprias tags</span> de acordo com a necessidade da aplicação.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Desenvolvido pelo **[[W3C]] (World Wide Web Consortium)** em meados da **década de 1990**.
        
    - Baseado em [[SGML]] (Standard Generalized Markup Language), mas simplificado para ser mais leve e fácil de usar na Web.
        
2. **Objetivo**
    
    - Facilitar a **troca de dados entre sistemas heterogêneos** na Internet e em redes corporativas.
        
    - Servir como um **padrão universal de [[interoperabilidade]]**, permitindo que softwares diferentes compreendam os mesmos dados.
        
3. **Padronização**
    
    - Publicado como **recomendação do W3C em 1998**.
        
    - Evoluiu com **[[XSD]] (XML Schema), [[XPath]], [[XSLT]]** para validação, consulta e transformação de dados.
        

---

# ⚙️ Como o XML Funciona

- XML usa **pares de tags de abertura e fechamento** para estruturar dados.
    
- Exemplo de documento XML:
    
    `<pessoa>     <nome>Ijon Santos</nome>     <idade>42</idade>     <habilidades>         <habilidade>Python</habilidade>         <habilidade>Java</habilidade>     </habilidades> </pessoa>`
    
- **Estrutura hierárquica**: elementos podem conter outros elementos (aninhamento), atributos e valores.
    
- **Separação de conteúdo e apresentação**: dados XML não estão vinculados a como serão exibidos, permitindo reutilização e transformação.
    

---

# 🌍 Aplicações do XML

1. **Troca de dados entre sistemas**
    
    - [[SOAP]] Web Services e [[API]]s corporativas utilizam XML como formato padrão.
        
2. **Configurações de software**
    
    - Arquivos `.xml` são usados para configuração de aplicativos e frameworks, como **[[Spring]], [[Android]] e [[Maven]]**.
        
3. **Bancos de dados e documentos**
    
    - Bancos [[NoSQL]] e sistemas de armazenamento hierárquico suportam XML como formato de dados.
        
4. **Transformação e apresentação de dados**
    
    - Com **XSLT**, XML pode ser transformado em HTML, PDF ou outros formatos para exibição.
        
5. **Padronização em setores específicos**
    
    - Saúde ([[HL7]]), governo ([[NF-e]]), e-commerce (códigos de produtos) usam XML para [[interoperabilidade]].
        

---

# 🏆 Vantagens do XML

- **Legível por humanos e máquinas** → fácil de depurar e processar.
    
- **Flexível e extensível** → define suas próprias tags.
    
- **Padronizado e universal** → suporta interoperabilidade entre sistemas.
    
- **Separação de dados e apresentação** → facilita transformação e reutilização.
    
- **Suporte amplo** → muitas linguagens de programação possuem bibliotecas nativas para XML.
    

---

# ⚠️ Limitações do XML

- <span style="background:rgba(163, 67, 31, 0.2)">**Verbosidade** </span>→ arquivos podem ser grandes, aumentando consumo de banda.
    
- **P<span style="background:rgba(163, 67, 31, 0.2)">rocessamento mais lento**</span> → parsing de XML é mais custoso que [[JSON]] ou [[CSV]].
    
<span style="background:rgba(163, 67, 31, 0.2)">- **Complexidade** </span>→ schemas e validação podem ser complexos em grandes sistemas.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|XML (eXtensible Markup Language)|
|Origem|Criado pelo W3C na década de 1990, baseado em SGML|
|Função|Estruturar, armazenar e transportar dados de forma legível e padronizada|
|Estrutura|Elementos, atributos, aninhamento hierárquico, tags de abertura e fechamento|
|Aplicações|Web Services SOAP, configuração de software, bancos de dados, transformação de dados, interoperabilidade em setores específicos|
|Vantagens|Legível, extensível, padronizado, separado da apresentação, suporte amplo|
|Limitações|Verbosidade, parsing mais lento, complexidade em grandes sistemas|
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
