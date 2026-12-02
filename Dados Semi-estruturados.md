Se os dados estruturados são como uma planilha rígida e os não estruturados são como um vídeo ou um áudio, os **dados semiestruturados** são o "meio-termo" inteligente.

Eles não estão presos a tabelas fixas (linhas e colunas), mas possuem **marcadores, tags ou chaves** que separam os elementos e impõem uma hierarquia própria.

---

### Principais Características

- **Autodescritivos:** O próprio dado contém a descrição da sua estrutura (os nomes dos campos vêm junto com os valores).
    
- **Esquema Flexível:** Diferente do SQL, onde todas as linhas de uma tabela devem ter as mesmas colunas, aqui cada registro pode ter campos diferentes.
    
- **Hierarquia:** Geralmente são organizados em árvores (um campo dentro de outro).
    

---

### Exemplos Comuns

1. **[[JSON]] (JavaScript Object Notation):** O padrão ouro das APIs modernas.
    
2. **[[XML]] (eXtensible Markup Language):** Muito usado em notas fiscais eletrônicas (NF-e) e sistemas legados.
    
3. **[[NoSQL]] (Bancos de Documentos):** Bancos como o MongoDB armazenam dados exatamente nesse formato, permitindo que você adicione campos novos sem precisar rodar um `ALTER TABLE`.
4. [[HTML]]As páginas da web têm uma estrutura de tags, mas o conteúdo dentro delas é altamente variável.
5. [[YAML]] **(.yaml / .yml):** Frequentemente usado para arquivos de configuração (Docker, Kubernetes) por ser mais legível para humanos que o JSON.
    

---

### Por que são importantes na Ciência de Dados?

No seu dia a dia em ADS ou Engenharia de Dados, você encontrará dados semiestruturados principalmente na **coleta de dados (Ingestão)**.

- **Web Scraping:** O HTML de um site é semiestruturado.
    
- **Logs de Servidor:** Registros de acessos que variam conforme o tipo de erro ou ação do usuário.
    
- **Integração de Sistemas:** Quase toda comunicação entre um front-end e um back-end hoje passa por JSON.
    

### Resumo da "Escada" de Dados

|**Tipo**|**Rigidez**|**Exemplo**|
|---|---|---|
|**Estruturado**|Alta (Schema-on-Write)|SQL Server, PostgreSQL|
|**Semiestruturado**|Média (Self-describing)|JSON, XML, NoSQL|
|**Não Estruturado**|Nenhuma (Schema-on-Read)|PDFs, Imagens, E-mails|