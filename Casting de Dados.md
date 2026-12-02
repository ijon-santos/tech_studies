# 1️⃣ O que é **casting de dados**?

**Casting** (ou **type conversion**) é o processo de **converter um valor de um tipo de dado para outro tipo**, seja explicitamente (você pede a conversão) ou implicitamente ([[Python]] faz automaticamente).

- **Objetivo:** garantir que operações funcionem corretamente ou atender a requisitos de funções/bibliotecas.
    
- Exemplo clássico: converter uma string `"123"` para inteiro `123` antes de somar.
    

---

# 2️⃣ Tipos de casting

## a) **Casting explícito**

Você força a conversão usando funções nativas:

|Função|Descrição|Exemplo|
|---|---|---|
|`int(x)`|Converte para inteiro (trunca float ou interpreta string)|`int(3.7) → 3`, `int("42") → 42`|
|`float(x)`|Converte para float|`float(5) → 5.0`, `float("3.14") → 3.14`|
|`str(x)`|Converte para string|`str(10) → "10"`|
|`bool(x)`|Converte para booleano|`bool(0) → False`, `bool("abc") → True`|
|`complex(x, y)`|Converte para número complexo|`complex(2,3) → 2+3j`|
|`list(x)`|Converte iterável em lista|`list((1,2,3)) → [1,2,3]`|
|`tuple(x)`|Converte iterável em tupla|`tuple([1,2]) → (1,2)`|
|`set(x)`|Converte iterável em conjunto|`set([1,1,2]) → {1,2}`|
|`dict(x)`|Converte iterável de pares em dicionário|`dict([("a",1),("b",2)]) → {"a":1,"b":2}`|

💡 **Observação:** casting explícito pode lançar erros se os dados não forem compatíveis:

`int("abc")  # ValueError float("3,14")  # ValueError (vírgula não é reconhecida)`

---

## b) **Casting implícito (type coercion)**

Python realiza **conversões automáticas** em operações envolvendo tipos diferentes, seguindo regras internas de coerção.

Exemplos:

`x = 5      # int y = 2.5    # float z = x + y  # int + float → float automático print(z)   # 7.5`

- **Regras comuns:**
    
    1. `int + float → float`
        
    2. `int / int → float` (Python 3.x)
        
    3. `bool → int` (`True=1`, `False=0`)
        
    4. `int/float → complex` se combinado com número complexo
        

> O **casting implícito** evita erros de operação, mas pode causar **perda de precisão** se não houver cuidado (ex.: `float → int` exige truncamento explícito).

---

# 3️⃣ Armadilhas comuns

1. **Perda de dados**:
    

`int(3.9)  # → 3 (trunca, não arredonda)`

2. **Erros de formato em strings**:
    

`int("12.5")  # ValueError`

3. **Casting booleanos**:
    

`bool("") → False   bool([]) → False   bool([0]) → True`

4. **Casting implícito com complexos**:
    

`2 + 3j + 1  # int 1 é convertido para 1+0j`

---

# 4️⃣ Aplicações em Ciência de Dados

- **Conversão de colunas em pandas:** garantir tipo correto antes de modelagem ou estatística.
    

`import pandas as pd df = pd.DataFrame({"idade": ["23", "30", "45"]}) df["idade"] = df["idade"].astype(int)`

- **Leitura de CSV/JSON:** strings → float/int/bool.
    
- **Compatibilidade com bibliotecas ML:** muitas funções do scikit-learn exigem `float32` ou `float64`.
    

`import numpy as np X = np.array([1,2,3], dtype=np.float32)`

- **Conversão para otimização de memória:** ex.: `int64` → `int8` em datasets grandes.
    

---

# 5️⃣ Resumo para especialistas

|Tipo inicial|Tipo alvo|Função/Operação|Observação|
|---|---|---|---|
|int|float|`float(x)`|Perde precisão decimal se for float não inteiro? Não, ok|
|float|int|`int(x)`|Trunca (não arredonda)|
|str|int/float|`int(x)`/`float(x)`|String deve ser numérica|
|bool|int/float|implícito|`True → 1`, `False → 0`|
|int/float|complex|`complex(x)`|Cria número complexo `x + 0j`|
|iterável|list/tuple/set|`list(x)` etc.|Cria coleção correspondente|