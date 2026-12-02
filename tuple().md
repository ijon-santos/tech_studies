Em **[[Python]]**, uma **tupla (tuple)** é uma estrutura de dados nativa usada para armazenar uma coleção ordenada de elementos. A principal característica é que ela é <span style="background:#ff4d4f">**imutável**,</span> ou seja, depois de criada, seus elementos não podem ser alterados.

### Características da tupla

- ✅ Ordenada (mantém a ordem dos elementos).
- ✅ Imutável (não permite adicionar, remover ou modificar elementos).
- ✅ Permite elementos de tipos diferentes.
- ✅ Pode conter valores repetidos.
- ✅ É indexada (o primeiro elemento tem índice 0).

### Criando uma tupla

Com parênteses:

```
numeros = (10, 20, 30)
```

Os parênteses são opcionais em muitos casos:

```
numeros = 10, 20, 30
```

Uma<span style="background:#fff88f"> tupla com apenas um elemento precisa da vírgula:</span>

```
x = (5,)    # Tuplay = (5)     # Inteiro
```

### Tupla × Lista

| Característica    | Tupla (`tuple`)                     | Lista (`list`)      |
| ----------------- | ----------------------------------- | ------------------- |
| Mutável           | ❌ Não                               | ✅ Sim               |
| Sintaxe           | `()`                                | `[]`                |
| Inserir elementos | ❌                                   | ✅                   |
| Remover elementos | ❌                                   | ✅                   |
| Alterar elementos | ❌                                   | ✅                   |
| Desempenho        | **Geralmente um pouco mais rápido** | Um pouco mais lento |

### Quando usar tuplas?

Use uma tupla quando os dados **não devem mudar** durante a execução do programa. Alguns exemplos:

- Coordenadas `(x, y)`
- Datas `(dia, mês, ano)`
- Cores RGB `(255, 255, 255)`
- Valores retornados por uma função

Exemplo:

```
def obter_dimensoes():    return (1920, 1080)largura, altura = obter_dimensoes()print(largura)  # 1920print(altura)   # 1080
```

Portanto, **tupla é um conceito fundamental e uma estrutura de dados nativa da linguagem Python**, amplamente utilizada quando se deseja representar uma coleção de valores que não deve ser modificada.