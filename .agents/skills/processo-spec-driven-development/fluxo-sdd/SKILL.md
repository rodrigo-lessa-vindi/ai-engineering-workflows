---
name: fluxo-sdd
description: Use quando o usuário quiser desenvolver uma funcionalidade com Spec-Driven Development, perguntar em que etapa do processo está ou qual é a próxima, ou pedir para continuar uma funcionalidade já iniciada em specify/specs/. Descobre o estado e indica a skill da próxima etapa.
argument-hint: [slug da funcionalidade ou descrição]
---

Orquestra o fluxo. Descobre em que etapa a funcionalidade está, indica a skill certa e não pula etapas.

## Etapas

| # | Etapa | Skill | Artefato | Pronto quando |
| --- | --- | --- | --- | --- |
| 1 | Requisitos | `criar-prd` | `specify/specs/<slug>/prd.md` | `Status: Aprovado` |
| 2 | Técnica | `criar-tech-spec` | `specify/specs/<slug>/techspec.md` | `Status: Aprovado` |
| 3 | Tarefas | `criar-tasks` | `specify/specs/<slug>/tasks.md` | `Status: Aprovado` |
| 4 | Consistência | `revisar-spec` | relatório | veredito `Pronto para implementar` |
| 5 | Implementação | `executar-task` | código + commits | todas as tarefas `[x]` |
| 6 | Validação | `executar-tests` | relatório | veredito `Aprovado` |
| 7 | Revisão | `executar-review` | relatório | veredito `Pronto para integrar` |

## Fluxo de trabalho

1. **Identificar a funcionalidade** — se o usuário passou um slug, use-o; senão liste as pastas de `specify/specs/` e pergunte qual, ou se é uma nova (nesse caso a etapa é 1).
2. **Descobrir a etapa** — leia os artefatos existentes e o `Status` de cada um. A etapa atual é a primeira cujo artefato falta ou não está aprovado. Para as etapas 4, 6 e 7, que não geram arquivo, confira se `tasks.md` está todo marcado `[x]` e o histórico da branch.
3. **Informar e acionar** — diga em uma linha em que etapa está e invoque a skill correspondente. Antes de passar para a próxima etapa, confirme que a anterior foi aprovada pelo usuário.
4. **Antes da etapa 1** — se `specify/memory/constitution.md` ainda estiver só com o esqueleto, avise que as skills dependem dela e proponha preenchê-la primeiro.
