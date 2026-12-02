**Builder** é a alternativa moderna e controlada ao uso indiscriminado de setters.

---

# 🧱 O QUE É O BUILDER PATTERN

O **Builder** é um padrão de criação que permite construir objetos complexos **passo a passo**, mantendo:

- legibilidade
- validação
- encapsulamento
- imutabilidade (quando bem aplicado)

---

# ❌ PROBLEMA QUE ELE RESOLVE

### Construtor telescópico (ilegível)

new Usuario("João", "email", 42, true, "Brasil");

👉 difícil de entender  
👉 fácil de errar ordem

---

### Setters (perigoso)

Usuario u = new Usuario();  
u.setNome("João");  
u.setEmail("email");

👉 objeto pode ficar inconsistente  
👉 sem validação central

---

# ✅ SOLUÇÃO: BUILDER

Usuario usuario = Usuario.builder()  
    .nome("João")  
    .email("joao@email.com")  
    .idade(42)  
    .ativo(true)  
    .build();

👉 legível  
👉 seguro  
👉 controlado

---

# 🔧 IMPLEMENTAÇÃO COMPLETA (PROFISSIONAL)

public class Usuario {  
  
    private final String nome;  
    private final String email;  
    private final int idade;  
  
    private Usuario(Builder builder) {  
        this.nome = builder.nome;  
        this.email = builder.email;  
        this.idade = builder.idade;  
    }  
  
    public static class Builder {  
        private String nome;  
        private String email;  
        private int idade;  
  
        public Builder nome(String nome) {  
            this.nome = nome;  
            return this;  
        }  
  
        public Builder email(String email) {  
            this.email = email;  
            return this;  
        }  
  
        public Builder idade(int idade) {  
            this.idade = idade;  
            return this;  
        }  
  
        public Usuario build() {  
            // validação centralizada  
            if (nome == null || nome.isBlank()) {  
                throw new IllegalArgumentException("Nome obrigatório");  
            }  
            return new Usuario(this);  
        }  
    }  
  
    public static Builder builder() {  
        return new Builder();  
    }  
}

---

# 🧠 DIFERENÇA CRÍTICA: SETTER vs BUILDER

|Aspecto|Setter|Builder|
|---|---|---|
|Mutabilidade|Alta|Controlada|
|Consistência|Fraca|Forte (no build)|
|Legibilidade|Média|Alta|
|Validação|Espalhada|Centralizada|
|Thread-safe|Não|Pode ser|

---

# 🔥 TÓPICOS AVANÇADOS

## 1. 🧊 Builder + Imutabilidade (padrão moderno)

- atributos `final`
- sem setters
- objeto nasce pronto

👉 padrão usado em empresas grandes

---

## 2. 🔐 Validação no build()

Centraliza regras:

if (idade < 0) throw new IllegalArgumentException();

👉 garante invariantes

---

## 3. 🧩 Builder com obrigatoriedade (step builder)

Força ordem de construção:

Usuario.builder()  
    .nome("João")   // obrigatório  
    .email("...")   // obrigatório  
    .build();

👉 evita objetos incompletos

---

## 4. 🔄 Builder + cópia (toBuilder)

Muito usado em sistemas imutáveis:

Usuario novo = usuario.toBuilder()  
    .nome("Novo Nome")  
    .build();

---

## 5. ⚙️ Lombok (atalho moderno)

Biblioteca: Project Lombok

@Builder  
public class Usuario { }

👉 gera tudo automaticamente

⚠️ Cuidado:

- perde controle fino
- pode esconder regras importantes

---

## 6. 🧪 Builder vs record (Java moderno)

public record Usuario(String nome, String email) {}

👉 Para casos simples:

- `record` > builder

👉 Para objetos complexos:

- builder ainda é superior

---

## 7. 🧠 Builder em APIs e DTOs

Muito usado com:

- APIs REST
- testes
- objetos grandes

---

# ⚠️ ERROS COMUNS

## ❌ Builder sem validação

vira só um “setter disfarçado”

---

## ❌ Builder para objetos simples

overengineering

---

## ❌ Misturar builder + setters

quebra o propósito

---

# 🚀 QUANDO USAR BUILDER

✔ Muitos parâmetros  
✔ Parâmetros opcionais  
✔ Regras de validação  
✔ Objetos imutáveis  
✔ Código crítico

---

# 🚫 QUANDO NÃO USAR

❌ Objetos simples (2–3 campos)  
❌ DTOs triviais  
❌ Quando `record` resolve

---

# 🧠 RESUMO SÊNIOR

- Builder substitui setters com segurança
- Centraliza construção e validação
- Permite imutabilidade real
- Melhora legibilidade drasticamente

---

# 💡 REGRA DE OURO

> Se seu objeto pode nascer inválido com setters, ele deveria usar Builder.