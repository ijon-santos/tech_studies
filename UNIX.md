# 📌 O que é o UNIX?

O **UNIX** é um **sistema operacional multiprograma e multiusuário**, criado nos anos 1970 nos laboratórios Bell ([[Bell Labs]], da [[AT&T]]) por **[[Ken Thompson]], [[Dennis Ritchie]] e equipe**.

Ele foi projetado para ser:

- **Portável** (poder rodar em diferentes máquinas).
    
- **Simples e modular** (filosofia de “fazer uma coisa bem feita”).
    
- **Baseado em texto** (muitos comandos são feitos via terminal).
    
- **Multiusuário e multitarefa** (vários usuários e programas ao mesmo tempo).
    

---

# 📌 Principais características do UNIX

1. **Portabilidade**
    
    - Escrito em **[[C]]** (também criado nos Bell Labs por Dennis Ritchie).
        
    - Isso permitiu que fosse adaptado a diferentes hardwares.
        
2. **Estrutura hierárquica de arquivos**
    
    - Tudo é representado como **arquivo**: documentos, dispositivos, processos.
        
    - Organização em **árvore**: `/`, `/bin`, `/usr`, `/home`.
        
3. **Multiusuário e multitarefa**
    
    - Suporte a vários usuários simultâneos.
        
    - Permite rodar múltiplos processos ao mesmo tempo.
        
4. **[[Shell]]**
    
    - Interface de linha de comando que permite interação com o sistema.
        
    - Exemplos: **sh, bash, zsh, ksh**.
        
5. **Filosofia UNIX**
    
    - Programas pequenos, especializados e combináveis.
        
    - Exemplo: `ls | grep "txt"` (um comando gera saída, outro filtra).
        

---

# 📌 Impacto e herança

- **[[Linux]]**: inspirado diretamente no UNIX, é hoje o sistema mais usado em servidores, supercomputadores e Android.
    
- **[[BSD]] (Berkeley Software Distribution)**: variação acadêmica do UNIX, deu origem ao FreeBSD, NetBSD, OpenBSD.
    
- **[[macOS]] e [[iOS]]**: baseados em UNIX (Darwin, que vem do BSD).
    
- **Padrão [[POSIX]]**: define compatibilidade entre sistemas tipo UNIX.
    

---

# 📌 Exemplos de comandos UNIX

`ls        # lista arquivos pwd       # mostra diretório atual cd /home  # muda de diretório cat file  # exibe conteúdo de arquivo grep "palavra" file  # busca por texto ps        # lista processos kill 1234 # encerra processo com PID 1234`

---

# 📌 Importância em ADS

- **Administração de servidores** (a maioria roda Linux/Unix-like).
    
- **Desenvolvimento de sistemas** (ambientes de compilação, scripts e automação).
    
- **Conceitos de [[Sistema Operacional]]** (processos, memória, permissões, arquivos).
    
- **Base da computação moderna**: grande parte das ferramentas de rede, segurança e programação nasceu no UNIX.
    

---

✅ **Resumo (como especialista):**  
O **UNIX** é um sistema operacional histórico, criado nos anos 70, que revolucionou a computação ao introduzir **portabilidade, modularidade e a filosofia de “fazer uma coisa bem feita”**. Ele serviu de base para praticamente todos os sistemas modernos, incluindo **Linux, BSD e macOS**. Para quem estuda **ADS**, conhecer UNIX significa entender a raiz dos sistemas operacionais que você vai usar no dia a dia como desenvolvedor e analista.

# 📌 1. Origem e Licenciamento

|Aspecto|UNIX|Linux|
|---|---|---|
|**Criação**|Criado em 1969 nos **Bell Labs** por Ken Thompson, Dennis Ritchie e equipe|Criado em 1991 por **Linus Torvalds** como kernel livre inspirado no UNIX|
|**Licença**|Proprietário ou licenciado (AT&T, IBM, HP, etc.)|**Open Source** (GPL – GNU Public License), gratuito|
|**Base**|Originalmente escrito em **C**|Kernel escrito em **C**, mas complementado por ferramentas GNU|

---

# 📌 2. Filosofia e Design

- **UNIX**
    
    - Filosofia clássica: “fazer uma coisa bem feita”.
        
    - Estrutura modular, mas cada versão pode ser diferente (AIX, Solaris, HP-UX).
        
    - Tradicionalmente mais **rigoroso e comercial**.
        
- **Linux**
    
    - Inspirado na filosofia UNIX.
        
    - Modular e flexível, distribuído em várias **distribuições** (Ubuntu, Fedora, Debian, Arch).
        
    - Focado em **abertura, comunidade e personalização**.
        

---

# 📌 3. Portabilidade e Hardware

- **UNIX**
    
    - Portabilidade limitada: cada versão geralmente adaptada a um tipo específico de hardware (mainframes, servidores).
        
- **Linux**
    
    - Altamente portátil: roda em PCs, servidores, supercomputadores, celulares (Android), IoT.
        

---

# 📌 4. Kernel e Sistema

- **UNIX**
    
    - Sistema completo fechado, kernel + utilitários.
        
    - Menos atualizações comunitárias.
        
- **Linux**
    
    - Kernel Linux + utilitários GNU → forma sistemas Linux completos.
        
    - Atualizações constantes e colaborativas.
        

---

# 📌 5. Custo e Suporte

- **UNIX** → Geralmente pago, suporte comercial oficial.
    
- **Linux** → Gratuito, mas suporte comercial opcional (Red Hat, SUSE).
    

---

# 📌 6. Compatibilidade

- **UNIX** → Segue padrões POSIX, mas cada variante tem suas particularidades.
    
- **Linux** → Compatível com POSIX, mais homogêneo e consistente entre distribuições.
    

---

# 📌 7. Uso típico

- **UNIX** → Grandes empresas, bancos, mainframes, servidores corporativos.
    
- **Linux** → Servidores web, supercomputadores, desktops, desenvolvimento, dispositivos móveis, nuvem.
    

---

✅ **Resumo como especialista:**

- **UNIX** é o sistema operacional histórico, fechado e comercial, que serviu de base para a filosofia dos sistemas modernos.
    
- **Linux** é um sistema moderno, de código aberto, inspirado no UNIX, altamente portátil, gratuito e muito mais difundido no dia a dia e em ambientes de desenvolvimento.
    
- Em termos práticos para **ADS**, aprender Linux é essencial, enquanto UNIX é mais conceitual/histórico.