**mypy** é um **verificador estático de tipos** (_static type checker_) para Python.

Em outras palavras, ele analisa seu código **sem executá-lo** e verifica se os tipos das variáveis, parâmetros, retornos de funções e outros elementos estão consistentes com as anotações de tipo (_type hints_) que você escreveu.

---

## Por que o mypy existe?

Python é uma linguagem de **tipagem dinâmica**.

Isso significa que isto é válido:

```
x = 10x = "Olá"x = [1, 2, 3]
```

A variável `x` pode assumir qualquer tipo durante a execução.

Isso torna o desenvolvimento rápido, mas também facilita erros que só aparecem quando o programa é executado.

Exemplo:

```
def soma(a, b):    return a + bresultado = soma("10", 20)
```

O Python só descobrirá o problema quando chegar nessa linha.

---

## Com type hints

Podemos informar quais tipos esperamos:

```
def soma(a: int, b: int) -> int:    return a + bresultado = soma("10", 20)
```

O Python continua executando normalmente (as anotações não são obrigatórias em tempo de execução), mas o **mypy** detecta o erro antes.

Resultado:

```
error:Argument 1 to "soma" has incompatible type "str";expected "int"
```

---

# O que significa "estático"?

Existem dois tipos principais de verificação.

### Verificação dinâmica

O programa roda primeiro.

Depois os erros aparecem.

Exemplo:

```
print(10 + "5")
```

Erro somente na execução.

---

### Verificação estática

O código é analisado antes de rodar.

O programa nem precisa ser executado.

É exatamente isso que o mypy faz.

---

# Exemplo mais completo

```
def dobro(valor: int) -> int:    return valor * 2numero = "100"print(dobro(numero))
```

Python executaria somente até chegar na chamada.

Já o mypy informa:

```
Argument 1 to "dobro" has incompatible type "str";expected "int"
```

---

# O mypy modifica o código?

Não.

Ele apenas lê o código.

Não altera nada.

Não executa nada.

Ele apenas analisa.

---

# O mypy faz parte do Python?

Não.

É uma ferramenta externa que pode ser instalada.

Depois da instalação:

```
pip install mypy
```

Executa-se:

```
mypy arquivo.py
```

---

# O mypy usa as anotações de tipo

Exemplo:

```
from typing import Listdef media(notas: List[float]) -> float:    return sum(notas) / len(notas)
```

Se alguém fizer:

```
media(["10", "8"])
```

o mypy avisa que uma lista de `str` foi passada onde era esperada uma lista de `float`.

---

# O mypy entende classes

```
class Pessoa:    def __init__(self, nome: str):        self.nome = nomep = Pessoa(10)
```

O mypy aponta:

```
Argument 1 to "Pessoa" has incompatible type "int";expected "str"
```

---

# O mypy entende herança

```
class Animal:    ...class Cachorro(Animal):    ...def alimentar(animal: Animal):    ...alimentar(Cachorro())
```

Tudo certo.

Mas:

```
alimentar(10)
```

gera erro.

---

# O mypy entende recursos avançados do Python

Ele oferece suporte a diversos conceitos do módulo `typing`, como:

- `Optional`
- `Union`
- `Literal`
- `TypedDict`
- `Protocol`
- `TypeVar`
- `Generic`
- `Callable`
- `Any`
- `Self`
- `Final`
- `ClassVar`
- `Annotated`
- `Never`
- `TypeAlias`

Isso permite verificar tipos em códigos bastante sofisticados.

---

# O mypy é obrigatório?

Não.

O código funciona perfeitamente sem ele.

Você pode escrever programas inteiros sem usar `mypy` nem anotações de tipo.

Entretanto, em projetos grandes, seu uso traz benefícios importantes:

- Detecta erros antes da execução.
- Facilita refatorações com mais segurança.
- Melhora a documentação do código.
- Torna o código mais fácil de entender.
- É amplamente adotado em projetos profissionais.

---

# O mypy substitui os testes?

Não.

Eles têm objetivos diferentes:

|Testes|mypy|
|---|---|
|Executam o programa|Não executa o programa|
|Verificam o comportamento|Verifica consistência de tipos|
|Encontram erros de lógica|Encontra incompatibilidades de tipos|
|Validam regras de negócio|Valida anotações de tipo|

O ideal é usar ambos.

## Resumindo

O **mypy** é uma ferramenta de análise estática que verifica se o seu código Python respeita as anotações de tipo (_type hints_). Ele ajuda a encontrar erros antes da execução, aumenta a confiabilidade do código e é amplamente utilizado em projetos profissionais, especialmente em aplicações grandes ou de longa duração. Como você pretende seguir carreira em Ciência de Dados e desenvolvimento Python, aprender a usar o `mypy` é um passo importante para escrever código mais robusto e alinhado às práticas modernas do ecossistema Python.