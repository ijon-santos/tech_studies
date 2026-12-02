### Os 8 Tipos Primitivos

Podemos dividi-los em quatro categorias principais:

#### 1. Inteiros (Números sem casas decimais)

- **`byte`**: 8 bits. Armazena de -128 a 127. Útil para economizar memória em grandes arrays.
    
- **`short`**: 16 bits. Armazena de -32.768 a 32.767.
    
- **`int`**: 32 bits. É o padrão para números inteiros. Se você fizer uma divisão entre dois `int`, o Java descartará as casas decimais. Armazena de -2.147.483.648 a 2.147.483.647
    
- **`long`**: 64 bits. Usado quando o `int` não é suficiente (ex: populações mundiais ou milissegundos). <span style="background:#fff88f">Deve ser declarado com um 'L' no final </span>(ex: `long pop = 8000000000L;`). Armazena de -9.223.372.036.854.775.808 a 9.223.372.036.854.775.807
    

#### 2. Ponto Flutuante (Números com casas decimais)

- **`float`**: 32 bits. Precisão simples. <span style="background:#fff88f">Deve terminar com 'f'</span> (ex: `3.14f`). Armazena de ±1.4 × 10⁻⁴⁵ a ±3.4 × 10³⁸
-⚠️ O **`f` no final é obrigatório**, porque números decimais são `double` por padrão.
    
- **`double`**: 64 bits. É o padrão para números decimais em Java. <span style="background:#fff88f">Oferece maior precisão, mas não deve ser usado para cálculos financeiros sensíveis devido a arredondamentos binários</span>. Armazena de ±4.9 × 10⁻³²⁴ a ±1.8 × 10³⁰⁸

# Precisão (diferença mais importante)

|Tipo|Precisão|
|---|---|
|float|~7 dígitos decimais|
|double|~15–16 dígitos decimais|

#### 3. Caractere

- **`char`**: 16 bits. <span style="background:#fff88f">Armazena um **único** caractere Unicode. Deve ser escrito entre **aspas simples**</span> (ex: `'A'`).
    

#### 4. Lógico

- **`boolean`**: Representa apenas um bit de informação, mas seu "tamanho" não é definido rigidamente. Aceita apenas os valores literais `true` ou `false`.
- 
    # 🧠 Curiosidade importante

Os limites podem ser obtidos diretamente:

System.out.println(Float.MAX_VALUE);  
System.out.println(Double.MAX_VALUE);

Esses valores vêm das classes **wrapper** do Java.

---

### Resumo Técnico

|**Categoria**|**Tipo**|**Tamanho**|**Exemplo Válido**|**Exemplo Inválido**|
|---|---|---|---|---|
|**Inteiro**|`int`|32 bits|`int x = 10;`|`int x = 10.5;`|
|**Decimal**|`double`|64 bits|`double y = 5.5;`|`double y = "5.5";`|
|**Lógico**|`boolean`|-|`boolean ok = true;`|`boolean ok = "true";`|
|**Texto**|`char`|16 bits|`char c = 'J';`|`char c = 'JA';`|

---

### Uma observação importante: String não é primitivo

Embora você a use o tempo todo, a **`String`** em Java é uma **Classe** (tipo de referência), não um tipo primitivo. É por isso que ela começa com letra maiúscula e possui métodos como `.length()` ou `.toUpperCase()`.

> **Dica de ADS:** Sempre que o Java encontrar uma operação entre um tipo menor e um maior (ex: `int` + `double`), ele automaticamente promoverá o menor para o maior para evitar perda de dados.