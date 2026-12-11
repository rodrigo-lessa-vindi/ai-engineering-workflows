---
name: criar-prd
description: Use quando o usuário pedir um PRD (Documento de Requisitos de Produto) ou quiser definir problema, requisitos e escopo de uma nova funcionalidade ou produto — primeira etapa do fluxo PRD → TechSpec → tasks. Não use para especificação técnica (criar-tech-spec) nem para decompor em tarefas (criar-tasks).
argument-hint: [descrição da funcionalidade]
---

O PRD define o problema, os objetivos, os resultados esperados, as restrições e o escopo. Objetivos e resultados devem ter critérios mensuráveis. Detalhes de implementação — arquitetura, código — pertencem à TechSpec e ficam fora do PRD.

## Fluxo de trabalho

1. **Explorar o contexto** — leia `specify/memory/constitution.md`, `AGENTS.md` e os specs existentes em `specify/specs/` para evitar duplicar ou contradizer o que já existe.
   **Conclua quando:** você souber quais princípios do projeto e quais funcionalidades já especificadas se relacionam com o pedido.

2. **Verificar o escopo** — se o pedido abranger vários subsistemas ou funcionalidades independentes, proponha dividir em um PRD por funcionalidade e confirme com o usuário qual vem primeiro.
   **Conclua quando:** o pedido tiver um único escopo coeso.

3. **Esclarecer** — pergunte ao usuário com `AskUserQuestion`, **um tópico por rodada**, preferindo opções de múltipla escolha. Tópicos:
   - Problema a ser resolvido e metas mensuráveis
   - Usuários principais, histórias de usuário e fluxos principais
   - Funcionalidades centrais: entradas, saídas e ações
   - Itens fora do escopo e dependências
   - Diretrizes de UI/UX e acessibilidade

   Para regras de negócio específicas do domínio, pesquise na web em vez de perguntar.
   Registre como **Premissa** o que o usuário não souber responder e como **Questão em aberto** o que bloqueia uma decisão.
   **Conclua quando:** cada seção do template tiver uma resposta, uma premissa ou uma questão em aberto registrada.

4. **Redigir** — leia `./references/template.md` desta skill na íntegra e siga sua estrutura exatamente. Numere histórias (US), requisitos (RF) e critérios (CA) e vincule cada CA a pelo menos um RF.
   **Conclua quando:** toda seção estiver preenchida com informação específica da funcionalidade e nenhum placeholder `[...]` restar.

5. **Autoavaliar** — releia o documento procurando placeholders, contradições entre seções, requisitos ambíguos (dois leitores entenderiam coisas diferentes), CA não verificável e RF sem CA. Corrija no próprio arquivo.
   **Conclua quando:** a releitura não encontrar nenhum desses problemas.

6. **Salvar e obter aprovação** — grave em `specify/specs/[slug]/prd.md` (slug da funcionalidade em kebab-case), com `Status: Rascunho`. Informe o caminho, resuma em uma linha e peça ao usuário para revisar. Só mude para `Status: Aprovado` quando o usuário aprovar explicitamente.
   **Conclua quando:** o usuário aprovar o PRD ou pedir ajustes (volte ao passo 4).

Próxima etapa após a aprovação: `criar-tech-spec`.
