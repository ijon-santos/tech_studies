# 1. O que é um editor de código

Um **editor de código** é um software especializado para **criação e modificação de texto estruturado que representa [[código-fonte]]**.

Diferente de editores de texto comuns, ele possui mecanismos para lidar com:
- **linguagens formais**
- **estrutura sintática**
- **[[token]]**
- **[[indentação semântica]]**

Ou seja, ele entende parcialmente a **gramática da linguagem**.

---

# 2. Função central de um editor de código

Tecnicamente, o editor executa quatro funções principais:
### 1️⃣ Edição de texto estruturado
Inserção, remoção e modificação de caracteres.
### 2️⃣ Representação semântica
Exibição visual que ajuda a entender a estrutura do código.
### 3️⃣ Assistência de escrita
Sugestões e automação.
### 4️⃣ Navegação estrutural
Movimentação eficiente dentro de arquivos grandes.

---
# 3. Arquitetura interna de um editor

Um editor moderno possui normalmente estes módulos:

[[Text Buffer]]  
[[Parser]]  
[[Syntax Highlighter]] 
[[Rendering Engine]]
[[Input Handler]]
[[Plugin System]]

---
# 4. História dos editores de código

## 1960 — editores de linha

Primeiros editores funcionavam linha por linha.
Exemplo:
- [[ed]]
Você digitava comandos como:
3d  
5i

---
## 1970 — editores de tela

Surgem editores visuais:
- [[vi]]
Primeiro editor realmente interativo.
---
## 1980 — editores programáveis

Grande revolução com:
- [[Emacs]]
Introduziu:
- [[extensibilidade]]
- [[scripts]]
- [[modos para linguagens]]
---
## 1990 — GUI
Editores gráficos surgem.
Exemplos:
- Notepad++
- TextMate
---
## 2010 — editores modernos
Arquitetura baseada em extensões.
Exemplo:
- Visual Studio Code
---
# 5. Classificação dos editores

## 1️⃣ Por interface

### CLI editors
Funcionam no terminal.
Exemplo:
- vi
- emacs (modo terminal)
Vantagens:
- extremamente rápidos
- baixo consumo de memória
---
### GUI editors
Interface gráfica.
Exemplos:
- VS Code
- Sublime
---
# 6. Classificação por complexidade

## Minimalistas
Somente edição básica.
Exemplo:
- Nano
---
## Programáveis

Possuem linguagem interna.
Exemplo:
- Emacs (Lisp)
- Vim (Vimscript)
---
## Extensíveis
Arquitetura plugin-first.
Exemplo:
- VS Code
---
# 7. Recursos essenciais de um editor

## Syntax Highlighting
Coloração baseada na gramática da linguagem.

---
## Auto-indentation

Indentação automática baseada em estrutura.
Exemplo:
if (condição) {  
    cursor aqui  
}

---
## Code folding

Permite colapsar blocos:

class Teste {  
    ...  
}

---
## Search e replace avançado
Com regex.

---
## Multi-cursor editing

Editar múltiplos pontos simultaneamente.

---

## Snippets

Expansões rápidas.

Exemplo:

sysout

expande para:

System.out.println();

---

# 8. Integração com linguagens

Editores são **agnósticos à linguagem**.

O suporte vem via **grammars** ou **language servers**.

---

## Java

Suporte típico inclui:

- highlight
    
- autocompletion
    
- formatação
    

---

## Python

Exemplo de suporte para:

- Python
    

Indentação é crítica porque define blocos.

---

## JavaScript

Alta necessidade de linting e autocomplete.

---

# 9. Language Server Protocol (LSP)

Grande inovação recente.

Criado pela Microsoft.

Permite separar:

editor  
linguagem

Arquitetura:

Editor  
   |  
   | LSP  
   |  
Language Server

Isso permite que um editor suporte **centenas de linguagens**.

---

# 10. Estruturas de dados usadas em editores

Para performance.

Principais:

### Gap Buffer

Usado historicamente.

Permite inserções rápidas.

---

### Rope

Árvore de strings.

Usado em arquivos muito grandes.

---

### Piece Table

Muito usado em editores modernos.

Mantém histórico eficiente.

---

# 11. Diferença fundamental: editor vs IDE

Editor:

Edição de código

IDE:

Editor  
+ compilador  
+ debugger  
+ build system  
+ gerenciamento de projeto

Exemplo de IDE:

- IntelliJ IDEA
    

---

# 12. Futuro dos editores

Tendências:

### IA integrada

Sugestão automática de código.

### edição colaborativa

múltiplos programadores simultaneamente.

### parsing incremental

análise em tempo real de grandes projetos.

---

# 13. Conclusão técnica

Um **editor de código é essencialmente um sistema especializado de edição de texto estruturado**, composto por:

- buffer otimizado
    
- parser de linguagem
    
- renderização eficiente
    
- extensibilidade
    

Ele é **o núcleo de toda IDE moderna**.