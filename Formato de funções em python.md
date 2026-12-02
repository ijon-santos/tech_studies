[[Python]]


## 1. Funções no formato `objeto.metodo()` (Métodos)

Quando você vê o formato **`.exemplo()`**, isso indica que é um **método** (uma função) que pertence a um objeto específico.

- **O que é:** É uma função que está **associada a uma classe** e opera sobre uma **instância** dessa classe (o objeto).
    
- **Como funciona:** O objeto à esquerda do ponto (`.`) é implicitamente passado como o primeiro argumento do método. O método usa os dados e o estado desse objeto para realizar sua tarefa.
    
- **Exemplos Notáveis:**
    
    - **`.append()`** e **`.sort()`**: Pertencem aos objetos do tipo **lista**. Eles modificam a lista específica em que são chamados.
        
        Python
        
        ```
        minha_lista.append('dado') # O método append opera em 'minha_lista'
        ```
        

---

## 2. Funções no formato `funcao()` (Funções Nativas/Globais)

Quando você vê o formato **`exemplo()`**, isso indica que é uma **função** que existe por si só, fora de qualquer objeto ou classe específica.

- **O que é:** É uma função **nativa** (built-in) ou **global** (definida pelo usuário) que você chama diretamente. Ela precisa que você passe explicitamente os argumentos (os objetos) que ela deve operar.
    
- **Como funciona:** Você deve passar o objeto de interesse como um **argumento** dentro dos parênteses.
    
- **Exemplos Notáveis:**
    
    - **`sorted()`**: Pode ordenar qualquer objeto iterável que você passar.
        
    - **`print()`**: Imprime qualquer objeto que você passar.
        
    - **`len()`**: Calcula o comprimento de qualquer objeto que você passar.
        
        Python
        
        ```
        sorted(minha_lista) # Você passa 'minha_lista' como argumento
        ```
        

---

## Comparação Direta

|Característica|`objeto.metodo()` (Método)|`funcao()` (Função)|
|---|---|---|
|**Pertencimento**|Pertence a uma **Classe** (e a seus objetos).|Existe no escopo **Global** (não pertence a um objeto).|
|**Sintaxe**|Requer um **objeto** antes do ponto (`.`).|Chamada direta pelo **nome**.|
|**Ação Típica**|Geralmente **modifica** o objeto em que foi chamado (in-place).|Geralmente **retorna** um novo valor ou resultado (sem modificar o original).|

Em resumo: Use a notação **ponto (`.`)** quando quiser que o **objeto faça algo consigo mesmo** (ex: `lista.append()`). Use a notação **simples** quando quiser que uma **ferramenta externa faça algo com o objeto** (ex: `sorted(lista)`).

## 1. Funções Definidas pelo Usuário (User-Defined Functions)

Este é o formato mais básico e fundamental, o bloco de construção de qualquer código procedural.

### Formato Padrão: `def nome_da_funcao(argumentos):`

- **Definição:** Usam a palavra-chave **`def`** para serem criadas. Elas podem ou não receber argumentos e podem ou não retornar um valor (se não houver `return`, retornam `None` implicitamente).
    
- **Escopo e _Closures_:** Funções definidas dentro de outras funções (aninhadas) podem acessar variáveis da função externa (non-local) mesmo após a função externa ter terminado sua execução. Isso é conhecido como **Closure** e é um pilar para a criação de **Decorators**.
    

Python

```
def saudacao(nome): # 'nome' é um parâmetro
    """Docstring: Esta função retorna uma saudação formatada."""
    mensagem = f"Olá, {nome}!"
    return mensagem

print(saudacao("Alex")) # "Alex" é o argumento
```

---

## 2. Funções Lambda (Anônimas e Inline)

São o formato mais próximo da programação funcional, usadas para tarefas concisas.

### Formato: `lambda argumentos: expressão`

- **Definição:** São funções sem nome (anônimas), limitadas a uma **única expressão** (não podem ter múltiplos comandos ou blocos de código). Elas retornam o resultado da expressão implicitamente.
    
- **Uso:** Perfeitas para passar como **argumentos `key`** para funções de ordenação (`sorted()`) ou como funções de teste para `map()` e `filter()`, onde uma definição completa (`def`) seria desnecessária.
    

Python

```
# Ordena uma lista de tuplas pelo segundo elemento
dados = [(1, 10), (2, 5)]
ordenado = sorted(dados, key=lambda item: item[1]) # item: item[1] é a expressão
# Resultado: [(2, 5), (1, 10)]
```

---

## 3. Funções Geradoras (Generators)

Um formato avançado focado em eficiência de memória e processamento de grandes sequências de dados.

### Formato: Usam a palavra-chave `yield`

- **Definição:** São funções que contêm a palavra-chave **`yield`** em vez de `return`. Quando chamadas, elas retornam um **objeto gerador** (um iterador) em vez de um valor único.
    
- **Funcionamento (Lazy Evaluation):** O gerador não calcula todos os valores de uma vez. Ele pausa a execução, retorna o valor de `yield`, e retoma de onde parou na próxima vez que é chamado (geralmente por um `for` loop ou `next()`). Isso é crucial para economizar memória ao lidar com sequências muito grandes ou infinitas.
    

Python

```
def contagem_memoria_eficiente(n_max):
    i = 0
    while i < n_max:
        yield i  # Pausa e retorna 'i', mantém o estado
        i += 1

# Consome a sequência valor por valor
for numero in contagem_memoria_eficiente(5):
    print(numero)
```

---

## 4. Métodos (Funções dentro de Classes)

Estes são o coração da Programação Orientada a Objetos (POO) e se dividem em três subtipos principais:

### a) Métodos de Instância (Padrão)

- **Formato:** `def nome_do_metodo(self, argumentos):`
    
- **Diferença:** O primeiro argumento é sempre **`self`**, que representa a **instância específica (o objeto)** em que o método está sendo chamado. O método acessa e modifica o estado (atributos) daquele objeto.
    

### b) Métodos de Classe (`@classmethod`)

- **Formato:** Usam o decorador **`@classmethod`** e recebem a **classe** (`cls`) como primeiro argumento.
    
- **Uso:** Perfeitos para criar **construtores alternativos** (fábricas de objetos) ou para métodos que precisam de acesso à classe, mas não necessariamente a uma instância específica.
    

### c) Métodos Estáticos (`@staticmethod`)

- **Formato:** Usam o decorador **`@staticmethod`**. Eles não recebem `self` (instância) nem `cls` (classe).
    
- **Uso:** São funções utilitárias que pertencem logicamente à classe (por organização), mas **não interagem** com o estado da classe nem do objeto.
    

Python

```
class Carro:
    def __init__(self, cor):
        self.cor = cor # Atributo da instância

    @staticmethod
    def buzina_padrao(): # Não precisa de 'self'
        return "Buzinando!"

    @classmethod
    def criar_vermelho(cls): # Recebe a classe 'cls'
        return cls("vermelho") # Construtor alternativo

# Uso:
carro_azul = Carro("azul") # Método de Instância __init__
carro_vermelho = Carro.criar_vermelho() # Método de Classe
print(Carro.buzina_padrao()) # Método Estático
```

---

## 5. Decorators (Funções que Envolvem Funções)

Decorators são uma forma sintática especial para **aplicar uma função a outra função** (ou método ou classe).

### Formato: `@nome_do_decorator`

- **Definição:** Decorators são, na verdade, funções de ordem superior que recebem uma função como argumento e retornam uma nova função (a "função wrapper").
    
- **Uso:** Muito usados para adicionar funcionalidades a uma função existente sem modificar seu código (ex: logging, medição de tempo, autenticação, etc.).
    

Python

```
# O @log_tempo é um "açúcar sintático" para:
# minha_funcao = log_tempo(minha_funcao)

@log_tempo
def minha_funcao(a, b):
    return a + b
```