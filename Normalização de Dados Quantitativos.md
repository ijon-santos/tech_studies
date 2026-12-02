A **normalização de dados quantitativos** é um passo crítico em estatística e **Machine Learning**, usado para **padronizar a escala das variáveis numéricas** e evitar distorções nos modelos.

---

# 📊 1) Definição formal

> Normalização é o processo de transformar dados quantitativos para uma escala comum, sem distorcer as diferenças relativas entre os valores.

---

# 🎯 2) Por que normalizar?

Sem normalização:

- Variáveis com escalas maiores dominam o modelo
- Distâncias ficam enviesadas
- Algoritmos convergem pior

Exemplo:

- Salário: 10.000
- Idade: 30

👉 O modelo “enxerga” salário como mais importante só pela escala

---

# 🔢 3) Principais técnicas de normalização

## 3.1 [[Min-Max Scaling]] (normalização clássica)

Transforma para um intervalo fixo (geralmente 0 a 1):
![[Pasted image 20260416180901.png]]


✔ Mantém proporção  
❌ Sensível a outliers

---

## 3.2 [[Padronização (Z-score)]]

![[Pasted image 20260416180919.png]]

Onde:

- μ = média
- σ = desvio padrão

✔ Média = 0  
✔ Desvio padrão = 1  
✔ Mais robusto que Min-Max

---

## 3.3 [[Robust Scaling]]

Baseado em:

- Mediana
- Intervalo interquartil (IQR)

✔ Resistente a outliers

---

## 3.4 [[Normalização vetorial (L2)]]



![[Pasted image 20260416180821.png]]

✔ Usado em:

- NLP
- Similaridade
- Sistemas de recomendação

---

## 3.5 [[Log Transformation]]

![[Pasted image 20260416180948.png]]

✔ Reduz assimetria  
✔ Útil para dados com distribuição exponencial

---

# ⚙️ 4) Quando usar cada técnica

|Situação|Técnica|
|---|---|
|Sem outliers|Min-Max|
|Dados normais|Z-score|
|Muitos outliers|Robust|
|Vetores / distância|L2|
|Distribuição enviesada|Log|

---

# 🤖 5) Impacto em Machine Learning

Fundamental para algoritmos como:

- KNN
- K-Means
- Regressão logística
- Redes neurais → Deep Learning

👉 Baseados em:

- Distância
- Gradiente

---

# ⚠️ 6) Cuidados importantes

## 6.1 Data leakage

- Normalizar usando dados de teste → erro grave

✔ Correto:

- Fit no treino
- Aplicar no teste

---

## 6.2 Interpretação

- Dados perdem escala original

---

## 6.3 Outliers

- Podem distorcer Min-Max

---

# 🧪 7) Exemplo prático

Dados:

- Idade: 20, 30, 40

Min-Max:

- 20 → 0
- 30 → 0.5
- 40 → 1

---

# 🧠 8) Diferença importante

## Normalização vs Padronização

|Técnica|Resultado|
|---|---|
|Normalização|Intervalo fixo (0–1)|
|Padronização|Média 0, desvio 1|

---

# 🚀 9) Contexto avançado

Em pipelines modernos:

- Normalização é parte do **pré-processamento**
- Integrada em:
    - pipelines de ML
    - feature engineering

---

# 🎯 10) Síntese técnica

Normalização:

✔ Ajusta escala  
✔ Melhora performance de modelos  
✔ Evita viés numérico  
✔ Facilita convergência

---

# 💡 Insight profissional

> Em modelos baseados em distância ou gradiente, não normalizar é equivalente a “distorcer a realidade dos dados”.