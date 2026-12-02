
Uma **Linguagem Declarativa** é um paradigma de programação (ou, no caso do SQL, de consulta) onde o programador ou usuário descreve o **resultado final desejado** sem especificar explicitamente a sequência de passos ou o _fluxo de controle_ necessário para alcançá-lo.

O foco está no **O QUÊ**, e não no **COMO**.

## I. O Paradigma Declarativo (O QUÊ)

### Princípios Chave:

1. **Foco no Resultado:** O código define a lógica do cálculo sem descrever o fluxo de controle.
    
2. **Abstração do Fluxo:** O sistema (o SGBD, no caso do [[SQL]] , ou o compilador/interpretador) é responsável por determinar a melhor e mais eficiente maneira de executar a tarefa.
    
3. **Ênfase na Expressão:** A linguagem se concentra em expressar a lógica e o relacionamento de dados de forma concisa.
    

### Exemplos de Linguagens Declarativas:

- **[[SQL]] (Structured Query Language):** Para bancos de dados relacionais.
    
## 1. [[Linguagens de Marcação e Estrutura]]

São o exemplo mais claro de "declaração de estrutura". Você descreve o que um componente é, e um _engine_ (como um navegador) decide como renderizá-lo.

- **[[HTML]] (HyperText Markup Language):**
    
    - **Domínio:** Estrutura de páginas web.
        
    - **Natureza Declarativa:** Você declara: `<p>Isso é um parágrafo</p>` ou `<h1>Isso é um título</h1>`. Você não diz ao navegador, em código imperativo, para calcular a fonte, o tamanho e a margem de um título – você apenas declara que é um `<h1>`.
        
- **[[CSS]] (Cascading Style Sheets):**
    
    - **Domínio:** Estilo e _layout_ de páginas web.
        
    - **Natureza Declarativa:** Você declara: `h1 { color: blue; font-size: 24px; }`. Você diz _o que_ o `<h1>` deve ser, e o navegador aplica as regras.
        
- **[[XML]] / [[XSLT]]:**
    
    - **Domínio:** Estrutura de dados e transformação de documentos.
        
    - **Natureza Declarativa:** XML declara a estrutura hierárquica dos dados. XSLT é uma linguagem declarativa para _transformar_ um documento XML em outro formato (como HTML).
        

---

## 2. [[Linguagens Funcionais]] (Sub-paradigma Declarativo)

A **Programação Funcional (PF)** é um sub-paradigma do declarativo, pois se concentra na avaliação de expressões e evita _efeitos colaterais_ e _estado mutável_, focando no **resultado** das funções.

- **[[Haskell]]:**
    
    - **Domínio:** Programação de propósito geral, frequentemente usado em pesquisas e sistemas robustos.
        
    - **Natureza Declarativa:** É uma linguagem **puramente funcional**. Você define o que uma função deve calcular, e a ordem de avaliação (o _como_) é gerenciada pelo compilador.
        
- **[[Lisp]] / [[Scheme]] / [[Clojure]]:**
    
    - **Domínio:** Ampla aplicação, desde IA até desenvolvimento web.
        
    - **Natureza Declarativa:** Embora Lisp seja uma família antiga, seu foco em funções como cidadãos de primeira classe e a imutabilidade promovem o estilo declarativo.
        
- **[[Erlang]] / [[Elixir]]:**
    
    - **Domínio:** Sistemas distribuídos, tolerantes a falhas (telecomunicações, chat).
        
    - **Natureza Declarativa:** Fortemente funcional, com ênfase na imutabilidade e no gerenciamento de processos isolados.
        

---

## 3. [[Linguagens Lógicas]]

As **Linguagens Lógicas** são totalmente declarativas. Você declara fatos e regras, e o sistema infere as respostas (o _resultado_).

- **[[Prolog]]:**
    
    - **Domínio:** Inteligência Artificial, processamento de linguagem natural.
        
    - **Natureza Declarativa:** Você não escreve um algoritmo. Você declara **fatos** ("João é pai de Maria") e **regras** ("Neto(X, Z) é verdadeiro se Pai(X, Y) e Pai(Y, Z) forem verdadeiros"). Em seguida, você faz uma **consulta** ("Quem é neto de João?"), e o _engine_ lógico do Prolog infere a resposta.
        

---

## 4. [[Frameworks]] e [[Bibliotecas Modernas]]

Muitas tecnologias modernas adotam o estilo declarativo para simplificar tarefas complexas:

- **[[React]] (Biblioteca JavaScript):**
    
    - **Domínio:** Criação de interfaces de usuário (UI).
        
    - **Natureza Declarativa:** Você _declara_ como a UI deve parecer para um determinado estado de dados. Se o estado mudar, o React (o _engine_ imperativo) descobre a maneira mais eficiente de atualizar o DOM (o _como_).
        
- **[[Terraform]] / [[CloudFormation]] (Infraestrutura como Código):**
    
    - **Domínio:** Provisionamento de infraestrutura em nuvem.
        
    - **Natureza Declarativa:** Você declara que "quero um servidor com 4GB de RAM e uma rede virtual chamada 'Producao'". O sistema (o _cloud provider_) é responsável por executar a sequência de chamadas de API necessárias para criar esses recursos.
        

---

**Em resumo, a beleza de uma linguagem declarativa, seja SQL, HTML ou Haskell, é que ela permite ao profissional focar na _lógica do problema_ sem se perder nos _detalhes operacionais_ do computador.**
    

---

## II. O Grande Contraste: [[Linguagem Imperativa]] (O COMO)

O paradigma oposto, e o mais comum na programação tradicional, é o **Imperativo**.

|**Característica**|**Linguagem Declarativa (Ex: SQL)**|**Linguagem Imperativa (Ex: Python/C/Java)**|
|---|---|---|
|**Foco**|O **O QUÊ** (o resultado final).|O **COMO** (a sequência de passos).|
|**Fluxo de Controle**|Oculto, gerenciado pelo sistema (otimizador do SGBD).|Explícito, definido pelo programador (`for`, `while`, `if/else`).|
|**Natureza**|Descreve a lógica matemática ou o _set_ de dados.|Descreve a mudança de estado e o procedimento.|
|**Exemplo Conceitual**|**SQL:** "Eu quero o livro de capa azul."|**Python:** "1. Pegue todos os livros. 2. Percorra a lista. 3. Se a cor for azul, guarde. 4. Retorne a lista de guardados."|

### Exemplo Prático: Filtrar Clientes

Vamos comparar o SQL (Declarativo) com o Python (Imperativo) para uma tarefa simples: encontrar todos os clientes com mais de 30 anos.

#### A. SQL (Declarativo):

SQL

```
SELECT Nome, Idade, Cidade
FROM Clientes
WHERE Idade > 30
ORDER BY Nome;
```

**Análise:** O código _declara_ as condições desejadas (`Idade > 30`) e o resultado (`Nome, Idade, Cidade`). O SGBD (Oracle, PostgreSQL, etc.) usará seu _Otimizador de Consultas_ para decidir a maneira mais rápida de executar a tarefa (ex: usar um índice na coluna `Idade`, ou fazer uma varredura completa da tabela).

#### B. Python/Pandas (Imperativo):

Python

```
# Supondo que 'df' é um DataFrame que contém os dados
clientes_filtrados = []
for index, row in df.iterrows(): # O COMO: Itere sobre cada linha
    if row['Idade'] > 30:        # O COMO: Verifique a condição
        clientes_filtrados.append(row[['Nome', 'Idade', 'Cidade']])

# OU, de forma mais eficiente (mas ainda procedural internamente):
clientes_filtrados = df[df['Idade'] > 30][['Nome', 'Idade', 'Cidade']].sort_values(by='Nome')
```

**Análise:** Mesmo a sintaxe concisa do Pandas é construída sobre operações procedurais, onde o programador define a sequência exata de operações: 1. Acessar o _DataFrame_, 2. Aplicar o filtro, 3. Selecionar colunas, 4. Ordenar.

## III. O Poder do Paradigma Declarativo para Dados

O SQL é tão poderoso para Cientistas e Engenheiros de Dados justamente por ser declarativo:

1. **Otimização Automática:** O SGBD assume o ônus da performance. Ele pode alterar o plano de execução de uma consulta complexa (como a ordem de _JOINs_) se as estatísticas mudarem, sem que você precise alterar uma linha sequer do seu código SQL.
    
2. **Manutenção:** Consultas declarativas são mais fáceis de ler, entender e manter, pois se concentram na **lógica de negócio** e não nos detalhes técnicos de implementação.
    
3. **Segurança:** Ao lidar com grandes volumes de dados, delegar o fluxo de controle ao SGBD garante que operações complexas sejam tratadas de forma atômica, isolada e segura.