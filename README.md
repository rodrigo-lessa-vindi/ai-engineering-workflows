# ai-engineering-workflows

Fluxos de engenharia e metodologia para desenvolvimento de software com agentes de IA (não é totalmente agnóstico de linguagem e está voltado para C# .NET). Regras, skills e templates de Spec-Driven Development (SDD).

## A ideia

Em um fluxo agêntico, o agente escreve o código; as pessoas decidem **o quê** e **por quê**. Este repositório dá a esse fluxo um processo explícito: cada decisão vira um documento versionado, aprovado por uma pessoa antes de a etapa seguinte começar, e cada etapa tem uma skill que a executa de forma repetível.

```
PRD → TechSpec → Tasks → Revisão da spec → Implementação (TDD) → Validação → Revisão do código
```

## Principais contribuições

### 1. Um fluxo completo, da ideia ao código revisado

O [Superpowers](https://github.com/obra/superpowers) cobre bem o desenho (brainstorming), o plano, a execução com TDD e a verificação. Este repositório estende esse modelo com as etapas de especificação que ele deixa em aberto, em português e voltadas para C# .NET:

| Etapa | Skill | Artefato |
| --- | --- | --- |
| Requisitos | `criar-prd` | `specify/specs/<slug>/prd.md` |
| Técnica | `criar-tech-spec` | `specify/specs/<slug>/techspec.md` |
| Tarefas | `criar-tasks` | `specify/specs/<slug>/tasks.md` |
| Consistência | `revisar-spec` | relatório |
| Implementação | `executar-task` | código e commits |
| Validação | `executar-tests` | relatório |
| Revisão | `executar-review` | relatório |

A skill de entrada, `fluxo-sdd`, descobre em que etapa a funcionalidade está e indica a próxima, sem pular etapas.

### 2. Portões de aprovação humana

Cada documento nasce como `Status: Rascunho` e só vira `Aprovado` quando uma pessoa aprova explicitamente. A etapa seguinte recusa começar sem a anterior aprovada. O agente propõe; a pessoa decide.

### 3. Diálogo estruturado antes de escrever

Antes de redigir, as skills fazem o que o brainstorming do Superpowers faz:

- exploram o contexto (constitution, regras, specs e código existentes);
- verificam se o escopo cabe em uma única funcionalidade e propõem dividir quando não cabe;
- perguntam **um tópico por rodada**, de preferência com opções de múltipla escolha;
- propõem 2–3 abordagens com trade-offs antes de decidir a arquitetura;
- registram o que ficou sem resposta como **Premissa** ou **Questão em aberto**, em vez de inventar.

### 4. Autoavaliação antes de pedir revisão

Todo documento passa por uma releitura do próprio agente: placeholders, contradições entre seções, requisitos ambíguos, critérios não verificáveis e requisitos sem cobertura são corrigidos antes de a pessoa gastar tempo revisando.

### 5. Rastreabilidade ponta a ponta

Histórias (US), requisitos (RF) e critérios de aceitação (CA) são numerados no PRD. A TechSpec liga cada um ao componente que o atende e ao teste que o valida, e as tasks citam o que cada uma cobre. A skill `revisar-spec` procura requisito sem tarefa, tarefa sem origem e contradições entre documentos, e dá um veredito antes de qualquer código ser escrito.

### 6. Contexto persistente e regras como dados

- `specify/memory/constitution.md` guarda os princípios inegociáveis; todas as skills a consultam antes de especificar ou implementar, e ela prevalece em caso de conflito.
- `.agents/rules/` guarda os padrões de código, de testes e de estrutura de pastas, referenciados pelo `AGENTS.md`. As regras mudam sem tocar nas skills.

### 7. Tarefas executáveis por um agente sem contexto

`criar-tasks` gera tarefas pequenas, com caminhos de arquivo exatos, teste antes da implementação, comando de verificação, mensagem de commit e marcação de tarefas paralelizáveis. `executar-task` as cumpre uma por vez com TDD (teste falhando → implementação mínima → teste passando), sem sair da lista de arquivos sem atualizar a spec.

### 8. Evidência antes de afirmação

`executar-tests` só aprova com build, testes e cobertura executados e lidos, e mostra a tabela critério de aceitação → teste → resultado. Critério sem verificação aparece como **não verificado**, nunca como sucesso. `executar-review` revisa o diff contra a TechSpec, a constitution e as regras, não só contra o gosto do revisor.

### 9. Skills com gatilho claro e leitura sob demanda

Cada `description` começa com "Use quando…" e diz também quando **não** usar, apontando para a skill vizinha. Os templates ficam em `references/` e só são lidos na etapa que precisa deles, mantendo o contexto do agente enxuto.

## Estrutura

```
.agents/
  rules/                        padrões de código, testes e estrutura
  skills/processo-spec-driven-development/
    fluxo-sdd/  criar-prd/  criar-tech-spec/  criar-tasks/
    revisar-spec/  executar-task/  executar-tests/  executar-review/
specify/
  memory/constitution.md        princípios do projeto
  specs/<slug>/                 prd.md, techspec.md, tasks.md por funcionalidade
src/                            código de produção
tests/                          testes
AGENTS.md                       contexto e comandos do projeto
```

## Status

As skills, as regras e a constitution são uma primeira versão: ainda não foram validadas com cenários de teste em agentes, e os valores de regras (por exemplo, cobertura mínima de 80%) são sugestões a ajustar.

## Próximos passos

- Validar cada skill com um cenário real e ajustar onde o agente tropeçar.
- Preencher os comandos de instalação, execução e testes no `AGENTS.md`.
- Adotar [EXACT-Coding](https://github.com/marcoemrich/EXACT-Coding/blob/main/.claude/skills/exact-coding/SKILL.md)
