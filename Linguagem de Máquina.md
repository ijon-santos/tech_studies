
## Linguagem de Máquina (_Machine Code_)

A **linguagem de máquina** é o conjunto de instruções nativas que o processador ([[CPU]]) de um computador consegue entender e executar diretamente, sem nenhuma tradução. Ela é o nível mais baixo da computação de software.

### 🌍 Origem Histórica, Inventores e Contexto

- **Os Inventores Fundamentais:** **[[John von Neumann]]** (matemático húngaro-americano) moldou o conceito moderno em 1945 com a _Arquitetura de von Neumann_, onde dados e instruções de máquina compartilham a mesma memória. Antes dele, **[[Alan Turing]]** (Reino Unido) idealizou a máquina universal, e **[[Konrad Zuse]]** (Alemanha) construiu o primeiro computador programável ([[Z3]]) usando [[lógica binária]] pura.
    
- **Datas Cruciais:** * **1936:** Turing publica o artigo teórico sobre a Máquina de Turing.
    
    - **1941:** Konrad Zuse apresenta o Z3 na Alemanha.
        
    - **1945:** Von Neumann publica o "First Draft of a Report on the EDVAC".
        
- **Instituições e Universidades:** A **[[Moore School of Electrical Engineering]] da [[Pennsylvania State University (Penn State)]]** (onde o [[ENIAC]] foi construído) e o **[[Institute for Advanced Study (IAS)]] em [[Princeton University]]** (onde Von Neumann trabalhou) foram os berços dessas linguagens.
    
- **Motivações:** A Segunda Guerra Mundial e a Guerra Fria. A necessidade urgente de calcular trajetórias balísticas de artilharia, decifrar códigos criptográficos inimigos (como a máquina [[Enigma]]) e, posteriormente, simular explosões de bombas de hidrogênio. Os humanos precisavam que as máquinas calculassem em segundos o que matemáticos levavam meses para fazer.
    

### ❓ Só o binário é Linguagem de Máquina? Existem outras formas?

**Não, a linguagem de máquina não é obrigatoriamente binária.** Dizer que linguagem de máquina é apenas binária é um erro comum de generalização histórica. O binário (`0` e `1`) venceu o mercado por questões de **engenharia elétrica e física**, não por imposição lógica.

Existem e existiram outras formas de linguagem de máquina:

#### 1. [[Computadores Decimais (Base 10)]]

Os primeiros computadores comerciais não operavam em binário; suas linguagens de máquina nativas eram **decimais**.

- **[[ENIAC]] (1945):** Operava internamente em base 10 usando tubos de vácuo como contadores de anel (representando números de 0 a 9).
    
- **[[IBM 650]] (1953):** O computador mais popular da década de 1950. Sua linguagem de máquina consistia em instruções numéricas decimais de 10 dígitos (ex: `65 1234 5678` significava "Armazene o conteúdo no endereço...").
    

#### 2. [[Computadores Ternários (Base 3)]]

Em vez de ligado/desligado (`0` e `1`), utilizam três estados elétricos: positivo, neutro e negativo (`-1`, `0`, `+1`).

- **O [[Setun]] (1958):** Desenvolvido na **[[Universidade Estatal de Moscou]]** (Rússia/URSS) pelo cientista **[[Nikolai Brusentsov]]**. Sua linguagem de máquina operava em lógica ternária, que matematicamente é mais eficiente na densidade de informação do que a binária.
    

#### 3. Computação Analógica e Mecânica

A linguagem de máquina dos [[computadores mecânicos]] (como a [[Máquina Diferencial]] de **[[Charles Babbage]]** no século XIX, Reino Unido) era definida pela **posição física de engrenagens e alavancas**.

> **Por que o binário venceu?** <span style="background:#fff88f">Devido à física dos transistores de silício. É extremamente fácil, barato e imune a ruídos elétricos distinguir entre "passa corrente" (1) e "não passa corrente" (0). Criar chips que distinguem precisamente 10 níveis de voltagem sem errar é um pesadelo de engenharia.</span>
