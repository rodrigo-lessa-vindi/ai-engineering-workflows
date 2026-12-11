# Especificação Técnica (TechSpec)

- **Funcionalidade:** [nome]
- **Slug:** [kebab-case]
- **PRD:** `specify/specs/[slug]/prd.md`
- **Status:** Rascunho | Aprovado
- **Data:** [AAAA-MM-DD]

## Resumo técnico

[Em um parágrafo: abordagem escolhida, por que foi escolhida e as principais alternativas descartadas.]

## Arquitetura

[Componentes novos e alterados, responsabilidades de cada camada (Api, Application, Domain, Infrastructure) e fluxo de dependências. Inclua um diagrama simples quando ajudar.]

## Contratos

[Endpoints (método, rota, request, response, códigos de erro), mensagens/eventos e interfaces públicas entre camadas, com tipos.]

## Modelo de dados

[Entidades, relacionamentos, migrações, índices e regras de integridade. Indique o impacto em dados existentes.]

## Regras de negócio e fluxos

[Fluxos principais, validações, estados e casos de erro, referenciando os RF do PRD.]

## Não funcionais

[Desempenho, segurança, observabilidade (logs, métricas, health checks), resiliência e configuração.]

## Estratégia de testes

[Unitários, integração e E2E: o que cobrir em cada nível, dados de teste e dependências simuladas. Siga `.agents/rules/tests-standards.md`.]

## Rastreabilidade

| Requisito | Componente / arquivo | Teste que valida |
| --- | --- | --- |
| RF1 / CA-01 | [classe ou arquivo] | [teste] |

## Riscos e mitigações

- [risco] — [mitigação]

## Plano de rollout

[Feature flag, migração, ordem de deploy e como reverter.]

## Decisões em aberto

[Pendências técnicas. Escreva "Nenhuma" se não houver.]
