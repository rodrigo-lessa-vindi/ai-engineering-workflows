# Padrões C# .NET

> Ponto de partida: ajuste às convenções reais do time.

## Linguagem

- Alvo: .NET 10, C# com `Nullable` e `ImplicitUsings` habilitados e `TreatWarningsAsErrors` ativo.
- Use `record` para DTOs e objetos de valor imutáveis; `sealed` em classes que não são projetadas para herança.
- Prefira construtores com injeção de dependência; não use service locator nem estado estático mutável.
- Nomes: `PascalCase` para tipos e membros públicos, `_camelCase` para campos privados, sufixo `Async` em métodos assíncronos.

## Assincronismo

- Todo I/O é `async`/`await` de ponta a ponta; nunca bloqueie com `.Result`, `.Wait()` ou `.GetAwaiter().GetResult()`.
- Propague `CancellationToken` em toda a cadeia de chamadas assíncronas.
- Não use `async void`, exceto em manipuladores de evento.

## Logging

- Use `ILogger<T>` com templates estruturados (`"Pedido {PedidoId} criado"`), nunca interpolação de string.
- Nunca registre segredos, tokens, dados pessoais ou dados de cartão.
- Níveis: `Error` para falhas que exigem ação, `Warning` para degradação recuperável, `Information` para eventos de negócio, `Debug` para diagnóstico.

## Dependências entre camadas

- Fluxo permitido: `Api → Application → Domain` e `Infrastructure → Application/Domain`.
- `Domain` não referencia nenhuma outra camada nem pacotes de infraestrutura.
- `Application` depende de abstrações; as implementações ficam em `Infrastructure` e são registradas no composition root.
- Controllers e endpoints só orquestram: validam entrada, chamam a aplicação e mapeiam o resultado.

## Erros e validação

- Valide entrada na borda; exceções para condições excepcionais, resultado tipado para falhas de negócio esperadas.
- Não engula exceções; capture apenas onde puder tratar ou enriquecer, e relance preservando a pilha (`throw;`).
