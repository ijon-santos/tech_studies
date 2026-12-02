Os **laços de repetição (loops)** são um dos pilares da programação. Em Python, eles não servem apenas para "repetir código"; eles representam uma filosofia da linguagem: **iterar sobre objetos iteráveis**. Entender isso diferencia um programador iniciante de alguém que domina Python.

---

# 1. O que é um laço de repetição?

Um laço executa um bloco de código diversas vezes.

Existem dois tipos principais em Python:

- `for`
- `while`

Apesar de parecerem equivalentes, eles têm propósitos diferentes.

---

# 2. A filosofia do Python

Em muitas linguagens, o `for` significa:

> "Repita de 0 até N."

Em Python, significa:

> **"Percorra cada elemento de um iterável."**

Isso é extremamente importante.

Por isso você quase nunca escreve:

```
for i = 0; i < n; i++
```

Como faria em C, Java ou JavaScript.

Você escreve:

```
for fruta in frutas:    print(fruta)
```

O Python prefere trabalhar diretamente com os objetos.

Essa filosofia torna o código mais legível.

---

# 3. O que é um iterável?

Antes de entender loops profundamente, é obrigatório entender iteráveis.

<span style="background:#fff88f">Um objeto é iterável quando pode fornecer seus elementos um a um.</span>

Exemplos:

```
listatuplastringsetdictrangearquivogenerator
```

Todos são iteráveis.

Exemplo:

```
for letra in "Python":    print(letra)
```

Saída

```
Python
```

---

# 4. Como o for funciona internamente

Quando você escreve

```
for x in lista:    print(x)
```

O Python faz algo parecido com:

```
iterador = iter(lista)while True:    try:        x = next(iterador)    except StopIteration:        break    print(x)
```

Este é um dos conceitos mais importantes da linguagem.

O `for` é apenas uma interface elegante sobre:

- `iter()`
- `next()`
- `StopIteration`

---

# 5. [[O protocolo de iteração]]

Todo iterável implementa

```
__iter__()
```

Todo iterador implementa

```
__next__()
```

Fluxo:

```
for↓iter(objeto)↓__iter__()↓iterador↓next()↓__next__()↓valor↓StopIteration↓fim do loop
```

Esse mecanismo é a base de praticamente todo processamento sequencial em Python.

---

# 6. O laço for

Sintaxe

```
for variável in iterável:    bloco
```

Exemplo

```
nomes = ["Ana", "João", "Pedro"]for nome in nomes:    print(nome)
```

---

# 7. Percorrendo listas

```
numeros = [10,20,30]for numero in numeros:    print(numero)
```

---

# 8. Percorrendo tuplas

```
coordenadas = (10,20)for valor in coordenadas:    print(valor)
```

---

# 9. Percorrendo strings

```
for caractere in "Python":    print(caractere)
```

---

# 10. Percorrendo dicionários

Por padrão:

```
dados = {    "nome":"Ana",    "idade":20}for chave in dados:    print(chave)
```

Resultado

```
nomeidade
```

Valores

```
for valor in dados.values():    print(valor)
```

Itens

```
for chave, valor in dados.items():    print(chave, valor)
```

---

# 11. Percorrendo sets

```
cores = {"azul","verde","vermelho"}for cor in cores:    print(cor)
```

A ordem não é garantida.

---

# 12. O range()

Embora seja muito usado com `for`, `range` **não é um laço**, mas um **iterável** que produz uma sequência de inteiros sob demanda.

```
for i in range(5):    print(i)
```

Resultado

```
01234
```

Também pode ser usado com início, fim e passo:

```
for i in range(2, 10, 2):    print(i)
```

---

# 13. enumerate()

Quando você precisa do índice e do valor.

Errado:

```
for i in range(len(lista)):    print(i, lista[i])
```

Pythonico:

```
for indice, valor in enumerate(lista):    print(indice, valor)
```

Começando em 1:

```
for indice, valor in enumerate(lista, start=1):    print(indice, valor)
```

---

# 14. zip()

Percorre várias coleções simultaneamente.

```
nomes = ["Ana","João"]idades = [20,30]for nome, idade in zip(nomes, idades):    print(nome, idade)
```

---

# 15. reversed()

Percorre ao contrário.

```
for numero in reversed(lista):    print(numero)
```

---

# 16. sorted()

Percorre ordenado.

```
for numero in sorted(lista):    print(numero)
```

---

# 17. break

Interrompe completamente o loop.

```
for i in range(10):    if i == 5:        break    print(i)
```

Resultado

```
01234
```

---

# 18. continue

Pula apenas a iteração atual.

```
for i in range(5):    if i == 2:        continue    print(i)
```

Resultado

```
0134
```

---

# 19. pass

Não faz nada.

Serve apenas como marcador.

```
for i in range(10):    pass
```

---

# 20. else em loops (Hard Topic)

Pouquíssimas pessoas entendem corretamente o `else` em laços.

O `else` é executado **somente se o laço terminar normalmente**, isto é, **sem encontrar um `break`**.

```
for i in range(5):    print(i)else:    print("Terminou normalmente.")
```

Agora:

```
for i in range(5):    if i == 3:        breakelse:    print("Nunca será executado.")
```

Uma aplicação clássica é busca:

```
nomes = ["Ana", "João", "Maria"]for nome in nomes:    if nome == "Carlos":        print("Encontrado")        breakelse:    print("Não encontrado")
```

---

# 21. while

Executa enquanto a condição for verdadeira.

```
contador = 0while contador < 5:    print(contador)    contador += 1
```

---

# 22. while infinito

```
while True:    comando = input("> ")    if comando == "sair":        break
```

Muito usado em:

- menus;
- servidores;
- jogos;
- processamento contínuo.

---

# 23. Loops aninhados

```
for linha in range(3):    for coluna in range(3):        print(linha, coluna)
```

Complexidade:

```
O(n²)
```

Três loops:

```
O(n³)
```

---

# 24. Compreensões (List Comprehensions)

Muitas vezes substituem um `for`.

```
quadrados = [x**2 for x in range(10)]
```

Com condição:

```
pares = [x for x in range(20) if x % 2 == 0]
```

Também existem:

- `set comprehension`;
- `dict comprehension`;
- `generator expression`.

---

# 25. Armadilhas (Hard Topics)

### Modificar uma lista enquanto a percorre

Evite:

```
numeros = [1, 2, 3, 4]for n in numeros:    if n % 2 == 0:        numeros.remove(n)
```

A remoção altera os índices durante a iteração, podendo fazer elementos serem ignorados.

Prefira criar uma nova lista:

```
numeros = [n for n in numeros if n % 2 != 0]
```

---

### Alterar um dicionário durante a iteração

```
for chave in dados:    del dados[chave]
```

Isso gera erro porque o tamanho do dicionário muda durante a iteração.

Itere sobre uma cópia, por exemplo:

```
for chave in list(dados):    del dados[chave]
```

---

### Variável do loop continua existindo

Em Python, a variável usada no `for` permanece disponível após o término do laço:

```
for i in range(3):    passprint(i)
```

Resultado:

```
2
```

Isso é diferente de linguagens como C# ou Java, onde a variável costuma ficar restrita ao escopo do laço.

---

### `range` é "preguiçoso" (lazy)

`range(1_000_000)` não cria uma lista com um milhão de elementos. Ele apenas representa a sequência e calcula cada valor quando necessário, economizando memória.

---

### Iteradores são consumíveis

Um iterador não "reinicia" automaticamente:

```
it = iter([1, 2, 3])print(next(it))  # 1print(next(it))  # 2for x in it:    print(x)     # imprime apenas 3
```

Após ser consumido, é necessário criar um novo iterador.

---

### `for` e `while` têm papéis diferentes

Uma boa regra prática é:

- Use **`for`** quando souber **sobre o que deseja iterar** (lista, arquivo, string, `range`, etc.).
- Use **`while`** quando a repetição depender de **uma condição que pode mudar durante a execução**.

Exemplos típicos de `while`:

- esperar uma resposta válida do usuário;
- processar dados até o fim de uma conexão;
- executar um servidor ou um jogo em tempo real;
- repetir até que um algoritmo converja.

---

# Resumo conceitual

- **`for`** percorre iteráveis usando o protocolo de iteração (`iter()` e `next()`).
- **`while`** repete enquanto uma condição lógica permanecer verdadeira.
- **`break`** encerra imediatamente o laço.
- **`continue`** pula apenas a iteração atual.
- **`pass`** é um marcador que não executa nenhuma ação.
- **`else`** em um laço é executado apenas quando o laço termina sem `break`.
- Recursos como `enumerate()`, `zip()`, `reversed()`, `sorted()` e compreensões tornam o código mais idiomático e eficiente.

Dominar esses conceitos — especialmente o **protocolo de iteração**, a distinção entre **iteráveis e iteradores**, e o uso apropriado de `for`, `while` e compreensões — é um passo importante para escrever código Python claro, eficiente e alinhado com as práticas da linguagem.