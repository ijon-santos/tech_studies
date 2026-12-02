## O que é um **depurador (debugger)**

Um **depurador** é uma ferramenta de software usada para **analisar, controlar e corrigir a execução de um programa**, permitindo observar seu comportamento interno durante a execução.

Ele é fundamental no desenvolvimento de programas em linguagens como:

- Java
    
- Python
    
- C++
    
- JavaScript
    

O objetivo principal é **identificar e corrigir bugs (erros de lógica ou execução)**.

---

# 1. O que significa “debug”

A palavra **debug** significa literalmente:

> **remover erros de um programa**

O termo “bug” ficou famoso na computação quando um inseto causou falha em um computador em 1947, relatado pela equipe de Grace Hopper.

---

# 2. O que um depurador permite fazer

Um debugger oferece controle detalhado da execução do programa.

Principais funções:

### 1️⃣ Executar o programa passo a passo

Permite rodar **uma linha de código por vez**.

Isso ajuda a observar exatamente onde ocorre o erro.

---

### 2️⃣ Inspecionar variáveis

Durante a execução, é possível ver:

- valor das variáveis
    
- tipo
    
- alterações ao longo do tempo
    

Exemplo:

int x = 5;  
x = x + 2;

O debugger mostra:

x = 5  
x = 7

---

### 3️⃣ Definir **breakpoints**

Breakpoints são **pontos de parada** no código.

Exemplo:

int soma(int a, int b) {  
    int resultado = a + b;   // breakpoint  
    return resultado;  
}

Quando o programa chega ali, ele **pausa a execução**.

---

### 4️⃣ Analisar a pilha de execução

O debugger mostra o **call stack**.

Exemplo:

main()  
 └ calcular()  
      └ somar()

Isso ajuda a entender **quem chamou quem**.

---

### 5️⃣ Modificar valores em tempo real

Alguns depuradores permitem mudar variáveis enquanto o programa está rodando.

---

# 3. Operações principais de depuração

Os depuradores oferecem comandos clássicos.

### Step Into

Entra dentro da função.

Exemplo:

resultado = soma(a,b);

Você entra dentro de `soma()`.

---

### Step Over

Executa a linha inteira sem entrar na função.

---

### Step Out

Sai da função atual.

---

### Continue

Continua execução até o próximo breakpoint.

---

# 4. Exemplo prático

Código com erro:

int a = 10;  
int b = 0;  
  
int resultado = a / b;

Erro:

divisão por zero

Com debugger você pode ver:

a = 10  
b = 0

Assim identifica rapidamente o problema.

---

# 5. Como o debugger funciona internamente

Um debugger atua controlando o processo em execução.

Ele usa mecanismos como:

- **breakpoints de hardware**
    
- **breakpoints de software**
    
- inspeção de memória
    
- controle da CPU
    

Simplificação do processo:

Programa executando  
        ↓  
Debugger intercepta execução  
        ↓  
Programa pausa  
        ↓  
Inspeção do estado do programa

---

# 6. Tipos de depuração

## Depuração estática

Análise do código **sem executar o programa**.

Exemplo:

- análise de código
    
- linting
    

---

## Depuração dinâmica

Executar o programa controlando sua execução.

---

## Depuração remota

Debug em outro sistema.

Muito usado em:

- servidores
    
- sistemas distribuídos
    

---

# 7. Debug em diferentes linguagens

## Java

O debug ocorre dentro da **Java Virtual Machine**.

Ferramentas usam o protocolo:

**Java Debug Wire Protocol (JDWP)**.

---

## Python

Debuggers comuns:

- pdb
    
- debug integrado em editores
    

---

## C/C++

Debuggers tradicionais:

- GDB
    

---

# 8. Debuggers famosos

Alguns dos mais utilizados:

- GDB
    
- LLDB
    
- WinDbg
    

---

# 9. Relação com IDEs e editores

Editores modernos integram depuradores.

Por exemplo:

- Visual Studio Code
    
- IntelliJ IDEA
    

Eles apenas **fornecem interface gráfica** para o debugger.

---

# 10. Por que o debugger é essencial

Em projetos grandes, erros podem ser difíceis de localizar.

Sem debugger, o programador depende de:

print()  
System.out.println()  
logs

Com debugger é possível:

- parar execução
    
- observar estado interno
    
- testar hipóteses rapidamente
    

---

# 11. Definição técnica final

Um **depurador é uma ferramenta que controla a execução de um programa para permitir inspeção, análise e correção de erros durante o desenvolvimento de software.**

---

💡 Um detalhe importante que poucos iniciantes sabem:

Programadores experientes passam **mais tempo depurando do que escrevendo código**.