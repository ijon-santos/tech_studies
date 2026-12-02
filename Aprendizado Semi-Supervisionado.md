# 🧾 1. Definição rigorosa

> **Aprendizado semi-supervisionado é um tipo de [[Machine Learning]] que utiliza uma pequena quantidade de dados rotulados combinada com uma grande quantidade de dados não rotulados para treinar modelos.**

---
# ⚙️ 2. Ideia central

Poucos dados rotulados + Muitos dados não rotulados → Melhor modelo
👉 Ele fica entre:
- [[Aprendizado Supervisionado]]  (tem rótulos)
- [[Aprendizado Não Supervisionado]] (não tem rótulos)

---
# 🧩 3. Intuição simples

Imagine:
- 1.000.000 de imagens
- apenas 1.000 com rótulos

👉 Em vez de ignorar o resto:

> o modelo usa TODAS as imagens para aprender melhor

---
# 🔬 4. Como funciona (conceitual)

1. aprende com dados rotulados
2. identifica padrões nos não rotulados
3. refina o modelo com ambos
---
# 🧠 5. Técnicas comuns

## 🔹 [[Pseudo-labeling]]
- o modelo cria rótulos para dados não rotulados
## 🔹 [[Consistency Regularization]]
- força previsões consistentes
## 🔹 [[Graph-based Methods]]
- usa relações entre dados
## 🔹 [[Autoencoders (em Deep Learning)]]
- aprendem representações

---
# 🚀 6. Quando usar

#### ✔️ Dados rotulados são caros
#### ✔️ Muitos dados não rotulados disponíveis
#### ✔️ Problemas reais (visão, NLP, etc.)

---
# ⚠️ 7. Desafios

#### ❌ Rótulos incorretos (pseudo-labels)

#### ❌ Complexidade maior

#### ❌ Sensível à qualidade dos dados

---
# 🧠 8. Comparação geral

| Tipo                | Dados rotulados | Dados não rotulados |
| ------------------- | --------------- | ------------------- |
| Supervisionado      | ✔️              | ❌                   |
| Não supervisionado  | ❌               | ✔️                  |
| Semi-supervisionado | ✔️              | ✔️                  |

---
# 🔗 9. Onde é muito usado

- [[Visão Computacional]]
- [[NLP (Natural Language Processing)]]
- reconhecimento de voz
- sistemas com poucos dados rotulados

---
# 📊 10. Síntese técnica

> Aprendizado semi-supervisionado combina dados rotulados e não rotulados para melhorar o desempenho de modelos, sendo especialmente útil quando a rotulação é cara ou limitada.

# 🚀 Insight profissional (muito importante)

> **Dados não rotulados são abundantes — saber usá-los é vantagem competitiva.**

# 🧩 Insight avançado

Grande parte da IA moderna (inclusive LLMs) usa ideias próximas disso:

- pré-treinamento massivo (sem rótulos)
- ajuste fino supervisionado

👉 Ou seja:

> semi-supervisionado é um dos pilares da IA atual