# **Guia Completo: Unicode com `unicodedata` em [[Python]]**

O módulo `unicodedata` permite **consultar propriedades de caracteres Unicode**, normalizar strings, identificar categorias e símbolos especiais.

---

## **1️⃣ Importando o módulo**

`import unicodedata`

---

## **2️⃣ Normalização de strings**

Unicode pode representar o mesmo caractere de formas diferentes:

- `é` pode ser um único code point (`U+00E9`) ou `e + ´` (U+0065 + U+0301).
    

### Tipos de normalização:

|Forma|Descrição|
|---|---|
|NFC|Composição: combina acentos → um único code point|
|NFD|Decomposição: separa caracteres compostos em base + acento|
|NFKC|Composição compatível (inclui substituição de símbolos compatíveis)|
|NFKD|Decomposição compatível|

### Exemplos:

`s = "café"  # Decomposição s_nfd = unicodedata.normalize('NFD', s) print(s_nfd)            # 'café'  (o é separado em 'e' + acento) print(len(s_nfd))       # 4 + 1  # Composição s_nfc = unicodedata.normalize('NFC', s_nfd) print(s_nfc)            # 'café'`

💡 **Dica:** Normalizar ajuda a **comparar strings com acentos** de forma confiável.

---

## **3️⃣ Propriedades de caracteres**

### a) Nome do caractere

`print(unicodedata.name("é"))       # 'LATIN SMALL LETTER E WITH ACUTE' print(unicodedata.name("🐍"))      # 'SNAKE'`

### b) Buscar caractere por nome

`print(unicodedata.lookup("LATIN CAPITAL LETTER A"))  # 'A'`

### c) Categoria do caractere

- Cada caractere Unicode tem uma **categoria**, útil para filtragem (letras, números, pontuação, símbolos, etc.)
    

`print(unicodedata.category("A"))   # 'Lu' (Letter, uppercase) print(unicodedata.category("a"))   # 'Ll' (Letter, lowercase) print(unicodedata.category("1"))   # 'Nd' (Number, decimal digit) print(unicodedata.category(" "))   # 'Zs' (Separator, space) print(unicodedata.category("🐍"))  # 'So' (Symbol, other)`

**Categorias principais:**

|Prefixo|Significado|
|---|---|
|Lu|Uppercase Letter|
|Ll|Lowercase Letter|
|Lt|Titlecase Letter|
|Lm|Modifier Letter|
|Lo|Other Letter|
|Mn|Nonspacing Mark|
|Mc|Spacing Mark|
|Nd|Decimal Number|
|Nl|Letter Number|
|No|Other Number|
|Zs|Space Separator|
|Zl|Line Separator|
|Zp|Paragraph Separator|
|Sm|Math Symbol|
|Sc|Currency Symbol|
|Sk|Modifier Symbol|
|So|Other Symbol|
|Pc|Connector Punctuation|
|Pd|Dash Punctuation|
|Ps|Open Punctuation|
|Pe|Close Punctuation|
|Pi|Initial Quote Punctuation|
|Pf|Final Quote Punctuation|
|Po|Other Punctuation|
|Cc|Control Character|
|Cf|Format Character|
|Cs|Surrogate|
|Co|Private Use|
|Cn|Unassigned|

---

## **4️⃣ Valores numéricos de caracteres**

- Obter **code point**: `ord()`
    
- Obter caractere a partir do code point: `chr()`
    

`print(ord("A"))      # 65 print(chr(65))       # 'A' print(ord("🐍"))     # 128013 print(chr(128013))   # '🐍'`

---

## **5️⃣ Verificando propriedades numéricas e digitáveis**

`print(unicodedata.numeric("Ⅷ"))  # 8 (número romano) print(unicodedata.decimal("7"))  # 7`

---

## **6️⃣ Manipulação de emojis**

- Emojis são caracteres Unicode (`So` = Symbol, Other)
    
- Você pode identificar e filtrar emojis usando categoria:
    

`texto = "Python 🐍 é incrível 🌍" emojis = [c for c in texto if unicodedata.category(c) == "So"] print(emojis)  # ['🐍', '🌍']`

- Ou normalizar antes de análise de texto para evitar problemas de comparação:
    

`texto = unicodedata.normalize('NFC', texto)`

---

## **7️⃣ Remover acentos de strings**

`import unicodedata  def remover_acentos(s):     s_nfd = unicodedata.normalize('NFD', s)     return ''.join(c for c in s_nfd if unicodedata.category(c) != 'Mn')  print(remover_acentos("café"))  # "cafe" print(remover_acentos("São Paulo"))  # "Sao Paulo"`

💡 Útil para **pré-processamento de dados em NLP**.

---

## **8️⃣ Converter para uppercase/lowercase com Unicode seguro**

- Para línguas com letras especiais (ex.: turco, alemão), Python nativo já respeita Unicode:
    

`print("straße".upper())  # 'STRASSE'`

---

## **9️⃣ Dicas e boas práticas**

1. Sempre **normalizar strings** (`NFC` ou `NFD`) antes de comparar ou armazenar.
    
2. Para **limpeza de dados**: remover acentos e filtrar símbolos usando `unicodedata.category()`.
    
3. Para **emojis ou símbolos**: usar `category == "So"`.
    
4. Para arquivos: sempre usar **UTF-8** (`encoding="utf-8"`).
    
5. Evite manipular strings Unicode como bytes; sempre converta explicitamente (`encode`/`decode`).