# 🧠 1. Definição formal

> A Máquina de Turing é um **modelo matemático abstrato** que define o que significa computar algo.

Criada por:

- [[Alan Turing]]

👉 Objetivo:

- Formalizar o conceito de **algoritmo**

---

# ⚙️ 2. Estrutura da Máquina de Turing

Ela é composta por 4 elementos:

## 🔹 1. Fita infinita

- Funciona como memória
- Dividida em células
- Cada célula contém um símbolo

---

## 🔹 2. Cabeçote de leitura/escrita

- Lê e escreve na fita
- Move:
    - esquerda
    - direita

---

## 🔹 3. Conjunto de estados

- Define o “estado interno” da máquina

---

## 🔹 4. Função de transição

- Regras do tipo:

(se estado atual, símbolo lido)  
→ (novo símbolo, movimento, novo estado)

---

# 🧩 3. Como ela funciona (intuição)

Passo a passo:

1. Lê um símbolo da fita
2. Consulta a regra
3. Escreve novo símbolo
4. Move o cabeçote
5. Muda de estado

👉 Repete até parar

---

# 🧠 4. Ideia central (o mais importante)

A Máquina de Turing prova que:

> **Qualquer processo computacional pode ser descrito como manipulação de símbolos baseada em regras.**

---

# 🔬 5. Máquina de Turing Universal

O grande salto de Turing:

> Uma única máquina pode simular qualquer outra máquina.

👉 Isso é a base de:

- computadores modernos
- software
- sistemas operacionais

---

# ⚡ 6. Limites da computação

A Máquina de Turing também define o que **não pode ser computado**.

Exemplo clássico:

## 🔹 Problema da parada ([[Halting Problem]])

> Não existe algoritmo geral que determine se outro algoritmo vai parar.

👉 Isso é uma limitação fundamental da computação.

---

# 🧩 7. Relação com IA

Toda [[Inteligência Artificial]] depende desse conceito porque:

- Algoritmos de [[Machine Learning]]ML são computações
- [[Redes Neurais]] são funções computáveis
- Sistemas de IA são implementações algorítmicas

👉 Ou seja:

> sem Máquina de Turing → não existe IA moderna

---

# ⚠️ 8. O que a Máquina de Turing NÃO é

- ❌ Não é um computador físico
- ❌ Não é uma IA
- ❌ Não “aprende”

👉 É apenas:

- um modelo teórico

---

# 🧠 9. Comparação com computador real

|Máquina de Turing|Computador moderno|
|---|---|
|Fita infinita|Memória finita|
|Regras simples|Arquitetura complexa|
|Modelo teórico|Sistema físico|
|Lenta|Rápido|

👉 Mas são equivalentes em poder computacional (teoricamente)

---

# 📊 10. Síntese técnica

> A Máquina de Turing é um modelo formal que define os limites e a natureza da computação, mostrando que qualquer algoritmo pode ser executado por um sistema baseado em regras simples de manipulação de símbolos.