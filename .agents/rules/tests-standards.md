# Padrões de testes

> Ponto de partida: ajuste às convenções reais do time (o limite de cobertura abaixo é uma sugestão).

## Princípios

- TDD: o teste falha primeiro, pelo motivo certo, e só então se implementa.
- Um teste verifica um comportamento; o nome o descreve: `Metodo_Cenario_ResultadoEsperado`.
- Estrutura Arrange / Act / Assert, sem lógica condicional no teste.
- Testes são independentes e determinísticos: sem ordem, sem relógio real, sem rede externa.
- Mocke apenas fronteiras (banco, HTTP, fila, relógio); não mocke o código sob teste.

## Níveis

- **Unitários:** regras de domínio e aplicação, sem I/O.
- **Integração:** API e infraestrutura reais (banco em contêiner, `WebApplicationFactory`).
- **E2E (Playwright):** fluxos críticos de usuário, em `tests/e2e/`, com seletores por papel ou `data-testid`.

## Cobertura

- Mínimo de **80%** de linhas nas camadas `Domain` e `Application`; código novo sem teste não é aceito.
- Cada critério de aceitação (CA) do PRD tem ao menos um teste automatizado que o cite.

## Organização

- Projetos de teste espelham os de produção: `tests/<Projeto>.UnitTests`, `tests/<Projeto>.IntegrationTests`.
- Estrutura de pastas interna espelha a do código testado.
