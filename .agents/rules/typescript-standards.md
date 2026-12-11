# Padrões JavaScript e TypeScript

> Ponto de partida: ajuste às convenções reais do time. Aplica-se a qualquer código front-end ou de testes E2E.

- Use `const` por padrão; `let` só quando houver reatribuição; nunca `var`.
- Compare com `===` e `!==`.
- TypeScript com `strict` ativo; proibido `any` — use `unknown` e estreite o tipo.
- Tipos explícitos em contratos públicos (parâmetros e retorno de funções exportadas).
- Prefira arrow functions para callbacks e funções anônimas.
- Ternários só quando simples e sem aninhamento; senão use `if`.
- Código assíncrono com `async`/`await`; sem promessas soltas (trate ou `await`).
- O linter e o formatador do projeto devem passar sem erros antes de cada commit.
