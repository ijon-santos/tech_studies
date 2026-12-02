# 🧠 1. Definição rigorosa

> **Criptografia é a área da ciência da computação e da matemática que estuda técnicas para proteger informação por meio de transformação de dados, garantindo segurança na comunicação.**
---
# 🔐 2. Objetivos fundamentais (os 4 pilares)

## 🔹 Confidencialidade
- Só quem tem autorização pode ler
---
## 🔹 Integridade
- Garantia de que os dados não foram alterados
---
## 🔹 Autenticidade
- Verificação da identidade do remetente
---
## 🔹 Não repúdio
- Impede que alguém negue uma ação
---
# 🧩 3. Conceito central

Criptografia transforma:
Texto original ([[plaintext]]) → Texto cifrado ([[ciphertext]])
Usando:
- [[Algoritmos]]
- chaves
---
# ⚙️ 4. Tipos principais de criptografia
## 🔹 1. [[Criptografia simétrica]]
> Usa a mesma chave para criptografar e descriptografar
### ✔️ Vantagens
- rápida
- eficiente
### ❌ Problema
- como compartilhar a chave com segurança?
## 🔹 2. [[Criptografia assimétrica]] (chave pública)
> Usa duas chaves:
- 🔑 chave pública → criptografar
- 🔐 chave privada → descriptografar
### Exemplo clássico:
- [[RSA]]
### ✔️ Vantagem
- resolve o problema de troca de chaves
### ❌ Desvantagem
- mais lenta
## 🔹 3. [[Hash criptográfico]]
> Função que transforma dados em um valor fixo
Exemplo:
- [[SHA-256]]
### Características:
- irreversível
- determinístico
- sensível a pequenas mudanças
---
# 🔬 5. Como funciona (visão simplificada)
### 🔹 Criptografia:
mensagem + chave → mensagem cifrada
### 🔹 Descriptografia:
mensagem cifrada + chave → mensagem original

---
# 🧠 6. Fundamentos matemáticos
Criptografia moderna usa:
- teoria dos números
- álgebra modular
- probabilidade
- funções unidirecionais
👉 Exemplo:
- RSA usa fatoração de números grandes
---
# ⚠️ 7. Segurança real (ponto crítico)
Criptografia não depende de “segredo do algoritmo”:
> Depende da **dificuldade computacional de quebrar o sistema**

👉 Exemplo:
- fatorar números grandes é computacionalmente caro
---
# 🧩 8. Aplicações práticas
Criptografia está em:
- [[HTTPS]] (internet segura)
- bancos
- cartões
- blockchain
- senhas
- mensagens (WhatsApp)
---
# 🧠 9. Conexão histórica
Durante a:
- [[Segunda Guerra Mundial]]
Foi usada a máquina:
- [[máquina Enigma]]Enigma
Que foi quebrada por:
- [[Alan Turing]]
👉 Isso acelerou a computação moderna.
---
# ⚡ 10. Criptografia vs IA
### Criptografia:
- foco em segurança
- matemática rigorosa
### IA:
- foco em aprendizado
- probabilístico

👉 Mas se conectam em:
- segurança de dados
- privacidade
- proteção de modelos

---
# 📊 11. Síntese técnica

> Criptografia é o uso de transformações matemáticas para garantir segurança da informação, protegendo dados contra acesso, alteração ou falsificação.
---
# 🚀 Insight profissional (nível alto)
A regra de ouro:
> **Segurança não depende de esconder o sistema — depende da força matemática dele**
---
# 🧩 Estrutura ideal para suas anotações

Use:
- Definição
- Objetivos (CIA + não repúdio)
- Tipos (simétrica, assimétrica, hash)
- Algoritmos
- Aplicações
- Limitações