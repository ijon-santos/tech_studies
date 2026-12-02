# 🔎 O QUE SÃO GETTERS (VISÃO TÉCNICA)

<span style="background:#fff88f">Getters são métodos públicos que expõem o estado interno de um objeto de forma controlada.</span>

public class Conta {  
    private double saldo;  
  
    public double getSaldo() {  
        return saldo;  
    }  
}

👉 <span style="background:#fff88f">Eles são parte da **interface pública** da classe.</span>

---

# ⚠️ ERRO CLÁSSICO: GETTER ≠ ENCAPSULAMENTO

<span style="background:#fdbfff">Ter getters **não significa** que você está encapsulando corretamente.</span>

### Problema:

Você está expondo o estado → permitindo <span style="background:#fff88f">acoplamento externo</span>

if (conta.getSaldo() > 0) {  
    // lógica fora da classe  
}

👉 Isso cria:

- lógica espalhada
- violação de responsabilidade
- código frágil

---

# ✅ ABORDAGEM PROFISSIONAL: COMPORTAMENTO > ESTADO

Substitua getters por métodos de domínio sempre que possível:

// ❌ estilo anêmico  
double saldo = conta.getSaldo();  
  
// ✅ estilo orientado a objeto  
if (conta.temSaldoPositivo()) { ... }

---

# 🧠 TIPOS DE GETTERS (NÍVEL AVANÇADO)

## 1. 📦 Getter simples (pass-through)

Retorna diretamente o atributo

public String getNome()

✔ OK para [[DTO]]s e objetos simples

---

## 2. 🧮 Getter derivado (computed)

Calcula valor com base no estado interno

public double getSaldoComImposto() {  
    return saldo * 0.95;  
}

👉 Excelente uso — não expõe estado bruto

---

## 3. 🔒 Getter defensivo (defensive copy)

🔥 Muito importante

Evita que objetos mutáveis sejam alterados externamente:

public List<String> getItens() {  
    return new ArrayList<>(itens);  
}

👉 Sem isso:

- você perde controle do estado interno
- quebra encapsulamento silenciosamente


## 4. 🚫 Getter bloqueado (não expor)

Às vezes o melhor getter é **não existir**

// NÃO expor:  
private String senha;

👉 Segurança e integridade

---

# ⚠️ PROBLEMA CRÍTICO: EXPOSIÇÃO DE OBJETOS MUTÁVEIS

public List<String> getItens() {  
    return itens; // ❌ perigoso  
}

Quem chama pode fazer:

conta.getItens().clear();

💥 Estado corrompido sem controle

---

# 🧱 PADRÃO MODERNO: IMUTABILIDADE

Se o objeto é imutável:

- getters são seguros
- não há risco de alteração externa

public List<String> getItens() {  
    return Collections.unmodifiableList(itens);  
}

---

# 🔄 GETTERS EM DIFERENTES CONTEXTOS

## ✔ DTOs (Data Transfer Objects)

👉 Pode usar getters livremente

class UsuarioDTO {  
    private String nome;  
    public String getNome()  
}

✔ Sem lógica → ok expor estado

---

## ⚠️ Entidades de domínio (DDD)

👉 Evite getters excessivos

- Prefira métodos de comportamento
- Proteja invariantes

---

## ✔ Frameworks (ex: Spring Framework)

Getters são necessários para:

- serialização (JSON)
- ORM (JPA/Hibernate)

---

# 🔬 CONVENÇÕES E PADRÕES

## JavaBeans

- `getX()` para tipos comuns
- `isX()` para boolean

public boolean isAtivo()

---

## Lombok (atalho moderno)

Biblioteca: Project Lombok

@Getter  
private String nome;

⚠️ Cuidado:

- pode incentivar exposição excessiva
- perde controle fino

---

# 🚀 BOAS PRÁTICAS DE ALTO NÍVEL

### ✔ 1. Não exponha coleções mutáveis

Use cópia ou imutabilidade

---

### ✔ 2. Evite getters para tudo

Pergunte:  
👉 "Esse dado precisa ser externo?"

---

### ✔ 3. Prefira intenção semântica

getSaldo()        ❌  
podeSacar(valor)  ✅

---

### ✔ 4. Pense em API pública

Getters são contratos

👉 depois de expostos, difíceis de remover

---

### ✔ 5. Use getters para leitura, não controle

Evite lógica externa baseada em estado interno

---

# 🧠 RESUMO SÊNIOR

- Getter não é obrigatório
- Getter mal usado = quebra encapsulamento
- Prefira comportamento ao invés de estado
- Proteja objetos mutáveis
- Em DDD, getters devem ser mínimos e intencionais