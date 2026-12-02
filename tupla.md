As **tuplas em Python (`tuple`)** são uma estrutura de dados nativa muito usada quando você quer uma coleção de elementos **imutável e ordenada**. Aqui estão todas as características de forma completa e técnica:

---

### **1. Imutabilidade**

- Tuplas são **imutáveis**, ou seja, **não podem ser alteradas depois de criadas**.
    
- Você **não pode adicionar, remover ou alterar elementos** diretamente.
    

`t = (1, 2, 3) # t[0] = 10  → Isso geraria um erro`

---

### **2. Ordenadas**

- Mantêm a **ordem de inserção** dos elementos, permitindo acesso por índice:
    

`t = (10, 20, 30) print(t[1])    # 20 print(t[-1])   # 30 (último elemento)`

---

### **3. Heterogêneas**

- Podem conter **elementos de diferentes tipos**:
    

`t = (1, "Python", 3.14, True)`

---

### **4. Indexáveis e fatiáveis**

- Você pode acessar elementos individualmente ou via **slices**:
    

`t = (1, 2, 3, 4) print(t[0:2])  # (1, 2)`

---

### **5. Iteráveis**

- Tuplas podem ser percorridas em **loops**, usadas em **compreensões de lista** (embora você não altere a tupla diretamente):
    

`for item in (1, 2, 3):     print(item)`

---

### **6. Podem ser usadas como chaves de dicionário**

- Devido à sua **imutabilidade**, tuplas podem ser **usadas como chaves em `dict` ou elementos de `set`**, ao contrário de listas:
    

`d = {(1, 2): "valor"}`

---

### **7. Suporte a métodos limitados**

- Tuplas possuem apenas **dois métodos internos principais**:
    
    - **`count(x)`** → conta quantas vezes `x` aparece na tupla
        
    - **`index(x[, start[, end]])`** → retorna o índice da primeira ocorrência de `x`
        

---

### **8. Sintaxe especial**

- Tupla de um único elemento precisa da **vírgula**:
    

`t1 = (5,)   # tupla de 1 elemento t2 = (5)    # é apenas um int, não uma tupla`

---

### **Resumo visual rápido**

| Característica                                   | Detalhes                                                                                            |                                                                                                                |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Mutável                                          | Não, é imutável                                                                                     |                                                                                                                |
| Ordenada                                         | Sim, mantém ordem de inserção                                                                       |                                                                                                                |
| Heterogênea                                      | Sim, aceita elementos de tipos diferentes                                                           |                                                                                                                |
| Indexável                                        | Sim, suporta índices e slices                                                                       |                                                                                                                |
| Iterável                                         | Sim, pode ser percorrida em loops                                                                   |                                                                                                                |
| Métodos internos                                 | `count`, `index`                                                                                    |                                                                                                                |
| Pode ser chave                                   | Sim, pode ser usada como chave em `dict` ou elemento de `set`                                       |                                                                                                                |
| Característica                                   | `list`                                                                                              | `tuple`                                                                                                        |
| **Mutabilidade**                                 | Mutável: você pode adicionar, remover ou alterar elementos                                          | Imutável: não pode ser alterada após criação                                                                   |
| **Ordenação**                                    | Mantém a ordem de inserção                                                                          | Mantém a ordem de inserção                                                                                     |
| **Heterogeneidade**                              | Aceita elementos de tipos diferentes                                                                | Aceita elementos de tipos diferentes                                                                           |
| **Indexável / Slices**                           | Sim, suporta índices positivos e negativos, e slices                                                | Sim, suporta índices positivos e negativos, e slices                                                           |
| **Iterável**                                     | Sim                                                                                                 | Sim                                                                                                            |
| **Métodos internos**                             | `append`, `extend`, `insert`, `remove`, `pop`, `clear`, `sort`, `reverse`, `count`, `index`, `copy` | Apenas `count` e `index`                                                                                       |
| **Pode ser chave de `dict` / elemento de `set`** | Não (mutável)                                                                                       | Sim (imutável)                                                                                                 |
| **Desempenho**                                   | Mais lento para iteração e uso intensivo, devido à mutabilidade                                     | Mais rápido, menor overhead de memória e mais seguro para constantes                                           |
| **Uso ideal**                                    | Quando você precisa **alterar os dados**, adicionar/remover elementos                               | Quando você precisa de **dados constantes**, segurança, uso como chave de dicionário ou elementos de conjuntos |
| **Sintaxe especial para 1 elemento**             | `[1]` → lista de 1 elemento                                                                         | `(1,)` → tupla de 1 elemento (vírgula obrigatória)                                                             |