# 🔹 O que é Jython?

- **Jython** é uma **implementação da linguagem [[Python]] escrita em [[Java]]**, criada para rodar na **Java Virtual Machine (JVM)**.
    
- Anteriormente era chamado **JPython**, mas o nome oficial hoje é Jython.
    
- Permite **integrar código Python com Java de forma nativa**, podendo acessar classes Java diretamente.
    

---

# 🔹 Como funciona

1. **Código-fonte Python (`.py`)** → você escreve normalmente em Python.
    
2. **Compilação para bytecode Java (`.class`)** → o interpretador Jython compila seu código Python para [[bytecode]] JVM.
    
3. **Execução na JVM** → o bytecode é executado pela **máquina virtual Java**, podendo interagir com qualquer biblioteca Java.
    

---

# 🔹 Características técnicas

✅ **Compatibilidade Python**

- Suporta a maior parte da linguagem Python (mais próxima do Python 2.7 atualmente; Python 3.x ainda limitado em algumas versões).
    

✅ **Integração com Java**

- Pode usar **classes, métodos e interfaces Java diretamente no Python**:
    

`from java.util import ArrayList  lista = ArrayList() lista.add("Olá") lista.add("Jython") print(lista)`

✅ **Compilação para JVM**

- Seu código Python vira **bytecode JVM**, não bytecode CPython.
    
- Isso permite rodar Python em qualquer plataforma que suporte **Java**.
    

✅ **Tipagem**

- Dinâmica, igual ao Python.
    
- Mas roda sobre a JVM, então pode interoperar com tipos Java.
    

✅ **Performance**

- Pode ser mais rápida que CPython para operações que usam bibliotecas Java otimizadas.
    
- Geralmente mais lenta que Java puro para operações puramente numéricas.
    

✅ **Portabilidade**

- Como depende da JVM, roda em qualquer sistema com Java instalado (Windows, Linux, macOS).
    

---

# 🔹 Diferenças Jython vs CPython vs PyPy

|Aspecto|CPython|PyPy|Jython|
|---|---|---|---|
|Implementação|C|RPython|Java|
|Bytecode|CPython (.pyc)|PyPy bytecode|Java bytecode (.class)|
|Performance|Interpretação|JIT Compilation|Depende da JVM|
|Compatibilidade|Total com módulos Python|Parcial com extensões C|Parcial (Python 2.7 + Java)|
|Integração|C / libs Python|C / libs Python|Java nativo|
|Portabilidade|Multiplataforma|Multiplataforma|Multiplataforma (JVM)|
|Uso típico|Scripts, ciência de dados, web|Performance, JIT, loops intensivos|Integração Python + Java, enterprise|

---

# 🔹 Vantagens do Jython

- **Integração nativa com Java** → ideal para sistemas corporativos, enterprise e Android (em versões limitadas).
    
- **Portabilidade JVM** → roda em qualquer lugar com Java instalado.
    
- **Acesso a bibliotecas Java** → toda API Java disponível para Python.
    
- **Mantém sintaxe Python** → produtividade do Python combinada com o ecossistema Java.
    

---

# 🔹 Desvantagens do Jython

- **Compatibilidade limitada com Python 3.x** → a maioria das versões ainda suporta Python 2.7.
    
- **Performance variável** → mais lenta que código Java puro para cálculos intensivos.
    
- **Módulos C não funcionam** → bibliotecas como NumPy ou Pandas dependentes de CPython não rodam nativamente.
    

---

# 🔹 Casos de uso típicos

- Sistemas corporativos que precisam usar **bibliotecas Java existentes**.
    
- Integração de scripts Python em **aplicações Java**.
    
- Ferramentas ou frameworks **que combinam Python e Java**.
    
- Ensino e prototipagem rápida em ambientes que já usam Java.
    

---

✅ **Resumo como especialista:**  
O **Jython** é a ponte entre **Python e Java**: permite escrever em Python enquanto roda na **JVM**, acessando todas as bibliotecas Java. Ele é ideal para **integração corporativa** e ambientes enterprise, mas não serve para bibliotecas Python dependentes de C, nem está atualizado para Python 3 completo.