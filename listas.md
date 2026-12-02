Lista é uma classe

Pode ser implementada como Array Dinâmico ou uma Lista encadeada.

Índice é um número inteiro que indica a posição de um determinado valor dentro da estrutura

|   |   |
|---|---|
|Lista vazia  ======>|lista =[]|
|Lista de exemplo=>|lista = ['a','b','c','d','e']|

INDEXAÇÃO POSITIVA

| 0   | 1   | 2   | 3   | 4   |
| --- | --- | --- | --- | --- |
| a   | b   | c   | d   | e   |
| -5  | -4  | -3  | -2  | -1  |

INDEXAÇÃO NEGATIVA

Formas de obter ['e'] como resposta

|   |   |   |
|---|---|---|
|Indexação Negativa com Slicing|print(lista[-1:])|['e']|
|Indexação Positiva com Slicing|print(lista[4:])|['e']|
|Nova Lista<br><br>(List Comprehension ou Lista Literal)|print([lista[4]])<br><br>print([lista[-1]])|['e']|

Formas de obter e como resposta

|   |   |   |
|---|---|---|
|Indexação Negativa|print(lista[-1:])|e|
|Indexação Positiva|print(lista[4:])|e|

|   |   |
|---|---|
|print(lista)|['a', 'b', 'c', 'd', 'e']|
|for letra in lista:<br><br>print(letra)|a<br><br>b<br><br>c<br><br>d<br><br>e|

Método/função append() = adiciona apenas 1 item ao final da lista

|                                                                |                                                                                             |                                      |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------ |
| Inserção de elemento no final da lista                         | lista.append('f')                                                                           | ['a', 'b', 'c', 'd', 'e', 'f']       |
| Inserção de lista<br><br>em outra lista                        | lista = ['a', 'b', 'c', 'd', 'e']<br><br>lista2 = ['a', 'b']<br><br>lista.append('lista2 ') | ['a', 'b', 'c', 'd', 'e',['a', 'b']] |
| Inserção apenas de elementos<br><br>de um lista em outra lista | lista = ['a', 'b', 'c', 'd', 'e']<br><br>lista2 = ['a', 'b']<br><br>lista.extend('lista2 ') |                                      |
| Inserção no final da lista<br><br> com input                   | lista.append(input('Insira mais uma letra:')                                                |                                      |
| Inserção em uma outra posição                                  | lista = ['a', 'b', 'c', 'd', 'e']<br><br>lista.insert(_index:1 , _object:'f')               | ['a', 'f', 'b', 'c', 'd', 'e']       |
|                                                                |                                                                                             |                                      |