

---

# **📘 Guia Completo de Formatação de Strings em [[Python]]**

Em Python, você pode formatar valores usando **f-strings** ou o método `format()`. A sintaxe básica é:

```python
f"{valor:formato}"
"{valor:formato}".format(valor)
```

Onde **`formato`** define alinhamento, casas decimais, preenchimento, tipo etc.

---

## **1️⃣ Formatação de floats (números decimais)**

|Código|Significado|Exemplo|Saída|
|---|---|---|---|
|`.2f`|2 casas decimais, ponto fixo|`f"{3.14159:.2f}"`|`3.14`|
|`.0f`|Sem casas decimais|`f"{3.99:.0f}"`|`4`|
|`.3f`|3 casas decimais|`f"{3.14159:.3f}"`|`3.142`|
|`08.2f`|Largura 8, 2 casas, zeros à esquerda|`f"{3.5:08.2f}"`|`00003.50`|
|`>8.2f`|Alinhado à direita, largura 8|`f"{3.5:>8.2f}"`|`3.50`|
|`<8.2f`|Alinhado à esquerda, largura 8|`f"{3.5:<8.2f}"`|`3.50`|
|`^8.2f`|Centralizado, largura 8|`f"{3.5:^8.2f}"`|`3.50`|
|`,.2f`|Separador de milhar|`f"{12345.6789:,.2f}"`|`12,345.68`|
|`%`|Multiplica por 100 e adiciona `%`|`f"{0.1234:.2%}"`|`12.34%`|

---

## **2️⃣ Formatação de inteiros**

|Código|Significado|Exemplo|Saída|
|---|---|---|---|
|`d`|Decimal|`f"{42:d}"`|`42`|
|`b`|Binário|`f"{42:b}"`|`101010`|
|`o`|Octal|`f"{42:o}"`|`52`|
|`x`|Hexadecimal minúsculo|`f"{42:x}"`|`2a`|
|`X`|Hexadecimal maiúsculo|`f"{42:X}"`|`2A`|
|`0>5d`|Preenchimento com zero, largura 5|`f"{42:0>5d}"`|`00042`|
|`>5d`|Alinhado à direita, largura 5|`f"{42:>5d}"`|`42`|
|`<5d`|Alinhado à esquerda|`f"{42:<5d}"`|`42`|
|`,`|Separador de milhar|`f"{1234567:,}"`|`1,234,567`|

---

## **3️⃣ Formatação de strings**

|Código|Significado|Exemplo|Saída|
|---|---|---|---|
|`s`|String normal|`f"{'Python':s}"`|`Python`|
|`<10s`|Alinhamento à esquerda, largura 10|`f"{'Python':<10s}"`|`Python`|
|`>10s`|Alinhamento à direita, largura 10|`f"{'Python':>10s}"`|`Python`|
|`^10s`|Centralizado, largura 10|`f"{'Python':^10s}"`|`Python`|
|`.3s`|Truncar string a 3 caracteres|`f"{'Python':.3s}"`|`Pyt`|
|`<10.3s`|Truncar e alinhar|`f"{'Python':<10.3s}"`|`Pyt`|

---

## **4️⃣ Combinações avançadas**

- **Largura, alinhamento e casas decimais juntos:**
    

```python
valor = 1234.567
print(f"{valor:>10,.2f}")  # "  1,234.57"
```

- **Preenchimento com caracteres especiais:**
    

```python
print(f"{valor:*^12,.2f}")  # "**1,234.57**"
```

- **Porcentagem com casas decimais:**
    

```python
taxa = 0.0765
print(f"{taxa:.1%}")  # "7.6%"
```

- **Inteiros em diferentes bases com prefixo:**
    

```python
n = 42
print(f"{n:#b}")  # "0b101010"
print(f"{n:#x}")  # "0x2a"
print(f"{n:#o}")  # "0o52"
```

---

## **5️⃣ Dicas de boas práticas**

1. Sempre use **f-strings** para clareza e performance (Python 3.6+).
    
2. Combine **largura e alinhamento** para tabelas e relatórios legíveis.
    
3. Use **`,.2f`** para números grandes (separador de milhar) em dashboards.
    
4. Use **truncamento** para strings longas que precisam caber em colunas fixas.
    
5. Para porcentagem, sempre **multiplique internamente ou use `%`** no formatador (`.2%`).
    

---