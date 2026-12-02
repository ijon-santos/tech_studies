Principais operadores aritméticos em Java

|   |   |   |   |
|---|---|---|---|
|Operador|Nome|Função|Exemplo|
|+|Adição|Soma dois valores|a + b|
|-|Subtração|Subtrai valores|a - b|
|*|Multiplicação|Multiplica valores|a * b|
|/|Divisão|Divide valores|a / b|
|%|Módulo|Resto da divisão|a % b|
|++|Incremento|Soma 1|x++ ou ++x<br><br>(incremento feito antes ou depois de usar a variável)|
|--|Decremento|Subtrai 1|--x ou x--<br><br>(decremento feito antes ou depois de usar a variável)|

Precedência dos operadores

A ordem de execução segue prioridade matemática.

|   |   |
|---|---|
|Prioridade|Operador|
|1|()|
|2|++ --|
|3|* / %|
|4|+ -|

Observação importante (divisão de inteiros)

Se os dois números forem inteiros:

int a = 5;

int b = 2;

System.out.println(a / b);

Resultado:

2

Porque Java descarta a parte decimal.

Para obter decimal:

double resultado = (double) a / b;

Resultado:

2.5