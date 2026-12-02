# 🧾 1. Definição rigorosa

> **Viés de dados é a presença de distorções sistemáticas nos dados usados por um modelo de [[Machine Learning]], que levam a resultados incorretos, injustos ou não representativos.**

---
# ⚙️ 2. Ideia central

> O modelo aprende exatamente o que está nos dados — inclusive erros e desigualdades.

---
# 🧩 3. Intuição simples

Se os dados são enviesados:

dados enviesados → modelo enviesado → decisões enviesadas

---
# 🔬 4. Tipos de viés

## 🔹 Viés de amostragem
- dados não representam a população
👉 Ex:

- treinar só com um tipo de cliente
## 🔹 Viés de medição
- dados coletados de forma incorreta
## 🔹 Viés histórico
- reflete desigualdades do passado
## 🔹 Viés de confirmação
- coleta reforça hipóteses prévias
## 🔹 Viés de seleção
- exclusão de grupos relevantes
---
# ⚠️ 5. Consequências
#### ❌ Decisões injustas
#### ❌ Discriminação
#### ❌ Baixa generalização
#### ❌ Erros sistemáticos

👉 Isso afeta diretamente a:

- [[Generalização]]

---
# 🧠 6. Exemplos práticos

#### 🔹 Crédito
- modelo favorece certos perfis
#### 🔹 Recrutamento
- discriminação indireta
#### 🔹 Reconhecimento facial
- pior desempenho em certos grupos

---
# 🔧 7. Como mitigar

#### 🔹 Coletar dados mais representativos

#### 🔹 Balancear datasets

#### 🔹 Auditar dados

#### 🔹 Avaliar métricas por grupo

#### 🔹 Técnicas de fairness

---
# 🧠 8. Relação com Machine Learning

Ligado a:

- qualidade dos dados
- engenharia de features
- validação

👉 Regra fundamental:

> **garbage in, garbage out**

---
# 📊 9. Síntese técnica

> Viés de dados é uma distorção sistemática nos dados que compromete a imparcialidade e a precisão dos modelos de machine learning.

---
# 🚀 Insight profissional (muito importante)

> **O maior risco da IA não é o algoritmo — são os dados.**
---
# 🧩 Insight avançado

Viés é um dos principais desafios em:

- IA ética
- IA em produção
- sistemas regulados

👉 Resolver viés é tanto técnico quanto estratégico.