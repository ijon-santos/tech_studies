O Isolamento é a garantia de que, quando múltiplas transações (`T1`, `T2`, `T3`, etc.) são executadas ao mesmo tempo, o resultado final do sistema é o mesmo que se elas tivessem sido executadas sequencialmente, sem superposição.

## I. Concorrência e Anomalias

Quando o Isolamento não é perfeito, as transações concorrentes podem interferir umas nas outras, levando a resultados inesperados e inconsistentes. Essas interferências são chamadas de **anomalias de concorrência**.

Existem três anomalias clássicas que o Isolamento tenta prevenir:

### 1. Leitura Suja (Dirty Read)

Acontece quando uma transação (`T2`) lê dados que foram modificados por outra transação (`T1`) que **ainda não fez `COMMIT`**.

|**Tempo**|**Transação 1 (T1)**|**Transação 2 (T2)**|**Problema**|
|---|---|---|---|
|**t1**|`UPDATE Saldo SET Valor = 500 WHERE ID = 1`||T1 muda o saldo de 1000 para 500.|
|**t2**||`SELECT Valor FROM Saldo WHERE ID = 1` (Resultado: 500)|T2 lê o saldo não confirmado (500).|
|**t3**|`ROLLBACK`||T1 falha e desfaz a alteração. O saldo volta para 1000.|
|**Resultado**|T2 agiu com base em um saldo (500) que **nunca existiu** no estado final do banco de dados.|||

### 2. Leitura Não Repetível (Non-Repeatable Read)

Acontece quando uma transação (`T1`) lê o mesmo dado duas vezes e obtém resultados diferentes, porque uma segunda transação (`T2`) fez `COMMIT` entre as duas leituras de `T1`.

|**Tempo**|**Transação 1 (T1)**|**Transação 2 (T2)**|**Problema**|
|---|---|---|---|
|**t1**|`SELECT Valor FROM Saldo WHERE ID = 1` (Resultado: 1000)||T1 faz a primeira leitura.|
|**t2**||`UPDATE Saldo SET Valor = 500 WHERE ID = 1`|T2 faz COMMIT e torna a mudança permanente.|
|**t3**|`SELECT Valor FROM Saldo WHERE ID = 1` (Resultado: 500)||T1 faz a segunda leitura e obtém um valor diferente.|
|**Resultado**|Dentro da mesma transação, T1 obteve dois resultados diferentes para a mesma consulta, quebrando a consistência lógica.|||

### 3. Leitura Fantasma (Phantom Read)

Similar à Leitura Não Repetível, mas afeta um conjunto de linhas, não apenas uma única linha.

Acontece quando uma transação (`T1`) executa uma consulta que retorna um conjunto de linhas, e depois, uma transação concorrente (`T2`) **insere ou deleta** linhas que se enquadram no critério da consulta de `T1`. Se `T1` refizer a consulta, verá um conjunto diferente ("fantasmas").

|**Tempo**|**Transação 1 (T1)**|**Transação 2 (T2)**|**Problema**|
|---|---|---|---|
|**t1**|`SELECT COUNT(*) FROM Pedidos WHERE Status = 'NOVO'` (Resultado: 10)||T1 conta 10 pedidos novos.|
|**t2**||`INSERT INTO Pedidos (Status) VALUES ('NOVO')`|T2 insere um novo pedido e faz COMMIT.|
|**t3**|`SELECT COUNT(*) FROM Pedidos WHERE Status = 'NOVO'` (Resultado: 11)||T1 refaz a contagem e obtém 11.|
|**Resultado**|A transação T1 "vê" um novo pedido (um fantasma) que não existia na primeira leitura, afetando o cálculo.|||

## II. Níveis de Isolamento (ANSI SQL)

Para permitir que os administradores de banco de dados equilibrem desempenho e integridade, o padrão SQL define quatro Níveis de Isolamento. Quanto maior o nível, maior a integridade (menos anomalias), mas menor a concorrência (mais lento).

|**Nível de Isolamento**|**Leitura Suja**|**Leitura Não Repetível**|**Leitura Fantasma**|**Melhoria no Desempenho**|
|---|---|---|---|---|
|**1. `READ UNCOMMITTED`**|**Permitida**|Permitida|Permitida|Máximo (Pior Integridade)|
|**2. `READ COMMITTED`**|**Impedida**|Permitida|Permitida|Alto|
|**3. `REPEATABLE READ`**|Impedida|**Impedida**|Permitida|Moderado|
|**4. `SERIALIZABLE`**|Impedida|Impedida|**Impedida**|Baixo (Melhor Integridade)|

### Análise dos Níveis (Engenharia de Dados)

- **`READ COMMITTED` (Padrão em PostgreSQL, Oracle):** É o nível mais comum. Evita o pior problema (Leitura Suja). As transações só leem dados confirmados, mas permitem que dados sejam alterados entre leituras.
    
- **`REPEATABLE READ` (Padrão em MySQL/InnoDB):** Bloqueia a leitura e a escrita das linhas _lidas_. Evita as duas primeiras anomalias, garantindo que consultas repetidas dentro da transação retornem o mesmo valor. No entanto, ainda permite a Leitura Fantasma.
    
- **`SERIALIZABLE`:** É o nível de isolamento total. É a garantia de que as transações são executadas como se fossem em série. **Bloqueia tudo** – leituras e escritas – que possam afetar a transação. É o mais seguro, mas também o mais lento e o que mais prejudica a concorrência.
    

## III. Dicas para o Profissional de Dados

1. **Conheça o Padrão do Seu [[Sistema Gerenciador de Banco de Dados]]SGBD:** Saiba qual é o nível de isolamento padrão do sistema que você está usando (PostgreSQL, SQL Server, etc.).
    
2. **Otimize com Cuidado:** Se você estiver fazendo uma carga de dados massiva (ETL) e não houver chance de concorrência que possa corromper o resultado, você pode usar um nível mais baixo temporariamente para acelerar o processo.
    
3. **Use o nível Adequado:** Transações de auditoria ou relatórios críticos que não podem perder um registro devem usar `REPEATABLE READ` ou `SERIALIZABLE`. Transações simples de leitura (que aceitam um dado ligeiramente defasado) podem usar `READ COMMITTED`.
    

O Isolamento é um _trade-off_ constante entre **velocidade** e **precisão**. Cabe ao Engenheiro de Dados escolher o equilíbrio ideal para cada processo.