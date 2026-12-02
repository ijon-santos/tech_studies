# 🧾 1. Definição rigorosa

> **Precisão é a proporção de previsões positivas que estão corretas em um modelo de [[Machine Learning]].**

---

# ⚙️ 2. Fórmula

![[Pasted image 20260418153357.png]]

Onde:

- **VP (Verdadeiro Positivo)** → previu positivo e acertou
- **FP (Falso Positivo)** → previu positivo e errou

---

# 🧩 3. Intuição simples

> “De tudo que o modelo disse que é positivo, quantos realmente são?”

---

### 📌 Exemplo:

- Modelo previu 50 fraudes
- 40 eram realmente fraude

👉 Precisão = **40 / 50 = 80%**

---

# 🧠 4. Interpretação

## ✔️ Alta precisão

- poucos falsos positivos
- modelo é “criterioso”

---

## ❌ Baixa precisão

- muitos alarmes falsos

---
# ⚠️ 5. Quando a precisão é crítica

## 🔹 Detecção de fraude

## 🔹 Diagnóstico médico

## 🔹 Sistemas de alerta

👉 Porque:

> falso positivo tem custo alto

---

# 🔗 6. Relação com outras métricas

## 🔹 [[Recall]] (Sensibilidade)

- mede quantos positivos reais foram detectados

---

👉 Trade-off:

- aumentar precisão → pode reduzir recall
- aumentar recall → pode reduzir precisão

---
# ⚖️ 7. Precisão vs Recall

| Métrica  | Pergunta                                |
| -------- | --------------------------------------- |
| Precisão | “Quando disse que é positivo, acertou?” |
| Recall   | “Encontrou todos os positivos?”         |

---
# 🧠 8. Relação com acurácia

Ligado a:

- [[Acurácia]]

👉 Diferença:

- acurácia → visão geral
- precisão → foco nos positivos