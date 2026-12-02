# 🧾 1. Definição rigorosa

> **Acurácia é a proporção de previsões corretas feitas por um modelo de Machine Learning em relação ao total de previsões.**

---
# ⚙️ 2. Fórmula

![[Pasted image 20260418112344.png]]
---
# 🧩 3. Intuição simples

> “De tudo que o modelo previu, quantas ele acertou?”

### 📌 Exemplo:

- 100 previsões
- 90 corretas

👉 Acurácia = **90%**

---
# 🧠 4. Matriz de confusão (base da acurácia)

Para problemas de classificação:

![[Pasted image 20260418112434.png]]

## 🔹 Fórmula expandida:

![[Pasted image 20260418112457.png]]

---
# ⚠️ 5. Limitação crítica (muito importante)

Acurácia pode enganar.
### 📌 Exemplo clássico:

Detecção de fraude:

- 99% das transações são normais
- modelo prevê “não fraude” sempre

👉 Acurácia = **99%**

❌ Mas o modelo é inútil

---
# 🧠 6. Quando usar acurácia

## ✔️ Dados balanceados

## ✔️ Classes com importância similar

---
# ❌ 7. Quando NÃO usar

## ❌ Dados desbalanceados

## ❌ Problemas críticos (fraude, saúde)

---
# 🔗 8. Métricas complementares

Para corrigir limitações:
## 🔹 [[Precisão]] (Precision)
- dos positivos previstos, quantos são corretos
## 🔹 [[Recall]] (Sensibilidade)

- dos positivos reais, quantos foram detectados
## 🔹 [[F1-score]]
- equilíbrio entre precisão e recall

---
# 🧠 9. Relação com generalização

Ligado a:
- [[Generalização]]

👉 Acurácia deve ser medida em:
- dados de teste (não só treino)
---
# 📊 10. Síntese técnica

> Acurácia é uma métrica de avaliação que mede a proporção de previsões corretas de um modelo, sendo simples e intuitiva, porém limitada em cenários com dados desbalanceados.
---
# 🚀 Insight profissional (muito importante)

> **Alta acurácia não significa bom modelo.**
---
# 🧩 Insight avançado

Profissionais não confiam só em acurácia — eles analisam:

- matriz de confusão
- trade-offs
- custo do erro
---
👉 Isso separa análise básica de análise profissional.