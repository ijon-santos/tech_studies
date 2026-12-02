# 🧾 1. Definição rigorosa

> **CNN é uma arquitetura de rede neural profunda projetada para processar dados com estrutura espacial (principalmente imagens), usando operações de convolução para extrair padrões.**

---
# ⚙️ 2. Ideia central

Diferente de redes densas:

> **CNN não conecta tudo com tudo — ela olha para “regiões locais”**

Imagem → filtros → padrões → decisão

---
# 🧩 3. Componentes principais

## 🔹 Camada de Convolução
- aplica **filtros (kernels)**
- detecta padrões (bordas, texturas)
## 🔹 Função de Ativação
- geralmente ReLU
## 🔹 Pooling (subamostragem)
- reduz dimensão
- mantém informação relevante
## 🔹 Camadas Densas (final)
- fazem a classificação
---
# 🔬 4. Como funciona (intuição)

Uma CNN aprende em níveis:

1. bordas
2. formas simples
3. partes de objetos
4. objetos completos

👉 aprendizado hierárquico

---
# 🧠 5. Conceitos-chave

## 🔹 Convolução
- operação matemática que percorre a imagem
## 🔹 Filtros
- detectores de padrões
## 🔹 Feature maps
- mapas de características extraídas
## 🔹 Compartilhamento de pesos
- mesmo filtro aplicado em toda imagem


👉 isso reduz drasticamente parâmetros

---
# 🚀 6. Vantagens

##### ✔️ Alta eficiência para imagens

###### ✔️ Menos parâmetros que MLP

###### ✔️ Captura estrutura espacial

---
# ⚠️ 7. Limitações

###### ❌ Não ideal para texto puro

###### ❌ Pode ser custosa computacionalmente

###### ❌ Precisa de muitos dados

---
# 🧠 8. Aplicações

#### 🔹 Visão computacional
#### 🔹 Reconhecimento facial
#### 🔹 Diagnóstico médico (imagens)
#### 🔹 Veículos autônomos
#### 🔹 Vídeo
---
# 🔗 9. Relação com Deep Learning

CNN é parte de:

- [[Deep Learning]]

👉 É uma das arquiteturas mais importantes da área

---
# 📊 10. Comparação rápida

|Tipo|Melhor para|
|---|---|
|MLP|dados tabulares|
|CNN|imagens|
|RNN|sequências|
|Transformer|linguagem|

---
# 📊 11. Síntese técnica

> CNN é uma rede neural profunda que utiliza convoluções para extrair padrões espaciais de dados, sendo altamente eficaz em tarefas de visão computacional.

---
# 🚀 Insight profissional

> **CNN entende “onde” as coisas estão — MLP não.**

---
# 🧩 Insight avançado

Mesmo com o avanço dos Transformers:

👉 CNN ainda domina:

- visão computacional clássica
- aplicações embarcadas
- cenários com menos dados