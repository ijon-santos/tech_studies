# 🔹 O que é RPython?

O **RPython (Restricted Python)** é uma **subconjunto estático e restrito da linguagem Python**, criado especificamente para implementar intérpretes e compiladores eficientes, como o **[[PyPy]]**.

> Ou seja, é **<font color="#ffff00">Python com limitações</font>**, pensado para ser **estaticamente analisável** e permitir **compilação para C** (e depois para código nativo).

Ele não foi feito para programar aplicativos comuns (como você faria em Python), mas sim para **criar implementações de linguagens** e **máquinas virtuais**.

---

# 🔹 Por que RPython existe?

O Python normal é **dinâmico demais**:

- Tipagem dinâmica,
    
- Objetos podem mudar em runtime,
    
- Funções podem ser reatribuídas,
    
- Estruturas de dados podem ser modificadas livremente.
    

Essas características tornam o Python difícil de **compilar estaticamente**.  
👉 O RPython foi criado para impor **restrições** que permitem **análise estática**, tornando possível gerar código em **C otimizado**, usado no núcleo do PyPy.

---

# 🔹 Características do RPython

✅ **Tipagem Estática Implícita**

- Diferente do Python normal, o RPython exige que os tipos sejam **dedutíveis estaticamente**.
    
- Exemplo: se uma variável começa como `int`, ela nunca pode se tornar uma `str`.
    

✅ **Subset de Python**

- Sintaxe é igual ao Python, mas recursos dinâmicos são proibidos.
    
- Você não pode, por exemplo, mudar atributos de classes em tempo de execução.
    

✅ **Compilação para C**

- O código em RPython pode ser traduzido automaticamente em **C altamente otimizado**, depois compilado para binário nativo.
    
- Essa ferramenta é chamada de **RPython Translation Toolchain**.
    

✅ **Suporte a GC (Garbage Collection)**

- O tradutor RPython gera código com **coletores de lixo automáticos** já embutidos.
    
- Permite escolher diferentes estratégias de GC para a VM.
    

✅ **JIT Generator**

- A toolchain consegue gerar automaticamente um **JIT Compiler** para o interpretador escrito em RPython.
    
- É assim que o PyPy consegue o seu **Just-In-Time Compilation** sem escrever manualmente um JIT do zero.
    

✅ **Foco em Implementações de Linguagens**

- Usado principalmente para construir o PyPy.
    
- Mas também já foi usado para criar VMs para **Prolog, JavaScript e até Smalltalk**.
    

---

# 🔹 Exemplo comparativo: Python vs RPython

### Python “normal” (dinâmico):

`def soma(a, b):     return a + b  print(soma(2, 3))     # 5 print(soma("2", "3")) # "23" (funciona, tipos dinâmicos)`

### RPython (restrito):

`def soma(a, b):     return a + b  print(soma(2, 3))     # 5 print(soma("2", "3")) # ❌ ERRO: tipos inconsistentes`

No RPython, o tradutor detectaria que `a` e `b` devem ser inteiros, e rejeitaria a segunda chamada.

---

# 🔹 Comparação RPython vs Python

|Aspecto|**Python** (normal)|**RPython**|
|---|---|---|
|Tipagem|Dinâmica|Estática implícita|
|Sintaxe|Completa|Subconjunto restrito|
|Reflexão/metaprogram.|Total (dinâmico)|Limitada|
|Execução|Interpretado (CPython)|Traduzido p/ C e compilado|
|Aplicação|Apps, scripts, IA, web...|Construção de VMs e linguagens|
|JIT|Não incluso|Toolchain gera automaticamente|

---

# 🔹 Onde o RPython é usado?

- **PyPy** (principal caso de uso, implementa a VM Python com JIT).
    
- Experimentos de compiladores de linguagens acadêmicas.
    
- Outras implementações de linguagens como **Topaz (Ruby em RPython)**.
    

---

# 🔹 Resumindo

O **RPython** é um **Python restrito** que permite:

- **análise estática** → deduz tipos e estrutura do programa,
    
- **compilação para C** → vira código nativo eficiente,
    
- **geração de JIT automática** → acelera execução,
    
- sendo perfeito para construir **máquinas virtuais e interpretadores**.
    

Ele **não é uma linguagem de uso geral** como Python, mas sim uma **ferramenta de sistemas para implementar linguagens**.

a **vantagem do RPython** está no fato de ele permitir o **melhor dos dois mundos** — a **simplicidade da sintaxe do Python** + a **eficiência da compilação estática**.

---

# 🔹 Principais Vantagens do RPython

### 1. **Compilação Estática (C e código nativo)**

- Diferente do Python dinâmico, o RPython pode ser **traduzido para C altamente otimizado**.
    
- Isso gera executáveis nativos rápidos e portáveis.
    
- Permite criar **máquinas virtuais** e **compiladores** muito mais eficientes que em Python puro.
    

---

### 2. **Inferência de Tipos Automática**

- Não é necessário declarar tipos manualmente (como em C, C++ ou Java).
    
- O tradutor do RPython **deduz os tipos em tempo de tradução**.
    
- Exemplo: se você soma dois inteiros, ele sabe que sempre serão inteiros → gera código de máquina otimizado.
    
- Elimina sobrecarga de tipagem dinâmica do Python.
    

---

### 3. **Geração Automática de JIT**

- A _RPython translation toolchain_ consegue **gerar um JIT Compiler automaticamente**.
    
- Isso significa que quem escreve a VM não precisa implementar um JIT na unha.
    
- É exatamente o que o **PyPy** aproveita para superar o CPython em performance.
    

---

### 4. **GC Personalizável**

- RPython gera código já integrado com **garbage collector**.
    
- Pode-se escolher estratégias de GC (generational, incremental, etc).
    
- Isso simplifica a criação de linguagens modernas, sem precisar reinventar coleta de lixo.
    

---

### 5. **Escrita de VMs em "Python"**

- Você pode escrever a semântica de uma linguagem em uma sintaxe quase igual a Python.
    
- Mas o resultado final é tão rápido quanto uma VM escrita em C.
    
- Exemplo: PyPy é escrito em RPython e compete em performance com VMs feitas em C/Java.
    

---

### 6. **Produtividade**

- Mais rápido de escrever do que C/C++.
    
- Mais seguro (sem ponteiros diretos, menos chance de _memory leaks_ ou _segfaults_).
    
- Mantém a clareza do Python, mas sem perder eficiência.
    

---

# 🔹 Resumindo as Vantagens

✔ Combina **simplicidade do Python** + **performance do C**.  
✔ Permite **análise estática e inferência de tipos**.  
✔ Gera **código nativo eficiente**.  
✔ Possibilita **JIT automático**.  
✔ Facilita **implementação de novas linguagens/VMs**.  
✔ Produtividade muito maior que escrever tudo em C ou Assembly.

---

👉 A grande sacada:  
O **RPython** não é para programar aplicativos comuns.  
Ele é uma ferramenta de **engenharia de linguagens** → onde você precisa de **velocidade de execução + facilidade de desenvolvimento**.