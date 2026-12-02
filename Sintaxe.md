# 🔹 O que é sintaxe?

**Sintaxe** é o **conjunto de regras que define como escrever corretamente o código em uma linguagem de programação**.  
Ela determina:

- Como declarar variáveis, funções e classes.
    
- Como expressar operadores, condições e loops.
    
- Como estruturar o programa de forma que o compilador ou interpretador consiga entender.
    

> Pense na sintaxe como a **gramática de uma língua**, mas aplicada à programação.

---

# 🔹 Componentes principais da sintaxe

1. **Declaração de variáveis e tipos**
    
    - Python: não exige declaração de tipo
        
        `x = 10 nome = "Alice"`
        
    - Java: exige declaração explícita de tipo
        
        `int x = 10; String nome = "Alice";`
        
2. **Estruturas de controle**
    
    - Condicional `if`:
        
        `if x > 5:     print("Maior que 5")`
        
        `if (x > 5) {     System.out.println("Maior que 5"); }`
        
    - Loops (`for` / `while`):
        
        `for i in range(5):     print(i)`
        
        `for (int i=0; i<5; i++) {     System.out.println(i); }`
        
3. **Funções e métodos**
    
    - Python:
        
        `def soma(a, b):     return a + b`
        
    - Java:
        
        `int soma(int a, int b) {     return a + b; }`
        
4. **Classes e objetos**
    
    - Python:
        
        `class Pessoa:     def __init__(self, nome):         self.nome = nome`
        
    - Java:
        
        `class Pessoa {     String nome;     Pessoa(String nome) {         this.nome = nome;     } }`
        
5. **Indentação vs chaves**
    
    - **Python:** usa **indentação obrigatória** para definir blocos de código.
        
    - **C/Java:** usa **chaves `{}`** para definir blocos, indentação é apenas estilo.
        
6. **Comentários**
    
    - Python: `# comentário`
        
    - Java: `// comentário` ou `/* comentário */`
        

---

# 🔹 Sintaxe x Semântica

- **Sintaxe** → regras formais para escrever código válido.
    
- **Semântica** → significado do que o código faz.
    

Exemplo:

`x = 5 + "10"  # sintaxe correta, mas semântica inválida → TypeError`

---

# 🔹 Sintaxe de linguagens modernas

1. **Python**
    
    - Minimalista, legível, orientada a indentação.
        
    - Menos símbolos, foco em clareza.
        
2. **Java**
    
    - Verbosa, estruturada, orientada a objetos.
        
    - Uso obrigatório de tipos, chaves e ponto e vírgula.
        
3. **C**
    
    - Sintaxe rigorosa, próxima de Assembly.
        
    - Uso explícito de ponteiros, tipos e blocos com `{}`.
        
4. **JavaScript**
    
    - Sintaxe flexível, dinâmica, com tipagem fraca.
        
    - Permite omitir parênteses e chaves em algumas situações (estilo permissivo).
        
5. **RPython**
    
    - Sintaxe semelhante a Python, mas com restrições (tipos estáticos, menos dinamismo).
        

---

# 🔹 Resumo como especialista

- **Sintaxe define como você escreve o código** e determina se o interpretador/compilador consegue entender.
    
- Linguagens modernas variam em **verbosidade, clareza e restrições**: Python é minimalista e legível, Java é estruturado e explícito, RPython é restrito, C é rigoroso, JavaScript é flexível.
    
- **Erros de sintaxe** são detectados antes da execução (compilação ou interpretação) e impedem o programa de rodar.