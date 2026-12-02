### 1️⃣ Definição

**PascalCase** é uma **convenção de nomeação** em que:

- **todas as palavras começam com letra maiúscula**
    
- **não existem espaços**
    
- **as palavras são concatenadas**
    

Exemplo:

UserName  
TotalPrice  
CalculateAverageScore  
CustomerAddress

Cada palavra inicia com **letra maiúscula**, formando uma sequência visual de palavras separadas.

---

# 2️⃣ Origem do Nome

O nome **PascalCase** deriva da linguagem **[[Pasca]]l**, criada por **[[Niklaus Wirth]]** em 1970.

Essa linguagem popularizou o uso de **identificadores compostos com inicial maiúscula**, principalmente para:

- tipos
    
- registros
    
- procedimentos
    
- estruturas de dados
    

Com o tempo, o estilo ficou associado ao nome da linguagem.

---

# 3️⃣ Contexto Histórico

Durante os anos **1970–1980**, linguagens tinham limitações:

- identificadores **não podiam conter espaços**
    
- uso de **caracteres especiais era limitado**
    
- programadores precisavam manter **legibilidade**
    

Surgiram então três estratégias principais:

1. juntar palavras
    
2. usar separadores (`_`)
    
3. usar **capitalização interna**
    

A terceira solução originou duas variantes:

- **camelCase**
    
- **PascalCase**
    

---

# 4️⃣ Estrutura Formal

PascalCase segue a estrutura:

CapitalizedWord + CapitalizedWord + CapitalizedWord

Exemplo:

CustomerOrder  
UserAccountBalance  
CalculateTotalPrice

Formalmente:

UppercaseFirstLetter + ConcatenatedWords

---

# 5️⃣ Diferença entre PascalCase e camelCase

|Convenção|Exemplo|
|---|---|
|camelCase|`userName`|
|PascalCase|`UserName`|

Diferença essencial:

- **camelCase** → primeira palavra minúscula
    
- **PascalCase** → primeira palavra maiúscula
    

---

# 6️⃣ Principais Aplicações

PascalCase é muito usado para **elementos estruturais da linguagem**.

### Classes

Exemplo em **[[Java]]**:

class UserAccount {  
}

---

### Tipos de dados

CustomerOrder  
PaymentTransaction  
FileManager

---

### Interfaces

Em linguagens orientadas a objetos:

PaymentService  
UserRepository  
AuthenticationProvider

---

### Componentes

Muito comum em frameworks modernos.

Exemplo em **[[JavaScript]]**:

UserProfile  
ShoppingCart  
LoginForm

---

# 7️⃣ Linguagens que usam PascalCase

PascalCase tornou-se padrão para **tipos e classes** em muitas linguagens.

### Principais linguagens

- [[Java]]
    
- [[C#]]
    
- [[TypeScript]]
    
- [[Swift]]
    
- [[Kotlin]]
    
- [[Dart]]
    

---

# 8️⃣ Exemplo prático

### Java

class BankAccount {  
  
    double Balance;  
  
    void Deposit(double Amount) {  
        Balance += Amount;  
    }  
  
}

---

### C#

public class CustomerOrder  
{  
    public decimal TotalPrice;  
}

---

# 9️⃣ Uso em Arquitetura de Software

PascalCase é muito usado para **nomes de entidades e componentes arquiteturais**.

Exemplos:

UserService  
PaymentGateway  
OrderRepository  
InvoiceGenerator

Isso aparece frequentemente em padrões de design.

Exemplo do **Design Patterns: Elements of Reusable Object-Oriented Software**.

---

# 🔟 Benefícios Técnicos

### Alta legibilidade

Separação clara entre palavras.

---

### Padrão universal para tipos

Em muitas linguagens:

- **Tipos → PascalCase**
    
- **variáveis → camelCase**
    

---

### Melhor organização semântica

Ajuda a diferenciar:

userName        (variável)  
UserName        (classe ou tipo)

---

# 1️⃣1️⃣ Desvantagens

### Pode gerar nomes longos

CalculateAverageTemperatureOfSensor

---

### Não é ideal para variáveis pequenas

Por isso muitas linguagens preferem camelCase para variáveis.

---

# 1️⃣2️⃣ Uso em Frameworks Modernos

PascalCase é padrão para **componentes de UI**.

Exemplo no **[[React]]**:

<UserProfile />  
<ShoppingCart />  
<LoginForm />

---

# 1️⃣3️⃣ Relação com [[Programação Orientada a Objetos]]

Em **POO**, classes representam **entidades conceituais**.

PascalCase ajuda a identificá-las imediatamente:

User  
Account  
Transaction  
OrderItem

Isso melhora a **semântica do código**.

---

# 1️⃣4️⃣ Comparação com outras convenções

|Estilo|Exemplo|
|---|---|
|PascalCase|UserAccount|
|camelCase|userAccount|
|snake_case|user_account|
|kebab-case|user-account|

---

# 1️⃣5️⃣ Resumo Técnico

**PascalCase** é uma convenção de nomeação caracterizada por:

- todas as palavras iniciando com **maiúscula**
    
- ausência de separadores
    
- forte uso em **classes e tipos**
    

Origem:

- linguagem **Pascal**
    
- década de **1970**
    

Estrutura:

WordWordWord

Exemplo:

UserAccount  
OrderService  
PaymentGateway