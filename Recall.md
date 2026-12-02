# 🧾 1. Definição rigorosa

> **Recall é a proporção de positivos reais que o modelo consegue identificar corretamente em um sistema de [[Machine Learning]].**
---
# ⚙️ 2. Fórmula

![[Pasted image 20260418153547.png]]
Onde:
- **VP (Verdadeiro Positivo)** → acertou o positivo
- **FN (Falso Negativo)** → deixou passar um positivo
---
# 🧩 3. Intuição simples

> “De tudo que realmente é positivo, quantos o modelo conseguiu encontrar?”
### 📌 Exemplo:
- Existem 100 fraudes reais
- O modelo detectou 80
👉 Recall = **80%**
---
# 🧠 4. Interpretação

## ✔️ Alto recall
- poucos falsos negativos
- modelo “encontra quase tudo”
## ❌ Baixo recall
- deixa passar muitos casos importantes
---
# ⚠️ 5. Quando o recall é crítico
## 🔹 Diagnóstico médico
## 🔹 Detecção de fraude
## 🔹 Segurança (ameaças)
👉 Porque:
> falso negativo pode ser muito perigoso
---
# ⚖️ 6. Recall vs Precisão

Ligado a:
- [[Precisão]]
---

|Métrica|Pergunta|
|---|---|
|Recall|“Encontrou todos os positivos?”|
|Precisão|“Quando disse positivo, acertou?”|

---

👉 Trade-off inevitável:

- aumentar recall → mais falsos positivos
- aumentar precisão → perde alguns positivos

---
# 🧠 7. Relação com acurácia

Ligado a:
- [[Acurácia]]

👉 Diferença:

- acurácia → visão geral
- recall → foco nos positivos reais
---
# 📊 8. Síntese técnica

> Recall é uma métrica que mede a capacidade de um modelo de identificar corretamente todos os casos positivos, sendo essencial quando o custo de perder um positivo é alto.

---
# 🚀 Insight profissional (muito importante)

> **Recall alto = o modelo dificilmente deixa passar casos importantes.**
---
# 🧩 Insight avançado

Em produção, você decide:
- se é pior **errar por excesso (FP)**
- ou **errar por falta (FN)**
---
👉 Recall controla o risco de “deixar passar”.