Serve para o controle das transações no [[Sistema Gerenciador de Banco de Dados]]

Se a [[DML]] lida com as operações de dados, e a [[DCL]] lida com as permissões, a **TCL** lida com a **confirmação e o estado dessas operações**.

A **TCL (Transaction Control Language)**, que é o conjunto de comandos responsável por gerenciar e controlar as transações, garantindo a **Atomicidade** e a **Durabilidade** (as propriedades A e D do ACID).

---

# 🔁 TCL (Transaction Control Language)1

A **TCL (Linguagem de Controle de Transações)** é o subconjunto da linguagem [[SQL]] que gerencia o ciclo de vida das transações, permitindo que o DBA ou o desenvolvedor controle a execução dos comandos DML (`INSERT`, `UPDATE`, `DELETE`).

Uma **transação** é uma unidade de trabalho lógica. Ela consiste em um ou mais comandos DML que devem ser executados **como um todo** para garantir a consistência do banco de dados.

## I. Os Três Comandos Principais da TCL

|**Comando TCL**|**Propósito**|**Efeito no Banco de Dados**|
|---|---|---|
|**`COMMIT`**|**Finaliza a transação com sucesso.**|Torna as mudanças permanentes e visíveis a todos os outros usuários.|
|**`ROLLBACK`**|**Desfaz a transação.**|Desfaz todas as mudanças feitas desde o último `COMMIT` ou início da transação.|
|**`SAVEPOINT`**|**Cria um ponto de salvamento.**|Define um ponto dentro de uma transação ao qual o `ROLLBACK` pode retornar, sem desfazer toda a transação.|

### 1. `COMMIT` (Confirmação)

Quando você executa comandos DML (`INSERT`, `UPDATE`, `DELETE`), as alterações são inicialmente feitas em uma área de _staging_ temporária do SGBD (o _buffer_ de transações). Elas **não** estão gravadas permanentemente no disco e **não** são visíveis para outros usuários.

O `COMMIT` é o comando que finaliza a transação e:

1. **Torna as mudanças permanentes** no disco.
    
2. **Libera bloqueios** (_locks_) em linhas/tabelas para que outros usuários possam acessar os dados.
    
3. **Torna as mudanças visíveis** para todas as outras transações.
    

#### Exemplo Prático:

SQL

```
-- Início da Transação

UPDATE Contas SET Saldo = Saldo - 100 WHERE ID_Conta = 1; -- Transfere 100 da Conta 1
UPDATE Contas SET Saldo = Saldo + 100 WHERE ID_Conta = 2; -- Recebe 100 na Conta 2

-- Se o SGBD falhar após esta linha, mas antes do COMMIT, AMBAS as atualizações serão desfeitas.

COMMIT; -- Sucesso! Ambas as operações são confirmadas permanentemente.
```

### 2. `ROLLBACK` (Desfazer)

O `ROLLBACK` é usado quando ocorre um erro ou uma condição de negócio é violada durante a execução da transação.

Ele reverte o estado do banco de dados para o ponto do último `COMMIT` ou para o início da transação.

#### Exemplo Prático:

SQL

```
-- Início da Transação

UPDATE Produtos SET Estoque = Estoque - 1 WHERE ID_Produto = 50; -- Venda 1

-- Suponha que a próxima operação falhe devido à falta de fundos:
-- INSERT INTO Logs_Pagamento ... [Comando falha]

ROLLBACK; -- As mudanças do UPDATE (Venda 1) são desfeitas. O estoque volta ao normal.
```

_Isto garante a **Atomicidade**: ou a venda é concluída em todas as suas etapas (estoque, log, etc.), ou nenhuma etapa é confirmada._

### 3. `SAVEPOINT` (Ponto de Salvamento)

O `SAVEPOINT` permite que você crie marcadores dentro de uma transação longa. Você pode então reverter _parcialmente_ a transação para um desses marcadores, em vez de desfazer tudo.

#### Exemplo Prático:

SQL

```
-- Início da Transação

INSERT INTO Logs (id, acao) VALUES (1, 'Inicio processamento');

SAVEPOINT SP1; -- Marcador 1

-- Bloco de operações que pode falhar
UPDATE Clientes SET Status = 'Aprovado' WHERE ID = 10;
-- Se o UPDATE falhar, podemos reverter apenas para SP1.

ROLLBACK TO SAVEPOINT SP1; -- Apenas o UPDATE do Cliente 10 é desfeito. O Log (id=1) permanece na transação.

-- A transação continua a partir daqui, e a confirmação final ainda é necessária:
INSERT INTO Logs (id, acao) VALUES (2, 'Processamento corrigido');

COMMIT; -- Ambas as linhas de Log (1 e 2) são confirmadas.
```

## II. Gerenciamento de Transações (Modos)

Os SGBDs geralmente operam em dois modos de transação:

1. **AutoCommit (Padrão em muitos SGBDs como MySQL e PostgreSQL para clientes interativos):** Cada comando DML (`INSERT`, `UPDATE`, `DELETE`) é tratado como sua própria transação e é **automaticamente** seguido por um `COMMIT`.
    
    - _Risco:_ Não permite o uso de `ROLLBACK` para desfazer erros.
        
2. **Modo de Transação Explícita:** O usuário (ou a aplicação) deve iniciar explicitamente a transação (usando `BEGIN TRANSACTION` ou similar) e, em seguida, deve usar `COMMIT` ou `ROLLBACK` para finalizar.
    
    - _Melhor Prática:_ Essencial para garantir a atomicidade de múltiplas operações interdependentes.
        

Para um Engenheiro ou Cientista de Dados, a TCL é a ferramenta que transforma uma sequência de manipulações de dados em uma **operação de negócio confiável e atômica**.