[[DER]]
[[Notação gráfica do MER]]
**Modelo Entidade-Relacionamento (MER)**

O **MER** é a linguagem padrão e visual para a **[[MODELAGEM CONCEITUAL]]**, o primeiro passo no design de um banco de dados, independente de qualquer tecnologia (SQL ou NoSQL).

A abordagem ER foi criada por [[Peter Chen]] em 1976 e é considerada padrão para a modelagem de dados.

---

## 🛠️ Fundamentos do Modelo Entidade-Relacionamento (MER)

O MER se baseia em três componentes principais:

### 1. Entidades (Os "Objetos" de Interesse)

Representam coisas ou conceitos do mundo real sobre os quais a empresa armazena dados.

**Entidade** (ou **Entidade-Tipo**) representa uma **classe de objetos, pessoas, lugares, eventos ou conceitos** do _minimundo_ (o recorte da realidade relevante para o sistema) sobre os quais a organização deseja coletar e armazenar informações.

Em geral, entidades são : 
- **Coisas Tangíveis**
- **Funções** desempenhadas por Pessoas ou Organizações
- **Incidentes** - Objetos- Incidentes são usados para representar uma ocorrência ou um fato, algo que acontece em um determinado período, como: voo, acidente e chamada de serviços.
- **Interações** - Objetos-interações geralmente possuem uma qualidade de "transação" ou de "contrato" e se referem a dois ou mais objetos do modelo: compra e casamento.

### NOTAÇÃO

Conceitualmente, podemos representar uma ENTIDADE com um <span style="background:#fff88f">retângulo</span> com o nome dela. É recomendado que o nome da ENTIDADE seja representado por uma palavra no <span style="background:#fff88f">singular</span> e com <span style="background:#fff88f">letras maiúsculas</span>. <span style="background:rgba(240, 167, 216, 0.55)">Não são utilizados acentos ou qualquer outro caractere especial</span>, exceto o <span style="background:#d3f8b6">underline “_”, utilizado para separar as palavras.</span>
## I. Definição e Distinção

|**Conceito**|**Definição Técnica**|
|---|---|
|**Entidade (Entidade-Tipo)**|Uma abstração que define uma **classe** ou **conjunto** de objetos que possuem as mesmas propriedades (atributos).|
|**Instância de Entidade (Ocorrência)**|Um **membro específico** desse conjunto que existe na realidade e é armazenado no banco de dados.|

- **Exemplo:** A entidade é `CLIENTE`. Uma instância é "João da Silva" (com `ID_Cliente = 101`).
    

## II. [[Tipos de Entidade]] (Foco na Identificação)

A distinção mais importante entre entidades é a forma como elas são identificadas:

### A. Entidade Forte (Independent Entity)

- **Definição:** Uma entidade que pode ser **identificada de forma única** por seus **próprios atributos identificadores** (sua Chave Primária).
    
- **Existência:** Independente da existência de outras entidades.
    
- **Notação (MER):** <span style="background:#fff88f">Retângulo simples.</span>
    
- **Exemplo:** `PRODUTO` (identificado por `ID_Produto`), `DEPARTAMENTO` (identificado por `ID_Departamento`).
    

### B. Entidade Fraca (Weak Entity)

- **Definição:** Uma entidade cuja **identificação única depende** de uma entidade proprietária (a **Entidade Forte de Identificação**). A chave primária da fraca será uma composição.
    
- **Existência:** Dependente da entidade proprietária.
    
- **Notação (MER):** <span style="background:#fff88f">Retângulo com linha dupla.</span>
    
- **Exemplo:** `DEPENDENTE`. Um dependente só é unicamente identificado pela combinação da chave do `FUNCIONÁRIO` proprietário mais o seu **diferenciador parcial** (ex: `Nome_Dependente`).
    
    - _Relacionamento:_ O relacionamento entre uma Entidade Fraca e sua Proprietária é chamado de **Relacionamento Identificador** (losango com linha dupla).

![[Pasted image 20251104205642.png]]

|**Conceito**|**Descrição**|**Exemplo**|
|---|---|---|
|**Entidade**|Uma classe de objetos com existência independente.|`CLIENTE`, `PRODUTO`, `FUNCIONÁRIO`.|
|**Entidade Fraca**|Depende de outra entidade (a Proprietária) para ter sua chave completa.|`DEPENDENTE` (só existe se houver um `FUNCIONÁRIO`).|
Exemplo de entidade

| ENTIDADE FORTE         | ENTIDADE FRACA        |
| ---------------------- | --------------------- |
| BANCO                  | AGENCIA               |
| PEDIDO                 | ITEM DO PEDIDO        |
| NOTA FISCAL            | ITEM DA NOTA FISCAL   |
| FUNCIONÁRIO            | DEPENDENTE            |
| ALUNO                  | NOTA DAS DISCIPLINAS  |
| PACIENTE               | HISTÓRICO DO PACIENTE |
| PACIENTE / FUNCIONÁRIO | EXAME MÉDICO          |
### C. [[Entidade Associativa]]

A existência da entidade associativa está vinculada à existência de outras duas ou mais entidades. São exemplos de entidades associativas: voo, acidente, casamento, registro de chamado.

**Entidade Associativa** é um conceito crucial na modelagem de dados, pois ela serve como a **solução técnica** para o principal problema de mapeamento do Modelo Entidade-Relacionamento para o Modelo Relacional: o relacionamento **Muitos para Muitos (M:N)**.



### 2. [[Atributo de Entidade]] (As "Características")

São informações que qualificam e caracterizam uma entidade (detalhes descritivos). Uma entidade necessita de pelo menos dois atributos para ser caracterizada como entidade. Uma entidade com um único atributo normalmente é agregada a outra entidade.

[[Tipos de Chaves em Banco de Dados]]
### 3. [[Relacionamentos]] (As "Associações")

São as associações significativas entre duas ou mais entidades, representando uma regra de negócio.

#### A. Cardinalidade (Grau Máximo)

Define o número máximo de ocorrências que podem se relacionar.

- **1:1 (Um para Um):** Ex: Um `PAÍS` tem uma `CAPITAL`.
    
- **1:N (Um para Muitos):** Ex: Um `CLIENTE` pode ter `vários PEDIDOS`.
    
- **M:N (Muitos para Muitos):** Ex: Um `ALUNO` cursa `várias DISCIPLINAS`, e uma `DISCIPLINA` tem `vários ALUNOS`.
    

#### B. Participação (Grau Mínimo)

Define a obrigatoriedade da participação no relacionamento (restrições **mínimas**):

|**Valor**|**Nome**|**Descrição**|
|---|---|---|
|**0**|**Parcial (Opcional)**|A entidade **pode** existir sem participar do relacionamento.|
|**1**|**Total (Obrigatória)**|A entidade **DEVE** participar do relacionamento para existir no banco.|

---

### Exemplo Chave: O Relacionamento M:N

Para um profissional de dados, o ponto mais crítico é o **M:N**, pois ele é o que obriga a criação de uma nova entidade na próxima fase:

- **MER:** Relacionamento M:N (Ex: `PRODUTO` **é vendido em** `PEDIDO`)
    
- **Modelo Lógico (SQL):** Cria-se a tabela **Entidade Associativa** (`ITEM_PEDIDO`), que resolve o M:N em dois relacionamentos 1:N.

## 🥇 Top 10 Softwares para Modelagem MER/DER

### I. Líderes de Mercado e Ferramentas Gratuitas Essenciais

| **Posição** | **Software / Ferramenta**      | **Tipo**               | **Popularidade e Destaque**                                                                                                                                                          |
| ----------- | ------------------------------ | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **1º**      | **[[MySQL Workbench]]**        | Aplicativo (Gratuito)  | **Líder em adoção.** É a ferramenta oficial do MySQL. Muito popular entre estudantes e desenvolvedores que trabalham com MySQL, oferecendo engenharia reversa e direta.              |
| **2º**      | **[[Lucidchart]]**             | Online (Freemium/Paga) | **Alta popularidade online e empresarial.** Excelente para colaboração em tempo real e para a criação rápida de diagramas MER/DER, UML e fluxogramas.                                |
| **3º**      | **[[Draw.io]] / diagrams.net** | Online (Gratuito)      | **Extremamente popular e acessível.** Ferramenta gratuita e de código aberto, ideal para diagramas rápidos e documentação. Integra-se bem com Google Drive/OneDrive.                 |
| **4º**      | **[[Microsoft Visio]]**        | Aplicativo (Pago)      | **Padrão em Ambientes Corporativos.** Muito usado em grandes empresas que utilizam o ecossistema Microsoft para todos os tipos de diagramas técnicos e profissionais, incluindo MER. |

### II. Ferramentas Profissionais (Grau Empresarial)

Estas ferramentas são focadas em modelos complexos, governança e integração com múltiplos SGBDs.

| **Posição** | **Software / Ferramenta**                 | **Tipo**              | **Destaque e Foco**                                                                                                                                                                                                   |
| ----------- | ----------------------------------------- | --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **5º**      | **[[erwin Data Modeler]]**                | Aplicativo (Pago)     | **Padrão da Indústria.** Considerada uma das ferramentas mais robustas e completas para modelagem de dados em nível empresarial, com foco em governança de dados e metadados.                                         |
| **6º**      | **[[Oracle SQL Developer Data Modeler]]** | Aplicativo (Gratuito) | **Especialista em Oracle.** Gratuito e oficial da Oracle. Muito utilizado por DBAs e desenvolvedores em ambientes Oracle, oferecendo engenharia reversa e direta robustas.                                            |
| **7º**      | **[[SAP PowerDesigner]]**                 | Aplicativo (Pago)     | **Modelagem Corporativa.** Focado na integração de modelos de negócios e arquitetura, suportando diversos tipos de modelagem (dados, processo, objetos).                                                              |
| **8º**      | **[[DBeaver]]**                           | Aplicativo (Freemium) | **Aberto e Multi-SGBD.** Um cliente de banco de dados universal que inclui funcionalidade para gerar diagramas MER/DER (engenharia reversa) de bancos de dados existentes, sendo muito popular entre desenvolvedores. |

### III. Alternativas e Ferramentas Colaborativas

| **Posição** | **Software / Ferramenta** | **Tipo**          | **Destaque e Foco**                                                                                                                                                                        |
| ----------- | ------------------------- | ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **9º**      | **[[dbdiagram.io]]**      | Online (Freemium) | **Modelagem via Código.** Permite construir diagramas MER/DER rapidamente usando uma sintaxe simples (código declarativo), ideal para engenheiros que preferem código à interface gráfica. |
| **10º**     | **[[Miro]]**              | Online (Freemium) | **Colaboração e Brainstorming.** Embora seja uma lousa branca (whiteboard) geral, é amplamente usada por equipes ágeis para modelagem conceitual e rascunhos de MER/DER em colaboração.    |