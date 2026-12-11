# Estrutura de pastas

> Ponto de partida: ajuste à solução real quando ela existir.

```
.agents/
  rules/                      regras para agentes (padrões, testes, estrutura)
  skills/
    processo-spec-driven-development/
      fluxo-sdd/              orquestra as etapas
      criar-prd/              etapa 1
      criar-tech-spec/        etapa 2
      criar-tasks/            etapa 3
      revisar-spec/           etapa 4
      executar-task/          etapa 5
      executar-tests/         etapa 6
      executar-review/        etapa 7
specify/
  memory/constitution.md      princípios inegociáveis do projeto
  specs/<slug>/               um diretório por funcionalidade
    prd.md
    techspec.md
    tasks.md
src/                          código de produção (Api, Application, Domain, Infrastructure)
tests/                        projetos de teste espelhando src/
AGENTS.md                     contexto e comandos do projeto
```

- `<slug>` em kebab-case, igual em todos os artefatos da funcionalidade.
- Um arquivo por responsabilidade; um tipo público por arquivo, com o nome do tipo.
