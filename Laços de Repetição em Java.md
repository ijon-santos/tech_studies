Em Java, **laços de repetição (loops)** são estruturas de controle que permitem **executar um bloco de código várias vezes**, enquanto uma determinada condição lógica for satisfeita.

Eles são fundamentais em programação porque permitem:

- percorrer coleções
    
- repetir cálculos
    
- automatizar tarefas
    
- processar grandes volumes de dados
    

---

# 1. Conceito formal

Um **loop** executa repetidamente um bloco de instruções até que uma condição de parada seja atingida.

Estrutura lógica:

inicialização  
verificação da condição  
execução do bloco  
atualização da variável de controle  
repetição

---

# 2. Tipos de laços em Java

Java possui **4 principais estruturas de repetição**:

|Estrutura|Tipo|
|---|---|
|`for`|laço controlado por contador|
|`while`|laço controlado por condição|
|`do while`|laço com execução mínima garantida|
|`for-each`|iteração sobre coleções|

---

# 3. Laço `for`

O `for` é usado quando **sabemos previamente quantas vezes o loop será executado**.

Sintaxe:

for (inicialização; condição; atualização) {  
    código  
}

Exemplo:

for (int i = 0; i < 5; i++) {  
    System.out.println(i);  
}

Execução:

0  
1  
2  
3  
4

### Componentes

|Parte|Função|
|---|---|
|inicialização|cria a variável de controle|
|condição|define até quando o loop executa|
|atualização|altera o valor da variável|

Fluxo:

inicialização → condição → execução → atualização → condição

---

# 4. Laço `while`

O `while` é usado quando **não sabemos quantas vezes o loop ocorrerá**.

Sintaxe:

while (condição) {  
    código  
}

Exemplo:

int i = 0;  
  
while (i < 5) {  
    System.out.println(i);  
    i++;  
}

Saída:

0  
1  
2  
3  
4

Fluxo:

condição → execução → atualização → condição

---

# 5. Laço `do while`

O `do while` garante **pelo menos uma execução**.

Sintaxe:

do {  
    código  
} while (condição);

Exemplo:

int i = 0;  
  
do {  
    System.out.println(i);  
    i++;  
} while (i < 5);

Fluxo:

execução → condição → repetição

---

# 6. Laço `for-each`

Introduzido no Java 5 para **percorrer coleções e arrays**.

Sintaxe:

for (Tipo variavel : coleção) {  
    código  
}

Exemplo:

int[] numeros = {10, 20, 30};  
  
for (int n : numeros) {  
    System.out.println(n);  
}

Saída:

10  
20  
30

Vantagem:

- código mais simples
    
- evita erros de índice
    

Limitação:

- não permite manipular diretamente o índice
    

---

# 7. Controle de loops

Existem comandos que alteram o fluxo do loop.

## break

Interrompe o loop imediatamente.

for (int i = 0; i < 10; i++) {  
    if (i == 5) {  
        break;  
    }  
    System.out.println(i);  
}

Saída:

0  
1  
2  
3  
4

---

## continue

Pula a iteração atual.

for (int i = 0; i < 5; i++) {  
    if (i == 2) {  
        continue;  
    }  
    System.out.println(i);  
}

Saída:

0  
1  
3  
4

---

# 8. Loops aninhados

Um loop pode estar dentro de outro.

Exemplo:

for (int i = 1; i <= 3; i++) {  
    for (int j = 1; j <= 2; j++) {  
        System.out.println(i + " " + j);  
    }  
}

Saída:

1 1  
1 2  
2 1  
2 2  
3 1  
3 2

Uso comum:

- matrizes
    
- algoritmos de busca
    
- estruturas bidimensionais
    

---

# 9. Loops infinitos

Ocorrem quando a condição nunca se torna falsa.

Exemplo:

while (true) {  
    System.out.println("loop infinito");  
}

Uso legítimo:

- servidores
    
- sistemas embarcados
    
- programas que aguardam eventos
    

---

# 10. Comparação dos laços

|Laço|Quando usar|
|---|---|
|`for`|número conhecido de repetições|
|`while`|condição dinâmica|
|`do while`|execução mínima obrigatória|
|`for-each`|percorrer coleções|

---

# 11. Complexidade computacional

Loops impactam diretamente a **complexidade de tempo** de um algoritmo.

Exemplos:

|Estrutura|Complexidade|
|---|---|
|loop simples|O(n)|
|loops aninhados|O(n²)|

Esses conceitos são estudados em **Análise de Algoritmos**.

---

# 12. Boas práticas

1. evitar loops infinitos acidentais
    
2. manter condições claras
    
3. preferir `for-each` para coleções
    
4. minimizar loops aninhados
    
5. usar nomes claros para variáveis de controle
    

---

# Resumo técnico

Laços de repetição em Java são estruturas de controle que executam repetidamente um bloco de código com base em uma condição lógica, sendo implementados principalmente por `for`, `while`, `do while` e `for-each`.

Eles são essenciais para:

- iteração de dados
    
- processamento sequencial
    
- implementação de algoritmos.