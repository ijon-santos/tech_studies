# 📌 O que é Assembly?

O **Assembly** (ou linguagem assembly) é uma **[[Linguagem de Baixo Nível]]** que representa **instruções diretamente compreendidas pelo processador**, mas de forma **mais legível que o código de máquina binário**.  
Cada processador tem seu próprio **conjunto de instruções (Instruction Set Architecture – ISA)**, então **Assembly é específico para cada arquitetura**, como x86, ARM ou MIPS.

---

# 📌 Características principais

1. **Baixo nível**
    
    - Cada comando corresponde a **uma instrução de máquina**.
        
    - Permite controle total sobre **registradores, memória e operações do processador**.
        
2. **Dependente da arquitetura**
    
    - Código Assembly para x86 não roda em ARM, e vice-versa.
        
3. **Sintaxe simbólica**
    
    - Usa **mnemônicos** para representar instruções de máquina.
        
    - Exemplo: `MOV`, `ADD`, `SUB`, `JMP`, `CALL`.
        
4. **Velocidade máxima e controle total**
    
    - Ideal para **otimizações críticas**, como drivers, kernels, sistemas embarcados e firmware.
        
5. **Dificuldade e verbosidade**
    
    - Muito mais trabalhoso que linguagens de alto nível.
        
    - Exige conhecimento detalhado de **hardware, registradores, flags e memória**.
        

---

# 📌 Estrutura básica de um programa Assembly

Um programa Assembly geralmente contém:

1. **Seção de dados** → define variáveis e constantes.
    
    `DATA SEGMENT     msg db 'Hello, World!', 0 DATA ENDS`
    
2. **Seção de código** → contém instruções executáveis.
    
    `CODE SEGMENT START:     MOV AX, 4C00h     INT 21h CODE ENDS`
    
3. **Seção de pilha (stack)** → gerenciamento de chamadas de função e variáveis temporárias.
    

---

# 📌 Principais instruções

- **Movimentação de dados** → `MOV`, `PUSH`, `POP`.
    
- **Aritméticas** → `ADD`, `SUB`, `MUL`, `DIV`, `INC`, `DEC`.
    
- **Lógicas** → `AND`, `OR`, `XOR`, `NOT`.
    
- **Controle de fluxo** → `JMP`, `JE`, `JNE`, `CALL`, `RET`.
    
- **Entrada/Saída** → `IN`, `OUT` (dependente da arquitetura).
    

---

# 📌 Registradores

- **CPU registers** → memória super rápida dentro do processador.
    
    - **x86 exemplos**:
        
        - `AX`, `BX`, `CX`, `DX` → registradores gerais
            
        - `SI`, `DI` → índices
            
        - `SP` → stack pointer
            
        - `BP` → base pointer
            
        - `IP` → instruction pointer
            
        - `FLAGS` → status da operação (zero, carry, overflow)
            

---

# 📌 Vantagens do Assembly

- **Máxima performance** → otimização fina do hardware.
    
- **Controle total do sistema** → ideal para drivers, kernels e firmware.
    
- **Aprendizado profundo de arquitetura** → fundamental para entender como o processador funciona.
    

# 📌 Desvantagens

- **Complexidade extrema** → difícil de escrever, ler e manter.
    
- **Pouca portabilidade** → depende da arquitetura.
    
- **Produtividade baixa** → cada tarefa simples requer muitas linhas de código.
    

---

# 📌 Uso atual

- Desenvolvimento de **sistemas operacionais** (partes críticas de kernels).
    
- **Sistemas embarcados** → microcontroladores e dispositivos IoT.
    
- **Otimizações críticas** → rotinas matemáticas, criptografia, drivers.
    
- **Exploração de segurança e engenharia reversa** → análise de malware, exploits.
    

---

# 📌 Comparação rápida

| Nível | Linguagem        | Abstração | Portabilidade | Produtividade | Performance |
| ----- | ---------------- | --------- | ------------- | ------------- | ----------- |
| Baixo | Assembly         | Mínima    | Baixa         | Muito baixa   | Máxima      |
| Médio | C                | Média     | Alta          | Média         | Alta        |
| Alto  | Python/ [[Java]] | Alta      | Muito alta    | Muito alta    | Média       |

---

✅ **Resumo como especialista:**  
O **Assembly** é a linguagem de programação **mais próxima do hardware**, oferecendo **controle total e máxima performance**, mas com **complexidade extrema e baixa portabilidade**. Para ADS, estudar Assembly é fundamental para **entender o funcionamento interno de computadores, CPU, memória e otimização de código**, mesmo que a maior parte do desenvolvimento moderno seja feita em linguagens de alto nível.