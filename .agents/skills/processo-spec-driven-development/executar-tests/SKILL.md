---
name: executar-tests
description: Use quando as tarefas de uma funcionalidade estiverem implementadas e o usuário quiser validar o resultado — build, testes, cobertura mínima e cada critério de aceitação do PRD verificado com evidência — antes de declarar a funcionalidade pronta ou abrir PR. Não use para implementar (executar-task).
argument-hint: [slug da funcionalidade]
---

Verificação com evidência. Nenhuma afirmação de "pronto", "passando" ou "corrigido" vale sem o comando ter sido executado nesta sessão e a saída lida.

## Fluxo de trabalho

1. **Carregar** — leia `specify/specs/[slug]/prd.md` (critérios CA), `tasks.md` (validação final) e `.agents/rules/tests-standards.md` (cobertura mínima e organização). Obtenha os comandos de build e teste na seção "Testes, validações e build" de `AGENTS.md`; se estiver vazia, pergunte ao usuário e preencha-a.
   **Conclua quando:** você tiver a lista de CA e os comandos exatos.

2. **Executar** — rode, nesta ordem, build, testes unitários, testes de integração e (se aplicável) E2E, e cobertura. Leia a saída completa de cada comando: contagem de falhas, warnings e percentual de cobertura.
   **Conclua quando:** todos os comandos tiverem sido executados e a saída lida.

3. **Verificar cada CA** — para cada critério de aceitação, aponte o teste que o cobre e o resultado dele. CA sem teste automatizado: execute a verificação manual descrita ou marque como **não verificado**.
   **Conclua quando:** todo CA estiver como Verificado, Falhou ou Não verificado.

4. **Reportar** — apresente uma tabela CA → teste → resultado, as contagens e a cobertura, com o veredito `Aprovado` (tudo verde, cobertura atingida, nenhum CA falhou ou ficou sem verificação) ou `Reprovado` (lista do que falhou). Nunca arredonde falha para sucesso nem omita CA não verificado.

Se `Reprovado`, volte a `executar-task` para corrigir. Se `Aprovado`, siga para `executar-review`.
