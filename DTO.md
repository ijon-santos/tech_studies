DTO é um conceito fundamental em arquitetura — simples na superfície, mas com implicações profundas quando bem utilizado.

---

# 📦 O QUE É DTO (Data Transfer Object)

DTO (**Data Transfer Object**) é um objeto cujo propósito é **transportar dados entre camadas, sistemas ou processos**, sem conter lógica de negócio relevante.

👉 Ele é um **container de dados estruturado**.

---

# 🧠 DEFINIÇÃO PROFISSIONAL

> Um DTO é um objeto **anêmico**, projetado para **serialização, transporte e desacoplamento**, geralmente contendo apenas atributos + getters/setters.

---

# 🔧 EXEMPLO PRÁTICO

public class UsuarioDTO {  
    private String nome;  
    private String email;  
  
    public String getNome() { return nome; }  
    public String getEmail() { return email; }  
}

👉 Sem regras de negócio  
👉 Sem validações complexas  
👉 Sem comportamento rico

---

# 🎯 PARA QUE SERVE (USO REAL)

## 1. 🔄 Comunicação entre camadas

Controller → Service → Repository

- Controller recebe um DTO
- Service transforma em entidade
- Repository salva

---

## 2. 🌐 APIs (principal uso hoje)

Em frameworks como Spring Framework:

- DTO = payload de entrada/saída (JSON)
- Evita expor entidade interna

---

## 3. 🧱 Desacoplamento

Você não quer expor sua entidade de domínio diretamente:

// ❌ ruim  
public Usuario getUsuario()  
  
// ✅ correto  
public UsuarioDTO getUsuario()

---

# ⚠️ PROBLEMA QUE O DTO RESOLVE

## 🔥 Vazamento de domínio

Sem DTO:

- você expõe estrutura interna
- quebra encapsulamento
- cria dependência forte entre camadas

---

# 🧬 DTO vs ENTIDADE (diferença crítica)

|Característica|DTO|Entidade|
|---|---|---|
|Objetivo|Transporte|Regra de negócio|
|Lógica|Nenhuma ou mínima|Rica|
|Mutabilidade|Geralmente mutável|Controlada|
|Uso|API / integração|Domínio|
|Persistência|Não|Sim (JPA, etc.)|

---

# 🧠 EXEMPLO COMPLETO (FLUXO REAL)

// DTO (entrada da API)  
public class CriarUsuarioDTO {  
    public String nome;  
    public String email;  
}

// Entidade (domínio)  
public class Usuario {  
    private String nome;  
  
    public Usuario(String nome) {  
        if (nome == null) throw new IllegalArgumentException();  
        this.nome = nome;  
    }  
}

// Conversão  
Usuario usuario = new Usuario(dto.nome);

---

# 🔄 MAPEAMENTO (DTO ↔ ENTIDADE)

## Manual

new Usuario(dto.getNome())

## Automático (usado em produção)

Biblioteca: MapStruct

👉 Gera código de conversão em tempo de compilação

---

# 🧪 TIPOS DE DTO (AVANÇADO)

## 1. 📥 Request DTO

Entrada da API

CriarUsuarioDTO

---

## 2. 📤 Response DTO

Saída da API

UsuarioResponseDTO

---

## 3. 🔁 DTO de integração

Entre sistemas/microserviços

---

## 4. 📊 DTO de projeção

Consulta otimizada (sem entidade completa)

---

# ⚠️ ERROS COMUNS

## ❌ 1. Colocar lógica no DTO

DTO não é domínio

---

## ❌ 2. Usar entidade como DTO

Vaza estrutura interna

---

## ❌ 3. DTO gigante (God Object)

Muitos campos → difícil manutenção

---

## ❌ 4. Getter/setter para tudo sem critério

Volta ao problema de encapsulamento

---

# 🚀 TÓPICOS MODERNOS

## 🧊 1. DTO imutável (melhor prática atual)

public record UsuarioDTO(String nome, String email) {}

👉 `record` (Java 16+)

- mais seguro
- menos boilerplate
- ideal para DTO

---

## ⚡ 2. DTO + validação

Com Spring Framework:

public class CriarUsuarioDTO {  
    @NotNull  
    private String nome;  
}

---

## 🧩 3. DTO como contrato de API

👉 Se você mudar o DTO:

- pode quebrar clientes
- exige versionamento (v1, v2)

---

# 🧠 RESUMO SÊNIOR

- DTO = transporte de dados, não lógica
- Serve para **desacoplar camadas**
- Protege o domínio
- Muito usado em APIs
- Hoje → preferir **imutável (record)**