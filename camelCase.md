### 1️⃣ Definição

**camelCase** é uma **convenção de nomeação (naming convention)** em que:

- a **primeira palavra começa com letra minúscula**
    
- **cada palavra subsequente começa com letra maiúscula**
    
- **não há espaços nem separadores**
    

Exemplo:

userName  
totalPrice  
calculateAverageScore

O nome vem da aparência visual semelhante às **corcovas de um camelo**.

---

# 2️⃣ Origem Histórica

A convenção camelCase surgiu **na década de 1970** junto com a evolução das linguagens estruturadas.

Principais fatores históricos:

1. **Linguagens não permitiam espaços em identificadores**
    
2. Programadores precisavam separar palavras
    
3. Usar **maiúsculas internas** tornou-se uma solução legível
    

Os primeiros ambientes onde essa prática começou a aparecer:

- **[[Smalltalk]]**
    
- **[[C]]**
    

Mas foi em **Smalltalk (anos 70)** que camelCase se consolidou como padrão.

Smalltalk influenciou diretamente linguagens posteriores como:

- **[[Java]]**
    
- **[[JavaScript]]**
    
- **[[Objective-C]]**
    

---

# 3️⃣ Criador

Não existe um **criador único oficialmente reconhecido**.

O estilo emergiu gradualmente dentro da comunidade de desenvolvimento de **Smalltalk**, liderada por pesquisadores do **[[Xerox PARC]]**.

Entre os principais pioneiros desse ambiente estavam:

- [[Alan Kay]]
    
- [[Dan Ingalls]]
    
- [[Adele Goldberg]]
    

Esses pesquisadores criaram a cultura de código altamente legível que popularizou o camelCase.

---

# 4️⃣ Motivo da Criação

O camelCase surgiu para resolver **três problemas fundamentais da programação**.

### 1. Linguagens não permitiam espaços

Exemplo inválido:

user name

Era necessário algo como:

username

Mas isso prejudicava a leitura.

---

### 2. Legibilidade

Compare:

calculateaveragescore

versus

calculateAverageScore

O segundo é muito mais legível.

---

### 3. Limitações de caracteres

Algumas linguagens antigas evitavam:

- hífens
    
- espaços
    
- símbolos
    

Logo, a **capitalização interna** virou solução natural.

---

# 5️⃣ Estrutura Formal

CamelCase segue esta regra:

palavra + Palavra + Palavra

Formalmente:

lowercaseWord + CapitalizedWord + CapitalizedWord

Exemplo:

customerAddress  
orderTotalPrice  
calculateUserBalance

---

# 6️⃣ Tipos de Camel Case

### lower camel case

Primeira palavra minúscula.

userName  
orderTotal

Este é o **camelCase verdadeiro**.

---

### Upper Camel Case

Primeira palavra maiúscula.

UserName  
OrderTotal

Este estilo é conhecido como **PascalCase**.

---

# 7️⃣ Principais Aplicações

camelCase é amplamente usado para:

### Variáveis

userAge  
accountBalance  
totalItems

---

### Métodos / funções

calculateTotal()  
getUserName()  
sendEmail()

---

### Propriedades de objetos

user.firstName  
order.totalPrice

---

# 8️⃣ Linguagens que usam camelCase

camelCase é padrão em muitas linguagens modernas.

### Linguagens principais

- [[Java]]
    
- [[JavaScript]]
    
- [[C#]]
    
- [[Kotlin]]
    
- [[Swift]]
    

---

### Exemplo em Java

int userAge = 25;  
  
double calculateTotalPrice() {  
    return price * quantity;  
}

---

# 9️⃣ Benefícios Técnicos

### Legibilidade

Separação clara entre palavras.

---

### Padronização

Equipes conseguem manter código consistente.

---

### Integração com IDEs

Ferramentas de refatoração entendem facilmente nomes camelCase.

---

### Escalabilidade

Projetos grandes dependem de nomenclaturas claras.

---

# 🔟 Problemas do camelCase

Apesar das vantagens, existem críticas.

### 1. Menos legível que snake_case em textos longos

calculateAverageTemperatureOfSensor

vs

calculate_average_temperature_of_sensor

---

### 2. Difícil em buscas simples

Alguns sistemas de busca não separavam palavras antes.

Hoje isso é menos relevante.

---

# 1️⃣1️⃣ Comparação com outras convenções

|Convenção|Exemplo|
|---|---|
|camelCase|userName|
|PascalCase|UserName|
|snake_case|user_name|
|kebab-case|user-name|

---

# 1️⃣2️⃣ Uso em APIs e [[JSON]]

camelCase tornou-se padrão em muitas APIs modernas.

Exemplo:

{  
  "userName": "Carlos",  
  "accountBalance": 3500  
}

Muito comum em sistemas baseados em **REST API**.

---

# 1️⃣3️⃣ Papel no Clean Code

A filosofia de código limpo popularizada por **Robert C. Martin** incentiva nomes:

- descritivos
    
- legíveis
    
- consistentes
    

camelCase ajuda nisso.

---

# 1️⃣4️⃣ Curiosidade

O termo **camelCase** começou a aparecer em documentações técnicas **nos anos 1990**, quando comunidades de programadores passaram a catalogar estilos de nomenclatura.

---

# 1️⃣5️⃣ Resumo Técnico

camelCase é:

- uma **convenção de nomeação**
    
- criada informalmente nos anos **70**
    
- consolidada em **Smalltalk**
    
- adotada por linguagens modernas
    
- usada principalmente para **variáveis e métodos**
    

Estrutura:

palavraPalavraPalavra

Exemplo:

calculateTotalPrice