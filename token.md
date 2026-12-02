## O que são **tokens** em programação

Em linguagens de programação como Java, Python ou C++, **tokens** são as **menores unidades significativas do [[código-fonte]]** que o compilador ou interpretador consegue reconhecer.

Eles são o resultado da primeira etapa de análise do código chamada **análise léxica (lexical analysis)**.

---

# 1. Como o código vira tokens

Quando você escreve código, ele é inicialmente apenas **texto**.

Exemplo em Java:

int idade = 20;

O compilador transforma isso em tokens:

|Token|Tipo|
|---|---|
|`int`|palavra-chave|
|`idade`|identificador|
|`=`|operador|
|`20`|literal numérico|
|`;`|delimitador|

---

# 2. Processo dentro do compilador

O processo acontece assim:

Código fonte  
     ↓  
[[Análise léxica]]  
     ↓  
Tokens  
     ↓  
[[Parser]] 
     ↓  
[[Árvore sintática (AST)]]
     ↓  
[[Compilação]] / execução

A etapa que gera tokens é feita pelo **[[lexer]]** (ou scanner).

---

# 3. Tipos principais de tokens

## 1️⃣ [[Palavras-chave]] (keywords)

Palavras reservadas da linguagem.

Exemplos em Java:

class  
public  
if  
while  
return

---

## 2️⃣ [[Identificadores]]

Nomes definidos pelo programador.

Exemplo:

idade  
somaTotal  
calcularMedia

---

## 3️⃣ [[Literais]]

Valores diretos no código.

Exemplos:

10  
3.14  
"Olá"  
true

---

## 4️⃣ [[Operadores]]

Realizam operações.

+  
-  
*  
/  
=  
==  
>  
<

---

## 5️⃣ [[Delimitadores]] / Separadores

Organizam a estrutura.

;  
()  
{}  
[]  
,  
.

---

# 4. Exemplo completo

Código em Java:

if (idade >= 18) {  
    System.out.println("Maior de idade");  
}

Tokens gerados:

if  
(  
idade  
>=  
18  
)  
{  
System  
.  
out  
.  
println  
(  
"Maior de idade"  
)  
;  
}

---

# 5. Tokens não são caracteres

Uma coisa importante:

| Nível         | Unidade            |
| ------------- | ------------------ |
| caractere     | letra individual   |
| token         | unidade lógica     |
| [[expressão]] | conjunto de tokens |

Exemplo:

>=

Apesar de ter **2 caracteres**, é **1 token**.

---

# 6. Tokens em diferentes linguagens

## Java

Tokens são bem definidos e rígidos.

Exemplo:

int x = 10;

---

## Python

Indentação também gera tokens.

Exemplo:

if x > 10:  
    print(x)

Tokens incluem:

[[INDENT]]
[[DEDENT]]

---

## JavaScript

Tem tokens dinâmicos e operadores especiais.

---

# 7. Tokens e editores de código

Editores modernos usam tokens para:

- [[syntax highlighting]]
    
- autocompletar
    
- [[linting]]
    
- análise de erros
    

Por exemplo, o Visual Studio Code identifica tokens para colorir o código.

---

# 8. Tokens e parsing

Depois da tokenização, o compilador constrói a **AST (Abstract Syntax Tree)**.

Exemplo:

a + b * c

Tokens:

a  
+  
b  
*  
c

Parser entende precedência:

    +  
   / \  
  a   *  
     / \  
    b   c

---

# 9. Resumo definitivo

**Token = menor unidade significativa reconhecida pela linguagem durante a análise léxica do código.**

Eles representam:

- palavras-chave
    
- identificadores
    
- operadores
    
- literais
    
- delimitadores

