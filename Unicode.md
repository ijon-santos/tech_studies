# **1️⃣ O que é Unicode**

- **Unicode** é um **padrão universal para representação de caracteres**, que permite codificar **todas as línguas do mundo**, símbolos matemáticos, emojis, ícones, scripts históricos etc.
    
- Cada caractere tem um **código único**, chamado **code point**.
    

Exemplo:

`A → U+0041 € → U+20AC 😊 → U+1F60A 汉 → U+6C49`

---

# **2️⃣ Diferente de ASCII**

- **ASCII**: 7 bits → 128 caracteres (A-Z, a-z, números, sinais).
    
- **Unicode**: até mais de 1 milhão de code points (planejado), incluindo todos os símbolos.
    
- Unicode é **compatível com ASCII** para os 128 primeiros caracteres.
    

---

# **3️⃣ Codificação e Decodificação**

### a) Conceitos

|Termo|Significado|
|---|---|
|**Code point**|Valor numérico único para cada caractere (ex.: U+0041)|
|**Encoding (codificação)**|Transformar caractere em bytes para armazenar ou transmitir (ex.: UTF-8, UTF-16)|
|**Decoding (decodificação)**|Transformar bytes de volta em caracteres legíveis|

### b) Exemplos de encoding

- UTF-8: variável, 1–4 bytes por caractere, compatível com ASCII, padrão na web
    
- UTF-16: 2 ou 4 bytes por caractere
    
- UTF-32: 4 bytes fixos por caractere
    

---

# **4️⃣ Unicode em Python**

Em Python 3:

- **Strings (`str`) são Unicode por padrão**.
    
- **Bytes (`bytes`) representam dados binários** (necessitam encoding/decoding).
    

`# string Unicode s = "Python 🐍" print(s)           # Python 🐍 print(len(s))      # número de caracteres → 8 (Python conta code points)  # convertendo para bytes (UTF-8) b = s.encode("utf-8") print(b)           # b'Python \xf0\x9f\x90\x8d'  # convertendo de bytes para string s2 = b.decode("utf-8") print(s2)          # Python 🐍`

---

# **5️⃣ Trabalhando com code points**

- **Obter código Unicode de um caractere:** `ord()`
    
- **Obter caractere a partir de código:** `chr()`
    

`print(ord("A"))   # 65 print(chr(65))    # 'A'  print(ord("🐍"))  # 128013 (U+1F40D) print(chr(128013))# '🐍'`

---

# **6️⃣ Strings Unicode e bytes em Python**

- Python diferencia **`str`** (Unicode) e **`bytes`** (sequência de bytes).
    
- Para **salvar em arquivos** ou **transferir dados**, sempre use `.encode()` e `.decode()`:
    

`# salvar string em arquivo UTF-8 with open("texto.txt", "w", encoding="utf-8") as f:     f.write("Olá, Unicode 🌍")  # ler de arquivo UTF-8 with open("texto.txt", "r", encoding="utf-8") as f:     conteudo = f.read()     print(conteudo)`

---

# **7️⃣ Unicode em expressões regulares**

- Expressões regulares (`re`) suportam Unicode nativamente.
    
- Você pode usar categorias Unicode:
    

`import re  texto = "Café, piñata, 北京"  # encontrar letras Unicode letras = re.findall(r"\w+", texto, flags=re.UNICODE) print(letras)  # ['Café', 'piñata', '北京']`

---

# **8️⃣ Problemas comuns e armadilhas**

1. **Encoding mismatch:** ler arquivo UTF-8 como Latin1 → caracteres estranhos.
    
2. **Bytes vs Strings:** concatenar `bytes + str` → TypeError.
    
3. **Emojis e caracteres fora do BMP (Basic Multilingual Plane)** podem contar como **2 unidades em UTF-16**, mas Python `str` conta corretamente.
    

---

# **9️⃣ Aplicações práticas**

- **Ciência de Dados:** limpeza de texto (`str.normalize()`, `unicodedata`)
    
- **Web scraping:** converter páginas com diferentes encodings
    
- **NLP:** tokenização e análise de textos internacionais
    
- **Emojis:** análise de sentimentos, contagem de símbolos
    

Exemplo de normalização:

`import unicodedata  s = "café" s_nfkd = unicodedata.normalize('NFKD', s) print(s_nfkd)          # 'café' (o 'é' separado em 'e' + acento) print(len(s_nfkd))     # 4 + 1 (acento separado)`

---

# **🔟 Boas práticas com Unicode em [[Python]]**

1. Sempre **defina encoding explícito** ao ler/escrever arquivos (`encoding="utf-8"`).
    
2. Use **strings `str` nativas** em Python 3 (Unicode).
    
3. Converta para **bytes** somente quando precisar transmitir ou armazenar.
    
4. Use **`unicodedata.normalize()`** para evitar problemas com acentos e combinações.
    
5. Teste scripts com textos **multilíngues e emojis** para validar compatibilidade.