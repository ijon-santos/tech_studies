# **1️⃣ O que é uma string**

- Uma **string** é uma sequência **imutável** de caracteres [[Unicode]] em [[Python]].
	- veja módulo [[Unicodedata]]
    
- Pode representar texto, números como caracteres, símbolos, etc.
    

Exemplos básicos:

`s1 = "Olá, mundo" s2 = 'Python é incrível' s3 = """String multilinha"""`

---

# **2️⃣ Criando strings**

### a) Aspas simples e duplas

`a = 'texto' b = "texto"`

### b) Strings multilinha

`texto = """Linha 1 Linha 2 Linha 3"""`

### c) Strings raw (cruas) — ignoram [[caracteres de escape]]

`path = r"C:\Users\Ijon\Documents"`

### d) [[f-strings]]
A letra **`f`** em **f-strings** do Python vem de **formatted string literal** (_string literal formatada_).
Quando o Python 3.6 introduziu as **f-strings**, a ideia era permitir **interpolação direta de variáveis e expressões** dentro de strings, sem precisar usar `str.format()` ou `%`.

Exemplo: 
nome = "Ijon"
print(f"Olá, {nome}!")

Isso é equivalente a:
"Olá, {}!".format(nome)

Por que `f`?

- `f` = **formatted** (indica que a string terá expressões formatadas dentro de `{}`).
    
- Também foi considerado `i` (de _interpolated_), mas `f` foi preferido por ser **mais intuitivo**, já que Python já tinha o método `.format()`.
    
- O `f` ainda mantém **consistência com outras linguagens** que usavam letras especiais para strings literais (ex.: `r"texto"` em Python para _raw strings_, `b"texto"` para _bytes_).
    

Ou seja, `f""` segue o mesmo padrão:

- `r""` → raw string (sem interpretar escapes)
    
- `b""` → bytes literal
    
- `f""` → formatted string
    
    Referência oficial

No **PEP 498** (proposta que introduziu as f-strings), é explicado claramente que o **f** vem de _formatted_.

> _“A new string literal form is proposed: f-strings, or formatted string literals. An f-string is a string literal that is prefixed with 'f' or 'F'.”_

---

# **3️⃣ Caracteres de escape importantes**

|Código|Significado|Exemplo|
|---|---|---|
|`\n`|Quebra de linha|`"Linha1\nLinha2"`|
|`\t`|Tabulação|`"Col1\tCol2"`|
|`\\`|Barra invertida|`"C:\\Users"`|
|`\'`|Aspas simples|`'It\'s OK'`|
|`\"`|Aspas duplas|`"Ele disse: \"Oi\""`|
|`\r`|Retorno de carro|`print("abc\rX")` → `Xbc`|
|`\b`|Backspace|`"abc\b"` → `ab`|
|`\uXXXX`|Unicode (hex)|`"\u2764"` → ❤|

---

# **4️⃣ Indexação e fatiamento**

### a) Indexação

`s = "Python" print(s[0])  # P print(s[-1]) # n (último)`

### b) Fatiamento (slicing)

`s = "Python" print(s[0:4])  # "Pyth" (0 até 3) print(s[:4])   # mesmo que acima print(s[2:])   # "thon" print(s[-4:-1])# "tho" print(s[::2])  # "Pto" (pula de 2 em 2) print(s[::-1]) # "nohtyP" (inverso)`

---

# **5️⃣ Métodos básicos de strings**

### a) Formatação

`nome = "Ijon" idade = 42  # f-string (Python 3.6+) print(f"{nome} tem {idade} anos")  # format() print("{} tem {} anos".format(nome, idade))  # % (antigo) print("%s tem %d anos" % (nome, idade))`

### b) Transformações

`s = " python " print(s.upper())     # " PYTHON " print(s.lower())     # " python " print(s.title())     # " Python " print(s.strip())     # remove espaços -> "python" print(s.lstrip())    # remove espaços à esquerda print(s.rstrip())    # remove espaços à direita`

### c) Busca e substituição

`s = "Python é legal" print(s.find("Python"))   # 0 (posição inicial) print(s.replace("Python", "Java"))  # "Java é legal" print("Python" in s)      # True print("Python" not in s)  # False`

### d) Divisão e junção

`s = "um,dois,três" lista = s.split(",")      # ['um', 'dois', 'três'] junta = "-".join(lista)   # "um-dois-três"`

---

# **6️⃣ Tipos especiais e conversões**

### a) Concatenação

`a = "Olá " b = "Mundo" print(a + b)  # "Olá Mundo"`

### b) Repetição

`print("A" * 5)  # "AAAAA"`

### c) Conversão de tipos

`num = 42 texto = str(num)  # "42" print("Número: " + texto)`

---

# **7️⃣ Strings imutáveis e mutabilidade**

- Strings em Python são **imutáveis**:
    

`s = "Python" # s[0] = "p"  # ERRO!`

- Para alterar, crie **uma nova string**:
    

`s = "Python" s = "p" + s[1:]  # "python"`

---

# **8️⃣ Strings avançadas**

### a) Unicode

`emoji = "Python 🐍" print(emoji)`

### b) Raw strings (muito útil para caminhos ou regex)

`path = r"C:\Users\Ijon\Documents" print(path)  # não precisa escapar \`

### c) Strings multilinha com f-strings

`nome = "Ijon" idade = 42 msg = f"""Olá {nome}, você tem {idade} anos. Bem-vindo ao Python!""" print(msg)`

### d) Métodos úteis para ciência de dados

- `s.isdigit()`, `s.isalpha()`, `s.isalnum()`, `s.startswith()`, `s.endswith()`
    
- `s.count(substring)` — conta ocorrências
    
- `s.partition(sep)` — divide em tupla `(antes, sep, depois)`
    

---

# **9️⃣ Formatação avançada (f-strings e `format`)**

`pi = 3.14159265 print(f"Valor de pi: {pi:.2f}")  # 2 casas decimais → 3.14  num = 42 print(f"Número: {num:05}")  # Preenche com zeros → 00042`

---

# **🔟 Boas práticas com strings**

1. Prefira **f-strings** para legibilidade.
    
2. Use **métodos nativos** (`strip`, `split`, `join`) em vez de manipular índices manualmente.
    
3. Lembre que **strings são imutáveis**, então operações criam **novos objetos**.
    
4. Para grandes volumes de concatenação, prefira **`str.join()`** ao invés de `+`.