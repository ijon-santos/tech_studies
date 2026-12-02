### 1️⃣ Definição

**Back-end** é a camada de um sistema responsável pelo **processamento interno da aplicação**, pela **lógica de negócio**, pelo **acesso a dados** e pela **comunicação com serviços externos**.

Ele normalmente executa **no servidor**, não sendo diretamente visível para o usuário.

Enquanto o **front-end** mostra a interface, o back-end **faz o sistema funcionar**.

---

# 2️⃣ Função do Back-end em um Sistema

O back-end é responsável por:

- processamento de requisições
    
- regras de negócio
    
- autenticação e autorização
    
- manipulação de dados
    
- comunicação com banco de dados
    
- comunicação com APIs externas
    
- controle de segurança
    
- geração de respostas para o front-end
    

---

# 3️⃣ Fluxo de Funcionamento

Fluxo simplificado de uma aplicação web:

Usuário  
   ↓  
Front-end (navegador)  
   ↓  
Requisição HTTP  
   ↓  
Back-end  
   ↓  
Banco de Dados  
   ↓  
Resposta  
   ↓  
Front-end

---

# 4️⃣ Exemplo Prático

Imagine um **site de e-commerce**.

### Front-end

Mostra:

- produtos
    
- botão comprar
    
- carrinho
    

---

### Back-end

Processa:

- login do usuário
    
- verificação de estoque
    
- cálculo do preço
    
- criação do pedido
    
- registro no banco de dados
    
- integração com pagamento
    

---

# 5️⃣ Principais Componentes do Back-end

## 1. Servidor

Software que recebe requisições.

Exemplos:

- **Apache HTTP Server**
    
- **Nginx**
    

---

## 2. Linguagem de Programação

Linguagem usada para implementar a lógica do sistema.

Exemplos:

- Java
    
- Python
    
- PHP
    
- C#
    
- Go
    
- Ruby
    
- JavaScript (com **Node.js**)
    

---

## 3. Banco de Dados

Armazena informações do sistema.

Exemplos:

- **PostgreSQL**
    
- **MySQL**
    
- **MongoDB**
    

---

## 4. APIs

Interfaces usadas para comunicação entre sistemas.

Exemplo comum:

**REST API**

---

# 6️⃣ Estrutura Arquitetural de Back-end

Arquitetura comum de um sistema:

Controller  
   ↓  
Service  
   ↓  
Repository  
   ↓  
Database

### Controller

Recebe requisições HTTP.

### Service

Implementa regras de negócio.

### Repository

Acessa banco de dados.

---

# 7️⃣ Exemplo Simplificado de Código

Exemplo em **JavaScript** usando **Node.js**:

app.get("/users", (req, res) => {  
    res.send(users);  
});

Esse código cria um endpoint que retorna usuários.

---

# 8️⃣ Responsabilidades do Back-end

### Segurança

- autenticação
    
- criptografia
    
- controle de acesso
    

---

### Persistência

Salvar dados em banco.

---

### Processamento

Executar cálculos e regras.

---

### Integração

Conectar com:

- sistemas de pagamento
    
- APIs externas
    
- serviços cloud
    

---

# 9️⃣ Tipos de Back-end

## Monolítico

Todo o sistema em um único serviço.

---

## Microservices

Sistema dividido em vários serviços independentes.

---

## Serverless

Executado sob demanda em nuvem.

---

# 🔟 Diferença entre Front-end e Back-end

|Característica|Front-end|Back-end|
|---|---|---|
|Execução|navegador|servidor|
|Função|interface|lógica|
|Usuário vê|sim|não|
|Tecnologias|HTML, CSS, JS|Java, Python, etc|

---

# 11️⃣ Papel no Desenvolvimento Moderno

O back-end é responsável por:

- escalar aplicações
    
- garantir segurança
    
- processar grandes volumes de dados
    
- integrar sistemas complexos
    

Ele é a **infraestrutura lógica do software**.

---

# 12️⃣ Resumo

**Back-end** é a camada que:

- executa a lógica do sistema
    
- processa dados
    
- acessa banco de dados
    
- fornece APIs
    
- roda no servidor
    

Ele trabalha em conjunto com o **front-end**, que é a interface visível ao usuário.

[[Lisp]]
[[COBOL]]
[[C]]
[[C++]]
[[Objective-C]]
[[C#]]
[[Java]]
[[Python]]
[[Ruby]]
[[PHP]]
[[Perl]]
[[Swift]]
[[Kotlin]]
[[JavaScript]]
[[TypeScript]]
[[Go]]
[[Rust]]
[[Scala]]
[[Groovy]]
[[Dart]]
[[Elixir]]
[[Erlang]]
[[Haskell]]
[[OCaml]]
[[F#]]
[[Clojure]]
[[Common Lisp]]
[[Scheme]]
[[Lua]]
[[Julia]]
[[Crystal]]
[[Nim]]
[[D]]
[[Zig]]
[[V]]
[[Pony]]
[[Chapel]]
[[Hack]]
[[ABAP]]
[[Ada]]
[[Fortran]]
[[RPG]]
[[RPGLE]]
[[PL/I]]
[[Smalltalk]]
[[Self]]
[[Delphi]]
[[Object Pascal]]
[[Modula-2]]
[[Modula-3]]
[[Oberon]]
[[Oberon-2]]
[[SML]]
[[Standard ML]]
[[ATS]]
[[Idris]]
[[Agda]]
[[PureScript]]
[[ReasonML]]
[[ReScript]]
[[Red]]
[[Red/System]]
[[Io]]
[[Factor]]
[[Pike]]
[[Genie]]
[[Seed7]]
[[Falcon]]
[[Sather]]
[[Icon]]
[[Unicon]]
[[Mercury]]
[[Prolog]]
[[Picat]]
[[Janus]]
[[KornShell]]
[[Bash]]
[[Zsh]]
[[PowerShell]]
[[Tcl]]
[[Awk]]
[[S-Lang]]
[[Wren]]
[[Ring]]
[[Harbour]]
[[xBase]]
[[Clipper]]
[[FoxPro]]
[[Visual FoxPro]]
[[ColdFusion]]
[[CFScript]]
[[Haxe]]
[[Ballerina]]
[[Move]]
[[Solidity]]
[[Vyper]]
[[Cadence]]
[[Assembly]]
[[WebAssembly]]
[[SQL]]
[[PL/SQL]]
[[T-SQL]]
[[PLpgSQL]]
[[GraphQL]]
[[Racket]]
[[Fish]]
[[Batchfile]]
[[NASM]]
[[MASM]]
[[Free Pascal]]
[[Rebol]]
[[COBOLScript]]
[[Hy]]
[[SETL]]
[[SNOBOL]]
[[CLIPS]]
[[OPS5]]
[[Eiffel]]
[[Golang Assembly]]
[[JanusGraph]]
[[NATURAL]]
[[Ur]]
[[Clean]]
[[Cyclone]]
[[Kit]]
[[NATURAL ADABAS]]
[[SPARK]]
[[X++]]
[[XQuery]]
[[Xtend]]
[[Zonnon]]
[[SQLite SQL]]
[[Cypher]]
[[Gremlin]]
[[MDX]]
[[DAX]]
[[R]]
[[K]]
[[Q]]