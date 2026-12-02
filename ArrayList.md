
Um **ArrayList**<span style="background:#fff88f"> é uma classe do Java</span> (parte do pacote `java.util`) que funciona como um **vetor dinâmico**  (lista dinâmica). Ele faz parte do **[[Java Collections Framework]]**.

Em termos simples: ele é um [[Arrays em Java]] que "sabe" crescer e diminuir de tamanho sozinho conforme você adiciona ou remove elementos. Enquanto no array comum você precisa dizer o tamanho logo de cara (ex: "quero 10 espaços"), o ArrayList começa vazio e vai se moldando à sua necessidade.

---
## 1. Como ele funciona por dentro?

O nome não é coincidência: o **ArrayList** usa um **Array** comum internamente para guardar os dados.

- Quando você cria um `ArrayList`, o Java reserva um pequeno espaço na memória.
- Quando esse espaço enche, o Java cria um **novo array maior**, copia todos os dados do antigo para o novo e descarta o antigo.
- Isso acontece de forma automática, sem você precisar mover um dedo.
---
## 2. Principais Diferenças do Array Comum

|**Recurso**|**Array Comum (String[])**|**ArrayList (ArrayList<String>)**|
|---|---|---|
|**Tamanho**|Fixo (Imutável após a criação).|Dinâmico (Ajusta-se conforme o uso).|
|**Inserção**|Você deve indicar o índice: `a[0] = "x"`.|Usa métodos simples: `lista.add("x")`.|
|**Remoção**|Difícil (sobra um "buraco" vazio).|Fácil: `lista.remove(0)` (reorganiza o resto).|
|**Tipos**|Aceita tipos primitivos (`int`, `char`).|**Só aceita Objetos** (`Integer`, `String`).|

---
# 3. Estrutura interna do ArrayList

Internamente o ArrayList possui apenas três campos principais:

`transient Object[ ] elementData;  
`int size;

Explicação:

`elementData → array interno  
`size → quantidade real de elementos  
`capacity → tamanho do array interno

Visualmente:

`ArrayList  
  
`size = 3  
  
`elementData:  
`[10][20][30][ ][ ][ ][ ][ ]

---
## 4. Comandos Essenciais (Operações [[CRUD]])

Para usar um ArrayList, você precisa instanciá-lo usando **Generics** (`<Type>`) para definir o que ele vai guardar:

[[Java]]

```
import java.util.ArrayList; // Importação necessária

ArrayList<String> carros = new ArrayList<>();

// 1. Adicionar (Create) => list.add(10)
carros.add("Fusca");
carros.add("Civic");

// 1.1. Adicionar no meio => list.add(1, 50)

// 2. Ler (Read) => list.get(5)
String primeiro = carros.get(0); // Pega o item no índice 0

// 3. Atualizar (Update) => list.set(5)
carros.set(1, "Corolla"); // Troca "Civic" por "Corolla"

// 4. Remover (Delete) => list.remove(5)
carros.remove(0); // Remove o "Fusca"

// 5. Tamanho => list.size()
int total = carros.size(); // No Array comum seria .length
```

---
# 5.  # Operações e complexidade

|operação|complexidade|
|---|---|
|get|O(1)|
|set|O(1)|
|add (fim)|O(1) amortizado|
|add (meio)|O(n)|
|remove|O(n)|
|contains|O(n)|
# Por que ArrayList é rápido

Porque usa **memória contígua** (array).

Isso traz vantagens:

`cache friendly  
`acesso direto  
`menos overhead

Mas também limitações.


---

## 4. Vantagens e Desvantagens

### ✅ Vantagens

- **Flexibilidade:** Você não precisa saber quantos itens terá no início.
    
- **Métodos Prontos:** Já vem com funções para buscar (`contains`), limpar (`clear`) e ordenar.
    
- **Integração:** Funciona perfeitamente com o ecossistema de Collections do Java.
    

### ❌ Desvantagens

- **Performance:** Para listas gigantescas com milhões de inserções no _meio_ da lista, ele pode ser lento (pois precisa "empurrar" todos os outros itens para o lado).
    
- **Memória:** Consome um pouco mais de memória que um array simples por lidar com objetos.

O ArrayList é:

estrutura de lista dinâmica  
baseada em array  
com acesso O(1)  
crescimento automático

Ele combina:

simplicidade  
performance  
baixo overhead