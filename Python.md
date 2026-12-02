[[Bibliotecas Python]]
[[Linguagem de Alto Nível]]
[[Strings em Python]]
[[Operadores Numéricos em Python]]
[[Operadores Relacionais e Lógicos em Python]]

🔹 Estrutura geral

- Indentação obrigatória: blocos de código são definidos pela indentação (espaços ou tabs, mas não misturar).  
      
    if True:  
        print("Indentado corretamente")
- Case sensitive: nomes diferentes para variavel, Variavel e VARIAVEL.
- Fim de instrução: não usa ; por padrão (pode, mas não é recomendado). Cada linha é uma instrução.
- Agrupamento: parênteses (), colchetes [] e chaves {} devem estar balanceados.

🔹 Nomes (identificadores)

- Podem conter letras (A–Z, a–z), dígitos (0–9) e _ (underscore).
- Não podem começar com número.
- Não podem conter espaços ou caracteres especiais (@, -, %, etc.).
- Não podem ser palavras reservadas (como if, for, class, def).

Exemplos válidos: idade, _contador, variavel2.

Exemplos inválidos: 2idade, nome-completo, class.

🔹 Declarações

- Atribuição: = é usado para atribuir valores.  
      
    x = 10  
    nome = "Ana"
- Múltiplas atribuições:  
      
    a, b = 1, 2

🔹 Comentários

- Uma linha: começa com #.
- Bloco de documentação (docstring): entre """ """ ou ''' '''.

🔹 Tipos de dados literais

- Strings: 'texto', "texto", '''texto''', """texto""".
- Números: int, float, complex.
- Booleanos: True, False.
- Nulo: None.
- Estruturas: [[listas]], [tuplas ()], [dicionários {}], [conjuntos {1, 2, 3}].

VER TAMBÉM [[Casting de Dados]]


🔹 Estruturas de controle

- [[Desvio condicional em Python]] if / elif / else:  
      
    if x > 0:  
        print("positivo")  
    elif x == 0:  
        print("zero")  
    else:  
        print("negativo")
- for / while:  
      
    for i in range(5):  
        print(i)  
      
    while x < 10:  
        x += 1

🔹 Funções e classes

- [[Formato de funções em python]]Função:  
      
    def soma(a, b):  
        return a + b
- Classe:  
      
    class Pessoa:  
        def __init__(self, nome):  
            self.nome = nome

🔹 Importação

- import modulo
- from modulo import funcao
# 📌 1. Tipo de linguagem
- **Interpretada** → o código Python é executado linha a linha pelo **interpretador** ([[CPython]], [[PyPy]], [[Jython]]`, `[[IronPython]]).
- **Alta abstração / alto nível** → sintaxe próxima da linguagem humana, abstraindo gerenciamento de memória e hardware.
- **Multiparadigma** → suporta:
    - **Imperativa / procedural**
    - **Orientada a objetos (OO)**
    - **Funcional** (funções de primeira classe, `map`, `filter`, `reduce`)
    - **Declarativa** (list comprehensions, expressões geradoras)
---
# 📌 2. [[Tipagem]]
- **Tipagem dinâmica** → o tipo das variáveis é inferido em tempo de execução.
- **Tipagem forte** → Python não realiza coerção automática de tipos incompatíveis (`'1' + 1` gera erro).
- **Suporte a anotações de tipo** → `x: int = 10`, útil para **tipagem estática com [[mypy]]**.
---
# 📌 3. [[Sintaxe]] e legibilidade

- Sintaxe **simples e clara**, inspirada em inglês natural.
    
- **Indentação obrigatória** → define blocos de código (`if`, `for`, `def`) sem uso de chaves.
    
- **Código expressivo** → menos linhas para realizar tarefas complexas (ex.: list comprehension, unpacking).
    

Exemplo de list comprehension:

`squares = [x**2 for x in range(10)]`

---

# 📌 4. Estruturas de dados nativas


Tipos de Dados Primi

### 1. **Tipos numéricos (numéricos primitivos)**

- **[[int]]** → números inteiros, ex.: `5`, `-42`, `1000`
	- Python 3 (atual)
		- O `int` **tem precisão arbitrária**, ou seja, ele cresce dinamicamente para armazenar valores grandes.
		- Não há limite de bits imposto pelo tipo em si — o limite prático é **a memória disponível** no computador.
		- Por exemplo:`a = 2**1000  # Isso funciona normalmente print(a)`
		- Aqui, `2**1000` precisa de mais de **1000 bits**, mas Python consegue armazenar sem problemas.
		######  Internamente
		- Python usa uma **representação baseada em "limbs"** (blocos de memória, geralmente 30 ou 31 bits cada, dependendo da plataforma).
		- O número de bits internos aumenta conforme o valor do `int` cresce.
		- Não há um "32 bits" ou "64 bits" fixos — só limites de memória do sistema. 
		-Resumindo

| Característica        | Observação                                                            |
| --------------------- | --------------------------------------------------------------------- |
| Tipo                  | `int`                                                                 |
| Número de bits        | Arbitrário, limitado apenas pela memória                              |
| Comparação com C/Java | Não tem overflow; suporta valores gigantes                            |
| Operações             | Todas as operações aritméticas são seguras, mesmo com números enormes |
    
- **[[float]]** → números de ponto flutuante (decimais), ex.: `3.14`, `-0.001`
	- No Python, o tipo **`float`** tem comportamento diferente do `int` — ele **não é de precisão arbitrária**, mas sim baseado em **ponto flutuante de 64 bits**, seguindo o padrão **IEEE 754 de dupla precisão**. Vou detalhar:
	- Estrutura do float (64 bits)

| Campo                          | Bits | Descrição                       |
| ------------------------------ | ---- | ------------------------------- |
| Sinal (`sign`)                 | 1    | 0 = positivo, 1 = negativo      |
| Expoente (`exponent`)          | 11   | Representa a potência de 2      |
| Mantissa / fração (`fraction`) | 52   | Representa a precisão do número |
	Total = 1 + 11 + 52 = **64 bits**
* Estrutura do float (64 bits)Características principais
	* Precisão: ~15–17 dígitos decimais significativos
	* Valor máximo: ~1.8 × 10³⁰⁸
	* Valor mínimo positivo: ~2.2 × 10⁻³⁰⁸
	* Subnormais / denormais: valores muito pequenos ainda podem ser representados, mas com precisão menor.
	* Observações
		* Ao contrário do `int`, o `float` **tem tamanho fixo** (64 bits) e **pode ter erro de arredondamento** em operações aritméticas. Se precisar de mais precisão (arbitrária) em Python, use decimal.Decimal ou fractions.Fraction.
    
- **[[complex]]** → números complexos, ex.: `2 + 3j`
	- complex tem parte real e imaginária, cada parte deriva de float de 64 bits (ponto flutuante de dupla precisão, IEEE 754), logo ocuparia 128 bits(16bytes) só de "tamanho puro", porém é um objeto python com cabeçalho (overhead) ocupa ~32bytes  em CPython.
- **[[bool]]** → booleanos (True/False), ex.: `True`, `False`
	- bool deriva do int 0(False) ou 1(True) conceitualmente, um booleano **precisaria de apenas 1 bit** para armazenar dois estados (`0` ou `1`), mas:
		- No Python, cada objeto é **um objeto completo na memória**, com cabeçalho de objeto e referências.
		- Portanto, na prática, um `bool` ocupa **bem mais que 1 bit**, tipicamente **28 bytes** em Python 3.11 no CPython, pois armazena informações do objeto (tipo, referência, contagem de referência etc.).
		- Se você precisa de armazenamento realmente compacto de booleanos (1 bit por valor), use **arrays de bits**, por exemplo:
    
		    - `bitarray` (biblioteca externa)
        
		    - `numpy.bool_` dentro de arrays (`numpy` armazena booleanos em 1 byte cada)
        
		    - Pacotes específicos para compressão ou manipulação de bits.
    

---

### 2. **Tipos de sequência (sequence types)**

Sequências são estruturas que armazenam **coleções ordenadas** de elementos.

- **[[str()]]** → string de caracteres (imutável), ex.: `"Python"`
    
- **[[list()]]** → [[lista]] (mutável), ex.: `[1, 2, 3]`
    
- **[[tuple]]** → [[tuple()]] (imutável), ex.: `(1, 2, 3)`
    
- **[[range()]]** → sequência numérica iterável, ex.: `range(0, 10)`
    
Na verdade, **`str` é as duas coisas ao mesmo tempo** (tipo de dado e tipo de sequencia), dependendo do contexto em que falamos:

1. **Tipo de dado primitivo**:
    
    - Em Python, `str` é um tipo de dado nativo. Ou seja, qualquer valor como `"Python"` ou `'abc'` é **do tipo `str`**.
        
    - Isso é semelhante a `int` ou `float`.
        
2. **Tipo de sequência**:
    
    - `str` também se enquadra na categoria de **sequências**, porque é **uma coleção ordenada de caracteres** e suporta operações típicas de sequência, como:
        
        `s = "Python" print(s[0])  # 'P' print(s[1:4])  # 'yth' print(len(s))  # 6`
        
    - Porém, **é imutável**, então você não pode alterar um caractere individual diretamente (`s[0] = "p"` daria erro).
        

✅ Então, tecnicamente:

- `str` é um **tipo de dado nativo primitivo**.
    
- Mas dentro das categorias de tipos, ela é classificada como **sequência imutável**.
---

### 3. **Tipos de mapeamento**

- **[[dict()]]** → dicionário (mutável, chave → valor), ex.: `{"nome": "Ijon", "idade": 42}`
    

---

### 4. **Tipos de conjunto (set types)**

- **set** → conjunto não ordenado, mutável, sem elementos duplicados, ex.: `{1, 2, 3}`
    
- **frozenset** → conjunto imutável, ex.: `frozenset([1, 2, 3])`
    

---

### 5. **Tipos binários**

- **bytes** → sequência imutável de bytes, ex.: `b"hello"`
    
- **bytearray** → sequência mutável de bytes, ex.: `bytearray(b"hello")`
    
- **memoryview** → visualização de bytes de outro objeto (evita cópia), ex.: `memoryview(b"hello")`
    

---

### 6. **Tipos especiais**

- **NoneType** → Tipo Nulo,  tipo do valor `None`, usado para representar ausência de valor
    

---

💡 **Resumo categorizado**:

| Categoria  | Tipos nativos                | Mutabilidade                                  |
| ---------- | ---------------------------- | --------------------------------------------- |
| Numéricos  | int, float, complex, bool    | imutáveis                                     |
| Sequência  | str, list, tuple, range      | str/tuple/range imutáveis; list mutável       |
| Mapeamento | dict                         | mutável                                       |
| Conjuntos  | set, frozenset               | set mutável, frozenset imutável               |
| Binários   | bytes, bytearray, memoryview | bytes imutável, bytearray/memoryview mutáveis |
| Especial   | NoneType                     | imutável                                      |
        
- **Manipulação avançada**:
    
    - **Slicing** → `lista[1:5:2]`
        
    - **Iteradores e geradores** → economizam memória (`yield`).
        
    - **Comprehensions** → listas, sets, dicts, expressões geradoras.
        

---

# 📌 5. Orientação a objetos

- **Classes e objetos** → suporta encapsulamento, herança, polimorfismo.
    
- **Métodos especiais / dunder methods** → `__init__`, `__str__`, `__add__`.
    
- **Classes abstratas** → via módulo `abc`.
    
- **Decorators e propriedades** → permitem comportamento dinâmico de atributos e métodos.
    

---

# 📌 6. Funções e programação funcional

- **Funções de primeira classe** → podem ser atribuídas, passadas como parâmetro e retornadas.
    
- **Funções lambda** → expressões anônimas curtas.
    
- **Map, Filter, Reduce** → para manipulação de coleções.
    
- **Decorators** → funções que modificam outras funções.
    
- **Closures** → funções que “lembram” do escopo externo.
    

---

# 📌 7. Gerenciamento de memória

- **Coleta de lixo automática** → Python gerencia memória dinamicamente.
    
- **Referência e contagem de objetos** → implementada no CPython.
    
- **Gerenciamento de memória para objetos mutáveis/imutáveis**.
    

---

# 📌 8. Bibliotecas e modularidade

- **Standard Library (batteries included)** → módulos nativos como:
    
    - [[os]], [[sys]], `math`, `datetime`, `re`, `json`, `sqlite3`.
        
- **Gerenciamento de pacotes** → `pip`, `venv`, `conda`.
    
- **Modularidade** → criação de módulos (`.py`) e pacotes (`__init__.py`).
    

---

# 📌 9. Tipos de execução

- **Interpretado / bytecode** → código `.py` é compilado em **bytecode `.pyc`** pelo interpretador.
    
- **Cross-platform** → Python roda em Windows, Linux, macOS, Android e outros.
    
- **Multiplataforma** → scripts funcionam sem alterações significativas.
    

---

# 📌 10. Tratamento de erros

- **Exceções** → `try/except/finally/else` para controle de fluxo.
    
- Hierarquia de exceções personalizável.
    
- Permite **propagação e criação de exceções customizadas**.
    

Exemplo:

`try:     x = int("abc") except ValueError as e:     print("Erro:", e)`

---

# 📌 11. Concorrência e paralelismo

- **Threading** → multithreading (com limitações pelo GIL).
    
- **Multiprocessing** → multiprocessamento real, contornando o GIL.
    
- **Asyncio** → programação assíncrona, coroutines.
    
- **Suporte a bibliotecas externas** → Celery, Dask, PySpark.
    

---

# 📌 12. Integração com outros sistemas

- **Chamada de código C/C++** → via `ctypes`, `cffi` ou extensões nativas.
    
- **Integração com Java** → via `Jython`.
    
- **Integração com .NET** → via `IronPython`.
    
- **Suporte a bancos de dados** → SQL (sqlite3, SQLAlchemy), NoSQL (MongoDB).
    

---

# 📌 13. Ferramentas de desenvolvimento

- **Depuração** → `pdb` nativo ou IDEs (PyCharm, VS Code).
    
- **Testes** → `unittest`, `pytest`, `doctest`.
    
- **Linting e estilo** → `flake8`, `pylint`, `black`.
    
- **Virtualização** → ambientes virtuais isolados (`venv`, `virtualenv`).
    

---

# 📌 14. Características avançadas

- **Metaprogramação** → manipulação de classes e objetos dinamicamente (`type`, `metaclass`).
    
- **Introspecção** → `dir()`, `type()`, `help()`.
    
- **Decorators de classe e função** → para comportamento dinâmico.
    
- **Geradores e iteradores** → programação eficiente em memória.
    
- **Expressões geradoras** → processamento lazy de grandes datasets.
    
- **Suporte a tipagem opcional** → anotações e `mypy` para verificação estática.
    

---

# 📌 Resumo como especialista

Python é uma **linguagem de alto nível, interpretada, multiparadigma, de tipagem dinâmica e forte**, com **alta produtividade e legibilidade**, projetada para **desenvolvimento rápido de software, análise de dados, web, automação e ciência de dados**.  
Ela oferece **modularidade, abstração, interoperabilidade e um ecossistema enorme**, tornando-se ideal para **ADS, ciência de dados e engenharia de software moderna**.

----
# 🔹 Características das variáveis em Python

### 1. **Tipagem Dinâmica**

- O tipo da variável é **determinado em tempo de execução**.
    
- Você pode mudar o tipo da variável livremente:
    

`x = 5       # int x = "texto" # agora x é str`

---

### 2. **Fortemente tipada**

- Python não permite misturar tipos incompatíveis sem conversão explícita:
    

`x = 5 y = "10" z = x + y  # ❌ TypeError`

- Para funcionar:
    

`z = x + int(y)  # ✅ z = 15`

---

### 3. **Referência a objetos**

- Variáveis **não armazenam o valor diretamente**, mas **referenciam objetos**.
    
- Exemplo:
    

`a = [1, 2, 3] b = a       # b referencia o mesmo objeto que a b.append(4) print(a)    # [1, 2, 3, 4], ambos apontam para o mesmo objeto`

---

### 4. **Regras de nomes (identificadores) de variáveis**

<span style="background:#d3f8b6">-</span> Podem conter letras, números e `_`
<span style="background:#ff4d4f">-</span> Não podem começar com número
<span style="background:#ff4d4f">-</span> Não podem ser palavras reservadas (`for`, `if`, `class`, etc.)
<span style="background:#fff88f">- </span>Case-sensitive: `x` e `X` são variáveis diferentes

Declarações

- Atribuição: = é usado para atribuir valores.  
      
    x = 10  
    nome = "Ana"
- Múltiplas atribuições:  
      
    a, b = 1, 2


---

### 5. **Boas práticas**

- Nomes descritivos e legíveis: `salario`, `total_vendas`
    
- Snake_case para variáveis comuns: `media_idade`
    
- Constantes em maiúsculas: `PI = 3.1415`
    

---

### 6. **Tipos comuns atribuídos a variáveis**

|Tipo|Exemplo|Descrição|
|---|---|---|
|int|x = 10|Número inteiro|
|float|y = 3.14|Número decimal|
|complex|z = 2+3j|Número complexo|
|str|nome = "Python"|Sequência de caracteres|
|bool|ativo = True|Verdadeiro ou Falso|
|list|lista = [1,2,3]|Sequência mutável de elementos|
|tuple|tupla = (1,2,3)|Sequência imutável de elementos|
|dict|d = {"chave": 1}|Mapeamento chave → valor|
|set|s = {1,2,3}|Conjunto de elementos únicos|

---

### 7. **Variáveis globais e locais**

- **Local:** definidas dentro de funções, acessíveis só dentro dela
    
- **Global:** definidas fora de funções, acessíveis em todo o módulo
    

`x = 10  # global  def func():     y = 5  # local     print(x, y)  func()  # imprime 10 5 print(y)  # ❌ NameError`

---

✅ **Resumo como especialista**

- Variáveis em Python são **referências a objetos**, com **tipagem dinâmica e forte**.
    
- Não precisam de declaração de tipo, mas respeitam o tipo do objeto.
    
- Elas podem ser globais ou locais, e os nomes seguem regras de sintaxe e boas práticas.

---
### Entrada de Dados

Função [[Input]]





### Por que Python se destaca?

Python é frequentemente chamada de "linguagem de alto nível", o que significa que ela foi projetada para ser lida e escrita por humanos. Sua sintaxe é muito parecida com a língua inglesa, o que a torna ideal para iniciantes. Ao contrário de linguagens como C++ ou Java, que exigem mais código para tarefas simples, Python permite que você faça mais com menos. Isso acelera o desenvolvimento e facilita a manutenção do código.

Outro ponto forte é sua enorme e ativa comunidade. Se você tiver uma dúvida, é quase certo que alguém já a teve e a solução já está disponível na internet. Além disso, a linguagem conta com uma vasta biblioteca de módulos e frameworks, que são como "pacotes de ferramentas" prontos para uso. Isso significa que você não precisa reinventar a roda para construir, por exemplo, um site, uma aplicação de análise de dados ou até mesmo um jogo.

### Onde Python é usado?

A versatilidade do Python é uma de suas maiores vantagens. Ele é usado em diversas áreas da tecnologia, como:

- **[[Desenvolvimento Web]]:** Com [[Framework]]como **[[Django]]** e **[[Flask]]**, você pode construir sites e aplicações web robustas e escaláveis.
    
- **[[Análise de Dados]] e [[Ciência de Dados]]:** Python é a linguagem padrão nesse campo, com [[Biblioteca]] como **[[Pandas]]**, **[[NumPy]]** e **[[Matplotlib]]** que permitem manipular, analisar e visualizar grandes volumes de dados de forma eficiente.
    
- **[[Inteligência Artificial]] e [[Machine Learning]]:** Frameworks como **[[TensorFlow]]** e **[[PyTorch]]** são baseados em Python, tornando-o a escolha principal para criar modelos de aprendizado de máquina e redes neurais.
    
- **[[Automação]] e [[DevOps]]:** Scripts em Python são usados para automatizar tarefas repetitivas, gerenciar servidores e configurar ambientes de desenvolvimento.
    
- **[[Desenvolvimento de Jogos]]:** Embora não seja a primeira opção, é possível criar jogos com bibliotecas como **[[Pygame]]**.
    
- **Internet das Coisas ([[IoT]]):** Python pode ser executado em dispositivos pequenos, o que o torna útil para projetos de IoT.

###  Python é Multiplataforma? 

O **Python** é uma linguagem de programação multiplataforma, o que significa que ele foi projetado para ser executado e ter um desempenho consistente em praticamente qualquer sistema operacional. Não há um "melhor" sistema operacional para o Python de forma absoluta, pois a escolha ideal depende muito do seu projeto e do seu fluxo de trabalho. No entanto, podemos analisar as vantagens de cada um:

---

### [[macOS]] e [[Linux]] (sistemas baseados em [[UNIX]])

Em ambientes de desenvolvimento profissional e acadêmico, o Linux e o macOS são frequentemente as escolhas preferidas para programadores Python. As razões principais são:

- **Ambiente Nativo:** Esses sistemas já vêm com o Python pré-instalado (embora seja sempre bom instalar a versão mais recente para o desenvolvimento). Além disso, eles possuem um terminal (linha de comando) poderoso e integrado, que facilita a instalação de pacotes, a automação de tarefas e a gerência de ambientes virtuais.
    
- **Compatibilidade com Ferramentas de Desenvolvimento:** Muitas ferramentas e bibliotecas usadas em desenvolvimento web, ciência de dados e DevOps foram criadas para rodar de forma nativa e eficiente em ambientes UNIX. Isso torna a configuração do ambiente de desenvolvimento mais rápida e com menos chances de erros.
    
- **Comunidade e Padrão:** Grande parte da comunidade de desenvolvedores Python utiliza Linux ou macOS, o que significa que a maioria dos tutoriais, documentações e exemplos de código assumem que você está usando um ambiente baseado em UNIX.
    

---

### Windows

O Windows também é uma excelente plataforma para aprender e usar Python, especialmente para iniciantes ou para quem já está acostumado com o sistema.

- **Facilidade de Uso:** A interface gráfica do Windows é muito familiar para a maioria dos usuários, o que pode facilitar a navegação e a gerência de arquivos. O instalador do Python para Windows é robusto e simples de usar.
    
- **Ferramentas de Desenvolvimento:** A Microsoft tem investido bastante para melhorar a experiência do desenvolvedor Python no Windows. O **[[WSL]] (Windows Subsystem for Linux)** é uma ferramenta fantástica que permite rodar um ambiente Linux completo e integrado dentro do Windows. Isso oferece o melhor dos dois mundos: a familiaridade do Windows e o poder e compatibilidade de um ambiente Linux para o desenvolvimento.
    
- **Compatibilidade de Software:** Se seu projeto precisa interagir com software que só roda no Windows, como certas aplicações de escritório ou bibliotecas de terceiros, usar o Python diretamente no Windows pode simplificar as coisas.
    

---

### Conclusão

Para um estudante de Análise e Desenvolvimento de Sistemas (ADS), a melhor abordagem é escolher o sistema operacional com o qual você se sente mais confortável.

- Se você já usa **Windows**, não se preocupe, ele é perfeitamente capaz de lidar com a maioria dos projetos em Python. Considere usar o **WSL** para aproveitar as vantagens de um ambiente Linux.
    
- Se você tem a opção de escolher e planeja se aprofundar em áreas como DevOps, ciência de dados ou desenvolvimento web, aprender a usar **Linux** (ou macOS) pode ser uma vantagem a longo prazo.
    

Resumindo: o **Python roda bem em todos os sistemas**, mas o **Linux e o macOS** oferecem um ambiente nativo mais alinhado com as ferramentas e a cultura de desenvolvimento da comunidade Python.

___
### [[IDE]] do Python

# 🖥️ IDEs completas (Integrated Development Environment)

Essas são plataformas completas, com **editor, debugger, gerenciador de pacotes e integração com Git**:

1. **[[PyCharm]]** (JetBrains) – a mais famosa para desenvolvimento profissional.
    
    - Versão **Community**: gratuita.
        
    - Versão **Professional**: paga, com suporte a web frameworks (Django, Flask).
        
2. **[[Spyder]]** – voltada para **ciência de dados e análise científica** (integrada com NumPy, pandas, matplotlib).
    
3. **[[Thonny]]** – ótima para **iniciantes**. Interface simples e debugger visual.
    
4. **[[Wing]] IDE** – poderosa para **desenvolvimento avançado e debugging**.
    
5. **[[Eric Python]] IDE** – baseada em PyQt, completa para aplicações complexas.
    
6. **[[Komodo]] IDE** – suporta Python e várias outras linguagens, com recursos profissionais.
    
7. **[[PyDev]]** (plugin do Eclipse) – transforma o Eclipse em IDE Python completa.
    

---

# 💻 Editores de texto com suporte a Python (IDE leve ou configurável)

Estes são **editores com plugins ou integração**, podendo se tornar quase uma IDE:

1. **[[Visual Studio Code]] (VS Code)** – muito popular, extensível, gratuito.
    
    - Extensão Python oficial: linting, debugging, Jupyter notebooks.
        
2. **[[Sublime Text]]** – editor leve com suporte a Python via pacotes (Anaconda, LSP).
    
3. **[[Atom]]** – editor open-source, extensível para Python.
    
4. **[[Vim]] / [[Neovim]]** – poderosos editores de terminal, configuráveis para Python.
    
5. **[[Emacs]]** – editor altamente customizável, com integração Python (Elpy).
    

---

# 📊 IDEs para ciência de dados / notebooks interativos

1. **[[Jupyter Notebook]]** – notebooks interativos, ideal para aprendizado e análise de dados.
    
2. **[[JupyterLab]]** – evolução do Jupyter, mais recursos de organização.
    
3. **[[Google Colab]]** – baseado na nuvem, não precisa instalar nada, ótimo para GPU/TPU.
    
4. **[[Zeppelin Notebook]]** – notebooks para big data e Spark.
    
5. **[[Orange]]** – ambiente visual para análise de dados e machine learning.
    

---

# 🔹 Outras opções

- **[[Anaconda Navigator]]** → interface para gerenciar Python, pacotes e IDEs (Spyder, Jupyter).
    
- **[[IDLE]]** → IDE oficial que acompanha a instalação padrão do Python, básica e leve.
    

---

# ✅ Resumo

- **Profissional** → PyCharm, Wing, Komodo.
    
- **Ciência de dados** → Spyder, Jupyter, Colab.
    
- **Iniciantes** → Thonny, IDLE.
    
- **Leves / configuráveis** → VS Code, Sublime, Atom, Vim, Emacs.
___

### Variáveis

