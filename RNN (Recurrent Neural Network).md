# 🧾 1. Definição rigorosa

> **RNN é uma arquitetura de rede neural projetada para processar dados sequenciais, mantendo uma “memória” do que já foi processado ao longo da sequência.**

---
# ⚙️ 2. Ideia central

Diferente de outras redes:

> **RNN considera a ordem dos dados e o contexto anterior**

x₁ → x₂ → x₃ → ... → xₙ  
     ↑ memória acumulada

---
# 🧩 3. Elementos principais

## 🔹 Entrada sequencial
- texto, áudio, séries temporais
## 🔹 Estado oculto (hidden state)
- memória interna da rede
## 🔹 Saída
- previsão baseada no contexto
---
# 🔬 4. Como funciona

A cada passo:

estado atual = f(entrada atual + estado anterior)

👉 Ou seja:

- o passado influencia o presente
---
# 🧠 5. Intuição prática
Frase:

> “O gato subiu no …”

👉 A RNN usa o contexto para prever:
- “telhado”
- “sofá”
---
# 🚀 6. Aplicações

#### 🔹 Processamento de Linguagem Natural
#### 🔹 Tradução automática
#### 🔹 Previsão de séries temporais
#### 🔹 Reconhecimento de fala
---
# ⚠️ 7. Problemas clássicos
#### ❌ [[Vanishing Gradient]]
#### ❌ [[Exploding Gradient]]
#### ❌ Dificuldade com dependências longas

👉 Resultado:
- memória curta

---
# 🧠 8. Evoluções importantes

## 🔹 [[LSTM]]
- resolve memória longa
## 🔹 [[GRU]]
- mais eficiente

---
# 🧠 9. Limitação estrutural

RNN processa:

> **sequencialmente (lento)**

👉 Diferente de [[Transformers]]

- processamento paralelo

---
# 🚀 10. Situação atual

RNN foi dominante, mas hoje:

👉 muitas aplicações migraram para:

- Transformers

Exemplo:
- GPT
---
# 📊 11. Comparação

| Arquitetura                            | Ponto forte     |
| -------------------------------------- | --------------- |
| RNN                                    | sequência       |
| [[Convolutional Neural Network (CNN)]] | imagem          |
| Transformer                            | contexto global |

---
# 📊 12. Síntese técnica

> RNN é uma rede neural profunda projetada para dados sequenciais, utilizando estados internos para capturar dependências temporais entre elementos da sequência.

---
# 🚀 Insight profissional

> **RNN introduziu o conceito de memória em redes neurais.**

---
# 🧩 Insight avançado

Ainda faz sentido usar RNN quando:

- dados são pequenos
- latência é crítica
- arquitetura simples é suficiente
---
👉 Caso contrário, hoje o padrão é Transformer.