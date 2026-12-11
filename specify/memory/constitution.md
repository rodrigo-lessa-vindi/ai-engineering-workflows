# Constitution do projeto

Princípios inegociáveis. As skills do fluxo SDD leem este arquivo antes de especificar ou implementar. Uma decisão que viole um princípio exige emenda explícita aqui, não uma exceção silenciosa.

> Rascunho inicial: revise e ajuste cada princípio.

## Princípios

1. **Spec primeiro.** Nenhuma funcionalidade é implementada sem PRD, TechSpec e tasks aprovados em `specify/specs/<slug>/`.
2. **Teste primeiro.** Todo código de produção nasce de um teste que falhou. Cobertura mínima conforme `.agents/rules/tests-standards.md`.
3. **Camadas respeitadas.** `Api → Application → Domain`; `Domain` não depende de nada. Detalhes em `.agents/rules/csharp-standards.md`.
4. **Assíncrono de ponta a ponta.** Sem bloqueio de threads; `CancellationToken` propagado.
5. **Observável por padrão.** Logs estruturados, health check em `GET /health`, sem dados sensíveis em log.
6. **Segurança na borda.** Toda entrada externa é validada; segredos nunca no repositório.
7. **Mudança mínima.** Cada tarefa altera só o necessário; refatoração fora do escopo vira tarefa própria.
8. **Evidência antes de afirmação.** "Pronto" só depois de build e testes executados e lidos.

## Stack

- Backend: C# .NET 10 (Web API e Worker), em `src/`.

## Governança

- Mudanças nesta constitution são feitas por PR próprio, com justificativa.
- Em conflito, a ordem de precedência é: constitution > regras em `.agents/rules/` > TechSpec > tasks.
