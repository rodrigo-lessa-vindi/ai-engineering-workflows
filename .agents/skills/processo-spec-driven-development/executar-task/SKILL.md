---
name: executar-task
description: Use quando houver tasks.md aprovado em specify/specs/<slug>/ e o usuário quiser implementar uma ou mais tarefas em C# .NET com TDD. Não use para criar a lista de tarefas (criar-tasks), para rodar a validação final (executar-tests) ou para revisar código (executar-review).
argument-hint: [slug] [id da tarefa, ex.: T1]
---

Implementa **uma tarefa por vez**, seguindo o passo a passo de `tasks.md` com TDD (teste falhando → implementação mínima → teste passando). Apenas o que a tarefa pede; nada além.

## Fluxo de trabalho

1. **Preparar** — leia `tasks.md` e localize a tarefa pedida (ou a primeira não concluída cujas dependências estejam concluídas). Leia a TechSpec nos pontos que ela cita, `AGENTS.md` e as regras em `.agents/rules/`. Confirme que `git status` está limpo e que está em uma branch ou worktree de trabalho, nunca direto na `main`; se não estiver, crie uma branch `feature/[slug]`.
   **Conclua quando:** você souber os arquivos, o teste e o comando de verificação da tarefa.

2. **Vermelho** — escreva o teste descrito na tarefa e rode o comando indicado. Ele deve falhar pelo motivo esperado (comportamento ausente, não erro de compilação ou de digitação).
   **Conclua quando:** a falha esperada for observada e registrada.

3. **Verde** — escreva o código mínimo para passar, nos arquivos listados. Se precisar tocar em arquivo fora da lista, pare, informe o usuário e atualize `tasks.md` antes de seguir.
   **Conclua quando:** o teste da tarefa passar e os testes que já existiam continuarem passando.

4. **Refatorar e checar padrões** — remova duplicação sem alterar comportamento e confira as regras de `csharp-standards.md` (async, logging, dependências entre camadas). Rode build e testes novamente.
   **Conclua quando:** build sem warnings e testes verdes.

5. **Registrar** — marque os passos como `[x]` em `tasks.md`, faça um commit com a mensagem indicada na tarefa e informe o resultado com a saída do comando de verificação.
   **Conclua quando:** a tarefa estiver commitada e marcada como concluída.

6. **Continuar ou parar** — se o usuário pediu várias tarefas, volte ao passo 1 para a próxima. Se um teste falhar de forma inesperada, pare e diagnostique a causa antes de alterar o código; não adivinhe correções.

Após a última tarefa: `executar-tests` e depois `executar-review`.
