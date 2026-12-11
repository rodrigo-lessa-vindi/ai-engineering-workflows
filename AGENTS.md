# Contexto do projeto

## Padrões de codificação

Consulte [`.agents/rules/code-standards.md`](.agents/rules/code-standards.md) para os padrões de codificação aplicáveis ao frontend e ao backend.

Consulte [`.agents/rules/typescript-standards.md`](.agents/rules/typescript-standards.md) para as regras de JavaScript e TypeScript, incluindo uso de `const`, comparações estritas, tipagem, arrow functions, ternários e validação com linter.

Consulte [`.agents/rules/csharp-standards.md`](.agents/rules/csharp-standards.md) para regras específicas da linguagem C# .NET, assincronismo, logging e dependências entre camadas.

## Fluxo de desenvolvimento (Spec-Driven Development)

Consulte [`specify/memory/constitution.md`](specify/memory/constitution.md) para os princípios inegociáveis. As skills do fluxo ficam em `.agents/skills/processo-spec-driven-development/`; comece por `fluxo-sdd`. Os artefatos de cada funcionalidade ficam em `specify/specs/<slug>/` (`prd.md`, `techspec.md`, `tasks.md`).

## Regras de testes

Consulte [`.agents/rules/tests-standards.md`](.agents/rules/tests-standards.md) para as regras de testes automatizados, cobertura mínima, Playwright e organização dos testes E2E.

## Estrutura do projeto

Consulte [`.agents/rules/folder-structure.md`](.agents/rules/folder-structure.md) para a organização de pastas e arquivos.

## Backend

- Papel: Web API, Worker e servidor da aplicação.
- Tecnologia: C# .Net 10.
- Diretório: `src/`.
- Desenvolvimento: `http://localhost:5001` por padrão.
- Porta: definida por `ASPNETCORE_URL`; se `PORT` não estiver definida, usa `5001`.
- Health check: `GET /health`.

### Pré-requisitos

É necessário ter o .NET SDK 10 e npm instalados.

### Instalação

```bash

```

### Execução em desenvolvimento

```bash

```

### Testes, validações e build

```bash

```