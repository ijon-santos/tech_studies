**DSL** significa **Linguagem Específica de Domínio** (ou _Domain-Specific Language_). É uma linguagem de programação ou de modelagem focada em resolver um problema muito específico dentro de um domínio limitado.

A principal característica de uma DSL é que ela oferece uma sintaxe e vocabulário altamente especializados e otimizados para aquele domínio, tornando a solução de problemas nesse contexto muito mais simples e expressiva do que se fosse usada uma Linguagem de Propósito Geral (GPL, como Python, Java ou C#).

## I. Tipos de DSL

As DSLs são frequentemente divididas em duas categorias:

### 1. DSLs Externas

São linguagens independentes que possuem sua própria sintaxe, _parsers_ e ferramentas, exigindo um compilador ou interpretador dedicado.

| **Característica**     | **Exemplo**             | **Relação com Declarativo**                                             |
| ---------------------- | ----------------------- | ----------------------------------------------------------------------- |
| **Definição de Dados** | **[[SQL]]**             | _Totalmente Declarativa._ Focada em consultar dados em um SGBD.         |
| **Estrutura**          | **[[HTML]]**            | _Totalmente Declarativa._ Focada em estruturar páginas web.             |
| **Configuração**       | **[[YAML]] / [[JSON]]** | _Declarativas._ Focadas em definir a estrutura de dados/configurações.  |
| **Infraestrutura**     | **[[Terraform]] HCL**   | _Declarativa._ Focada em declarar o estado final de uma infraestrutura. |

### 2. DSLs Internas (ou _Embedded DSLs_)

São linguagens que usam a sintaxe de uma linguagem hospedeira (GPL) para criar uma biblioteca ou _API_ que imita uma linguagem específica de domínio.

| **Exemplo**                        | **Linguagem Hospedeira** | **Domínio**                   | **Natureza Declarativa**                                                                             |
| ---------------------------------- | ------------------------ | ----------------------------- | ---------------------------------------------------------------------------------------------------- |
| **[[LINQ]]**                       | [[C#]] / [[.NET]]        | Consulta a coleções de dados. | Sintaxe declarativa de consulta embutida.                                                            |
| **[[RSpec]]**                      | [[Ruby]]                 | Especificação de testes.      | Sintaxe declarativa para descrever o comportamento esperado ("o quê").                               |
| **[[Pandas]] (algumas operações)** | [[Python]]               | Manipulação de dados.         | Funções como `.groupby()`, `.filter()` e `.apply()` são mais declarativas do que _loops_ explícitos. |

---

## II. DSL e Linguagem Declarativa: Uma Relação Forte

A Linguagem Específica de Domínio (DSL) e o Paradigma Declarativo se complementam de forma poderosa:

1. **Foco no Domínio:** Uma DSL é projetada para o domínio, permitindo que a sintaxe se alinhe à linguagem humana usada naquele contexto.
    
2. **Abstração:** Muitas DSLs são criadas para _abstrair_ processos complexos. A maneira mais eficiente de fazer isso é permitir que o usuário declare o **O QUÊ**, deixando o **COMO** para o _engine_ subjacente.
    
3. **Expressividade:** Ao focar no resultado (declarativo), a DSL se torna incrivelmente concisa e expressiva para o seu domínio.
    

### Exemplo: Gerenciamento de Configuração (Ansible)

- **Domínio:** Automatizar a configuração de servidores.
    
- **DSL Externa (YAML):**
    

YAML

```
# Tarefa: Certificar que o servidor web está instalado
- name: ensure apache is at the latest version
  ansible.builtin.apt:
    name: apache2
    state: latest
```

**Análise:** O código acima é altamente **declarativo**. Ele não diz "Execute este comando, depois aquele, e verifique o resultado". Ele simplesmente **declara** que o estado **desejado** é: "o pacote `apache2` deve estar na versão `latest`". O Ansible (o _engine_ imperativo por baixo) descobre o **como** fazer (ex: `apt-get install apache2`).

---

## III. Vantagens e Desvantagens das DSLs

|**Aspecto**|**Vantagens**|**Desvantagens**|
|---|---|---|
|**Produtividade**|Maior produtividade e velocidade de desenvolvimento dentro do domínio.|Pode ser complexo de integrar com linguagens de propósito geral.|
|**Legibilidade**|Código altamente legível e compreensível por não-programadores ou especialistas no domínio.|Não é flexível; se a solução exigir algo _fora_ do domínio, a DSL falha.|
|**Manutenção**|Mais fácil de manter, pois a lógica de negócio é muito clara.|Custo inicial para criar (DSLs externas) e manter o _parser_ e o _runtime_.|