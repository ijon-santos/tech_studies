É um sistema usa arquitetura monolítica
Mas também é o nome da própria aplicação monolítica

Uma **aplicação monolítica** é um modelo de arquitetura de software em que **todas as funcionalidades do sistema estão <span style="background:#fff88f">concentradas em um único bloco de código</span> e são executadas como uma única unidade**.

### Em termos práticos

Imagine um sistema com:

- interface (frontend),
- regras de negócio (backend),
- acesso a banco de dados.

No monolito, tudo isso está:

- no **mesmo projeto**
- no **mesmo deploy**
- geralmente rodando no **mesmo servidor/processo**

---

## Características principais

### 1. Código unificado

Tudo fica dentro de uma única base de código (codebase).

### 2. Deploy único

Você não sobe partes do sistema — sobe **tudo de uma vez**.

### 3. Alto acoplamento

Os módulos são fortemente dependentes entre si. Uma mudança em um ponto pode impactar outras partes.

### 4. Escalabilidade limitada

Para escalar, você precisa escalar a aplicação inteira, mesmo que só uma parte precise.

---

## Exemplo simples

Um e-commerce monolítico teria:

- cadastro de usuários
- catálogo de produtos
- carrinho
- pagamento

Tudo dentro do mesmo sistema. Se o módulo de pagamento tiver problema, pode afetar o sistema inteiro.

---

## Vantagens

- Mais simples de desenvolver no início
- Mais fácil de testar localmente
- Menos complexidade de infraestrutura
- Ideal para projetos pequenos ou [[MVP]]

---

## Desvantagens

- Difícil de escalar com crescimento
- Manutenção mais complexa ao longo do tempo
- Deploy mais arriscado (qualquer mudança afeta tudo)
- Dificuldade para equipes grandes trabalharem em paralelo

---

## Comparação rápida com microservices

| Monolito        | [[Microserviços]]           |
| --------------- | --------------------------- |
| Tudo junto      | Dividido em vários serviços |
| Deploy único    | Deploy independente         |
| Mais simples    | Mais complexo               |
| Escala limitada | Alta escalabilidade         |

---

## Quando usar monolito?

- Projetos pequenos ou médios
- MVPs (produto inicial)
- Times pequenos
- Quando você quer validar ideia rapidamente

Veja também [[Monólito Modular]]