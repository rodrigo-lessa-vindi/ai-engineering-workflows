---
name: revisar-spec
description: Use quando PRD, TechSpec e tasks de uma funcionalidade já existirem em specify/specs/<slug>/ e o usuário quiser checar a consistência entre eles antes de implementar — requisito sem tarefa, tarefa sem origem, contradição com a constitution. Somente leitura; não use para revisar código (executar-review).
argument-hint: [slug da funcionalidade]
---

Análise somente leitura da consistência entre `prd.md`, `techspec.md` e `tasks.md`, contra `specify/memory/constitution.md` e `.agents/rules/`. Não altera nenhum arquivo: reporta achados e deixa a correção para a skill da etapa responsável.

## Fluxo de trabalho

1. **Carregar** — leia os três documentos, a constitution e as regras. Se faltar algum documento, pare e indique a skill que o cria.
   **Conclua quando:** os cinco insumos estiverem lidos.

2. **Verificar** — procure, nesta ordem:
   - **Cobertura:** RF/CA do PRD sem componente na TechSpec ou sem tarefa em `tasks.md`.
   - **Origem:** tarefa ou componente que não rastreia a nenhum RF/CA (possível escopo extra).
   - **Contradição:** valores, nomes, contratos ou regras diferentes entre documentos.
   - **Constitution:** decisão da TechSpec ou tarefa que viole um princípio ou regra.
   - **Ambiguidade e placeholders:** termos vagos ("rápido", "adequado") sem métrica, `[...]`, `TODO`.
   - **Ordem:** tarefa que depende de outra posterior.
   **Conclua quando:** cada verificação tiver sido feita sobre todos os requisitos.

3. **Reportar** — apresente uma tabela com severidade (Crítico, Alto, Médio, Baixo), local (arquivo e seção), problema e correção sugerida, mais um veredito: `Pronto para implementar` ou `Corrigir antes`. Qualquer achado Crítico ou Alto implica `Corrigir antes`.

Próxima etapa quando pronto: `executar-task`.
