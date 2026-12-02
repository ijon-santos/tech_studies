# 🎨 O que é CSS

**CSS (Cascading Style Sheets)** é a **linguagem usada para estilizar documentos [[HTML]]**, controlando **aparência, layout e apresentação visual** de páginas web.

- “Cascading” → significa que os estilos podem **“cascatear”** (herdar e sobrescrever regras).
    
- CSS não altera o conteúdo (HTML), mas **decora, organiza e posiciona elementos**.
    
- É uma das **três tecnologias fundamentais da Web**, junto com **HTML (estrutura)** e **[[JavaScript]] (comportamento)**.
    

---

# 🏛️ Origem e Evolução do CSS

- Criado por **[[Håkon Wium Lie]]** em **1994**, enquanto trabalhava no **[[CERN]]**, em colaboração com [[Tim Berners-Lee]].
    
- Objetivo: **separar conteúdo (HTML) de estilo (CSS)**, permitindo manutenção mais fácil e páginas mais consistentes.
    
- Evolução:
    
    1. **CSS1 (1996)** → cores, fontes, margens, alinhamento
        
    2. **CSS2 (1998)** → posicionamento absoluto/relativo, media queries básicas
        
    3. **CSS3 (2011–hoje)** → módulos separados, transições, animações, gradientes, flexbox, grid, responsividade
        

---

# ⚙️ Como o CSS Funciona na Web

1. HTML define a **estrutura do conteúdo**.
    
2. CSS aplica **estilos e layout** aos elementos HTML.
    
3. O navegador interpreta **HTML + CSS** e renderiza a página visualmente.
    
4. Regras **cascateiam**: estilos mais específicos ou inline sobrescrevem os gerais.
    

**Exemplo simples:**

`<!DOCTYPE html> <html lang="pt-BR"> <head>   <meta charset="UTF-8">   <title>Exemplo CSS</title>   <style>     body {       background-color: #f0f0f0;       font-family: Arial, sans-serif;     }     h1 {       color: #2a9d8f;       text-align: center;     }     p {       color: #264653;       font-size: 18px;       line-height: 1.5;     }   </style> </head> <body>   <h1>Bem-vindo à Web</h1>   <p>Este é um exemplo de página estilizada com CSS.</p> </body> </html>`

---

# 🧩 Componentes do CSS

1. **Seletores** → definem **quais elementos** receberão estilo (`h1`, `.classe`, `#id`)
    
2. **Propriedades** → definem **o que será estilizado** (`color`, `font-size`, `margin`)
    
3. **Valores** → determinam **como será o estilo** (`red`, `16px`, `center`)
    
4. **Cascata e Herança** → regras mais específicas ou inline sobrescrevem regras gerais
    

---

# 🌍 Funções do CSS na [[WWW]]

1. **Design e estética** → cores, fontes, bordas, sombras
    
2. **Layout e posicionamento** → Flexbox, Grid, float, posicionamento absoluto/relativo
    
3. **Responsividade** → media queries para desktops, tablets e smartphones
    
4. **Interatividade visual** → transições, animações, transformações
    
5. **Acessibilidade** → contraste, fontes legíveis, foco visual, navegação por teclado
    

---

# 🔑 Importância do CSS

- **Separação de responsabilidades:** HTML = conteúdo, CSS = aparência
    
- **Manutenção facilitada:** mudanças no estilo não alteram conteúdo
    
- **Consistência visual:** uso de classes e estilos globais
    
- **Experiência do usuário ([[UX]]):** páginas mais agradáveis, intuitivas e legíveis
    

---

# ✅ Resumo

|Aspecto|Detalhes|
|---|---|
|Nome|CSS (Cascading Style Sheets)|
|Criador|Håkon Wium Lie, 1994, CERN|
|Função|Estilizar páginas HTML: cores, fontes, layout, animações|
|Relação com WWW|Trabalha junto com HTML e JS para entregar páginas interativas e visualmente agradáveis|
|Evolução|CSS1 → CSS2 → CSS3 (módulos, animações, Grid, Flexbox, responsividade)|