# Tarefas

- **Funcionalidade:** [nome]
- **PRD:** `specify/specs/[slug]/prd.md`
- **TechSpec:** `specify/specs/[slug]/techspec.md`
- **Status:** Rascunho | Aprovado

## Mapa de arquivos

| Arquivo | Ação | Responsabilidade |
| --- | --- | --- |
| `src/...` | Criar / Modificar | [responsabilidade] |

## Tarefas

### T1 — [título curto]

- **Atende:** RF1, CA-01
- **Depende de:** nenhuma
- **Arquivos:** `src/...` (criar), `tests/...` (criar)
- **Paralelizável:** sim / não

Passos:

- [ ] Escrever o teste `[NomeDoTeste]` que verifica [comportamento].
- [ ] Rodar `[comando]` e confirmar que falha pelo motivo esperado.
- [ ] Implementar [o mínimo necessário].
- [ ] Rodar `[comando]` e confirmar que passa.
- [ ] Commit: `[mensagem]`.

**Concluída quando:** [resultado observável e comando que o prova].

### T2 — [título curto]

[mesma estrutura]

## Cobertura

| Requisito | Tarefas |
| --- | --- |
| CA-01 | T1, T2 |

## Validação final

- [ ] Build sem warnings: `[comando]`
- [ ] Todos os testes passam: `[comando]`
- [ ] Cobertura mínima atingida (ver `.agents/rules/tests-standards.md`)
- [ ] Todos os CA do PRD verificados
