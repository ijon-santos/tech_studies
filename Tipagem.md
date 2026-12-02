# 🔹 O que é tipagem (Typing)

**Tipagem** em linguagens de programação refere-se a **como uma linguagem trata os tipos de dados** (como inteiros, strings, booleanos, etc.) e **as regras de conversão ou verificação desses tipos**.

Ela define **como e quando os tipos são verificados**, influenciando segurança, performance e facilidade de programação.

---

# 🔹 Principais dimensões da tipagem

### 1. **Tipagem forte vs fraca**

- **Fortemente tipada:** tipos são rigorosamente respeitados. Operações entre tipos incompatíveis geram erro.
    
    - Exemplo Python: `"5" + 10` → ❌ `TypeError`
        
- **Fracamente tipada:** tipos podem ser convertidos automaticamente pelo interpretador, às vezes de forma implícita.
    
    - Exemplo JavaScript: `"5" + 10` → `"510"`
        

---

### 2. **Tipagem estática vs dinâmica**

- **Estática:** o tipo da variável é conhecido **em tempo de compilação** e não pode mudar.
    
    - Exemplo: Java, C
        
    
    `int x = 5; x = "abc"; // ❌ erro de compilação`
    
- **Dinâmica:** o tipo é determinado **em tempo de execução** e a mesma variável pode referenciar tipos diferentes.
    
    - Exemplo: Python
        
    
    `x = 5      # x é int x = "abc"  # agora x é string`
    

---

### 3. **Tipagem explícita vs implícita**

- **Explícita:** o programador declara o tipo da variável.
    
    - Exemplo: C, Java
        
- **Implícita:** a linguagem deduz o tipo automaticamente.
    
    - Exemplo: Python, JavaScript
        

---

### 4. **Tipagem nominativa vs estrutural**

- **Nominativa:** os tipos são compatíveis **somente se forem declarados do mesmo nome**.
    
    - Exemplo: Java, C
        
- **Estrutural:** tipos compatíveis **se a estrutura ou métodos forem compatíveis**, independentemente do nome.
    
    - Exemplo: TypeScript, Go
        

---

### 5. **Tipagem forte/dinâmica em Python**

- Python é **fortemente tipado** → tipos não se misturam sem conversão explícita.
    
- Python é **dinamicamente tipado** → o tipo é determinado em tempo de execução, e a mesma variável pode mudar de tipo.
    

Exemplo:

`x = 10         # int x = x + 5      # ok x = "texto"    # ok, tipo mudou dinamicamente x + 5          # ❌ TypeError, não pode somar string e int`

---

### 6. **Resumo visual**

|Característica|Python|Java|C|JavaScript|
|---|---|---|---|---|
|Forte/Fraca|Forte|Forte|Forte|Fraca|
|Estática/Dinâmica|Dinâmica|Estática|Estática|Dinâmica|
|Explícita/Implícita|Implícita|Explícita|Explícita|Implícita|
|Tipagem nominativa/estrutural|Nominativa|Nominativa|Nominativa|Estrutural|

---

✅ **Resumo como especialista:**  
**Tipagem** define como uma linguagem trata os tipos de dados, verifica compatibilidade e permite conversão. 