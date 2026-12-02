[[range()]]
O Python possui um tipo de dado chamado `range`, que é muito útil para <span style="background:#fff88f">gerar sequências de números.</span> As principais características de um objeto `range` são:

### 1. Imutabilidade

Um objeto `range` é<span style="background:#ff4d4f"> **imutável**</span>, o que significa que uma vez criado, você não pode alterar seus elementos. Isso garante que a sequência de números que ele representa permanecerá a mesma durante toda a vida útil do objeto.

### 2. Eficiência de Memória

Uma das características mais importantes do `range` é que ele não armazena todos os números da sequência na memória. Em vez disso, ele armazena apenas três valores:

- O ponto de **início** (start).
    
- O ponto de **fim** (stop).
    
- O **passo** (step).
    

Ele gera os números "sob demanda", ou seja, somente quando são acessados. Isso o torna extremamente eficiente em termos de memória, principalmente para sequências muito grandes, como `range(1, 1000000000)`.

### 3. Exclusividade do Fim

A sequência de números gerada por `range`<span style="background:#fff88f"> **não inclui o valor final (stop)**.</span> A contagem vai do `start` até o `stop - 1`. Por exemplo:

- `range(5)` gera os números `0, 1, 2, 3, 4`.
    
- `range(1, 6)` gera os números `1, 2, 3, 4, 5`.
    

### 4. Parâmetros Flexíveis

A função `range()` <span style="background:#fff88f">aceita até três argumentos, </span>que podem ser inteiros positivos ou negativos:

- `range(stop)`: O ponto de início padrão é 0 e o passo padrão é 1. Exemplo: `range(5)` é equivalente a `range(0, 5, 1)`.
    
- `range(start, stop)`: O passo padrão é 1. Exemplo: `range(1, 5)` gera `1, 2, 3, 4`.
    
- `range(start, stop, step)`: Você pode definir o passo, que pode ser usado para pular números ou para criar sequências decrescentes.
    
    - `range(1, 10, 2)` gera `1, 3, 5, 7, 9`.
        
    - `range(10, 0, -1)` gera `10, 9, 8, 7, 6, 5, 4, 3, 2, 1`.
        

### 5. Suporte a Operações Comuns

Apesar de ser um objeto especial, `range` suporta algumas operações típicas de sequências, como:

- **Indexação**: Você pode acessar um elemento pelo seu índice.
    
    - `r = range(10)`
        
    - `r[0]` resulta em `0`
        
    - `r[9]` resulta em `9`
        
- **Fatiamento (Slicing)**: É possível criar uma nova sequência `range` a partir de uma fatia.
    
    - `r = range(10)`
        
    - `r[2:5]` resulta em um novo `range(2, 5)`, que gera `2, 3, 4`.
        
- **Verificação de Pertença**: Você pode usar o operador `in` para verificar se um número está na sequência.
    
    - `5 in range(10)` retorna `True`
        
    - `10 in range(10)` retorna `False`
        

O `range` é frequentemente usado em [[Laços de repetição em Python]] `for`, onde ele fornece uma maneira simples e eficiente de iterar sobre uma sequência de números.

Python

```
for numero in range(5):
    print(numero)
```

Isso imprimirá:

```
0
1
2
3
4
```

<span style="background:#fff88f">a função **`range()`** em Python não funciona com números de ponto flutuante (floats). Ela aceita apenas argumentos do tipo **`int`** (números inteiros).</span>

<span style="background:#fff88f">Se você tentar usar um `float` como argumento, o Python retornará um erro `TypeError`.</span>

