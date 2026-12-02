 são fundamentais para **tomada de decisão e lógica de programação**.


Operadores relacionais (ou de comparação) **comparam dois valores** e retornam **um valor booleano (`True` ou `False`)**.

---

## **1️⃣ Lista de operadores relacionais**

|Operador|Nome|Exemplo|Resultado|
|---|---|---|---|
|`==`|Igual a|`5 == 5`|`True`|
|`!=`|Diferente de|`5 != 3`|`True`|
|`>`|Maior que|`5 > 3`|`True`|
|`<`|Menor que|`5 < 3`|`False`|
|`>=`|Maior ou igual a|`5 >= 5`|`True`|
|`<=`|Menor ou igual a|`5 <= 4`|`False`|

---

## **2️⃣ Exemplos com números**

```python
a = 10
b = 5

print(a == b)  # False
print(a != b)  # True
print(a > b)   # True
print(a < b)   # False
print(a >= 10) # True
print(b <= 4)  # False
```

---

## **3️⃣ Exemplos com strings**

Python **compara strings lexicograficamente** (como em dicionário), usando **valores Unicode**:

```python
s1 = "Python"
s2 = "python"

print(s1 == s2)   # False (maiúscula ≠ minúscula)
print(s1 != s2)   # True
print(s1 < s2)    # True (P < p, Unicode)
print("abc" > "aba")  # True
```

💡 **Dica:** letras maiúsculas têm valores Unicode menores que minúsculas (`ord("A") = 65`, `ord("a") = 97`).

---

## **4️⃣ Exemplos com booleanos**

```python
x = True
y = False

print(x == y)  # False
print(x != y)  # True
print(x > y)   # True (True = 1, False = 0)
print(x < y)   # False
```

---

## **5️⃣ Operadores relacionais e lógica combinada**

Operadores relacionais são frequentemente combinados com **operadores lógicos**:

|Operador lógico|Significado|
|---|---|
|`and`|E lógico|
|`or`|Ou lógico|
|`not`|Negação|

Exemplo:

```python
a = 10
b = 5
c = 7

print(a > b and b < c)  # False (5 < 7 é True, mas a > b and True → True)
print(a > b or b > c)   # True
print(not(a == b))       # True
```

---

## **6️⃣ Boas práticas**

1. **Não use `==` para floats quando a precisão é crítica**:
    
    ```python
    x = 0.1 + 0.2
    print(x == 0.3)  # False
    import math
    print(math.isclose(x, 0.3))  # True
    ```
    
2. Para **comparações múltiplas**, Python permite **encadeamento**:
    

```python
x = 5
print(0 < x < 10)  # True
```

3. Operadores relacionais podem ser aplicados a **listas, tuplas e outros tipos comparáveis** de forma lexicográfica.
    
