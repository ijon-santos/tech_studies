é uma das  [[Formas de Modelagem de Dados]]

O **Modelo Relacional Físico** é o estágio final do design de banco de dados e está focado em como os dados serão **armazenados e otimizados** no SGBD específico.

Embora o modelo físico seja essencialmente uma extensão do **Modelo Lógico (Relacional)**, a notação gráfica ganha detalhes técnicos cruciais.

Aqui está a notação gráfica e os elementos que se tornam visíveis no Diagrama do Modelo Físico:

# ⚙️ Notação Gráfica do Modelo Relacional Físico

O diagrama do Modelo Físico utiliza a mesma estrutura de tabelas, colunas e relacionamentos do Modelo Lógico (o **Pé-de-Galinha - Crow's Foot** é o padrão visual dominante), mas adiciona o detalhe da implementação.

## I. Estrutura da Tabela (O que Muda)

A Entidade (do MER) e a Relação (do Lógico) se tornam a **Tabela** no Físico, e sua notação se torna um mapa detalhado.

|**Elemento**|**Modelo Lógico**|**Modelo Físico (Notação Gráfica)**|**Descrição e Foco**|
|---|---|---|---|
|**Nome**|Nome da Relação|Nome da **Tabela** (e potencialmente o **Esquema** no qual reside: `SCHEMA.TABELA`).||
|**Atributo**|Nome da Coluna|Nome da **Coluna** (e, crucialmente, o **Tipo de Dado Físico**).||
|**Tipo de Dado**|Tipo Lógico (`INTEGER`)|**Tipo de Dado Físico Específico do SGBD** (Ex: `INT`, `VARCHAR(255)`, `DATETIME`, `NUMERIC(10,2)`).||
|**Tamanho**|Não detalhado|**Comprimento Máximo** (Ex: `VARCHAR(100)`).||

**Exemplo Visual da Tabela:**

|**Tabela: CLIENTE**|
|---|
|**PK** ID_Cliente $\quad \text{INT (10) } \underline{\text{NOT NULL}}$|
|Nome $\quad \text{VARCHAR(100)}$|
|**FK** ID_Status $\quad \text{TINYINT (3)}$|

## II. Elementos de Otimização e Implementação

Estes elementos **não aparecem** no Modelo Lógico, mas são vitais no Físico e devem ser documentados (muitas vezes em notas anexas ao diagrama).

### A. Chaves e Restrições

|**Elemento**|**Grafia no Diagrama Físico (ou Notas)**|**Foco**|
|---|---|---|
|**Chave Primária (PK)**|Marcada com o **tipo de dado** e a **restrição `NOT NULL`**.|Garante a unicidade e integridade da entidade.|
|**Chave Estrangeira (FK)**|Marcada com o **tipo de dado** e a **Regra de Ação Referencial** (Ex: `ON DELETE CASCADE`).|Implementa o relacionamento com regras de integridade física.|
|**Restrições Únicas (AK)**|Marcada como **UK** (Unique Key) ou **AK** (Alternate Key).|Identifica colunas que devem ser únicas, como `CPF` ou `Email`.|
**Unique Key (UK)** e **Alternate Key (AK)** são conceitos intimamente relacionados e pertencem ao grupo das **Chaves Candidatas ([[CKs]])**. Eles são cruciais para a integridade de dados no nível lógico.

### B. Otimização (O Componente Físico)

Estes são os detalhes que afetam a performance do SGBD:

|**Elemento**|**Grafia no Diagrama Físico (ou Notas)**|**Função**|
|---|---|---|
|**Índices**|Listados em uma seção separada da tabela.|Estruturas adicionais (B-Tree, Hash, Bitmap) criadas em colunas não-chave para acelerar consultas.|
|**Particionamento**|Nota na tabela (Ex: "Particionada por `Data_Venda`").|Estratégia de divisão física da tabela em unidades menores para melhorar performance e manutenção.|
|**Armazenamento**|Nota na tabela (Ex: "Tablespace OLAP" ou "Compressão ZLIB").|Especifica o local físico e as opções de armazenamento no disco.|

## III. Relacionamentos (Notação Crow's Foot)

Os relacionamentos mantêm a notação **Pé-de-Galinha** (mínimo/máximo), mas as linhas de conexão agora representam a **ligação física entre a FK e a PK**.

|**Notação**|**O que Representa a Linha no Físico**|
|---|---|
|**Linha de Relacionamento**|É o comando `FOREIGN KEY` explícito no script DDL.|
|**Regras (Ex: 1:N)**|A PK do lado **1** é usada para criar uma coluna **FK** no lado **N**.|
|**Linha de Dependência**|A linha pode incluir anotações sobre as regras `ON DELETE` e `ON UPDATE` especificadas.|

Em resumo, o diagrama do Modelo Físico é o **Modelo Lógico + Tipos de Dados Específicos do SGBD + Detalhes de Otimização (Índices e Armazenamento)**, servindo como o _blueprint_ final para a criação das tabelas via DDL.