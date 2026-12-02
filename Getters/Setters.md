# 🔧 O QUE SÃO SETTERS

Setters são métodos que **modificam o estado interno** de um objeto.

public class Conta {  
    private double saldo;  
  
    public void setSaldo(double saldo) {  
        this.saldo = saldo;  
    }  
}

👉 Eles dão **poder de escrita** sobre o objeto.

---

# ⚠️ PROBLEMA CENTRAL: SETTER QUEBRA ENCAPSULAMENTO

Assim como getters, setters mal usados transformam sua classe em um **“saco de dados” (anemic model)**.

conta.setSaldo(-1000); // 💥 estado inválido possível

👉 Você perde:

- controle de invariantes
- segurança de domínio
- previsibilidade

---

# 🧠 VISÃO PROFISSIONAL

> Setter é uma operação perigosa — deve ser usado com **extrema intenção**, não por padrão.

---

# ❌ ANTI-PADRÃO CLÁSSICO

class Usuario {  
    private String nome;  
  
    public void setNome(String nome) {  
        this.nome = nome;  
    }  
}

👉 Isso permite qualquer estado:

- `null`
- vazio
- inválido

---

# ✅ ABORDAGEM CORRETA: MÉTODOS DE DOMÍNIO

Substitua setters por métodos que **expressam intenção + regra de negócio**:

public void alterarNome(String novoNome) {  
    if (novoNome == null || novoNome.isBlank()) {  
        throw new IllegalArgumentException("Nome inválido");  
    }  
    this.nome = novoNome;  
}

👉 Agora você:

- valida
- protege invariantes
- centraliza regras

---

# 🔐 INVARIANTES (CONCEITO CHAVE)

Invariantes = regras que **sempre devem ser verdadeiras**

Exemplo:

- saldo nunca negativo
- idade ≥ 0
- email válido

👉 Setter simples geralmente **viola invariantes**

---

# 🧱 QUANDO USAR SETTERS (CASOS LEGÍTIMOS)

## ✔ 1. DTOs

DTOs existem para transporte → setters são aceitáveis

class UsuarioDTO {  
    private String nome;  
    public void setNome(String nome) { this.nome = nome; }  
}

---

## ✔ 2. Frameworks (ORM/serialização)

Frameworks como Spring Framework e JPA:

- precisam de setters para hidratar objetos

---

## ✔ 3. Objetos de configuração

config.setTimeout(5000);

👉 Sem regras complexas → aceitável

---

# 🚫 QUANDO EVITAR SETTERS

## ❌ Entidades de domínio

## ❌ Objetos com regras de negócio

## ❌ Classes críticas (financeiro, segurança, etc.)

---

# 🧊 ALTERNATIVA MODERNA: IMUTABILIDADE

🔥 Melhor prática atual

Sem setters:

public final class Usuario {  
    private final String nome;  
  
    public Usuario(String nome) {  
        if (nome == null) throw new IllegalArgumentException();  
        this.nome = nome;  
    }  
}

👉 Para “alterar”:

- cria novo objeto

---

# 🔄 [[Builder Pattern]] (SUBSTITUTO DE SETTER)

Para objetos complexos:

Usuario usuario = new UsuarioBuilder()  
    .nome("João")  
    .email("joao@email.com")  
    .build();

👉 Mais seguro e legível

---

# ⚠️ SETTER PARCIAL (TÉCNICA AVANÇADA)

Permitir modificação controlada:

private int idade;  
  
public void atualizarIdade(int idade) {  
    if (idade < 0) throw new IllegalArgumentException();  
    this.idade = idade;  
}

👉 Setter com regra → aceitável

---

# 🧪 ENCAPSULAMENTO REAL vs ILUSÃO

// ❌ Ilusão de encapsulamento  
getX()  
setX()  
  
// ✅ Encapsulamento real  
comportamentos controlados

---

# 🚀 TÓPICOS AVANÇADOS

## 1. 🔁 Encadeamento (fluent setters)

public Usuario setNome(String nome) {  
    this.nome = nome;  
    return this;  
}

⚠️ Popular, mas:

- incentiva mutabilidade
- cuidado em domínio crítico

---

## 2. 🧩 Setters e concorrência (thread-safety)

Setters tornam objetos:

- mutáveis
- não thread-safe

👉 Em sistemas concorrentes → problema sério

---

## 3. 🧠 SETTER + DDD

No Domain-Driven Design:

- setters são quase sempre evitados
- substituídos por:
    - comandos
    - métodos ricos

---

## 4. ⚙️ SETTER + SERIALIZAÇÃO

Bibliotecas (Jackson, etc.) usam setters ou reflexão  
👉 às vezes você precisa deles por compatibilidade

---

# 🧠 RESUMO SÊNIOR

- Setter é ferramenta de **alto risco**
- Use apenas quando fizer sentido arquitetural
- Prefira:
    - construtores
    - métodos de domínio
    - imutabilidade
- DTO → pode usar
- Domínio → evite

---

# 💡 REGRA DE OURO

> Se você tem muitos setters, provavelmente seu modelo está pobre.