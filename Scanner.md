o `Scanner` vai muito além de "ler o teclado". Ele é uma ferramenta de **Parsing** (análise sintática).

## 1. Definição Técnica

O `java.util.Scanner` é uma classe **final** (não pode ser estendida) que utiliza **Expressões Regulares (Regex)** para quebrar uma entrada de texto em _tokens_ e convertê-los em tipos primitivos ou Strings.

Diferente de outros leitores como o `BufferedReader`, o `Scanner` é "inteligente": ele não apenas lê caracteres, ele os interpreta.

### Anatomia da Instanciação

Java

```
Scanner sc = new Scanner(System.in);
```

- **`Scanner`**: A classe (tipo de dado).
    
- **`sc`**: O identificador (referência ao objeto na memória Heap).
    
- **`new`**: Operador que invoca o construtor.
    
- **`System.in`**: O `InputStream` que o Scanner vai "escanear".
    

---

## 2. Como ele funciona por baixo dos panos (Delimitadores)

O `Scanner` trabalha com o conceito de **delimitadores**. Por padrão, ele utiliza **espaços em branco** (espaços, tabs, quebras de linha) para separar os dados.

- Se você digita `Ijon 42`, o Scanner vê dois tokens:
    
    1. `Ijon` (analisado como String pelo `next()`).
        
    2. `42` (analisado como int pelo `nextInt()`).
        

---

## 3. Principais Métodos e Comportamentos

### Os Métodos "Next" (Bloqueantes)

Os métodos do Scanner são **bloqueantes**. O programa para a execução e fica esperando o fluxo de entrada enviar dados.

- **`next()`**: Captura até o próximo delimitador.
    
- **`nextLine()`**: Captura tudo até encontrar um `\n` (Enter).
    
- **`nextInt()` / `nextDouble()`**: Capturam o token e tentam converter para o tipo primitivo. Se o token for "abc" e você chamar `nextInt()`, ele lança uma `InputMismatchException`.
    

### Os Métodos "HasNext" (Validação)

Fundamentais para evitar erros em tempo de execução:

- **`hasNextInt()`**: Retorna um booleano. Ele "espia" o próximo token para ver se ele pode ser convertido em inteiro sem realmente consumi-lo.
    

---

## 4. O Problema do "Lixo de Buffer"

Este é o erro mais comum em Java. Quando você usa `nextInt()`, o Scanner lê o número, mas o **caractere de quebra de linha (`\n`)** gerado pelo seu "Enter" fica parado no buffer.

Se você chamar um `nextLine()` logo em seguida, ele lerá esse `\n` vazio e passará direto, sem deixar você digitar.

**Solução:** Sempre consuma o buffer após ler números se a próxima leitura for texto:

Java

```
int idade = sc.nextInt();
sc.nextLine(); // Limpeza de buffer: consome o "\n" que sobrou
String nome = sc.nextLine();
```

---

## 5. Scanner além do Teclado (Foco em Dados)

Como você está migrando para **Data Science**, o `Scanner` é útil para processar arquivos pequenos de forma rápida:

Java

```
File arquivo = new File("dados.csv");
Scanner leitor = new Scanner(arquivo); // Scanner lendo um arquivo!

while (leitor.hasNextLine()) {
    String linha = leitor.nextLine();
    // Processamento da linha...
}
leitor.close();
```

---

### Por que usar Scanner em vez de BufferedReader?

| **Característica** | **Scanner**                                | **BufferedReader**                          |
| ------------------ | ------------------------------------------ | ------------------------------------------- |
| **Parsing**        | Converte tipos automaticamente (`nextInt`) | Lê apenas Strings/Chars                     |
| **Performance**    | Mais lento (usa Regex pesadas)             | Muito mais rápido (buffer de memória)       |
| **Uso Ideal**      | Entrada de console e arquivos pequenos     | Grandes volumes de dados / Arquivos imensos |