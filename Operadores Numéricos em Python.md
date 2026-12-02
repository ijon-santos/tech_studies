# **1️⃣ Tipos numéricos em [[Python]]**

Antes dos operadores, lembre-se que Python tem tipos numéricos nativos:

- **int** → inteiros de precisão arbitrária (não estouram, só dependem da memória).
    
- **float** → ponto flutuante em 64 bits (IEEE 754).
    
- **complex** → números complexos (`a + bj`).
    
- **bool** → subclasse de int (`True == 1`, `False == 0`).
    

Exemplo:
a = 10        # int
b = 3.14      # float
c = 2 + 3j    # complex
d = True      # bool (== 1)

Python faz **promoção automática de tipos**:

- `int + float → float`
    
- `int + complex → complex`
    
- `float + complex → complex`
---

# **2️⃣ Operadores aritméticos básicos**

| Operador | Nome            | Exemplo  | Resultado |
| -------- | --------------- | -------- | --------- |
| `+`      | Adição          | `5 + 2`  | `7`       |
| `-`      | Subtração       | `5 - 2`  | `3`       |
| `*`      | Multiplicação   | `5 * 2`  | `10`      |
| `/`      | Divisão (float) | `5 / 2`  | `2.5`     |
| `//`     | Divisão inteira | `5 // 2` | `2`       |
| `%`      | Módulo (resto)  | `5 % 2`  | `1`       |
| `**`     | Potenciação     | `5 ** 2` | `25`      |
🔹 **Detalhes importantes:**

- `7 / 3` → sempre retorna `float`, mesmo que a divisão seja exata (`6 / 3 → 2.0`).
    
- `7 // 3` → descarta a parte decimal (**floor division**).
    
- `-7 // 3` → resultado é arredondado **para baixo**, não truncado → `-3`.
    
- `%` segue a regra de `//`:
7 % 3   # 1
-7 % 3  # 2

Exemplos dos demais operadores:

print(10 + 3)   # 13
print(10 - 3)   # 7
print(10 * 3)   # 30
print(10 / 3)   # 3.333...
print(10 // 3)  # 3
print(10 % 3)   # 1
print(2 ** 10)  # 1024

Além dos operadores, Python oferece funções úteis:

| Função         | Descrição                        |
| -------------- | -------------------------------- |
| `abs(x)`       | Valor absoluto                   |
| `pow(x, y)`    | Potência (`x ** y`)              |
| `round(x, n)`  | Arredonda com `n` casas decimais |
| `divmod(x, y)` | Retorna `(x // y, x % y)`        |
| `sum(iter)`    | Soma elementos iteráveis         |
| `min(iter)`    | Menor valor                      |
| `max(iter)`    | Maior valor                      |
Exemplo:
print(abs(-7))        # 7
print(pow(2, 5))      # 32
print(round(3.14159, 2))  # 3.14
print(divmod(7, 3))   # (2, 1)


# **3️⃣ Ordem de precedência**

Python segue a **ordem matemática padrão** (PEMDAS):

1. Parênteses `()`
    
2. Expoentes `**`
    
3. Multiplicação `*`, Divisão `/`, Divisão inteira `//`, Módulo `%`
    
4. Adição `+` e Subtração `-`
    

Exemplo:

print(2 + 3 * 4)      # 14 (multiplicação antes da soma)
print((2 + 3) * 4)    # 20 (parênteses mudam a ordem)


---

# **4️⃣ Operadores de atribuição com números**

também chamados de operadores compostos

|Operador|Equivalente a|Exemplo|
|---|---|---|
|`+=`|`x = x + y`|`x += 5`|
|`-=`|`x = x - y`|`x -= 5`|
|`*=`|`x = x * y`|`x *= 5`|
|`/=`|`x = x / y`|`x /= 5`|
|`//=`|`x = x // y`|`x //= 5`|
|`%=`|`x = x % y`|`x %= 5`|
|`**=`|`x = x ** y`|`x **= 5`|

Exemplo:

x = 10
x += 3   # 13
x *= 2   # 26
x **= 2  # 676
print(x)


---

# **5️⃣ Divisão: diferenças importantes**

print(7 / 2)   # 3.5 (divisão real, float)
print(7 // 2)  # 3   (divisão inteira, truncada)
print(-7 // 2) # -4  (arredonda para baixo, não para zero!)
print(7 % 2)   # 1
print(-7 % 2)  # 1  (resto sempre tem o mesmo sinal do divisor)


⚠️ Atenção: em Python, `//` arredonda para **baixo**, diferente de algumas linguagens que arredondam para zero.

---

# **6️⃣ Operações com float**

- `float` segue padrão **IEEE 754 (64 bits)**.
    
- Pode gerar **erros de precisão**:
    

print(0.1 + 0.2)   # 0.3000000000000000<font color="#ff0000">4</font>


<span style="background:#fff88f">💡 Para cálculos financeiros, use `decimal.Decimal`:</span>

from decimal import Decimal
print(Decimal("0.1") + Decimal("0.2"))  # 0.3

ARREDONDAMENTOS

|Código|Significado|Exemplo|Saída|
|---|---|---|---|
|`.0f`|Sem casas decimais|`f"{3.99:.0f}"`|`4`|
|`.1f`|1 casa decimal|`f"{3.99:.1f}"`|`4.0`|
|`.3f`|3 casas decimais|`f"{3.14159:.3f}"`|`3.142`|
|`08.2f`|Largura 8, 2 casas, zeros à esquerda|`f"{3.5:08.2f}"`|`00003.50`|
|`,.2f`|Separador de milhar|`f"{12345.6789:,.2f}"`|`12,345.68`|

---

# **7️⃣ Operadores com números complexos**

- Python suporta `complex` nativamente: `a + bj`.
    
- Operações funcionam como em matemática:
    

z1 = 2 + 3j
z2 = 1 - 4j

print(z1 + z2)   # (3-1j)
print(z1 * z2)   # (14-5j)
print(abs(z1))   # módulo = sqrt(2² + 3²) = 3.6055...


---

# **8️⃣ Funções matemáticas úteis (módulo `math`)**

import math

print(math.sqrt(16))     # raiz quadrada → 4.0
print(math.pow(2, 3))    # potência → 8.0
print(math.floor(3.7))   # arredonda para baixo → 3
print(math.ceil(3.1))    # arredonda para cima → 4
print(math.factorial(5)) # 120
print(math.pi)           # 3.141592653589793
print(math.e)            # 2.718281828459045


---
**Operadores com `cmath` (números complexos)**

import cmath

print(cmath.sqrt(-1))  # 1j
print(cmath.phase(1+1j)) # Ângulo em radianos


# **9️⃣ Operadores bit a bit (em inteiros)**

|Operador|Nome|Exemplo|Resultado|
|---|---|---|---|
|`&`|AND|`5 & 3`|`1`|
|`|`|OR|`5|
|`^`|XOR|`5 ^ 3`|`6`|
|`~`|NOT (inversão)|`~5`|`-6`|
|`<<`|Shift left|`5 << 1`|`10`|
|`>>`|Shift right|`5 >> 1`|`2`|

Exemplo:

a = 5    # binário 0101
b = 3    # binário 0011

print(a & b)  # 1 (0001)
print(a | b)  # 7 (0111)
print(a ^ b)  # 6 (0110)
print(~a)     # -6 (inversão de bits)
print(a << 1) # 10 (desloca bits para esquerda)


---

## 7️⃣ Atenção a Armadilhas

- Divisão inteira **negativa**:
	print(-7 // 3)  # -3 (arredonda para baixo, não para zero)
- Comparações de floats:
	0.1 + 0.2 == 0.3  # False (imprecisão binária)

✅ Use `math.isclose()`:
import math
print(math.isclose(0.1 + 0.2, 0.3))  # True

---

# **🔟 Boas práticas com operadores numéricos**

1. **Prefira `//` para divisão inteira**, nunca use `int(a/b)` → resultados diferentes com negativos.
    
2. **Cuidado com floats** → para precisão financeira, use `decimal.Decimal`.
    
3. Use **parênteses para clareza**, mesmo quando a precedência já ajuda.
    
4. Para **operações vetoriais ou científicas**, prefira **NumPy** (muito mais rápido).