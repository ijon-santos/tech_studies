## 1. Operadores Relacionais (Comparações)

Estes operadores são usados para comparar dois valores (operandos). O resultado de qualquer operação relacional é sempre um valor **booleano** (`true` ou `false`).

|**Operador**|**Nome**|**Exemplo**|**Resultado**|
|---|---|---|---|
|`==`|Igual a|`5 == 5`|`true`|
|`!=`|Diferente de|`5 != 3`|`true`|
|`>`|Maior que|`10 > 20`|`false`|
|`<`|Menor que|`10 < 20`|`true`|
|`>=`|Maior ou igual|`10 >= 10`|`true`|
|`<=`|Menor ou igual|`7 <= 5`|`false`|

### Detalhe Profundo: Primitivos vs. Objetos

- **Primitivos**: O operador `==` compara o **valor** real armazenado na **[[Stack]]**.
    
- **Objetos (Strings)**: O operador `==` compara o **endereço de memória** na **[[Heap]]**. Para comparar o conteúdo de duas Strings, você deve usar o método `.equals()`. Usar `==` em Strings é um erro clássico em ADS.
    

---

## 2. Operadores Lógicos (Combinações)

Como vimos no seu teste, os operadores lógicos servem para **combinar expressões booleanas**. Eles permitem criar condições complexas.

### A. AND Lógico (`&&`)

Retorna `true` apenas se **todas** as condições forem verdadeiras.

- _Curto-circuito:_ Se a primeira condição for `false`, o Java nem olha a segunda, pois o resultado final já está garantido como falso.
    

### B. OR Lógico (`||`)

Retorna `true` se **pelo menos uma** das condições for verdadeira.

- _Curto-circuito:_ Se a primeira condição for `true`, o Java ignora a segunda, pois o resultado já será verdadeiro.
    

### C. NOT Lógico (`!`)

Inverte o valor booleano. O que é `true` vira `false` e vice-versa.

### D. XOR Lógico (`^`)

Retorna `true` se, e somente se, os operandos forem **diferentes**. Se ambos forem verdadeiros ou ambos falsos, o resultado é `false`.

---

## 3. Precedência de Operadores

Assim como na matemática (onde multiplicação vem antes da soma), o Java segue uma ordem de prioridade para não gerar resultados ambíguos:

1. **Parênteses**: Sempre resolvidos primeiro (como vimos na questão do cálculo aritmético).
    
2. **Operadores Aritméticos**: `*`, `/`, `%` depois `+`, `-`.
    
3. **Relacionais**: `>`, `<`, `>=`, `<=`.
    
4. **Igualdade**: `==`, `!=`.
    
5. **Lógicos**: Primeiro `&&`, depois `||`.
    

> **Exemplo Prático de ADS:**
> 
> `boolean elegivel = (idade >= 18) && (temCarteira == true);`
> 
> Aqui, o Java primeiro resolve as comparações relacionais e depois combina os resultados com o operador lógico `&&`.

---

## 4. Onde isso se aplica no seu estudo?

- **Estruturas de Controle**: Você usará esses operadores dentro de `if-else`, `while` e `do-while`.
    
- **Validações**: Verificar se um usuário tem permissão e se a senha está correta simultaneamente.