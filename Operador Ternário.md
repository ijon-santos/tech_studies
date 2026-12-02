O **Operador Ternário** é uma forma compacta de escrever uma estrutura condicional `if-else` que retorna um valor. Ele recebe esse nome porque é o único operador do Java que utiliza <span style="background:#fff88f">**três operandos**.</span>

Para um estudante de **ADS**, ele é uma ferramenta poderosa para aplicar o conceito de **Clean Code**, reduzindo a verbosidade do código em atribuições simples.

---

### 1. Sintaxe e Funcionamento

A estrutura básica é: `variável = (condição) ? valor_se_verdadeiro : valor_se_falso;`

1. **Condição**: Uma expressão que retorna obrigatoriamente um `boolean` (`true` ou `false`).
    
2. **?**: Separa a condição dos resultados possíveis.
    
3. **Valor se verdadeiro**: O que será atribuído se a condição for `true`.
    
4. **:**: Separa o valor verdadeiro do falso.
    
5. **Valor se falso**: O que será atribuído se a condição for `false`.
    

---

### 2. Exemplo Prático: Comparação com if-else

Imagine que você precisa verificar se um aluno de ADS foi aprovado (nota maior ou igual a 7).

#### Usando `if-else` (Tradicional):

Java

```
double nota = 8.5;
String status;

if (nota >= 7.0) {
    status = "Aprovado";
} else {
    status = "Reprovado";
}
```

#### Usando **Operador Ternário** (Compacto):

Java

```
double nota = 8.5;
// Toda a lógica acima em apenas uma linha:
String status = (nota >= 7.0) ? "Aprovado" : "Reprovado";

System.out.println(status); // Saída: Aprovado
```

---

### 3. Outros Exemplos de Uso

#### Verificando Par ou Ímpar

Como vimos no seu exercício sobre o operador de módulo `%`:

Java

```
int numero = 10;
String resultado = (numero % 2 == 0) ? "Par" : "Ímpar";
```

#### Atribuição de Descontos (Lógica de Negócio)

Java

```
double valorCompra = 150.0;
// Se a compra for maior que 100, desconto de 10%, senão 5%
double desconto = (valorCompra > 100.0) ? 0.10 : 0.05;
```

---

### 4. Vantagens e Cuidados (Visão ADS)

- **Vantagem**: Deixa o código mais limpo e direto quando a lógica é apenas uma escolha entre dois valores.
    
- **Cuidado (Aninhamento)**: É possível colocar um ternário dentro de outro, mas isso é considerado uma má prática porque fere a **legibilidade**, dificultando a manutenção do software por outros desenvolvedores.
    
- **Tipagem**: O Java exige que ambos os valores (verdadeiro e falso) sejam compatíveis com o tipo da variável que vai recebê-los. Você não pode ter um resultado `String` e outro `int` na mesma expressão ternária.
    

O operador ternário é muito comum em linguagens como Python e JavaScript também, então dominá-lo agora em Java vai te ajudar em toda a sua carreira de desenvolvedor.