---
name: criar-tasks
description: Use quando existirem PRD e TechSpec aprovados em specify/specs/<slug>/ e o usuário quiser decompor a implementação em tarefas pequenas, ordenadas e verificáveis (terceira etapa do fluxo PRD → TechSpec → tasks). Não use para escrever requisitos (criar-prd), decisões técnicas (criar-tech-spec) ou para implementar (executar-task).
argument-hint: [slug da funcionalidade]
---

Transforma a TechSpec em uma lista de tarefas que um agente sem contexto consegue executar uma a uma. Cada tarefa é pequena (uma intenção, poucos arquivos), tem caminhos exatos, critério de conclusão verificável e vínculo com os requisitos.

## Fluxo de trabalho

1. **Validar a entrada** — leia `specify/specs/[slug]/prd.md` e `techspec.md`. Ambos devem estar com `Status: Aprovado`; senão, pare e indique a skill da etapa pendente.
   **Conclua quando:** os dois documentos estiverem aprovados.

2. **Mapear arquivos** — liste os arquivos que serão criados ou alterados e a responsabilidade de cada um, seguindo `.agents/rules/folder-structure.md`.
   **Conclua quando:** todo componente da TechSpec tiver um caminho de arquivo.

3. **Decompor** — leia `./references/template.md` na íntegra e siga sua estrutura. Regras:
   - Ordene por dependência: domínio → aplicação → infraestrutura → API → integração.
   - Para cada tarefa, o teste vem primeiro (falhando) e depois a implementação; indique o comando que prova a conclusão.
   - Cada tarefa cita os RF/CA que atende e os arquivos exatos.
   - Marque como `[P]` as tarefas independentes que podem rodar em paralelo.
   - Sem placeholders como "tratar erros" ou "adicionar validação": escreva o que fazer.
   **Conclua quando:** cada tarefa couber em um único commit e todo RF/CA estiver coberto por pelo menos uma tarefa.

4. **Autoavaliar** — confira cobertura (todo CA tem tarefa e teste), ordem (nenhuma tarefa depende de outra posterior), consistência de nomes e assinaturas entre tarefas e ausência de placeholders.
   **Conclua quando:** a conferência não encontrar lacunas.

5. **Salvar e obter aprovação** — grave em `specify/specs/[slug]/tasks.md` com `Status: Rascunho`, peça revisão e só marque `Aprovado` com aprovação explícita.

Próxima etapa: `revisar-spec` (consistência) e depois `executar-task`.
