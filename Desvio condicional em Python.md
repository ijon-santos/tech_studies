## 🧠 1. Conceito-base

Um **desvio condicional** é uma estrutura de controle que **altera o fluxo de execução** de um programa com base em uma ou mais **condições booleanas**.

Em Python, os desvios condicionais principais são:

1. `if`
    
2. `if...else`
    
3. `if...elif...else`
    
4. **Condicional ternário** (expressão condicional)
    
5. **Pattern Matching** (`match...case`)
    
6. **Condições encadeadas e compostas** (`and`, `or`, `not`)
    
7. **Short-circuit evaluation**
    
8. **Dicionário de funções** (técnica alternativa, não estrutura sintática)
    
### O if/if..else/if...elif...else é utilizado para situações em que a gente quer avaliar qualquer condição, já o match...case é utilizado para avaliar valores possíveis para uma variável ou para um objeto.

### Não faz sentido usar o match..case se eu quiser comparar se umca coisa é maio do que a outra, só se deve utilizar o match ...case se eu tiver um intervalo de valores bem definidos (dias da semana, número de combo , números finais da placa de um carro)

---

## 🧩 2. Tipos e suas circunstâncias ideais

### 2.1 `if`

`if x > 0:     print("positivo")`

🔹 **Uso**: verificar uma única condição.  
🔹 **Vantagem**: simples e direto.  
🔹 **Big O**: **O(1)** — uma verificação constante.  
🔹 **Quando usar**: quando há apenas um caminho condicional relevante.

---

### 2.2 `if...else`

`if x > 0:     print("positivo") else:     print("não positivo")`

🔹 **Uso**: quando há **duas opções mutuamente exclusivas**.  
🔹 **Big O**: **O(1)** — apenas uma comparação é feita.  
🔹 **Quando usar**: quando só existe uma alternativa ao caso principal.

---

### 2.3 `if...elif...else`

`if x > 0:     print("positivo") elif x == 0:     print("neutro") else:     print("negativo")`

🔹 **Uso**: múltiplas condições mutuamente exclusivas.  
🔹 **Big O**: **O(n)** no pior caso, onde _n_ é o número de condições.  
🔹 **Quando usar**:

- Quando as condições são **sequenciais e mutuamente exclusivas**.
    
- Evite se _n_ for grande — pois cada condição é testada em sequência.
    

💡 **Dica de otimização**:  
Se você tem **muitos valores literais** sendo comparados, `match` (a partir do Python 3.10) ou um **dicionário de funções** pode ser **mais eficiente e limpo**.

---

### 2.4 Condicional Ternário (Expressão Condicional)

`msg = "positivo" if x > 0 else "negativo"`

🔹 **Uso**: quando você precisa de **uma expressão simples** (e não um bloco).  
🔹 **Big O**: **O(1)** — uma única condição.  
🔹 **Quando usar**:

- Para **atribuições curtas** e legíveis.
    
- Evite quando há várias condições ou lógica extensa (diminui legibilidade).
    

---

### 2.5 `match...case` (Pattern Matching – Python 3.10+)

`match status_code:     case 200:         print("OK")     case 404:         print("Not Found")     case 500:         print("Server Error")     case _:         print("Unknown")`

🔹 **Uso**: substitui longas cadeias de `if/elif`, com sintaxe mais limpa e potencialmente mais eficiente.  
🔹 **Big O**:

- Implementado de forma otimizada internamente.
    
- Em média **O(1)** para correspondências diretas de valores literais (sem padrões complexos).
    
- Pode subir para **O(n)** se houver **padrões estruturais ou guardas** (`case x if condition:`).  
    🔹 **Quando usar**:
    
- Quando há **muitos valores possíveis**.
    
- Quando há **estruturas de dados complexas** sendo comparadas (como tuplas, classes, etc.).
    
- Quando você quer **substituir um grande if/elif**.

match <variavel>:
	case 1:
		x = "knasldkna"
		y = 20
	case 2:
		x = "oapnjdop"
		y = 70
	case _:
		x = None
		y = None
		
---

### 2.6 Condições compostas (`and`, `or`, `not`)

`if x > 0 and y > 0:     print("primeiro quadrante")`

🔹 **Uso**: combina múltiplas expressões booleanas.  
🔹 **Big O**: **O(k)**, onde _k_ é o número de expressões (mas geralmente pequeno).  
🔹 **Quando usar**:

- Quando as condições dependem de **múltiplas variáveis**.
    
- Python faz **short-circuit**: se `and` encontra um `False`, ele para; se `or` encontra um `True`, ele para.
    
- Isso **otimiza desempenho** em muitos casos.
    

---

### 2.7 Short-circuit Evaluation

`if user and user.is_active:     print("Usuário ativo")`

🔹 **Uso**: aproveita o fato de Python **não avaliar o restante** se o resultado já for conhecido.  
🔹 **Big O**: **O(1)** na prática para a maioria dos casos (média).  
🔹 **Quando usar**:

- Quando você quer **evitar exceções** (como checar se algo é `None` antes de acessar um atributo).
    
- Quando você quer **ganhar eficiência** em cadeias longas de condições.
    

---

### 2.8 Dicionário de Funções (técnica de substituição de if/elif)

`def positivo(): print("positivo") def negativo(): print("negativo") def neutro(): print("neutro")  switch = {     1: positivo,     -1: negativo,     0: neutro }  switch.get(x, neutro)()`

🔹 **Uso**: alternativa funcional a `match` ou `if/elif`.  
🔹 **Big O**: **O(1)** — busca direta em dicionário (hashing).  
🔹 **Quando usar**:

- Quando há **muitos casos fixos** (como em menus, comandos, status).
    
- Quando o código precisa ser **extensível** e **de fácil manutenção**.
    

💡 **Mais eficiente** que grandes cadeias `if/elif`, pois a busca por chave em dicionário é O(1) amortizado.

---

## ⚙️ 3. Comparativo de Eficiência (Big O)

|Estrutura|Big O médio|Observações|
|---|---|---|
|`if`, `if...else`|O(1)|Constante, simples e direto.|
|`if...elif...else`|O(n)|Linear no número de condições.|
|Condicional ternário|O(1)|Igual a um `if` simples.|
|`match...case` (valores simples)|O(1)|Muito eficiente; similar a lookup de hash.|
|`match...case` (padrões complexos)|O(n)|Depende da complexidade do padrão.|
|Condições compostas (`and/or`)|O(k)|Curto-circuito pode reduzir muito o custo.|
|Dicionário de funções|O(1)|Lookup por hash – o método mais rápido para muitos casos fixos.|

---

## 🏁 4. Conclusão — Qual é mais adequado?

|Cenário|Estrutura recomendada|Justificativa|
|---|---|---|
|Uma única verificação simples|`if`|Mais claro e direto|
|Duas opções mutuamente exclusivas|`if...else`|Legibilidade|
|Várias condições distintas|`match` ou dicionário de funções|Evita O(n) sequencial|
|Condição curta dentro de expressão|Ternário|Compacto e legível|
|Combinação de várias condições|`if` com `and/or/not`|Flexível|
|Situação com risco de exceção (ex: `None`)|Short-circuit|Segurança e eficiência|
|Muitos casos fixos (menus, comandos)|Dicionário de funções|O(1) e expansível|



|Estrutura|Complexidade|Comportamento esperado|
|---|---|---|
|`if/elif`|O(n)|**Mais lento** conforme cresce o número de condições, pois verifica sequencialmente.|
|`match/case`|~O(1)|**Mais rápido** que `if/elif` para valores literais (Python otimiza internamente).|
|Dicionário de funções|O(1)|**Mais rápido de todos**, pois a busca por chave em dicionário é feita via _hashing_.|
