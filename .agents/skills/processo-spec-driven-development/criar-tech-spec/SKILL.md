---
name: criar-tech-spec
description: Use quando existir um PRD aprovado em specify/specs/<slug>/prd.md e o usuário quiser definir como implementá-lo — arquitetura, contratos, modelo de dados, camadas C# e estratégia de testes (segunda etapa do fluxo PRD → TechSpec → tasks). Não use para definir requisitos de produto (criar-prd) nem para listar tarefas (criar-tasks).
argument-hint: [slug da funcionalidade]
---

A TechSpec define **como** o PRD será implementado: decisões de arquitetura, contratos, dados, riscos e testes. Ela responde a cada RF e CA do PRD e respeita a constitution e as regras em `.agents/rules/`. Não contém listas de tarefas — isso é `criar-tasks`.

## Fluxo de trabalho

1. **Validar a entrada** — leia `specify/specs/[slug]/prd.md`. Se não existir ou não estiver com `Status: Aprovado`, pare e indique `criar-prd`. Se houver Questões em aberto, resolva-as com o usuário antes de continuar.
   **Conclua quando:** o PRD estiver aprovado e sem questões em aberto bloqueantes.

2. **Explorar o código e as regras** — leia `specify/memory/constitution.md`, `AGENTS.md`, todos os arquivos de `.agents/rules/` e o código existente em `src/` relacionado (camadas, padrões, módulos vizinhos). Siga os padrões existentes antes de propor novos.
   **Conclua quando:** você conseguir citar os arquivos e padrões que a funcionalidade vai reutilizar ou estender.

3. **Propor abordagens** — apresente 2–3 abordagens com trade-offs e sua recomendação, e peça a escolha com `AskUserQuestion`. Decisões pequenas e óbvias não precisam de alternativas.
   **Conclua quando:** o usuário escolher a abordagem.

4. **Redigir** — leia `./references/template.md` na íntegra e siga sua estrutura. Cada RF e CA do PRD deve aparecer na tabela de rastreabilidade com o componente que o atende e o teste que o valida. Apresente por seção quando a complexidade pedir e confirme com o usuário.
   **Conclua quando:** toda seção estiver preenchida e todo RF/CA tiver componente e teste.

5. **Autoavaliar** — procure placeholders, contradições com a constitution ou o PRD, RF/CA sem cobertura, interfaces ambíguas e itens que contradigam o código existente. Corrija no arquivo.
   **Conclua quando:** a releitura não encontrar esses problemas.

6. **Salvar e obter aprovação** — grave em `specify/specs/[slug]/techspec.md` com `Status: Rascunho`. Informe o caminho e peça revisão. Só marque `Status: Aprovado` com aprovação explícita.

Próxima etapa após a aprovação: `criar-tasks`.
