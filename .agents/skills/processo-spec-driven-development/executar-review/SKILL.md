---
name: executar-review
description: Use quando a implementação de uma funcionalidade estiver concluída e validada (executar-tests aprovado) e o usuário quiser revisar o código contra a TechSpec, a constitution e as regras antes de abrir PR ou integrar. Não use para revisar documentos de spec (revisar-spec) nem para implementar (executar-task).
argument-hint: [slug da funcionalidade]
---

Revisão do código alterado contra o que foi especificado. Diferente de `revisar-spec`, que olha documentos, esta olha o diff.

## Fluxo de trabalho

1. **Delimitar o diff** — identifique a base (`main`) e o diff da branch com `git diff main...HEAD`. Leia `techspec.md`, `tasks.md`, a constitution e `.agents/rules/`.
   **Conclua quando:** você tiver o diff completo e os documentos de referência.

2. **Revisar** — use a skill `superpowers:requesting-code-review` quando disponível, ou revise manualmente, nesta ordem:
   - **Conformidade:** o código implementa o que a TechSpec define, sem escopo extra e sem faltar RF/CA.
   - **Corretude:** erros de lógica, concorrência, null, async mal usado, recursos não liberados.
   - **Padrões:** violações de `csharp-standards.md`, `code-standards.md` e da constitution.
   - **Testes:** cobrem os CA e os casos de borda; não testam só o mock.
   - **Segurança e dados:** validação de entrada, segredos no código, vazamento de dados sensíveis em log, migrações irreversíveis.
   **Conclua quando:** cada arquivo do diff tiver sido avaliado nessas dimensões.

3. **Reportar** — liste os achados com severidade (Crítico, Importante, Menor), arquivo e linha, problema e correção sugerida. Dê um veredito: `Pronto para integrar`, `Pronto após ajustes` ou `Refazer`. Críticos e Importantes bloqueiam a integração.

4. **Tratar o retorno** — ao receber feedback (do usuário ou de outro revisor), verifique cada ponto no código antes de implementá-lo; discorde com argumento técnico quando o ponto estiver errado.

Depois de aprovado: integrar a branch ou abrir o PR (skill `superpowers:finishing-a-development-branch`).
