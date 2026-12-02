**BETA** é uma linguagem de programação purista e extremamente avançada, desenvolvida nos anos 70 e 80 como a sucessora espiritual do Simula.

Ela foi criada pelo "Grupo de Aarhus" na Dinamarca, liderado por **[[Ole Lehrmann Madsen]]**, em colaboração direta com **[[Kristen Nygaard]]** e **[[Bent Bruun Kristensen]]**.

---

### 1. A Filosofia: "Tudo é um Padrão" (Patterns)

O grande diferencial da BETA é a sua busca pela **unificação total**. Enquanto linguagens como Java ou C++ distinguem claramente o que é uma classe, o que é um método e o que é uma variável, a BETA diz que tudo isso é a mesma coisa: um **Pattern (Padrão)**.

- **Abstração Única:** Na BETA, você não define uma "função" separada de uma "classe". Você define um padrão que pode conter dados, ações e outros padrões dentro dele.
    
- **O Objeto como Processo:** Fiel à visão de Nygaard de "modelagem da realidade", um objeto na BETA não é apenas uma estrutura de dados passiva; ele é visto como um processo que pode ser executado.
    

---

### 2. Inovações Técnicas de Nível Especialista

A BETA introduziu conceitos que eram décadas à frente de seu tempo e que influenciaram linguagens modernas:

- **Herança via Especialização (`INNER`):** No Java, usamos `super()` para chamar o pai. Na BETA, o pai controla quando o filho deve agir usando a palavra-chave `INNER`. Isso garante que o código do pai sempre seja executado na ordem correta, evitando que uma subclasse quebre a lógica da superclasse.
    
- **Virtualidade Total:** Quase tudo na BETA pode ser "virtual" (sobrescrevível), incluindo classes inteiras dentro de outras classes.
    
- **Programação Concorrente Nativa:** A linguagem foi desenhada para lidar com múltiplos objetos agindo simultaneamente de forma muito mais natural do que o modelo de _Threads_ que usamos hoje.
    

### 3. Por que a BETA não se tornou "Pop" como o Java?

Apesar de sua elegância matemática e poder, a BETA permaneceu um tesouro acadêmico por dois motivos principais:

1. **Sintaxe Incomum:** Ela utiliza uma simbologia baseada em setas (`->`) e blocos que foge do padrão C/Pascal que dominou o mercado.
2. **Complexidade Conceitual:** A ideia de que "tudo é um padrão" exige uma mudança de mentalidade muito profunda para programadores acostumados com a separação clássica de funções e dados.

---
### O Legado para o Java e C++

Muitas das discussões sobre **Generics** e **Inner Classes** (classes internas) no Java e em C# tiveram suas raízes teóricas nas pesquisas feitas com a linguagem BETA. Ela provou que era possível ter uma linguagem com tipagem fortíssima que fosse, ao mesmo tempo, extremamente flexível.

|**Conceito**|**Visão Tradicional (Java/C++)**|**Visão BETA (Nygaard)**|
|---|---|---|
|**Classe**|Um molde para objetos.|Um Padrão (Pattern).|
|**Método**|Uma função dentro da classe.|Um Padrão que é executado.|
|**Variável**|Um espaço de memória.|Um Padrão de estado.|

---

### Resumo para Estudantes

Se o **[[Simula]]** foi a infância da Orientação a Objetos, a **BETA** foi a sua fase de "filosofia pura". Nygaard queria uma linguagem que pudesse descrever qualquer sistema do universo usando apenas um único conceito (o Pattern).