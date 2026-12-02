O **protocolo de iteração** é um dos conceitos mais importantes e elegantes do Python. Ele é o mecanismo que permite que você escreva:

```
for x in objeto:    print(x)
```

independentemente de `objeto` ser uma lista, tupla, string, dicionário, conjunto, `range`, arquivo ou até um objeto criado por você.

> **Definição:** O protocolo de iteração é um conjunto de regras que define como um objeto fornece seus elementos um por um durante uma iteração.

---

# 1. O que acontece quando usamos `for`?

Considere:

```
frutas = ["maçã", "banana", "uva"]for fruta in frutas:    print(fruta)
```

Parece simples, mas internamente o Python faz algo muito parecido com isto:

```
iterador = iter(frutas)while True:    try:        fruta = next(iterador)        print(fruta)    except StopIteration:        break
```

Observe que surgem três elementos fundamentais:

- `iter()`
- `next()`
- `StopIteration`

Esses três formam o núcleo do protocolo de iteração.

---

# 2. O protocolo em alto nível

O fluxo é:

```
Iterável      │      ▼iter(objeto)      │      ▼Iterador      │      ▼next(iterador)      │      ▼Elemento      │      ▼next(iterador)      │      ▼Elemento      │      ▼...      │      ▼StopIteration
```

---

# 3. Iterável × Iterador

Essa é uma das distinções mais importantes em Python.

## Iterável

É um objeto que **pode fornecer um iterador**.

Exemplos:

```
lista = [1, 2, 3]tupla = (1, 2, 3)texto = "Python"dicionario = {"a": 1}conjunto = {1, 2, 3}
```

Todos são iteráveis.

Eles implementam:

```
__iter__()
```

---

## Iterador

É o objeto responsável por entregar um elemento de cada vez.

Ele implementa dois métodos especiais:

```
__iter__()
```

e

```
__next__()
```

---

# 4. O método `iter()`

Quando você chama

```
iter(lista)
```

o Python executa aproximadamente:

```
lista.__iter__()
```

Retorna um iterador.

Exemplo:

```
numeros = [10, 20, 30]it = iter(numeros)print(it)
```

Saída semelhante a:

```
<list_iterator object at 0x...>
```

Perceba:

A lista não é o iterador.

Ela apenas sabe criar um.

---

# 5. O método `next()`

Agora o iterador fornece os valores.

```
it = iter([10, 20, 30])print(next(it))
```

Resultado

```
10
```

Novamente

```
print(next(it))
```

Resultado

```
20
```

Depois

```
print(next(it))
```

Resultado

```
30
```

Mais uma vez

```
print(next(it))
```

Resultado

```
StopIteration
```

---

# 6. O papel da exceção `StopIteration`

Essa exceção informa:

> "Não existem mais elementos."

O `for` captura automaticamente essa exceção.

Você nunca a vê.

Internamente:

```
while True:    try:        item = next(it)    except StopIteration:        break
```

---

# 7. O método `__iter__`

Todo iterável possui:

```
__iter__()
```

Exemplo:

```
lista = [1,2,3]print(lista.__iter__())
```

Retorna

```
<list_iterator>
```

---

# 8. O método `__next__`

Agora:

```
it = iter([1,2,3])print(it.__next__())
```

Resultado

```
1
```

Depois

```
2
```

Depois

```
3
```

Depois

```
StopIteration
```

---

# 9. O que exatamente faz o `for`?

Quando você escreve

```
for numero in lista:    print(numero)
```

O Python executa algo parecido com

```
it = iter(lista)while True:    try:        numero = next(it)    except StopIteration:        break    print(numero)
```

O `for` é apenas açúcar sintático (_syntactic sugar_) para esse padrão.

---

# 10. Um iterador é consumível (Hard Topic)

Este é um conceito que costuma causar confusão.

```
it = iter([1,2,3])
```

Agora:

```
print(next(it))
```

```
1
```

Depois:

```
for x in it:    print(x)
```

Resultado

```
23
```

O `1` desapareceu.

Porque o iterador foi consumido.

---

# 11. Um iterador não reinicia

Depois que termina

```
for x in it:    print(x)
```

Fazer novamente

```
for x in it:    print(x)
```

Não imprime nada.

Você precisa criar outro iterador.

```
it = iter(lista)
```

---

# 12. Iterável pode criar infinitos iteradores

```
lista = [1,2,3]a = iter(lista)b = iter(lista)
```

Agora:

```
next(a)
```

retorna

```
1
```

Enquanto

```
next(b)
```

também retorna

```
1
```

São independentes.

---

# 13. Todo iterador também é um iterável

Isso surpreende muita gente.

Veja:

```
it = iter([1,2,3])
```

Podemos fazer

```
for x in it:    print(x)
```

Porque o iterador também possui

```
__iter__()
```

Mas ele retorna a si próprio.

---

# 14. Arquivos usam o protocolo

```
arquivo = open("dados.txt")
```

Você pode fazer

```
for linha in arquivo:    print(linha)
```

O arquivo produz uma linha por vez.

Sem carregar tudo na memória.

---

# 15. `range` usa o protocolo

```
for i in range(5):    print(i)
```

`range` não cria uma lista.

Ele apenas produz números quando o `for` pede.

Isso é chamado de avaliação preguiçosa (_lazy evaluation_).

---

# 16. Geradores usam exatamente esse protocolo

Quando você escreve

```
def contador():    yield 1    yield 2    yield 3
```

O objeto retornado implementa

```
__iter__()
```

e

```
__next__()
```

Ou seja,

Geradores são iteradores.

---

# 17. Criando seu próprio iterador (Hard Topic)

Você pode implementar o protocolo manualmente.

```
class Contador:    def __init__(self):        self.valor = 1    def __iter__(self):        return self    def __next__(self):        if self.valor > 5:            raise StopIteration        atual = self.valor        self.valor += 1        return atual
```

Agora

```
for x in Contador():    print(x)
```

Saída

```
12345
```

Você acabou de criar um objeto compatível com qualquer `for` do Python.

---

# 18. Criando um iterável separado do iterador (Design avançado)

Em muitos casos, o iterável e o iterador são objetos diferentes. Isso permite criar vários iteradores independentes para o mesmo conjunto de dados.

```
class Numeros:    def __init__(self):        self.dados = [10, 20, 30]    def __iter__(self):        return iter(self.dados)
```

Agora:

```
nums = Numeros()for n in nums:    print(n)for n in nums:    print(n)
```

Cada `for` cria um novo iterador, começando do início.

---

# 19. Como saber se um objeto é iterável?

Uma forma prática é tentar obter um iterador:

```
obj = [1, 2, 3]it = iter(obj)  # Funciona
```

Se o objeto não for iterável:

```
iter(10)
```

Você receberá:

```
TypeError: 'int' object is not iterable
```

---

# 20. Fluxo completo do protocolo

```
                Objeto                   │                   ▼            __iter__()                   │                   ▼              Iterador                   │        ┌──────────┴──────────┐        ▼                     ▼    __next__()           __next__()        │                     │        ▼                     ▼     Elemento 1           Elemento 2              ...                   │                   ▼           __next__()                   │                   ▼          StopIteration                   │                   ▼            Fim da iteração
```

# Dicas de nível avançado

- **Nem todo iterável é um iterador**, mas **todo iterador é um iterável**.
- O `for` **nunca acessa índices**; ele sempre usa `iter()` e `next()`.
- Métodos como `enumerate()`, `zip()`, `map()` e `filter()` também utilizam o protocolo de iteração.
- Geradores (`yield`) implementam esse protocolo automaticamente e são uma das formas mais elegantes de criar iteradores personalizados.
- Entender o protocolo de iteração é essencial para compreender recursos avançados da linguagem, como **geradores**, **compreensões**, **funções preguiçosas (lazy)** e o funcionamento interno de muitas bibliotecas do ecossistema Python.