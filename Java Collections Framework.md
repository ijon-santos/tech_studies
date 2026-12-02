O **Framework de Collections** do Java é um sistema de armazenamento inteligente. Ele oferece estruturas de dados muito mais flexíveis para manipular grupos de objetos.

As Collections estão no pacote `java.util` e são divididas principalmente em três grandes "famílias" (interfaces).

---

## 1. A Hierarquia das Collections

Quase todas as coleções herdam da interface `Collection`, exceto os Mapas.

### A. List (Lista)

É a mais comum. Mantém a **ordem de inserção** e permite **elementos duplicados**.

- **[[ArrayList]]:** Rápido para leitura (busca por índice), mas lento para remover itens do meio.
    
- **LinkedList:** Ótimo para adicionar ou remover itens frequentemente, pois funciona como uma corrente de elos.
    

### B. Set (Conjunto)

Ideal para quando você **não quer duplicatas**. Se você tentar adicionar "Java" duas vezes, ele ignora a segunda.

- **HashSet:** Muito rápido, mas não garante nenhuma ordem.
    
- **TreeSet:** Mantém os elementos em ordem alfabética ou numérica natural.
    

### C. Queue (Fila)

Segue a regra do "Primeiro a entrar, primeiro a sair" (FIFO). Útil para sistemas de agendamento ou processamento de tarefas.

---

## 2. Map (Mapas ou Dicionários)

Embora o `Map` não herde diretamente de `Collection`, ele faz parte do framework. Ele armazena pares de **Chave e Valor**.

- Exemplo: Um CPF (Chave) associado a um Nome (Valor).
    
- **HashMap:** O mais usado, busca valores instantaneamente através da chave.
    

---

## 3. Comparativo Rápido

|**Estrutura**|**Permite Duplicados?**|**Ordenado?**|**Acesso Principal**|
|---|---|---|---|
|**ArrayList**|Sim|Pela inserção|Índice (0, 1, 2...)|
|**HashSet**|Não|Não|Pelo próprio objeto|
|**TreeSet**|Não|Ordem Natural|Pelo próprio objeto|
|**HashMap**|Chaves não, Valores sim|Não|Pela Chave|

---

## 4. Exemplo Prático com ArrayList

Diferente do vetor, você não precisa definir o tamanho inicial:

Java

```
import java.util.ArrayList;
import java.util.Collections;

ArrayList<String> frutas = new ArrayList<>();
frutas.add("Maçã");
frutas.add("Banana");
frutas.add("Morango");

frutas.remove("Banana"); // Remove pelo valor ou índice
System.out.println(frutas.get(0)); // Acessa a posição 0

Collections.sort(frutas); // Coloca em ordem alfabética facilmente
```

---

## 5. Generics (`< >`)

Você deve ter reparado no `<String>` acima. Isso é chamado de **Generics**. Ele serve para dizer ao Java: "Esta lista aceita _apenas_ Strings". Isso evita erros em tempo de execução e torna o código muito mais seguro e limpo.

> **Dica de Performance:** Sempre que puder, use a interface no lado esquerdo da declaração:
> 
> `List<String> lista = new ArrayList<>();`
> 
> Isso facilita trocar a implementação (de ArrayList para LinkedList, por exemplo) sem quebrar o resto do código.