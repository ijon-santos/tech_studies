# 🧾 1. Definição rigorosa

> **Redes densas, também chamadas de MLP (Multilayer Perceptron), são redes neurais onde cada neurônio de uma camada está conectado a todos os neurônios da próxima camada.**

---
# ⚙️ 2. Estrutura básica

Entrada → Camada Oculta → Camada Oculta → Saída

👉 Cada conexão possui:

- peso (weight)
- viés (bias)

---
# 🧩 3. Por que “Fully Connected”?

Porque:

> **todos os neurônios estão conectados entre si entre camadas**


👉 Exemplo:

Se uma camada tem 5 neurônios e a próxima 3:

- existem 15 conexões

---

# 🧠 4. Funcionamento

## 🔹 Passo a passo

1. entrada de dados
2. multiplicação por pesos
3. soma + viés
4. aplicação de função de ativação
5. propagação para próxima camada

👉 Representação:

y = ativação(Wx + b)

---
# 🔬 5. Funções de ativação

- [[ReLU]]
- [[Sigmoid]]
- [[Tanh]]

👉 Elas introduzem **não linearidade**

---
# 🚀 6. Aplicações

#### ✔️ Dados tabulares

#### ✔️ Classificação simples

#### ✔️ Regressão

#### ✔️ Problemas gerais

---
# ⚠️ 7. Limitações

#### ❌ Não captura estrutura espacial (imagem)

#### ❌ Não captura sequência (tempo)

#### ❌ Pode ter muitos parâmetros

👉 Por isso surgiram:

- [[CNN (Convolutional Neural Networks)]] (imagens)
- [[RNN (Recurrent Neural Network)]] (sequências)

---
# 🧠 8. Relação com [[Deep Learning]]

MLP pode ser:

- rasa (1 camada)
- profunda (várias camadas)

👉 Quando profunda → parte de:

- Deep Learning

---
# 📊 9. Comparação com outras redes

| Tipo        | Melhor para  |
| ----------- | ------------ |
| MLP         | dados gerais |
| CNN         | imagens      |
| RNN         | sequências   |
| Transformer | linguagem    |

---
# 🧠 10. Intuição visual

MLP funciona como:

> um “misturador total” de informações

👉 Ele não entende estrutura — apenas combina tudo

---
# 📊 11. Síntese técnica

> Redes densas (MLP) são redes neurais totalmente conectadas que aprendem relações entre variáveis por meio de múltiplas camadas e funções de ativação.

---
# 🚀 Insight profissional (muito importante)

> **MLP é a base de todas as redes neurais — mas raramente é a melhor escolha sozinho.**

---
# 🧩 Insight avançado

Mesmo em arquiteturas modernas (como Transformers), existem:

👉 camadas densas internas (feedforward)

👉 Ou seja:

> MLP nunca desapareceu — ele evoluiu