# 🧾 1. Definição rigorosa

> **Aprendizado por reforço é um tipo de [[Machine Learning]] em que um agente aprende a tomar decisões interagindo com um ambiente, recebendo recompensas ou penalidades.**

---
# ⚙️ 2. Ideia central

Diferente de outras abordagens:
- ❌ não recebe respostas corretas (como no [[Aprendizado Supervisionado]] )
- ❌ não apenas descobre padrões (como no [[Aprendizado Não Supervisionado]] )

👉 Ele aprende por:

> **tentativa e erro + feedback (recompensa)**

---
# 🧩 3. Elementos fundamentais

##### 🔹 Agente
- quem toma decisões
##### 🔹 Ambiente
- onde o agente atua
##### 🔹 Estado (state)
- situação atual
##### 🔹 Ação (action)
- o que o agente pode fazer
##### 🔹 Recompensa (reward)
- feedback do ambiente
---
# 🔬 4. Como funciona

Agente → ação → ambiente → recompensa → aprendizado → nova ação

👉 Objetivo:

> **maximizar a recompensa acumulada ao longo do tempo**

---
# 🧠 5. Conceito-chave

#### 🔹 Política (policy)
- estratégia do agente
#### 🔹 Função de valor
- quão bom é um estado
#### 🔹 Exploração vs Exploração (Exploration vs Exploitation)
- explorar → testar novas ações
- explorar (exploitation) → usar o que já sabe
---
# 🚀 6. Exemplos clássicos

## 🔹 Jogos
- [[AlphaGo]]

👉 derrotou campeões humanos
## 🔹 [[Robótica]]
- aprender movimentos
## 🔹 Finanças
- otimização de decisões
## 🔹 Sistemas de recomendação
- adaptação ao usuário
---
# 🧠 7. Algoritmos comuns
- [[Q-Learning]]
- [[Deep Q-Network (DQN)]]
- [[Policy Gradient]]
- [[Actor-Critic]]
👉 Muitos combinam com:
- [[Deep Learning]]
---
# ⚠️ 8. Desafios

##### ❌ Treinamento lento
##### ❌ Instabilidade
##### ❌ Difícil de modelar ambiente
##### ❌ Alto custo computacional
---
# 🧠 9. Diferença para outros tipos

| Tipo               | Como aprende    |
| ------------------ | --------------- |
| Supervisionado     | com respostas   |
| Não supervisionado | sem respostas   |
| Reforço            | com recompensas |

---
# 📊 10. Síntese técnica

> Aprendizado por reforço é uma abordagem em que um agente aprende estratégias ótimas ao interagir com um ambiente, buscando maximizar recompensas ao longo do tempo.

---
# 🚀 Insight profissional (muito importante)

> **RL é sobre decisão sequencial — não apenas previsão.**
---
# 🧩 Insight avançado

Ele é essencial quando:
- decisões influenciam o futuro
- existe feedback contínuo
- o problema é dinâmico
---
👉 É o tipo de IA mais próximo de “comportamento inteligente”.