# 🧾 1. Definição

> **Aprendizado supervisionado é um tipo de [[Machine Learning]] em que o modelo aprende a partir de dados rotulados (entrada + saída correta).**

# ⚙️ 2. Ideia central

O modelo recebe exemplos do tipo:

Entrada → Saída correta

E aprende uma função:

f(x) = y

### 📌 Exemplo simples:

- Entrada: dados de um cliente
- Saída: “inadimplente” ou “não inadimplente”

👉 O modelo aprende com base nesses pares.

---

# 🧩 3. Componentes

## 🔹 Dados de entrada (features)

- variáveis explicativas
## 🔹 Rótulos (labels)

- resposta correta
## 🔹 Modelo

- algoritmo que aprende o padrão

## 🔹 Função de perda

- mede o erro

---

# 🔬 4. Como funciona (processo)

1. alimentar dados rotulados
2. fazer previsões
3. comparar com o valor real
4. ajustar parâmetros

👉 Loop contínuo até minimizar erro

---

# 🧠 5. Principais tipos de problemas

## 🔹 Classificação

> prever categorias

Ex:

- spam / não spam

## 🔹 Regressão

> prever valores numéricos

Ex:

- preço de imóvel

---

# 🚀 6. Algoritmos comuns

- [[Regressão Linear]]
- [[Regressão Logística]]
- [[Árvores de Decisão]]
- [[Random Forest]]
- [[SVM (Support Vector Machine)]]
- [[Redes Neurais]]

---

# 📊 7. Exemplo prático

Sistema de crédito:

- entrada → renda, idade, histórico
- saída → risco de inadimplência

---

👉 modelo aprende com dados históricos

---

# ⚠️ 8. Vantagens

## ✔️ Alta precisão (com bons dados)

## ✔️ Fácil de avaliar

## ✔️ Aplicável em muitos problemas

---

# ❌ 9. Limitações

## ❌ Precisa de dados rotulados

## ❌ Custo de rotulação alto

## ❌ Pode sofrer overfitting

---

# 🧠 10. Conceitos importantes

## 🔹 [[Overfitting]]

- aprende demais os dados
## 🔹 [[Underfitting]]

- aprende pouco
## 🔹 [[Generalização]]

- capacidade de funcionar em novos dados
---


# 🔗 11. Relação com outras áreas

Ligado a:

- Deep Learning
- Processamento de Linguagem Natural
- visão computacional

---

# 📊 12. Síntese técnica

> Aprendizado supervisionado é o processo de treinar modelos com dados rotulados para aprender uma função que mapeia entradas para saídas, sendo uma das abordagens mais utilizadas em machine learning.

---

# 🚀 Insight profissional (muito importante)

> **A qualidade do modelo depende mais dos dados do que do algoritmo.**

---

# 🧩 Insight avançado

Supervisionado é a base de:

- scoring de crédito
- detecção de fraude
- sistemas de recomendação
- IA corporativa