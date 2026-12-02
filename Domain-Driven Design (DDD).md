
Domain-Driven Design (DDD) é um padrão e abordagem de [[Arquitetura de Software]] voltado ao desenvolvimento de sistemas complexos, baseando-se no modelo de negócio central (“domínio”) e suas regras. Introduzido por **[[Eric Evans]]** em 2004, o DDD busca alinhar software, linguagem e arquitetura aos objetivos e processos reais do negócio.

### Principais fatos

- **Autor original:** Eric Evans (2004).
    
- **Propósito:** Modelar software segundo o domínio de negócio.
    
- **Componentes-chave:** Design estratégico e tático.
    
- **Padrões centrais:** Entidades, Objetos de Valor, Agregados, Serviços e Repositórios.
    

### Design estratégico

A parte estratégica do DDD foca em estruturar o sistema em torno dos contextos e limites do domínio. Conceitos como **Subdomínios** (core, de suporte e genéricos) ajudam a identificar onde investir esforço de modelagem.  
O **Bounded Context** define fronteiras claras onde um modelo e uma linguagem são usados de forma consistente. O **Context Map** documenta as relações entre esses contextos, permitindo integração controlada e modularidade.

### Design tático

O design tático fornece padrões práticos para implementar cada contexto:

- **Entidades:** objetos com identidade e ciclo de vida (ex.: Cliente, Pedido).
    
- **Objetos de Valor:** imutáveis, sem identidade, descrevem atributos (ex.: Endereço).
    
- **Agregados:** agrupam entidades e valores garantindo consistência local.
    
- **Serviços de Domínio:** encapsulam comportamentos que não pertencem a uma única entidade.
    
- **Eventos de Domínio:** representam fatos significativos ocorridos no sistema.
    
- **Repositórios:** abstraem a persistência de agregados e entidades.
    

### Linguagem Ubíqua e colaboração

O DDD promove o uso de uma **linguagem ubíqua** — um vocabulário comum entre especialistas de domínio e desenvolvedores — usada em conversas, documentação e código. Essa prática reduz ambiguidades e melhora a comunicação entre negócio e tecnologia.

### Importância e aplicações

DDD é especialmente útil em domínios **complexos e mutáveis**, como finanças, saúde, logística e e-commerce, onde mudanças de regras e integração entre equipes são constantes. Ele não é uma arquitetura específica, mas pode coexistir com estilos como **Clean Architecture**, **Arquitetura Hexagonal** ou **Microservices**, servindo como base conceitual para modelar sistemas coesos e evolutivos.