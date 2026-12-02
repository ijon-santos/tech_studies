# 🧾 1. Definição rigorosa

> **Underfitting ocorre quando um modelo de [[Machine Learning]] é simples demais ou mal treinado e não consegue capturar o padrão dos dados — nem no treino, nem em novos dados.**

---
# ⚙️ 2. Intuição simples

O modelo:

- não aprende o suficiente
- não entende a relação entre entrada e saída
### 📌 Resultado:

|Tipo de dado|Desempenho|
|---|---|
|treino|ruim|
|novos dados|ruim|

---
# 🧩 3. Exemplo prático

Prever preço de casas:

- modelo ideal → aprende padrões (tamanho, localização…)
- underfitting → ignora essas relações

👉 Exemplo extremo:

- usar uma linha reta para um problema altamente complexo

---
# 🔬 4. Representação conceitual

- modelo simples demais → linha “reta”
- realidade → comportamento complexo

👉 o modelo não acompanha os dados

---
# 🧠 5. Por que acontece

## 🔹 Modelo muito simples
- poucos parâmetros
- baixa capacidade
## 🔹 Pouco treinamento
- não convergiu
## 🔹 Features ruins
- dados pouco informativos
## 🔹 Regularização excessiva
- modelo “travado”

---
# ⚠️ 6. Consequências

## ❌ Baixa precisão

## ❌ Falha em capturar padrões

## ❌ Resultados inúteis

---
# 🧠 7. Conceito-chave

> Underfitting = modelo não aprendeu o suficiente

---
# 🔧 8. Como corrigir

## 🔹 Aumentar complexidade do modelo
- mais parâmetros
- redes mais profundas (em Deep Learning)
## 🔹 Treinar mais
- mais épocas
## 🔹 Melhorar features
- engenharia de atributos
## 🔹 Reduzir regularização
- permitir aprendizado

---
# ⚖️ 9. Underfitting vs [[Overfitting]]

|Problema|Descrição|
|---|---|
|Underfitting|modelo simples demais|
|Overfitting|modelo complexo demais|

---
# 🧠 10. Equilíbrio ideal

O objetivo é:

> encontrar o ponto onde o modelo **generaliza bem**

👉 nem simples demais  
👉 nem complexo demais

---

# 📊 11. Síntese técnica

> Underfitting é o fenômeno em que um modelo não consegue aprender os padrões dos dados devido à baixa complexidade ou treinamento insuficiente, resultando em desempenho ruim tanto no treino quanto em novos dados.

---

# 🚀 Insight profissional (muito importante)

> **Um modelo ruim pode ser tão simples que nem erra direito — ele simplesmente não aprende.**

---

# 🧩 Insight avançado

Underfitting geralmente aparece:

- no início do desenvolvimento
- em modelos mal configurados
- em dados mal preparados

---

👉 Resolver isso é o primeiro passo antes de lidar com overfitting.