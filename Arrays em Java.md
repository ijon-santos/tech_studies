Em Java, também chamados de <span style="background:#fff88f">Vetores</span>.
Arrays são uma das **estruturas fundamentais da linguagem Java**. 

# 1. Fundamento conceitual de Arrays

## Definição formal

Um **array** é uma **estrutura de dados homogênea, indexada e de tamanho fixo**, que armazena múltiplos elementos do **mesmo tipo** em **posições contíguas de memória**.

Características essenciais:

- **Homogêneo** → todos os elementos possuem o mesmo tipo
- **Indexado** → cada elemento é acessado por um índice numérico
- **Contíguo na memória**  →  posições de memória que estão uma imediatamente ao lado da outra, sem espaços entre elas.
- **Tamanho fixo após criação**

Exemplo conceitual:
Índice:   0   1   2   3   4  
Valor:   10  20  30  40  50

---
# 2. Arrays no modelo de memória do Java

Em Java, arrays são **objetos**.
Isso é muito importante.

Eles:
- são criados no **[[Heap]]**
- possuem **referência**
- possuem propriedades internas

Exemplo:
int[] numeros = new int[5];

Estrutura na memória:
Stack  
numeros -----> Heap  
  
Heap  
[0][0][0][0][0]

O objeto array possui internamente:

- referência
- comprimento (`length`)
- dados armazenados
---
# 3. Declaração de Arrays
Existem duas sintaxes equivalentes.

### Forma recomendada
int[ ] numeros;

### Forma alternativa
int numeros[ ];

A primeira é preferida porque deixa claro que **a variável é um array de int**.

---
# 4. Criação de Arrays

A criação usa o operador **new**.

int[] numeros = new int[5];

Isso cria um array com **5 posições**.

Valores iniciais padrão:

|Tipo|Valor padrão|
|---|---|
|int|0|
|double|0.0|
|boolean|false|
|objetos|null|

Exemplo:

int[] n = new int[3];

Memória:

[0][0][0]

---
# 5. Inicialização direta

Pode-se declarar e inicializar simultaneamente.

int[] numeros = {10,20,30,40};

Equivalente a:

int[] numeros = new int[]{10,20,30,40};

---
# 6. Índices

Arrays são **indexados a partir de zero**.

Array: [10][20][30]  
  
Índice:  
0   1   2

Acesso:

numeros[0]  
numeros[1]  
numeros[2]

---
# 7. Propriedade length

Todo array possui a propriedade:

array.length

Exemplo:

int[] numeros = {10,20,30};  
  
System.out.println(numeros.length);

Saída:

3

---
# 8. Iteração em Arrays

## Loop clássico

for(int i = 0; i < numeros.length; i++){  
    System.out.println(numeros[i]);  
}

---
## Enhanced For (For-each)

for(int n : numeros){  
    System.out.println(n);  
}

Esse loop:

- percorre todos os elementos
    
- não usa índice
    
- não permite modificar facilmente o array
    

---
# 9. Arrays de objetos

Arrays também podem armazenar **objetos**.

Exemplo:

String[] nomes = new String[3];

Memória inicial:

[null][null][null]

Atribuição:

nomes[0] = "Ana";  
nomes[1] = "Pedro";  
nomes[2] = "Lucas";

---
# 10. Arrays multidimensionais

Java suporta arrays multidimensionais.

## Matriz 2D

int[][] matriz = new int[3][3];

Visualmente:

[0][0][0]  
[0][0][0]  
[0][0][0]

Acesso:

matriz[linha][coluna]

Exemplo:

matriz[1][2] = 10;

---
## Estrutura interna

Importante: em Java **matrizes são arrays de arrays**.

matriz  
  |  
  |--> [ref] [ref] [ref]  
         |      |      |  
         v      v      v  
       [0 0 0] [0 0 0] [0 0 0]

Isso permite matrizes **irregulares (jagged arrays)**.

Exemplo:

int[][] matriz = new int[3][];  
  
matriz[0] = new int[2];  
matriz[1] = new int[5];  
matriz[2] = new int[3];

---
# 11. Classe Arrays

Java possui utilidades na classe:

java.util.Arrays

Principais métodos:

### Ordenação

Arrays.sort(array);

### Comparação

Arrays.equals(a,b);

### Preenchimento

Arrays.fill(array, 10);

### Conversão para String

Arrays.toString(array);

Exemplo:

int[] n = {5,1,3};  
  
Arrays.sort(n);  
System.out.println(Arrays.toString(n));

Saída:

[1,3,5]

---
# 12. Complexidade e performance

Arrays são extremamente eficientes.

|Operação|Complexidade|
|---|---|
|Acesso por índice|O(1)|
|Busca linear|O(n)|
|Inserção (meio)|O(n)|
|Remoção (meio)|O(n)|

Por isso arrays são usados em:

- algoritmos
- processamento científico
- estruturas internas do Java

---
# 13. Arrays vs ArrayList

Comparação fundamental.

|Característica|Array|ArrayList|
|---|---|---|
|tamanho|fixo|dinâmico|
|performance|mais rápido|ligeiramente mais lento|
|flexibilidade|baixa|alta|
|estrutura|primitiva|classe|

ArrayList pertence ao pacote:

java.util.ArrayList

Internamente:

**ArrayList é implementado com um array dinâmico.**

---
# 14. Problemas clássicos com Arrays

## ArrayIndexOutOfBoundsException

Exemplo:

int[] n = new int[3];  
n[3] = 10;

Erro:

ArrayIndexOutOfBoundsException

Porque os índices válidos são:

0,1,2

---
# 15. Cópia de Arrays

### Método nativo

System.arraycopy(origem,0,destino,0,3);

Classe:

java.lang.System

---
### Método moderno

Arrays.copyOf(array, novoTamanho);

---
# 16. Arrays e Garbage Collection

Arrays seguem o mesmo modelo de memória de objetos.

Se nenhuma referência existir:

int[] a = new int[10];  
a = null;

O array torna-se elegível para o **Garbage Collector**.

---
# 17. Arrays de alto desempenho

Em sistemas críticos, arrays são usados porque:

- possuem **layout contíguo na memória**
    
- são **CPU cache friendly**
    
- não possuem overhead de objetos
    

Por isso aparecem em:

- engines de jogos
    
- bibliotecas científicas
    
- sistemas de alto desempenho
    

---
# 18. Tópicos avançados que especialistas dominam

### 1️⃣ Arrays covariantes

Object[] arr = new String[10];

Mas isso pode gerar erro em runtime.

---
### 2️⃣ Arrays de primitivos vs objetos

int[]  → armazenamento direto  
Integer[] → referências para objetos

Impacto enorme em **performance e memória**.

---
### 3️⃣ Reflection com arrays

Java permite criar arrays dinamicamente:

Array.newInstance(int.class, 10);

Classe:

java.lang.reflect.Array

---
### 4️⃣ Arrays em APIs internas do Java

Muitas estruturas usam arrays internamente:

- HashMap
- ArrayList
- String

---

# 19. Exemplo completo profissional

import java.util.Arrays;  
  
public class ExemploArray {  
  
    public static void main(String[] args) {  
  
        int[] numeros = {5,2,9,1,3};  
  
        Arrays.sort(numeros);  
  
        for(int n : numeros){  
            System.out.println(n);  
        }  
  
        System.out.println("Tamanho: " + numeros.length);  
    }  
}

---
# Conclusão (visão de especialista)

Arrays são:

- a **estrutura de dados mais básica e eficiente**
- base de praticamente todas as estruturas mais complexas
- fundamentais para entender **estrutura de memória e algoritmos**

Todo desenvolvedor avançado em Java precisa dominar:

- modelo de memória
- arrays multidimensionais
- custo computacional
- utilitários da biblioteca padrão