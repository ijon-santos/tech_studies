## 1. Definição Técnica (O que é)

O **Package** é uma coleção de classes, interfaces, enums e anotações relacionadas, que fornece um **namespace** único e um **nível de proteção** de acesso.

Um **Package** é um namespace (espaço de nomes) que agrupa logicamente um conjunto de tipos relacionados (classes, interfaces, enumerações e anotações). Ele funciona como um sistema de diretórios que resolve conflitos de nomenclatura e organiza a hierarquia do projeto.

## 2. O Package como Ferramenta de [[Encapsulamento]]

No [[Java]], o pacote é uma **unidade de visibilidade**. Ele define uma fronteira de proteção através do [[Modificadores de Acesso]] **default** (também chamado de _package-private_).

- **Proteção de Grupo:** Classes dentro do mesmo pacote podem acessar membros uns dos outros que não estão marcados como `private`, sem que esses membros precisem ser expostos ao resto do mundo (`public`).
    
- **Confiança Mútua:** O design do Java assume que classes no mesmo pacote são "colaboradoras próximas" e têm permissão para conhecer detalhes internos que seriam perigosos se expostos globalmente.
    

## 3. As Três Funções Primordiais

### A. Namespace (Evitar colisões)

Permite que existam duas classes com o mesmo nome em um sistema, desde que estejam em pacotes diferentes.

> Exemplo: `java.util.List` vs `java.awt.List`. Sem o pacote, o compilador não saberia qual lista você deseja usar.

### B. Organização Hierárquica

Segue<span style="background:#fff88f"> a convenção de domínio reverso (ex: `br.com.fiap.fintech`)</span>. Isso garante que o seu código seja estruturalmente único no ecossistema global de software.

### C. Controle de Acesso e Modularização

O pacote é a base para a criação de **APIs internas**. Você pode ter 10 classes em um pacote, mas marcar apenas uma como `public`. Isso encapsula a complexidade: quem usa o pacote só vê a "porta de entrada", enquanto as outras 9 classes trabalham escondidas nos bastidores.

---

## 4. O Package no Ciclo de Vida do Código

- **No código fonte (`.java`):** É declarado na primeira linha do arquivo: `package com.projeto;`.
    
- **No sistema de arquivos:** Deve obrigatoriamente corresponder a uma estrutura de pastas: `com/projeto/`.
    
- **No arquivo compilado (`.class`):** O nome do pacote é incorporado ao nome da classe, criando o que chamamos de **Fully Qualified Name** (ex: `java.lang.String`).