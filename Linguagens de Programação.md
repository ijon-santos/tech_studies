[[História da Linguagem de Programação]]

Uma **linguagem de programação** é um **sistema formal** constituído por regras sintáticas (_como escrever_) e semânticas (_o que significa_) que permite **comunicar instruções a um computador**.

Em outras palavras: é o meio pelo qual **nós, humanos**, descrevemos [[Algoritmos]] e instruções que serão **traduzidos** para a linguagem que a máquina entende (linguagem de máquina, em binário).

---

# 📌 Elementos fundamentais

1. **[[Sintaxe]]**
    
    - Conjunto de regras que define como escrever comandos válidos.
        
    - Exemplo: em Python, `print("Olá")` é válido, mas `print Olá` não.
        
2. **[[Semântica]]**
    
    - Significado dos comandos escritos.
        
    - Exemplo: `x = 5 + 3` significa armazenar o valor `8` na variável `x`.
        
3. **[[Pragmática]]**
    
    - Forma como esses comandos são usados na prática para resolver problemas.
        

---

# 📌 Por que precisamos de linguagens de programação?

- O computador só entende **[[Linguagem de Máquina]]** (0 e 1).
    
- Programar diretamente em binário é **impraticável**.
    
- As linguagens foram criadas para oferecer **[[Abstração]]**, ou seja, formas mais próximas da linguagem humana para expressar a lógica de forma clara.
    

---

# 📌 Classificação das linguagens

1. **Por nível de abstração**
    
    - **[[Linguagem de Baixíssimo Nível]]**: [[Linguagem de Máquina]] (binária, ternária, decimal).
    
    - **[[Linguagem de Baixo Nível]]**: [[Assembly]] (próximo ao hardware, difícil de ler).
    
    - **[[Linguagem de Médio Nível]]**: [[Linguagem Intermediária]] ([[bytecode]]).
        
    - **[[Linguagem de Alto Nível]]**: [[Python]], [[Java]], [[C#]] (fáceis de entender e portáveis).
        
    - **[[Linguagem de Muito Alto Nível]]/ 4GL**: [[SQL]], [[Matlab]] (focados em domínios específicos).
        
2. **Por paradigma** (forma de organizar o pensamento lógico)
    
    - **[[Linguagem Imperativa]]/[[Linguagem Procedural]]**: [[C]], [[Pascal]] → descrevem passo a passo.
        
    - **[[ Orientada a objetos**: [[Java]], [[C++]], [[C#]], [[Python]] → usam classes/objetos.
        
    - **Funcional**: [[Haskell]], [[Scala]], [[Lisp]] → foco em funções matemáticas.
        
    - **Lógicas/declarativas**: [[Prolog]], [[SQL]] → descrevem o que fazer, não como fazer.
        
    - Muitas linguagens modernas são **multiparadigmas** ([[Python]], [[JavaScript]]).
        
3. **Por execução**
    
    - **[[Linguagem Compilada]]**: [[C]], [[Go]] (traduzidas para código de máquina antes de rodar).
        
    - **[[Linguagem Interpretada]]**: [[Python]], [[JavaScript]] (traduzidas enquanto executam).
        
    - **[[Linguagem Híbrida]]**: [[Java]], [[C#]] (compiladas para bytecode e executadas por máquinas virtuais).
        

---

# 📌 Importância para ADS

Na sua formação em **Análise e Desenvolvimento de Sistemas**, você vai usar linguagens de programação para:

- **Implementar algoritmos** que resolvem problemas do mundo real.
    
- **Construir sistemas e softwares** (aplicações web, desktop, mobile, APIs).
    
- **Aplicar paradigmas adequados** ao contexto (OO, funcional, procedural).
    
- **Conectar teoria e prática**: estruturas de dados, bancos de dados, redes, segurança.
    

Em ADS, você deve dominar não só a **sintaxe** de uma linguagem, mas também os **conceitos universais** da programação, que podem ser aplicados em qualquer linguagem.

[[Fortran]]  
[[Lisp]]  
[[ALGOL]]  
[[COBOL]]  
[[BASIC]]  
[[Pascal]]  
[[C]]  
[[C++]]  
[[Objective-C]]  
[[C#]]  
[[Java]]  
[[JavaScript]]  
[[TypeScript]]  
[[Python]]  
[[Ruby]]  
[[PHP]]  
[[Perl]]  
[[Swift]]  
[[Kotlin]]  
[[Go]]  
[[Rust]]  
[[D]]  
[[Zig]]  
[[Nim]]  
[[Crystal]]  
[[V]]  
[[Julia]]  
[[Haskell]]  
[[OCaml]]  
[[F#]]  
[[Standard ML]]  
[[Elm]]  
[[PureScript]]  
[[Idris]]  
[[Agda]]  
[[Scheme]]  
[[Racket]]  
[[Clojure]]  
[[Common Lisp]]  
[[Elixir]]  
[[Erlang]]  
[[Scala]]  
[[Groovy]]  
[[Hack]]  
[[Dart]]  
[[Smalltalk]]  
[[Self]]  
[[Squirrel]]  
[[Lua]]  
[[Tcl]]  
[[Awk]]  
[[PowerShell]]  
[[Bash]]  
[[Zsh]]  
[[Fish]]  
[[Batchfile]]  
[[Assembly]]  
[[NASM]]  
[[MASM]]  
[[Ada]]  
[[Modula-2]]  
[[Modula-3]]  
[[Oberon]]  
[[Oberon-2]]  
[[Delphi]]  
[[Object Pascal]]  
[[Free Pascal]]  
[[Rebol]]  
[[Red]]  
[[Io]]  
[[Factor]]  
[[Pike]]  
[[Chapel]]  
[[X10]]  
[[Haxe]]  
[[Monkey C]]  
[[ReasonML]]  
[[Rescript]]  
[[GDScript]]  
[[GameMaker Language]]  
[[TorqueScript]]  
[[AngelScript]]  
[[UnrealScript]]  
[[Blueprint]]  
[[Squirrel]]  
[[Pawn]]  
[[GLSL]]  
[[HLSL]]  
[[OpenCL C]]  
[[CUDA]]  
[[Verilog]]  
[[SystemVerilog]]  
[[VHDL]]  
[[Bluespec]]  
[[Scratch]]  
[[Snap]]  
[[Logo]]  
[[NetLogo]]  
[[Processing]]  
[[OpenSCAD]]  
[[PostScript]]  
[[Wolfram]]  
[[Mathematica]]  
[[MATLAB]]  
[[Octave]]  
[[R]]  
[[S]]  
[[APL]]  
[[J]]  
[[K]]  
[[Q]]  
[[Julia]]  
[[SPSS Syntax]]  
[[Stata]]  
[[SQL]]  
[[PL/SQL]]  
[[T-SQL]]  
[[PLpgSQL]]  
[[SQLite SQL]]  
[[GraphQL]]  
[[Cypher]]  
[[Gremlin]]  
[[MDX]]  
[[DAX]]  
[[ABAP]]  
[[COBOLScript]]  
[[Inform]]  
[[TADS]]  
[[ZIL]]  
[[Hy]]  
[[Janus]]  
[[Icon]]  
[[Unicon]]  
[[SETL]]  
[[SNOBOL]]  
[[SL5]]  
[[Prolog]]  
[[Mercury]]  
[[Picat]]  
[[CLIPS]]  
[[OPS5]]  
[[Eiffel]]  
[[Sather]]  
[[Ring]]  
[[Harbour]]  
[[xBase]]  
[[Clipper]]  
[[FoxPro]]  
[[Visual FoxPro]]  
[[ColdFusion]]  
[[CFScript]]  
[[LiveScript]]  
[[CoffeeScript]]  
[[Objective-J]]  
[[Reason]]  
[[AssemblyScript]]  
[[WebAssembly Text]]  
[[WebAssembly]]  
[[Ballerina]]  
[[Pony]]  
[[Red/System]]  
[[Grain]]  
[[Move]]  
[[Solidity]]  
[[Vyper]]  
[[Cadence]]  
[[Ink]]  
[[Golang Assembly]]  
[[JanusGraph]]  
[[NATURAL]]  
[[AutoHotkey]]  
[[AutoIt]]  
[[KornShell]]  
[[MQL4]]  
[[MQL5]]  
[[SML]]  
[[Ur]]  
[[ATS]]  
[[Clean]]  
[[Cyclone]]  
[[Falcon]]  
[[Genie]]  
[[Kit]]  
[[LiveCode]]  
[[MaxScript]]  
[[Monkey]]  
[[NATURAL ADABAS]]  
[[PPL]]  
[[RPG]]  
[[RPGLE]]  
[[S-Lang]]  
[[Seed7]]  
[[SPARK]]  
[[SuperCollider]]  
[[Turing]]  
[[Wren]]  
[[X++]]  
[[XQuery]]  
[[Xtend]]  
[[Yorick]]  
[[Zonnon]]
