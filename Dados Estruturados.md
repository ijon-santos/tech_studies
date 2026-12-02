# 🧠 1) Definição formal

> Dados estruturados são dados organizados segundo um **esquema explícito, rígido e previamente definido**, geralmente representados em <span style="background:#fff88f">formato tabular</span> com <span style="background:#fff88f">tipagem consistente</span>.

"Dados estruturados são dados que<span style="background:#fff88f"> aderem a um modelo de dados predefinido e, portanto, são diretos para analisar</span>." [[IBM]]  [[Amazon]]

✔ Organização previsível  
✔ Schema definido  
✔ Alta eficiência de consulta

[[Edgar F. Codd]] também conceituou

---

# 🧩 2) Características essenciais

## 2.1 Esquema (Schema)

**esqueleto** ou a **planta baixa** de como os dados são organizados.

- Estrutura fixa (colunas, tipos, constraints)
- Exemplo: tabela SQL
#### 2.1.1 Schema-on-Write vs. Schema-on-Read

Esse é um conceito crucial na transição para Engenharia de Dados:

- **Schema-on-Write (Bancos Relacionais):** Você precisa definir a estrutura _antes_ de inserir qualquer dado. Se o dado não se encaixar no molde, ele é rejeitado.
    
- **Schema-on-Read (Data Lakes/NoSQL):** Você salva os dados "crus" (como JSON ou arquivos de texto) e só aplica uma estrutura (schema) no momento em que vai ler ou analisar esses dados.

## 2.2 Tipagem forte

- int, float, date, varchar, boolean

## 2.3 Atomicidade

- Cada campo contém um valor indivisível

## 2.4 Integridade

- Regras (chaves primárias, estrangeiras, constraints)

## 2.5 Consultabilidade

- Alta performance com SQL

---

# 🧮 3) Modelo clássico

Formato predominante:

**Tabela (linhas × colunas)**

|id|nome|idade|
|---|---|---|
|1|João|30|

---

# 🏗️ 4) Modelos de dados estruturados

## 4.1 Modelo relacional (principal)

Baseado em:

- Edgar F. Codd

Características:

- Tabelas
- Chaves
- Normalização

Exemplo:

- PostgreSQL
- MySQL

---

## 4.2 Modelo hierárquico

- Estrutura em árvore rígida
- Pai → filho

---

## 4.3 Modelo em rede

- Relações múltiplas entre registros

---

## 4.4 Modelo multidimensional (OLAP)

- Cubos de dados
- Dimensões + métricas

---

# 📊 5) Classificação dos dados estruturados

## 5.1 Quanto ao domínio

### Financeiros

- Transações bancárias

### Operacionais

- ERP, CRM

### Científicos

- Experimentos, medições

---

## 5.2 Quanto à temporalidade

### Estáticos

- Cadastro

### Temporais (Time Series)

- Dados com timestamp

---

## 5.3 Quanto à granularidade

### Detalhados (raw)

- Linha a linha

### Agregados

- SUM, AVG, KPIs

---

## 5.4 Quanto à normalização

### Normalizados

- Sem redundância

### Desnormalizados

- Otimizados para leitura

---

# 📁 6) Formatos de dados estruturados

## 6.1 Arquivos

- CSV (.csv)
- TSV (.tsv)
- Excel (.xlsx)

---

## 6.2 Bancos de dados

- Relacionais (SQL)
- Data Warehouse

---

## 6.3 Formatos colunares (Big Data)

- Parquet (.parquet)
- ORC (.orc)

---

# 🧱 7) Arquiteturas de dados estruturados

## 7.1 OLTP (transacional)

- Operações do dia a dia
- Alta consistência

---

## 7.2 OLAP (analítico)

- Consultas complexas
- BI

Ferramentas:

- Power BI
- Tableau

---

## 7.3 Data Warehouse

- Armazém centralizado
- Dados limpos e organizados

Exemplo:

- Snowflake

---

# 🔍 8) Operações típicas

- SELECT
- JOIN
- GROUP BY
- ORDER BY

👉 Baseadas em álgebra relacional

---

# ⚖️ 9) Comparação com outros tipos

|Tipo|Estrutura|Schema|
|---|---|---|
|Estruturado|Rígido|Pré-definido|
|Semi-estruturado|Flexível|Parcial|
|Não estruturado|Livre|Nenhum|

---

# ⚠️ 10) Limitações

## 10.1 Rigidez

- Difícil adaptação a mudanças

## 10.2 Escalabilidade

- Escalar horizontalmente é mais complexo

## 10.3 Dados complexos

- Imagens, texto → não se encaixam bem

---

# 🚀 11) Evolução moderna

## 11.1 Big Data

Integração com:

- Apache Spark

---

## 11.2 Data Lakehouse

Combina:

- Estruturado + semi + não estruturado

---

## 11.3 Streaming estruturado

- Dados em tempo real com schema

---

# 🧠 12) Exemplos concretos

- Sistema bancário
- ERP empresarial
- Cadastro de clientes
- Logs estruturados
- Sensores IoT com schema fixo

---

# 🎯 13) Síntese técnica

Dados estruturados são:

✔ Organizados  
✔ Tipados  
✔ Consultáveis com alta eficiência  
✔ Base de sistemas críticos

---

# 💡 Insight avançado (nível profissional)

> Dados estruturados são onde a **consistência e confiabilidade** são prioridade — enquanto outros tipos priorizam flexibilidade.

---

# 🧩 14) Classificação completa (visão consolidada)

Podemos listar os principais “tipos possíveis” dentro do universo estruturado:

### Por modelo

- Relacional
- Hierárquico
- Em rede
- Multidimensional

### Por uso

- Transacional (OLTP)
- Analítico (OLAP)

### Por formato

- Tabular (CSV, SQL)
- Colunar (Parquet, ORC)

### Por tempo

- Batch
- Streaming

### Por organização

- Normalizado
- Desnormalizado