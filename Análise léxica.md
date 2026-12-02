
## Análise Léxica (Lexical Analysis)

A **análise léxica** é a **primeira etapa do processo de compilação ou interpretação** de um programa em linguagens como Java, Python e C++.

Ela tem como objetivo **transformar o código-fonte bruto em uma sequência de tokens** que poderão ser analisados pelo parser.

---

# 1. Onde a análise léxica ocorre no compilador

O fluxo clássico de compilação é:

Código fonte  
     ↓  
Análise Léxica  
     ↓  
Tokens  
     ↓  
Análise Sintática (Parser)  
     ↓  
AST (Árvore Sintática)  
     ↓  
Análise Semântica  
     ↓  
Geração de código

O componente responsável por essa etapa chama-se:

**lexer** ou **scanner**.

---

# 2. O que a análise léxica faz

A análise léxica executa principalmente quatro tarefas:

### 1️⃣ Separar o código em unidades (tokens)

Exemplo:

int idade = 20;

Tokens:

KEYWORD(int)  
IDENTIFIER(idade)  
ASSIGN(=)  
INTEGER(20)  
SEMICOLON(;)

---

### 2️⃣ Ignorar elementos irrelevantes

A análise léxica remove:

- espaços
    
- quebras de linha
    
- comentários
    

Exemplo:

int idade = 20;   // idade do usuário

O comentário não chega ao parser.

---

### 3️⃣ Classificar lexemas

Cada lexema é classificado como:

- palavra-chave
    
- identificador
    
- operador
    
- literal
    
- delimitador
    

---

### 4️⃣ Detectar erros léxicos

Exemplo de erro:

int idade = 10@;

O símbolo `@` pode ser inválido dependendo da linguagem.

---

# 3. Como o lexer funciona internamente

O lexer percorre o código **caractere por caractere**.

Ele usa:

- **expressões regulares**
    
- **autômatos finitos**
    

Conceitos da teoria de linguagens formais.

---

# 4. Exemplo de funcionamento

Código:

x = 25 + y

Processo:

x   → IDENTIFIER  
=   → ASSIGN  
25  → INTEGER  
+   → OPERATOR  
y   → IDENTIFIER

Resultado:

IDENTIFIER(x)  
ASSIGN  
INTEGER(25)  
PLUS  
IDENTIFIER(y)

---

# 5. Tokens comuns em linguagens

|Tipo|Exemplo|
|---|---|
|palavra-chave|`if`, `class`, `while`|
|identificador|`soma`, `contador`|
|operador|`+`, `-`, `=`|
|literal|`10`, `"texto"`|
|delimitador|`;`, `{}`, `()`|

---

# 6. Exemplo completo em Java

Código:

if (idade >= 18) {  
    System.out.println("Adulto");  
}

Tokens gerados:

IF  
LPAREN  
IDENTIFIER(idade)  
GREATER_EQUAL  
INTEGER(18)  
RPAREN  
LBRACE  
IDENTIFIER(System)  
DOT  
IDENTIFIER(out)  
DOT  
IDENTIFIER(println)  
LPAREN  
STRING("Adulto")  
RPAREN  
SEMICOLON  
RBRACE

---

# 7. Expressões regulares usadas pelo lexer

Tokens são definidos por padrões.

### Identificador

[a-zA-Z_][a-zA-Z0-9_]*

### Número inteiro

[0-9]+

### Número decimal

[0-9]+\.[0-9]+

---

# 8. Estrutura interna de um lexer

Componentes principais:

Input Buffer  
Token Recognizer  
Lexeme Extractor  
Token Generator

Fluxo:

Código → buffer → reconhecimento → token

---

# 9. Ferramentas para gerar analisadores léxicos

Algumas ferramentas automatizam esse processo:

- Lex
    
- Flex
    
- ANTLR
    

Essas ferramentas geram código que executa a tokenização.

---

# 10. Relação com editores de código

Editores modernos fazem **análise léxica em tempo real** para:

- syntax highlighting
    
- autocompletar
    
- detecção de erros
    

Exemplo:

Visual Studio Code

---

# 11. Diferença entre análise léxica e sintática

|Análise|Função|
|---|---|
|Léxica|transforma caracteres em tokens|
|Sintática|verifica a estrutura gramatical|

---

# 12. Definição técnica

A **análise léxica é o processo de varredura do código-fonte para identificar lexemas e convertê-los em tokens conforme as regras da linguagem**.

---

💡 Um insight importante para quem estuda **ADS e compiladores**:

A análise léxica é baseada em **autômatos finitos**, enquanto a análise sintática usa **gramáticas livres de contexto**.

Essa divisão é um dos pilares da **teoria de compiladores**.

## 1. Diferença entre **token, lexema e símbolo**

Esses três conceitos pertencem à **análise léxica**, a primeira fase do compilador de linguagens como Java ou Python.

Eles estão relacionados, mas representam **níveis diferentes de abstração**.

---

# 1️⃣ Lexema

O **lexema** é a **sequência real de caracteres encontrada no código-fonte**.

É literalmente o **texto bruto**.

Exemplo de código:

int idade = 20;

Lexemas encontrados:

int  
idade  
=  
20  
;

Ou seja:

**lexema = texto exato no código**

---

# 2️⃣ Token

O **token** é a **categoria sintática do lexema**.

Ele classifica o lexema dentro da gramática da linguagem.

Tabela exemplo:

|Lexema|Token|
|---|---|
|int|KEYWORD|
|idade|IDENTIFIER|
|=|ASSIGN_OPERATOR|
|20|INTEGER_LITERAL|
|;|SEMICOLON|

Então:

**token = tipo do lexema**

---

# 3️⃣ Símbolo

O **símbolo** é a **entrada registrada na tabela de símbolos do compilador**.

Essa tabela armazena informações semânticas sobre identificadores.

Exemplo:

int idade = 20;

Entrada na tabela de símbolos:

|Nome|Tipo|Escopo|
|---|---|---|
|idade|int|local|

Ou seja:

**símbolo = entidade semântica armazenada pelo compilador**

---

# 📊 Diferença resumida

|Conceito|O que é|
|---|---|
|Lexema|texto literal no código|
|Token|classificação sintática|
|Símbolo|registro semântico no compilador|

---

# 2. Exemplo completo

Código:

double salario = 3500.50;

### Lexemas

double  
salario  
=  
3500.50  
;

### Tokens

KEYWORD  
IDENTIFIER  
ASSIGN  
FLOAT_LITERAL  
SEMICOLON

### Símbolo criado

|Nome|Tipo|
|---|---|
|salario|double|

---

# 3. Como um compilador realmente faz **tokenização**

A tokenização acontece na **análise léxica**.

Fluxo geral:

código fonte  
      ↓  
lexer (scanner)  
      ↓  
tokens  
      ↓  
parser  
      ↓  
AST

---

# 4. Funcionamento interno do lexer

O **lexer** percorre o código caractere por caractere.

Ele usa **autômatos finitos (Finite State Machines)**.

Conceito da teoria de linguagens formais.

---

## Exemplo simplificado

Código:

x = 25

Processo:

x → letra → IDENTIFIER  
= → operador → ASSIGN  
25 → número → INTEGER

---

# 5. Expressões regulares

Tokens geralmente são definidos por **regex**.

Exemplo:

### identificadores

[a-zA-Z_][a-zA-Z0-9_]*

### números inteiros

[0-9]+

### números decimais

[0-9]+\.[0-9]+

O lexer testa o texto contra essas regras.

---

# 6. Algoritmo simplificado de tokenização

Pseudo-algoritmo:

while não chegou ao fim do arquivo  
    ler caractere  
  
    se for espaço  
        ignorar  
  
    se começar identificador  
        ler até terminar  
        gerar token IDENTIFIER  
  
    se começar número  
        ler número completo  
        gerar token NUMBER  
  
    se operador  
        gerar token OPERATOR

---

# 7. Exemplo real

Código Java:

if (x > 10) {  
    x = x + 1;  
}

Tokens gerados:

IF  
LPAREN  
IDENTIFIER(x)  
GREATER_THAN  
INTEGER(10)  
RPAREN  
LBRACE  
IDENTIFIER(x)  
ASSIGN  
IDENTIFIER(x)  
PLUS  
INTEGER(1)  
SEMICOLON  
RBRACE

---

# 8. Ferramentas que fazem tokenização

Compiladores usam **geradores de lexer**.

Exemplos famosos:

- Lex
    
- Flex
    
- ANTLR
    

Eles geram automaticamente o código do scanner.

---

# 9. Tokens em editores de código

Editores modernos também fazem tokenização para:

- syntax highlighting
    
- autocompletar
    
- linting
    

Exemplo:

Visual Studio Code

Ele possui **tokenizers incrementais** para atualizar o highlight em tempo real.

---

# 10. Conclusão técnica

O pipeline conceitual é:

Código fonte  
     ↓  
Lexemas (texto bruto)  
     ↓  
Tokens (classificação sintática)  
     ↓  
Tabela de símbolos (informação semântica)  
     ↓  
Parsing e compilação

---

💡 Um insight importante para quem estuda compiladores:

A tokenização parece simples, mas ela resolve **três problemas fundamentais**:

1. separar o código em unidades semânticas
    
2. remover espaços e comentários
    
3. preparar o código para análise sintática