# 📌 O que é uma Linguagem de Baixo Nível?

Uma **linguagem de baixo nível** é um tipo de linguagem de programação que está **muito próxima da linguagem de máquina** (binário: 0 e 1).  
Ela exige que o programador tenha **controle direto sobre o hardware**, como registradores, memória e instruções do processador.

---

# 📌 Características principais

- **Pouca ou nenhuma abstração** em relação ao hardware.
    
- **Alta performance**: o código roda de forma muito eficiente, porque conversa quase direto com o processador.
    
- **Baixa portabilidade**: código feito para um tipo de processador geralmente não funciona em outro.
    
- **Difícil de aprender e manter**: porque exige muito conhecimento técnico da arquitetura da máquina.
    

---

# 📌 Tipos

1. **Linguagem de Máquina (nível mais baixo possível)**
    
    - Escrito diretamente em **binário (0 e 1)**.
        
    - Executado **sem tradução** pelo processador.
        
    - Exemplo: `10110000 01100001` (código binário para uma instrução do processador x86).
        
2. **Assembly**
    
    - Considerada uma linguagem de baixo nível, mas **um pouco mais legível** que a de máquina.
        
    - Usa **mnemônicos** (abreviações) para representar instruções binárias.
        
    - Exemplo em Assembly:
        
        `MOV AX, 1   ; move o valor 1 para o registrador AX ADD AX, 2   ; soma 2 ao valor de AX`
        
    - Precisa ser convertido em **código de máquina** por um **montador (assembler)**.
        

---

# 📌 Vantagens

- **Máximo desempenho** (usado em sistemas embarcados, drivers, sistemas operacionais).
    
- **Controle total do hardware** (registradores, memória, instruções).
    

# 📌 Desvantagens

- **Complexidade alta**: difícil de aprender e programar.
    
- **Não portável**: depende da arquitetura (x86, ARM, MIPS).
    
- **Produtividade baixa**: leva muito tempo para escrever programas grandes.
    

---

# 📌 Comparação

|Nível|Exemplo|Abstração|Produtividade|Performance|Portabilidade|
|---|---|---|---|---|---|
|**Baixo**|Assembly, Máquina|Quase nenhuma|Baixa|Máxima|Baixa|
|**Alto**|C, Java, Python|Alta|Alta|Média/Alta|Alta|
|**Muito Alto**|SQL, MATLAB, R|Muito alta|Muito alta|Menor|Alta em seu domínio|

---

✅ **Resumo (como especialista):**  
Uma **linguagem de baixo nível** é aquela que está **mais próxima do hardware**, oferecendo ao programador **controle direto sobre o processador e a memória**, mas em troca de **complexidade, baixa portabilidade e produtividade menor**. Apesar disso, é fundamental em áreas onde desempenho e controle são críticos, como **sistemas operacionais, compiladores, drivers e sistemas embarcados**.