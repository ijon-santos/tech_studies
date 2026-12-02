# 1) Definição de Dados (visão acadêmica)

Em termos formais, **dados** são **representações simbólicas de fatos, eventos ou entidades**, passíveis de armazenamento, processamento e transmissão.

- Dados ≠ informação
- Informação = dados **processados, contextualizados e interpretados**
- Conhecimento = informação **internalizada e aplicada**

Esse encadeamento é clássico em áreas como Ciência da Informação.

Princiopais pensadores sobre essa definição: [[Russell Ackoff]] / [[Claude Shannon]] / [[Peter Drucker]]

### Definição técnica refinada

> Dados são unidades discretas codificadas que podem ser manipuladas computacionalmente segundo regras formais.

---

# 2) Classificações fundamentais de dados

## 2.1 Quanto à estrutura

### 1. [[Dados Estruturados]]

- Organização rígida (linhas/colunas)
- Ex: bancos [[SQL]]
- Ferramentas: MySQL, PostgreSQL

### 2. [[Dados Semi-estruturados]]

- Possuem marcação, mas não esquema rígido
- Ex: [[JSON]], [[XML]], [[HTML]]

### 3. [[Dados Não Estruturados]]

- Sem formato predefinido
- Ex: imagens, vídeos, textos livres

---

## 2.2 Quanto à natureza

### [[Dados Quantitativos]]

- Numéricos, mensuráveis
- Ex: temperatura, preço

### [[Dados Qualitativos]]

- Descritivos
- Ex: opinião, categoria

---

## 2.3 Quanto à origem

- **Primários**: coletados diretamente
- **Secundários**: derivados ou agregados

---

## 2.4 Quanto à temporalidade

- Dados estáticos
- Dados dinâmicos (streams)
    - Ex: sensores IoT, mercado financeiro

---

# 3) Tipos de dados em computação

## [[Dados Tipos Primitivos]]

- [[Integer (int)]]
- [[Float / Double]]
- [[Boolean]]
- [[Char]]

## [[Dados Tipos Compostos]]

- [[String]]
- [[Arrays]]
- [[Objetos]]

## [[Dados Tipos Avançados]] ([[Big Data]])

- [[Grafos]]
- [[Séries Temporais]]
- [[Dados Espaciais (GIS)]]

---

# 4) Formatos de dados

## 4.1 Formatos estruturados

- [[CSV]] (.csv)
- Excel(.xlsx)

## 4.2 Formatos semi-estruturados

- [[JSON]] (.json)
- [[XML]] (.xml)
- [[YAML]] (.yaml)

## 4.3 Formatos não estruturados

- Imagens (.[[jpg]], .[[png]])
- Vídeos (.[[mp4]])
- Áudio (.[[mp3]])
- Texto (.[[txt]], .[[pdf]])

---

# 5) Extensões de arquivos (exemplos)

|Tipo|Extensão|
|---|---|
|Tabela|.csv|
|Planilha|.xlsx|
|API/Data|.json|
|Documento|.pdf|
|Imagem|.png|
|Vídeo|.mp4|

---

# 6) Tamanho dos dados (escala)

Escalas clássicas:

- [[KB (Kilobyte)]]
- [[MB (Megabyte)]]
- [[GB (Gigabyte)]]
- [[TB (Terabyte)]]
- [[PB (Petabyte)]]
- [[EB (Exabyte)]]
- [[ZB (Zettabyte)]]

Hoje falamos em **Big Data**, caracterizado pelos “5 Vs”:

- Volume
- Velocidade
- Variedade
- Veracidade
- Valor

---

# 7) Ciclo de vida dos dados

1. Coleta
2. Armazenamento
3. Processamento
4. Análise
5. Visualização
6. Descarte ou arquivamento

Ferramentas comuns:

- [[Apache Hadoop]]
- [[Apache Spark]]

---

# 8) Empresas e ecossistema de dados

## Big Techs (infraestrutura e IA)

- [[IBM]] (pioneira em dados e IA)
- [[Google]] ([[BigQuery]], [[Inteligência Artificial]])
- [[Microsoft]] ([[Azure Data]])
- [[Amazon]] ([[AWS]], [[Data Lake]])

## Dados e Analytics

- [[Snowflake]]
- [[Databricks]]

## Visualização

- [[Tableau]]
- [[Power BI]]

---

# 9) Exemplos históricos, atuais e emergentes

## 9.1 Passado

- Censos populacionais
- Cartões perfurados ([[IBM]])
- Bancos relacionais (anos 70)

## 9.2 Presente

- Redes sociais (dados massivos)
- Streaming ([[Netflix]], [[Spotify]])
- [[IoT]] (sensores em tempo real)
- [[Machine Learning]]

Tecnologias-chave:

- [[Machine Learning]]
- [[Big Data]]

---

## 9.3 Emergente (fronteira atual)

### 1. Dados em tempo real

- [[Streaming Analytic]]

### 2. [[Dados Sintéticos]]

- Gerados por IA

### 3. [[Data Mesh]]

- Arquitetura descentralizada

### 4. [[Data Fabric]]

- Integração inteligente de dados

---

# 10) Futuro conceitual dos dados

## 10.1 Dados como ativo econômico

- “Novo petróleo” (embora analogia limitada)

## 10.2 [[Dados Autônomos]]

- Sistemas que gerenciam seus próprios dados via IA

## 10.3 Integração com IA avançada

- Modelos como [[Deep Learning]]
- Modelos generativos (ex: GPT)

## 10.4 [[Dados Quânticos]] (teórico/emergente)

- Relacionados à [[Computação Quântica]]

## 10.5 [[Digital Twins]]

- Representações digitais completas do mundo físico

---

# 11) Estrutura conceitual avançada

### Pirâmide [[DIKW]]

- Data → Information → Knowledge → Wisdom

### Camadas modernas de dados

1. [[Data Sources]]
2. [[Data Ingestion]]
3. [[Data Storage]] ([[Data Lake]] / [[Data Warehouse]])
4. [[Data Processing]]
5. [[Data Analytics]]
6. [[Data Applications]]

---

# 12) Conclusão técnica

Dados são o **substrato fundamental da computação moderna**. Sem dados:

- Não há IA
- Não há automação inteligente
- Não há tomada de decisão orientada

Eles evoluíram de registros estáticos para **fluxos dinâmicos, distribuídos e inteligentes**, tornando-se o principal ativo estratégico da economia digital.