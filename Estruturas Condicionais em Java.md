dominar as estruturas condicionais é entender como a **JVM** desvia o fluxo de execução baseado em estados lógicos armazenados na **Stack**.

Em Java, as condicionais permitem que o programa execute diferentes blocos de código dependendo se uma expressão booleana é `true` ou `false`.

---

## 1. A Estrutura `if`, `else if` e `else`

É a estrutura de controle mais básica e flexível. Ela avalia uma expressão lógica e, se verdadeira, executa o bloco associado.

### Funcionamento Técnico

- **Avaliação**: O Java avalia a expressão dentro dos parênteses. Esta expressão deve obrigatoriamente resultar em um tipo `boolean`.
    
- **Escopo**: Se o bloco possuir apenas uma linha, as chaves `{}` são opcionais, mas o **Clean Code** recomenda usá-las sempre para evitar erros de lógica.
    
- **Encadeamento**: O `else if` permite testar múltiplas condições exclusivas em sequência. Assim que uma é atendida, as demais são ignoradas.
    

![if-else flow diagram, gerada com IA](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcSdHfbcQiWwDQADYNw1tIz83O0WzjGeLNpk4eC64kkPEaTzU3UYx3F8qKMcB-o_0hEZfzYfOYGuOE9qZy-beAXB7zWkSuQHZWWkMm-QgNkFQr2QEI8)

Shutterstock

---

## 2. O [[Operador Ternário]]

É uma forma compacta de escrever um `if-else` que retorna um valor. É muito utilizado para atribuições diretas de variáveis.

**Sintaxe:** `variável = (condição) ? valor_se_verdadeiro : valor_se_falso;`

- **Vantagem**: Reduz a verbosidade do código.
    
- **Limitação**: Deve ser usado apenas para lógicas simples; aninhar muitos ternários torna o código ilegível.
    

---

## 3. A Estrutura `switch-case`

Ideal para quando você tem uma única variável e quer compará-la com vários valores possíveis (literais).

### Regras Técnicas Importantes

- **Tipos Suportados**: Funciona com `int`, `char`, `byte`, `short`, `String` e `Enums`. <span style="background:#ff4d4f">Não funciona com `boolean`, `float` ou `double`.</span>
    
- **O Comando `break`**: Como vimos no seu exercício, ele é vital. Sem o `break`, ocorre o **[[fall-through]]**, onde o Java executa todos os cases seguintes consecutivamente.
    
- **O `default`**: Funciona como o `else`. É executado se nenhum dos cases anteriores for correspondido.
    

---

## 4. Diferenças Profundas: `if-else` vs `switch`

|**Característica**|**if-else**|**switch-case**|
|---|---|---|
|**Flexibilidade**|Aceita qualquer expressão lógica complexa (`&&`, `||
|**Performance**|O Java avalia cada condição sequencialmente (O(n)).|Para muitos casos, a JVM usa uma _Jump Table_, tornando-o mais rápido (O(1)).|
|**Uso Ideal**|Faixas de valores (ex: `idade > 18`).|Valores discretos e fixos (ex: `mes == 1`).|
<span style="background:#d3f8b6">O `switch-case` pode ser ligeiramente mais rápido em termos de ciclos de CPU quando há muitos casos</span> (<span style="background:#fff88f">ex: 50 opções</span>), pois a JVM pode usar tabelas de busca (_tableswitch_ ou _lookupswitch_), enquanto o `if-else` precisaria testar cada condição uma por uma.

---

## 5. Boas Práticas e Performance (Visão ADS)

1. **Curto-Circuito**: Ao usar operadores lógicos como `&&` em um `if`, coloque a condição com maior probabilidade de ser `false` primeiro. Isso poupa processamento, pois o Java ignora o restante da expressão se o início for falso.
    
2. **Early Return**: Em métodos longos, prefira usar o `if` para validar erros logo no início e sair do método (`return`). Isso evita que o código principal fique "escondido" dentro de vários blocos `else` aninhados.
    
3. **Complexidade Ciclomática**: Muitos `if` aninhados aumentam a complexidade do seu software. Se você notar muitas condições, pode ser hora de usar polimorfismo ou o padrão de projeto _Strategy_.
    

Como você tem interesse em **Stoicismo**, pense nas condicionais como o "Dicotomia do Controle": seu código só deve agir sobre o que ele validou como verdadeiro dentro do escopo definido.