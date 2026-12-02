# 🌐 O que é CSV

**CSV (Comma-Separated Values)** é um **formato de arquivo de texto simples** utilizado para **armazenar dados tabulares**, onde cada linha representa um registro e cada coluna é separada por um **caractere delimitador**, geralmente vírgula.

- É amplamente usado para **importação, exportação e intercâmbio de dados** entre sistemas heterogêneos.
    
- Pode ser aberto e editado por **planilhas (Excel, Google Sheets)** e por qualquer editor de texto.
    

---

# 🏛️ Origem e Contexto Histórico

1. **Criação**
    
    - Surgiu nos anos **1970–1980**, quando sistemas de banco de dados e planilhas precisavam **trocar dados de forma simples e legível**.
        
    - Inicialmente utilizado em mainframes e sistemas de processamento de dados.
        
2. **Objetivo**
    
    - Criar um **formato leve e universal** para compartilhar tabelas de dados, sem a complexidade de formatos como [[XML]] ou [[JSON]].
        
3. **Padronização**
    
    - Não possui um padrão oficial rígido, mas **[[RFC]] 4180 (2005)** definiu diretrizes de uso, delimitadores, aspas e quebras de linha.
        

---

# ⚙️ Como CSV Funciona

- Cada **linha do arquivo** representa um registro ou [[tupla]].
    
- Cada **campo/coluna** é separado por vírgula, ponto e vírgula, tabulação ou outro delimitador.
    
- Se o campo contém vírgula, quebra de linha ou aspas, ele deve ser **colocado entre aspas**.
    

Exemplo de arquivo CSV:

`nome,idade,cidade Ijon Santos,42,Recife Maria Silva,35,São Paulo`

- Estrutura simples: **sem hierarquia**, apenas dados tabulares.
    
- Fácil de **ler, escrever e manipular** em praticamente qualquer linguagem de programação.
    

---

# 🌍 Aplicações do CSV

1. **Importação/exportação de dados**
    
    - Entre planilhas, bancos de dados e sistemas corporativos.
        
2. **Análise de dados**
    
    - Ferramentas como **[[Excel]], [[Pandas]] ([[Python]]) e [[R]]** usam CSV para processar [[dataset]]s.
        
3. **Integração entre sistemas**
    
    - [[API]]s ou scripts automatizados usam CSV para transferência rápida de dados tabulares.
        
4. **Armazenamento leve**
    
    - Adequado para datasets pequenos e médios onde **legibilidade e simplicidade** são prioritárias.
        

---

# 🏆 Vantagens do CSV

- **Simplicidade e legibilidade** → fácil de criar e entender.
    
- **Compatibilidade ampla** → suportado por praticamente todos os sistemas e linguagens.
    
- **Leveza** → tamanho de arquivo menor que XML ou JSON para dados tabulares.
    
- **Portabilidade** → pode ser aberto em planilhas, bancos de dados ou scripts de programação.
    

---

# ⚠️ Limitações do CSV

-<span style="background:rgba(163, 67, 31, 0.2)"> **Sem hierarquia** → </span>não é adequado para dados complexos ou aninhados.
    
- <span style="background:rgba(163, 67, 31, 0.2)">**Sem tipagem de dados**</span> → tudo é texto; números ou datas precisam ser interpretados.
    
<span style="background:rgba(163, 67, 31, 0.2)">- **Sem validação nativa** </span>→ erros de formatação podem quebrar leitura.
    
<span style="background:rgba(163, 67, 31, 0.2)">- **Sensível a delimitadores**</span> → vírgulas internas em campos exigem cuidado com aspas.
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|CSV (Comma-Separated Values)|
|Origem|Décadas de 1970–1980; padronizado parcialmente pela RFC 4180|
|Função|Armazenar e trocar dados tabulares de forma simples e legível|
|Estrutura|Linhas = registros; colunas = campos; delimitadores como vírgula|
|Aplicações|Planilhas, análise de dados, integração de sistemas, armazenamento leve|
|Vantagens|Simples, legível, compatível, leve, portátil|
|Limitações|Sem hierarquia, sem tipagem, sem validação, sensível a delimitadores|
---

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

---

# 🔑 Observações

1. **CSV**
    
    - Melhor para **datasets tabulares simples**.
        
    - Extremamente rápido e portátil, mas limitado em complexidade.
        
2. **JSON**
    
    - Ideal para **APIs REST, aplicações web modernas, bancos NoSQL e troca de dados estruturados**.
        
    - Equilíbrio entre **legibilidade, leveza e suporte a dados aninhados**.
        
3. **XML**
    
    - Melhor quando **padronização, validação e hierarquia complexa** são necessários.
        
    - Amplamente usado em **web services SOAP, setores regulados e integração corporativa**.