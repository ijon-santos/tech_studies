[[Kenneth Colby]] desenvolveu o PARRY em 1972 na [[Stanford Research Institute (SRI)]]

O objetivo não era apenas conversar, mas sim **simular o comportamento mental de uma pessoa com paranoia esquizofrênica**.

Enquanto o famoso [[ELIZA]] simulava uma psicoterapeuta rogeriana ([[Carl Rogers]]), o PARRY simulava um paciente psiquiátrico.

---

# Contexto histórico

Na época, os computadores possuíam:

- Pouquíssima memória
- Processadores extremamente lentos
- Nenhuma rede neural moderna
- Nenhum aprendizado profundo
- Nenhum treinamento em grandes volumes de texto

O paradigma dominante era:

**IA simbólica ([[GOFAI – Good Old-Fashioned AI]])**

A ideia era:

> "Se conseguirmos representar conhecimento humano através de regras lógicas, poderemos reproduzir inteligência."

O PARRY foi uma das tentativas mais sofisticadas dessa abordagem.

---

# Como funcionava?

PARRY era composto por vários módulos.

## 1. Análise da entrada

Primeiro ele identificava:

- Palavras-chave
- Frases suspeitas
- Temas relevantes

Exemplo:

Usuário:

> Você confia nas pessoas?

O sistema detectava:

- "confia"
- "pessoas"

e passava essas informações para o sistema de crenças.

---

## 2. Sistema de crenças

Aqui estava a grande inovação.

PARRY possuía uma espécie de "estado mental".

Ele mantinha variáveis internas como:

- Medo
- Hostilidade
- Desconfiança
- Raiva

Esses estados mudavam ao longo da conversa.

Por exemplo:

Se o usuário insistisse em determinados assuntos:

> Você está sendo perseguido?

O nível de suspeita poderia aumentar.

---

## 3. Modelo emocional

Diferente do ELIZA, que apenas transformava frases, o PARRY possuía algo semelhante a <span style="background:#fff88f">emoções simuladas.</span>

Exemplo:

Se detectasse ameaça:

- Aumentava agressividade.
- Aumentava evasão.
- Diminuía cooperação.

Isso fazia o diálogo parecer muito mais humano.

---

## 4. Regras de [[Inferência]]

PARRY possuía centenas de regras.

Exemplo simplificado:

```
SE  usuário menciona políciaENTÃO  aumentar suspeitaSE  suspeita altaENTÃO  responder defensivamente
```

Esse tipo de arquitetura ficou conhecido posteriormente como:

**[[Rule-Based Expert System]]**

---

# O modelo de paranoia

O aspecto mais interessante era que PARRY possuía uma visão de mundo.

Ele acreditava em coisas como:

- Máfia o perseguindo
- Pessoas conspirando
- Autoridades escondendo informações

Essas crenças influenciavam cada resposta.

Assim, duas perguntas idênticas podiam gerar respostas diferentes dependendo do estado interno.

---

# Exemplo real de diálogo

Humano:

> Como você está?

PARRY:

> Não tão mal.

Humano:

> O que você tem feito?

PARRY:

> Tenho tentado evitar algumas pessoas.

Humano:

> Por quê?

PARRY:

> Porque elas podem estar ligadas à máfia.

Observe:

Não é apenas uma resposta aleatória.

Existe uma narrativa consistente.

Para a época isso era impressionante.

---

# O famoso teste contra psiquiatras

O experimento mais famoso ocorreu quando psiquiatras conversaram:

- com pacientes reais;
- com o PARRY.

Depois precisavam identificar quem era humano e quem era máquina.

Os resultados mostraram que muitos especialistas tiveram dificuldade para distinguir o sistema dos pacientes reais em conversas curtas.

Isso foi considerado uma versão prática do [[Teste de Turing]].

---

# Conversa entre ELIZA e PARRY

Um dos eventos históricos mais curiosos da IA foi quando colocaram:

- ELIZA
- PARRY

para conversar entre si.

Como ambos utilizavam técnicas baseadas em padrões linguísticos, a conversa rapidamente tornou-se estranha e repetitiva.

Esse experimento é frequentemente citado como uma das primeiras interações entre dois agentes artificiais da história.

---

# Arquitetura técnica

Em termos modernos, podemos enxergar o PARRY como:

```
Entrada   ↓Analisador de Linguagem   ↓Estado Psicológico   ↓Sistema de Crenças   ↓Motor de Regras   ↓Gerador de Resposta
```

Curiosamente, essa estrutura lembra alguns conceitos utilizados hoje em:

- agentes autônomos;
- sistemas multiagentes;
- NPCs de jogos;
- arquiteturas cognitivas.

---

# Limitações

O sistema tinha problemas graves.

## Não aprendia

Cada regra era escrita manualmente.

Se surgisse uma situação nova:

- ele não aprendia;
- precisava ser reprogramado.

---

## Conhecimento extremamente restrito

Fora do universo da paranoia:

- era fraco;
- cometia erros rapidamente.

---

## Sem compreensão real

Ele manipulava símbolos.

Não compreendia significado como humanos.

Essa crítica foi posteriormente aprofundada por [[John Searle]] no famoso experimento mental do [[Chinese Room]].

---

# Influência sobre a IA moderna

PARRY introduziu conceitos extremamente importantes:

### Estado interno persistente

Hoje chamamos isso de:

- memória de agentes;
- contexto;
- estado conversacional.

---

### Personalidade artificial

Hoje utilizada em:

- assistentes virtuais;
- NPCs;
- agentes de IA;
- personagens digitais.

---

### Modelagem cognitiva

PARRY foi uma das primeiras tentativas de representar:

- crenças;
- emoções;
- intenções;
- motivações.

---

# Comparação com [[ChatGPT]]

|Aspecto|PARRY (1972)|ChatGPT|
|---|---|---|
|Método|Regras|Redes neurais|
|Aprendizado|Não|Sim (durante treinamento)|
|Conhecimento|Muito limitado|Gigantesco|
|Contexto|Curto|Longo|
|Emoções|Simuladas por regras|Simuladas por padrões aprendidos|
|Escalabilidade|Baixa|Muito alta|
|Linguagem|Restrita|Natural|

---

# Por que o PARRY ainda é importante?

Porque ele foi o primeiro sistema conversacional a demonstrar que:

1. Uma personalidade consistente é tão importante quanto a linguagem.
2. Estados mentais internos podem tornar um agente mais convincente.
3. Simular crenças pode produzir comportamentos aparentemente inteligentes.
4. Inteligência conversacional não depende apenas de responder perguntas, mas de manter uma identidade coerente.

Muitos conceitos que hoje aparecem em agentes baseados em [[LLMs]] — memória, persona, objetivos, crenças, emoções simuladas e estado interno — podem ser rastreados conceitualmente até experimentos pioneiros como o PARRY. Ele é considerado, ao lado do ELIZA, um dos ancestrais diretos dos sistemas conversacionais modernos.