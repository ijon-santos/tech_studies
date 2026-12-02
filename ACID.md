Com certeza! As propriedades **ACID** são o cerne da confiabilidade e integridade de qualquer SGBD transacional. É um conceito fundamental para qualquer profissional de dados.

Abaixo, segue uma aula detalhada sobre o **ACID** e como cada propriedade garante que o banco de dados seja um sistema robusto e confiável.

---

# 💎 Propriedades ACID

**ACID** é um acrônimo que representa as quatro propriedades obrigatórias que uma **Transação** deve possuir para ser considerada confiável, garantindo que o banco de dados se mantenha em um estado consistente e preciso, mesmo em caso de falhas de hardware, software ou acesso concorrente.

O acrônimo significa:

- **A**tomicity (Atomicidade)
    
- **C**onsistency (Consistência)
    
- **I**solation (Isolamento)
    
- **D**urability (Durabilidade)
    

## 1. ⚛️ Atomicidade (Atomicity)

A Atomicidade garante que uma transação seja tratada como uma única e indivisível unidade de trabalho.

- **Definição:** Uma transação deve ser executada **inteiramente** (todas as operações com sucesso) ou **não ser executada** (todas as alterações desfeitas, ou _rollback_).
    
- **Analogia:** Uma transferência bancária de uma conta para outra. A transação envolve duas operações: 1) Débito na Conta A, e 2) Crédito na Conta B. Se o débito ocorrer, mas o crédito falhar, a atomicidade garante que o débito também seja desfeito.
    
- **Mecanismo [[TCL]]:** Gerenciada pelo SGBD principalmente através do comando **`ROLLBACK`**.
    

|**Cenário**|**Ação do SGBD**|
|---|---|
|Transação completa e bem-sucedida.|`COMMIT`|
|Transação falha a meio (erro, falta de espaço, energia).|`ROLLBACK` (Automático)|

## 2. ✅ Consistência (Consistency)

A Consistência garante que apenas transações que levam o banco de dados de um estado **válido** para outro estado **válido** sejam permitidas.

- **Definição:** Toda transação, ao ser concluída, deve satisfazer e manter todas as regras e restrições de integridade definidas pelo esquema do banco de dados ([[DDL]]).
    
- **Exemplos de Regras:**
    
    - **Integridade da Entidade:** Chaves Primárias (PK) devem ser únicas e não nulas.
        
    - **Integridade Referencial:** Chaves Estrangeiras (FK) devem sempre referenciar valores existentes ou serem nulas.
        
    - **Regras de Negócio:** Se o saldo de uma conta não pode ser negativo, a transação deve ser abortada se violar essa regra.
        
- **Importância:** É a Consistência que garante que a **integridade lógica** do seu modelo de dados (o MER) seja respeitada na prática.
    

## 3. 🔒 [[Isolamento]] (Isolation)

O Isolamento garante que as transações concorrentes não interfiram umas nas outras.

- **Definição:** O resultado final de várias transações sendo executadas simultaneamente deve ser o mesmo de se elas tivessem sido executadas **em série** (uma após a outra).
    
- **Problema que Resolve:** Previne anomalias de concorrência, como "leituras sujas" (ler dados que ainda não foram confirmados) ou "atualizações perdidas" (uma transação sobrescreve a atualização de outra).
    
- **Mecanismo:** O SGBD usa técnicas de controle de concorrência (como **Bloqueios/Locks**) e **Níveis de Isolamento** para gerenciar o acesso aos dados durante uma transação.
    
- **Para Engenheiros de Dados:** Entender os Níveis de Isolamento (`READ COMMITTED`, `SERIALIZABLE`, etc.) é crucial para otimizar o desempenho sem comprometer a integridade.
    

## 4. ⚡ Durabilidade (Durability)

A Durabilidade garante que as alterações feitas por uma transação confirmada (`COMMIT`) sejam permanentes, mesmo em caso de falhas subsequentes do sistema.

- **Definição:** Uma vez que o SGBD informa que a transação foi confirmada, ela não pode ser perdida.
    
- **Mecanismo:** O SGBD escreve a confirmação no **Log de Transações** (armazenado em disco, que é uma memória não volátil) antes de retornar o sucesso ao usuário.
    
- **Recuperação:** Em caso de falha de energia, o SGBD utiliza o Log de Transações durante a reinicialização para refazer (`redo`) todas as transações que foram confirmadas (duráveis) e desfazer (`undo`) as que estavam em andamento no momento da falha (garantindo a Atomicidade).
    

---

### Tabela de Resumo

|**Propriedade**|**Foco**|**O que Garante**|**Comando Chave**|
|---|---|---|---|
|**Atomicidade**|Execução|Tudo ou Nada da Transação.|`COMMIT` e `ROLLBACK`|
|**Consistência**|Regras|Manutenção das regras de integridade (PK, FK, etc.).|DDL (Regras)|
|**Isolamento**|Concorrência|Transações não se interferem mutuamente.|Bloqueios e Níveis de Isolamento|
|**Durabilidade**|Persistência|Alterações confirmadas são permanentes após falhas.|Log de Transações|

O **ACID** é a principal distinção entre um [[Sistema Gerenciador de Banco de Dados]]SGBD relacional e um sistema de arquivos simples. É o motivo pelo qual você confia em um banco de dados para gerenciar transações financeiras ou logs críticos.